---
title: "K3s agent enrollment"
lang: en
locale: en-US
language_name: English
translation_key: kb-k3s-agents
---

# Join a production host as a K3s worker

Use this procedure for the two Debian 13 workers, **one at a time**. For the Fedora
servers or embedded etcd recovery, use [K3s operations]({% link pages/K3s.md %}). This procedure
does not reboot a host, stop MariaDB/NFS, move application data, or grant the
worker control-plane access.

| Worker | IPv4 / interface | SSH from Sally |
| --- | --- | --- |
| neuromancer | 192.168.0.106 / eno1 | `sudo -u codex ssh codex@neuromancer.lab.osoyalce.com` |
| wintermute | 192.168.0.239 / eno1 | `ssh wintermute` (operator alias) |

## 1. Select the target and check it before installing

On **Sally**, in Bash. Keep this shell for steps 1–4. Use known SSH host keys;
verify a new key through the normal host-enrollment process.

```bash
node=neuromancer                     # or: node=wintermute
ssh_opts=(-o BatchMode=yes -o StrictHostKeyChecking=yes -o ConnectTimeout=8)
case "$node" in
  neuromancer) addr=192.168.0.106; worker=(sudo -u codex ssh "${ssh_opts[@]}" codex@neuromancer.lab.osoyalce.com) ;;
  wintermute)  addr=192.168.0.239; worker=(ssh "${ssh_opts[@]}" wintermute) ;;
  *) echo "Unknown worker"; return 1 2>/dev/null || exit 1 ;;
esac
server() { sudo -u codex ssh "${ssh_opts[@]}" "codex@$1.lab.osoyalce.com" "${@:2}"; }
server islands 'sudo -n k3s kubectl get nodes -o wide; sudo -n k3s kubectl get --raw=/readyz'
"${worker[@]}" 'sudo -n bash -s' <<'CHECK'
hostname -f
ip -4 -brief address; ip -4 route
getent ahostsv4 islands.lab.osoyalce.com | head -1
timedatectl show -p NTPSynchronized
df -hT /var/lib; df -ih /var/lib
free -h; swapon --show
stat -fc %T /sys/fs/cgroup
systemctl --failed --no-legend
systemctl is-active mariadb nfs-server sssd autofs || :
nft list tables
ss -lntu | grep -E ':(6444|8472|10250)\b' || :
systemctl list-unit-files 'k3s*'
CHECK
```

Expected: three Ready servers, API `ok`, correct worker address, synchronized
clock, cgroup v2. Do not overlay an existing K3s install, CNI, or conflicting
route to `10.42.0.0/16` (pods) or `10.43.0.0/16` (Services). Check the worker
IP/DHCP reservation; peer ACLs below are /32s. Record existing failed units
rather than attributing them to K3s. Both hosts use swap; leave it enabled.

Check space **before admitting workloads**: the installed kubelet's hard
thresholds are 5% available for both nodefs and imagefs. An agent may register
as Ready yet reject ordinary pods with `DiskPressure`. On a healthy server,
inspect the effective settings without exposing credentials:

```bash
sudo k3s kubectl get --raw /api/v1/nodes/islands/proxy/configz |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["kubeletconfig"]["evictionHard"])'
```

## 2. Allow only the new worker on the three Fedora servers
{: #worker-peer-rules}

From the **same Sally shell**. Applies to both the running and saved firewalld
configuration, without reloading it. No worker rule for etcd (2379–2380), no
NodePort range, no inbound 6443 on the workers. The existing LAN rule on each
server already allows workers to connect to its API on TCP 6443.

```bash
(
set -e
for peer in islands paris kermit; do
  server "$peer" "sudo -n bash -s -- $addr" <<'PEER'
set -e
for mode in runtime permanent; do
  opts=()
  if [[ $mode == permanent ]]; then opts=(--permanent); fi
  for item in 8472:udp 10250:tcp; do
    rule="rule family=ipv4 source address=$1/32 port port=${item%:*} protocol=${item#*:} accept"
    firewall-cmd "${opts[@]}" --zone=FedoraServer --add-rich-rule="$rule"
  done
done
PEER
done
)
```

Expect four successes (or already-enabled rules) per server. On a **rebuilt
server**, reapply this step for every enrolled worker IP to that server.

## 3. Prepare the selected worker without starting it

From **Sally**, still targeting the same worker. This block is for a **fresh**
worker. On an interrupted run, inspect the saved configuration and the journal;
do not blindly rerun the installer or overwrite an existing node identity.
The port filter changes only UDP 8472 and TCP 10250. It is loaded before the
agent on each start. It does not flush other nftables tables or replace a
host firewall. Keep existing local firewall policy; if it drops the required
peer traffic, reconcile it before continuing.

```bash
"${worker[@]}" 'sudo -n bash -s' <<'PREP'
set -euo pipefail
node=$(hostname -s)
case "$node" in
  neuromancer) addr=192.168.0.106 ;;
  wintermute) addr=192.168.0.239 ;;
  *) echo "Unexpected worker: $node"; exit 1 ;;
esac
iface=$(ip -4 route get 192.168.0.122 | awk '{for(i=1;i<=NF;i++)if($i=="dev") print $(i+1)}')
ip -4 -o addr show dev "$iface" | grep -F " $addr/" >/dev/null
for path in /etc/rancher/k3s /etc/rancher/node /var/lib/rancher/k3s /etc/sysctl.d/90-k3s-agent.conf /etc/systemd/system/k3s-agent.service.d /usr/local/bin/k3s; do
  if [ -e "$path" ]; then echo "Already present: $path; inspect instead of overwriting"; exit 1; fi
done
command -v nft >/dev/null
if nft list table inet k3s_agent_guard >/dev/null 2>&1; then echo 'Agent port guard already exists'; exit 1; fi
umask 077
backup=$(mktemp -d /var/tmp/k3s-agent-before.XXXXXXXX)
ip -4 route > "$backup/routes"
nft list ruleset > "$backup/nftables"
sysctl -n net.ipv4.ip_forward > "$backup/ip_forward"
systemctl --failed --no-legend > "$backup/failed-units"
systemctl list-units --type=service --state=running --no-legend > "$backup/running-services"
curl -fsSL --retry 3 https://get.k3s.io -o "$backup/install-k3s.sh"
install -d -m 0755 /etc/rancher/k3s /etc/systemd/system/k3s-agent.service.d
cat > /etc/rancher/k3s/config.yaml <<EOF
server: https://islands.lab.osoyalce.com:6443
token-file: /etc/rancher/k3s/agent-join.token
node-name: $node
node-ip: $addr
flannel-iface: $iface
resolv-conf: /etc/rancher/k3s/resolv.conf
kubelet-arg:
  - "fail-swap-on=false"
  - "system-reserved=cpu=500m,memory=2Gi"
  - "kube-reserved=cpu=250m,memory=512Mi"
EOF
printf '%s\n' 'search lab.osoyalce.com' 'nameserver 192.168.0.122' 'nameserver 192.168.0.101' 'nameserver 192.168.0.176' > /etc/rancher/k3s/resolv.conf
chmod 644 /etc/rancher/k3s/resolv.conf
cat > /etc/rancher/k3s/worker-ports.nft <<'EOF'
add table inet k3s_agent_guard
flush table inet k3s_agent_guard
table inet k3s_agent_guard {
  chain input {
    type filter hook input priority -10; policy accept;
    iifname "lo" accept
    ip saddr { 192.168.0.101, 192.168.0.106, 192.168.0.122, 192.168.0.176, 192.168.0.239 } udp dport 8472 accept
    udp dport 8472 drop
    ip saddr { 192.168.0.101, 192.168.0.106, 192.168.0.122, 192.168.0.176, 192.168.0.239 } tcp dport 10250 accept
    iifname { "cni0", "flannel.1" } ip saddr 10.42.0.0/16 tcp dport 10250 accept
    tcp dport 10250 drop
  }
}
EOF
nft --check -f /etc/rancher/k3s/worker-ports.nft
cat > /etc/systemd/system/k3s-agent.service.d/10-worker-ports.conf <<'EOF'
[Service]
ExecStartPre=/usr/sbin/nft -f /etc/rancher/k3s/worker-ports.nft
EOF
printf 'net.ipv4.ip_forward = 1\n' > /etc/sysctl.d/90-k3s-agent.conf
sysctl -p /etc/sysctl.d/90-k3s-agent.conf
INSTALL_K3S_VERSION='v1.37.3+k3s1' INSTALL_K3S_SKIP_START=true sh "$backup/install-k3s.sh" agent
/usr/local/bin/k3s --version
echo "Pre-join snapshot: $backup"
PREP
```

If **only** the release download failed after preparation, use the baseline path
printed by `sudo ls -dt /var/tmp/k3s-agent-before.*` on the worker. Retry only
the installer, without repeating step 3:

```bash
sudo env INSTALL_K3S_VERSION='v1.37.3+k3s1' INSTALL_K3S_SKIP_START=true \
  sh /var/tmp/k3s-agent-before.REPLACE_ME/install-k3s.sh agent
```

Expected: the installer verifies the release binary, prints
`v1.37.3+k3s1`, and enables **k3s-agent** but does not start it. Record the
printed baseline directory. Use the running servers’ version if following
this procedure after a cluster upgrade. The agent uses its own containerd;
it does not import or convert any existing host-installed application.

## 4. Deliver a bootstrap token and join

On **Sally**. Do not enable shell tracing or paste tokens into a terminal.
The token is for agent bootstrap, expires in 30 minutes, and includes the
cluster CA pin. Do **not** use the server token or copy an admin kubeconfig
to the worker. Keep the worker’s credentials and node password on that host.

```bash
(
  set -euo pipefail
  server islands "sudo -n k3s token create --ttl 30m --description worker-$node" |
    "${worker[@]}" 'set -eu
      target=/etc/rancher/k3s/agent-join.token
      part=$(sudo -n mktemp /etc/rancher/k3s/.agent-join.XXXXXX)
      trap "sudo -n rm -f -- $part" EXIT
      sudo -n tee "$part" >/dev/null
      sudo -n grep -Eq "^K10[[:xdigit:]]{64}::" "$part"
      sudo -n ln -T "$part" "$target"'
  "${worker[@]}" 'sudo -n systemctl start k3s-agent && systemctl is-active k3s-agent'
  server islands "sudo -n k3s kubectl wait --for=create node/$node --timeout=120s &&
    sudo -n k3s kubectl wait --for=condition=Ready node/$node --timeout=120s &&
    sudo -n k3s kubectl get node $node -o wide"
)
```

Expected: agent service `active`, worker's LAN IP, same K3s version as the
servers. `ROLES <none>` is normal for an unlabelled worker; it must not say
`control-plane,etcd`. Before moving on, inspect the reasons, not just Ready:

```bash
server islands "sudo -n k3s kubectl describe node $node | sed -n '/Conditions:/,/Addresses:/p'"
server islands "sudo -n k3s kubectl top node $node"
"${worker[@]}" 'systemctl is-enabled k3s-agent; sudo -n nft list table inet k3s_agent_guard'
```

Expect `Ready=True` and all pressure conditions `False`, enabled unit, worker
metrics after the next scrape. Compare host services against step 1.

## 5. Prove scheduling, DNS, Service routing and inter-host pod traffic

SSH to **Islands**, run `sudo -i`. Run this Bash block with only the joined
workers in the final argument list. First worker: `neuromancer`; after both
joins: `neuromancer wintermute`. It selects nodes through the scheduler,
not `spec.nodeName`, so a tainted/cordoned worker will not give a false pass.
It creates only temporary non-root BusyBox pods, one Service, and a namespace
which it deletes on exit. For all five nodes pass
`paris kermit neuromancer wintermute`. Islands is already included.
The direct HTTP matrix runs before DNS and Service checks so a failed
lookup cannot hide a tunnel failure.

```bash
bash -s -- neuromancer wintermute <<'PROBE'
set -euo pipefail
nodes=(islands "$@")
test "${#nodes[@]}" -ge 2
k() { k3s kubectl --request-timeout=20s "$@"; }
ns=k3s-agent-check-$(date -u +%Y%m%d%H%M%S)
uid=$(k create namespace "$ns" -o jsonpath='{.metadata.uid}')
cleanup_probe() {
  [[ -n "$uid" && $(k get namespace "$ns" -o jsonpath='{.metadata.uid}') == "$uid" ]] || return 1
  k delete namespace "$ns" --wait=false
}
trap cleanup_probe EXIT
for node in "${nodes[@]}"; do
  k -n "$ns" apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: $node
  labels: {probe-node: $node}
spec:
  nodeSelector: {kubernetes.io/hostname: $node}
  automountServiceAccountToken: false
  restartPolicy: Never
  terminationGracePeriodSeconds: 1
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: probe
    image: docker.io/library/busybox:1.37.0
    imagePullPolicy: IfNotPresent
    command: ["sh", "-ec", "hostname > /tmp/index.html; exec httpd -f -p 8080 -h /tmp"]
    securityContext:
      allowPrivilegeEscalation: false
      capabilities: {drop: ["ALL"]}
    readinessProbe:
      httpGet: {path: /, port: 8080}
EOF
done
k3s kubectl -n "$ns" wait --for=condition=Ready pod --all --timeout=180s || {
  k -n "$ns" get pods -o wide
  k -n "$ns" get events --sort-by=.lastTimestamp
  exit 1
}
for from in "${nodes[@]}"; do
  for to in "${nodes[@]}"; do
    ip=$(k -n "$ns" get pod "$to" -o jsonpath='{.status.podIP}')
    test "$(k -n "$ns" exec "$from" -- wget -qO- -T 5 "http://$ip:8080/")" = "$to"
  done
  echo "$from: direct pod HTTP passed"
done
k -n "$ns" expose pod islands --name=probe --port=8080 --target-port=8080
for i in $(seq 1 20); do
  ep=$(k -n "$ns" get endpointslice -l kubernetes.io/service-name=probe -o jsonpath='{.items[*].endpoints[*].conditions.ready}')
  [ "$ep" = true ] && break
  sleep 1
done
test "$ep" = true
for from in "${nodes[@]}"; do
  k -n "$ns" exec "$from" -- nslookup kubernetes.default.svc.cluster.local
  k -n "$ns" exec "$from" -- nslookup islands.lab.osoyalce.com
  k -n "$ns" exec "$from" -- sh -ec 'for i in 1 2 3 4 5; do result=$(wget -qO- -T 3 http://probe:8080/ 2>/dev/null) && [ "$result" = islands ] && exit 0; sleep 1; done; exit 1'
  echo "$from: Kubernetes DNS, IPA DNS, ClusterIP and all pod HTTP paths passed"
done
k -n "$ns" get pods -o wide
PROBE
```

Pass: two success lines per node, matching hostnames over every pod IP in both
directions, Kubernetes Service DNS `10.43.0.1`, IPA DNS for Islands
`192.168.0.122`, and an HTTP response through the probe Service. EndpointSlice
publication and kube-proxy programming are asynchronous; the probe briefly
retries the Service even after the endpoint is ready.

### When only DNS fails

Use the [server checks]({% link pages/K3s.md %}) for the direct paths.
If 25 direct HTTP checks pass, compare DNS through the Service and each
ready DNS endpoint. Use both TCP and UDP for the Kubernetes and Islands
names from every node. Five repetitions on the five-node lab with three
replicas give 400 results. BMSandbox's `dns-check` runs this matrix.
One Ready replica on Kermit answered TCP but lacked its UDP listener.
Inspect the affected network namespace and disruption allowance before
replacing a replica. Retain working Service discovery. Repeat the complete
matrix and ClusterIP checks after recovery.

## Enrollment record — 12 December 2026

- Three original servers plus both workers registered Ready at `v1.37.3+k3s1`.
- Wintermute initially registered with 16 GiB free on its 458 GiB root
  filesystem and the automatic `node.kubernetes.io/disk-pressure:NoSchedule`
  taint. After the operator moved the models directory off the SSD, available
  space rose to 84 GiB. The pressure condition and taint cleared without a
  threshold change or manual untaint. NFS and MariaDB remained active.
- **11:15 UTC — both workers passed step 5.** The scheduler placed one Ready
  probe pod on each of Islands, Neuromancer and Wintermute. All three resolved
  Kubernetes and IPA DNS, reached the ClusterIP Service, and received the
  expected hostname over every pod-to-pod HTTP path, including both directions
  between the workers. The probe namespace was deleted.
- Both bootstrap tokens were revoked after enrollment. Each agent was restarted
  and renewed its Node Lease with its existing identity; no host was rebooted.
- Root-only baselines: Neuromancer `/var/tmp/k3s-agent-before.Be4XN4Rp`;
  Wintermute `/var/tmp/k3s-agent-before.vGqMXzFy`.

**If Wintermute reports disk pressure again:** after reclaiming operator-approved space
or expanding root, check `df -h /var/lib/kubelet` on Wintermute. The effective
minimum reclaim is an additional 10% of the filesystem; aim for at least
~69 GiB available on this disk rather than stopping exactly at 5%.
On Islands (root), wait for the actual condition and check the automatic taint:

```bash
k3s kubectl wait --for=condition=DiskPressure=False node/wintermute --timeout=10m
k3s kubectl get node wintermute -o jsonpath='{.spec.taints}{"\n"}'
```

Repeat step 5 **with both workers**. No untaint, uncordon, rejoin or reset is
needed for this automatically applied pressure taint.

## Diagnose or remove a worker

On **Islands**: use `node=neuromancer` or `node=wintermute`:

```bash
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl describe node "$node"
sudo k3s kubectl get pods -A -o wide --field-selector "spec.nodeName=$node"
sudo k3s kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

On **the worker**:

```bash
sudo systemctl status k3s-agent --no-pager
sudo journalctl -u k3s-agent -b -n 80 --no-pager
ip -4 route; ip -d link show flannel.1
sudo nft list table inet k3s_agent_guard
df -h /var/lib/kubelet /var/lib/rancher/k3s
sudo k3s crictl ps
```

- Not registered: verify TCP 6443 to Islands, the correct secure bootstrap
  token and permissions, and the node name. If the unused token expired,
  stop the agent, move the root-only token file aside, and repeat step 4.
  Do not replace credentials on a healthy node.
- Ready but pods Pending: check cordon, taints, pressure conditions and probe
  Events. Correct the underlying disk/memory constraint; do not bypass
  scheduling or tolerate pressure just to make a probe pass.
- Pod IP fails between nodes: check UDP 8472 in both directions on the
  physical LAN and the flannel route. DNS/ClusterIP fails but pod IP works:
  check CoreDNS endpoints and Service routing. `kubectl top` or `exec`
  fails: check the agent journal, kubelet path and TCP 10250.
- Routine restart: `sudo systemctl restart k3s-agent` on the worker, then
  repeat steps 4 (checks only) and 5. Do not bootstrap etcd or reinstall.
- **Decommission only**: first inspect workloads; move/protect any node-local
  data. From Islands drain with `sudo k3s kubectl drain "$node" --ignore-daemonsets`.
  Inspect any refusal rather than forcing it. Stop and disable `k3s-agent`
  on the worker, `sudo k3s kubectl delete node "$node"` on Islands, then run
  `sudo /usr/local/bin/k3s-agent-uninstall.sh` on that worker only. The
  uninstaller removes local K3s data. Never use the server uninstaller.
- Remove only this worker's two /32 rules from each server (step 2,
  `--remove-rich-rule` in both modes). On the removed worker delete only the
  `inet k3s_agent_guard` table (`sudo nft delete table inet k3s_agent_guard`),
  the agent-specific systemd drop-in and sysctl file created in step 3, then
  `sudo systemctl daemon-reload`. Restore the recorded `ip_forward` value
  only if no other service now needs forwarding. Preserve other firewall
  rules, FreeIPA, NFS, MariaDB and application files.

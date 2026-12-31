---
title: "K3s"
lang: en
locale: en-US
language_name: English
translation_key: kb-k3s
---

# K3s Operations

Installed **11 December 2026**, pinned to **`v1.37.3+k3s1`**.
Islands, Paris and Kermit run K3s server + embedded etcd alongside [FreeIPA](FreeIPA.md).
Wintermute and Neuromancer joined as agents on 12 December 2026.
For worker install, scheduling checks, disk pressure and removal, use the
[Debian worker runbook]({% link pages/K3s-Agents.md %}).

| Host (`lab.osoyalce.com`) | IPv4 | K3s role |
| --- | --- | --- |
| islands | `192.168.0.122` | server / etcd |
| paris | `192.168.0.101` | server / etcd |
| kermit | `192.168.0.176` | server / etcd |
| neuromancer | `192.168.0.106` | agent |
| wintermute | `192.168.0.239` | agent |

- Reserve these addresses in DHCP; Islands' reservation is unconfirmed.
- API: any healthy host's FQDN, port `6443`; no VIP.
- SELinux/firewalld enabled. Traefik, ServiceLB and local-storage disabled.
- FreeIPA retains port 80 and host-specific 443. BMCyber owns the floating gateway on 443 and probes loopback 9443. Check the fixed IPv4 and current IPv6 bindings before restarting Apache.
- No default PVC provisioner. Keep application data off the small root disks.

## Health Check

From Sally, use the [FreeIPA](FreeIPA.md) `codex` SSH account:

```bash
sudo -u codex ssh codex@islands.lab.osoyalce.com
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A -o wide
sudo k3s kubectl get --raw='/readyz?verbose'
sudo k3s kubectl top nodes
sudo k3s secrets-encrypt status
```

Require three Ready servers, two registered agents, three CoreDNS replicas and matching encryption hashes.
Before admitting app pods, verify both agents are Ready **and** pressure-free using the worker runbook.
On **each of the three FreeIPA/K3s servers**:

```bash
systemctl is-active k3s firewalld sssd autofs
sudo ipactl status
sudo ipa-healthcheck --source ipahealthcheck.ds.replication --failures-only
sudo ipa-healthcheck --source ipahealthcheck.ipa.topology --failures-only
```

Replication/topology results: `[]`. Use the root-only local kubeconfig;
IPA membership does not grant Kubernetes RBAC.

## Verify tunnel endpoints before maintenance

After moving a VIP or starting K3s, compare each node's InternalIP,
Flannel public IP and local VXLAN source with the fixed address above.
On each server and worker check the local link and remote forwarding entries.

```bash
ip -4 -o address show
ip -d link show flannel.1
bridge fdb show dev flannel.1
```

From an authorized client check the annotations.

```bash
kubectl --context lab-islands get nodes -o json | python3 -c '
import json,sys
for node in json.load(sys.stdin)["items"]:
    meta=node["metadata"]
    ip,=[item["address"] for item in node["status"]["addresses"] if item["type"]=="InternalIP"]
    tunnel=meta["annotations"]["flannel.alpha.coreos.com/public-ip"]
    print(meta["name"], ip, tunnel)
    if ip!=tunnel or ip in ("192.168.0.10","192.168.0.50"):
        raise SystemExit("Unexpected VXLAN endpoint")'
```

Each five-node member should have four fixed remote peers. A correct
InternalIP alone did not prevent Paris from choosing the Galera VIP.
Keep UDP 8472 limited to fixed peers. Preserve the separate BMOps
pre-start check and the pre-NAT guard when rebuilding. Check that the
kernel marks any owned floating addresses deprecated before starting
K3s. Keepalived accepted preferred_lft 0 but a new IPv4 owner still
needed correction. Exclude both VIPs from SSSD host registration.
Require one gateway and one database owner and check their DNS names.
See the [BMOps incident and recovery](https://github.com/NadimGhaznavi/bmops/blob/v0.2.4/docs/k3s-flannel.md).

## Server Install / Rebuild

**Fresh nodes only.** Check IPA, DNS, clock, disk space and network overlap first.
Never overwrite an existing cluster configuration/database.

### 1. Prepare Each Host

SSH as `codex`, run `sudo -i`, and retain this root shell:

```bash
node=$(hostname -s)
case "$node" in
  islands) address=192.168.0.122 ;;
  paris)   address=192.168.0.101 ;;
  kermit)  address=192.168.0.176 ;;
  *) exit 1 ;;
esac
test ! -e /etc/rancher/k3s/config.yaml || exit 1
test ! -d /var/lib/rancher/k3s/server || exit 1
umask 077
backup=/var/tmp/ops-k3s-$(date -u +%Y%m%dT%H%M%SZ)
install -d -m 700 "$backup"
tar -cpf "$backup/host-config.tar" /etc/firewalld /etc/sysctl.d \
  /etc/ipa/default.conf /etc/sssd/sssd.conf \
  /etc/NetworkManager/system-connections /etc/fstab
install -d -m 755 /etc/rancher/k3s
cat > /etc/rancher/k3s/config.yaml <<EOF
node-name: $node
node-ip: $address
advertise-address: $address
cluster-cidr: 10.42.0.0/16
service-cidr: 10.43.0.0/16
cluster-dns: 10.43.0.10
selinux: true
secrets-encryption: true
write-kubeconfig-mode: "0600"
resolv-conf: /etc/rancher/k3s/resolv.conf
disable: [traefik, servicelb, local-storage]
tls-san: [islands.lab.osoyalce.com, paris.lab.osoyalce.com, kermit.lab.osoyalce.com]
etcd-snapshot-schedule-cron: "0 3 * * *"
etcd-snapshot-retention: 3
kubelet-arg:
  - "fail-swap-on=false"
  - "system-reserved=cpu=500m,memory=2Gi"
  - "kube-reserved=cpu=250m,memory=512Mi"
EOF
cat > /etc/rancher/k3s/resolv.conf <<'EOF'
search lab.osoyalce.com
nameserver 192.168.0.122
nameserver 192.168.0.101
nameserver 192.168.0.176
EOF
chmod 600 /etc/rancher/k3s/config.yaml
chmod 644 /etc/rancher/k3s/resolv.conf
```

Host zram stays enabled; pods use `NoSwap`. Pod DNS bypasses the host's loopback stub.

### 2. Enable Routing and Firewall Rules

On each host, preserve existing IPA rules:

```bash
printf 'net.ipv4.ip_forward = 1\n' > /etc/sysctl.d/90-k3s.conf
sysctl -p /etc/sysctl.d/90-k3s.conf
for peer in 192.168.0.122 192.168.0.101 192.168.0.176; do
  for port in 2379-2380 10250; do
    firewall-cmd --permanent --zone=FedoraServer --add-rich-rule="rule family=ipv4 source address=$peer/32 port port=$port protocol=tcp accept"
  done
  firewall-cmd --permanent --zone=FedoraServer --add-rich-rule="rule family=ipv4 source address=$peer/32 port port=8472 protocol=udp accept"
done
firewall-cmd --permanent --zone=FedoraServer --add-rich-rule='rule family=ipv4 source address=192.168.0.0/24 port port=6443 protocol=tcp accept'
firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16
firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16
firewall-cmd --reload
```

API: LAN-only. etcd: server peers only. NodePort ranges remain closed.
On a rebuilt server, also apply the two worker /32 rules for kubelet/VXLAN from
[worker enrollment, step 2]({% link pages/K3s-Agents.md %}#worker-peer-rules).

### 3. Bootstrap Islands, Then Join Paris and Kermit

Append the appropriate block to `/etc/rancher/k3s/config.yaml`:
For replacement nodes, including Islands, join a healthy peer; never bootstrap again.

```yaml
# Islands: first-ever cluster creation only
cluster-init: true
```

```yaml
# Paris and Kermit
server: https://islands.lab.osoyalce.com:6443
token-file: /etc/rancher/k3s/server-token
```

Install on each host without starting; the installer verifies the binary and installs SELinux policy:

```bash
curl -fsSL --retry 3 https://get.k3s.io -o "$backup/install-k3s.sh"
INSTALL_K3S_VERSION='v1.37.3+k3s1' INSTALL_K3S_SKIP_START=true \
  sh "$backup/install-k3s.sh" server
```

Start Islands: `systemctl start k3s`. After it is Ready, run on **Sally**:
The token travels directly over SSH, never through terminal output.

```bash
set -o pipefail
for host in paris kermit; do
  sudo -u codex ssh codex@islands.lab.osoyalce.com \
    'sudo cat /var/lib/rancher/k3s/server/token' |
    sudo -u codex ssh codex@"$host".lab.osoyalce.com \
      'sudo sh -c "umask 077; cat > /etc/rancher/k3s/server-token"' || break
  sudo -u codex ssh codex@"$host".lab.osoyalce.com \
    "sudo systemctl start k3s && sudo k3s kubectl wait --for=create node/$host --timeout=180s && sudo k3s kubectl wait --for=condition=Ready node/$host --timeout=180s" || break
done
```

On any server:

```bash
sudo k3s kubectl wait --for=condition=Ready nodes --all --timeout=180s
sudo k3s kubectl -n kube-system scale deployment coredns --replicas=3
sudo k3s kubectl -n kube-system rollout status deployment/coredns --timeout=180s
```

Repeat health checks. Keep tokens/kubeconfigs root-only and out of Git.

## Snapshots and Recovery

Local snapshots: **03:00 server-local time**, three retained per server.
Manual snapshots require manual deletion:

```bash
sudo k3s etcd-snapshot save --name before-maintenance
sudo k3s etcd-snapshot ls
sudo k3s etcd-snapshot delete SNAPSHOT_NAME
```

Copy `/var/lib/rancher/k3s/server/db/snapshots` **and**
`/var/lib/rancher/k3s/server/token` off-host; recovery requires the token.
Include `/etc/rancher/k3s` and `/etc/sysctl.d/90-k3s.conf`.
Application volumes need separate backups.

Initial root-only archives on **Sally**:
`/var/backups/k3s/20261211-rollout/{islands,paris,kermit}.tgz` plus `SHA256SUMS`.
Contains snapshots, tokens, node config and pre-install config.
**One-time copy only; ongoing off-host backup is not configured.**
Per-host baselines: `/var/tmp/ops-k3s-20261211T1055Z`.

**Whole-cluster restore:** stop K3s on all hosts. On Islands, retain/restore
its original token/config, then:

```bash
sudo k3s server --cluster-reset --cluster-reset-restore-path=/absolute/path/to/snapshot
sudo systemctl start k3s
```

After reset, on **Paris and Kermit only**, rejoin one at a time:

```bash
sudo mv /var/lib/rancher/k3s/server/db /var/lib/rancher/k3s/server/db.pre-restore-$(date -u +%s)
sudo systemctl start k3s
```

Verify all nodes and IPA before removing old data. Never reset for a routine restart.
[Recovery reference](https://docs.k3s.io/cli/etcd-snapshot#restoring-snapshots).

## Maintenance / Troubleshooting

1. **One server at a time.** Snapshot/copy off-host; cordon/drain before OS maintenance.
2. Upgrade: rerun the installer with an explicit supported `INSTALL_K3S_VERSION`; retain config.
3. Verify node/API, CoreDNS, encryption and IPA; uncordon before the next server.
4. **Server** removal: drain/delete the node from a healthy peer, then run the target's
   `/usr/local/bin/k3s-uninstall.sh`. Remove only K3s firewall/sysctl additions;
   preserve IPA configuration. Never stop two etcd members together.

```bash
sudo journalctl -u k3s -n 100 --no-pager
sudo k3s kubectl get events -A --sort-by=.lastTimestamp
sudo firewall-cmd --zone=FedoraServer --list-rich-rules
sudo firewall-cmd --zone=trusted --list-sources
df -h /var/lib/rancher/k3s
sudo du -sh /var/lib/rancher/k3s
```

**Verified:** all-pairs pod HTTP, ClusterIP, Kubernetes/IPA/external DNS, metrics,
API writes during each single-server K3s outage, fresh Kerberos/LDAP,
IPA HTTPS/DNS and replication. No host reboot or restore drill performed.

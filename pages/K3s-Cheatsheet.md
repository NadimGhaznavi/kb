---
title: "K3s Cheatsheet"
lang: en
locale: en-US
language_name: English
translation_key: kb-k3s-cheatsheet
---

## Check the cluster

Run these read-only commands on **any one K3s server** (`islands`, `paris` or `kermit`).
They show the active context, each node's status and hostname, and the DaemonSets
and pods in the `bmsmtp` namespace.

```sh
sudo k3s kubectl config current-context
sudo k3s kubectl get nodes -L kubernetes.io/hostname
sudo k3s kubectl -n bmsmtp get daemonsets,pods -o wide
```

**Observed on December 17, 2026**

- The active context was `default`.
- All five nodes were `Ready`, including three control-plane servers (`islands`, `paris`, `kermit`) and two workers (`neuromancer`, `wintermute`).
- The `bmsmtp` query returned no DaemonSets or pods. This check does not tell you whether the image registry is reachable.

## List pods across all namespaces

On a workstation with cluster access, check the current context first.
On a K3s server, replace `kubectl` with `sudo k3s kubectl`.

```sh
kubectl config current-context
kubectl get pods -A --field-selector=status.phase=Running
```

`-A` includes every namespace. A pod in the `Running` phase can still have
containers that are starting or restarting. Check the `READY` column to
see how many containers are ready.

### Find pods by node

Show all pods, including pending and completed ones, with their IP addresses
and nodes. The second command groups the rows by node.

```sh
kubectl get pods -A -o wide
kubectl get pods -A -o wide --sort-by=.spec.nodeName
```

List the nodes, then filter for running pods on a single worker. Replace
`wintermute` with the exact node name you want.

```sh
kubectl get nodes -o wide
kubectl get pods -A -o wide --field-selector=spec.nodeName=wintermute,status.phase=Running
```

### Find pods by namespace

```sh
kubectl get namespaces
kubectl get pods -n bmops
kubectl get pods -n bmops-iam
kubectl get pods -n reccity-dev
```

### Watch pod changes

Use the first command for a snapshot or the second for live updates.
Press **Ctrl+C** to stop watching.

```sh
kubectl get pods -A
kubectl get pods -A -w
```

[Knowledge base index]({{ '/' | relative_url }})

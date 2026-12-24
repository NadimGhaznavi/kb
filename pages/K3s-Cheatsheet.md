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

```sh
sudo kubectl get pods -A -o wide
```

Each row represents one pod, which can contain several containers. Check `STATUS`
for its state and `NODE` for its assigned machine. The list includes pods that
are pending or completed as well as running pods.

---
title: "K3s Cheatsheet"
author_profile: true
layout: single
---

## List running containers

On a K3s server execute the command below to retrieve a list of running containers and the machines they are running on.

```sh
sudo kubectl get pods -A -o wide
```


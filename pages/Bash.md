---
title: "Bash"
lang: en
locale: en-US
language_name: English
translation_key: kb-bash
---

# Introduction and Scope

This page contains some handy shell script snippets.

# Find all pycache directories

```
find . -type d -name '__pycache__' -prune -print
```

## Delete all pycache dirs

```
find . -type d -name '__pycache__' -prune -exec rm -rf {} +
```
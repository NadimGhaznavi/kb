---
title: "Replace a Space with a Hyphen for All Files in a Directory"
lang: en
locale: en-US
language_name: English
translation_key: kb-replace-a-space-with-a-hyphen-for-all-files-in-a-directory
---

The command below replaces all the spaces in files ending in .mp4 with a hyphen.

```
find . -type f -name "* *.mp4" -exec rename "s/\s/-/g" {} \;
```
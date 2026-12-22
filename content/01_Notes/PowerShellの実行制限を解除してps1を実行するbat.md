---
id: 20250523T09263180
aliases: 
tags:
  - powershell
  - windows
created: 2025-05-23T09:26:31
updated: 2025-08-08T10:05:51
---
- [[PowerShell]]の実行がポリシーで拒否されているときの入力をしてくれる
- [[ChatGPT]]利用

```bat
@echo off
PowerShell -NoProfile -ExecutionPolicy Bypass -Command "Start-Process PowerShell -ArgumentList '-ExecutionPolicy Bypass -File \"%~dp0SystemInfo.ps1\"' -Verb RunAs"
```

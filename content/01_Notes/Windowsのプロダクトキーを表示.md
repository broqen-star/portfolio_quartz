---
id: 20251001T17223883
aliases: []
tags:
  - windows
created: 2025-10-01T17:22:38
updated: 2025-10-01T17:22:38
---
PowerShell で確認できる。
``` powershell
(Get-WmiObject -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey
```
---
id: 20250624T09103530
aliases: []
tags: []
created: 2025-06-24T09:10:35
updated: 2025-08-08T10:05:52
---
SSIから来たすべてのファイル名に病院名が付加されていてわかりにくいので消した。

### 病院名を消して、第ｎ回の部分を末尾につける
置換前：【〇〇病院様】第1回△△WG議事録.pdf
置換後：△△WG議事録_第1回.pdf

```powershell
Get-ChildItem -Path "." -Filter "*.pdf" | ForEach-Object {
    $newName = $_.Name -replace '^【.*?】(第\d+回)(.+?)\.pdf$', '$2_$1.pdf'
    if ($_.Name -ne $newName) {
        Rename-Item -Path $_.FullName -NewName $newName
        Write-Output "Renamed: $($_.Name) -> $newName"
    }
}
```

### 病院名を消す（子階層含め）
置換前：【〇〇病院様】△△
置換後：△△

```powershell
Get-ChildItem -Path "." -Filter "*" -Recurse -File | ForEach-Object {
    $newName = $_.Name -replace '^【.*?】(.+?)$', '$1'
    if ($_.Name -ne $newName) {
        Rename-Item -Path $_.FullName -NewName $newName
        Write-Output "Renamed: $($_.FullName) -> $newName"
    }
}
```

### 病院名を消す（ディレクトリ名、子階層含め）
置換前：【〇〇病院様】△△
置換後：△△

``` powershell
# まずディレクトリ名を深い順にリネーム
Get-ChildItem -Path "." -Recurse -Directory | 
Sort-Object { $_.FullName.Split('\').Count } -Descending | 
ForEach-Object {
    $newName = $_.Name -replace '^【.*?】(.+?)$', '$1'
    if ($_.Name -ne $newName) {
        Rename-Item -Path $_.FullName -NewName $newName
        Write-Output "Renamed DIR: $($_.FullName) -> $newName"
    }
}

# 次にファイル名をリネーム
Get-ChildItem -Path "." -Recurse -File | 
ForEach-Object {
    $newName = $_.Name -replace '^【.*?】(.+?)$', '$1'
    if ($_.Name -ne $newName) {
        Rename-Item -Path $_.FullName -NewName $newName
        Write-Output "Renamed FILE: $($_.FullName) -> $newName"
    }
}
```

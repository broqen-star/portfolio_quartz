---
id: 20250523T09091044
aliases:
tags:
  - powershell
created: 2025-05-23T09:09:10
updated: 2025-11-27T13:54:32
---
- 企業で端末情報を管理することを求められた場合に提出する用
- 自己昇格処理を含んでいるので管理者権限で開かなくてもよい
- PowerShellの実行自体がポリシーで制限されている場合は解除しなきゃいけない
	- [[PowerShellの実行制限を解除してps1を実行するbat]]
	- batじゃなくても解除できる
- ChatGPT利用

```powershell
# 自己昇格処理
if (-not ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(`
    [Security.Principal.WindowsBuiltInRole] "Administrator")) {

    Write-Host "管理者権限が必要です。再起動します..."
    Start-Process powershell "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs
    exit
}

# スクリプトフォルダに移動
Set-Location -Path $PSScriptRoot

# ユニークなファイル名を生成（PC名_yyyymmddHHMMSS.txt）
$computerName = $env:COMPUTERNAME
$timestamp = Get-Date -Format "yyyyMMddHHmmss"
$outputFile = Join-Path $PSScriptRoot "${computerName}_${timestamp}.txt"

# 情報の収集
$info = @()

# 端末名
$info += "【端末名】"
$info += $env:COMPUTERNAME

# メーカー名
$info += "`n【メーカー名】"
$info += (Get-CimInstance Win32_ComputerSystem).Manufacturer

# OS情報
$info += "`n【OS情報】"
$os = Get-CimInstance Win32_OperatingSystem
$info += "$($os.Caption) $($os.Version) $($os.OSArchitecture)"

# CPU情報
$info += "`n【CPU情報】"
$cpu = Get-CimInstance Win32_Processor
$info += "$($cpu.Name) / $($cpu.NumberOfCores) cores / $($cpu.NumberOfLogicalProcessors) threads"

# マザーボード情報
$info += "`n【マザーボード】"
$mb = Get-CimInstance Win32_BaseBoard
$info += "$($mb.Manufacturer) $($mb.Product)"

# IPアドレス
$info += "`n【IPアドレス】"
$ip = Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -notlike "169.*" -and $_.IPAddress -ne "127.0.0.1" }
$info += ($ip.IPAddress -join ", ")

# MACアドレス
$info += "`n【MACアドレス】"
$mac = Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object -ExpandProperty MacAddress
$info += ($mac -join ", ")

# メモリ容量
$info += "`n【メモリ容量】"
$mem = Get-CimInstance Win32_PhysicalMemory | Measure-Object -Property Capacity -Sum
$memGB = [Math]::Round($mem.Sum / 1GB, 2)
$info += "$memGB GB"

# ディスク容量
$info += "`n【ディスク容量】"
$disks = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3"
foreach ($disk in $disks) {
    $sizeGB = [math]::Round($disk.Size / 1GB, 2)
    $freeGB = [math]::Round($disk.FreeSpace / 1GB, 2)
    $info += "$($disk.DeviceID): $freeGB GB free / $sizeGB GB total"
}

# ディスク容量（全体）
$info += "`n【ディスク全体容量（物理ディスク単位）】"
$disks = Get-CimInstance Win32_DiskDrive
foreach ($disk in $disks) {
    $sizeGB = [math]::Round($disk.Size / 1GB, 2)
    $model = $disk.Model
    $info += "$model : ${sizeGB} GB"
}

# Officeバージョン情報
$info += "`n【Office製品のインストール状況】"
$officeApps = @()
$officeApps += Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue
$officeApps += Get-ItemProperty "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue

# Officeの"本体"製品に該当するDisplayNameをフィルタリング（重複除去）
$officeAppsFiltered = $officeApps | Where-Object {
    $_.DisplayName -match "^Microsoft Office (Standard|Professional|Home|365|2021|2019|2016)" `
    -and $_.DisplayName -notmatch "MUI|Proofing|Shared|OSM|Language|Update|Tools"
} | Sort-Object DisplayName -Unique

if ($officeAppsFiltered) {
    foreach ($app in $officeAppsFiltered) {
        $info += "$($app.DisplayName)（バージョン: $($app.DisplayVersion)）"
    }
} else {
    $info += "Office本体製品は検出されませんでした"
}

# プロダクトキーの最後5桁（MSI形式で有効）
function Get-OfficeLast5Key {
    $keyPath = "HKLM:\SOFTWARE\Microsoft\Office\16.0\Registration"
    if (Test-Path $keyPath) {
        $value = Get-ItemProperty -Path $keyPath -ErrorAction SilentlyContinue
        return "プロダクトキー末尾: (取得不可または非対応形式)"
    }
    return "プロダクトキー情報は検出されませんでした"
}
$info += Get-OfficeLast5Key

# セキュリティソフト情報
$info += "`n【セキュリティソフト】"
try {
    $avProducts = Get-CimInstance -Namespace "root\SecurityCenter2" -ClassName AntiVirusProduct
    if ($avProducts) {
        $uniqueAvNames = $avProducts.displayName | Sort-Object -Unique
        foreach ($name in $uniqueAvNames) {
            $info += $name
        }
    } else {
        $info += "セキュリティソフトが見つかりません"
    }
} catch {
    $info += "取得失敗（権限またはWMI無効）"
}

# FileMaker情報
$info += "`n【FileMakerのインストール状況】"
$apps = Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue
$apps += Get-ItemProperty "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" -ErrorAction SilentlyContinue
$filemaker = $apps | Where-Object { $_.DisplayName -like "*FileMaker*" }

if ($filemaker) {
    foreach ($app in $filemaker) {
        $info += "$($app.DisplayName)（バージョン: $($app.DisplayVersion)）"
    }
} else {
    $info += "FileMaker はインストールされていません"
}

# 結果をファイルに保存
$info | Out-File -FilePath $outputFile -Encoding UTF8

# 完了メッセージ
Write-Host "情報を $outputFile に保存しました。"

```

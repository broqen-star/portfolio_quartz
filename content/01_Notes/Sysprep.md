---
id: 20251001T09385787
aliases: []
tags: []
created: 2025-10-01T09:38:57
updated: 2025-10-01T09:38:57
---
Sysprep（System Preparation Tool）
PCの環境を汎用化して複製・展開するための準備をするツール。
[[Windows]]に標準搭載されている。

---

## 使い方

### テンプレートPCを作る

元となるPCをセットアップする
- アプリのインストール、アンインストール
- BitLockerを無効化

BitLocker の状態を確認する
管理者としてコマンドプロンプトを開き、以下を実行
```
manage-bde -status
```
OS ドライブ（通常は C:）が「保護されています」と表示された場合、BitLocker が有効。

BitLocker を一時的に無効化する
```
manage-bde -protectors -disable C:
```

UWP アプリ（Microsoft Store アプリ）をすべて削除する
管理者として PowerShell を開き、以下を実行
```
Get-AppxPackage -Name Microsoft.WidgetsPlatformRuntime | Remove-AppxPackage
```
これは、現在のユーザーにインストールされている Microsoft.WidgetsPlatformRuntime パッケージを取得し、それを削除してる。

```
Get-AppxProvisionedPackage -Online | Where-Object {$_.DisplayName -eq "Microsoft.WidgetsPlatformRuntime"} | Remove-AppxProvisionedPackage -Online
```
これは、Windowsの「プロビジョニング済みパッケージ」（＝新しいユーザーアカウントを作成したときに自動でインストールされるアプリ）から Microsoft.WidgetsPlatformRuntime を探して削除すしてる。
今後新しく作成されるユーザーにもウィジェット機能がインストールされなくなる。

Microsoft.StartExperiencesApp の削除
現在のユーザーからアプリを削除
管理者として PowerShell を開き、以下を実行：
```
Get-AppxPackage -Name Microsoft.StartExperiencesApp | Remove-AppxPackage
```

全ユーザーへのプロビジョニングも解除
```
Get-AppxProvisionedPackage -Online | Where-Object {$_.DisplayName -eq "Microsoft.StartExperiencesApp"} | Remove-AppxProvisionedPackage -Online
```

テンプレートイメージを作成する。
``` 
sysprep /oobe /generalize /shutdown
```

応答ファイルを使って自動で設定を自動化する場合。
```
sysprep /generalize /oobe /shutdown /unattend:C:\Unattend.xml
```

### [[WinPEの起動USBを作る]]

### テンプレートPCのイメージをクローンする

作ったテンプレートPCをクローニングソフトでクローンする。
今回はLiveUSBに入れたWinPEでDISM.exeを利用する。

BIOS画面からbootメディアを選択して起動。
HPの場合はESC連打。

WinPEが起動したら、コマンドラインからイメージファイル（.wim）を作成する。
```
dism /Capture-Image /ImageFile:D:\install.wim /CaptureDir:C:\ /Name:"MyWindowsImage" /Compress:max
```
ImageFileが保存場所、CaptureDirがSysprepを実行したWindowsが入ってるドライブ。

ディスクにパーティションが無かったので、diskpartで作成。
```
diskpart
select disk 0
clean
convert gpt
create partition efi size=100
format fs=fat32 quick
assign letter=H
create partition msr size=16
create partition primary  size=131072
format fs=ntfs quick
assign letter=I
exit
```

DISMでwimを展開。
```
dism /Apply-Image /ImageFile:D:\install.wim /Index:1 /ApplyDir:I:\
```
ImageFileがwimのパス、ApplyDirが展開先のドライブ。

boot構成を修復する。
```
bcdboot C:\Windows /s H: /f UEFI
```
`/s S:` → EFIパーティション（Sドライブ）にブートファイルを作成。
`/f UEFI` → UEFIモードで起動するように構成。

WinPEをシャットダウン。
shutdownコマンドが使えない場合があるので、専用ユーティリティを利用する。
```
wpeutil shutdown
```

クローン先でクローンしたドライブからbootする。




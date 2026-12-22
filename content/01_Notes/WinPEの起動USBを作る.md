---
id: 20251001T18522915
aliases: []
tags: []
created: 2025-10-01T18:52:29
updated: 2025-10-01T18:52:29
---
WinPEの起動用USB作り方。

---

- WindowsADK、WindowsPEアドオンをインストール
    - [Windows ADK のダウンロードとインストール \| Microsoft Learn](https://learn.microsoft.com/ja-jp/windows-hardware/get-started/adk-install)
- 「展開およびイメージング ツール環境」を管理者権限で開く
    - 作業フォルダ作成
        - `copype amd64 C:\WinPE_amd64`
    - USBへ書き込む
        - `MakeWinPEMedia /UFD C:\WinPE_amd64 P:`
---
id: 20250517T16470386
aliases:
tags:
  - linux
  - windows
created: 2025-05-17T16:47:03
updated: 2026-05-21T11:26:31
---

**初回設定**
- Windowsの機能を有効化する
	- Linux用Windowsサブシステム
	- [[Hyper-V]]
		- 不要かも
	- ハイパーバイザープラットフォーム を有効化する
		- 不要かも
	- `wsl --update`
		- `wsl --update --web-download` だとMSStoreを経由しない為セッション云々を回避できる
	- 再起動が必要
- [[PowerShell]] に `wsl --install`
- 再起動が必要
- Microsoft StoreからUbuntuダウンロード
- Ubuntu起動
	- ユーザとパスワードを入力

**消すとき（初期化とかのため）**
- `wsl --list`
    - インストールされてる環境一覧を閲覧できる。
- `wsl --unregister Ubuntu`
    - デフォルトは `Ubuntu` なのでこれで良いと思われる。必要に応じて引数を変更する。

**再度wslにUbuntuを入れる**
- `wsl --install`

オフラインインストール
[WSL2のUbuntu24.04をオフライン・インストール #WSL2 - Qiita](https://qiita.com/duelist2020jp/items/5e4985de5ece96ff24d0)



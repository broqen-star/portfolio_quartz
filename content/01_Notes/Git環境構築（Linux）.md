---
id: 20250609T10165427
aliases:
tags:
  - git
  - linux
created: 2025-06-09T10:16:54
updated: 2025-09-04T14:38:48
---
- [[gitのデフォルトブランチ名をmainにする]]
- ユーザー登録
    - git config --global user.email "you@example.com"
    - git config --global user.name "Your Name"
- SSHキーがあるか確認
	- ls ~/.ssh/id_rsa.pub ~/.ssh/id_ed25519.pub
- SSHキー作成
	- ssh-keygen -t ed25519 -C "your_email@example.com"
- 公開鍵の中身をGitHubにアップロード
	- cat ~/.ssh/id_ed25519.pub
		- 中身をすべてコピペ
- ssh -T git@github.com
	- メッセージが表示されたらOK
		- Hi (account名)! You've successfully authenticated, but GitHub does not provide shell access.

[[Git環境構築（Windows）]]

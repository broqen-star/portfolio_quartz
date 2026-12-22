---
id: 20250517T17035486
aliases:
tags:
  - obsidian
  - git
  - windows
created: 2025-05-17T17:03:54
updated: 2026-05-22T16:46:29
---

[GitとGitHubの使い方を徹底解説 - Qiita](https://qiita.com/renesisu727/items/248cb9468a402c622003)

- Windows版Gitインストール
- [[gitのデフォルトブランチ名をmainにする]]
- 鍵生成
	- cd ~/.ssh
	- ssh-keygen -t rsa
		- 保存場所を聞かれるけどデフォでOK
		- パスフレーズ聞かれるけどデフォでOK
	- GitHubに秘密鍵の中身をアップロード
		- [Sign in to GitHub · GitHub](https://github.com/settings/ssh)
		- 以下のコマンドでファイルの中身をクリップボードにコピー
			- $ pbcopy < ~/.ssh/id_rsa.pub (Mac)  
			- $ cat id_rsa.pub | clip (Windows)
		- 鍵の名前を付けてクリップボードから貼り付けてアップロード
	- ssh -T git@github.com
		- なんかエラー出るかもだけどyes
		- メッセージが表示されたらOK
			- Hi (account名)! You've successfully authenticated, but GitHub does not provide shell access.
	- OSにメールアドレスと名前を登録
		- git config --global user.name 'user_name'
		- git config --global user.email 'user@example.com'
		- 登録確認のコマンド
			- git config user.name
			- git config user.email


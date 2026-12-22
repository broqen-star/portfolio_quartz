---
id: 20250518T09134882
aliases:
tags:
  - obsidian
  - git
  - android
created: 2025-05-18T09:13:48
updated: 2026-06-02T10:29:00
---
- [[ObsidianをGitHubと連携させる]]を済ませておく
	- PC側のObsidianのインストール
	- PC側のObsidianでコミュニティプラグイン「Git」のインストール
	- Obsidian同期用のgitリポジトリの作成
- GithubでPersonal access tokenを発行する
	- GitHubにログイン
	- Settings > Developper settings
	- Personal access tokens -> Fine grained tokens
	- Generate new token
	- token nameを適当に入力
		- （例：obsidian-git-for-Android)
	- Repository access で Only select repositoriesにチェック、同期用のリポジトリ選択
	- Permissions > Repository permissions >Contents を Access:Read and write に変更
	- Generate token
	- tokenをコピーして保管
		- tokenは再表示不可
		- 再生成は可能
- スマホにObsidianインストール
	- Create new vault
		- Vault nameは適当
	- Gitプラグインの設定
		- サイドメニューから設定
			- Options > Community pluguins
			- Turn on community plugins
			- Browse から Git を検索してinstall、Enable
			- Authenication/commit auther セクションで username と Personal access token を入力
			- Auther name for commit と Auther email for commit を入力
				- clone には不要、push時に必要になる
	- Git Clone
		- Open command palette
		- Git: Clone an existing remote repo
			- Enter remote URL に HTTPS git URL を入力
				- GitHubリポジトリの Code > HTTPS からコピー
			- Enter directory for clone, It needs to be... にディレクトリ指定
				- 無指定でOK
			- Does your remote repo contain a .obsidian... 
				- .obsidianフォルダは管理しないからNoにしてる
				- Yesの場合、上書きするか聞かれる
			- Specify depth of clone. Leave empty for full は無指定でOK
	- Git push
		- Source control メニューを開く
			- アイコンごとの機能
				- プラス：add
				- チェック：commit
				- 上矢印：push
		- Command paletteでも可能
 - コンフリクトが起きたら
	- リモート側に強制上書き
		- git fetch origin
		- git reset --hard origin/main

[スマホのObsidianをGitで同期(2024.11)](https://zenn.dev/ishikawa096/articles/158246fc5a5d62)
[スマホ上のObsidian git でコンフリクトが起きちゃったときの対応 \#Android - Qiita](https://qiita.com/masakaritarou/items/b5ed295b803f2c853274)
[\[git\]操作時にdetected dubious ownership in repositoryが発生するようになった \#Git - Qiita](https://qiita.com/nekotouma0114/items/5206607584ccef5fb6b5)
#Obsidian 

[[termux]]で操作するときはsshでpullやpushできるが、remote-url をsshにするとObsidian側で使えなくなるためPAT利用が望ましい。

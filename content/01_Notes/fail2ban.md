---
id: 20260901T11443842
aliases: []
tags: []
created: ""
updated: ""
---
[[Python]]で実装されている[[オープンソース]]のセキュリティツール。

システムが出力するログファイルを基にフィルターを適用し、ログイン失敗回数などの条件により不正とみなされるIPアドレスを検出して、ファイアウォールのルールを自動的に更新する。


[5分で理解するfail2ban #Linux - Qiita](https://qiita.com/Brutus/items/28f4dc2054ad7de54e73)


## 入れ方

インストールして有効化
```
sudo apt install fail2ban
sudo systemctl enable --now fail2ban
```

状態確認
```
sudo fail2ban-client status
sudo fail2ban-client status sshd  # デフォルトのフィルタ設定と、BAN状況確認
```


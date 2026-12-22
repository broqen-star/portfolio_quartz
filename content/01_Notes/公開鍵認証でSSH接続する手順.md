---
id: 20260511T18465330
aliases: []
tags: []
created: 2026-05-11T18:46:54
updated: 2026-05-11T18:49:29
---
`id_rsa.pub` を SSH SCP で送信。
```
scp ~/.ssh/ubuntu-test/id_rsa.pub [user名]@[ipアドレス]:.ssh
[user名]@[ipアドレス]'s password: 
id_rsa.pub                   100%  583    54.8KB/s   00:00 
```

authorized_keysの末尾に追記
```
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
```

[Linux(Ubuntu)へ公開鍵認証でSSH接続する手順と仕組み](https://zenn.dev/shimiyu/articles/08d7a4fb6fee76)

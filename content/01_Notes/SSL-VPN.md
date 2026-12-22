---
id: 20260805T11264505
aliases: []
tags: []
created: ""
updated: ""
---
[[インターネットVPN]]の一つ。
[[TLS]]の暗号化を利用して通信する。

[SSL-VPNとは](https://www.infraexpert.com/study/security8.html)

- TCP（TLS）の中にTCP（元のプロトコル）が入れ子になる
    - TCP over TCP問題
- **リモートアクセスVPN**(在宅勤務者・外出先からの接続)でよく使われる
- トンネルモードとクリップレスモード(Webブラウザ型)がある
- ポート443(HTTPSと同じ)を使うため、ファイアウォールに阻まれにくい
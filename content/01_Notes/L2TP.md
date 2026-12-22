---
id: 20260805T11370743
aliases:
tags: []
created: ""
updated: ""
---
パケットをカプセル化する[[ネットワークプロトコル|プロトコル]]。
[[IPsec]]と組み合わせることで[[VPN]]接続を行う。

[Layer 2 Tunneling Protocol - Wikipedia](https://ja.wikipedia.org/wiki/Layer_2_Tunneling_Protocol)


[[IPsec]]が機器単位でのVPN接続を提供できなかった。
L2TPのユーザー認証機能を利用することで、IDとパスワードによる個人の認証が行える。
接続時に必要な情報は、事前共有鍵、ID、パスワード。

IPsec IKEv2にはIDとパスワードの認証が組み込まれているため、L2TPでなければいけないケースはそんなにない。

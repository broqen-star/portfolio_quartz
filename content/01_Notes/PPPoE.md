---
id: 20260805T09200476
aliases: []
tags: []
created: ""
updated: ""
---
[[ISP]]と家庭用[[ルーター]]間の通信を確立するためのプロトコル。
イーサネットという共有可能な媒体の上に、1対1の仮想的な専用線(セッション)を作る。


[【初心者でも分かる】PPPoE方式とIPoE方式の違いとメリット｜ICT Digital Column　【公式】NTTPCコミュニケーションズ](https://www.nttpc.co.jp/column/network/pppoe_ipoe.html)
[PPPoEとは - IT用語辞典 e-Words](https://e-words.jp/w/PPPoE.html)

---

ユーザーIDとパスワードによる認証を行う。
ISPとの契約時にIDとパスワードが通知されるので、それを接続する機器（ほとんどの場合ルーター、PC1台のみ直結する場合はPC）に入力して認証を行う。認証が成功すると、ISPのサーバーからグローバルIPを1つ受け取る。以降の通信はISPが[[BAS]]を経由して通信される

BASでセッション管理をする都合上、NTTではセッションを2つまでとしている。



[[インターネット]]

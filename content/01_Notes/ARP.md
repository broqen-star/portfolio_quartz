---
id: 20250625T08295917
aliases:
tags:
  - network
  - glossary
created: 2025-06-25T08:29:59
updated: 2025-09-04T14:38:18
---
ARP（Address Resolution Protocol）
IPアドレスからMACアドレスを調べる仕組み

- PC（A）がPC（B）にデータを送りたい  
	- BのMACアドレスは知らない。IPアドレスはわかっている。
- AはLAN内に **ARPリクエスト** をブロードキャスト
    - 「192.168.1.200って誰？」
- 対象のPC（B）が **ARPリプライ** で応答
    - 「はい、それ私。MACアドレスは xx:xx:xx:xx:xx:xx です」
- Aはその情報を **ARPテーブル** にキャッシュして次回から使う。


[ARPの仕組みについて(リクエスト,リプライ,キャッシュ)](https://zenn.dev/masahiro_toba/articles/bef21eb54c4d8a)
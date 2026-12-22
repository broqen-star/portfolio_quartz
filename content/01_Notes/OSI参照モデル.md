---
id: 20250929T08585583
aliases: []
tags:
  - network
created: 2025-09-29T08:58:55
updated: 2025-09-29T08:58:55
---
ネットワーク標準規格として用いられる通信のモデル。
コンピュータネットワークに求められる機能（通信機能）を7階層の構造に分割し定義したもの。

![[Pasted image 20250929085949.png]]

| 層   | 名称                                                                      | 規格（プロトコル）               | 概要                        | 利用例                |
| --- | ----------------------------------------------------------------------- | ----------------------- | ------------------------- | ------------------ |
| 7層  | [アプリケーション層](https://www.itmanage.co.jp/column/osi-reference-model/#l7)  | HTTP,FTP,DNS,SMTP,POPなど | 個々のアプリケーション               | www,メール            |
| 6層  | [プレゼンテーション層](https://www.itmanage.co.jp/column/osi-reference-model/#l6) | SMTP,FTP,Telnetなど       | データの表現形式                  | HTML               |
| 5層  | [セッション層](https://www.itmanage.co.jp/column/osi-reference-model/#l5)     | TLS,NetBIOSなど           | 通信手段                      | HTTPS              |
| 4層  | [トランスポート層](https://www.itmanage.co.jp/column/osi-reference-model/#l4)   | TCP,UDP,NetWare/IPなど    | エンド間の通信制御                 | TCP,UDP            |
| 3層  | [ネットワーク層](https://www.itmanage.co.jp/column/osi-reference-model/#l3)    | IP,ARP,RARP,ICMPなど      | データを送る相手を決め  <br>最適な経路で送信 | IP                 |
| 2層  | [データリンク層](https://www.itmanage.co.jp/column/osi-reference-model/#l2)    | PPP,Ethernetなど          | 隣接する機器同士の通信を実現            | Ethernet           |
| 1層  | [物理層](https://www.itmanage.co.jp/column/osi-reference-model/#l1)        | RS-232,UTP,無線           | 物理的な接続、電気信号               | UTPケーブル,光ファイバーケーブル |

[OSI参照モデルとは？TCP/IPとの違いを図解で解説 \| ITコラム｜アイティーエム株式会社](https://www.itmanage.co.jp/column/osi-reference-model/)

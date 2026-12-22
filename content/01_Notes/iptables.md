---
id: 20250725T11450311
aliases:
tags:
  - linux
  - iptables
  - network
created: 2025-07-25T11:45:03
updated: 2025-08-29T11:44:37
---
ファイアウォールとルータとしての機能を兼ね備えたパケットフィルタ。
Linuxには基本搭載されている。
FWサーバやルーティングサーバとして使うときに利用。
再起動しても設定を残したいときは [[iptables-persistent]] を利用する。


iptables -> Tables -> Chains -> Rules
![[Pasted image 20250725133754.png]]

[iptablesの基本的な使い方 #iptables - Qiita](https://qiita.com/dtanimoto00/items/1d0a9b02867add646ea5)
[iptablesの設定方法 — さくらの VPS マニュアル](https://manual.sakura.ad.jp/vps/support/security/iptables.html)
[【Linux】iptablesについて #Security - Qiita](https://qiita.com/quinaeng/items/04675ac5e448472d054d)
[iptablesの仕組みを図解 - Carpe Diem](https://christina04.hatenablog.com/entry/iptables-outline)

---

## Chain
### INPUT
- 自身へのアクセスを管理

### FORWARD
- ルーティングを管理
- `sysctl -w net.ipv4.ip_forward=1` を有効化しないとOS側で規制される
- 宛先が自分以外のパケットに適用
- デフォルトポリシーをACCEPTにすると異なるセグメント間の通信を全許可する
    - デフォルトポリシーはDROP推奨。Ruleに必要分だけをACCEPTで追加した方が良い

### OUTPUT
- 自身からのアクセスを管理
- 基本的にはACCEPTでよさそう

---

## コマンドメモ

### 設定閲覧
ルールを番号付きで閲覧
-v : バイト数・パケット数を表示
-n : IPアドレスやポート番号を名前解決せずに表示（高速化）
--line-numbers : 行番号を表示（削除編集が便利）
```bash
sudo iptables -L INPUT -v -n --line-numbers
sudo iptables -L FORWARD -v -n --line-numbers
sudo iptables -t nat -L POSTROUTING -v -n --line-numbers
```

### 設定削除
ルールを行番号で削除
```bash
sudo iptables -D INPUT [番号]
sudo iptables -D FORWARD [番号]
sudo iptables -t nat -D POSTROUTING [番号]
```

### 設定をすべてリセット
```bash
sudo iptables -F
sudo iptables -t nat -F
sudo iptables -X
```

### 標準のFWをすべて許可
```bash
sudo iptables -P FORWARD ACCEPT
sudo iptables -P INPUT ACCEPT
sudo iptables -P OUTPUT ACCEPT
```

### ループバック許可と既存接続・関連応答を許可
全部DROP設定したとき、ローカルプロセスの通信（loインターフェース）とDNSやHTTP通信を使えるようにする
```bash
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

### 保存・復元
```bash
sudo iptables-save > /etc/iptables/rules.v4
sudo sh -c "iptables-save > /etc/iptables/rules.v4" # permissionを回避
sudo iptables-restore < /etc/iptables/rules.v4
```



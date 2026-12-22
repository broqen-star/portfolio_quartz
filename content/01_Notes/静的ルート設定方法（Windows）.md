---
id: 20250729T10070966
aliases: 
tags:
  - windows
  - network
created: 2025-07-29T10:07:09
updated: 2025-08-08T19:09:27
---
Windowsにおける[[静的ルート]]の設定方法
管理者権限のコマンドプロンプトから操作

---

## コマンド例

### ルート追加
route add {IP範囲} mask {[[サブネット]]} {ゲートウェイアドレス}
```
route add 192.168.100.0 mask 255.255.255.0 192.168.10.1
```

### ルート追加（永続）
route -p add {IP範囲} mask {[[サブネット]]} {ゲートウェイアドレス}
```
route -p add 192.168.100.0 mask 255.255.255.0 192.168.10.1
```

### ルート一覧
```
route print
```

### ルート削除
route delete {IP範囲}
```
route delete 192.168.100.0
```
---
id: 20260416T11431092
aliases: []
tags: []
created: 2026-04-16T11:43:12
updated: 2026-04-16T11:43:38
---
LinuxのNTP同期サービス。

---

```
# 1. chrony の設定ファイルを編集
sudo vi /etc/chrony.conf

# 以下のように server 行を追加または変更：
server ntp.example.com iburst

# 2. chronyd を再起動
sudo systemctl restart chronyd

# 3. 同期状態を確認
chronyc tracking

# NTP サーバーとの同期状況を見る
chronyc sources -v
```
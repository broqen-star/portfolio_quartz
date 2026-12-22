---
id: 20261201T11210150
aliases: []
tags: []
created: ""
updated: ""
---
[[iptables]] と [[iptables-persistent]] を使っているときの設定変更、反映方法。

---

``` bash
# 現在の設定を確認
sudo iptables -L -n -v --line-numbers

# iptablesのルールを編集
sudo nano /etc/iptables/rules.v4

# 構文チェック
sudo iptables-restore --test /etc/iptables/rules.v4

# サービス経由でiptablesの反映
sudo netfilter-persistent reload

# 変更の反映状態を確認
sudo iptables -L -n -v --line-numbers

# Docker 利用中はサービスの再起動をしてiptablesを構築し直す
sudo systemctl restart docker

# 変更の反映状態を確認
sudo iptables -L -n -v --line-numbers
```


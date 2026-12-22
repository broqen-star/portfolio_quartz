---
id: 20261127T17544617
aliases: []
tags: []
created: ""
updated: ""
---
[[iptables]] の設定を再起動後も永続化させるために利用する。
[[Docker]]を利用している環境では自動でiptablesが生成されるため、何も考えずに `netfilter-persistent save` してはいけない。

設定ファイルは `/etc/iptables/rules.v4` と `/etc/iptables/rules.v6` が読み込まれる。


[iptables-persistent / netfilter-persistent を理解する - j3iiifn’s blog](https://j3iiifn.hatenablog.com/entry/2019/05/04/193428)
[iptablesを使った簡単なファイアウォール設定方法 #Ubuntu - Qiita](https://qiita.com/ohtsuka-shota/items/7e168e7507d60ff6fd0f)
---
id: 20260828T15281525
aliases: []
tags: []
created: ""
updated: ""
---
Domain Name System
ドメイン名とIPアドレスを紐付けする仕組み。名前解決とも呼ばれる。
ここのサーバーに問い合わせると、名前に対するIPアドレスを教えてくれる。


前方が子、後方が親。
例えば、`web.department.company.internal` という名前で解決できるサーバーがあるとき、下記のように指定される。
上位DNSに `web.department.company.internal` を登録して直接解決することもできるが、 `company.internal` を管理するDNSサーバを用意して、ゾーン配下をまとめて管理させると楽。
- `web` : サーバー名
- `department` : サブドメイン
- `company.internal` : ゾーン


[インターネット10分講座 DNS - JPNIC](https://www.nic.ad.jp/ja/newsletter/No22/080.html)
[DNSとは｜「分かりそう」で「分からない」でも「分かった」気になれるIT用語辞典](https://wa3.i-3-i.info/word1287.html)


[[よく使うパブリックDNS]]

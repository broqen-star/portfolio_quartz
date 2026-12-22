---
id: 20261119T12532635
aliases: []
tags: []
created: ""
updated: ""
---
[[VNC]]互換のPCリモート操作ソフト。
ネットワーク経由でほかのPCのデスクトップ画面を表示して操作が可能。


設定が `ultravnc.ini` に書いてある。
パスワードは共通の方法で暗号化されているので、暗号化した文字列がわかれば復号可能。

サンプルコード
``` shell
echo -n "16バイトの文字列" | xxd -r -p | \
openssl enc -des-ecb -d -nopad -K e84ad660c4721ae0 \
-provider legacy -provider default | xxd
```


[「UltraVNC」PCリモート操作ソフト - 窓の杜](https://forest.watch.impress.co.jp/library/software/ultravnc/)
[Home - UltraVNC VNC OFFICIAL SITE, Remote Desktop Free Opensource](https://uvnc.com/)

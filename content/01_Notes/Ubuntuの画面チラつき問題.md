---
id: 20260915T15125477
aliases: []
tags: []
created: ""
updated: ""
---
Ubuntuを入れたDELL Inspiron 13 7000で、内蔵画面がちらついていた。
マウスカーソルを動かすと特に目立つ。

原因はIntel GPUの省電力機能 PSR（Panel Self Refresh）。
画面に変化がない間は描き直しをサボる仕組み。カーソルを動かすと「サボり」と「描き直し」が高速に切り替わり、ちらつきとして見えていた。


## 対応内容

`sudo nano /etc/default/grub` でファイルを開く。
該当行を `GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_psr=0"` に変更。
Ctrl + O → Enter で保存、Ctrl + X で終了。
sudo update-grub を実行して再起動。

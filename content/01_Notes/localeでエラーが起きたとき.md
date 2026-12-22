---
id: 20260407T17413757
aliases: []
tags: []
created: 2026-04-07T17:41:38
updated: 2026-04-07T18:02:45
---
Rocky Linux をインストールした際に発生。
`Failed to set locale, defaulting to C.UTF-8`と表示されてる。


---

## 対応方法

とりあえず英語ロケールに設定する。

利用可能なロケールの表示
`localectl list-locales | grep en_US`

ロケールのインストール
`sudo dnf install glibc-langpack-en`

下記コマンド
`sudo localectl set-locale LANG=en_US.UTF-8`


---


[localeでエラーが起きた時対応 #Linux - Qiita](https://qiita.com/yugo-yamamoto/items/5ec26e3b32d6ea25a612)
[CentOS 8で「ロケールの設定に失敗し、C.UTF-8にデフォルト設定されました」を修正する方法](https://linux-jp.org/?p=1284)

---
id: 20260527T10060485
aliases: []
tags: []
created: 2026-05-27T10:06:05
updated: 2026-05-27T10:11:29
---
[[Linux]]のコマンド。
基本はファイルの中の「文字列(パターン)」が含まれている行を表示する。

[【必須】grepコマンドを使いこなす #Linux - Qiita](https://qiita.com/yagiryu/items/6128ad998560510be5de)


基本
```
$ grep [オプション] 文字列 ファイル名
```

errorという文字がある全ファイルを抽出する
```
$ grep error ./*
```


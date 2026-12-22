---
id: 20251111T13254971
aliases: []
tags: []
created: 2025-11-11T13:25:49
updated: 2025-11-25T19:59:49
---
ファイルアーカイブ（圧縮ファイル）の形式の一つ。
Linuxでは同じ名前のコマンドで操作できる。

`.tar` でアーカイブ化したものを `.gz` 形式で圧縮している。


---

## 圧縮
代表的なオプション
- c : 新しいアーカイブを作成 (create)
- v : 進行状況を表示 (verbose)
- f : ファイル名を指定 (file)
- z : gzip で圧縮
- j : bzip2 で圧縮
- J : xz で圧縮

例
```
tar -cvzf archive.tar.gz target_directory/
```


## 解凍
代表的なオプション
- x : アーカイブを展開 (extract)
- v : 進行状況を表示
- f : ファイル名を指定
- z : gzip 解凍
- j : bzip2 解凍
- J : xz 解凍

例
```
tar -xvzf archive.tar.gz
```


[[Linux]]


[tar - Wikipedia](https://ja.wikipedia.org/wiki/Tar)
[.tar.gz【拡張子】とは｜「分かりそう」で「分からない」でも「分かった」気になれるIT用語辞典](https://wa3.i-3-i.info/word12942.html)
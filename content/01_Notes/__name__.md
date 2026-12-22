---
id: 20250609T15080960
aliases:
tags:
  - python
  - syntax
created: 2025-06-09T15:08:09
updated: 2026-04-21T13:01:34
---
モジュール、クラス、関数が持っている属性。
基本的にはモジュール名（.pyを除いたファイル名）

直接実行したモジュール内での __name__ の中身は '__main__' になる。
importしたモジュール、クラス、関数はそれぞれの名前になる。
[if \_\_name\_\_ == '\_\_main\_\_' #Python - Qiita](https://qiita.com/dev-satoshi/items/217be58e94a046949edf)

`__name__ == '__main__'`
でトップレベル環境かどうかを確認できる
[\_\_main\_\_ --- トップレベルのコード環境 — Python 3.13.13 ドキュメント](https://docs.python.org/ja/3.13/library/__main__.html)

[[Python]]
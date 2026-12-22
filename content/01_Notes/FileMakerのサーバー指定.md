---
id: 20251218T08273836
aliases: []
tags:
  - file_maker
created: 2025-12-18T08:27:39
updated: 2025-12-18T08:32:07
---
もともとの指定が`fmnet:/*/[FileName]`だったけど、これだとうまく指定できなくなる問題があった。
これを改善するために、IPを直接指定する方法。

---

1. ファイル > 管理 > 外部データソースを開く
2. 該当DBを選択して編集
3. 探索パスの一覧が表示されるので、一番上に`fmnet:/[IPAddress]/[FileName]`を追加する。
    - `IPAdress`はサーバーのIPアドレスを直接指定する。

---

[FileMaker データソースの編集 \| Claris FileMaker Pro ヘルプ](https://help.claris.com/ja/pro-help/content/editing-external-data-sources.html)
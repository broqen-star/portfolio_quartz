---
id: 20260817T11282566
aliases: []
tags: []
created: ""
updated: ""
---
よく使うものをまとめる。

[Gitコマンド早見表 #GitHub - Qiita](https://qiita.com/kohga/items/dccf135b0af395f69144)

---


`git clone [URL]`
リポジトリをクローンする。


`git statu `
ローカルファイルの変更状態を見る。


`git add [ファイル名]`
ファイルをステージング。


`git add .`
すべてのファイルをステージング。


`git restore --staged [ファイル名]`
ステージングを取り消し。


`git commit -m " [メッセージ] "`
メッセージをつけてコミット。


`git branch`
ブランチ一覧を見る。


`git checkout [ブランチ名]`
ブランチを移動する。


`git checkout -b [ブランチ名]`
ブランチを作って、そのブランチに移動。
ブランチ名はケバブケース（ハイフン区切り）が一般的。
接頭辞
- `feature/` : 新機能
- `bugfix/` : 通常修正
- `hotfix/` : 緊急修正
- `refactor/` : リファクタリング


`git push`
現在のブランチを対応するリモートリポジトリにpushする。


`git push origin -u [ブランチ名]`
現在のブランチ名でリモートリポジトリに新規pushする。



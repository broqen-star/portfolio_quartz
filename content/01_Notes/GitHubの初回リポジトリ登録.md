---
id: 20260710T10210644
aliases: []
tags:
  - git
created: ""
updated: ""
---
ローカルにあるプロジェクトを[[GitHub]]に初回登録する方法。


---


[[GitHub]]でリポジトリを新規作成。
名前つけるだけでほかはそのまま。

SSH接続用のURLをコピー。

ローカルリポジトリを作成。
```
git init
git add .
git commit -m "init"
```

リモートリポジトリの登録
```
git remote add origin [さっきコピーしたSSHのURL]
```

間違えたときの削除
```
git remote remove origin
```

mainブランチに切り替え
```
git branch -M main
```

リモートに初回push
```
git push -u origin main
```
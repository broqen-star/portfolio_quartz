---
id: 20251116T18494830
aliases: []
tags:
  - git
created: 2025-11-16T18:49:48
updated: 2025-11-16T18:49:48
---
現代はmainが主流。
masterは `master/slave` という主従関係を連想させるため、中立的なmainを使おうという流れがあった。
Windows環境だとmasterになってることが多い。

```
git config --global init.defaultBranch main
```

upstreamブランチが設定されていないとエラーが出る対応。
master（古い標準ブランチ名）だと出ないことが多い。
```
git push --set-upstream origin main
```

---

手動で変更する場合
```
git branch -M main
```
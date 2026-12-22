---
id: 20251126T13252265
aliases: []
tags: []
created: 2025-11-26T13:25:23
updated: 2025-11-26T15:36:32
---
[Windows環境のGitの自動改行コード変換（autocrlf）はtrueが基本 #Git - Qiita](https://qiita.com/jun1s/items/739a01f381085b68f170)
[Git の core.autocrlf と .gitattributes の考え方](https://zenn.dev/tazzae999jp/articles/831bd6cf6cc4f0)

git config core.autocrlf
git config --global core.autocrlf


---

LFとCRLFが勝手に変換されるのを防ぐには `.gitattributes` に下記設定。
``` .gitattributes
* text=auto eol=lf
```

[もう迷わない .gitattributes で改行コードを統一 #Git - Qiita](https://qiita.com/Yossy_Hal/items/6fe2d14cddd6e16796d7)


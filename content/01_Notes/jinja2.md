---
id: 20250609T15091362
aliases:
tags:
  - jinja2
  - python
created: 2025-06-09T15:09:13
updated: 2026-04-21T13:00:19
---
## 概要
[[Python]]で利用できるHTMLテンプレートエンジン。
[Pallets](https://palletsprojects.com/projects/jinja/)

## 文法
- ステートメント：`{% ... %}`
	- 条件
		- `{% if ... %}`
		- `{% endif % }`
	- 繰り返し
		- `{% for item in items %}`
		- `{% endfor %}`
	- テンプレートを挿入
		- `{% include "ファイル" %}`
	- テンプレートの継承
		- 継承元テンプレート
			- 外側html
				- `{% block title %}`
				- ここに継承先htmlが挿入される
				- `{% endblock %}`
				- 外側html
		- 継承先
			- `{% extends "親ファイル" %}`
				- `{% block title %}`
				- ここに書いたhtmlが挿入される
			- `{% endblock %}`
	- マクロ
		- 引数付きでテンプレートを呼び出す。
			- マクロテンプレート
				- `{% macro input_field(name, label) %}`
				- `{% endmacro %}`
			- 継承先
				- `{% import "macros.html" as macros %}`
				- `{ macros.input_field('username', 'ユーザー名') }}`
				- `{ macros.input_field('email', 'メールアドレス') }}`

- 印刷：`{{ ... }}`
	- 変数展開
		- `{{ item }`
	- フィルター
	- すべて大文字変換
		- `{{ message|upper }}`
	- 小数丸め
		- `{{ price|round(2) }}`
	- etc

- コメント：`{# ... #}`

## 関連リンク
[Jinja2を使ったテンプレート記法メモる](https://zenn.dev/slowman/articles/40f1a822bccc5e)
[Jinjaテンプレートの書き方をがっつり調べてまとめてみた。 #Python - Qiita](https://qiita.com/simonritchie/items/cc2021ac6860e92de25d)

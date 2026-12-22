---
id: 20250609T12283796
aliases:
tags:
  - python
created: 2025-06-09T12:28:37
updated: 2026-04-21T13:32:38
---
[[Python]](3.5移行)標準搭載の仮想環境ツール
他にpipenv、virtualenvがある
Python標準搭載、基本はこれ使っとけばok

---

## 使い方
- 仮想環境作成
	- `cd [workdir]`
	- `python -m venv .venv`
- activate（有効化）
	- Windows
		- `.venv\Scripts\Activate`
	- Linux, Mac
		- `. .venv/bin/activate`
		- `source .venv/bin/activate`
- deactivate（無効化）
	- `deactivate`
- パッケージのインストール
	- `pip install pytest`
	- requirements.txtからインストールする場合
		- `pip install -r requirements.txt`
- パッケージの共有
	- `pip freeze > requirements.txt`

## 参考リンク
- https://qiita.com/futakuchi0117/items/6030458a96f62cb64d37
- https://qiita.com/shun_sakamoto/items/7944d0ac4d30edf91fde

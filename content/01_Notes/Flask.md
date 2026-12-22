---
id: 20250611T13162903
aliases:
tags:
  - python
  - webシステム
  - flask
  - backend
  - web-framework
created: 2025-06-11T13:16:29
updated: 2025-09-01T14:16:34
---
## 概要
[Welcome to Flask — Flask Documentation (3.1.x)](https://flask.palletsprojects.com/en/stable/)
- Python軽量Webアプリフレームワーク
	- 軽量、拡張性高い、学習コスト低い
	- いろんなものを詰め込もうとすると結局フルスタックで良くね？になる

## チュートリアル
### インストール
`pip install flask`

### アプリ実行
`flask --app ファイル名 run`
app.pyまたはwsgi.pyという名前なら`--app`不要

### HelloWorld

```python
from flask import Flask
app = Flask([_name])
@app.route("/")
def helloworld():
    return "Hello, World!"
```


### ルーティング

```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        return dothelogin()
    else:
        return showthelogin_form()
```

以下の書き方もできる
`@app.get('/login')`
`@app.post('/login')`

### url_for()
引数に関数（エンドポイント）名を受け付け、URLに変換する。
第2引数以降、好きな数だけキーワード引数を受け付ける。
不明なパラメータは`?key=value`になる。

```python
print(urlfor('index'))
print(urlfor('login', next='/'))
print(url_for('profile', username='John Doe'))
```

- 静的ファイルへのURL
	- /static フォルダを作成し、`statc`エンドポイント名で利用する
		- `url_for('static', filename='style.css')`

### render_template()
[[jinja2]]テンプレートエンジンでテキストファイルを生成。
/templates フォルダからテンプレートファイル名を指定、キーワード引数で変数を渡す。
`def hello(name=None):`
`    return render_template('hello.html', name=name)`

他のPythonWebフレームワーク
[[Django]]
[[FastAPI]]

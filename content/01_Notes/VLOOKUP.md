---
id: 20251027T10405682
aliases: []
tags:
  - excel
created: 2025-10-27T10:40:56
updated: 2025-10-27T10:40:56
---
DBの[[外部結合]]っぽいことができる。
検索値で2つのテーブルを紐付けして、検索条件に一致した行の列番号のセルを取得する。
[VLOOKUP 関数 - Microsoft サポート](https://support.microsoft.com/ja-jp/office/vlookup-%E9%96%A2%E6%95%B0-0bbc8083-26fe-4963-8ab8-93a18ad188a1)

---

## 引数
- 検索値
- 検索範囲
- 列番号
    - 先頭列を1としたときの番号
- 近似一致
    - true : 近似一致
    - false : 完全一致

## 使い方
```vb
=VLOOKUP(B2,テーブルB範囲,2,FALSE)
```


## 空白が数値の`0`になってしまう場合
```vb
=IF(VLOOKUP(A2, B2:C10, 2, FALSE)="", "", VLOOKUP(A2, B2:C10, 2, FALSE))
```

---
id: 20260511T09202197
aliases: []
tags: []
created: 2026-05-11T09:20:23
updated: 2026-05-11T09:23:00
---
右クリックできなかったり、コピペできなかったりする制限を解除するためのjs。
ブラウザのコンソールに入力すると使えるようになる。

---

**ブラウザで右クリックを解除する**

```
document.oncontextmenu = function(){ return true; }
document.body.oncontextmenu = function(){ return true; }
document.getElementsByTagName('html')[0].oncontextmenu = function(){ return true; }
```


**範囲選択可能にする**

```
const css = '* { user-select: auto !important; -webkit-user-select: auto !important; }';
const style = document.createElement('style');
style.innerHTML = css;
document.head.appendChild(style);
```

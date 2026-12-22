---
id: 20250603T15360008
aliases: 
tags:
  - javascript
  - フレームワーク
created: 2025-06-03T15:36:00
updated: 2025-06-03T15:55:49
---
UI構築に特化したJavaScripフレームワーク。

## 基本構文
```js
const app = Vue.createApp({
  data() {
    return {
      message: "こんにちは、Vue!"
    }
  }
})
app.mount('#app')
```
```html
<div id="app">
  {{ message }}
</div>
```
- `{{ message }}` は**データバインディング**で、`data`の値を表示。

## 主な機能・使い方
### データバインディング
- `{{ }}` で変数を表示
- 属性バインディングは `:属性名="変数"` （例: `:src="imageUrl"`）
### イベントハンドリング
```html
<button @click="increment">カウントアップ</button> <p>{{ count }}</p>
```
```js
data() {
	return { count: 0 }
},
methods: {
	increment() {
		this.count++
	}
}
```
- `@click` はクリックイベントのショートカット

### 条件付きレンダリング
```html
<p v-if="isVisible">表示中</p> <p v-else>非表示</p>
```

### リストレンダリング
```html
<ul>   <li v-for="item in items" :key="item.id">{{ item.name }}</li> </ul>
```

### 双方向バインディング（フォーム入力）
```html
<input v-model="text" /> <p>{{ text }}</p>
```

### コンポーネント
- UIを部品化して再利用可能にする
```js
app.component('my-component', {
	template: `<p>これはコンポーネントです</p>`
})
```
```html
<my-component></my-component>
```

---

## Vue 3の特徴
- **Composition API** の導入で、より柔軟かつモジュール化しやすくなった
- 例：
```js
import { ref } from 'vue'
export default {
	setup() {
		const count = ref(0)
		const increment = () => {
			count.value++
		}
		return { count, increment }
	}
}
```

---

## まとめ

| 機能         | 書き方例                                  | ポイント             |
| ---------- | ------------------------------------- | ---------------- |
| データ表示      | `{{ message }}`                       | テンプレート内で変数を表示    |
| 属性バインディング  | `:src="imageUrl"`                     | 動的に属性を変更         |
| イベント       | `@click="methodName"`                 | イベントをハンドリング      |
| 条件表示       | `<p v-if="flag">`                     | 条件に応じてDOM表示を切り替え |
| 繰り返し表示     | `<li v-for="item in list" :key="id">` | 配列やオブジェクトの繰り返し処理 |
| 双方向バインディング | `<input v-model="text">`              | 入力フォームとデータを連動    |
| コンポーネント    | `app.component('name', {...})`        | UIをパーツ化          |
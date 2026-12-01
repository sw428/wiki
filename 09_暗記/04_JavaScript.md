# JavaScript単語帳

用途：Web制作
技術分野：JavaScript

参考資料

- [MDN — JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [MDN — 入力欄の値](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/value)
- [MDN — inputイベント](https://developer.mozilla.org/en-US/docs/Web/API/Element/input_event)
- [MDN — submitイベント](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event)

## JS-001

### 問題
文書内で`.item`に最初に一致する要素を1つ取得するには？

### 答え
`document.querySelector('.item')`

### チャンクレベル
1

### 参照
[DOMとイベント](../02_基礎/02_JS/02_DOMとイベント.md)

## JS-002

### 問題
文書内で`.item`に一致するすべての要素を取得するには？

### 答え
`document.querySelectorAll('.item')`

### チャンクレベル
1


## JS-003

### 問題
変数`element`に入っている要素へ`active`クラスを追加するには？

### 答え
`element.classList.add('active')`

### チャンクレベル
2

### 下位チャンク
JS-006, JS-007


## JS-004

### 問題
変数`element`に入っている要素がクリックされたとき、関数`handler`を実行するには？

### 答え
`element.addEventListener('click', handler)`

### チャンクレベル
2

### 下位チャンク
JS-010

## JS-005

### 問題
変数`element`に入っている要素の`active`クラスを、あれば外し、なければ付けるには？

### 答え
`element.classList.toggle('active')`

### チャンクレベル
2

### 下位チャンク
JS-006, JS-009

## JS-006

### 問題
要素のクラス一覧を扱うプロパティ

### 答え
`classList`

### チャンクレベル
1

## JS-007

### 問題
`classList` でクラスを追加するメソッド

### 答え
`add()`

### チャンクレベル
1

## JS-008

### 問題
`classList` でクラスを削除するメソッド

### 答え
`remove()`

### チャンクレベル
1

## JS-009

### 問題
`classList` でクラスの有無を切り替えるメソッド

### 答え
`toggle()`

### チャンクレベル
1

## JS-010

### 問題
イベントリスナーを登録するメソッド

### 答え
`addEventListener()`

### チャンクレベル
1

## JS-011

### 問題
属性値を取得するメソッド

### 答え
`getAttribute()`

### チャンクレベル
1

## JS-012

### 問題
ウィンドウの内側の横幅を取得するプロパティ

### 答え
`window.innerWidth`

### チャンクレベル
1

## JS-013

### 問題
`classList` で指定したクラスの有無を調べるには？

### 答え
`contains()`

### チャンクレベル
1

## JS-014

### 問題
要素の属性値を設定するメソッドは？

### 答え
`setAttribute()`

### チャンクレベル
1

## JS-015

### 問題
ページが縦にどれだけスクロールされたかを取得するには？

### 答え
`window.scrollY`

### チャンクレベル
1

## JS-016

### 問題
取り消し可能なイベントの既定動作を止めるには？

### 答え
`event.preventDefault()`

### チャンクレベル
1

## JS-017

### 問題
実行中のイベントリスナーを登録した要素を取得するには？

### 答え
`event.currentTarget`

### チャンクレベル
1

## JS-018

### 問題
`.button` をクリックするたびに、`.menu` の `active` クラスを切り替えるには？

### 答え
```js
document.querySelector(".button")
  .addEventListener("click", function () {
    document.querySelector(".menu")
      .classList.toggle("active");
  });
```

![クリックによるメニューの切り替え](../07_画像/02_img/暗記/09_09_04_JS-018_クリックによるメニュー切り替え_01.svg)

`.button` と `.menu` を取得できる状態で実行する。開閉の見た目は `active` クラスに対応するCSSで設定する。

### チャンクレベル
3

### 下位チャンク
JS-001, JS-004, JS-005

## JS-019

### 問題
あとで別の値を代入しない変数を宣言するには？

### 答え
`const price = 100;`。`const` は変数への再代入を禁止する。配列やオブジェクト自体の変更は可能。

### チャンクレベル
1

## JS-020

### 問題
あとで別の値を代入する変数を宣言するには？

### 答え
`let count = 0;` のように `let` を使う。

### チャンクレベル
1

## JS-021

### 問題
文字列の中へ変数 `count` の値を埋め込むには？

### 答え
テンプレートリテラル。例 `` `件数：${count}` ``。

### チャンクレベル
1

## JS-022

### 問題
オブジェクト `item` の `name` プロパティにドットでアクセスするには？

### 答え
`item.name`

### チャンクレベル
1

## JS-023

### 問題
型変換せず、2つの値が等しいか比較する演算子は？

### 答え
`===`。例 `1 === "1"` は `false`。

### チャンクレベル
1

## JS-024

### 問題
条件を満たすときだけ処理を実行する基本構文は？

### 答え
```js
if (count > 0) {
  show();
}
```

### チャンクレベル
1

## JS-025

### 問題
`if` で2つの条件が両方成立したか確認する演算子は？

### 答え
論理ANDの `&&`。例 `if (ready && visible) { … }`。

### チャンクレベル
1

## JS-026

### 問題
引数 `name` を受け取る名前付き関数 `show` を宣言するには？

### 答え
`function show(name) { … }`

### チャンクレベル
1

## JS-027

### 問題
関数の処理をそこで終え、値を呼び出し元に返すには？

### 答え
`return 値;`

### チャンクレベル
1

## JS-029

### 問題
配列 `items` の長さを取得するには？

### 答え
`items.length`

### チャンクレベル
1

## JS-030

### 問題
配列 `items` の先頭の値を取り出す添字は？

### 答え
`items[0]`。添字は0から始まる。

### チャンクレベル
1

## JS-031

### 問題
配列の各要素について表示などの処理を行うメソッドは？

### 答え
`.forEach()`。各要素を引数にコールバックを実行する。

### チャンクレベル
1

## JS-032

### 問題
配列の各要素を変換した結果から、新しい配列を作るメソッドは？

### 答え
`.map()`。コールバックが各要素の変換結果を返す。

### チャンクレベル
1

## JS-033

### 問題
配列から条件に合う要素だけを取り出し、新しい配列を作るメソッドは？

### 答え
`.filter()`。コールバックが真と判定した要素を残す。

### チャンクレベル
1

## JS-035

### 問題
取得済みのテキスト入力欄 `input` の現在の値を読むには？

### 答え
`input.value`。得られる値は文字列。

### チャンクレベル
1

## JS-036

### 問題
数値の文字列 `"12"` を数値 `12` に変換するには？

### 答え
`Number("12")`。空文字や空白だけの文字列では `0` になる。

### チャンクレベル
1

## JS-037

### 問題
文字列の先頭と末尾の空白を取り除くメソッドは？

### 答え
`.trim()`

### チャンクレベル
1

## JS-038

### 問題
ユーザーがテキスト入力欄の値を編集するたびに発生するイベントは？

### 答え
`input`

### チャンクレベル
1

## JS-039

### 問題
フォームの送信時の処理を登録するとき、フォーム要素に対して使うイベント名は？

### 答え
`submit`

### チャンクレベル
1

## JS-041

### 問題
取得済みの要素 `message` の中身をプレーンテキストに置き換えるには？

### 答え
`message.textContent = "保存しました";`

### チャンクレベル
1

## JS-028

### 問題
受け取った文字列 `name` に「さん」を付けて返す名前付き関数 `format` を書くには？

### 答え
```js
function format(name) {
  return name + "さん";
}
```

### チャンクレベル
2

### 下位チャンク
JS-026, JS-027

## JS-034

### 問題
`items` の各オブジェクトから `name` を取り出し、名前だけの配列を作るには？

### 答え
```js
const names = items.map(function (item) {
  return item.name;
});
```

### チャンクレベル
2

### 下位チャンク
JS-022, JS-026, JS-027, JS-032

## JS-040

### 問題
ボタンに登録したクリックリスナーで、内側の `span` をクリックした。`event.target` と `event.currentTarget` はそれぞれ何を指す？

### 答え
`target` はクリック対象の `span`。`currentTarget` はリスナーを登録したボタン。

### チャンクレベル
2

### 下位チャンク
JS-017

## JS-042

### 問題
取得済みの入力欄 `input` の入力内容を、編集するたびに要素 `preview` へ表示するには？

### 答え
```js
input.addEventListener("input", function (event) {
  preview.textContent = event.currentTarget.value;
});
```

### チャンクレベル
2

### 下位チャンク
JS-010, JS-017, JS-035, JS-038, JS-041

## JS-043

### 問題
取得済みの `form` とテキスト入力欄 `input` がある。送信時に入力が空、または空白だけなら送信を止めるには？

### 答え
```js
form.addEventListener("submit", function (event) {
  if (input.value.trim() === "") {
    event.preventDefault();
  }
});
```

### チャンクレベル
2

### 下位チャンク
JS-010, JS-016, JS-023, JS-024, JS-035, JS-037, JS-039

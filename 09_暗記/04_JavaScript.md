# JavaScript単語帳

用途：Web制作
技術分野：JavaScript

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

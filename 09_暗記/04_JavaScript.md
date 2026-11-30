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

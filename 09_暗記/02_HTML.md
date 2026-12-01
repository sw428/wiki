# HTML単語帳

用途：Web制作
技術分野：HTML

参考資料

- [MDN — Structuring content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
- [MDN — HTMLとアクセシビリティ](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML)
- [MDN — レスポンシブ画像](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)

## HTML-001

### 問題
HTML文書の先頭で標準モードを使うために書く宣言は？

### 答え
`<!doctype html>`

### チャンクレベル
1

## HTML-002

### 問題
文書全体の言語が日本語だと宣言するには？

### 答え
`<html lang="ja">`

### チャンクレベル
1

## HTML-003

### 問題
HTMLの文字エンコーディングをUTF-8と宣言するには？

### 答え
`<meta charset="utf-8">` を `<head>` の先頭付近に置く。

### チャンクレベル
1

## HTML-004

### 問題
ブラウザのタブに表示される文書タイトルを指定する要素は？

### 答え
`<title>`。`<head>` 内に置く。

### チャンクレベル
1

## HTML-005

### 問題
スマートフォンでレイアウトのビューポート幅を端末幅に合わせる定番の指定は？

### 答え
`<meta name="viewport" content="width=device-width, initial-scale=1">`

### チャンクレベル
1

## HTML-006

### 問題
ページ固有の主要コンテンツを包む要素は？

### 答え
`<main>`

### チャンクレベル
1

## HTML-007

### 問題
主要なナビゲーションリンクのまとまりを表す要素は？

### 答え
`<nav>`

### チャンクレベル
1

## HTML-008

### 問題
`<h1>`〜`<h6>` の番号は何を表す？

### 答え
見出しの階層。`<h1>` が最上位で、`<h6>` が最下位。

### チャンクレベル
1

## HTML-009

### 問題
順序に意味があるリストと、順序に意味がないリストに使う要素は？

### 答え
順序に意味があるなら `<ol>`、ないなら `<ul>`。

### チャンクレベル
1

## HTML-010

### 問題
`<ul>` や `<ol>` の各項目を表す要素は？

### 答え
`<li>`

### チャンクレベル
1

## HTML-011

### 問題
リンク先を指定してリンクを作る基本の書き方は？

### 答え
`<a href="about.html">概要</a>`

### チャンクレベル
1

## HTML-013

### 問題
ページ内で一つの要素を識別する属性は？

### 答え
`id`。同じ文書内では値を一意にする。

### チャンクレベル
1

## HTML-014

### 問題
メニューを開くなど、ページ上で操作を実行するために使う要素は？

### 答え
`<button>`

### チャンクレベル
1

## HTML-015

### 問題
`<img>` で画像のURLを指定する属性は？

### 答え
`src`

### チャンクレベル
1

## HTML-016

### 問題
情報を伝える画像に、同じ情報を伝える代替テキストを付ける属性は？

### 答え
`alt`。例 `alt="営業時間は平日10時から18時"`。

### チャンクレベル
1

## HTML-019

### 問題
`<form>` の送信先URLを指定する属性は？

### 答え
`action`

### チャンクレベル
1

## HTML-020

### 問題
送信データで入力項目の名前になる属性は？

### 答え
`name`。例 `name="email"`。

### チャンクレベル
1

## HTML-023

### 問題
対応するフォーム入力を必須にする属性は？

### 答え
`required`

### チャンクレベル
1

## HTML-024

### 問題
`<form>` の送信方法をGETまたはPOSTに指定する属性は？

### 答え
`method`。例 `method="post"`。

### チャンクレベル
1

## HTML-012

### 問題
同じページ内の `id="contact"` の位置へ移動するリンクは？

### 答え
`<a href="#contact">お問い合わせへ</a>`

### チャンクレベル
2

### 下位チャンク
HTML-011, HTML-013

## HTML-017

### 問題
装飾だけの画像で、支援技術に画像の読み上げを省いてもらうには？

### 答え
`alt=""` と明示する。

### チャンクレベル
2

### 下位チャンク
HTML-016

## HTML-018

### 問題
画面幅に応じて別の構図の画像を出し分けるHTMLの構造は？

### 答え
`<picture>` に、条件と候補を指定した `<source media="…" srcset="…">` と末尾の `<img src="…" alt="…">` を置く。

### チャンクレベル
2

### 下位チャンク
HTML-015, HTML-016

## HTML-021

### 問題
`id="email"` の入力欄に「メールアドレス」のラベルを関連づけるには？

### 答え
`<label for="email">メールアドレス</label>`。`for` の値と入力欄の `id` をそろえる。

### チャンクレベル
2

### 下位チャンク
HTML-013

## HTML-022

### 問題
フォーム内の `<button>` で、送信するボタンと、送信せずに操作するボタンを作る指定は？

### 答え
送信は `type="submit"`。その他の操作は `type="button"`。

### チャンクレベル
2

### 下位チャンク
HTML-014

## HTML-025

### 問題
必須のメール欄をラベル付きで作り、`email` という名前で `/contact` にPOSTするには？

### 答え
```html
<form action="/contact" method="post">
  <label for="email">メールアドレス</label>
  <input id="email" name="email" type="email" required>
  <button type="submit">送信</button>
</form>
```

送信先がPOSTによる受付に対応していることを前提とする。

### チャンクレベル
3

### 下位チャンク
HTML-019, HTML-020, HTML-021, HTML-022, HTML-023, HTML-024

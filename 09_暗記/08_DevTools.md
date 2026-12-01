# DevTools単語帳

用途：Web制作
技術分野：DevTools

参考資料

- [Chrome for Developers — CSSリファレンス](https://developer.chrome.com/docs/devtools/css/reference)
- [Chrome for Developers — DevTools](https://developer.chrome.com/docs/devtools/overview)
- [Chrome for Developers — Device Mode](https://developer.chrome.com/docs/devtools/device-mode/)
- [Chrome for Developers — Network](https://developer.chrome.com/docs/devtools/network/overview)

## DEV-001

### 問題
Chromeで画面上のパーツを選び、対応するDOM要素を表示するには？

### 答え
対象を右クリックして「検証」を選び、`Elements` で確認する。

### チャンクレベル
1

## DEV-005

### 問題
Chrome DevToolsでビューポートを幅390pxなどに変え、レイアウトの崩れを確認する機能は？

### 答え
デバイスツールバー（`Device Toolbar`）を開き、`Responsive` で幅を設定する。

### チャンクレベル
1

## DEV-006

### 問題
JavaScriptエラーのメッセージと、発生したファイル・行番号を確認するパネルは？

### 答え
`Console`。エラーの右側などにあるファイル名と行番号へのリンクを開く。

### チャンクレベル
1

## DEV-007

### 問題
読み込んだCSSファイルの実際のリクエストURLとHTTPステータスを確認するには？

### 答え
`Network` でページを再読み込みし、要求を選択して `Headers → General` の `Request URL` と `Status Code` を見る。

### チャンクレベル
1

## DEV-002

### 問題
選んだ要素に自分のCSSルールが一致しているか、宣言が上書きされているかをどこで確認する？

### 答え
`Elements → Styles`。一致したルールが並び、上書きされた宣言には取り消し線が付く。

### チャンクレベル
2

### 下位チャンク
DEV-001

## DEV-003

### 問題
選んだ要素の `font-size` など、ブラウザが解決したプロパティの値を確認する欄は？

### 答え
`Elements → Computed`。調べたいプロパティ名で絞り込む。

### チャンクレベル
2

### 下位チャンク
DEV-001

## DEV-004

### 問題
選んだ要素の内容領域のサイズと、`padding` や `margin` の内訳を図で確認するには？

### 答え
`Elements → Computed` のボックスモデル図。

### チャンクレベル
3

### 下位チャンク
DEV-003, CSS-019, CSS-020

## DEV-008

### 問題
公開ページの画像が404になった。HTMLに書いたパスが原因かをどう切り分ける？

### 答え
`Network` の `Request URL` と、画像の公開URLを比較する。フォルダ、ファイル名、大文字と小文字の違いを確認する。

### チャンクレベル
3

### 下位チャンク
DEV-007, WEB-003, WEB-007

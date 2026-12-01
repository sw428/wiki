# Webの仕組み・公開単語帳

用途：Web制作
技術分野：Webの仕組み・公開

参考資料

- [MDN — 相対参照の解決](https://developer.mozilla.org/en-US/docs/Web/API/URL_API/Resolving_relative_references)
- [MDN — HTTPの概要](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN — HTTPステータス](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [GitHub Docs — GitHub Pagesサイトの作成](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [GitHub Docs — 公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## WEB-001

### 問題
`https://example.com/works/?tag=web#top` のスキーム・ホスト・パス・クエリー・フラグメントは？

### 答え
順に `https`、`example.com`、`/works/`、`tag=web`、`top`。

### チャンクレベル
1

## WEB-004

### 問題
`example.com` のようなドメイン名から、接続先のIPアドレスなどを調べる仕組みは？

### 答え
DNS。

### チャンクレベル
1

## WEB-005

### 問題
HTTPで、ブラウザからサーバーへ送るメッセージとサーバーから返ってくるメッセージを何と呼ぶ？

### 答え
ブラウザからはリクエスト、サーバーからはレスポンス。

### チャンクレベル
1

## WEB-006

### 問題
HTTPステータスの `200 OK` は何を示す？

### 答え
リクエストが成功したこと。

### チャンクレベル
1

## WEB-007

### 問題
HTTPステータスの `404 Not Found` は何を示す？

### 答え
要求されたリソースが見つからないという応答。

### チャンクレベル
1

## WEB-008

### 問題
GitHub Pagesの公開元がブランチかGitHub Actionsかを確認する場所は？

### 答え
リポジトリの `Settings → Pages → Build and deployment`。

### チャンクレベル
1

## WEB-009

### 問題
`https://` でアクセスするとき、HTTP通信を暗号化する仕組みは？

### 答え
TLS。

### チャンクレベル
1

## WEB-002

### 問題
`https://example.com/works/index.html` のHTML内で `img/photo.jpg` を指定した。`<base>` がない場合のURLは？

### 答え
`https://example.com/works/img/photo.jpg`。文書URLが指すディレクトリを起点にする。

### チャンクレベル
2

### 下位チャンク
WEB-001

## WEB-003

### 問題
`https://example.com/site/index.html` で `/img/photo.jpg` を指定した。`<base>` がない場合のURLは？

### 答え
`https://example.com/img/photo.jpg`。先頭の `/` は同じオリジンのルートから指定する。

### チャンクレベル
2

### 下位チャンク
WEB-001

## WEB-010

### 問題
GitHub Pagesの公開元を `main` ブランチの `/docs` に設定した静的HTMLサイトで、トップページの `index.html` を置く場所は？

### 答え
`main` の `docs/index.html`。公開元として指定したディレクトリの直下に置く。

### チャンクレベル
2

### 下位チャンク
WEB-008

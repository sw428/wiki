# Git・GitHub単語帳

用途：Web制作
技術分野：Git・GitHub

参考資料

- [Git — コマンドリファレンス](https://git-scm.com/docs)
- [GitHub Docs — プルリクエスト](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

## GIT-001

### 問題
現在のブランチ、未追跡のファイル、変更のステージ状況を確認するコマンドは？

### 答え
`git status`

### チャンクレベル
1

## GIT-002

### 問題
追跡中ファイルの、まだステージしていない差分を見るには？

### 答え
`git diff`

### チャンクレベル
1

## GIT-004

### 問題
`index.html` の現在の内容を次のコミットの対象としてステージするには？

### 答え
`git add index.html`

### チャンクレベル
1

## GIT-005

### 問題
ステージ済みの内容を、メッセージを付けてローカルで記録するには？

### 答え
`git commit -m "見出しを更新"`

### チャンクレベル
1

## GIT-006

### 問題
コミット履歴を1件1行で表示するには？

### 答え
`git log --oneline`

### チャンクレベル
1

## GIT-007

### 問題
既存のリポジトリを自分のPCに複製するには？

### 答え
`git clone <リポジトリのURL>`

### チャンクレベル
1

## GIT-008

### 問題
現在の位置から `feature/header` ブランチを作り、そのブランチに切り替えるには？

### 答え
`git switch -c feature/header`

### チャンクレベル
1

## GIT-009

### 問題
既存のローカルブランチ `main` に切り替えるには？

### 答え
`git switch main`

### チャンクレベル
1

## GIT-010

### 問題
リモート `origin` の更新を取得し、現在の作業ブランチへの取り込みは後で行うには？

### 答え
`git fetch origin`

### チャンクレベル
1

## GIT-012

### 問題
ローカルの `feature/header` を `origin` に初めて送り、追跡先を設定するには？

### 答え
`git push -u origin feature/header`

### チャンクレベル
1

## GIT-003

### 問題
次のコミットに入るようステージした差分を見るには？

### 答え
`git diff --staged`

### チャンクレベル
2

### 下位チャンク
GIT-002

## GIT-011

### 問題
追跡先が設定済みのブランチで、そのリモートの更新を取得し、現在のブランチへ取り込むには？

### 答え
`git pull`。取得後の取り込み方法は設定やオプションに従う。

### チャンクレベル
2

### 下位チャンク
GIT-010

## GIT-013

### 問題
GitHubに送った作業ブランチの変更について、`main` に取り込む前にレビューを依頼するには？

### 答え
プルリクエストを開く。`base` に取り込み先の `main`、`compare` に作業ブランチを指定する。

### チャンクレベル
2

### 下位チャンク
GIT-008, GIT-012

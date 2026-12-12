# BEMのElement名をBlock名に続けて補完するには？

## 1. 目的

HTMLでBEMのクラス名を入力するとき、Block名は自分で決め、Element名だけをスニペットから選びたい。

```html
<header class="header">
  <div class="header__inner">
    <h2 class="header__title">見出し</h2>
  </div>
</header>
```

Blockは独立した部品、Elementはその部品の構成要素を表す。`header__inner` は `header` と `__inner` の組み合わせである。

![BEMの入力方法](../../07_画像/02_img/vscode/02_09_01_BEMの入力方法.svg)

## 2. なぜCtrl + Spaceでは候補が出ないことがあるのか

今回の環境では、`__` 単体または `header __` では候補が表示されたが、`header__` では表示されなかった。

通常の補完では、カーソル付近の単語や入力内容が候補の絞り込みに使われる。`header__` が一続きの単語として扱われると、`__inner` などのprefixと一致せず、候補が出ない場合がある。

スニペットの登録が失敗しているとは限らない。

![Ctrl + SpaceとTab補完の違い](../../07_画像/02_img/vscode/02_09_01_補完の違い.svg)

## 3. Ctrl + SpaceとTabは何が違うのか

| 操作 | 役割 |
| --- | --- |
| Ctrl + Space | IntelliSenseの補完候補を手動で表示する |
| Tab | 候補表示中は選択中の候補を確定できる。通常はインデントなどに使う |
| Tab（onlySnippets） | 入力末尾に一致する静的スニペットを展開する |

`settings.json` に以下を追加する。

```jsonc
"editor.tabCompletion": "onlySnippets",
```

`off` はTab補完を無効にする既定値、`on` は一般の補完候補も対象にする設定、`onlySnippets` は静的スニペットだけを対象にする設定である。既に候補が表示されている場合は、Tabがその候補の確定に使われることもある。

## 4. 日本語の説明を残したままElementを選ぶ

Elementごとにスニペットを登録し、すべての `prefix` を `__` に統一する。`description` には用途を記載する。

```jsonc
// BEM：Element（構成要素）
"BEM Inner": {
  "prefix": "__",
  "body": "__inner",
  "description": "内部レイアウト"
},
"BEM Title": {
  "prefix": "__",
  "body": "__title",
  "description": "見出し"
},
"BEM Text": {
  "prefix": "__",
  "body": "__text",
  "description": "テキスト"
}
```

`header__` と入力してTabを押し、一致する候補が複数ある場合は目的のElementを選ぶ。`header` を残し、末尾の `__` を `__inner` などに置き換えることが目的である。

![Element候補を選ぶ流れ](../../07_画像/02_img/vscode/02_09_01_Elementの選択.svg)

候補の表示形式や説明の見え方はVS Codeのバージョン・設定によって異なる。今回の環境でこの操作が成功するかは未確認である。

## 5. 選択式スニペットとの違い

1つのスニペットの中に選択肢をまとめる方法もある。

```jsonc
// BEM：Element（選択式・別案）
"BEM Element Select": {
  "prefix": "__",
  "body": "__${1|inner,title,subtitle,text,lead,img,body,content,list,item,link,button,icon,logo,label,date,name,description,arrow|}$0",
  "description": "BEMの構成要素を選択する"
}
```

この方式では選択肢ごとの日本語descriptionを設定できない。そのため、今回は個別登録方式を採用する。両方を同時に登録すると同じprefixの候補が増えるので、どちらか一方を使う。

## 6. Block・Element・Layoutの呼び出し規則

| 分類 | 呼び出し | 展開例 | 登録数 |
| --- | --- | --- | ---: |
| Block | `b-header` など | `header` | 9 |
| Element | `__` | `__inner` | 19 |
| Layout | `l-wrapper` | `l-wrapper` | 1 |

`b-` はスニペットを検索しやすくするための接頭辞で、実際のクラス名には含めない。`l-` はこのプロジェクトの共通レイアウト用の命名規則であり、BEMの必須規則ではない。

## 7. 登録方法と確認

1. Ctrl + Shift + Pでコマンドパレットを開く。
2. `Snippets: Configure Snippets` を選び、`html.json` を開く（表示名は言語設定によって異なる）。
3. 付属の [`html.json`](./snippets/html.json) の内容を登録する。既存のスニペットがある場合は、外側の波括弧を重ねず、項目を結合する。
4. `settings.json` に `editor.tabCompletion` の設定を追加する。
5. HTMLファイルのclass属性内で半角の `header__` を入力し、Tabで確認する。

候補が先に表示されている場合はEscで閉じてからTabを試す。旧方式の `__inner` などを登録済みなら、重複を整理する。動かない場合は、HTMLの言語モード、設定の上書き、Tabのキーバインド、拡張機能との競合を確認する。コマンドパレットの `Insert Snippet` でも登録自体を確認できる（末尾の置換動作は別途確認が必要）。

補完表示の調整が必要な場合は、次の設定も確認する。これらは末尾一致を有効にする設定ではない。

```jsonc
"editor.quickSuggestions": {
  "other": "on",
  "comments": "off",
  "strings": "on"
},
"editor.snippetSuggestions": "top"
```

## 8. まとめ

- Ctrl + Spaceは候補を表示する操作。Tab補完は入力に一致するスニペットを展開する仕組み。
- Block名は自分で決め、Element名は共通の `__` から選ぶ。
- 個別スニペットなら用途の日本語descriptionを保持できる。
- スニペットは命名を補助する道具であり、部品の責務や構造は自分で判断する。

## 参考資料

- [VS Code公式：IntelliSense](https://code.visualstudio.com/docs/editing/intellisense)
- [VS Code公式：Snippets](https://code.visualstudio.com/docs/editing/userdefinedsnippets)

※ 図は動作を説明するための模式図であり、VS Codeの実際の画面キャプチャではない。公式資料で補完設定の意味を確認したが、個別スニペットの末尾一致と候補表示は利用環境での動作確認が必要。

# Codexの初期設定

## 原本Wikiを開く

Codexで原本のルート（このPCでは `C:\Users\user\Desktop\wiki`）を作業フォルダに選び、新しい会話を始めます。別の場所で始めた会話では、後からフォルダを移っても原本の指示が読み込まれたとは限りません。依頼で原本側の作業と指定されている場合は、未読の [AGENTS](../../AGENTS.md) を確認してから進めます。フォルダの移動だけで担当・変更権限は変わりません。

## WindowsでCLIが複数ある場合

PowerShellの `Get-Command codex, codex.exe -All` で起動先を確認します。このPCでは `codex` がnpm版の古いスクリプトを指し、個人設定の `service_tier` を解釈できません。原本ではデスクトップ版付属の `codex.exe` を選びます。通常の作業ではアプリから原本を開くだけでも構いません。

```powershell
Set-Location -LiteralPath 'C:\Users\user\Desktop\wiki'
codex.exe --version
codex.exe
```

## 指示ファイルの読み込み上限

共通規約は32 KiB以内を目安にしています。既存の64 KiB設定は維持します。

Windowsでは、次の個人設定ファイルを開きます。

```text
%USERPROFILE%\.codex\config.toml
```

通常は次の場所です。

```text
C:\Users\ユーザー名\.codex\config.toml
```

既存のモデル・推論設定は変更せず、ファイル上部へ次の1行を追加します。すでにあれば重複して追加しません。

```toml
project_doc_max_bytes = 65536
```

`[windows]` や `[projects.…]` などの見出しより前にある、この位置へ書けば大丈夫です。

65536バイトは64 KiBです。

2026-11-16の確認では、このWikiの `AGENTS.md` は42,749バイト（約41.7 KiB）で、当時の32 KiBを超えていました。個人設定の `project_doc_max_bytes = 65536` は維持します。将来上限を戻すときは、同時に読み込むプロジェクト指示の合計量で判断します。

設定の変更後は新しい実行で確認します。規約の分割や設定変更時は、原本ルートで `codex.exe debug prompt-input` の初期入力にAGENTSの先頭・末尾と削除制限が含まれるかを確認します。初期入力は外部に共有しません。

この設定で増えるのは `AGENTS.md` などのプロジェクト指示を読み込む上限です。モデル自体の性能、コンテキスト容量、利用枠が増えるわけではありません。

共通ルールは `AGENTS.md`、分野内の反映先は各 `00_...整理マップ.md`、執筆・画像などの詳細は対象作業でだけ読む専用規約に分けます。上限を広げても、毎回読む文書は増やしません。

設定の仕様は[公式のAGENTS.mdガイド](https://learn.chatgpt.com/docs/agent-configuration/agents-md)を参照してください。

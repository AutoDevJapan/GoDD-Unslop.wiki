Codex や Claude Code の入力欄から、読み手と用件を伝えて下書きを頼めます。\
このページでは、同僚に領収書の保存先を知らせるチャットを書きます。<a name="codex-と-claude-code-で書く"></a>

Skill は、アプリが下書きを作るときの手順をまとめた `SKILL.md` ファイルです。
次の手順で普段使うアプリに入れてください。

## AIに文章を書いてもらうためのSkillを入れる

普段使う Codex または Claude Code と、[インストール済みの GoDD Unslop](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB)を用意してください。お使いの端末で `install-skill` を実行し、アプリが Skill を読むフォルダーを指定します。

同じフォルダーを両方のアプリで使っている場合は、共有先を指定して一度だけ実行してください。

個別に置く場合、Codex の個人用ルートは `~/.agents/skills`、Claude Code は `~/.claude/skills` です。Codex が既に `~/.codex/skills` などから読み込む設定なら、アプリが見ている保存先を使い、同じ名前の Skill を増やさないでください。

```powershell
# Windows / PowerShell。共有先がない場合の個別配置
godd-unslop install-skill (Join-Path $HOME '.agents/skills') # Codex
godd-unslop install-skill (Join-Path $HOME '.claude/skills') # Claude Code
```

```sh
# macOS・Linux。共有先がない場合の個別配置
godd-unslop install-skill "$HOME/.agents/skills" # Codex
godd-unslop install-skill "$HOME/.claude/skills" # Claude Code
```

成功すると、結果の `installed` に保存先の `godd-unslop/SKILL.md` が表示されます。\
アプリごとに入れた場合も、保存される本文は同じです。

すでに同じ本文が入っていれば、その保存先が表示されます。別の内容のファイルがある場合は、上書きする前にエラーで止まります。

更新する場合は、アプリが読み込む既存の `godd-unslop/SKILL.md` を別の場所に保存してから、[最新の配布本文](https://github.com/AutoDevJapan/GoDD-Unslop/blob/main/docs/distribution/godd-unslop-SKILL.md)に置き換えてください。自分で書き足した指示があれば、差を見比べて必要な箇所を移します。

`install-skill` が変更するのは Skill の保存先だけです。

通常の返信を表示前に補正するときは、[返信と送信を自動補正する](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E8%BF%94%E4%BF%A1%E3%81%A8%E9%80%81%E4%BF%A1%E3%82%92%E8%87%AA%E5%8B%95%E8%A3%9C%E6%AD%A3%E3%81%99%E3%82%8B) の手順でアプリを接続してください。

Web 版など、パソコンに置いた Skill を直接読まない環境では、上の配布ページを開き、`SKILL.md` の本文を会話に貼り付けてから依頼を書いてください。本文を読んでから下書きするよう伝えます。

## 入力欄で頼む

`codex` で対話画面を開いてください。\
入力欄の最初の行に `$godd-unslop`、次の行に頼みたいことを書いてください。

```text
$godd-unslop
同じチームの人に、今月の領収書の保存先を知らせる短いチャットを書いてください。
チームで決めた保存先は「経費」フォルダーです。
```

Claude Code を `claude` で開く場合は、先頭行を `/godd-unslop` に替えて入力欄へ貼り付けてください。Claude Code では `/` の一覧からも選べます。

この例と同じ手順で試すときは、入力欄の先頭に Skill の名前を書いてください。\
一覧に出なければ、保存先を確認してから新しい会話を開いてください。

## 入ったか、使えたか

返ってきた案内を読んで、「経費」という保存先が伝わるかを確かめてください。\
両方のアプリで使う場合は、同じ依頼をそれぞれの入力欄から送ってください。

Codex では、実行履歴に `godd-unslop/SKILL.md` を開いた記録があるかを見てください。\
Claude Code では、`/godd-unslop` が一覧に出ることを確かめ、選んでから依頼を送ってください。

下書きは今使っているアプリが書きます。この操作で別の改稿モデルを呼び出したり、モデルを再学習したりすることはありません。

[Codex の Skills](https://learn.chatgpt.com/docs/build-skills) · [Claude Code の Skills](https://code.claude.com/docs/en/skills)

ツールを会話から呼びたい場合は、[コマンドと MCP](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%A8MCP) の登録手順を使ってください。

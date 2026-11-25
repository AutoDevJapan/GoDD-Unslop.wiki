# Codex と Claude Code で書く

同僚への連絡を Codex や Claude Code に頼むときは、相手と用件を伝えてください。下の例では、今月の領収書をどこに保存してほしいかを書きます。

下書きから GoDD Unslop の書き方を使うには、普段使うアプリに Skill を入れてください。

## AIに文章を書いてもらうためのSkillを入れる

アプリが Skill を読むフォルダーを `install-skill` に指定してください。\
二つのアプリでフォルダーを共有している場合は、共有先を指定して一度だけ実行してください。既にリンクやジャンクションで共有していれば、そのまま使えます。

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

コマンドは指定したフォルダーに `godd-unslop/SKILL.md` を保存します。どちらのアプリにも同じ本文が入ります。\
同じ内容が入っていればそのまま成功します。違う内容があれば上書きせずにエラーを返します。自分で書き足した部分を控え、[配布される Skill 本文](https://github.com/AutoDevJapan/GoDD-Unslop/blob/main/docs/distribution/godd-unslop-SKILL.md) と見比べてください。

`install-skill` が変更するのは Skill の保存先だけです。

CLI が使えない環境では、配布されている Skill 本文をいつも使う AI に読ませる方法もあります。

## 入力欄で頼む

`codex` で対話画面を開いてください。入力欄の最初の行に `$godd-unslop`、次の行に頼みたいことを書いてください。

```text
$godd-unslop
同じチームの人に、今月の領収書の保存先を知らせる短いチャットを書いてください。
チームで決めた保存先は「経費」フォルダーです。
```

Claude Code を `claude` で開く場合は、先頭行を `/godd-unslop` に替えて入力欄へ貼り付けてください。Claude Code では `/` の一覧からも選べます。

Codex は依頼によって Skill を選ぶこともあります。使わせたいときは、上のように名前を付けてください。\
一覧に出なければ保存先を確認し、アプリの手順で読み直すか、新しい会話を開いてください。

## 入ったか、使えたか

返ってきた案内を読んで、「経費」という保存先が伝わるかを確かめてください。両方のアプリで使う場合は、同じ依頼をそれぞれの入力欄から送ってください。

CodexでSkillの読み込みを確認するには、実行履歴から `godd-unslop/SKILL.md` を開いた箇所を探してください。

下書きは今使っているアプリが書きます。この操作で別の改稿モデルを呼び出したり、モデルを再学習したりすることはありません。

[Codex の Skills](https://learn.chatgpt.com/docs/build-skills) · [Claude Code の Skills](https://code.claude.com/docs/en/skills)

ツールを会話から呼びたい場合は、[コマンドと MCP](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%A8MCP) の登録手順を使ってください。

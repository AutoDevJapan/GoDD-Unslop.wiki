端末から GoDD Unslop を操作するコマンド（CLI）と、Codex や Claude Code からその機能を呼び出す接続方式（MCP）を説明します。<a name="コマンドと-mcp"></a>

端末で初めて試すなら、[インストール](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB)したあと、[文章を点検する](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E6%96%87%E7%AB%A0%E3%82%92%E7%82%B9%E6%A4%9C%E3%81%99%E3%82%8B)で例文と結果を見てください。\
会話から機能を使うときは [MCP の登録手順](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%A8MCP#mcp%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88%E3%81%8B%E3%82%89%E4%BD%BF%E3%81%86)へ進みます。\
下書きそのものを頼むときは [Codex と Claude Code で書く](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/Codex%E3%81%A8Claude-Code%E3%81%A7%E6%9B%B8%E3%81%8F)を参照してください。

## 端末で使うコマンド

| コマンド | 渡すもの |
| --- | --- |
| `analyze [FILE\|-]` | UTF-8 の本文。見直す箇所と特徴を返します。 |
| `format [FILE\|-]` | UTF-8 の本文。定型の言い回しなどを端末で補正し、結果を本文として返します。 |
| `plan [FILE\|-]` | UTF-8 の本文。原文と分析、見直す順番を返します。 |
| `compare ORIGINAL REWRITE` | 原文と改稿の2つ。どちらか一方だけ `-` で標準入力を使えます。 |
| `features [FILE\|-]`／`features --catalog` | 本文の特徴を集計します。`--catalog` はファイルなしで定義だけを返します。 |
| `style-learn [JSON_FILE\|-]` | `examples` と、追加先の `profile` があればその設定。 |
| `style-review [JSON_FILE\|-]` | `text` と `profile`。 |
| `rewrite [JSON_FILE\|-]` | `text` と必要な補助設定。改稿時に Codex CLI 経由で ChatGPT へ送ります。 |
| `dispatch [JSON_FILE\|-]` | `action` を含む JSON。 |
| `install-skill SKILLS_ROOT` | アプリが読み込む Skill のルート一つ。保存先は `installed` に返ります。 |
| `install-repo [--check] [REPOSITORY]` | Git リポジトリのルート。プロジェクトの指示を追加します。`--check` は更新が必要なファイルを調べます。 |
| `uninstall-repo [REPOSITORY]` | Git リポジトリのルート。追加した指示を取り除きます。 |
| `relationship-put [JSON_FILE\|-]` | 一人分の設定。同じ ID なら更新し、`saved` と `id` を返します。 |
| `relationship-get ID`、`relationship-list` | 設定を `relationship` に、一覧を `relationships` に返します。DB にない ID の `relationship` は `null` です。 |
| `relationship-delete ID` | 指定した設定を削除し、削除したかを `deleted` に返します。 |
| `context-for ID [JSON_FILE\|-]`／`rewrite-for ID [JSON_FILE\|-]` | 登録した相手の ID と原稿。前者は `recipient_id`・`context`・`sends_to_ai: false`、後者は改稿結果を返します。 |
| `serve` | 引数なし。stdio で MCP の要求を待ちます。 |
| `--version`／`-V`、`--help`／`-h` | バージョンか使い方を表示します。`--version` と `-V` に別の引数を足すとエラーになります。 |

入力ファイルは UTF-8 で保存してください。\
JSON はファイル先頭に BOM（文字コードの目印）を付けずに保存します。\
表の `[FILE|-]` と `[JSON_FILE|-]` は、ファイル名を省くか `-` を指定すると、標準入力から読みます。\
※ `compare` には原文と改稿の両方を渡します。標準入力を使う場合は、片方のファイル名を `-` に置き換えてください。

`analyze`、`plan`、`compare`、`features`、`rewrite`、`style-learn`、`style-review`、`dispatch` の結果は標準出力に JSON で出ます。\
これらのコマンドでは `--json` を省けます。\
`install-skill`、相手の登録・取得・削除、`context-for`、`rewrite-for` には `--json` を付けないでください。\
ファイル名や IDの位置に書くと、その文字列が引数として扱われます。

バージョンとヘルプはそのまま読めるテキストで表示します。\
`serve` は標準入出力で通信します。

## JSONの受け渡し

JSON は、`text` などの項目名と値を組にして渡す形式です。

複数の機能を共通のコマンド `dispatch` で呼ぶときは、使う機能を `action` に入れてください。\
MCP ではツール名で選びます。\
`rewrite`、`style-learn`、`style-review` を個別のコマンドで使う場合も、`action` は省きます。

| `dispatch` の `action` | 必須 | 任意 | MCP ツール |
| --- | --- | --- | --- |
| `analyze` | `text` | — | `unslop_analyze` |
| `plan` | `text` | `context`（文字列） | `unslop_plan` |
| `compare` | `original`、`rewrite` | — | `unslop_compare` |
| `features` | — | `text`（本文があれば `definitions` と `metrics`） | `unslop_features` |
| `style_learn` | `examples`（`before` と `after` の配列） | `profile` | `unslop_style_learn` |
| `style_review` | `text`、`profile` | — | `unslop_style_review` |
| `rewrite` | `text` | `question`（相手の質問や依頼、指摘）、`profile`、`preserve`、`context`（オブジェクト） | `unslop_rewrite` |

`text`、`original`、`rewrite` は文字列です。\
`preserve` は原文に含まれる文字列の配列、`profile` は学習の結果から取り出す設定です。\
表にない項目や型が違う値を渡すとエラーになります。

`rewrite` に読み手の情報を渡す方法や、相手ごとの設定を保存する手順は [相手に合わせて書く](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E7%9B%B8%E6%89%8B%E3%81%AB%E5%90%88%E3%82%8F%E3%81%9B%E3%81%A6%E6%9B%B8%E3%81%8F) を参照してください。

`question` は、CLI の `rewrite` と MCP の `unslop_rewrite` に同じように渡せます。\
相手の質問や依頼、指摘を指定すると、答えに不要な説明や見出しを省きます。 [質問に答える例](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/原稿を書き直す#質問への回答を書き直す) · [指摘に返信する例](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/報告と依頼を書く#指摘に返信する)

## MCPクライアントから使う

GoDD Unslop と、会話に使うアプリをインストールしてください。\
アプリの設定に、GoDD Unslop の実行ファイルと起動引数 `serve` を登録します。

`stdio` は、アプリが GoDD Unslop を起動し、標準入力と標準出力で直接やり取りする方式です。\
ネットワークの待受ポートは不要です。\
※ `serve` を端末で直接実行すると、要求を受け取るまで何も表示されません。

Windows で標準の場所にインストールした場合は、PowerShell で `$unslopExe = Join-Path $HOME '.cargo/bin/godd-unslop.exe'` を実行してください。\
別の場所に入れた場合は、ドライブ名から始まる実行ファイルのパスを `$unslopExe` に指定してください。

同じ端末で `& $unslopExe --version` を実行し、名前とバージョンが表示されることを確かめてください。\
macOS・Linux の例でも、標準と違う場所に入れた場合はコマンド内のパスを書き換えてください。

このページの Windows の比較例も実行するなら、`$unslopSha256 = (Get-FileHash -LiteralPath $unslopExe -Algorithm SHA256).Hash` で開始前の値を控えてください。\
SHA-256 は、ファイルの内容から計算する64桁の照合値です。

正式な Windows 版を配布する前の確認では、[来歴と実行ファイルを照合する手順](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E5%9B%B0%E3%81%A3%E3%81%9F%E3%81%A8%E3%81%8D%E3%81%AF#windows%E3%81%A7%E5%90%8C%E3%81%98%E5%AE%9F%E8%A1%8C%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E5%8F%97%E3%81%91%E5%85%A5%E3%82%8C%E3%82%8B)で確認した `$unslopExe` と、製造・配布記録の期待値を使ってください。

### Codex CLIへ登録する

普段使うプロジェクトで `codex mcp list` を実行してください。\
名前付きプロファイルを使う場合は、たとえば `work` なら `codex --profile work mcp list` で確認します。

`godd-unslop` が一覧にあれば、[既存の設定を確認してください](#既存の設定を更新する)。\
同じ名前で `mcp add` を実行すると、共通設定にある登録を置き換えます。

以下のコマンドは、ユーザー共通の設定に初めて登録するときに使います。\
共通設定の `[mcp_servers.godd-unslop]` も未登録であることを確認してから、お使いのOSの例を実行してください。\
Windows の `$unslopExe` には、インストールした `godd-unslop.exe` の絶対パスを指定してください。

`--profile work` を付けても、`mcp add` の書き込み先は共通設定です。\
特定のプロファイルやプロジェクトだけで使う場合は、[その範囲の設定ファイル](#既存の設定を更新する)に登録してください。\
設定後は同じプロジェクト・プロファイルで一覧を確認してください。 [Codexの設定ファイル](https://learn.chatgpt.com/docs/config-file/config-advanced)

```powershell
# Windows / PowerShell
codex mcp add godd-unslop -- $unslopExe serve
codex mcp list
```

```sh
# macOS・Linux
codex mcp add godd-unslop -- "$HOME/.cargo/bin/godd-unslop" serve
codex mcp list
```

登録したプロジェクトとプロファイルで Codex の対話画面を開き、入力欄に `/mcp` と入力してください。\
`godd-unslop` が接続され、`unslop_compare` などのツール名が表示されれば接続できています。

### Claude Codeへ登録する

使いたいプロジェクトで `claude mcp list` を実行してください。\
`godd-unslop` があれば、[既存の設定を確認してください](#既存の設定を更新する)。\
以下は新規登録の例です。\
Windows では `$unslopExe` に、インストールした `godd-unslop.exe` の絶対パスを指定してください。

```powershell
# Windows / PowerShell
claude mcp add --transport stdio godd-unslop -- $unslopExe serve
claude mcp list
```

```sh
# macOS・Linux
claude mcp add --transport stdio godd-unslop -- "$HOME/.cargo/bin/godd-unslop" serve
claude mcp list
```

この例の登録範囲（scope）は `local` で、現在のプロジェクトで自分が使います。\
チームで設定を共有する場合は既存の設定と目的を確かめ、公式手順から範囲を選んでください。\
同じプロジェクトの対話画面で `/mcp` と入力し、`godd-unslop` の接続とツール一覧を確認してください。

Codex と Claude Code のどちらでも、`--` の後ろに、サーバーを起動するコマンドを書きます。\
空白のあるパスは一つの引数にまとめ、`serve` は別の引数にしてください。\
Windows では `.exe` を指定します。

設定ファイルを編集する場合は、実行ファイル名を `command`、`serve` を `args` に書いてください。\
同名の登録がある場合は、どの登録が使われるか確かめ、その設定を更新します。

### その他のMCPクライアント

`mcpServers` を使うクライアントの例です。\
GUI へ PATH が渡らない場合は `command` を絶対パスにします。

```json
{
  "mcpServers": {
    "godd-unslop": {
      "command": "godd-unslop",
      "args": ["serve"]
    }
  }
}
```

### 利用できる7機能

このページの [JSON の受け渡し](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%A8MCP#json%E3%81%AE%E5%8F%97%E3%81%91%E6%B8%A1%E3%81%97) にある7ツールが `tools/list` に出ます。\
MCP の初期化応答では `serverInfo.name` と `serverInfo.version` を確認してください。\
`godd-unslop --version` と同じ名前とバージョンが返ります。

応答の `content` にある `text` ブロックを開くと、JSON 文字列で結果を読めます。\
`isError: true` の場合は、そのブロックにエラーの説明が入ります。

ツール名が未対応の場合や、MCP の引数に `action` を含めた場合は、JSON-RPC が要求のエラーを返します。

### 両アプリで同じ比較を試す

接続できたら、両方の会話で `unslop_compare` を使ってください。\
比較の処理は生成モデルを呼びません。\
会話を動かすホストの契約・利用枠は別です。

```json
{"original":"3回です。","rewrite":"5回です。"}
```

会話で頼む場合は「godd-unslop の unslop_compare を一度呼び出し、original に『3回です。』、rewrite に『5回です。』を渡してください」と入力してください。\
実際に呼ばれたツール名と引数を開き、応答の `text` ブロックを見てください。

| 項目 | この入力の値 |
| --- | --- |
| `changed`、`numeric_fragments_changed` | `true` |
| `numeric_fragments_original` | `["3回"]` |
| `numeric_fragments_rewrite` | `["5回"]` |
| `semantic_equality` | `"not_established"` |

### Windows の CLI とも比べる

同じデータを CLI で渡すため、次を UTF-8（BOM なし）の `compare-request.json` に保存してください。\
`$unslopExe` と `$unslopSha256` を設定した PowerShell で、そのファイルを保存したフォルダーに移動してからコマンドを実行します。

```json
{"action":"compare","original":"3回です。","rewrite":"5回です。"}
```

```powershell
# Windowsでは版確認・両ホスト登録と同じ絶対パスを使います。
& $unslopExe dispatch compare-request.json
if ($LASTEXITCODE -ne 0) { throw 'Normal comparison failed' }
& {
    # strictの予定終了1を、この子スコープだけで明示的に検査します。
    $PSNativeCommandUseErrorActionPreference = $false
    & $unslopExe dispatch compare-request.json --strict
    $strictExit = $LASTEXITCODE
    if ($strictExit -ne 1) { throw 'Expected strict comparison exit 1' }
}
if ((Get-FileHash -LiteralPath $unslopExe -Algorithm SHA256).Hash -ne $unslopSha256) {
    throw 'Accepted executable changed'
}
```

同じ比較結果が2回表示され、通常は終了コード `0`、`--strict` では `1` になります。\
入力に不備があると、終了コード `2` と理由が標準エラーに出ます。\
※ PowerShell 7.4 以降で実行時のエラー設定が有効でも、上のブロック内では終了コード `1` を確認できます。 [PowerShell の native 終了コード](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables#psnativecommanduseerroractionpreference)

macOS・Linux では、その OS で確認した同じ実行ファイルの絶対パスを引用して `dispatch compare-request.json` と `dispatch compare-request.json --strict` を実行してください。

配布前の確認では、登録と実行の前後でファイルの SHA-256 を照合してください。\
Codex と Claude Code の両方で `command` が同じ絶対パス、`args` が `["serve"]` であることを確かめます。

記録には、実行ファイルのバージョンと保存先、アプリ名とバージョン、入力、ツール名、結果、確認日を残してください。\
登録一覧、接続、比較、改稿は、それぞれ実際に確認した段階まで記録します。

### MCPから改稿するときのログイン

`unslop_rewrite` でも、サーバー側の Codex CLI が原稿と指定した補助設定を ChatGPT へ送ります。\
Claude Code から呼び出しても改稿側は Codex の ChatGPT ログインを使います。\
必要な契約と利用枠は [Codex CLIで文章を書き直す](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/%E5%8E%9F%E7%A8%BF%E3%82%92%E6%9B%B8%E3%81%8D%E7%9B%B4%E3%81%99#codex-cli%E3%81%A7%E6%96%87%E7%AB%A0%E3%82%92%E6%9B%B8%E3%81%8D%E7%9B%B4%E3%81%99) にあります。

初めて登録するときは、使うアプリに合うコマンドを選んでください。\
次の例では、サーバーが改稿に使う Codex の実行ファイルも指定します。

すでに登録している場合や、Codex で特定のプロファイルやプロジェクトだけに登録する場合は、該当する設定ファイルを編集してください。 [既存の設定を更新する](#既存の設定を更新する)\
※ Codex の `mcp add` は、`--profile` を付けてもユーザー共通の設定に書き込みます。\
同名の登録があれば置き換えます。

`--env` はホストがサーバーへ渡す設定です。\
`NAME=値` を一つの引数として引用し、`serve` は `--` の後ろに置いてください。

Windows では、インストールした `godd-unslop.exe` の絶対パスを `$unslopExe` に指定してください。\
正式な配布版を確認している場合は、[照合済みの実行ファイル](https://github.com/AutoDevJapan/GoDD-Unslop/wiki/困ったときは#windowsで同じ実行ファイルを受け入れる)のパスを使ってください。

macOS・Linux の例では標準の Cargo インストール先を使っています。\
別の場所にインストールした場合は、`$HOME/.cargo/bin/godd-unslop` をその絶対パスに置き換えてください。

```powershell
# Windows / PowerShell。手元にある実行ファイルのパスに置き換えてください。
$codexExe = 'C:/Tools/Codex/codex.exe'
& $codexExe login status
codex mcp add godd-unslop --env "GODD_UNSLOP_CODEX=$codexExe" -- $unslopExe serve
claude mcp add --env "GODD_UNSLOP_CODEX=$codexExe" --transport stdio godd-unslop -- $unslopExe serve
```

```sh
# macOS・Linux。手元にある実行ファイルのパスに置き換えてください。
codex_exe="$HOME/Tools/Codex/codex"
"$codex_exe" login status
codex mcp add godd-unslop --env "GODD_UNSLOP_CODEX=$codex_exe" -- "$HOME/.cargo/bin/godd-unslop" serve
claude mcp add --env "GODD_UNSLOP_CODEX=$codex_exe" --transport stdio godd-unslop -- "$HOME/.cargo/bin/godd-unslop" serve
```

### 既存の設定を更新する

すでに `godd-unslop` を登録している場合は、普段使うプロジェクトで登録内容を確認してください。

- Codex では `codex mcp get godd-unslop` を実行してください。`work` プロファイルを使う場合は `codex --profile work mcp get godd-unslop` です。
- Claude Code では `claude mcp get godd-unslop` を実行してください。

`get` で、`command` が GoDD Unslop の実行ファイルを指し、`args` が `["serve"]`（引数は `serve` 一つ）であることを確かめてください。\
改稿に使う Codex の場所を変えるときは、`env` の `GODD_UNSLOP_CODEX` だけを追加または更新してください。\
既存の `command` と `args`、ほかの環境変数は残してください。

**Codex** は複数のファイルから項目ごとに設定を読み込みます。\
`command` と `GODD_UNSLOP_CODEX` の設定元が別々になることもあります。\
まずどこで値を変えたいかを決め、該当するファイルの `[mcp_servers.godd-unslop]` を確認してください。

- ユーザー共通の設定は `~/.codex/config.toml` にあります。
- 名前付きプロファイル専用の設定は、同じフォルダーの `<プロファイル名>.config.toml` にあります。たとえば `work` なら `work.config.toml` です。
- 信頼済みのプロジェクトに登録した場合は、そのプロジェクトの `.codex/config.toml` を開いてください。

`CODEX_HOME` を指定している場合、ユーザー共通の設定と名前付きプロファイルの設定は、そのフォルダーにあります。

たとえば `work` だけで改稿先を変えるなら、`work.config.toml` に目的の `GODD_UNSLOP_CODEX` を設定してください。\
共通設定の `command` と `args` は引き継げます。\
信頼済みのプロジェクト側でも同じ環境変数を指定していれば、そちらの設定も確かめてください。 [Codex の設定の優先順位](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)

以下は新規登録用の例です。\
既存の登録で改稿用の実行ファイルを変える場合は、必要な環境変数を更新してください。

Codex の MCP ツールは初期設定では60秒で打ち切られます。\
GoDD Unslop の改稿は、ログイン確認に最大15秒、その後の改稿に最大120秒かかるため、`unslop_rewrite` も使う場合は `tool_timeout_sec = 150` を設定してください。 [Codex の MCP 設定](https://learn.chatgpt.com/docs/extend/mcp?surface=cli#stdio-servers)

```toml
[mcp_servers.godd-unslop]
command = "C:/Tools/GoDD Unslop/godd-unslop.exe"
args = ["serve"]
env = { GODD_UNSLOP_CODEX = "C:/Tools/Codex/codex.exe" }
tool_timeout_sec = 150
```

Codex の設定で `env` を使う場合は値を直接書きます。\
`env_vars = ["GODD_UNSLOP_CODEX"]` を使う場合は、Codex を起動した端末から同じ名前の変数を受け取ります。\
先に端末で変数を設定し、その端末から Codex を起動してください。

**Claude Code** では、別のスコープに同名のサーバーがあると、優先されるスコープの登録が丸ごと使われます。\
現在のプロジェクトで使われる登録を選び、その `env` の `GODD_UNSLOP_CODEX` を更新してください。 [Claude Code のスコープの優先順位](https://code.claude.com/docs/en/mcp#scope-hierarchy-and-precedence)

`project` スコープはプロジェクトの `.mcp.json` を使います。\
標準のプロファイルでは、`local` と `user` は `~/.claude.json` に保存されます。\
`local` なら現在のプロジェクト分の登録、`user` ならユーザー共通の登録を確認してください。\
別のプロファイルを使う場合は、そのプロファイルの設定先を確認してから編集してください。\
どの登録が有効か特定できなければ、設定を変更する前に[Claude CodeのMCP設定とスコープ](https://code.claude.com/docs/en/mcp)を確認してください。

改稿用の Codex は、GoDD Unslop が実際に動く OS ユーザーで、同じ実行ファイル、ホーム、`CODEX_HOME` を使って確認してください。\
独自の `CODEX_HOME` は、登録時の `--env` または設定の `env` で指定します。\
Codex では `env_vars` で端末から渡すこともできます。\
設定を変えたらアプリからサーバーを起動し直し、`/mcp` を開いてください。

※ API キーや認証ファイルの中身は、MCP の設定に書く必要がありません。

`login status` は通常の設定を読みます。\
改稿時は `--ignore-user-config` を付けて Codex を起動します。\
資格情報が OS のストアにしかなく、Codex がその場所をユーザー設定で指定している場合は、ログイン済みと出ても改稿が失敗することがあります。\
Windows のサービスや別のユーザーで実行する場合は、そのユーザーで資格情報を使えるか確認してください。 [Codex の資格情報保存](https://learn.chatgpt.com/docs/auth#credential-storage)

比較が通ったら、ChatGPT に送ってよい架空の例で改稿を試してください。\
Codex と Claude Code の両方から `unslop_rewrite` を1回ずつ呼び、`rewritten_text` に原文の事実が残っているかを確認します。\
`needs_context` が返った場合は、`questions` に沿って入力を補い、もう一度呼び出してください。

[Codex のMCP設定](https://learn.chatgpt.com/docs/extend/mcp?surface=cli#stdio-servers) · [Claude Code のstdio登録](https://code.claude.com/docs/en/mcp#option-3-add-a-local-stdio-server)

## 上限と終了コード

| 対象 | 上限 |
| --- | --- |
| 本文1件 | UTF-8 で128 KiB。比較では原文と改稿のそれぞれに適用します。`format` は2 MiBです。 |
| 回答や返信の改稿に渡す `question` | 空でない文字列で4,096文字まで。`context.purpose` は文書の目的で200文字までです。 |
| CLI の入力 JSON | 2 MiB。`relationship-put` は32 KiB、保存する一人分の設定は16 KiBです。 |
| `analyze`・`style-review` の見直し候補 | それぞれ128件。`findings_limited` を見てください。比較に含まれる原文と改稿の分析にも、それぞれ上限があります。 |
| 修正例の前後 | 各4,096バイト。空の文や前後が同一の文はエラーになります。 |
| 1回の学習入力・合計の保存設定 | それぞれ64例。保存設定は JSON で64 KiB、`version` は1です。 |

終了コードが `0` なら、処理は成功です。\
`--strict` 付きで候補が見つかった `analyze`、`plan`、`style-review` や、差が見つかった `compare` は、JSON を表示して `1` を返します。\
`dispatch` から同じ機能を呼ぶ場合も同様です。\
学習で採用しなかった例があっても、処理に成功すれば `0` です。\
入力や処理にエラーがあれば `2` を返し、理由を標準エラーに出します。

```sh
godd-unslop analyze docs/guide-examples/article.txt --strict
godd-unslop compare docs/guide-examples/article.txt docs/guide-examples/revised.txt --strict
```

Rust のコードからは、`analyze`、`plan`、`compare`、`features`、`style::learn`、`style::review`、`rewrite::run` などを呼べます。

MCP を使わずライブラリだけを使う場合は、依存に `default-features = false` を指定できます。\
配布する CLI をビルドするときは、標準で有効になっている `mcp` 機能が必要です。

## 開発時のテスト

コードを変更したときは、リポジトリのルートで次を実行してください。

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --all-targets --locked
cargo test --no-default-features --locked
```

[CIの定義](https://github.com/AutoDevJapan/GoDD-Unslop/blob/main/.github/workflows/ci.yml) には、UbuntuとWindowsで実行するテストと、WindowsでインストールしたSkillの本文を照合する手順があります。

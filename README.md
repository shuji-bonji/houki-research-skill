# houki-research-skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Marketplace](https://img.shields.io/badge/marketplace-shuji--bonji%2Fclaude--plugins-blue)](https://github.com/shuji-bonji/claude-plugins)

`houki-hub` MCP family を **横断的に**使うときの行動指針を Claude に与える **Claude Skill**。日本の **全法規 (法律・政令・省令・通達・判例・裁決・行政解釈)** を、「法律 → 政令 → 省令 → 通達 → 改正 + 添付 PDF → 行政解釈 → 判例 → 裁決」の階層に**正しい順序で参照しながら**回答するためのオーケストレーション層。

> [!NOTE]
> **スコープ**: 税務 (税理士法) に限らず、**労務 (社労士法)・登記 (司法書士法)・法律事務全般 (弁護士法)** など分野を問わず日本の法令を扱う。現状は family の MCP が `houki-egov-mcp` (法律本文) + `houki-nta-mcp` (税務通達) + `pdf-reader-mcp` (PDF 抽出) なので税務の例が多いが、将来 `houki-mhlw-mcp` (厚労省) / `houki-saiketsu-mcp` (裁決) / `houki-court-mcp` (判例) が加わっても本スキルの行動指針は変わらない設計。

## 何を提供するのか

提供するのは、**Claude が `houki-hub` の MCP を横断して使うときに従う行動方針**です。日本の法令を調べて答えるまでの、呼ぶ順序・出典の書き方・止めどころを Markdown で書いたもので、Claude が `SKILL.md` を読んで従います。

決めているのは次の 4 つです。

| 行動方針 | 何を決めているか |
| --- | --- |
| ① 業法独占規定への注意喚起 | 個別事案への当てはめに触れたとき、何を返し、何を返さず、誰に案内するか |
| ② 横断オーケストレーション | どの MCP をどの順で呼ぶか。略称の解決を最初に置き、法律 → 政令・省令 → 通達 → 改正履歴 → 添付 PDF → 判例・裁決 と辿る |
| ③ citation の標準化 | 出典の書式と、法令・通達・参考情報の拘束力の階層をどう示すか |
| ④ 業務外利用の境界設定 | 参考調査として答えてよい範囲と、業としての相談にあたる範囲の線引き |

エラーの `code`（`OUT_OF_SCOPE` など）を受け取ったときの解釈もこの Skill が決めます。code の定義の正本は各 MCP の仕様（`specs/current/common_errors/spec.md`）で、この Skill の [`docs/ERROR-CODES.md`](skills/houki-research/docs/ERROR-CODES.md) はそれをまとめた一覧です。

> [!NOTE]
> MCP server ではありません。`houki-egov-mcp` などは別リポジトリで、この Skill が決めるのは **それらを呼ぶ順序と、答えの書き方** です。配布は plugin で、[shuji-bonji/claude-plugins](https://github.com/shuji-bonji/claude-plugins) の marketplace から導入できます (経路は [インストール](#インストール) に 4 つ)。

```mermaid
graph TB
  subgraph skill["Skill 層 (このリポジトリ)"]
    direction TB
    S1["業法独占規定への注意喚起"]
    S2["横断オーケストレーション"]
    S3["citation の標準化"]
    S4["業務外利用の境界設定"]
  end

  subgraph mcp["MCP 層 (別リポジトリ)"]
    direction TB
    M1["@shuji-bonji/houki-egov-mcp"]
    M2["@shuji-bonji/houki-nta-mcp"]
    M3["@shuji-bonji/pdf-reader-mcp"]
  end

  subgraph lib["共有ライブラリ層"]
    L1["@shuji-bonji/houki-abbreviations"]
  end

  skill -->|orchestrate| mcp
  mcp -->|内蔵| lib

  classDef skill fill:#fff3cd,stroke:#ffc107,color:#333
  classDef mcp fill:#cce5ff,stroke:#0066cc,color:#333
  classDef lib fill:#d4edda,stroke:#28a745,color:#333
  class S1,S2,S3,S4 skill
  class M1,M2,M3 mcp
  class L1 lib
```

## なぜ MCP ではなく Skill なのか

[Architecture E](https://github.com/shuji-bonji/houki-nta-mcp/blob/main/docs/DESIGN.md) の「**単一 MCP に責務を集中させない**」原則に基づきます:

- MCP は機械的な fetch + parse に専念
- 複数 MCP を跨ぐロジックを 1 つの MCP に寄せると、その MCP が family の hub になり Architecture E が崩れる
- 業法独占規定への注意喚起のような **人間向けの判断補助** は MCP の責務外

詳細は [`skills/houki-research/docs/ARCHITECTURE.md`](skills/houki-research/docs/ARCHITECTURE.md)。

## インストール

クライアントごとに 4 つの経路があります。

```mermaid
graph TB
  user[あなた]
  user --> A["A. 手動 clone<br/>(plugin manager 不要)"]
  user --> B["B. Cowork に .plugin を Upload<br/>(個人ユーザー)"]
  user --> C["C. Claude Code から<br/>/plugin marketplace add"]
  user --> D["D. Cowork Enterprise<br/>(組織管理者のみ)"]

  A --> dirA["~/.claude/skills/<br/>に直接配置"]
  B --> rel["GitHub Release から<br/>houki-research-X.Y.Z.plugin 取得"]
  C --> mp["shuji-bonji/claude-plugins<br/>(中央 marketplace)"]
  D --> mp

  classDef rec fill:#d4edda,stroke:#28a745,color:#333
  classDef ent fill:#e2e3e5,stroke:#6c757d,color:#333
  class B,C rec
  class D ent
```

| 経路                | 対象              | 手間 | 推奨度                     |
| ------------------- | ----------------- | ---- | -------------------------- |
| A. 手動 clone       | Claude Code       | 小   | 動作確認・編集したい人向け |
| B. .plugin Upload   | Cowork (個人)     | 最小 | **推奨 (個人 Cowork)**     |
| C. marketplace 経由 | Claude Code       | 最小 | **推奨 (Claude Code)**     |
| D. Org marketplace  | Cowork Enterprise | 中   | 組織管理者のみ             |

### A. 手動 clone (Claude Code)

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/shuji-bonji/houki-research-skill houki-research-skill
# Claude Code が自動的に skills/houki-research/SKILL.md を読み込む
```

その後、Claude Code で「houki-research skill を使って」と明示すると skill が起動します。

### B. Cowork (個人ユーザー・推奨)

個人の Cowork ユーザーは marketplace URL の追加 UI を持たないため、`.plugin` ファイルを直接アップロードする方式が標準です。

1. [Releases](https://github.com/shuji-bonji/houki-research-skill/releases) から最新の `houki-research-X.Y.Z.plugin` をダウンロード
2. Claude Desktop アプリを開き、Cowork タブへ
3. サイドバーの **Plugins** をクリック
4. **「Upload plugin」** ボタン (または「+」アイコン) から先ほどの `.plugin` ファイルを選択
5. 有効化

> アップロードした plugin はあなたのマシンにローカル保存されます。組織で共有したい場合は経路 D を参照。

### C. Claude Code (marketplace 経由・推奨)

```bash
# 1. shuji-bonji の marketplace を追加 (初回のみ)
/plugin marketplace add shuji-bonji/claude-plugins

# 2. plugin を install (v0.7.0 以上は houki-egov-mcp と houki-nta-mcp も一緒に入ります)
/plugin install houki-research@shuji-bonji
```

v0.7.0 から `houki-egov-mcp` と `houki-nta-mcp` を `dependencies` に宣言しているため、この 1 コマンドで条文と通達の両方を引ける状態になります。有効化も連動します。

ただし、入っただけでは全文検索は効きません。houki-egov-mcp は約 290 MB、houki-nta-mcp は 6 種別で約 100 分の取り込みが要ります。下記「前提となる MCP 群」のあとに続く各リポジトリの README を参照してください。

### D. Cowork Enterprise (組織管理者向け)

組織で全社員に配布したい場合は、Organization Settings から marketplace URL を登録します。**この機能は Enterprise admin のみ**が利用できます。

1. Organization Settings → Plugins → **「Add plugin」**
2. Source として **GitHub** を選択
3. URL に `https://github.com/shuji-bonji/claude-plugins` を入力
4. 利用許可するチームに per-user provisioning または auto-install を設定

詳細: [Manage Claude Cowork plugins for your organization](https://support.claude.com/en/articles/13837433-manage-claude-cowork-plugins-for-your-organization)

## 前提となる MCP 群

この節は、Skill を使う前に Claude に登録しておく MCP と、その版を確かめるためのものです。

| MCP / パッケージ                   | 要否 | 推奨バージョン | 動作する最低バージョン | リンク |
| ---------------------------------- | ---- | -------------- | ---------------------- | ------ |
| `@shuji-bonji/houki-egov-mcp`      | 必須 | v0.22.1 以上   | v0.2.0                 | [npm](https://www.npmjs.com/package/@shuji-bonji/houki-egov-mcp) · [GitHub](https://github.com/shuji-bonji/houki-egov-mcp) |
| `@shuji-bonji/houki-nta-mcp`       | 必須 | v0.28.1 以上   | v0.7.0（通達の手順は v0.11.0） | [npm](https://www.npmjs.com/package/@shuji-bonji/houki-nta-mcp) · [GitHub](https://github.com/shuji-bonji/houki-nta-mcp) |
| `@shuji-bonji/pdf-reader-mcp`      | 任意 | v0.46.0 以上   | v0.4.0                 | [npm](https://www.npmjs.com/package/@shuji-bonji/pdf-reader-mcp) · [GitHub](https://github.com/shuji-bonji/pdf-reader-mcp) |
| `@shuji-bonji/houki-abbreviations` | 各 MCP に内蔵 | — | v0.3.0           | [npm](https://www.npmjs.com/package/@shuji-bonji/houki-abbreviations) · [GitHub](https://github.com/shuji-bonji/houki-abbreviations) |

- 推奨バージョンは、Skill の文書と突き合わせた版です（`scripts/mcp-refs.config.json`）。この版以上なら、ツール名・引数名・エラーの `code` と手順が文書のとおりに動きます
- 推奨より古い版でも Skill は動きますが、手順の一部が使えないか、エラーの `code` や応答の文が文書と違います。版ごとの違いは [`docs/NOTES.md`](docs/NOTES.md) にあります
- marketplace 経由で install した場合、houki-egov-mcp と houki-nta-mcp は v0.7.0 から自動で入ります
- `pdf-reader-mcp` は、添付 PDF を表として取るときに使います。無ければ、`nta_inspect_pdf_meta` が返すファイルのパス（`saved[].path`）か URL と、読み方（`layout_note`）を、使っている PDF 読み取りツールに渡します（v0.13.0）
- Skill の文書は pdf-reader-mcp の引数を `filePath`・`splitColumns` のような camelCase で書いています。pdf-reader-mcp は v0.39.0 で引数名を snake_case（`file_path`・`split_columns`）から camelCase に変え、v0.41.0 からは古い名前を `INVALID_ARGUMENT` で拒みます。v0.38.0 以下を使う場合は、文書の引数名を snake_case に読み替えてください。houki-nta-mcp v0.28.1 以上が返す pdf-reader-mcp の呼び出し例も camelCase なので、pdf-reader-mcp v0.38.0 以下には渡せません
- pdf-reader-mcp v0.35.0 以上は、設定したフォルダーの中の PDF しか読みません。houki-nta-mcp が保存した添付 PDF（既定は `~/.cache/houki-nta-mcp/files`、`HOUKI_NTA_FILES_DIR` で変更）を表として取るには、このフォルダーを pdf-reader-mcp の `PDF_INPUT_DIRS`（MCP サーバーの `env`）か、`~/.config/pdf-agent-stack/config.json` の `inputDirs` に入れてください。plugin で入れた pdf-reader-mcp には環境変数が渡らないので、config.json を使います。設定が無いと、保存した PDF は `INVALID_ARGUMENT`（`detail.reason: "LOCATIONS_NOT_SET"`）で拒まれ、Skill は URL のまま本文として読みます（表としては取れません）。存在しないフォルダーは無視されるので、先に `nta_inspect_pdf_meta { save: true }` を 1 回呼ぶか、フォルダーを作ってから設定してください

```json
{ "inputDirs": ["/Users/me/.cache/houki-nta-mcp/files"] }
```

### ローカル DB

両 MCP の全文検索と国税庁の文書の検索は、ローカル DB を引きます。版を上げるときと、DB が見つからないときに確かめることです。

- houki-egov-mcp を v0.18.x 以前から v0.19.0 以上に上げたら、`npx -y @shuji-bonji/houki-egov-mcp@latest --bulk-download-everything` で DB を作り直してください。作り直した DB を v0.18.x 以前で開くと全テーブルが消えます（[詳細](docs/NOTES.md#houki-egov-mcp)）
- houki-egov-mcp を v0.21.0 以前から v0.21.1 以上に上げたら、同じコマンドを 1 回実行して全件を入れ直してください。v0.21.0 以前に作った DB は、ルビ（振り仮名）の付く字が条の見出し・本文の先頭に移っていて、`search_fulltext` で `幇助`・`心裡留保` などの語が当たりません。`--sync` では全体は直りません（[詳細](docs/NOTES.md#houki-egov-mcp)）
- houki-egov-mcp を v0.22.0 以上に上げたら、同じコマンドを 1 回実行して全件を入れ直してください。v0.22.0 で前文と附則の別表・様式・付録を取り込むようになり、v0.22.1 で取り込んだ字を XML に書かれた順に並べるようになりました。入れ直すまでは、`search_fulltext` の応答の `ingest.outdated` が `true` になり、`note` と `--status` の `[WARN]` が入れ直しを案内します（[詳細](docs/NOTES.md#houki-egov-mcp)）
- houki-nta-mcp を v0.23.x 以前から v0.24.0 以上に上げたときは、DB は最初に開いたときに移行されます。取り込み直しは要りません。v0.23.x 以前に戻すときは、`HOUKI_NTA_DB_PATH` で別の DB ファイルを指してください（[詳細](docs/NOTES.md#houki-nta-mcp)）
- 案内のコマンドは `npx -y @shuji-bonji/<パッケージ>@latest <フラグ>` の形です（houki-egov-mcp v0.20.0・houki-nta-mcp v0.25.0 以上）。この README と Skill の文書でフラグだけを書いているところ（`--bulk-download-everything` など）も、この形で実行してください
- 投入したはずなのに「DB に入っていません」と返るときは、投入したシェルで `--status` を実行し、表示される DB のパスを応答の `note` / `hint` のパスと比べてください。手順は [`docs/ERROR-HANDLING.md`](skills/houki-research/docs/ERROR-HANDLING.md) の「MCP サーバーが開いている DB を確かめる」にあります

セットアップの詳細は [houki-nta-mcp の HOUKI-FAMILY-INTEGRATION.md](https://github.com/shuji-bonji/houki-nta-mcp/blob/main/docs/HOUKI-FAMILY-INTEGRATION.md) を参照。

## ディレクトリ構成

```
houki-research-skill/
├── .claude-plugin/
│   └── plugin.json                 # Claude Code/Cowork plugin マニフェスト
├── skills/
│   └── houki-research/
│       ├── SKILL.md                # Claude が読み取るメインプロンプト
│       ├── docs/
│       │   ├── ARCHITECTURE.md     # Skill 層と MCP 層の分担
│       │   ├── BUSINESS-LAW.md     # 業法独占規定の詳細解説
│       │   ├── CITATION.md         # citation 標準フォーマット
│       │   ├── ERROR-CODES.md      # family の MCP が返す code の一覧 (正本は各 MCP の仕様)
│       │   └── ERROR-HANDLING.md   # エラー解釈ポリシー
│       ├── workflows/              # 横断 orchestration の典型ワークフロー (問いの形ごと)
│       │   ├── feasibility-check.md   # 実装前に、仕様が法令のどこに触れるか
│       │   └── tax-research.md        # 通達・Q&A から根拠条文へ
│       └── examples/               # LLM 向け few-shot
│           ├── invoice-registration.md
│           └── error-recovery-patterns.md
├── scripts/                        # CI の検査 (plugin には含めない)
│   ├── mcp-refs.config.json        # 突き合わせる MCP の版と code の正本の場所
│   ├── update-mcp-snapshots.mjs    # MCP の tools/list と code の正本から mcp-snapshots/ を作る
│   └── check-mcp-refs.mjs          # 文書のツール名・引数名・code を mcp-snapshots/ と突き合わせる
├── mcp-snapshots/                  # update-mcp-snapshots.mjs の出力 (自動生成)
├── docs/
│   └── NOTES.md                    # 前提となる MCP の版ごとの違い (人間向け)
├── README.md                       # このファイル (人間向け概要)
└── LICENSE                         # MIT
```

`.claude-plugin/plugin.json` は Claude Code / Cowork の plugin 仕様に準拠した manifest。`skills/houki-research/` 配下が実体で、`SKILL.md` が Claude にロードされるメインプロンプトです。

## 文書の検査（CI）

Skill の文書に書いたツールの呼び出し例とエラーの `code` が、MCP の実物と食い違わないように、CI（`.github/workflows/ci.yml`）で 2 つの検査をします。基準は `scripts/mcp-refs.config.json` に書いた版の MCP です。

| 検査 | 何と突き合わせるか | 見つけるもの |
| --- | --- | --- |
| ツール名・引数名 | 各 MCP の `tools/list` の応答の `inputSchema` | 呼び出し例のツール名が無い、引数名が `properties` に無い（`additionalProperties: false` の MCP では呼ぶと `INVALID_ARGUMENT` になる） |
| エラーの code | houki-egov-mcp・houki-nta-mcp の `specs/current/common_errors/spec.md`、pdf-reader-mcp の型 `LawErrorCode` | `docs/ERROR-CODES.md` の一覧と正本のずれ、文書に出てくる code が一覧に無い |

```bash
node scripts/check-mcp-refs.mjs          # 文書を mcp-snapshots/ と突き合わせる（ネットワーク不要）
node scripts/update-mcp-snapshots.mjs    # MCP の版を上げたら mcp-snapshots/ を作り直す（npm と GitHub に接続する）
node --test 'scripts/test/*.test.mjs'   # 検査スクリプト自体のテスト
```

週に 1 回（`.github/workflows/mcp-drift.yml`）、npm の最新版の MCP でも同じ検査を実行し、新しい版で文書が古くなっていないかを確かめます。

## 業法独占への配慮（重要）

> [!IMPORTANT]
> このスキルが担うのは **文献調査と情報整理** までです。個別の事案に法令を当てはめて結論を出す行為は、税理士法 52 条・弁護士法 72 条・司法書士法 3 条・社労士法 27 条が定める独占業務にあたることがあります。

当てはめを求められたときに何を返すかは、**応答型**として固定しています。

| | 内容 |
| --- | --- |
| 返すもの | 条文・通達・裁決の提示 (出典付き) / 制度の概観と改正履歴 / 論点の列挙 / 何が事実認定で決まるかの明示 |
| 返さないもの | 結論 / 可否の判定 / 金額の確定 / 書類の文案 |

> [!WARNING]
> 「返さないもの」は、注意喚起を添えても返しません。注意喚起は、返してよいものの書き方を定めるものであって、返さないものを返せるようにするものではありません。

各 MCP の応答には `legal_status` があり、法令・通達・参考情報で拘束力が違うことを示します。Claude はこれを引用したうえで、最終的な判断は税理士・弁護士・司法書士・社労士などの有資格者に委ねる旨を添えます。

詳細は [`skills/houki-research/docs/BUSINESS-LAW.md`](skills/houki-research/docs/BUSINESS-LAW.md)。

## ライセンス

MIT — 個人利用・学習用途のフォーク・改変・再配布を自由に許可します。

ただし、**業としての税務代理・税務書類作成・税務相談（税理士法 52 条が定める独占業務）への利用は想定外**であり、作者は一切の責任を負いません。

## 関連プロジェクト

| プロジェクト                                                                | 役割                                                                                  |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [shuji-bonji/claude-plugins](https://github.com/shuji-bonji/claude-plugins) | shuji-bonji の Claude 拡張全般を集めた marketplace (本 skill もここから install 可能) |
| [houki-nta-mcp](https://github.com/shuji-bonji/houki-nta-mcp)               | 国税庁 (通達・改正・文書回答・QA・タックスアンサー)                                   |
| [houki-egov-mcp](https://github.com/shuji-bonji/houki-egov-mcp)             | e-Gov (法律・政令・省令の本文)                                                        |
| [pdf-reader-mcp](https://github.com/shuji-bonji/pdf-reader-mcp)             | PDF 内部構造解析 + 表抽出                                                             |
| [houki-abbreviations](https://github.com/shuji-bonji/houki-abbreviations)   | 法令略称辞書 (共有ライブラリ)                                                         |

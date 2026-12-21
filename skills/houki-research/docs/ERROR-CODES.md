# ERROR-CODES — family の MCP が返すエラーの code の一覧

この文書は、Skill がエラー応答を解釈するときに、どの MCP がどの `code` を返しうるかを 1 か所で見渡すための一覧です。code の定義そのもの（正本）は各 MCP のリポジトリにあり、この一覧はそれをまとめたものです。

## 正本の場所

各 code の意味、どの場面でどの code を返すか、`retryable` を付けるかは、各 MCP の仕様が決めます。この一覧は決めません。

| MCP | code の正本 | どの場面で返すか |
| --- | --- | --- |
| houki-egov-mcp | [`specs/current/common_errors/spec.md`](https://github.com/shuji-bonji/houki-egov-mcp/blob/main/specs/current/common_errors/spec.md) の「エラーの code」の表 | 各ツールの `specs/current/<ツール名>/spec.md` |
| houki-nta-mcp | [`specs/current/common_errors/spec.md`](https://github.com/shuji-bonji/houki-nta-mcp/blob/main/specs/current/common_errors/spec.md) の「エラーの code」の表 | 各ツールの `specs/current/<ツール名>/spec.md` |
| pdf-reader-mcp | [`src/errors.ts`](https://github.com/shuji-bonji/pdf-reader-mcp/blob/main/src/errors.ts) の型 `LawErrorCode` | [`openspec/specs/common-errors/spec.md`](https://github.com/shuji-bonji/pdf-reader-mcp/blob/main/openspec/specs/common-errors/spec.md)（v0.19.0 以上）と、各ツールの `openspec/specs/<ツール名>/spec.md` |

エラー応答の形（`error` と `code` は必ず付き、`hint` / `next_actions` / `retryable` / `detail` は値があるときだけ付く）も、houki-egov-mcp と houki-nta-mcp の `common_errors` の spec.md が正本です。pdf-reader-mcp の応答の形は、上の `common-errors` の spec.md が正本で、v0.19.0 以上ではどのエラーにも `retryable` が付きます。

## 一覧と正本を揃える仕組み

この一覧が正本とずれていないかは、CI の `node scripts/check-mcp-refs.mjs` が確かめます。基準は `mcp-snapshots/` の JSON で、`node scripts/update-mcp-snapshots.mjs` が `scripts/mcp-refs.config.json` の版の MCP から作ります。

```mermaid
flowchart LR
  subgraph mcp["各 MCP のリポジトリ（正本）"]
    e["houki-egov-mcp<br/>common_errors/spec.md"]
    n["houki-nta-mcp<br/>common_errors/spec.md"]
    p["pdf-reader-mcp<br/>型 LawErrorCode"]
  end
  subgraph skill["houki-research-skill"]
    cfg["scripts/mcp-refs.config.json<br/>（突き合わせる版）"]
    snap["mcp-snapshots/*.json"]
    doc["docs/ERROR-CODES.md<br/>（この一覧）"]
    other["SKILL.md・docs・workflows・examples<br/>の本文に出てくる code"]
  end
  e --> snap
  n --> snap
  p --> snap
  cfg --> snap
  snap -->|"check-mcp-refs.mjs"| doc
  doc -->|"check-mcp-refs.mjs"| other
```

`check-mcp-refs.mjs` は次の 3 点を確かめ、1 つでも合わなければ CI が失敗します。

- 各 MCP の正本にある code が下の表にあり、その MCP の列に印がある
- 下の表で MCP の列に印のある code が、その MCP の正本にある
- Skill の文書の本文に出てくる code（`ARTICLE_NOT_FOUND` など）が、下の表にある

### code が増えたり変わったりしたときの順番

1. MCP のリポジトリで `common_errors` の spec.md を変える仕様 PR を出し、実装して公開する
2. この Skill の `scripts/mcp-refs.config.json` の版を上げ、`node scripts/update-mcp-snapshots.mjs` で `mcp-snapshots/` を作り直す
3. `node scripts/check-mcp-refs.mjs` が示す行に合わせて、この一覧と [`ERROR-HANDLING.md`](ERROR-HANDLING.md) の「コード別の標準対応」を直す

この Skill の側で code を先に決めて MCP に実装を求めることはしません。

## code の一覧

印（○）は、その MCP の正本（`scripts/mcp-refs.config.json` の版）の code の表に載っていることを表します。正本に載っていても今の版では返さない code があります（下の「正本に載っているが返さない code」）。

### 引数と呼び出しの誤り

| code | 意味 | houki-egov-mcp | houki-nta-mcp | pdf-reader-mcp |
| --- | --- | --- | --- | --- |
| `INVALID_ARGUMENT` | 引数が tools/list の inputSchema に合わない、または値の形がツールの受け付ける形でない。`detail.issues[]` に `{ path, message }` が入る。houki-egov-mcp v0.18.0 以上では、e-Gov が時点 `at` を受け付けないとき（2017-04-01 より前。`path: "at"`、`hint` に e-Gov の文）、外した引数 `domain` を `search_law` / `search_fulltext` に渡したとき、`law_type` に `ImperialOrdinance` を渡したとき（勅令は `ImperialOrder`）もこの code。houki-nta-mcp v0.24.0 以上では `nta_search_qa` に `domain` を渡したときも同じ。pdf-reader-mcp v0.35.0 以上では、読めるフォルダーの設定が無いとき（`detail.reason: "LOCATIONS_NOT_SET"`）と、`filePath` がそのフォルダーの外にあるとき（`detail.reason: "OUTSIDE_LOCATIONS"`）もこの code で、`detail.issues` は付かない。この 2 つは引数を直しても通らない（[`ERROR-HANDLING.md`](ERROR-HANDLING.md) の `INVALID_ARGUMENT` の節） | ○ | ○ | ○ |
| `INVALID_ARTICLE_NUM` | 条番号・号番号の書き方が受け付ける形でない | ○ | | |
| `UNKNOWN_TOOL` | 存在しないツール名を呼んだ | ○ | ○ | |
| `OUT_OF_SCOPE` | このサーバーの管轄でない資料を求めた（別の MCP で取る）。houki-egov-mcp では、法令名を受け取るツール、`search_law`（v0.16.0 以上）、`search_fulltext`（v0.18.0 以上。`keyword` 全体が管轄外の略称のとき）が返す | ○ | ○ | |

### 求めたものが無い

| code | 意味 | houki-egov-mcp | houki-nta-mcp | pdf-reader-mcp |
| --- | --- | --- | --- | --- |
| `LAW_NOT_FOUND` | 法令が見つからない。法令名の検索が成功して題名の完全一致が無かったとき（0 件、または部分一致だけ。部分一致があれば候補を `hint` と `next_actions` に入れる）と、law_id を決めた後に e-Gov が「その法令が無い」と答えたとき（404。`detail.cause` に e-Gov の code）に返す。どちらも houki-egov-mcp v0.18.0 以上で、v0.17.x は検索結果の先頭の法令を返し、404 は `SOURCE_API_ERROR` だった。検索が通信の失敗で終わったときは `SOURCE_*` | ○ | | |
| `ARTICLE_NOT_FOUND` | 法令・通達はあるが、求めた条・項・号（通達では条項）が無い | ○ | ○ | |
| `RANGE_NOT_FOUND` | 求めた編・章・節、または附則の番号が無い | ○ | | |
| `ATTACHMENT_NOT_FOUND` | 求めた添付ファイルが無い | ○ | | |
| `ABBREVIATION_NOT_FOUND` | 略称辞書に無い名前を指定した | | ○ | |
| `TSUTATSU_NOT_FOUND` | 求めた通達が、ローカル DB に無く国税庁サイトから取る先も無い。ローカル DB を開けないときも（houki-nta-mcp v0.26.0 以上。`nta_search_tsutatsu` と、国税庁サイトから取る先の無い通達の `nta_get_tsutatsu`） | | ○ | |
| `DOC_NOT_FOUND` | 求めた文書がローカル DB に無い（ローカル DB を開けないときも。houki-nta-mcp v0.26.0 以上の読むだけのツール）、または国税庁サイトにそのページが無い（`nta_get_qa` / `nta_get_tax_answer` の 404）か、`nta_get_tax_answer` で国税庁の索引にその番号が無い（houki-nta-mcp）／ PDF が見つからない（pdf-reader-mcp） | | ○ | ○ |

### 取得元（e-Gov・国税庁・PDF の URL）からの取得の失敗

| code | 意味 | houki-egov-mcp | houki-nta-mcp | pdf-reader-mcp |
| --- | --- | --- | --- | --- |
| `SOURCE_API_ERROR` | 取得元との通信が失敗した（HTTP の 5xx と、429 以外の 4xx）。時間切れ・429・接続できないときは下の 3 つの code で返す（houki-nta-mcp は v0.24.0 以上。v0.23.x まではどれもこの code だった）。ページが無い（404）ことや検索が成功して 0 件のことは含まない（`*_NOT_FOUND`） | ○ | ○ | ○ |
| `SOURCE_TIMEOUT` | 取得が時間切れになった | ○ | ○ | ○ |
| `SOURCE_RATE_LIMITED` | 取得元が回数制限を返した（HTTP 429） | ○ | ○ | |
| `SOURCE_UNAVAILABLE` | 取得元に接続できない（DNS の失敗・接続拒否・接続の切断） | ○ | ○ | ○ |

### PDF の中身の問題

| code | 意味 | houki-egov-mcp | houki-nta-mcp | pdf-reader-mcp |
| --- | --- | --- | --- | --- |
| `INVALID_PDF` | PDF が壊れていて読めない | | | ○ |
| `ENCRYPTED_PDF` | PDF が暗号化されていて読めない。pdf-reader-mcp はパスワードを受け取らないので、復号したファイルを渡さない限り読めない（v0.19.0 以上は `retryable: false`） | | | ○ |
| `UNSUPPORTED_PDF_FEATURE` | pdf-reader-mcp が扱えない PDF の機能（XFA フォームなど）を使っている | | | ○ |
| `FILE_TOO_LARGE` | ファイルが大きさの上限を超えている。houki-egov-mcp は `get_attachment` / `get_law_file` の `save: true` で、上限は 50 MB（`retryable: false`）。pdf-reader-mcp はローカルの PDF の上限が既定で 200 MiB（v0.27.0 以上。v0.26.x までは 50 MiB）、`read_url` のダウンロードの上限が既定で 50 MiB で、どちらも環境変数 `PDF_READER_MAX_FILE_SIZE_MB` / `PDF_READER_MAX_DOWNLOAD_SIZE_MB`（単位は MiB）で変えられる（v0.24.0 以上は `retryable: true`） | ○ | | ○ |

### `render_page` がページを画像にできない

| code | 意味 | houki-egov-mcp | houki-nta-mcp | pdf-reader-mcp |
| --- | --- | --- | --- | --- |
| `RENDERER_NOT_AVAILABLE` | `render_page` がページを画像にするための部品（任意の依存パッケージ `@hyzyla/pdfium`）を読み込めない。pdf-reader-mcp v0.19.0 以上で、`retryable: true`（部品を入れてから同じ呼び出しをすれば通る。サーバーの再起動は要らない）。ほかのツールはこの部品を使わないので返さない | | | ○ |
| `RENDERER_LIMIT_EXCEEDED` | `render_page` に渡したファイルが 4 GiB（4,294,967,295 バイト）以上で、ページを画像にするための部品が扱えない（部品の中のファイルの長さと位置が 32 ビットのため）。pdf-reader-mcp v0.26.0 以上で、`retryable: false`（`PDF_READER_MAX_FILE_SIZE_MB` を上げても通らないので `FILE_TOO_LARGE` とは分けている）。`detail` に `size_bytes` と `limit_bytes` が入る。ほかのツールは返さない | | | ○ |

### サーバー内部の失敗

| code | 意味 | houki-egov-mcp | houki-nta-mcp | pdf-reader-mcp |
| --- | --- | --- | --- | --- |
| `INTERNAL_ERROR` | サーバー内部の失敗（処理中の想定外の例外、ページの解析の失敗など） | ○ | ○ | ○ |

### 正本に載っているが返さない code

`scripts/mcp-refs.config.json` の版（この一覧の印を突き合わせた版）では、該当する code はありません。正本の表にある code は、どれもいずれかのツールが返します。版の数字は `scripts/mcp-refs.config.json` にだけ書き、この文書には書きません。

- houki-egov-mcp は v0.16.0 で、どのツールも返さない code を型から外しました（houki-egov-mcp #57）
- houki-nta-mcp は v0.24.0 で、国税庁サイトとの通信の失敗を houki-egov-mcp と同じ 4 つの code に分け、`SOURCE_TIMEOUT` と `SOURCE_RATE_LIMITED` も返すようになりました（houki-nta-mcp #120）。v0.23.x までは、この 2 つは正本の表にあってもどのツールも返さず、時間切れも 429 も `SOURCE_API_ERROR` でした

## `retryable` の読み方

再試行してよいかは、code から決めずに応答の `retryable` を見ます。同じ code でも、MCP と場面によって `retryable` が違います（例: `SOURCE_API_ERROR` は、5xx では `retryable: true` だが、429 以外の 4xx（403・400 など）を受けたときは `retryable: false`。houki-nta-mcp は v0.24.0 以上で、v0.23.x までは 4xx でも `retryable: true` だった）。`INTERNAL_ERROR` と `UNKNOWN_TOOL` は、houki-egov-mcp v0.17.0・houki-nta-mcp v0.23.0 以上では、どの場面でも `retryable: false` です（処理中の想定外の例外も、ページの解析の失敗も）。pdf-reader-mcp は v0.19.0 以上で、`retryable` の値を code ごとに 1 つに決めています（`INVALID_ARGUMENT`・`SOURCE_TIMEOUT`・`SOURCE_UNAVAILABLE`・`RENDERER_NOT_AVAILABLE` と、v0.24.0 以上の `FILE_TOO_LARGE` が `true`、ほかは `false`）。`retryable` が付かない応答の扱いと、再試行の回数は [`ERROR-HANDLING.md`](ERROR-HANDLING.md) に書きます。

## code の名前の付け方

MCP に新しい code を足すときに、family で揃えておきたい名前の付け方です。決めるのは各 MCP の仕様 PR です。

1. 大文字の英字・数字とアンダースコアで書く（`SCREAMING_SNAKE_CASE`）
2. MCP の名前を接頭辞にしない。取得元の失敗は、どの MCP でも `SOURCE_*` にする。どの取得元かは `detail.url` で分かる
3. 種類を表す形を使う: 入力の誤りは `INVALID_*`、無いものは `*_NOT_FOUND`、取得元の失敗は `SOURCE_*`、PDF の中身の問題は `INVALID_*` / `ENCRYPTED_*` / `UNSUPPORTED_*_FEATURE`、動かすための部品が無いときは `*_NOT_AVAILABLE`

## 関連

- [`ERROR-HANDLING.md`](ERROR-HANDLING.md) — エラーを受け取ったときの Skill の振る舞い（code ごとの対応・再試行・メッセージの書き方）
- [`../examples/error-recovery-patterns.md`](../examples/error-recovery-patterns.md) — エラーから別の経路に切り替える例

# 前提となる MCP の版ごとの違い

この文書は、Skill の手順が houki-egov-mcp・houki-nta-mcp のどの版から使えるかと、それより前の版で何が違うかをまとめたものです。README の「前提となる MCP 群」の表の詳しい説明にあたります。版は新しい順に並べています。

## houki-egov-mcp

### v0.22.1 — 取り込んだ字の並び

- 一括ダウンロードの取り込みで、本文の字を XML に書かれた順に並べます。v0.22.0 以前は、号と表が交互に並ぶ別表で「号、号、表、表」の順になり、文の途中に引用の表がある改正規定で引用の字が文の前に移って（`第二条中「表Ｃ」を削る。` が `表Ｃ第二条中「」を削る。`）、DB に入りました
- 取り込みの版（`INGEST_VERSION`）が 4 から 5 になります。v0.22.0 で作った DB を引くと、`search_fulltext` の `ingest` が `{ db_version: 4, current_version: 5, outdated: true }` になり、`note`・`next_actions` と `--status` の `[WARN]` が入れ直しを案内します。`--bulk-download-everything` を 1 回実行してください
- 語の検索の当たり外れは変わりません（字は全部入っていたため）。変わるのは `snippet` の字の並びです
- v0.22.1 で作った DB は v0.22.0 でも引けます（案内は出ません）

### v0.22.0 — 前文と附則の別表・様式・付録

- 一括ダウンロードで、前文と、附則の別表・様式・付録、本則の書式・付録も取り込みます。`search_fulltext` は前文を `article_num: "前文"`、附則の別表類を `附則(<n>) 別表(<m>)` で返します。v0.21.2 以前に作った DB では、これらの語は当たりません
- `search_fulltext` の `source: "bulk"` の応答に、常に `ingest`（`db_version`・`current_version`・`outdated`）が入ります。v0.21.2 以前に作った DB は `{ db_version: null, current_version: 4, outdated: true }` で、結果に加えて `note` と `next_actions`（`bulk_download_everything`）が入れ直しを案内します。`--status` も `[WARN]` の 1 行を出します。DB のスキーマの版（3）は変わらないので、DB はそのまま開けます
- `get_toc` の応答に `preamble`（前文の段落の数か `null`）が付き、前文がある法令は `markdown` の目次の最初に `- 前文` の行が入ります。附則ごとに `appendices`（`index`・`tag`・`title`・`related_article`）が付きます
- `get_law` が `article: "前文"` で前文を、`suppl_index` と新しい引数 `appendix`（1 以上の整数）で附則の別表・様式・付録を 1 つ返します。v0.21.2 以前は、`article: "前文"` が `INVALID_ARTICLE_NUM`、`appendix` が `INVALID_ARGUMENT` です
- `get_law_range` の `suppl_index` の範囲で、条（または項）の後に附則の別表類が入り、`range.appendices` に一覧が付きます
- v0.22.0 の DB は v0.21.2 以前でも引けますが、前文の行は `Preamble`、附則の別表の行は `附則(1) Appendix1` と表示されます

### v0.21.2 — `get_law` などが返す条文のルビ

- `get_law`・`get_law_range`・`get_toc` の `markdown` と見出し、`verify_citations` の条の見出しに、ルビ（振り仮名）の読みと傍点が入りません（刑法 62 条が `（幇助）`、`正犯を幇助した者は、従犯とする。`）。v0.21.1 以前は、読みが字のすぐ後ろに入ります（`（幇ほう助）`）
- v0.21.1 以上で入れ直した DB と合わせると、同じ条が `search_fulltext` と `get_law` で同じ字になります。`get_law` で取った文を `search_fulltext` の語にしても当たります
- 読みが要るときは、`get_law` の `format: "json"` の `data.node` で見られます（`Ruby` と `Rt` のノードが残ります）
- DB の入れ直しは要りません

### v0.21.1 — ルビの付く字の取り込み

- 一括ダウンロードの取り込みで、ルビ（振り仮名）の読みと傍点を取り込まず、ルビの付く字を条文の元の位置に置きます。v0.21.0 以前は、読みと字が条の見出し・本文の先頭に移り（刑法 62 条の見出しが `ほう幇（助）`）、`search_fulltext` で `幇助`・`心裡留保`・`失踪` などの語が当たりません
- v0.21.0 以前に作った DB は、v0.21.1 以上の `--bulk-download-everything`（全件の zip 約 290 MB）を 1 回実行して入れ直してください。DB の版（3）は変わらないので DB はそのまま開けますが、入れ直すまでルビ・上付き・下付き・数式を持つ条（全体の約 0.8%）は崩れたままです。`--sync` は差分に入っている法令しか入れ直しません
- 文の途中の上付き・下付き・数式の字も、条文の元の位置に入ります。上付き・下付きの印は付きません（`１０３`）
- `get_law`・`get_law_range`・`get_toc` は、v0.21.1 でもルビの読みを字のすぐ後ろに入れて返します（`幇ほう助`）。`search_fulltext` の `caption`・`snippet`（`幇助`）とは字が違います

### v0.21.0 — `get_toc` の `truncated_by`

- `get_toc` の応答に `truncated_by` が付きます。`depth` で枝を刈ったときは `"depth"`、刈らなかったときは `null` です。v0.20.x 以前は `truncated` だけです

### v0.20.0 — DB の状態ごとの案内と `--status`

- `search_fulltext` の `api-fallback` の `note` の先頭に DB のパスが入り、DB の状態ごとに文が分かれます
- `freshness.db_path` が付きます
- 案内のコマンドが `npx -y @shuji-bonji/houki-egov-mcp@latest <フラグ>` の形になります
- `--status` に「DB の場所の設定」の行と、同じフォルダーの別の DB の `[WARN]` の行が出ます

### v0.19.0 — DB の版 3

- `search_fulltext` は、版の合わない DB を使わずに `search_law` に切り替えます
- v0.18.x 以前に作った DB は使えません。v0.19.0 以上の `--bulk-download-everything`（全件の zip 約 290 MB）で作り直してください。作り直すまで、`search_fulltext` は条文本文を探しません
- 作り直した DB を v0.18.x 以前で開くと、全テーブルが消えます。作り直した後は、CLI と MCP サーバー（plugin）の版を v0.19.0 以上にそろえてください

### v0.18.0 — 法令の引き当て

- 法令名の完全一致が無いとき、候補付きの `LAW_NOT_FOUND` を返します
- 時点 `at` が 2017-04-01 より前のときは `INVALID_ARGUMENT` を返します
- `get_article_references` の `kind: "suppl"` と、`get_law` / `verify_citations` の `suppl_index` が使えます
- `search_fulltext` に管轄外の略称を渡すと `OUT_OF_SCOPE` を返します
- `search_law` / `search_fulltext` に `domain` を渡さないでください

### v0.17.0 — 応答の形

- `get_law_revisions` は施行日の新しい順に並びます
- `meta.at` など、値の無いキーが `null` で付きます
- `INTERNAL_ERROR` / `UNKNOWN_TOOL` は `retryable: false` です

### v0.16.0 — エラーの code

- `save: true` で上限を超えると `FILE_TOO_LARGE` を返します
- 検索の通信の失敗を、`LAW_NOT_FOUND` ではなく `SOURCE_*` で返します
- `search_law` に管轄外の略称を渡すと `OUT_OF_SCOPE` を返します

### v0.15.0 — 別表・様式の図

- feasibility-check の ⑤ で、別表・様式の図を `list_attachments` で取れます。それより前の版では、e-Gov のサイトで図を見ます

### v0.11.0 — 引用の実在確認

- 鉄則 4 の引用の実在確認（`verify_citations`）が使えます。それより前の版では、この手順を飛ばします

### v0.10.1 — 委任先をたどる

- feasibility-check の ⑤ で、委任先を `get_related_laws` / `get_article_references` でたどれます。それより前の版では、`law_type` を指定した `search_law` に切り替えます

### v0.6.0 — 枝番号の号

- 枝番号の号（`item: "12の8"`）を指定できます

### v0.5.3 — 全文検索と引数の検査

- `search_fulltext` と、`INVALID_ARGUMENT` の `detail.issues` が使えます

### v0.2.0 — 動作する最低版

- Skill は動きますが、この文書に書いた手順の多くが使えません

## houki-nta-mcp

### v0.28.1 — `nta_inspect_pdf_meta` の `next_actions[].example` の引数名

- pdf-reader-mcp への呼び出し例が、pdf-reader-mcp v0.39.0 以上の引数名になります。保存した PDF は `{ filePath }`、保存していない新旧対照表は `{ url, splitColumns: 2 }` です。そのまま pdf-reader-mcp に渡せます
- v0.28.0 以下は `{ file_path }` / `{ url, split_columns: 2 }` を返します。pdf-reader-mcp v0.41.0 以上はこの名前を `INVALID_ARGUMENT` で拒むので、`filePath` / `splitColumns` に直してから渡してください
- v0.28.1 以上の例は、pdf-reader-mcp v0.38.0 以下には渡せません（新しい名前を受け取らないため）。pdf-reader-mcp を v0.39.0 以上にしてください

### v0.28.0 — 配信網に拒否された取得（CLI）

- `--health-check` と `--check-baseline-drift` は、国税庁サイトへの取得が HTTP 403 で応答の `server` が `CloudFront` のとき、配信網に拒否された取得（`blocked`）として扱います。`--strict` では、拒否だけのとき終了コード 2 で終わります（v0.27.1 以前は 1）
- ツールの応答は変わりません。Skill の手順の変更はありません

### v0.27.1 — `nta_get_tsutatsu` の `ARTICLE_NOT_FOUND` の案内

- 取り込み済みの通達に求めた条項が無いとき、`hint` にコマンド（`npx -y @shuji-bonji/houki-nta-mcp@latest --bulk-download --tsutatsu="<正式名>"`）が入り、`next_actions` に `nta_search_tsutatsu` と `cli_bulk_download` が付きます。v0.27.0 以前は `hint` がフラグだけで、`next_actions` がありません
- `available_clauses` を返すとき、元になった条項の総数が `available_clauses_total` に付きます。50 件で切れたときは `hint` の末尾にその旨が入ります

### v0.27.0 — 入る権限の無いフォルダーの DB と、取り込めない通達

- 置き場所のフォルダー（またはパスの途中のフォルダー）に入る権限が無いローカル DB を「開けない」と判定します。`--status` は `[ERROR] DB を開けません: EACCES: パスの途中のフォルダーに入る権限がありません (<フォルダー>)` を出して終了コード 1 で終わり、読むだけのツールは `hint` が `ローカル DB（<パス>）を開けません` で始まる応答を返します。v0.26.x 以前は、`--status` が「DB がまだありません」を出して終了コード 0 で終わり、読むだけのツールは投入を案内しますが、投入しても直りません
- `nta_get_tsutatsu` で基本通達 4 種以外の通達（`電帳法取通` など）を求めると、投入のコマンドを案内せず、`hint` で今は取り込めないことを返します。v0.26.x 以前が案内するコマンドは、実行すると終了コード 2 で止まります

### v0.26.0 — 開けない DB

- ローカル DB を開けないとき、読むだけのツールは `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND`（`hint` が `ローカル DB（<パス>）を開けません` で始まる）を返します。v0.25.x 以前は `INTERNAL_ERROR` です
- 同じとき、書き戻す 3 ツール（`nta_get_tsutatsu` / `nta_get_qa` / `nta_get_tax_answer`）は DB を使わずに国税庁サイトから取って返し、MCP サーバーのログに `warn` の行を出します
- `--bulk-download-tax-answer` は、タックスアンサーの索引を DB に保存できなくても記事の取り込みを続け、`[WARN]` の行を出します

### v0.25.0 — DB の状態ごとの案内と `--status`

- 「DB に 1 件も無い」ときの `hint` の先頭に DB のパスが入り、DB の状態ごとに文が分かれます
- 検索 6 ツールに `freshness.db_path` が付きます（`freshness` は常に付きます）
- 案内のコマンドが `npx -y @shuji-bonji/houki-nta-mcp@latest <フラグ>` の形になります
- CLI の `--status` が使えます

### v0.24.1 — 索引から消えた文書と `freshness`

- 検索の `freshness` は、国税庁の索引から消えた文書を範囲に入れません

### v0.24.0 — 通信の失敗の code と DB の版 12

- 国税庁サイトとの通信の失敗を `SOURCE_TIMEOUT` / `SOURCE_RATE_LIMITED` / `SOURCE_UNAVAILABLE` / `SOURCE_API_ERROR` に分けます。403・400 の `SOURCE_API_ERROR` は `retryable: false` です
- `nta_get_tax_answer` で 8xxx 帯（災害関係）を取れます
- 事務運営指針の `legal_status.note` の文が変わります
- `nta_search_qa` に `domain` を渡さないでください
- DB の版が 12 になります。v0.23.x 以前で作った DB は、v0.24.0 の CLI かツールが最初に開いたときに、行を保ったまま移行されます。取り込み直しは要りません。移行した DB を v0.23.x 以前で開くと全テーブルが消えて作り直されるので、v0.23.x 以前に戻すときは `HOUKI_NTA_DB_PATH` で別の DB ファイルを指してください

### v0.23.0 — 応答の形

- 索引にある文書の `index_status: null` など、値の無いキーが `null` で付きます
- タックスアンサーに `basisDate` が付きます
- `INTERNAL_ERROR` / `UNKNOWN_TOOL` は `retryable: false` です

### v0.22.0 — 取得ツールの `DOC_NOT_FOUND`

- 改正通達・事務運営指針の取得で docId が無いときは `DOC_NOT_FOUND` を返します。それより前の版では `TSUTATSU_NOT_FOUND` です
- `nta_get_qa` / `nta_get_tax_answer` でページが無いときは `DOC_NOT_FOUND` を返します。それより前の版では `SOURCE_API_ERROR` です

### v0.20.0 — 改正通達の新旧対照表

- 改正通達の「別紙 N」が `comparison` で返ります。v0.19.x では、`kind` を付けずに全件を見ます

### v0.19.0 — 添付 PDF の読み方

- 添付 PDF の `read_strategy` / `layout_note` / `save: true` / `next_actions` が使えます。それより前の版では、`reader_hints.examples` の `url` を `read_url` に渡します

### v0.17.0 — 索引から消えた文書の印

- 索引から消えた文書に `index_status` が付きます

### v0.16.0 — 取得元の `source`

- 取得ツールの応答に `source` が付きます

### v0.14.1 — docId の誤りと未投入の見分け

- 取得ツールで、docId の誤りと DB への未投入を見分けられます

### v0.14.0 — 枝番号の号

- 枝番号の号の `item` を指定できます

### v0.13.0 — 検索の `DOC_NOT_FOUND`

- 検索で、その種別の文書が DB に 1 件も無いときに `DOC_NOT_FOUND` を返します

### v0.12.0 — 質疑応答事例から法律本文と通達へ

- 質疑応答事例の `related_laws` と `next_actions` で、法律本文と通達へ戻る手順が使えます

### v0.11.0 / v0.7.0 — 動作する最低版

- v0.11.0 以上なら、通達の手順が動きます
- v0.7.0 以上なら、Skill は動きます

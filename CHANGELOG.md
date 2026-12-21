# Changelog

## [0.21.6] - 2026-12-21

閉じる Issue: #38・#39

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.21.2 → 0.22.1、houki-nta-mcp 0.27.1 → 0.28.1。`mcp-snapshots/` を作り直しました。houki-egov-mcp は `get_law` に引数 `appendix` が増えました（ツール 14・code 14 のまま）。houki-nta-mcp は `version` と `errorCodesSource` の URL だけです（ツール 14・code 12 のまま）。README の推奨バージョンも同じ版にしました
- **houki-nta-mcp 0.28.1 の `next_actions[].example` をそのまま渡す手順にしました**（#39）: houki-nta-mcp 0.28.1 の `nta_inspect_pdf_meta` は、pdf-reader-mcp への呼び出し例を `{ filePath }`・`{ url, splitColumns: 2 }` で返します。0.21.5 で入れた「`file_path` / `split_columns` を直してから渡す」手順を、0.28.0 以下のときの扱いとして残し、0.28.1 以上ではそのまま渡すと書きました（`SKILL.md` 鉄則 3 の図と手順 3、`workflows/tax-research.md` ステップ ⑦、`examples/invoice-registration.md` ステップ ⑥・⑦、`examples/error-recovery-patterns.md`）。`examples/invoice-registration.md` の応答の例は 0.28.1 の `{ filePath }` にしました
- **pdf-reader-mcp の読めるフォルダーの設定を書きました**（#38）: pdf-reader-mcp 0.35.0 以上は、`PDF_INPUT_DIRS`（または `~/.config/pdf-agent-stack/config.json` の `inputDirs`）に設定したフォルダーの中のファイルしか読みません。設定が無いと、`nta_inspect_pdf_meta { save: true }` で保存した PDF の `filePath` を `INVALID_ARGUMENT`（`detail.reason: "LOCATIONS_NOT_SET"`）で拒みます。これまで Skill はこの拒否を「引数を直して呼び直す。ユーザーに見せない」と扱っていたため、引数を直し続けるか、ユーザーに伝えずに `read_url` に切り替えることになっていました
  - README の「前提となる MCP 群」に、houki-nta-mcp の保存先（既定は `~/.cache/houki-nta-mcp/files`）を `PDF_INPUT_DIRS` か config.json の `inputDirs` に入れる設定を足しました
  - `SKILL.md` 鉄則 3 の手順 3 と `workflows/tax-research.md` ステップ ⑦ に、この設定と、拒まれたときの扱いを足しました
  - `docs/ERROR-HANDLING.md` の `INVALID_ARGUMENT` の節に、`detail.reason` が `LOCATIONS_NOT_SET` / `OUTSIDE_LOCATIONS` のときの扱いを分けて書きました。別のパスを探さずにユーザーに設定を頼み、その間は `read_url` で URL のまま読み、表として取れなかったことを citation に書きます。`SKILL.md` のエラー表と `docs/ERROR-CODES.md` の `INVALID_ARGUMENT` の行にも同じ区別を足しました
- **houki-egov-mcp 0.22.0・0.22.1 の DB の入れ直しの案内**: 0.22.0 で前文と附則の別表・様式・付録を取り込むようになり、0.22.1 で取り込んだ字を XML の順に並べるようになりました。どちらも `--bulk-download-everything` での入れ直しが 1 回要ります。README の「ローカル DB」と `SKILL.md` の「利用前提」に、入れ直しのことと、`search_fulltext` の `ingest.outdated` の読み方を書きました。`SKILL.md` の「どの版の houki-egov-mcp で取り込んだかは応答からは分からない」は 0.21.2 以下のことにしました
- **`docs/NOTES.md`**: houki-egov-mcp の v0.22.1・v0.22.0、houki-nta-mcp の v0.28.1・v0.28.0 の節を足しました
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 94 か所、ツール名 279 か所、code 204 か所、ERROR-CODES.md の行 22）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました

## [0.21.5] - 2026-12-21

### Changed

- **`scripts/mcp-refs.config.json` の版**: pdf-reader-mcp 0.36.1 → 0.46.0。`mcp-snapshots/pdf-reader.json` を作り直しました。ツールは 19 → 20 で、`inspect_form` が増えました。code は 12 のままです
- **pdf-reader-mcp の引数名を camelCase に直しました**: pdf-reader-mcp は 0.39.0 で引数名を snake_case から camelCase に変え（`file_path` → `filePath`、`split_columns` → `splitColumns`、`compact_whitespace` → `compactWhitespace` など）、0.41.0 からは古い名前を `INVALID_ARGUMENT` で拒みます。週 1 回の MCP drift（2026-12-21、npm の最新版 0.46.0 との突き合わせ）が「`extract_tables` に引数 `file_path` はありません」など 11 件で失敗したことへの対応です。`SKILL.md`・`workflows/tax-research.md`・`examples/invoice-registration.md`・`examples/error-recovery-patterns.md`・`docs/CITATION.md` の呼び出し例と説明を新しい名前にしました
- **houki-nta-mcp の `next_actions[].example` を pdf-reader-mcp に渡すときの注意を足しました**: houki-nta-mcp 0.28.0 の `nta_inspect_pdf_meta` は、pdf-reader-mcp への呼び出し例を今も `{ file_path }`・`{ url, split_columns: 2 }` で返します。「`example` をそのまま渡す」と書いていた箇所（`SKILL.md` 鉄則 3、`workflows/tax-research.md` ステップ ⑦、`examples/` の 2 件）を、`filePath`・`splitColumns` に直してから渡す手順に変えました
- **README の推奨バージョン**: pdf-reader-mcp を v0.46.0 以上にしました。v0.38.0 以下では文書の引数名を snake_case に読み替える必要があることを書きました
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 278 か所、code 195 か所、ERROR-CODES.md の行 22）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました

## [0.21.4] - 2026-12-15

### Changed

- **`scripts/mcp-refs.config.json` の版**: pdf-reader-mcp 0.23.0 → 0.36.1。`mcp-snapshots/pdf-reader.json` を作り直しました。ツールは 18 → 19 で、`inspect_struct_parents` が増えました。`inspect_catalog` に引数 `outline_start` が増えました。このスキルの文書はどちらも使っていないので、手順の変更はありません
- **code の一覧に `RENDERER_LIMIT_EXCEEDED` を足しました**（11 → 12）。pdf-reader-mcp 0.26.0 で増えた code で、`render_page` に 4 GiB 以上のファイルを渡したときに `retryable: false` で返ります。週 1 回の MCP drift（2026-12-14、npm の最新版 0.36.1 との突き合わせ）が「`RENDERER_LIMIT_EXCEEDED` の行がありません」で失敗したことへの対応です。`docs/ERROR-CODES.md` に行を、`docs/ERROR-HANDLING.md` の「コード別の標準対応」に節を足しました。`docs/ERROR-CODES.md` の見出し「PDF を描画する部品が無い」は、2 つの code を含むので「`render_page` がページを画像にできない」に変えました
- **`FILE_TOO_LARGE` の pdf-reader-mcp の記述を直しました**: 上限を「50 MB」と書いていましたが、pdf-reader-mcp はローカルの PDF の既定が 200 MiB（0.27.0 以上）、`read_url` のダウンロードの既定が 50 MiB で、環境変数 `PDF_READER_MAX_FILE_SIZE_MB` / `PDF_READER_MAX_DOWNLOAD_SIZE_MB` で変えられます。0.24.0 以上は `retryable: true` です。`docs/ERROR-CODES.md` の行と `retryable` の説明、`docs/ERROR-HANDLING.md` の節を、houki-egov-mcp（50 MB、`retryable: false`）と分けて書きました

## [0.21.3] - 2026-12-14

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.21.1 → 0.21.2。`mcp-snapshots/houki-egov.json` を作り直しました。差分は `version` と `errorCodesSource` の URL だけです（ツール 14・code 14 のまま）。README の推奨バージョンも同じ版にしました
- **`docs/NOTES.md`**: houki-egov-mcp の v0.21.2 の節を足しました（houki-egov-mcp #127）。`get_law`・`get_law_range`・`get_toc`・`verify_citations` がルビの読みと傍点を返さなくなり、`search_fulltext` と同じ字になること、読みは `get_law` の `format: "json"` で見られること、DB の入れ直しは要らないことを書いています。手順（`SKILL.md`・`workflows/`）の変更はありません

## [0.21.2] - 2026-12-14

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.20.0 → 0.21.1、houki-nta-mcp 0.27.0 → 0.27.1。`mcp-snapshots/` を作り直しました。差分は `version` と `errorCodesSource` の URL だけです（ツール 14・code 14 / ツール 14・code 12 のまま）。0.21.1 の CHANGELOG に「egov 0.21.0 の追随と一緒に出します」と書いた分が入っていなかったので、ここで入れます。README の推奨バージョンも同じ版にしました
- **houki-egov-mcp v0.21.1 の DB の入れ直しの案内**（houki-egov-mcp #124）: v0.21.0 以前に作った DB は、ルビの付く字が条の見出し・本文の先頭に移っていて `search_fulltext` で当たらない語があること、v0.21.1 以上の `--bulk-download-everything` を 1 回実行して入れ直すことを、README の「ローカル DB」、`SKILL.md` の「利用前提」、`docs/NOTES.md` に書きました。`SKILL.md` には、ルビの付きそうな語で 0 件のときに DB が入れ直し前である可能性を伝えることも書きました
- **`docs/NOTES.md`**: houki-egov-mcp の v0.21.1・v0.21.0、houki-nta-mcp の v0.27.1 の節を足しました。v0.21.1 の節には、`get_law`・`get_law_range`・`get_toc` が今もルビの読みを字のすぐ後ろに入れて返すこと（`幇ほう助`）を書いています

- **`scripts/mcp-refs.config.json` の版**: pdf-reader-mcp 0.15.5 → 0.23.0。`mcp-snapshots/pdf-reader.json` を作り直しました。ツールは 19 → 18 で、0.17.0 で削除された `validate_tagged`・`validate_metadata` が無くなり、0.16.0 で足された `inspect_catalog` が増えました。0.20.0 で `get_page_count` に引数 `response_format` が増えました。このスキルの文書はどのツールも呼んでいないので、手順の変更はありません
- **code の一覧に `RENDERER_NOT_AVAILABLE` を足しました**（10 → 11）。pdf-reader-mcp 0.19.0 で増えた code で、`render_page` がページを画像にするための部品（`@hyzyla/pdfium`）を読み込めないときに返ります。週 1 回の MCP drift（2026-11-16、npm の最新版 0.23.0 との突き合わせ）が「`RENDERER_NOT_AVAILABLE` の行がありません」で失敗したことへの対応です。`docs/ERROR-CODES.md` に行を、`docs/ERROR-HANDLING.md` の「コード別の標準対応」に節を足しました
- **`docs/ERROR-CODES.md` の pdf-reader-mcp の記述を 0.19.0 以上に合わせました**: 「どの場面で返すか」の出どころを `openspec/specs/common-errors/spec.md` に変え、`ENCRYPTED_PDF` の意味から「パスワードが要る」を外し（pdf-reader-mcp はパスワードを受け取らない）、`retryable` が code ごとに 1 つの値で必ず付くことを書きました
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 277 か所、code 191 か所、ERROR-CODES.md の行 21）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました

## [0.21.1] - 2026-10-14

### Changed

- **`workflows/feasibility-check.md` のステップ ④**: `get_toc` の `depth: 2` の例の次に、`get_toc` の `truncated: true` は渡した `depth` で枝を刈った印（houki-egov-mcp v0.21.0 以上では `truncated_by: "depth"` が付く）で、続きを取る操作は無く、全階層が要るなら `depth` を省いて呼び直すこと、`get_law_range` の `range.truncated`（文字数の上限）とは意味が違うことを書きました（houki-egov-mcp #121、仕様 PR [#122](https://github.com/shuji-bonji/houki-egov-mcp/pull/122) の proposal.md「実装 PR で直す文書」4）。egov 0.21.0 の追随（`scripts/mcp-refs.config.json` と `mcp-snapshots/`）と一緒に出します

## [0.21.0] - 2026-10-12

**minor リリース** — `SKILL.md` 鉄則 3 に `nta_search_tsutatsu` の 0 件の応答の読み方を足し、LLM の動き（`hint` が無いことを不備と取らない、`search_notes` があれば語を変えて検索し直す）を変えるので、minor にしました（#30。houki-hub の `docs/reports/2026-10-12-integration-check.md` の Issue 候補 2）。

### Added

- **`SKILL.md` 鉄則 3 の「通達や質疑応答事例を先に引いたら、法律本文へ戻る」**: houki-nta-mcp の検索 6 ツールのうち `nta_search_tsutatsu` だけは結果を `hits` に入れ（文書系 5 ツールは `results`）、キーワードに合うものが無いときは `count: 0`・`hits: []` と `message`（`"<keyword>" にマッチする clause はありません`）を返して `hint`・`next_actions`・`base_laws_by_tsutatsu` が付かないこと（SPEC-NTA-SEARCH-TSUTATSU-005）を足しました。文書系 5 ツールの `results: []` と `hint` の形と並べ、どちらも「その語を含む文書は無い」という検索結果として扱い、`search_notes` が付いていれば語を変えて検索し直すことを書きました
- **`docs/ERROR-HANDLING.md` の「`next_actions` が `cli_bulk_download` の …」の節の末尾**: 「キーワードに合わないだけの 0 件」の 1 文を、文書系 5 ツールと `nta_search_tsutatsu` の 0 件の応答を並べた表にしました。`search_notes` が付く 2 つの場面（2 文字の語の部分一致、通称の法令名への展開。SPEC-NTA-SEARCH-TSUTATSU-006・008）と、付かない場面（007）も書きました

### 確かめたこと

- 2026-10-12 JST に houki-nta-mcp v0.27.0（plugin 版）の `nta_search_tsutatsu` を `{ keyword: "存在しない語句ゼロ件" }` と `{ keyword: "社宅" }` で呼び、前者は `count: 0`・`hits: []`・`message` と `freshness`・`legal_status` だけ、後者はそれに `search_notes[0]`（「3 文字未満」と「0 件でも「該当なし」とは限らない」を含む）が付くことを確かめました。`hint` と `next_actions` はどちらにも付きませんでした
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 275 か所、code 188 か所）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました

## [0.20.1] - 2026-10-12

**patch リリース** — `docs/ERROR-CODES.md` の版の数字の食い違いを直しただけで、手順も code の一覧も変えていないので、patch にしました（#31）。

### Fixed

- **`docs/ERROR-CODES.md` の「正本に載っているが返さない code」**: 「表の版（houki-egov-mcp v0.19.0・houki-nta-mcp v0.24.0）では」と書いていましたが、突き合わせている版は `scripts/mcp-refs.config.json` の houki-egov-mcp 0.20.0 / houki-nta-mcp 0.27.0 でした。`node scripts/check-mcp-refs.mjs` は code の有無しか見ないので、この文の数字が古くなっても CI では見つかりません。数字を書き直すのではなく、文から版の数字を外して「`scripts/mcp-refs.config.json` の版では」とし、版の数字は `scripts/mcp-refs.config.json` の 1 か所にだけ置くことにしました。「code の一覧」の冒頭の印（○）の説明にも、突き合わせた版が `scripts/mcp-refs.config.json` の版であることを書きました（houki-hub の `docs/reports/2026-10-12-integration-check.md` の Issue 候補 3）

### 確かめたこと

- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 261 か所、code 188 か所）。`表の版` で grep し、同じ書き方の文が他の文書に無いことを確かめました

## [0.20.0] - 2026-10-09

**minor リリース** — houki-nta-mcp 0.27.0（2026-10-09 publish。#154・#155）に追随します。表と説明を直すだけでなく、`SKILL.md` の鉄則 5 の表に、取り込めない通達の `TSUTATSU_NOT_FOUND` で投入を勧めずに通達なしで部分回答する行を足し、LLM の動きを変えるので、minor にしました。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-nta-mcp 0.26.0 → 0.27.0。`mcp-snapshots/houki-nta.json` を作り直しましたが、ツール名・引数名・code の一覧は変わらず、版と `errorCodesSource` のタグだけが変わりました（ツール 14、code 12）
- **`docs/ERROR-HANDLING.md` の `cli_bulk_download` の `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND`**: `hint` の先頭の表の `ローカル DB（<パス>）を開けません` の行の開けない場面に、置き場所のフォルダー（またはパスの途中のフォルダー）に入る権限が無いとき（v0.27.0 以上）を足しました。このときの `detail.cause` は `EACCES: パスの途中のフォルダーに入る権限がありません (<フォルダー>)` で、括弧の中のフォルダーの権限を直すか、`HOUKI_NTA_DB_PATH` で入れるフォルダーの DB を指すことを伝えます（SPEC-NTA-DB-SCHEMA-021・029）。表の前の段落に、v0.26.x 以前は同じ場面でファイルが無いときの `hint` と `cli_bulk_download` を返し、案内どおりに投入しても `[ERROR] DB を開けません` で止まることを書きました
- **`docs/ERROR-HANDLING.md` の書き戻す 3 ツールの段落**: 国税庁サイトに取りに行く先の無い通達（SPEC-NTA-GET-TSUTATSU-007）は、v0.26.x では DB を開けないときに表の最後の行の応答になり、v0.27.0 以上では DB を開けるときと同じ「今は取り込めない」応答（`retryable` と `detail` は付かない）になることに直しました（SPEC-NTA-DB-SCHEMA-030）
- **`docs/ERROR-HANDLING.md` の「MCP サーバーが開いている DB を確かめる（`--status`）」**: houki-nta-mcp v0.27.0 以上では、置き場所のフォルダーに入る権限が無いときも `[ERROR] DB を開けません: EACCES: …` で終了コード 1 になること、v0.26.x 以前は同じ場面で `  (DB がまだありません — …)` を出して終了コード 0 で終わり、投入しても直らないことを足しました（SPEC-NTA-CLI-STATUS-004・007）
- **`workflows/feasibility-check.md` の ⑤'**: 基本通達 4 種以外の通達を `nta_get_tsutatsu` で求めたときの `TSUTATSU_NOT_FOUND` の `hint`（v0.27.0 以上）と、v0.26.x 以前の案内のコマンドを実行させないことを足しました
- **README の「前提となる MCP 群」**: 推奨最小バージョンの表の 1 つのセルに版ごとの違いを書き足してきたため、1 行が長くなり読みにくくなっていました。表を「要否」「推奨バージョン」（Skill の文書と突き合わせた版。`scripts/mcp-refs.config.json`）「動作する最低バージョン」の列に分け、版ごとの違いは新しい `docs/NOTES.md` に MCP ごと・版ごとの見出しで移しました。houki-nta-mcp v0.27.0 の 2 つの変更（入る権限の無いフォルダーの DB を「開けない」と判定すること、4 種以外の通達に投入を案内しないこと）も `docs/NOTES.md` に書きました。ローカル DB の注意書き（`[!IMPORTANT]`・`[!NOTE]`）は、「ローカル DB」の小見出しの箇条書きにしました

### Added

- **`SKILL.md` の鉄則 5 の表**: `TSUTATSU_NOT_FOUND` で `hint` が `この通達（<正式名>）は、今は取り込めません` で始まるときの行を足しました。基本通達 4 種以外の通達は houki-nta-mcp では取れないので、フォールバックも投入の案内もせず、通達なしで法律本文と国税庁サイトの案内までで部分回答します（SPEC-NTA-GET-TSUTATSU-007）。v0.26.x 以前は同じ場面で `cli_bulk_download`（`--bulk-download --tsutatsu=…`）が付きますが、実行すると終了コード 2 で止まる（SPEC-NTA-CLI-BULK-DOWNLOAD-011）ので実行させず、`error` が `ライブ取得用 URL も未登録です` で終わることで見分けます。`cli_bulk_download` の行にも、この場面を除くことを書きました
- **`docs/ERROR-HANDLING.md` の `LAW_NOT_FOUND` / `ARTICLE_NOT_FOUND` / `TSUTATSU_NOT_FOUND` / `DOC_NOT_FOUND` の節**: 上の行の詳しい説明として、版ごとの `hint`・`next_actions`・見分け方の表を足しました。`cli_bulk_download` の節の見分けの段落にも、v0.26.x 以前のこの場面は投入で直らないことを足しました

### 確かめたこと

- 2026-10-09 JST に `開けな` / `EACCES` / `TSUTATSU_NOT_FOUND` / `--tsutatsu` / `電帳法` で grep し直しました（CHANGELOG を除く）。houki-nta-mcp の proposal.md の表に無かった古い文として、`docs/ERROR-HANDLING.md` の書き戻す 3 ツールの段落の 007 の文を直しました。`docs/ERROR-HANDLING.md` の「`next_actions` が `cli_bulk_download` の …」の節の冒頭の説明と `docs/ERROR-CODES.md` の `TSUTATSU_NOT_FOUND` の行は、proposal.md のとおり 0.27.0 でも古くならない（code は同じ）ので、そのままにしました。`docs/ERROR-HANDLING.md` の `INTERNAL_ERROR` の例外の段落は v0.25.x 以前の場面の列挙なので、入る権限の無いフォルダーは足していません。`SKILL.md`・`workflows/tax-research.md`・`workflows/feasibility-check.md` の `開けない` は houki-egov-mcp の `search_fulltext` の話で、`examples/electronic-bookkeeping.md` の `電帳法` は版を書いた実測の記録なので、変えていません
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 261 か所、code 188 か所）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました。`node scripts/update-mcp-snapshots.mjs --check` も 3 つとも一致しました

## [0.19.1] - 2026-10-09

**patch リリース** — houki-nta-mcp 0.26.0（2026-10-07 publish。#144・#145）に追随します。ローカル DB を開けないときの応答の表と説明を直しただけで、呼び出しの手順は足していないので、patch にしました。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-nta-mcp 0.25.0 → 0.26.0。`mcp-snapshots/houki-nta.json` を作り直しましたが、ツール名・引数名・code の一覧は変わらず、版と `errorCodesSource` のタグだけが変わりました（ツール 14、code 12）
- **`docs/ERROR-HANDLING.md` の `cli_bulk_download` の `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND`**: `hint` の先頭の表に `ローカル DB（<パス>）を開けません`（v0.26.0 以上）の行を足しました。`next_actions` は無く、`retryable: false`、開けない理由は `detail.cause` で、パス・権限・ファイルを確かめて直し、`--status` で理由を見ることを伝えます（SPEC-NTA-DB-SCHEMA-029、SPEC-NTA-COMMON-ERRORS-006）。「いずれも `next_actions` の `action` が `cli_bulk_download`」は、投入で直る場面に限る文にし、`cli_bulk_download` も `available_doc_ids` も無いときは `hint` の先頭で見分けることを足しました。書き戻す 3 ツール（`nta_get_tsutatsu` / `nta_get_qa` / `nta_get_tax_answer`）が DB を開けないときも国税庁サイトから取って返し、DB に書かないこと（SPEC-NTA-DB-SCHEMA-030）も書きました
- **`docs/ERROR-HANDLING.md` の `INTERNAL_ERROR` / `UNKNOWN_TOOL`**: 例外に、houki-nta-mcp v0.25.x 以前では DB を開けないときも `INTERNAL_ERROR`（`detail.cause` が `file is not a database` など）で、不具合ではないので報告を勧めないことを足しました。v0.26.0 以上では同じ場面が `INTERNAL_ERROR` にならないこと、DB を開けた後の SQL の失敗は今までどおり `INTERNAL_ERROR` であることも書きました
- **`docs/ERROR-HANDLING.md` の「MCP サーバーが開いている DB を確かめる（`--status`）」**: houki-nta-mcp で DB を開けないとき、`--status` が `[ERROR] DB を開けません: <文>` を出して終了コード 1 で終わり、その文が応答の `detail.cause` と同じであることを足しました（SPEC-NTA-CLI-STATUS-007）
- **`docs/ERROR-CODES.md` の `TSUTATSU_NOT_FOUND`・`DOC_NOT_FOUND`**: ローカル DB を開けないときも返すこと（houki-nta-mcp v0.26.0 以上）を足しました
- **`SKILL.md` の鉄則 5 の表**: `hint` が `ローカル DB（<パス>）を開けません` で始まる `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND` の行を足しました。「該当なし」と答えず、投入も案内せず、`hint` の内容をユーザーに伝えます。`docs/ERROR-HANDLING.md` の表の行と同じ扱いを、鉄則 5 から引けるようにしたものです
- **README の推奨最小バージョンの表**: houki-nta-mcp に v0.26.0 の 3 つの変更（開けない DB の `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND`、書き戻す 3 ツールの国税庁サイトからの取得と `warn`、`--bulk-download-tax-answer` の `[WARN]`）を足しました

### 確かめたこと

- 2026-10-09 JST に `開けな` / `INTERNAL_ERROR` / `cli_bulk_download` / `bulk-download-tax-answer` / `索引` で grep し直しました（CHANGELOG を除く）。`examples/error-recovery-patterns.md` のシナリオ 2 の「DB に 1 件も入っていない場合」は、DB を開ける場面の文なので、そのままにしました。`docs/ERROR-CODES.md` の `INTERNAL_ERROR` の行と `docs/ERROR-HANDLING.md` の基本フローの図は、MCP を分けない一般の説明なので変えていません。`SKILL.md`・`workflows/`・`docs/ARCHITECTURE.md` の `開けない` は houki-egov-mcp の `search_fulltext` の話で、`索引` は国税庁の索引から消えた文書の話なので、0.26.0 では古くなっていません。`--bulk-download-tax-answer` を書いた箇所は Skill にありませんでした
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 256 か所、code 176 か所）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました。`node scripts/update-mcp-snapshots.mjs --check` も 3 つとも一致しました

## [0.19.0] - 2026-10-05

**minor リリース** — houki-egov-mcp 0.19.1・0.20.0 / houki-nta-mcp 0.24.1・0.25.0 に追随します。4 つの版とも 2026-10-04〜05 に publish されました。文の言い換えだけでなく、「DB が見つからない」ときに `--status` で DB の場所を確かめる手順を足したので、minor にしました。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.19.0 → 0.20.0、houki-nta-mcp 0.24.0 → 0.25.0。`mcp-snapshots/` を作り直しましたが、ツール名・引数名・code の一覧は変わらず、版と `errorCodesSource` のタグだけが変わりました（ツール 14 / 14、code 14 / 12）
- **`docs/ERROR-HANDLING.md` の `cli_bulk_download` の `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND`**: nta 0.25.0 の `hint` の先頭ごとの表（ファイルが無い・`HOUKI_NTA_DB_PATH` が指すファイルが無い・版の記録が無い・その種別が無い・版が古い・新しい・読めない）に直しました（SPEC-NTA-DB-SCHEMA-029・021）。「`hint` が「MCP サーバーが開いている DB（…）の版」で始まるときは」の見分けの文は v0.24.x の文として残し、メッセージ整形例のコマンドとパスを新しい形にしました
- **`search_fulltext` の `api-fallback` の説明**（`SKILL.md`・`workflows/tax-research.md`・`workflows/feasibility-check.md`・`docs/ARCHITECTURE.md`）: egov 0.20.0 で、開けない DB には `bulk_download_everything` を案内しなくなったので、「`next_actions` に `bulk_download_everything` があればそのコマンド、無ければ `note` の続きの文」で案内する書き方にしました（SPEC-EGOV-SEARCH-FULLTEXT-044）
- **案内のコマンドの形**: `houki-egov-mcp --<フラグ>` / `houki-nta-mcp --<フラグ>` と書いていた箇所（README、`SKILL.md`、`workflows/tax-research.md`、`docs/ERROR-HANDLING.md`、`examples/error-recovery-patterns.md`）を `npx -y @shuji-bonji/<パッケージ>@latest --<フラグ>` にしました（SPEC-EGOV-DB-SCHEMA-029、SPEC-NTA-DB-SCHEMA-027）。`examples/error-recovery-patterns.md` のシナリオの `hint` は v0.22.0 の実測で、末尾のコマンドだけを v0.25.0 の形に直したことを書きました
- **`docs/ARCHITECTURE.md` の応答契約の `freshness` の行**: `db_path`、houki-egov-mcp の `search_fulltext`、値が無いときは `null` になること（nta 0.25.0 は常に付く。egov 0.20.0 は常に 5 つのキー）を足しました
- **README の推奨最小バージョンの表**: houki-egov-mcp に v0.20.0、houki-nta-mcp に v0.24.1・v0.25.0 の変更を足しました

### Added

- **`docs/ERROR-HANDLING.md` の「`search_fulltext` の `api-fallback`」**: egov 0.20.0 の `note` の先頭 7 つと、DB の状態・`next_actions`・ユーザーに伝えることの表です。v0.19.x 以前の `note` の先頭と、`freshness.db_path`（SPEC-EGOV-SEARCH-FULLTEXT-043）も書きました
- **`docs/ERROR-HANDLING.md` の「MCP サーバーが開いている DB を確かめる（`--status`）」**: 投入したはずなのに DB が見つからないとき、投入したシェルで両 MCP の `--status` を実行し、2 行目の DB のパス・3 行目の「DB の場所の設定」・同じフォルダーの別の DB の `[WARN]` を応答のパスと比べる手順です（SPEC-EGOV-CLI-STATUS-013・014、SPEC-NTA-CLI-STATUS-001・002）
- **`SKILL.md` の「利用前提」と README**: 案内のコマンドが npx の形になったこと、フラグだけを書いた箇所もこの形で実行すること、DB の場所は `--status` で確かめることを足しました
- **`SKILL.md` の索引から消えた文書の節**: nta 0.24.1 から、索引から消えた文書は `freshness` の範囲に入らず、投入をやり直せば `fresh` に戻ることを足しました（SPEC-NTA-SEARCH-RULES-017）

### 確かめたこと

- 2026-10-05 JST に `houki-egov-mcp --` / `houki-nta-mcp --` / `api-fallback` / `MCP サーバーが開いている DB` / `cache.db` / `laws.db` / `db_path` / `freshness` / `--status` で grep し直しました。egov 0.19.1 の `--sync` の「状態の更新」の行と `[WARN] 施行日が last_sync_date …` は、Skill が `--sync` の出力を引用していないので足していません。`examples/invoice-registration.md` 38・39 行目は版を書いた実測の記録なので、そのままにしました
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 251 か所、code 160 か所）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通りました

## [0.18.0] - 2026-10-04

**minor リリース** — houki-egov-mcp 0.18.0・0.19.0 / houki-nta-mcp 0.24.0 に追随。3 つの版とも 2026-10-04 に publish された。houki-hub `docs/DECISIONS.md`（2026-09-29）の T2 の「互換の扱い」に従い、MCP を publish した日に `docs/ERROR-CODES.md` を直す。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.17.0 → 0.19.0、houki-nta-mcp 0.23.0 → 0.24.0。`mcp-snapshots/` の差分は、egov の `get_law` に `suppl_index` が増え、`search_law` / `search_fulltext` から `domain` が消えたこと、nta の `nta_search_qa` から `domain` が消え、code に `SOURCE_UNAVAILABLE` が増えたこと（ツールは 14 / 14、code は 14 / 12）
- **`docs/ERROR-CODES.md`**: 各 MCP の `specs/current/common_errors/spec.md` に合わせた
  - `LAW_NOT_FOUND`: 題名の完全一致が無いとき（候補を `hint` と `next_actions` に入れる）と、law_id を決めた後の e-Gov の 404 を足した（SPEC-EGOV-COMMON-ERRORS-032・033）
  - `INVALID_ARGUMENT`: 時点 `at` が 2017-04-01 より前のとき、外した `domain` を渡したとき、`law_type` の `ImperialOrdinance` を足した（SPEC-EGOV-COMMON-ERRORS-033、SPEC-EGOV-SEARCH-LAW-016・018、SPEC-EGOV-SEARCH-FULLTEXT-022・038、SPEC-NTA-SEARCH-QA-010）
  - `OUT_OF_SCOPE`: 返すツールに `search_fulltext` を足した（SPEC-EGOV-SEARCH-FULLTEXT-037）
  - `SOURCE_UNAVAILABLE` の houki-nta-mcp の列に印を付け、`SOURCE_API_ERROR` の「houki-nta-mcp は時間切れ・429・接続できないときもこの code」を外した。「正本に載っているが返さない code」から nta の `SOURCE_TIMEOUT` / `SOURCE_RATE_LIMITED` を外した（SPEC-NTA-COMMON-ERRORS-018・019、houki-nta-mcp #120）
  - `DOC_NOT_FOUND`: `nta_get_tax_answer` で国税庁の索引に番号が無いときを足した。「`retryable` の読み方」の例を、両 MCP とも 429 以外の 4xx は `retryable: false` にした
- **`docs/ERROR-HANDLING.md`**: 基本フローの図で `SOURCE_RATE_LIMITED` を retry しない枝に分けた。「retry の回数」の節を足し、「1 回のエラーにつき retry 1 回」と「同じセッションで合わせて 2 回まで」を分けて書いた（これまで節ごとに「1 回まで」「1〜数回」「最大 2 回まで」と揃っていなかった。houki-nta-mcp #120 の 2026-10-03 JST のコメント）。`SOURCE_TIMEOUT` / `SOURCE_UNAVAILABLE`・`SOURCE_RATE_LIMITED`・`SOURCE_API_ERROR` の節を nta 0.24.0 の分け方に合わせた。`INVALID_ARGUMENT`（`at` の範囲・`domain`・`ImperialOrder`）、`LAW_NOT_FOUND`（候補付き・404）、`OUT_OF_SCOPE`（`search_fulltext`）、nta 0.24.0 の DB の版が合わないときの読むだけのツールの `hint` を足した
- **`examples/error-recovery-patterns.md` のシナリオ 4**: `SOURCE_TIMEOUT` の例を nta 0.24.0 の応答の形（`error`・`hint` の文、`tool`・`url`、`detail.cause` 無し）にし、v0.23.x までは `SOURCE_API_ERROR` で返ることと、サーバーの中で 4 回まで要求することを足した
- **`workflows/feasibility-check.md` のステップ ③**: 「分野だけ」の行の `search_law { "keyword": "<語>", "domain": "tax" }` を `search_fulltext` に替えた（egov 0.18.0 で `domain` を外した。#55）。`scripts/test/tool-refs.test.mjs` の同じ例も `law_type` に替えた
- **`search_fulltext` の `api-fallback` の説明**（`SKILL.md`・`workflows/tax-research.md`・`workflows/feasibility-check.md`・`examples/invoice-registration.md`・`docs/ARCHITECTURE.md`）: egov 0.19.0 では DB の版が合わないとき（0.18.x 以前に作った古い版、新しい版、読めない版）も `search_law` に切り替え、`note` で案内することを足した（SPEC-EGOV-SEARCH-FULLTEXT-039・040）
- **`SKILL.md` と `workflows/tax-research.md` のタックスアンサーの手順**: 「8xxx 帯の docId は `nta_get_tax_answer` で取れない」を、v0.24.0 以上では取れる（houki-nta-mcp #128）、v0.23.x 以前は今までどおり `results[].sourceUrl` を案内する、に直した
- **`SKILL.md` の鉄則 5 の表**: `SOURCE_TIMEOUT` / `SOURCE_UNAVAILABLE` の retry の回数を `docs/ERROR-HANDLING.md` の「retry の回数」に合わせた
- **README の推奨最小バージョンの表**: houki-egov-mcp に v0.18.0・v0.19.0、houki-nta-mcp に v0.24.0 の変更を足した

### Added

- **`SKILL.md` の「利用前提」と README**: egov 0.19.0 の DB の作り直し（版 3。0.18.x 以前に作った DB は使えず、`--bulk-download-everything` で作り直す。作り直した DB を 0.18.x 以前で開くと全テーブルが消える）と、nta 0.24.0 の DB の移行（版 12。取り込み直しは要らない。移行した DB を 0.23.x 以前で開くと作り直される）を足した
- **`workflows/feasibility-check.md` の `references[].kind` の表**: `suppl`（本文の「附則第N条」。`resolved: false`。SPEC-EGOV-GET-ARTICLE-REFERENCES-047）の行を足した。条を持たない `external` の `next_actions` が `get_toc` になること（052）と、`delegations[].target_law` が常にあり `null` になりうること（012・031・049）も足した
- **`docs/CITATION.md` の `verify_citations`**: 附則の条を引用するときの `suppl_index`（SPEC-EGOV-VERIFY-CITATIONS-046・047）と、`at` が 2017-04-01 より前のときのツール全体の `INVALID_ARGUMENT`（048）を足した

### 確かめたこと

- 2026-10-04 JST に `skills/houki-research/` を grep した範囲で、`search_fulltext` の段落だけの附則のヒット（`附則(<n>) intro`。egov 0.19.0 で `附則(<n>)`、#101）、`explain_law_type` の `通達` の `aliases` の `通知`（#62）、`law_type` の `ImperialOrdinance`、`nta_search_qa` の `domain`、事務運営指針の `legal_status.note` を載せた箇所は無かった
- `node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 239 か所、code 158 か所）。`node --test 'scripts/test/*.test.mjs'` は 19 件とも通った

## [0.17.1] - 2026-10-03

**patch リリース** — `workflows/tax-research.md` の 1 文を、houki-nta-mcp の `resolve_abbreviation` の仕様に合わせた（#24）。突き合わせる MCP の版と `mcp-snapshots/` は変えていない。

### Fixed

- **`workflows/tax-research.md` のステップ ②**: `source_mcp_hint` の値を `"egov"` / `"nta"` と書いていたのを、応答の値どおり `"houki-egov"` / `"houki-nta"` にした。フィールドも `resolved.source_mcp_hint` と書いた（houki-nta-mcp `specs/current/resolve_abbreviation/spec.md` の応答の表と SPEC-NTA-RESOLVE-ABBREVIATION-003）。ほかの文書に同じ書き方は無い

## [0.17.0] - 2026-10-03

**minor リリース** — houki-egov-mcp 0.17.0・houki-nta-mcp 0.23.0 への追随。両 MCP の応答の形の変更（T4: 値の無いキーが `null` で付く、`get_law_revisions` の並び）と、`INTERNAL_ERROR` / `UNKNOWN_TOOL` の `retryable: false`（T5）に、手順と code の扱いを合わせた。houki-hub `docs/DECISIONS.md`（2026-09-29）の T2 の「互換の扱い」に従い、MCP を publish した日に出す。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.16.0 → 0.17.0、houki-nta-mcp 0.22.0 → 0.23.0。`mcp-snapshots/` の差分は `version` と `errorCodesSource` の URL だけ。ツールはどちらも 14、code は 14 / 11 のままで、ツール名・引数名も変わらない
- **`docs/ERROR-CODES.md` の「`retryable` の読み方」**: 例を `INTERNAL_ERROR` から `SOURCE_API_ERROR`（5xx は `true`、houki-egov-mcp の 429 以外の 4xx は `false`）に替えた。`INTERNAL_ERROR` と `UNKNOWN_TOOL` は、両 MCP ともどの場面でも `retryable: false` であることを書いた（SPEC-EGOV-COMMON-ERRORS-002・007、SPEC-NTA-COMMON-ERRORS-002・006・009）
- **`docs/ERROR-HANDLING.md` の `INTERNAL_ERROR` / `UNKNOWN_TOOL` の節と基本フローの図**: 「1 回だけ retry する」を外し、「再試行せず、呼んだツール名・引数・応答の `error` / `detail.cause` を添えて報告を勧める」にした。`next_actions` の `retry_later` は付かなくなった（SPEC-EGOV-COMMON-ERRORS-018、SPEC-NTA-COMMON-ERRORS-006）
- **`SKILL.md` の「索引から消えた文書」の節**: 「`index_status: "removed_from_index"` と `orphaned_at` が付いていたら」を「`index_status` が `"removed_from_index"` なら」にした。houki-nta-mcp 0.23.0 から、索引にある文書にも `index_status: null` / `orphaned_at: null` が付く（SPEC-NTA-SEARCH-RULES-011）。`docs/ARCHITECTURE.md` の表と `docs/CITATION.md` の原則 6 も同じ書き方にした
- **`docs/ARCHITECTURE.md` の表**: `qa.basisDate` の行に `null` を足し、`results[].issuedAt` / `results[].basisDate` / `taxAnswer.basisDate` の行を足した（SPEC-NTA-SEARCH-RULES-015、SPEC-NTA-GET-TAX-ANSWER-008）
- **`workflows/feasibility-check.md` のステップ ⑥ と `examples/electronic-bookkeeping.md` の ⑥**: `get_law_revisions` の `revisions` は施行日の新しい順（未施行の改正を含む）で、`latest` はその先頭から数えること、いま効力のある版は `current_revision_status` が `"CurrentEnforced"` の要素であることを書いた（SPEC-EGOV-GET-LAW-REVISIONS-002・009・016・017）
- **`workflows/tax-research.md`**: `get_law` の `meta` に `at`（渡さないときは `null`）があることを足した（SPEC-EGOV-GET-LAW-020）。`resolve_abbreviation` で houki-egov の管轄のエントリに `next_actions` の `delegate_to_mcp` が付くことを足した（SPEC-NTA-RESOLVE-ABBREVIATION-003）
- **README の推奨最小バージョンの表**: houki-egov-mcp に v0.17.0、houki-nta-mcp に v0.23.0 の変更を足した

### Added

- **`docs/CITATION.md` の原則 7**: `basisDate` はタックスアンサーの記事の「法令時点」で発出日ではないので、発出日として引用しない。`issuedAt` が `null` の文書は発出日を書かない。`meta.at` が `null` なら現行の版として書く
- **`SKILL.md` と `workflows/tax-research.md` のタックスアンサーの手順**: 8xxx 帯の docId は `nta_get_tax_answer` で取れない（`INVALID_ARGUMENT`。SPEC-NTA-GET-TAX-ANSWER-002）。`nta_search_tax_answer` の `next_actions`（SPEC-NTA-SEARCH-TAX-ANSWER-006）が 8xxx を案内しても従わず、`results[].sourceUrl` を案内する。MCP 側の扱いは houki-nta-mcp の別の Issue で決めるので、ここでは今の動きだけを書いた

`node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 212 か所、code 133 か所）。

## [0.16.1] - 2026-10-02

**patch リリース** — 0.16.0 のときに対象の外として残した、エラーの扱いの記述 4 件を、houki-egov-mcp 0.16.0・houki-nta-mcp 0.22.0 の仕様に合わせた。突き合わせる MCP の版と `mcp-snapshots/` は変えていない。

### Fixed

- **`docs/ERROR-CODES.md` の「正本に載っているが返さない code」**: houki-egov-mcp の行（#57 を指していた）を外した。houki-egov-mcp 0.16.0 は、どのツールも返さない code を型から外していて、正本の表の code はどれもいずれかのツールが返す。houki-nta-mcp の `SOURCE_TIMEOUT` / `SOURCE_RATE_LIMITED` の行は残した（nta の `common_errors` の「未決」9）
- **`docs/ERROR-HANDLING.md` の `INTERNAL_ERROR` / `UNKNOWN_TOOL` の節**: 「同じ呼び出しを retry しない」を、応答の `retryable` を見る書き方に直した。処理中の想定外の例外は両 MCP とも `retryable: true` と `retry_later` を返す（SPEC-EGOV-COMMON-ERRORS-007・018、houki-nta-mcp の `common_errors` の「未決」6・7）ので 1 回だけ retry し、それでも失敗したとき、または `retryable` が付かない・`false` のときは繰り返さない。`UNKNOWN_TOOL` は tools/list でツール名を確かめて呼び直す、と分けて書いた。基本フローの図も合わせた
- **`docs/ERROR-HANDLING.md` の `SOURCE_API_ERROR` の節**: 「4xx は引数見直し」を、応答の `retryable` を見る書き方に直した。houki-egov-mcp と houki-nta-mcp でこの code に入る失敗の範囲が違うことと、houki-nta-mcp 0.22.0 以上ではページが無い（404）ことは `DOC_NOT_FOUND` になることを書いた
- **README の推奨最小バージョンの表**: houki-egov-mcp に v0.16.0（`FILE_TOO_LARGE`、検索の通信の失敗の `SOURCE_*`、`search_law` の `OUT_OF_SCOPE`）、houki-nta-mcp に v0.22.0（改正通達・事務運営指針と `nta_get_qa` / `nta_get_tax_answer` の `DOC_NOT_FOUND`）を足した

`node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 206 か所、code 129 か所）。

## [0.16.0] - 2026-10-02

**minor リリース** — houki-egov-mcp 0.16.0・houki-nta-mcp 0.22.0 への追随。両 MCP で `code` が変わった場面に合わせて、code の一覧と受け取ったときの扱いを直した。houki-hub `docs/DECISIONS.md`（2026-09-29）の T2 の「互換の扱い」に従い、MCP を publish した日に出す。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.15.3 → 0.16.0、houki-nta-mcp 0.21.2 → 0.22.0。`mcp-snapshots/` の差分は、houki-egov-mcp の code に `FILE_TOO_LARGE` が増えたこと（code 13 → 14）と、`version`・`errorCodesSource` の URL だけ。ツールはどちらも 14 のままで、ツール名・引数名も変わらない。houki-nta-mcp の code は 11 のまま
- **`docs/ERROR-CODES.md`**
  - `FILE_TOO_LARGE`: houki-egov-mcp の列に印を付け、説明を「ファイルが大きさの上限（50 MB）を超えている（pdf-reader-mcp は PDF、houki-egov-mcp は `get_attachment` / `get_law_file` の `save: true`）」にした
  - `TSUTATSU_NOT_FOUND`: 説明から「改正通達・事務運営指針を含む」を外した。houki-nta-mcp 0.22.0 で `nta_get_kaisei_tsutatsu` / `nta_get_jimu_unei` は `DOC_NOT_FOUND` を返すようになり、この code は基本通達（`nta_get_tsutatsu` / `nta_search_tsutatsu`）の場面だけになった
  - `DOC_NOT_FOUND`: houki-nta-mcp の説明に「国税庁サイトにそのページが無い（`nta_get_qa` / `nta_get_tax_answer` の 404）」を足した
  - `LAW_NOT_FOUND` と `SOURCE_*`: 「検索が成功して 0 件」と「通信の失敗」を分けて書いた（両 MCP の `common_errors` の表の文に合わせた）
- **`SKILL.md` の鉄則 5 の表**: 取得ツールで `available_doc_ids` が付く行を `DOC_NOT_FOUND` だけにした。`cli_bulk_download` の行は、`nta_search_tsutatsu` が `TSUTATSU_NOT_FOUND` を返すので残した
- **`examples/error-recovery-patterns.md` のシナリオ 2**: `nta_get_kaisei_tsutatsu` の例の code を `DOC_NOT_FOUND` にし、版の注記を houki-nta-mcp v0.22.0 にした。ほかのフィールドは SPEC-NTA-GET-KAISEI-TSUTATSU-002 と同じで、変えていない
- **`docs/ERROR-HANDLING.md`**
  - `*_NOT_FOUND` の節: `nta_get_qa` / `nta_get_tax_answer` で国税庁サイトにページが無いときも `DOC_NOT_FOUND`（`retryable: false`、`next_actions` は検索ツール）であることを足した
  - `OUT_OF_SCOPE` の節: houki-egov-mcp 0.16.0 の `search_law` も管轄外の略称で `OUT_OF_SCOPE` を返すことを足した
  - `INTERNAL_ERROR` の節: DB の取得時点（houki-nta-mcp）・同期の記録の日付（houki-egov-mcp）を読めないときの `INTERNAL_ERROR`（`retryable: false`）は MCP のバグではなく、案内のコマンドをユーザーに伝える、と書いた

### Added

- **`docs/ERROR-HANDLING.md` の `FILE_TOO_LARGE` の節**: 保存せず、応答の URL をそのまま使う

`node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 206 か所、code 121 か所）。

## [0.15.1] - 2026-09-29

**patch リリース** — 文書は変えていない。突き合わせる MCP の版を houki-egov-mcp 0.15.3・houki-nta-mcp 0.21.2 に上げた。

### Changed

- **`scripts/mcp-refs.config.json` の版**: houki-egov-mcp 0.15.2 → 0.15.3、houki-nta-mcp 0.21.1 → 0.21.2。どちらも npm の説明・keywords・README だけの版で、`mcp-snapshots/` の差分は `version` と `errorCodesSource` の URL だけ（ツール 14・code 13 / ツール 14・code 11 のまま）。`node scripts/check-mcp-refs.mjs` は「問題はありません」（文書 13 件、呼び出し例 89 か所、ツール名 192 か所、code 114 か所）。houki-hub `docs/notes/2026-09-29-plan-spec-issues.md` の段階 0

## [0.15.0] - 2026-09-28

**minor リリース** — エラーの `code` の正本を各 MCP の仕様に移し、`docs/ERROR-CODES.md` をそのまとめの一覧にした。あわせて、文書に書いたツールの呼び出し例と code が MCP の実物と合っているかを CI で確かめるようにした。

### Changed

- **`docs/ERROR-CODES.md` の位置づけ**: 「family 共通エラー語彙の正典」から「各 MCP の `code` をまとめた一覧」に変えた。正本は houki-egov-mcp・houki-nta-mcp の `specs/current/common_errors/spec.md` の「エラーの code」の表と、pdf-reader-mcp の型 `LawErrorCode`。表は code ごとに、どの MCP が返すかを列で示す形にした
- **一覧の中身を正本に合わせた**: `LAW_NOT_FOUND` は houki-egov-mcp だけ（houki-nta-mcp は返さない）、`ARTICLE_NOT_FOUND` は houki-nta-mcp も返す、`ABBREVIATION_NOT_FOUND` は houki-nta-mcp、`SOURCE_UNAVAILABLE` は houki-egov-mcp と pdf-reader-mcp、`UNKNOWN_TOOL` と `OUT_OF_SCOPE` は pdf-reader-mcp には無い。pdf-reader-mcp の `FILE_TOO_LARGE` を足した。houki-egov-mcp の旧 code（`EGOV_*`）の後方互換の注記は、今の版が返さないので外した
- **`retryable` の列を外した**: 同じ code でも MCP と場面で `retryable` が違う（`INTERNAL_ERROR` など）ので、code から決めずに応答の `retryable` を見る、と書いた
- **応答の例を外した**: 実際に呼んで確かめたものではなかった。例は `examples/error-recovery-patterns.md` を見る
- **正典と書いていた箇所**: `README.md`・`SKILL.md`・`docs/ERROR-HANDLING.md`・`examples/error-recovery-patterns.md`・`plugin.json` の説明を、一覧と正本の関係に合わせて書き直した

### Fixed

- **`docs/ERROR-HANDLING.md` のツール名**: `*_NOT_FOUND` のときの検索ツールが `search_tsutatsu` になっていた。正しくは `nta_search_tsutatsu`（新しい検査で見つかった）

### Added

- **CI（`.github/workflows/ci.yml`）**: 2 つの検査を push と PR で実行する
  - ツール名・引数名: 文書の呼び出し例（JSON の `tool` / `args`、`next_actions` の `action` / `example`、本文の `ツール名 { 引数 }`）のツール名と引数名が、各 MCP の `tools/list` の応答の `inputSchema` にあるか。`delegate_to_mcp` の `example` の `mcp` と `tool` は引数に数えない
  - エラーの code: 各 MCP の正本と `docs/ERROR-CODES.md` の表が一致するか、文書の本文に出てくる code が表にあるか
- **`scripts/`**: `check-mcp-refs.mjs`（上の検査）、`update-mcp-snapshots.mjs`（`scripts/mcp-refs.config.json` の版の MCP を npm から入れて起動し、`tools/list` と code の正本を `mcp-snapshots/` に写す。`--check` でコミット済みと比べる）、`node:test` のテスト 19 件。依存パッケージは無い。plugin（`.plugin`）には含めない
- **`mcp-snapshots/`**: 突き合わせの基準（houki-egov-mcp v0.15.2 / houki-nta-mcp v0.21.1 / pdf-reader-mcp v0.15.5）
- **週 1 回の確認（`.github/workflows/mcp-drift.yml`）**: npm の最新版の MCP で同じ検査を実行する

### なぜ変えたか

houki-egov-mcp と houki-nta-mcp の code は、`specs/current/common_errors/spec.md` で仕様 ID とテストに守られるようになった。この Skill の `ERROR-CODES.md` も「正典」としていたため正本が 2 か所になり、実際に `LAW_NOT_FOUND` の発生元などが食い違っていた。また、これまでの Skill の不具合（v0.2.0 の引数名の誤り、#17 の例文）は、文書に書いた呼び出しが MCP の実物と合わないものだった。どちらも MCP の実物を基準に機械的に確かめられるので、CI に置いた。

## [0.14.1] - 2026-09-21

**patch リリース** — `examples/invoice-registration.md` と `workflows/tax-research.md` のステップ ③ の例文を、houki-egov-mcp v0.15.1 で実際に呼んで返ったとおりに直した（#17）。

### Fixed

- **ステップ ③ の条の探し方**: `search_law { keyword: "適格請求書発行事業者の登録" }` は `total_count: 0` になる（`search_law` は法令名の検索で、条の見出しでは当たらない）。`search_fulltext { keyword: "消費税法 適格請求書発行事業者の登録" }` で 57 条の 2 を探してから `get_law` で本文を取る形にした。SKILL.md 鉄則 3 の表（「どの法令の何条か不明 → `search_fulltext` → `get_law`」）と同じ手順になった
- **`get_law` の応答に無い `legal_status`**: 例文が `get_law` の応答に `legal_status (binds_citizens=true / binds_courts=true)` があると書いていたが、実際の応答は条文本文と `meta`（`law_id` / `title` / `law_num` / `retrieved_at` / `url`）だけ。法律の拘束力は `explain_law_type { name: "法律" }` の応答（`binds_citizens: true`、`hierarchy_rank: 2`。`binds_courts` は返さない）を根拠にする、と書き換えた。ステップ ⑧ の citation と `workflows/tax-research.md` のシーケンス図（`E-->>S: 条文 + legal_status`）も同じく直した。同じ主張が `docs/CITATION.md`（citation の例と「階層ラベルと出典の対応表」）と `examples/error-recovery-patterns.md`（`get_law` の例 2 か所）にもあったので合わせて直した
- **ステップ ② の `resolve_abbreviation` の例文**: 「インボイス」は `formal: "適格請求書等保存方式"` ではなく消費税法の alias で、`resolved.formal: "消費税法"`、`source_mcp_hint: "houki-egov"`、`in_scope: false` が返る。実測どおりに直した

### Changed

- **例文に実測の版と日付を付けた**: ステップ ② ③ ④ の例文に「実測: houki-egov-mcp v0.15.1 / houki-nta-mcp v0.20.0（2026-09-21）」を付けた（houki-hub の `scripts/reference-examples` と同じ書き方）。回帰確認のときに Skill の例文も基準として使える

### なぜ直したか

ステップ ③ の例文は手順を示すために書かれたもので、その版で実際にそう返ったものではなかった。書いてあるとおりに呼ぶと `search_law` が 0 件になり、`get_law` の応答に無いフィールドを citation に書く手順になっていた（houki-hub#32 の「手順の確認」）。

## [0.14.0] - 2026-09-21

**minor リリース** — houki-nta-mcp v0.20.0（#44）に合わせて、新旧対照表の記号の説明を実物の 2 通りに揃え、改正通達の「別紙 N」が本文の新旧対照表であることを手順に置いた。

### Changed

- **`SKILL.md` 鉄則 3 の「新旧対照表の読み方」**: 新設・削除の印は 2 通りある、と書いた。本文の新旧対照表（改正通達の「別紙 N」）は丸括弧「（新設）」「（削除）」、章の構成の対応表（「【参考】…新旧対応表」）は墨付き括弧「【新設】」「【削除】」「【一部改正】」。0.13.0 は丸括弧だけだった。`comparison` が複数あるときは、改正点の根拠にするのは本文の新旧対照表で、対応表は通達番号の付け替えを確かめるのに使う、も足した
- **`SKILL.md` 鉄則 3 の手順 1**: 改正通達の「別紙1」「別紙2」は本文の新旧対照表であることが多く、houki-nta-mcp v0.20.0 以上は `comparison` として返す。v0.19.x は `attachment` になるので `kind` を付けずに全件を見る。`kind: "comparison"` が 0 件で `note` に「kind="attachment" の別紙も読んでください」とあれば `kind: "attachment"` で呼び直す
- **`workflows/tax-research.md` のステップ ⑥ ⑦**: 0025004-026 で `kind: "comparison"` が 3 件（参考の対応表 + 別紙 1・2）返ることと、図の記号に墨付き括弧を足した
- **`README.md` の対応版**: houki-nta-mcp の欄に「改正通達の「別紙 N」が `comparison` で返るのは v0.20.0 以上」を足した

### なぜ直したか

0025004-026（消費税法基本通達の一部改正）で `kind: "comparison"` に絞ると「【参考】…新旧対応表」（第 8 章の通達番号の対応表）だけが返り、本文の新旧対照表である別紙 1・別紙 2 は `attachment` で返っていた（houki-hub#32 の「見つかったこと」2・3）。0.13.0 の手順どおりに comparison だけを読むと、改正点を見ずに終わる。houki-nta-mcp 側で「別紙 N」だけの PDF を `comparison` に補正し（#44）、Skill 側は記号の説明と、旧版で全件を見る分岐を持つことにした。

## [0.13.0] - 2026-09-21

**minor リリース** — houki-nta-mcp v0.19.0（#36）に合わせて、添付 PDF に当たったときの分岐を手順に置いた。読み手は pdf-reader-mcp に固定しない。

### Added

- **`SKILL.md` 鉄則 3 に「添付 PDF に当たったら、読み方を応答から取り、手元の読み手で読む」**: `nta_inspect_pdf_meta` を `kind` / `save: true` 付きで呼び、`attachedPdfs[].read_strategy`（tables / text / sample）と `layout_note` で読み方を決め、pdf-reader-mcp があれば `next_actions` の `example` をそのまま渡し（保存済みなら `extract_tables` / `read_text` に `file_path`、未保存なら `read_url` に `url`）、無ければ `saved[].path` か `url` を使っている PDF 読み取りツールに渡す、の 5 手。`saved[].error` が付いた PDF は URL のまま読む
- **新旧対照表から改正点を取り出す読み方**（同じ節）: 左右どちらが改正後かを見出し行で確かめる、下線の情報は表として取ると落ちるので左右の文を突き合わせる、「（同左）」「（省略）」「（新設）」「（削除）」の扱い、項番号ではなく内容で対応を取る、表として取れなければ `split_columns: 2`。これは表を読んだ後の LLM の仕事で、houki-nta-mcp は担わない
- **`workflows/tax-research.md` のアンチパターン**: `nta_inspect_pdf_meta` の `url` を `extract_tables` に渡す（`file_path` しか受け取らない）、左右を見出し行で確かめずに「左が改正後」と決める、pdf-reader-mcp が無いからと PDF を読まずに終える、の 3 件

### Changed

- **`SKILL.md` の「PDF 抽出時の選択ガイド」**: 入口を `inspect_tags` から `read_strategy` に変え、`save: true` の `saved[].path` があるかで `extract_tables { file_path }` と `read_url { url, split_columns: 2 }` に分ける形にした
- **`SKILL.md` の family ツール表と利用前提、`README.md` の前提**: pdf-reader-mcp を「無くてもよい」にした。無ければ `saved[].path` / `url` と `layout_note` を手元の PDF 読み取りツールに渡す
- **`workflows/tax-research.md` のステップ ⑥ ⑦**: `reader_hints.examples` 前提の手順を、`kind: "comparison", save: true` → `next_actions[0].example` をそのまま `extract_tables` に渡す手順に書き直した
- **`README.md` の対応版**: houki-nta-mcp の欄に「添付 PDF の `read_strategy` / `layout_note` / `save: true` / `next_actions` は v0.19.0 以上」を足し、それより前は `reader_hints.examples` の `url` を `read_url` に渡すと書いた（`extract_tables` に `url` を渡す旧手順はそのままでは動かなかった）

### なぜ手順に入れたか

改正通達は本体が PDF のことが多く、`nta_inspect_pdf_meta` は種別と pdf-reader-mcp の呼び方を返すところで止まっていた（houki-hub Discussion #24 の劣 5）。旧手順の `reader_hints.examples` は `extract_tables` に `args: { url }` を渡す形で、pdf-reader-mcp の `extract_tables` は `file_path` しか受け取らないため、そのままでは呼べなかった。PDF を専用のツールで読む利用者も多いので、houki-nta-mcp 側は道具の名前を含まない読み方（`read_strategy` / `layout_note`）とファイルのパス（`save: true`）を返し、Skill 側で「手元の読み手で読む」分岐と新旧対照表の解釈手順を持つことにした。経緯は houki-hub の `docs/DECISIONS.md`（2026-09-21）。

## [0.12.0] - 2026-09-20

**minor リリース** — houki-egov-mcp v0.15.0 の 3 ツール（`list_attachments` / `get_attachment` / `get_law_file`。別表・様式の図と、xml / json / html / rtf / docx の本文ファイル）を、family のツール一覧・エラーコードと `feasibility-check` の手順に置いた。

### Added

- **`workflows/feasibility-check.md` のステップ ⑤ に「別表・様式が図のとき」**: 別表・様式・別記の中身が図（jpg / pdf）のときは `get_law` の Markdown に入らない（e-Gov の XML の `Fig` 要素）。`list_attachments` で `location.title`（「附録第十一号様式」）と `related_article` から目当ての図を選び、`url` を pdf-reader-mcp の `read_url` に渡す、またはディスクに置くなら `get_attachment` の `save: true` → `saved.path` を `read_text` に渡す、の 2 手。呼び出し例の数値は houki-egov-mcp v0.15.0 の実測（戸籍法施行規則は 42 件、附録第十一号様式 = 出生の届書）
- **`docs/ERROR-CODES.md` の「リソース未発見」**: `ATTACHMENT_NOT_FOUND`（指定の `src` がその履歴に無い、添付が 1 件も無い、e-Gov の `/attachment` が code 404003 を返した。`retryable: false`、houki-egov-mcp 0.15.0+）。`list_attachments` で添付が無い法令は `count: 0` の成功応答でエラーにならないことも書いた

### Changed

- **`SKILL.md` の family ツール表**: houki-egov-mcp のツールに `list_attachments` / `get_attachment` / `get_law_file`（v0.15.0 以上）を足した
- **`feasibility-check` の v0.10.0 未満の表**: 「別表 / 様式」の行に、図のときは v0.15.0 以上の `list_attachments` を使うことを添えた
- **`README.md` の対応版**: houki-egov-mcp の欄に「別表・様式の図を `list_attachments` で取るのは v0.15.0 以上」を足した

### なぜ手順に入れたか

「別表」「様式」は ⑤ の委任先として挙げていたが、中身が図の法令（戸籍法施行規則の届書、国旗国歌法の旗の寸法）では `get_toc` → `get_law` で読めるのは見出しまでで、要件の実体（記載欄・寸法）が取れなかった。図の一覧と URL を返すツールが egov 側に入ったので、その手順を置いた。

## [0.11.0] - 2026-09-20

**minor リリース** — 0.10.2 で保留した手順の書き換えを入れた。houki-egov-mcp v0.14.0 の `get_law_range`（編・章・節、または附則 1 本を範囲にした条文の取得）を、法律本文の入口の選び方と `feasibility-check` の手順に置いた。

### Added

- **`SKILL.md` の入口の表に 1 行**: 「法令名 + 章・節（『民法の契約の章』）」→ `get_toc` → `get_law_range`。目次の `toc[].path`（例 `Part3/Chapter2`）をそのまま渡す。法律本文の入口は 4 つから 5 つになった
- **`workflows/feasibility-check.md` のステップ ④**: 章・節を通して読むときの呼び出しを 3 手（`get_toc` で `path` を見る → `get_law_range` → `from_article` で続き）で書いた。呼び出し例の数値は houki-egov-mcp v0.14.0 の実測（民法第三編第二章は 198 条のうち 186 条・本文 29,911 文字で打ち切られ、続きは `from_article: "685"`）
- **使い分けの目安の表**: 条が分かっているなら `get_law`、章・節を通して読むなら `get_law_range`、どの条にあるか探すなら `get_toc` か `search_fulltext`
- **アンチパターン 1 件**: `range.truncated` が `true` のまま「この章の規定はこれだけ」と書かない

### Changed

- **「条番号の無い法令」の扱い**（`SKILL.md` の参照の表）: `get_toc` → `get_law` に「章・節を通して読むなら `get_law_range`」を添えた

### なぜ手順に入れたか

`get_law`（1 条ずつ）と `get_toc`（目次だけ）の間が空いていたため、民法・会社法のような法令では「目次を見て条番号を数え、`get_law` を何十回も呼ぶ」か「章の全体像を諦める」かのどちらかだった。章・節の単位で読めると、制度の組み立てを見てから条を特定できる。

## [0.10.2] - 2026-09-20

**patch リリース** — 手順は変えていない。houki-egov-mcp v0.14.0 で入った `get_law_range`（編・章・節、または附則 1 本を範囲にした条文の取得）を、family のツール一覧とエラーコードの表に載せた。

### Changed

- **`SKILL.md` の family ツール表**: houki-egov-mcp のツールに `get_law_range`（v0.14.0 以上）を足した。民法・会社法・消費税法のように `get_law` で 1 条ずつ引くと手数がかかる法令で、章・節をまとめて取れる
- **`docs/ERROR-CODES.md` の「リソース未発見」**: `RANGE_NOT_FOUND`（指定された編・章・節、または附則の番号が見つからない、`retryable: false`、houki-egov-mcp 0.14.0+）を足した。範囲が複数の章に当たったとき（民法の `chapter: "2"` は 5 つの編にある）は `INVALID_ARGUMENT` で候補のパスが返るので、そちらは既存の行のままにした

### 手順を書き換えていない理由

`workflows/feasibility-check.md` の「民法・会社法を `get_law` で丸ごと取るな」の節と、`SKILL.md` の応答型の表（「法令名だけ（条は不明）→ `get_toc` → `get_law`」）は、範囲取得を挟む形に書き直す余地がある。ただし実測した手順に差し替える作業なので、このリリースでは語彙とツール一覧までにした。

## [0.10.1] - 2026-09-20

**patch リリース** — 手順は変えていない。このスキルが引き受ける範囲を「士業者に相談するまでの情報整理」と言い切る 1 段落を、`docs/BUSINESS-LAW.md` の冒頭と `SKILL.md` の鉄則 1 に置いた。

### Changed

- **`docs/BUSINESS-LAW.md` の冒頭**: 「文献調査・情報整理までを担うツール」の次に、誰に渡すための整理なのかを書いた。相談の代わりではないこと、揃えるのは関わる条文と拘束力の別と何が事実認定に依存するかまでであること、結論・可否・金額は資格を持つ人が事案を見て出すものなので返さないこと
- **`SKILL.md` の鉄則 1**: 同じことを 1 段落で先頭に置いた。応答型の表を見る前に、何を引き受けているかが読めるようにするため

### なぜ足したか

「情報整理まで」だけでは、整理したものをどこへ渡すのかが書かれていない。利用者が士業者のところへ持って行くための整理である、と書くと、返すもの（条文・拘束力の別・事実認定の所在）と返さないもの（結論・可否・金額）の線が、独占規定の話をしなくても読み取れる。

houki-hub#26 / #27 で仕様を `specs/` に起こすとき、この範囲は実装から導けない意図なので、先に文章として置いた。

## [0.10.0] - 2026-09-20

**minor リリース** — citation を書き出す前に、法律・政令・省令の引用を houki-egov-mcp v0.11.0 の `verify_citations` でまとめて実在確認する手順を足しました。

### 追加（`docs/CITATION.md`）

- **「引用を書き出す前に確かめる (verify_citations)」**: `## Sources` を書く前に引用のリストを 1 回で渡す手順。`label` に citation の行の文字列を入れておくと、`results[]` の各件と各行が 1 対 1 で対応する
- 判定ごとの扱いの表。`found` はそのまま書く、`ARTICLE_NOT_FOUND` / `LAW_NOT_FOUND` / `INVALID_ARTICLE_NUM` は citation から外して引き直す、`OUT_OF_SCOPE` は houki-nta-mcp に回して見出しも「行政解釈」「参考情報」に移す、`ambiguous` は `candidates[]` から選び直して推測で書かない
- `summary.all_found` が true のときだけ「引用はすべて実在を確認した」と書いてよいこと、`verify_citations` は条文の実在だけを確かめていて主張を支えるかは判定していないこと
- e-Gov に接続できず全体が `SOURCE_*` になったときは、引用を消さず「実在確認は未実施」と注記する

### 更新（`SKILL.md`）

- 鉄則 4 に、Sources を書き出す前の実在確認の 1 手を足した
- 利用する MCP の表に `verify_citations`（v0.11.0 以上）を追加
- 鉄則 5 のエラー表に、`verify_citations` の件ごとの `not_found` / `ambiguous` はツール全体のエラーではないことを追加

### 前提の版

- houki-egov-mcp v0.11.0 以上で `verify_citations` が使える。それより前の版では鉄則 4 の実在確認の手は飛ばし、これまでどおり citation を書く

## [0.9.0] - 2026-09-19

**minor リリース** — feasibility-check の ⑤（委任先へ下りる）を、houki-egov-mcp v0.10.1 の `get_related_laws` → `get_article_references` → `get_law` の 3 手に書き直しました。ほかのステップは変わりません。

### 更新（`workflows/feasibility-check.md`）

- ⑤: 施行令・施行規則は `get_related_laws` で引く（名前の規則で作った候補のうち e-Gov に実在するものだけが `related[]` に、無かった候補は `not_found[]` に入る）。条文の「政令で定める」「財務省令で定める」がどの下位法令を指すかは `get_article_references` の `delegations[].target_law`（法令単位。条は決めない）。条は `next_actions` の `search_fulltext`（ローカル DB）か `get_toc` の見出しで探す
- ⑤: 施行規則の条に `get_article_references` を当てると、準用先（二段目の委任）が `references[]` に `get_law` の引数の形で入る。「法第N条」は親の法律に解決される。「第二条第二項第二号及び第六項第五号」の後半は `article_from` 付きで 2 条の項になる（egov 0.10.1 以上）
- ⑤: `references[].kind` の読み方の表。`relative`（「前項」「同条第六項第五号」）は解決されないので、本文を読んで指す先を決める。`resolved: false` の `external` は「未確認」に書く
- ⑤: egov が v0.10.0 より前のときの手順（`law_type` 指定の `search_law`）は残した
- アンチパターンに 2 つ追加（`references` が空でも「引いていない」と書かない / `relative` を解決済みとして citation に書かない）
- `examples/electronic-bookkeeping.md` の末尾に、⑤ を egov 0.10.1 で通し直した再実測を追加

### 前提の版

- houki-egov-mcp v0.10.1 以上で ⑤ の 3 手が使える（0.10.0 では「第六項第五号」を 4 条の項として返す）。それより前でも動作はする

## [0.8.1] - 2026-09-19

**patch リリース** — feasibility-check を実際の問いで 1 回通し、その記録を `examples/electronic-bookkeeping.md` に置きました。通してみて分かったことを手順書に 4 点戻しています。手順の骨は v0.8.0 と同じです。

### 追加

- **`examples/electronic-bookkeeping.md`**: 「メールで届いた領収書の PDF を保存する機能」を題材に、houki-egov-mcp v0.6.1 / houki-nta-mcp v0.18.1 の dev サーバーで 2026-09-19 に実測した記録。12 回の呼び出しで、電帳法 7 条 → 2 条 1 項 5 号（定義に「領収書」）→ 施行規則 4 条 → 準用先の 2 条 6 項 5 号（検索要件）→ 法人税法施行規則 59 条（7 年）→ タックスアンサー 5930 → 2027-01-01 施行の未施行改正（`at` で取った 7 条は現行と同一）まで揃え、仕様の要素 × 条文 × 要件の表で返す形を示した

### 更新（`workflows/feasibility-check.md`）

- ②: 同じ語を使う別分野の法令（関税法）が当たることがあるので、**除外した法令と理由も「探した語」と一緒に回答に書く**
- ⑤: ローカル DB があると `search_fulltext` 1 回で法律の条と施行規則の条が両方当たる。当たっていればそのまま取り、無いときだけ `law_type` で探す
- ⑤: **規則の条がさらに同じ規則の別の条を準用している**（二段目の委任）ことがある。準用先も取り、取らなかったものは「未確認」に書く
- ⑥: 未施行の改正があるときは `get_law` の `at` にその施行日を入れると、その版の条文が取れる。どの条が変わるかは追わない（`revision-tracking.md`）
- 「例」を予定から実測へ差し替え

## [0.8.0] - 2026-09-19

**minor リリース** — 「実装する前に、その仕様が法令のどこに触れるかを条文で確かめる」問いのための workflow を足し、workflow を問いの形で選ぶ表を SKILL.md に置きました。既存の手順 (tax-research・鉄則・citation) は変わりません。

### 追加

- **`workflows/feasibility-check.md`**: 仕様の各要素が、どの法令のどの条に触れ、その条は何を求めているかを、条文・委任先 (施行令・施行規則)・施行日まで揃えて返す手順。7 ステップ
  - ② 仕様の語を法令の語に置き換える工程を明示し、**探した語と探せなかった語を回答に残す**ことを要件にした。設計語と法令語の置き換えは LLM の推測なので、見せないと利用者が探し漏れに気づけない
  - ⑤ 委任先へ下りる工程。法律の条に「政令で定める」「〜省令で定める」があれば、`search_law` に `law_type: "CabinetOrder"` / `"MinisterialOrdinance"` を付けて施行令・施行規則を引く。houki-egov-mcp に委任先を辿るツールが無い間 (houki-egov-mcp#20 で予定) の手順
  - ⑥ `get_law_revisions` で `current_revision_status: "UnEnforced"` (公布済み未施行) を見る。実装が稼働するのは数か月先なので、現行だけでは足りない
  - ⑦ 回答は「仕様の要素 × 触れる条文 × 条文が求めること × 委任先 × 通達・Q&A (`legal_status`) × 施行日 × 未確認」の表。**「適法です」「問題ありません」は返さない** (自己の事務なので進めてよいが、可否に答えた時点で当てはめになる)
  - houki-nta-mcp の基本通達 4 種に電子帳簿保存法の取扱通達が無いことを書き、無いときは「対象外」と答えて国税庁の URL を案内する
- **SKILL.md「典型ワークフロー」に「問いの形 → workflow」の表**: 利用者が名乗る立場 (エンジニア / 納税者本人 / MCP を組む開発者) ではなく、問いの形で選ぶ。同じ人の問いが途中で別の行に移ったら行を変える。MCP を組み込む開発者には workflow ではなく `docs/ARCHITECTURE.md` / `ERROR-CODES.md` / `tools/list` を案内する
- **SKILL.md の `description` と「いつこの skill を使うか」**: 「この仕様は法令のどこに触れるか」「この機能の法令上の要件は」でも発火するようにした。`description` の先頭は「全法規を横断調査する Skill」のままにし、問いの形を 4 つ並べる形にした (先頭を実装前の確認に絞ると、通達の根拠や個別の事案の問いで発火しなくなるため。README や marketplace の「入口の 1 行」とは役割が違う)

### 更新

- `workflows/README.md` と `examples/README.md` の一覧に feasibility-check を足した。`electronic-bookkeeping.md` (予定) の関連 workflow を tax-research から feasibility-check に変えた
- `.claude-plugin/plugin.json` の `description` に、問いの形ごとの手順 (実装前の確認 / 通達から根拠条文へ / 改正はいつから) と「法律で決まっている」と「通達でそうなっている」を混ぜないことを足した (houki-hub#22 の (c))

### 背景

houki-hub#22 の (c) で、family の入口の 1 行を「実装する前に、その仕様が法令のどこに触れるかを条文で確かめる」に決めた。名前に掲げた問いの形に対応する手順書が無かったので、この版で足した。利用者ごとの違いを MCP ではなく Skill の workflow に置く方針 (houki-hub の `docs/notes/2026-09-19-job-name-and-listing.md` §8) の最初の実装。

## [0.7.0] - 2026-09-14

**minor リリース** — この skill を入れると、前提の MCP 2 つ (`houki-egov-mcp` / `houki-nta-mcp`) も一緒に入るようにしました。手順そのものは v0.6.0 と同じです。

### 追加

- **`.claude-plugin/plugin.json` に `dependencies`**: `["houki-egov-mcp", "houki-nta-mcp"]`。marketplace 経由で `houki-research` を install すると、この 2 つも解決して install される。有効化も連動する (この skill を有効にすると 2 つも有効になり、どちらかを単独で無効にしようとすると止められる)
  - 版の範囲は付けず、名前だけを書いた。範囲を付けると `houki-egov-mcp--v0.6.0` の形の git tag が要るが、各 MCP のタグは `v0.6.0` の形なので解決できない。名前だけなら marketplace の最新が入る
  - `@shuji-bonji/pdf-reader-mcp` は入れていない。PDF に当たったときだけ要るもので、条文と通達を引く流れでは使わない。houki-nta-mcp #36 (改正通達の PDF の読み方) の結論が出てから決める
  - `@shuji-bonji/houki-abbreviations` は各 MCP に内蔵されるライブラリで、plugin ではないため対象外
- **`shuji-bonji/claude-plugins` の `marketplace.json`** の `houki-research` にも同じ `dependencies` を書いた (pdf-publish / pdf-trust / pdf-read と同じ形)

### 背景

houki-hub#22 (発見性 — 1 種類の仕事を 1 回の導入で終わらせる)。これまでは `houki-research` / `houki-egov-mcp` / `houki-nta-mcp` を 3 回入れる必要があった。

なお、これで減るのは導入の**手数**であって**時間**ではない。入れた直後に houki-egov-mcp は約 290 MB、houki-nta-mcp は 6 種別で約 100 分の取り込みが要る。時間のほうは houki-nta-mcp #35 で扱う。

## [0.6.0] - 2026-09-13

**minor リリース** — houki-nta-mcp v0.16.0 / v0.17.0 への追随。国税庁の索引から外れた文書を、現在の取扱いの根拠として引用しない手順を足しました。取得ツールが返す `source` で取得時刻の意味が変わる点も足しました。業法の注意喚起・citation の階層は変わりません。

### 追加

- **`SKILL.md` 鉄則 3 に「索引から消えた文書は現行の取扱いとして引用しない」**: `nta_search_*` の各件と `nta_get_*` の応答に `index_status: "removed_from_index"` と `orphaned_at` が付く (houki-nta-mcp v0.17.0 以上)。houki-nta-mcp は索引から外れた文書を削除せず残すので、検索結果には索引にある文書と同じ形で並ぶ。過去の課税期間を調べるときは引けるが、現在の取扱いを答える根拠にはしない。現行の文書を探し直し、見つからなければ断定しない
  - `freshness` の `stale` / `outdated` とは別のことを指す点も書いた。`freshness` は「最後に取得してから日が経った」、`index_status` は「国税庁の索引から外れた」で、ローカル DB が新しくても印は付く
  - houki-nta-mcp が v0.16.x 以前だと印が付かないため、`sourceUrl` が 404 になる文書に当たったらその旨を citation に書く、という退避も書いた
- **`SKILL.md` 鉄則 3 に「取得ツールの `source` は取得時刻の意味を変える」**: `nta_get_qa` / `nta_get_tax_answer` は v0.16.0 からローカル DB を先に引く。`source: "db"` のときの `fetchedAt` は bulk download で取り込んだ日時で、呼び出した時刻ではない。citation にはその値をそのまま書き、呼び出した時刻に置き換えない
- **`docs/CITATION.md` の基本原則に 6 つ目**: 索引から消えた文書には印を添える。見出しは元の種別 (行政解釈 / 参考情報) のままにし、専用の見出しは作らない。標準フォーマットの「行政解釈」に書き方の例を 1 件足した
- **`docs/CITATION.md` の基本原則 3**: 取得時刻は `source: "db"` ならローカル DB に取り込んだ日時である旨を足した
- **`docs/CITATION.md` の階層ラベルの対応表**: 索引から外れた資料の行を足した
- **`docs/ARCHITECTURE.md` の応答契約の表**: `source` と `index_status` / `orphaned_at` の行を足した

### 更新

- 前提 MCP の注記に houki-nta-mcp v0.16.0 (取得ツールの `source`) と v0.17.0 (`index_status`) を足した (`README.md` の表と `.github/workflows/release.yml` のリリースノート)。推奨最小バージョンは v0.12.0 のまま据え置き。どちらも応答に項目が増えるだけで、無くても手順は動く

## [0.5.1] - 2026-09-12

**patch リリース** — houki-egov-mcp v0.6.0 / houki-nta-mcp v0.14.0 で未知の引数がエラーになったのに合わせて、`next_actions[].example` の渡し方を直しました。手順そのものは v0.5.0 と同じです。

### 修正

- **`next_actions[].example` の渡し方**: `example` には `mcp` と `tool`（どの MCP のどの tool を呼ぶかを示すもの）が入っている。これを「そのまま `get_law` に渡す」と書いていたため、inputSchema に無い引数を拒む houki-egov-mcp v0.6.0 以上では `INVALID_ARGUMENT`（`mcp, tool: inputSchema に無い引数です`）になっていた。`mcp` と `tool` を除いた残りを引数にする、と書き直した（`SKILL.md` 鉄則 3、`workflows/tax-research.md` ステップ ④' と ④''、アンチパターン 1 件）
- **`examples/error-recovery-patterns.md` シナリオ 2**: 改正通達の docId が見つからないときの応答を、houki-nta-mcp v0.14.1 の実際の応答に差し替えた（`error` の文、`available_doc_ids` は `docId` / `title` / `issuedAt` のオブジェクト、`next_actions` は `nta_search_kaisei_tsutatsu`）。「`nta_search_tsutatsu` をそのまま実行」という説明文が JSON の `nta_search_kaisei_tsutatsu` と食い違っていたのも直した。DB にその種別の文書が 1 件も無いときとの違い（`next_actions` が `cli_bulk_download` になり `available_doc_ids` が付かない）も書いた
- **`docs/ERROR-HANDLING.md`**: 「ローカル DB に無い」節の見出しを、検索ツールだけでなく取得ツール（houki-nta-mcp v0.14.1 以上）も含む形にし、docId の誤りとの見分け方（`next_actions` が `cli_bulk_download` か、`available_doc_ids` が付くか）を書いた
- **`docs/ERROR-CODES.md`**: `INVALID_ARGUMENT` の説明に、inputSchema に無い引数もエラーになること（egov 0.6.0 以上 / nta 0.14.0 以上）と、`detail.issues[].path` に引数名が読点区切りで並ぶことを足した
- **`SKILL.md` 鉄則 5 の表**: 取得ツールの `DOC_NOT_FOUND` / `TSUTATSU_NOT_FOUND` に `available_doc_ids` が付くときは docId の誤りで、投入を案内しないことを足した
- 「鉄則 4 つ」という古い記述を「鉄則 5 つ」に直した（`SKILL.md`、`docs/ARCHITECTURE.md`）

### 更新

- 前提 MCP の注記に houki-nta-mcp v0.14.1（取得ツールの docId 誤りと DB 未投入の切り分け）を足した（`README.md` の表と `.github/workflows/release.yml` のリリースノート）。推奨最小バージョンは据え置き

## [0.5.0] - 2026-09-12

**minor リリース** — houki-nta-mcp 0.12.0〜0.14.0 への追随。質疑応答事例から、応答の `next_actions` に従って法律本文と通達へ戻る手順を足しました。検索ツールが返す `DOC_NOT_FOUND` (ローカル DB に無い) の扱いも足しました。業法の注意喚起・citation の階層は変わりません。

### 追加

- `SKILL.md` 鉄則 3 の見出しを「通達や質疑応答事例を先に引いたら、法律本文へ戻る」に広げた。`nta_get_qa` (`format: "json"`) の `related_laws` / `related_tsutatsu` / `next_actions` の行を表に足し、質疑応答事例では条・項・号が `example` に入っているので本文から補う手順は要らないこと、`format: "json"` を指定すること、`next_actions` が付かない参照 (租税条約・「旧」「改正前」の条文・条番号の無い法令・基本通達 4 種以外の通達) の扱いを書いた。タックスアンサーは「根拠法令等」の節を読んで `get_law` を引く、とだけ書いた
- `SKILL.md` 鉄則 5 の表と `docs/ERROR-HANDLING.md` に、検索ツールの `DOC_NOT_FOUND` (と空の DB での `TSUTATSU_NOT_FOUND`) を追加。`next_actions` が `cli_bulk_download` のときはフォールバックせず、「該当なし」と答えず、投入コマンドと DB のパスをユーザーに伝える
- `workflows/tax-research.md` にステップ ④'' (質疑応答事例から法律本文と通達へ戻る) を追加。シーケンス図、v0.12.0 の応答の実例 (消費税 02/19)、枝番号の号 (`item: "12の8"`、nta v0.14.0 + egov v0.6.0 以上)。アンチパターンに「質疑応答事例の回答だけで答える」「`nta_get_qa` を markdown のまま呼ぶ」「`qa.notice` を落とす」「`DOC_NOT_FOUND` を該当なしと答える」を足した
- `docs/CITATION.md` の「参考情報 (拘束力なし)」の例に質疑応答事例を足した (`qa.basisDate` と `qa.notice` の趣旨を注に書く)
- `docs/ARCHITECTURE.md` の応答契約の表に `related_laws` / `related_tsutatsu` / `qa.notice` / `qa.basisDate` を足し、成功時の `next_actions` の行に `nta_get_qa` を加えた

### 更新

- 前提 MCP の houki-nta-mcp を v0.11.0 以上から **v0.12.0 以上** に上げた (`README.md` の表と `.github/workflows/release.yml` のリリースノート)。v0.11.0 以上なら通達の手順は動く。houki-egov-mcp は v0.5.3 以上のまま (枝番号の号の `item` は v0.6.0 以上、と併記)

## [0.4.0] - 2026-09-11

**minor リリース** — houki-nta-mcp 0.11.0 への追随。通達を引いたあとに、応答の `next_actions` に従って法律本文へ戻る手順を足しました。業法の注意喚起・エラー契約・citation 書式は変わりません。

### 追加

- `SKILL.md` 鉄則 3 に「通達を先に引いたら、法律本文へ戻る」を追加。`nta_get_tsutatsu` の `base_laws`、`nta_search_tsutatsu` の `base_laws_by_tsutatsu`、成功時にも付く `next_actions` (`delegate_to_mcp` → houki-egov-mcp の `get_law`) の読み方と、条番号は通達の本文の参照 (「法第N条」「令第N条」) から補うことを書いた
- `workflows/tax-research.md` にステップ ④' (通達から法律本文へ戻る) を追加。シーケンス図、応答の例、`get_law` の呼び出し例 (消基通 1-7-2 → 消費税法 57 条の 2 第 4 項、所基通 49-39 → 所得税法施行令 138 条) と、`next_actions` を読まずに終えるアンチパターンを足した
- `docs/ARCHITECTURE.md` の応答契約の表に `base_laws` / `base_laws_by_tsutatsu` と成功時の `next_actions` を追加

### 更新

- 前提 MCP の houki-nta-mcp を v0.10.0 以上から **v0.11.0 以上** に上げた (`README.md` の表と `.github/workflows/release.yml` のリリースノート)。v0.10.x でもエラー契約は同じで動作はするが、上の手順のフィールドが無い

## [0.3.0] - 2026-09-10

**minor リリース** — 境界 ② (個別事案への当てはめ) で何を返し、何を返さないかを応答型として固定しました。手順・エラー契約・citation 書式は変わりません。

### 追加

- `docs/BUSINESS-LAW.md` 境界 ② に「応答型」を追加。返すもの (条文・通達・裁決の提示 / 制度の概観と改正履歴 / 論点の列挙 / 何が事実認定に依存するかの明示 / `legal_status` の階層) と、返さないもの (結論 / 可否の判定 / 金額・税額の確定 / 書類の起案・文案 / 推測) を表で固定した。**返さないものは注意喚起を添えても返さない**
- 同じ節に「なぜ返さないのか — 基準が書けないからではない」を追加。当てはめの基準は条文と通達に書いてあり、返さない理由は §1 の独占規定であることを明示した。「資料が揃えば将来は結論を返してよくなる」という読みを残さないため
- `docs/BUSINESS-LAW.md` §2 冒頭に、当てはめが判定の置き場所として **系の外** にあたることを追加。[houki-hub](https://github.com/shuji-bonji/houki-hub) の「判定の置き場所は 3 つではなく 4 つ」と語彙を揃えた
- `SKILL.md` 鉄則 1 に同じ応答型の表を置き、`docs/BUSINESS-LAW.md` の応答型へ導線を張った

### 修正

- `SKILL.md` 関連リンクの `README.md` が `skills/houki-research/README.md` を指していたのを `../../README.md` に修正 (リポジトリルートの README)

### 更新

- `docs/CITATION.md` の「ユーザーの問いと citation の最低粒度」で、個別事案への当てはめの行に応答型への参照を追加
- `README.md` の「業法独占への配慮」に、返すもの / 返さないものの要約を追加
- `README.md` の「何を提供するのか」を書き直した。「`npm install` するものではない」という否定形をやめ、**何の行動方針なのか** を 4 つの表 (業法独占規定への注意喚起 / 横断オーケストレーション / citation の標準化 / 業務外利用の境界設定) で示し、配布が claude-plugins marketplace 経由であることを書いた。図はそのまま
- `README.md` の「業法独占への配慮」を、応答型の表 + GitHub アラート (`[!IMPORTANT]` / `[!WARNING]`) に組み替えた。長い一続きの段落をやめた
- `README.md` のスコープ注記と推奨最小バージョン注記を `[!NOTE]` アラートにした
- `docs/BUSINESS-LAW.md` §6 メンテナンス方針に、応答型を変えるときは houki-hub と語彙を揃える旨を追加

## [0.2.1] - 2026-09-08

**patch リリース** — SKILL.md の記述の修正だけです。手順・エラー契約・citation 書式は変わりません。

### Fixed

- 鉄則 3 の「法律本文 (③) の入口は 3 つある」を「4 つ」に修正。v0.2.0 で `get_law` / `get_toc` / `search_law` / `search_fulltext` の 4 行の表を足したとき、直前の文が 3 つのままだった（plugin 経由で読み込んだ SKILL.md を確認して発見）

## [0.2.0] - 2026-09-07

MCP 側の更新（houki-egov-mcp 0.5.3 / houki-nta-mcp 0.10.2）に合わせた追随。Skill の正典（エラーコードの語彙・citation 書式・業法の注意喚起）は変えていない。

### 修正

- examples / workflows の `get_law` 呼び出し例が、存在しない引数 `lawNumber` を使っていたのを `law_name` に修正（6 か所）。egov 0.5.3 以降は `tools/list` の `inputSchema` で引数を検証するため、旧例文のままだと `INVALID_ARGUMENT` になる
- `examples/error-recovery-patterns.md` の `OUT_OF_SCOPE` シナリオを、実際に `OUT_OF_SCOPE` が返る呼び出し（`nta_get_tsutatsu` に法令名を渡す）に差し替え。旧例（`nta_get_tax_answer` に `id`）は引数名が `no` なので `INVALID_ARGUMENT` になっていた。`source_mcp_hint` の値も実装どおり `"houki-egov"` に修正

- `resolve_abbreviation` の呼び出し例が `name` を渡していたのを `abbr`（両 MCP の必須引数）に修正（2 か所）。`source_mcp_hint` の値も `"houki-nta"` / `"houki-egov"` に

### 追加

- `SKILL.md` 鉄則 3 と `workflows/tax-research.md` ステップ ③ に、法律本文の入口 4 つ（`get_law` / `get_toc` / `search_law` / `search_fulltext`）の使い分け表を追加。`search_fulltext` の `source: "api-fallback"` のときの振る舞い（本文検索が行われていないことを回答に明示し、`bulk_download_everything` を案内）を記載
- `docs/ERROR-HANDLING.md` / `docs/ERROR-CODES.md` の `INVALID_ARGUMENT` に、`detail.issues[].path` でどの引数かを特定する手順を追加

### 更新

- `examples/error-recovery-patterns.md` 末尾の対応表: houki-nta-mcp の構造化エラーを「Unreleased」から「v0.10.0+」に。引数検証の行を追加
- `docs/ARCHITECTURE.md` の配布形態を plugin 化後の状態に（`.claude-plugin/plugin.json` + claude-plugins marketplace）
- `README.md` と `release.yml` のリリースノートの推奨最小バージョンを egov 0.5.3 / nta 0.10.0 に

## [0.1.0] - 2026-05

初版。plugin 化と GitHub Release の自動化。

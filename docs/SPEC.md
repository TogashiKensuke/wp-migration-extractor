# SPEC — WP移行エクストラクター

> 2026-12-08 に富樫さんと壁打ちで確定した仕様。実装はこの文書を正とする。
> 公開形態の決定：GitHub Public＋GitHub Pages を付ける（2026-12-08 本人決定）。

## 1. 何を作るか

WordPress サイトの URL を入れると、公開 REST API から投稿・固定ページ・メディアを取得してダウンロードできる、ブラウザ完結の移行・棚卸しツール。

- 取得対象：投稿（posts）・固定ページ（pages）・メディア（media）。カテゴリ・タグは一覧 CSV の列として付ける。
- 出力は2系統：
  1. 一覧 CSV（posts.csv / pages.csv / media.csv）：タイトル・URL・公開日・カテゴリ等、メタ情報だけ。軽い。
  2. 本文入り JSON（投稿タイプ別：posts.json / pages.json / media.json）：本文（HTML）まで含む正本。重くなる。
- 「一覧のみ / 本文込み」を実行前に選べる。本文込みは重くなるため、投稿タイプごとに分割して出す。
- サーバーへデータを送らない。通信は「使う人のブラウザ → 対象の WordPress サイト」だけ。

## 2. 誰が使うか・位置づけ

- 主な使い手：管理者権限をもらえないまま移行を引き受けた制作者（フリーランス・小規模制作会社）、および富樫さん自身（浅草新仲見世の移行で同じ作業を自作スクリプトで乗り切った実績あり）。
- 位置づけ：実績作り・案件獲得が主。収益の柱ではない。「自分が案件で繰り返し使う道具＋移行で困った状況を乗り切れる人という営業材料」。
- 収益化区分：実績作り・流入型。公開方針：GitHub Public。
- 権利・リスク：取得できるのは公開されているものだけ。下書き・設定・ユーザー・プラグインのデータは取れない。REST API を塞いでいるサイトでは動かない。その旨を画面に明示する。

## 3. 公開形態

- ドメイン：なし。Netlify・GA・AdSense もなし。
- 実体は静的 HTML＋JS のページ1枚（index.html をリポジトリ直下に置く）。JS は分割モジュールにせず単一 HTML に内蔵する（ローカルファイルで開く場合、モジュール分割だと読み込み制限に当たるため）。
- 動かし方は2通り：
  1. リポジトリをダウンロードして index.html をブラウザで開く（ダブルクリック）。
  2. GitHub Pages（`togashikensuke.github.io/wp-migration-extractor`）の URL を開く。Pages の有効化は富樫さんが行う（リポジトリ設定の1操作で、実装側の作業ではない）。
- 根拠（2026-12-08 実測）：wordpress.org/news と techcrunch.com の `/wp-json/wp/v2/posts` に `Origin: null`（ファイル直開き相当）でアクセスしたところ、両サイトとも `Access-Control-Allow-Origin: null` が返ってきた。WordPress コアの REST API はファイル直開きでもブラウザから読める見込みがある。ただし REST を無効化しているサイトや、セキュリティプラグイン・CDN でヘッダーを削っているサイトでは読めない。エラー時は原因の切り分け表示を出す（§5）。

## 4. 技術（一次情報で裏取り済み、確認日 2026-12-08）

- 使用技術：バニラ JS＋静的 HTML 単一ページ。依存ゼロ・ビルドなし。理由：この道具の肝は「ブラウザでそのまま動く」ことで、ビルド工程が要らない。代替案：Eleventy 構成（ページを増やす将来があるなら）だが今回は過剰。
- REST API の仕様（出典：WordPress REST API Handbook「Pagination」、developer.wordpress.org）：
  - ベースは `{site}/wp-json/wp/v2/{posts,pages,media}`。パーマリンクがプレーンなサイトでは `/?rest_route=/wp/v2/posts` の形にフォールバックする。
  - `per_page` は 1〜100（100 が上限）。既定は 10 件。
  - ページングは `page` を 1 から増やす。応答ヘッダー `X-WP-Total`（総件数）と `X-WP-TotalPages`（総ページ数）を読む。`X-WP-TotalPages` は `Access-Control-Expose-Headers` で公開されている（上記2サイトで実測確認）。
  - `_fields` で返す項目を絞れる。一覧取得時は項目を絞って軽くする。
  - 公開コンテンツのみ。`status=publish` が既定。下書き・非公開は認証なしでは取れない。
- CORS（出典：WordPress 関数 `rest_send_cors_headers()`、developer.wordpress.org。実測 2026-12-08）：
  - コアはリクエストの `Origin` を `Access-Control-Allow-Origin` にそのまま返し、`Access-Control-Allow-Credentials: true` を付ける。`Origin: null` には `Access-Control-Allow-Origin: null` が返る（wordpress.org/news、techcrunch.com で実測）。
  - したがって file:// 直開き・GitHub Pages のどちらからでも、コア既定のサイトは読める見込み。ただし REST 無効化サイトでは 403 が CORS ヘッダーなしで返る場合があり、その場合はブラウザが TypeError で弾く（区別できない）。エラー表示は「取得できない」＋考えられる原因の列挙に留め、原因の断定はしない。
- 出力（ブラウザのダウンロード）：
  - 出力先はローカルのみ。ブラウザの JS は任意の場所に書き込めないので、ダウンロードで出す。通常はブラウザのダウンロードフォルダに落ちる（保存先確認 ON なら都度選べる）。
  - Chrome/Edge ではファイルごとに保存先ダイアログを出す File System Access API（`showSaveFilePicker`）が使える。投稿タイプ別 JSON など複数ファイルを出すときはそちらを主にし、他ブラウザでは通常ダウンロードに落とす。対応状況は実装時のテストで確認する。
- サイズの目安（新仲の実績から）：
  - 一覧 CSV は軽い。メタ情報だけなら 1 件あたり数百バイト。ファイル 4,280 件規模でも数 MB に収まる。
  - 本文入り JSON は重い。1 件 5〜50KB 程度で、数千件のサイトだと数十 MB 級になりうる。新仲の控え 1.3GB の大半は画像ファイルそのもので、テキストだけならそこまではいかない。
  - 設計上の制約：ブラウザ完結だと大きい JSON を丸ごとメモリに抱えるのが一番の制約。対策として、取得は `per_page=100` でページ単位に回し、進捗（何件目/総件数）を表示する。本文込みは投稿タイプ別に分割し、「一覧のみ」を既定にする。

## 5. 画面と機能（v1 の範囲）

1. URL 入力欄（対象サイトのトップ URL）。入力例を置く。
2. 取得対象の選択：投稿・固定ページ・メディアのチェック（既定は全部）。
3. 出力モードの選択：①一覧のみ（CSV）②本文込み（CSV＋JSON）。既定は①。
4. 実行ボタン。進捗表示（対象ごと：取得済み件数 / 総件数、現在ページ）。
5. 完了後、ファイルごとのダウンロードボタン（＋対応ブラウザでは保存先選択）。
6. 結果サマリ：取得件数・失敗件数・各ファイルの概算サイズ。
7. 注意書き（常時表示）：取れるのは公開コンテンツだけ／REST を塞いでいるサイトでは動かない／取得したデータは自分のブラウザ内に留まり外部送信しない。
8. エラー表示：URL が WordPress でない／REST に到達しない（404）／認証が必要（401）／通信・CORS で読めない、を区別して出す。区別できない場合はその旨を書く。

## 6. リポジトリに入れないもの

- 他サイトから取得した実データ（テストで取った JSON・CSV 等）。
- 秘密情報（API キー、.env 等）。
- 動作確認の対象は、公開されている WordPress サイト（例：wordpress.org/news）。gatowostudio.com は WordPress ではないので対象外。新仲の現行サイトは顧客のサイトなので、テストに使わない。

## 7. テスト（実装側が行う）

1. 公開 WordPress サイト（wordpress.org/news 等）で、投稿・固定ページ・メディアの一覧 CSV が正しく出ること。件数が `X-WP-Total` と一致すること。
2. 本文込みで JSON が出ること。本文（HTML）が含まれていること。投稿タイプ別に分割されていること。
3. REST が無効な URL・WordPress でない URL で、画面に分かりやすいエラーが出ること（無言で止まらないこと）。
4. ファイル直開き（file://）と http(s) 配信（ローカルサーバー）の両方で動くこと。
5. 大きめのサイト（100 件超の投稿があるサイト）でページングが最後まで回り、欠落がないこと。
6. 秘密情報スキャン：API キー・.env 等がリポジトリに含まれていないこと。

## 8. 完成の定義

- GitHub Public リポジトリに公開され、README にスクショと使い方があること。
- GitHub Pages の URL からそのまま使えること（有効化は富樫さんが行う）。
- §7 のテストが通り、docs/RESULT.md に結果が書かれていること。
- 台帳と作るものリスト（id 1）の状態が「公開済み」に更新されること（Muse が行う）。
- 本体サイト gatowostudio.com の「作ったもの」への掲載はしない（サービスの公開ではなく GitHub 公開のため）。

## 9. 分担

- 富樫さん：空のリポジトリ作成（Public、`wp-migration-extractor`）、Claude Code への1行指示、GitHub Pages の有効化。
- Muse：SPEC/INSTRUCTIONS の作成と push、結果の確認、台帳・作るものリストの更新。GA・AdSense・Netlify・ドメインは今回なし。

## 10. 出典と確認日

- WordPress REST API Handbook「Pagination」（developer.wordpress.org）：`per_page` 上限 100、`X-WP-Total` / `X-WP-TotalPages`。確認日 2026-12-08。
- WordPress 関数 `rest_send_cors_headers()`（developer.wordpress.org）：Origin をそのまま返す。確認日 2026-12-08。
- 実測 2026-12-08：`curl -H "Origin: null"` で wordpress.org/news と techcrunch.com の `/wp-json/wp/v2/posts?per_page=1` にアクセスし、両サイトで `Access-Control-Allow-Origin: null` と `Access-Control-Expose-Headers: X-WP-Total, X-WP-TotalPages, Link` の返却を確認。`Origin: https://example.com` ではその値がそのまま返ることも確認。
- 新仲の抽出実績（富樫さんの PC、2026-12-05 の控え）：`tools/fetch_rest.py`＋`tools/backup_public.py` で公開 REST から全件取得。`rest/` に投稿タイプ別 JSON、`cache/` に HTML、`files/` に実ファイル、CSV は一覧・記録用。ファイル 4,280 件・控え全体 1.3GB。

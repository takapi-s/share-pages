# 技術選定

JavaScript でローカルの Node.js 版と公開用の Cloudflare Workers 版を実装しています。保存先はそれぞれ JSON ファイルと R2 で、共有操作は MCP からも呼び出せます。

**記録の読み方**　実装の説明はリンク先のコードに基づきます。別途根拠を示した箇所以外、採用理由と当時の比較の有無は不明です。代替案・制約・見直し条件は現行実装を基にした事後評価です。

## 処理の流れと事後比較

### JavaScript と実行環境

[Node.js の入口](../src/server.js)と [Worker](../worker/index.js) は JavaScript の ES モジュールを使い、[プレビュー処理](../preview.js)を共有する。Node.js ではファイルを直接扱い、Worker ではリクエストごとに環境からストレージを受け取る。共通処理を標準 API に寄せると両環境で利用できる。TypeScript なら保存形式の変更を呼び出し元まで追いやすくなるが、型検査の工程が増え、外部入力の検証も引き続き必要になる。

### 永続化と有効期限

[ローカル版](../src/storage.js) は起動時に pages.json を Map に復元する。少量のデータを確認しやすい反面、別プロセスが同じファイルを書き換えてもメモリ内の状態には反映されない。複数の書き手が必要なら SQLite のトランザクションが候補になる。

[公開版](../worker/index.js) は [R2 バインディング](../wrangler.jsonc)を使い、ページごとのキーでオブジェクトを扱う。72 時間の公開期限は読み取り時の判定と保存データの削除を分けて考える。期限を過ぎた直後に閲覧できないことと、実体が消える時刻は別々に検証する。一覧はプレフィックスの列挙と個別のメタデータ確認が必要になるため、件数が増えたら期限で検索できる DB と読み取り回数を比較する。

### Markdown と MCP

[アプリ](../src/app.js) と Worker は Markdown を HTML に変換する。Marked による変換と、入力された HTML をどの権限で表示させるかは別の処理になる。[ローカル MCP](../mcp/share-pages-mcp.js) と Worker のツールでは SDK と Zod を使って操作と引数を表す。固定の HTTP クライアントよりツールを発見しやすい分、両方の入口でサイズ制限・期限・削除結果を揃える必要がある。[テスト](../test/app.test.js)を拡張するなら同じ入力を両方に渡して結果を比較する。

## 直接依存の一覧

依存定義ごとの宣言です。開発用・任意のものを含み、実行時の利用を保証しません。バージョンはリンク先を参照してください。

### [package.json](../package.json)

- dependencies · `@modelcontextprotocol/sdk`, `agents`, `marked`, `zod`

## 比較に使った公式資料

- [developers.cloudflare.com — workers-api](https://developers.cloudflare.com/r2/get-started/workers-api/)
- [docs.python.org — sqlite3.html](https://docs.python.org/3/library/sqlite3.html)

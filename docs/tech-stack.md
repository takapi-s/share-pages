# 技術選定

AI が生成した資料を、Google Drive に一時ファイルを増やさずにリンクで共有するためのツールです。

## 開発の背景と設計

共有したいのは、その場で相手に見せる Markdown や HTML です。過去の資料を探す用途は想定していません。不要になった資料を後から整理する負担を減らすため、公開期限を72時間に設定しています。

共有時には MCP から本文を渡して URL を受け取り、閲覧時には期限を確認します。公開環境では費用とサーバー管理の負担を抑えたいという理由で Cloudflare を選びました。Workers がリクエストを処理し、R2 がページを保持します。長期保存が必要な資料は別途保管する前提です。

開発の背景は開発者の説明に基づきます。以下の代替案は事後比較です。個々のライブラリについて、明記したもの以外は採用時の比較の有無や決め手が不明です。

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

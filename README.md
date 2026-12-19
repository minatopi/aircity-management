# AIRCITY 管理サイト

ダッシュボード、ユーザー管理、BAN、通報、Axiom の操作ログ、D1 の移動履歴、停止設定を備えた AIRCITY の管理画面です。管理画面の構成と権限分離は [Chanpro 管理サイト](https://github.com/minatopi/chanpro-gather-management) を参考にしています。

## 公開

1. AIRCITY の D1 マイグレーションを適用します。
2. Worker に `ADMIN_FULL_PASSWORD`、`ADMIN_VIEW_PASSWORD`、32文字以上の独立した `ADMIN_SESSION_SECRET` をシークレットとして設定します。固定パスワードは別々に設定してください。
3. Worker に Axiom の `AXIOM_INGEST_TOKEN`、`AXIOM_QUERY_TOKEN` とデータセット名 `AXIOM_DATASET` を設定します。既定のデータセット名は `aircity-audit` です。
4. Worker を再デプロイし、このリポジトリのルートを GitHub Pages で公開します。管理画面は AIRCITY 本番 Worker に接続します。別オリジンで公開する場合は Worker の `FRONTEND_ORIGINS` に追加します。

AIRCITY のユーザー名とパスワードに加え、管理用の固定パスワードを入力します。全権限の固定パスワードでサインインした管理者は、ユーザー別に閲覧セッションの権限を編集できます。管理セッションは D1 で管理し、署名と有効期限を API 側で確認します。


## 管理セッションの設定エラー

シークレットは、管理画面が接続する本番 Worker `aircity`（`https://aircity.s-minamio61.workers.dev`）の実行環境に登録します。AIRCITY リポジトリで `npx wrangler secret list` を実行すると、対象 Worker のシークレット名を確認できます。

`ADMIN_SESSION_SECRET` は署名鍵です。管理画面に入力する固定パスワードには `ADMIN_FULL_PASSWORD` または `ADMIN_VIEW_PASSWORD` を使います。署名鍵には32バイト以上のランダムな値を設定してください。

移動履歴では、離陸、着陸、チューブによるドーム通過を確認できます。開くには操作ログの閲覧権限が必要です。

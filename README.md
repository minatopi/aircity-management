# AIRCITY 管理サイト

公開エリアの仮想カメラと Axiom の操作ログを閲覧できます。カメラはアバターの位置・向きから固定視点の簡易3Dビューを描画します。ログは認証、エラー、設定変更、新規登録、アカウント削除で絞り込めます。

## 設定

1. Axiom にログ用データセットを作成します。
2. AIRCITY の Worker に、書き込み用 `AXIOM_INGEST_TOKEN`、読み取り用 `AXIOM_QUERY_TOKEN`、32文字以上のランダムな `ADMIN_MONITOR_KEY` をシークレットとして登録します。
3. Worker の変数 `AXIOM_DATASET` にデータセット名を設定します。既定値は `aircity-audit` です。EU のデータセットでは `AXIOM_EDGE=eu-central-1.aws.edge.axiom.co` を設定します。
4. Worker をデプロイし、このリポジトリのルートを GitHub Pages に公開します。管理サイトのオリジンを Worker の `FRONTEND_ORIGINS` に加えてください。既定値は `https://minatopi.github.io` です。
5. 管理画面に Worker URL と管理キーを入力します。

ログの転送・検索は Worker が実行します。操作ログにパスワード、招待コード、チャット本文、アバター画像は含まれません。

UI 参考 [Chanpro 管理サイト](https://github.com/minatopi/chanpro-gather-management)
API 参考 [Axiom へのログ送信](https://axiom.co/docs/restapi/ingest)

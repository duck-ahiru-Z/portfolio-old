# 旧ポートフォリオ

岩倉隼人（duck-ahiru-Z）の旧ポートフォリオサイトです。AstroとTailwind CSSで、作品・受賞歴などを紹介します。

公開先: https://duck-ahiru-z.github.io/portfolio-old/

現在のポートフォリオのソースは [portfolio](https://github.com/duck-ahiru-Z/portfolio) を参照してください。

## ローカル開発

Node.jsとnpmを用意し、リポジトリのルートで実行します。既存のGitHub ActionsではNode.js 20を指定しています。

```sh
npm ci
npm run dev
```

ターミナルに表示されるURLを開きます。終了は Ctrl+C です。

### ビルドと確認

```sh
npm run build
npm run preview
```

通常のローカルビルドは `astro.config.mjs` の `base: '/portfolio'` を利用します。ローカルの表示URLもそのベースパスに合わせてください。

GitHub Pagesのデプロイ用ビルドは、ワークフローがPages設定から取得したsiteとbaseで上書きします。`/portfolio-old/` に合わせた出力をローカルで確認する場合は、次のように指定できます。

```sh
npm run build -- --site https://duck-ahiru-z.github.io --base /portfolio-old
npm run preview
```

## 主な構成

- `src/pages/index.astro`: ポートフォリオのページ
- `src/layouts/Layout.astro`: 共通レイアウト
- `src/data/products.json`: 作品データ
- `src/data/awards.json`: 受賞歴データ
- `src/styles/global.css`: 共通スタイル
- `astro.config.mjs`: AstroとTailwind CSSの設定
- `.github/workflows/astro.yml`: GitHub Pagesへのビルド・デプロイ

作品や受賞歴の更新は、該当するJSONとページでの利用箇所を確認してください。

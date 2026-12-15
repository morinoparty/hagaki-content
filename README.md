# hagaki-content

[hagaki](https://github.com/morinoparty/hagaki) のサンプル content リポジトリ。
`content/` の記事を Cloudflare Workers (Worker 名 `hagaki-content`) の Static Assets で配信します。

配信 URL: `https://hagaki-content.<subdomain>.workers.dev` (subdomain は未確定)

## 構成

```text
content/
├── article/<uuid>/
│   ├── index.mdx        # 記事本体 (frontmatter + MDX)
│   ├── info.json        # 生成物
│   └── assets/<id>.avif # 記事の画像
├── categories/<slug>.json
├── article.json         # 生成物
├── slug-index.json      # 生成物
└── categories.json      # 生成物
src/index.ts             # hagaki/content-worker の createContentApp() (draft 記事を 404 にする)
cloudflare.config.ts     # Worker 設定 (cf)
wrangler.config.ts       # ビルド設定 (build.command = hagaki generate, assets ディレクトリ)
```

- フォーマットの正は hagaki の [`sample/README.md`](https://github.com/morinoparty/hagaki/blob/main/sample/README.md)。
- 生成物は `cf dev` / `cf build` の前に `wrangler.config.ts` の build.command (`hagaki generate`) が作り、git にはコミットしません。単体で作るときは `pnpm run generate`。
  `info.json` の履歴は git log から作るので、浅い clone では欠けます。
- worker を通るのは `/article/*` だけで、それ以外は Assets から直接返します。
- hagaki は npm の `@morinoparty/hagaki` に依存しています。

## ローカル開発

Node.js 26.12 以上 (cf の対応範囲) と pnpm 12 が必要です。

```sh
pnpm install
pnpm exec cf dev    # hagaki generate を実行してから起動
pnpm run typecheck
```

## deploy

- **GitHub Actions**: PR・main への push・手動実行で build と dry-run を実行し、main への push と main での手動実行のときだけ本番に deploy します (`.github/workflows/deploy.yml`)。Dependabot の PR は `.github/workflows/dependabot_auto_merge.yml` が Deploy の成功後に squash マージし (patch / minor のみ)、GITHUB_TOKEN のマージでは push のワークフローが起動しないため、マージ後に `deploy.yml` を main で `workflow_dispatch` して本番に deploy します。`.github/workflows` を変える PR (GitHub Actions の更新など) は GITHUB_TOKEN ではマージできないため、手でマージします。
- **手動**: `.env` を埋めたうえで

  ```sh
  pnpm exec cf deploy --mode production   # build (hagaki generate を含む) → deploy
  ```

## 初回セットアップ

1. `.env.example` を `.env` にコピーし、`CLOUDFLARE_ACCOUNT_ID` と `CLOUDFLARE_API_TOKEN` (Workers Scripts:Edit 権限) を入れる。`cf` は `.env` から読みます。
2. GitHub secrets に登録する: `gh secret set -f .env`

## hagaki アプリ側との連携

hagaki を使うアプリの環境変数で次のように指定します。

```text
HAGAKI_GITHUB_OWNER=Nlkomaru
HAGAKI_GITHUB_REPO=hagaki-content
HAGAKI_CDN_BASE_URL=https://hagaki-content.<subdomain>.workers.dev
```

エディタからの保存はこのリポジトリへの commit として届き、main に入ると Actions が deploy します。

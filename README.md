# Ryohei Kamo

Webアプリケーションエンジニア（PHP / Laravel 約9年）。

EC・CMS・金融・旅行・建設など幅広い業界で、Webアプリケーション・業務システム・REST API の開発に携わってきました。
近年は要件定義・画面設計・DB設計などの上流工程も担当しています。

## Skills

| 分野 | 技術 |
|---|---|
| Backend | PHP / Laravel / Livewire / Symfony / Java |
| Frontend | JavaScript / Vue.js / jQuery / React・TypeScript（個人開発） |
| Database | MySQL / PostgreSQL / MariaDB / Redis |
| Infra / CI | Docker / Linux / Nginx / Apache / GitHub Actions |
| 個人開発・学習 | Go |

## Featured Projects

### [ai-slack-bot](https://github.com/RyoheiKamo/ai-slack-bot)

Laravel 製の Slack AI チャットボット。スレッドの会話履歴をふまえて OpenAI で回答を生成します。

- PHP 8.3 / Laravel 13 / Sanctum、Redis キューによる非同期処理、MySQL への会話履歴の永続化
- Repository・Service による責務分離
- React + TypeScript の管理画面（会話履歴・失敗ジョブの確認・再実行）
- GitHub Actions で Pint / PHPStan / PHPUnit / Vitest を実行

### [go-slack-bot](https://github.com/RyoheiKamo/go-slack-bot)

ai-slack-bot と同じ機能を Go で再実装したもの。

- 標準の `net/http`・`log/slog`、asynq（Redis）によるジョブキューと定期実行
- 管理 API を Go で実装し、React の管理画面を共有
- GitHub Actions で gofmt / go vet / staticcheck / go test を実行

## 得意なこと

- Laravel を中心とした Web アプリケーション・REST API 開発
- Repository / Service / UseCase による責務分離
- SQL チューニング、既存システムの解析・リプレイス
- 生成AIを活用した設計・レビュー・ドキュメント作成

<!-- LEARNING_STATS_START -->

## Language Stats

| Language | Files | Code |
|---|---:|---:|
| PHP | 98 | 6049 |
| Go | 48 | 5994 |
| TypeScript | 46 | 3737 |
| JavaScript | 2 | 23 |

<!-- LEARNING_STATS_END -->

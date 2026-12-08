# Ryohei Kamo

Webアプリケーションエンジニア（PHP 約9年）。

Laravel・CakePHP・Zend・EC-CUBE4（Symfony）など複数のフレームワークで、EC・CMS・金融・旅行・医療・建設など幅広い業界の Webアプリケーション・業務システム・API の開発に携わってきました。
稼働中システムの保守改修やリプレイスの経験が多く、近年は要件定義・基本設計などの上流工程や性能検証も担当しています。

## Skills

| 分野 | 技術 |
|---|---|
| Backend | PHP / Laravel / CakePHP / Zend / EC-CUBE4（Symfony）/ WordPress |
| Frontend | JavaScript / jQuery / Vue.js / Livewire / React・TypeScript（個人開発） |
| Database | MariaDB / MySQL / PostgreSQL / SQL Server / Elasticsearch / Redis（個人開発） |
| Infra / CI | Docker / Linux / Apache / k6 / GitHub Actions（個人開発） |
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

- PHP による Web アプリケーション・API 開発
- 稼働中システムの保守改修・リプレイス（既存コードの解析と動作検証）
- ユニットテスト・試験項目書による品質確保
- パフォーマンス改善・性能検証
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

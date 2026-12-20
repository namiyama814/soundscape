# 技術スタック

## 開発方針
AIに専用のPCを持たせ、人間と同じ物理空間で協働できる環境を構築する。

## 採用技術
| 項目 | 技術 |
| --- | --- |
| 開発言語 | TypeScript |
| ランタイム | Node.js |
| HTTPフレームワーク | Hono |
| データベース | PostgreSQL |
| ORM | Prisma |
| スキーマ検証 | Zod |
| 通信 | REST API / WebSocket |
| テスト | Vitest |
| パッケージ管理 | pnpm |
| 配布・実行 | Docker / Docker Compose |
| エージェントハーネス | OpenClaw |
| OpenClaw連携 | OpenClaw Plugin / Gateway API |
| 初期音声端末 | Amazon Echo / Echo Show |
| 音声入力・対話応答 | Alexa Skills Kit |
| 自発的発話 | Home Assistant（Alexa Devices） |

## アーキテクチャ
独立したサーバーアプリケーションとして構築する。
OpenClaw Pluginと端末ごとのアダプターを分離し、他のエージェントハーネスや端末にも対応できる設計とする。

- サーバー本体：会話、イベント、自発的発話、端末連携を管理する。
- OpenClaw Plugin：エージェントに発話などのツールを提供し、必要な実行イベントをサーバー本体に伝える。
- OpenClaw Gateway API：サーバー本体からエージェントを呼び出す。
- Alexa Skills Kit：人間からの音声入力と対話中の応答を扱う。
- Home Assistant：Echoへの自発的な音声出力を扱う。
- PostgreSQL：本体で必要となる会話、イベント、端末などの状態を保持する。

## リポジトリ構成案

```text
repository/
├── apps/
│   └── server/
├── packages/
│   ├── core/
│   ├── shared/
│   ├── database/
│   ├── openclaw-plugin/
│   └── alexa-adapter/
├── docker-compose.yml
├── pnpm-workspace.yaml
└── README.md
```
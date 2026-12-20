# アーキテクチャ・インターフェース仕様

## 1. コンポーネントの責任範囲

| コンポーネント | 責任範囲 |
| --- | --- |
| Server | HTTP APIの提供、認証、リクエストの受付 |
| Core | 会話、エージェント、端末、発話要求の管理 |
| Database | Prismaスキーマ、データの永続化、マイグレーション |
| Shared | 共通型、Zodスキーマ、API・イベントの型定義 |
| OpenClaw Adapter | OpenClawへのメッセージ送信、実行結果の取得 |
| OpenClaw Plugin | 発話ツールの登録、エージェントの実行イベント通知 |
| Alexa Adapter | 音声入力の受付、Alexaへの応答 |
| Home Assistant Adapter | Echoへの自発的発話の配信 |

## 2. 共通データモデル

| モデル | 管理する情報 |
| --- | --- |
| `Agent` | エージェント情報、接続先 |
| `Device` | 音声端末情報、接続方式 |
| `Conversation` | 会話とOpenClawセッションの対応関係 |
| `Message` | 発言内容、発言者、会話履歴 |
| `SpeechRequest` | 発話内容、発話先、配信状態 |
| `Event` | コンポーネント間のイベント履歴 |

## 3. イベント仕様

### 共通形式

```typescript
interface SystemEvent<T> {
  id: string;
  type: string;
  source: string;
  timestamp: string;
  correlationId?: string;
  payload: T;
}
```

### イベント一覧

| イベント名 | 発生条件 |
| --- | --- |
| `message.received` | 人間からのメッセージを受信した |
| `agent.response` | AIからの応答を受信した |
| `agent.task.completed` | AIのタスクが完了した |
| `agent.task.failed` | AIのタスクが失敗した |
| `speech.requested` | 発話要求が登録された |
| `speech.dispatched` | 音声端末への配信要求が受理された |
| `speech.failed` | 発話の配信に失敗した |


## 4. REST API仕様

| メソッド | エンドポイント | 用途 |
| --- | --- | --- |
| POST | `/api/v1/messages` | メッセージの送信 |
| POST | `/api/v1/speech` | 発話の要求 |
| POST | `/api/v1/events` | 外部コンポーネントからのイベント通知 |
| GET | `/api/v1/agents` | エージェント一覧 |
| POST | `/api/v1/agents` | エージェント登録 |
| GET | `/api/v1/devices` | 端末一覧 |
| POST | `/api/v1/devices` | 端末登録 |
| GET | `/api/v1/conversations/:id` | 会話情報の取得 |
| GET | `/api/v1/speech/:id` | 発話要求の状態取得 |
| GET | `/health` | ヘルスチェック |


## 5. OpenClaw Pluginのツール仕様

```typescript
interface SpeakRequest {
  deviceId: string;
  text: string;
  conversationId?: string;
  expectsReply?: boolean;
}
```


## 6. 処理フロー

```mermaid
sequenceDiagram
    participant H as 人間
    participant E as Echo
    participant C as Core
    participant O as OpenClaw
    participant A as Home Assistant

    H->>E: タスクを依頼
    E->>C: メッセージ送信
    C->>O: エージェントを呼び出す
    C-->>E: 受付応答
    O->>O: バックグラウンドで処理
    O->>C: speakツールを呼び出す
    C->>A: 発話要求
    A->>E: 音声出力
    E->>H: 報告・相談
```

## 7. 通信方式

| 方式 | 用途 |
| --- | --- |
| REST API | コンポーネント間の操作要求、イベント通知 |
| WebSocket | リアルタイムの状態更新、OpenClaw Gatewayとの通信 |
| 内部イベント処理 | Node.jsプロセス内でのイベント処理 |
| PostgreSQL | イベントと発話要求の永続化 |
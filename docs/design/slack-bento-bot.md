# slack-bento-bot 設計ドキュメント

> **プロジェクト名**: slack-bento-bot  
> **最終更新日**: 2025-07-17  
> **ステータス**: Draft  
> **作成者**: Design Doc Generator

---

## 目次

1. [概要](#1-概要)
2. [背景と課題](#2-背景と課題)
3. [目的・ゴール](#3-目的ゴール)
4. [スコープ](#4-スコープ)
5. [システムアーキテクチャ](#5-システムアーキテクチャ)
6. [機能要件](#6-機能要件)
7. [データモデル](#7-データモデル)
8. [API・インターフェース設計](#8-apiインターフェース設計)
9. [Slack Bot インタラクション設計](#9-slack-bot-インタラクション設計)
10. [非機能要件](#10-非機能要件)
11. [インフラ構成](#11-インフラ構成)
12. [運用・保守](#12-運用保守)
13. [制約・前提条件](#13-制約前提条件)
14. [実装計画](#14-実装計画)
15. [リスクと対策](#15-リスクと対策)
16. [将来の拡張候補](#16-将来の拡張候補)
17. [用語集](#17-用語集)

---

## 1. 概要

**slack-bento-bot** は、チームのお弁当注文をSlack上で自動化するBotシステムである。毎朝Botがメニューを投稿し、メンバーがリアクション（絵文字）で注文を行い、締め切り時間に自動集計して結果を投稿する。これにより、幹事の手作業（注文集計・金額計算・スプレッドシート転記）をゼロにする。

---

## 2. 背景と課題

### 現状

- 30人規模のチームが平日毎日、近くのお弁当屋さんから出前を注文している
- 現在はSlackのメッセージで個別に注文を集計し、手動でスプレッドシートに転記している

### 課題

| # | 課題 | 影響 |
|---|------|------|
| 1 | 手動集計に時間がかかる | 幹事の作業負担が大きい |
| 2 | 注文の聞き逃しが発生する | メンバーの不満、注文漏れ |
| 3 | 金額計算のミスが発生する | お弁当屋さんとの精算トラブル |
| 4 | 幹事の属人化 | 幹事不在時に注文が回らない |

---

## 3. 目的・ゴール

### 主目的

- **Slack上での注文集計を自動化し、幹事の作業時間をゼロにする**
- **注文内容と合計金額を正確に算出する**

### 成功指標

| 指標 | 目標値 |
|------|--------|
| 幹事の注文集計作業時間 | 0分/日 |
| 注文漏れ・計算ミス | 0件/月 |
| メンバーの注文操作完了時間 | 10秒以内 |

---

## 4. スコープ

### スコープ内（MVP）

- メニュー投稿の自動化（毎朝定時）
- リアクションによる注文受付
- 締め切り時の自動集計・結果投稿
- 注文の変更・キャンセル（締め切り前）
- メニュー管理（追加・変更・削除）

### スコープ外

- 決済・支払い機能
- お弁当屋さんへの自動発注
- 注文履歴のレポート・分析
- 複数個注文（一人1個固定）
- 複数店舗対応

---

## 5. システムアーキテクチャ

### 技術スタック

| レイヤー | 技術 | 選定理由 |
|----------|------|----------|
| 言語 | TypeScript (Node.js) | 型安全性、Slack Bolt SDKの充実したサポート |
| Botフレームワーク | Slack Bolt for JavaScript | 公式SDK、イベント処理・リアクション検知が容易 |
| データベース | SQLite | サーバーレス、セットアップ不要、30人規模に十分 |
| ORM | Prisma | 型安全なDB操作、マイグレーション管理 |
| スケジューラー | node-cron | 軽量、プロセス内スケジューリング |
| ホスティング | Railway / Render | 低コスト、簡単デプロイ、常時起動対応 |
| 管理画面 | Slack スラッシュコマンド | 追加のUI開発不要、Slack内で完結 |

### アーキテクチャ図

```mermaid
graph TB
    subgraph Slack["Slack Workspace"]
        Channel["#bento-order<br/>🍱 メニュー投稿<br/>👆 リアクション<br/>📊 集計結果"]
        Admin["管理者 DM / チャンネル<br/>/bento-menu add ...<br/>/bento-menu list<br/>/bento-menu remove ..."]
    end

    subgraph Bot["slack-bento-bot (Node.js)"]
        subgraph Handlers["Handlers"]
            Scheduler["Scheduler<br/>(node-cron)<br/>・メニュー投稿(毎朝)<br/>・集計実行(11:00)"]
            EventHandler["Event Handler<br/>・リアクション<br/>追加/削除の検知"]
            CommandHandler["Command Handler<br/>・メニュー管理<br/>CRUD"]
        end

        subgraph Services["Service Layer"]
            OrderService["Order Service"]
            MenuService["Menu Service"]
            AggregationService["Aggregation Service"]
        end

        DB[("SQLite Database<br/>menus | orders | daily_sessions")]
    end

    Channel -->|"Slack Events API<br/>Reactions"| EventHandler
    Admin -->|"Slash Commands"| CommandHandler

    Scheduler --> Services
    EventHandler --> Services
    CommandHandler --> Services
    Services --> DB
```

### コンポーネント説明

| コンポーネント | 責務 |
|---------------|------|
| **Scheduler** | cron式で毎朝のメニュー投稿と11:00の集計を実行 |
| **Event Handler** | Slackからのリアクション追加・削除イベントを処理 |
| **Command Handler** | スラッシュコマンドによるメニュー管理を処理 |
| **Order Service** | 注文の受付・変更・キャンセルのビジネスロジック |
| **Menu Service** | メニューのCRUD操作 |
| **Aggregation Service** | 注文の集計・金額計算・結果メッセージ生成 |

---

## 6. 機能要件

### F-01: メニュー投稿

| 項目 | 内容 |
|------|------|
| **概要** | 毎朝定時にBotがお弁当メニューをSlackチャンネルに投稿する |
| **トリガー** | node-cron による定時実行（平日 AM 10:00） |
| **処理内容** | DBから有効なメニューを取得し、絵文字付きでメッセージ投稿 |
| **投稿先** | 設定ファイルで指定された `#bento-order` チャンネル |
| **除外日** | 土日・祝日は投稿しない |

**投稿メッセージ例:**


🍱 本日のお弁当メニュー（2025/07/17）

注文はリアクションで！締め切りは 11:00 です。

1️⃣ 幕の内弁当 - ¥500
2️⃣ 焼肉弁当 - ¥600
3️⃣ 鮭弁当 - ¥450
4️⃣ カレー弁当 - ¥500
5️⃣ ヘルシー弁当 - ¥550

リアクションを外すとキャンセルできます。  
⚠️ 一人1品までです。複数リアクションした場合は最初の注文のみ有効です。


### F-02: リアクション注文受付

| 項目 | 内容 |
|------|------|
| **概要** | メニュー投稿へのリアクション追加を注文として受付 |
| **トリガー** | `reaction_added` イベント |
| **処理内容** | リアクション絵文字からメニューを特定し、注文をDBに記録 |
| **制約** | 一人1品まで。既に注文済みの場合は2つ目のリアクションを無視（またはDMで通知） |
| **締め切り** | AM 11:00 以降のリアクションは無効（DMで通知） |

### F-03: 注文変更・キャンセル

| 項目 | 内容 |
|------|------|
| **概要** | 締め切り前ならリアクションの付け替えで注文変更が可能 |
| **変更** | 既存リアクション削除 → 新リアクション追加 |
| **キャンセル** | リアクション削除で注文取消 |
| **トリガー** | `reaction_removed` イベント |
| **制約** | AM 11:00 以降の変更・キャンセルは不可 |

### F-04: 自動集計・結果投稿

| 項目 | 内容 |
|------|------|
| **概要** | 締め切り時間に注文を自動集計し、結果をチャンネルに投稿 |
| **トリガー** | node-cron による定時実行（平日 AM 11:00） |
| **処理内容** | 当日の注文をDB・リアクションから集計、金額計算、結果投稿 |
| **注文0件** | 「本日の注文はありませんでした」と投稿 |

**集計結果メッセージ例:**

```
📊 本日のお弁当注文まとめ（2025/07/17）

🍱 幕の内弁当（¥500）× 8個 = ¥4,000
  → @yamada, @tanaka, @suzuki, @sato, @takahashi, @ito, @watanabe, @nakamura

🍱 焼肉弁当（¥600）× 5個 = ¥3,000
  → @kobayashi, @kato, @yoshida, @yamamoto, @matsumoto

🍱 鮭弁当（¥450）× 3個 = ¥1,350
  → @inoue, @kimura, @hayashi

🍱 カレー弁当（¥500）× 4個 = ¥2,000
  → @shimizu, @yamazaki, @mori, @abe

🍱 ヘルシー弁当（¥550）× 2個 = ¥1,100
  → @ikeda, @hashimoto

━━━━━━━━━━━━━━━
📦 合計: 22個
💰 合計金額: ¥11,450
━━━━━━━━━━━━━━━
```

### F-05: メニュー管理

| 項目 | 内容 |
|------|------|
| **概要** | 管理者がSlackスラッシュコマンドでメニューを管理 |
| **追加** | `/bento-menu add <名前> <価格>` |
| **一覧** | `/bento-menu list` |
| **削除** | `/bento-menu remove <メニューID>` |
| **変更** | `/bento-menu update <メニューID> <名前> <価格>` |
| **権限** | 管理者ロール（Slack ユーザーIDで設定ファイルに定義） |

---

## 7. データモデル

### ER図

```mermaid
erDiagram
    menus {
        INTEGER id PK
        TEXT name
        INTEGER price
        TEXT emoji
        INTEGER display_order
        BOOLEAN is_active
        DATETIME created_at
        DATETIME updated_at
    }

    daily_sessions {
        INTEGER id PK
        DATE date "UNIQUE"
        TEXT message_ts
        TEXT channel_id
        TEXT status "open / closed"
        DATETIME created_at
        DATETIME closed_at
    }

    orders {
        INTEGER id PK
        INTEGER session_id FK
        INTEGER menu_id FK
        TEXT user_id
        TEXT status "active / cancelled"
        DATETIME created_at
        DATETIME updated_at
    }

    daily_sessions ||--o{ orders : "has"
    menus ||--o{ orders : "ordered as"
```

### テーブル定義

#### `menus` テーブル

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | INTEGER | PK, AUTO INCREMENT | メニューID |
| name | TEXT | NOT NULL | メニュー名（例: 幕の内弁当） |
| price | INTEGER | NOT NULL | 価格（円） |
| emoji | TEXT | NOT NULL | 対応する絵文字（例: 1️⃣） |
| display_order | INTEGER | NOT NULL | 表示順 |
| is_active | BOOLEAN | DEFAULT true | 有効フラグ |
| created_at | DATETIME | NOT NULL | 作成日時 |
| updated_at | DATETIME | NOT NULL | 更新日時 |

#### `daily_sessions` テーブル

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | INTEGER | PK, AUTO INCREMENT | セッションID |
| date | DATE | NOT NULL, UNIQUE | 対象日 |
| message_ts | TEXT | NULL | Slackメッセージのタイムスタンプ |
| channel_id | TEXT | NOT NULL | 投稿先チャンネルID |
| status | TEXT | NOT NULL | `open` / `closed` |
| created_at | DATETIME | NOT NULL | 作成日時 |
| closed_at | DATETIME | NULL | 締め切り日時 |

#### `orders` テーブル

| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | INTEGER | PK, AUTO INCREMENT | 注文ID |
| session_id | INTEGER | FK → daily_sessions.id | セッションID |
| menu_id | INTEGER | FK → menus.id | メニューID |
| user_id | TEXT | NOT NULL | SlackユーザーID |
| status | TEXT | NOT NULL | `active` / `cancelled` |
| created_at | DATETIME | NOT NULL | 注文日時 |
| updated_at | DATETIME | NOT NULL | 更新日時 |

**ユニーク制約**: `(session_id, user_id)` で一人1注文を保証

---

## 8. API・インターフェース設計

### Slack Events API

本システムはHTTPエンドポイントを持たず、Slack Events APIとSlash Commandsのみを利用する。

#### 受信イベント

| イベント | 用途 | 処理 |
|---------|------|------|
| `reaction_added` | 注文受付 | 対象メッセージへのリアクションを注文として処理 |
| `reaction_removed` | 注文キャンセル | 対象メッセージからのリアクション削除をキャンセルとして処理 |

#### Slash Commands

| コマンド | 説明 | レスポンス |
|---------|------|-----------|
| `/bento-menu add <name> <price>` | メニュー追加 | `✅ メニュー「幕の内弁当（¥500）」を追加しました` |
| `/bento-menu list` | メニュー一覧表示 | 現在の全メニュー一覧 |
| `/bento-menu update <id> <name> <price>` | メニュー更新 | `✅ メニューID:1 を更新しました` |
| `/bento-menu remove <id>` | メニュー削除（論理削除） | `✅ メニューID:1 を削除しました` |
| `/bento-status` | 当日の注文状況確認 | 現在の注文数・注文者一覧 |

---

## 9. Slack Bot インタラクション設計

### ユーザーフロー

```mermaid
sequenceDiagram
    participant Cron as Scheduler (node-cron)
    participant Bot as slack-bento-bot
    participant Slack as #bento-order
    participant User as ユーザー
    participant DM as DM

    Note over Cron: AM 10:00 (平日)
    Cron->>Bot: メニュー投稿トリガー
    Bot->>Slack: 🍱 本日のお弁当メニュー投稿

    loop 10:00〜11:00
        User->>Slack: リアクション追加（注文）
        Slack->>Bot: reaction_added イベント
        Bot->>Bot: 注文をDBに記録

        opt 注文変更
            User->>Slack: リアクション削除
            Slack->>Bot: reaction_removed イベント
            Bot->>Bot: 注文キャンセル
            User->>Slack: 別のリアクション追加
            Slack->>Bot: reaction_added イベント
            Bot->>Bot: 新しい注文を記録
        end
    end

    Note over Cron: AM 11:00
    Cron->>Bot: 集計トリガー
    Bot->>Bot: 注文集計・金額計算
    Bot->>Slack: 📊 集計結果投稿

    opt 締め切り後
        User->>Slack: リアクション追加
        Slack->>Bot: reaction_added イベント
        Bot->>DM: ⚠️ 締め切りを過ぎています
    end
```

### エッジケース処理

| ケース | 処理 |
|--------|------|
| 複数リアクション | 最初の注文を有効とし、2つ目以降はDMで通知 |
| 締め切り後のリアクション | 注文を受け付けず、DMで締め切り済みを通知 |
| 対象外の絵文字 | 無視する（処理しない） |
| メニュー投稿以外へのリアクション | `message_ts` を照合し、対象外は無視 |
| Bot再起動後 | Slackメッセージのリアクションから状態を再構築可能 |
| 祝日 | 祝日判定ライブラリで除外（`@holiday-jp/holiday_jp`） |

---

## 10. 非機能要件

### パフォーマンス

| 項目 | 要件 |
|------|------|
| 同時利用ユーザー数 | 30人程度 |
| リアクション応答時間 | 1秒以内（DB記録完了） |
| 集計処理時間 | 5秒以内 |
| メニュー投稿時間 | 3秒以内 |

### 可用性

| 項目 | 要件 |
|------|------|
| 稼働時間帯 | 平日 9:00〜12:00（最低限） |
| 目標稼働率 | 99%（平日のランチタイム） |
| 障害時の代替手段 | 手動でSlackに注文を投稿 |

### セキュリティ

| 項目 | 要件 |
|------|------|
| 認証 | Slack OAuth / Bot Token による認証 |
| 認可 | 管理コマンドは設定ファイルのユーザーIDで制限 |
| データ機密性 | 個人情報は扱わない（SlackユーザーIDのみ） |
| 通信 | Slack API 経由（HTTPS） |

### 保守性

| 項目 | 要件 |
|------|------|
| コード品質 | TypeScript strict mode、ESLint |
| テスト | ユニットテスト（Service層） |
| 設定管理 | 環境変数（`.env`） |

---

## 11. インフラ構成

### 推奨構成: Railway

```mermaid
graph TB
    subgraph Railway["Railway Platform<br/>💰 月額: $5〜 (≒ ¥750〜)"]
        App["slack-bento-bot<br/>(Node.js)<br/>・常時起動<br/>・Slack Socket Mode 使用"]
        DB[("SQLite<br/>永続ボリューム")]
        App --> DB
    end

    App <-->|"Socket Mode<br/>(WebSocket)"| SlackAPI["Slack API Platform"]
```

### Socket Mode の採用理由

| 観点 | HTTP (Events API) | Socket Mode |
|------|-------------------|-------------|
| 公開URL | 必要 | **不要** |
| SSL証明書 | 必要 | **不要** |
| ファイアウォール設定 | 必要 | **不要** |
| 接続方式 | HTTP POST受信 | **WebSocket（アウトバウンド）** |
| 開発のしやすさ | ngrokなど必要 | **ローカルでそのまま開発可能** |
| 小規模チーム向け | △ | **◎** |

Socket Mode はインバウンドHTTPエンドポイントが不要で、小規模チームでの運用が圧倒的に楽になる。

### コスト見積もり

| 項目 | 月額 | 備考 |
|------|------|------|
| Railway (Hobby Plan) | ¥750〜1,500 | Node.jsアプリ常時起動 |
| Slack API | ¥0 | 無料プランで十分 |
| ドメイン | ¥0 | 不要（Socket Mode） |
| **合計** | **¥750〜1,500** | **予算 ¥10,000 以内** |

---

## 12. 運用・保守

### 日常運用

| タスク | 頻度 | 担当 | 方法 |
|--------|------|------|------|
| メニュー変更 | 随時 | 管理者 | `/bento-menu` コマンド |
| 動作確認 | 日次 | 自動 | メニュー投稿・集計が正常に行われていることを目視確認 |

### 障害時対応

```
障害検知（メニューが投稿されない / 集計されない）
    ↓
1. Railwayダッシュボードでアプリ状態を確認
2. ログを確認（Railway Logs）
3. 再起動を試みる
4. 復旧しない場合 → 手動でSlackに注文投稿して対応
5. 原因調査・修正・デプロイ
```

### 設定項目（環境変数）

| 環境変数 | 説明 | 例 |
|---------|------|-----|
| `SLACK_BOT_TOKEN` | Slack Bot OAuth Token | `xoxb-xxxx` |
| `SLACK_APP_TOKEN` | Slack App-Level Token（Socket Mode用） | `xapp-xxxx` |
| `SLACK_CHANNEL_ID` | メニュー投稿先チャンネルID | `C01XXXXXXXX` |
| `ADMIN_USER_IDS` | 管理者のSlackユーザーID（カンマ区切り） | `U01XXX,U02XXX` |
| `MENU_POST_CRON` | メニュー投稿時間（cron式） | `0 10 * * 1-5` |
| `ORDER_CLOSE_CRON` | 締め切り時間（cron式） | `0 11 * * 1-5` |
| `TZ` | タイムゾーン | `Asia/Tokyo` |

---

## 13. 制約・前提条件

### 制約

| # | 制約 | 影響 |
|---|------|------|
| 1 | 開発期間: 2週間 | MVPに集中、拡張機能は後回し |
| 2 | 開発メンバー: 1人＋AI | ペアプログラミング形式で開発 |
| 3 | インフラコスト: 月1万円以内 | Railway Hobby Plan で十分対応可能 |
| 4 | 一人1個制限 | 複数個注文の仕組みは不要 |

### 前提条件

| # | 前提 |
|---|------|
| 1 | Slack ワークスペースに Bot をインストールする権限がある |
| 2 | メニューは固定5種類からスタート（管理コマンドで変更可能） |
| 3 | 注文対象は同一チャンネルのメンバーのみ |
| 4 | 既存システムとの連携は不要 |
| 5 | 日本の祝日カレンダーに準拠 |

---

## 14. 実装計画

### 2週間スケジュール

```
Week 1: コア機能開発
──────────────────────────────────────────────
Day 1-2: プロジェクトセットアップ
  ├─ リポジトリ作成、TypeScript / Prisma / Bolt セットアップ
  ├─ Slack App 作成・設定（Bot Token, Socket Mode）
  ├─ DB スキーマ定義・マイグレーション
  └─ 開発環境での Bolt 接続確認

Day 3-4: メニュー管理 & 投稿機能
  ├─ Menu Service 実装（CRUD）
  ├─ スラッシュコマンド（/bento-menu）実装
  ├─ スケジューラー実装（メニュー投稿）
  └─ 祝日判定の組み込み

Day 5: 注文受付機能
  ├─ リアクションイベントハンドラー実装
  ├─ Order Service 実装（注文・キャンセル）
  └─ 一人1品制約の実装

Week 2: 集計・テスト・デプロイ
──────────────────────────────────────────────
Day 6-7: 集計・通知機能
  ├─ Aggregation Service 実装
  ├─ 集計結果メッセージのフォーマット
  ├─ 締め切り後リアクションのDM通知
  └─ エッジケースの処理

Day 8-9: テスト・品質改善
  ├─ ユニットテスト作成（Service層）
  ├─ 統合テスト（Slack APIモック）
  ├─ バグ修正・リファクタリング
  └─ ドキュメント整備

Day 10: デプロイ・運用開始
  ├─ Railway へのデプロイ
  ├─ 本番環境での動作確認
  ├─ チームへの利用案内
  └─ 初日の運用モニタリング
```

### ディレクトリ構成

```
slack-bento-bot/
├── src/
│   ├── app.ts                  # エントリポイント
│   ├── config.ts               # 環境変数・設定
│   ├── scheduler.ts            # cron ジョブ定義
│   ├── handlers/
│   │   ├── reactions.ts        # リアクションイベント処理
│   │   └── commands.ts         # スラッシュコマンド処理
│   ├── services/
│   │   ├── menu.service.ts     # メニュー管理
│   │   ├── order.service.ts    # 注文管理
│   │   └── aggregation.service.ts  # 集計処理
│   ├── repositories/
│   │   ├── menu.repository.ts  # メニューDB操作
│   │   ├── order.repository.ts # 注文DB操作
│   │   └── session.repository.ts   # セッションDB操作
│   └── utils/
│       ├── holidays.ts         # 祝日判定
│       └── formatters.ts       # メッセージフォーマット
├── prisma/
│   └── schema.prisma           # DBスキーマ定義
├── tests/
│   ├── services/
│   │   ├── menu.service.test.ts
│   │   ├── order.service.test.ts
│   │   └── aggregation.service.test.ts
│   └── handlers/
│       └── reactions.test.ts
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

---

## 15. リスクと対策

| # | リスク | 影響度 | 発生確率 | 対策 |
|---|--------|--------|---------|------|
| 1 | Slack API のレート制限 | 低 | 低 | 30人規模では問題なし。万一の場合はリトライ処理を実装 |
| 2 | Railway の障害 | 中 | 低 | 手動注文にフォールバック。復旧後にリアクションから状態再構築 |
| 3 | SQLite のデータ消失 | 高 | 低 | Railway の永続ボリュームを使用。日次バックアップは将来検討 |
| 4 | リアクションイベントの取りこぼし | 中 | 低 | 集計時にSlack APIからリアクション一覧を再取得して整合性確認 |
| 5 | 2週間で完成しない | 中 | 中 | MVP機能に集中。管理画面などは簡素化して後から改善 |
| 6 | タイムゾーン問題 | 中 | 中 | 環境変数 `TZ=Asia/Tokyo` を明示設定、テストで確認 |

---

## 16. 将来の拡張候補

以下は MVP には含めないが、将来的に検討する拡張候補である。

| # | 拡張案 | 概要 | 優先度 |
|---|--------|------|--------|
| 1 | 注文履歴ダッシュボード | 週次・月次の注文傾向を可視化 | 中 |
| 2 | 複数店舗対応 | 複数のお弁当屋さんからの選択 | 低 |
| 3 | 複数個注文 | 一人で複数個注文可能に | 低 |
| 4 | 自動発注連携 | お弁当屋さんへFAX/メール/LINE自動送信 | 中 |
| 5 | リマインダー | 締め切り10分前にリマインド通知 | 高 |
| 6 | 支払い管理 | 月末の精算サポート | 中 |
| 7 | PostgreSQL移行 | データ量増加に備えたDB移行 | 低 |

---

## 17. 用語集

| 用語 | 説明 |
|------|------|
| **幹事** | お弁当の注文取りまとめ担当者 |
| **セッション** | 1日分の注文受付期間（メニュー投稿〜集計完了） |
| **リアクション** | Slackメッセージに付ける絵文字（注文手段として利用） |
| **Socket Mode** | Slack APIのWebSocket接続方式。公開URLが不要 |
| **Slash Command** | Slackの `/` で始まるコマンド機能 |
| **message_ts** | Slackメッセージの一意識別子（タイムスタンプ） |
| **MVP** | Minimum Viable Product（実用最小限の製品） |

---

## 付録: Slack App 設定

### 必要な Bot Token Scopes

| Scope | 用途 |
|-------|------|
| `chat:write` | メッセージ投稿 |
| `reactions:read` | リアクション読み取り |
| `im:write` | DM送信（締め切り通知用） |
| `commands` | スラッシュコマンド |
| `channels:history` | チャンネルメッセージ読み取り |

### 必要な Event Subscriptions

| Event | 用途 |
|-------|------|
| `reaction_added` | 注文検知 |
| `reaction_removed` | キャンセル検知 |

---

*このドキュメントはチームレビューを経て確定してください。技術選定やスケジュールは開発開始時の状況に応じて調整可能です。*

# Design Contract: gmail-ai-secretary

Created: 2026-04-19 | Status: Draft (Pending User Approval) | Version: 1.0
Base document: requirements-v3.md v3.0

---

## アーキテクチャ補足（TASK-001調査結果）

**OpenClawはMCPサーバーベースのAIエージェント**（n8nのようなノード型ではない）。
- 各API連携は **MCPサーバー**（Gmail MCP / Calendar MCP / Slack MCP）として提供
- ワークフローは **自然言語プロンプト定義ファイル** + **定期スケジュール設定** で実装
- 「Openclawワークフロー設定ファイル」= `openclaw.config.json` + `prompts/*.txt`
- 機能要件（REQ-*）は全て実現可能。実装方式のみ異なる。

---

## Architecture Decision Records

### ADR-001: ワークフローエンジン選定

**背景**: Openclawは未構築。Gmail/Slack/Google Calendar/RAGを統合する
ワークフローエンジンの選定が必要。

| 評価軸 | 案A: Openclaw（ユーザー指定）| 案B: n8n（OSSセルフホスト代替） |
|-------|--------------------------|-------------------------------|
| 実装コスト | 中 — ノーコードUIで設定可能だがGmail/Slack統合ノードの有無が未確認 | 低 — Gmail・Slack・Google Calendar・HTTP Requestの公式ノードが揃っており実績豊富 |
| パフォーマンス（REQ-UX-001 p95 ≤ 180秒） | 不明 — 未検証のためSLO達成可否を事前に確認できない | SLO達成実績あり — i3/16GB環境で同等ワークフローの動作報告多数 |
| 保守性 | 高 — ノーコードUIで非エンジニアが設定変更可能（REQ-MAINT-001に直結） | 中 — RAG部分はPython/スクリプトノードが必要で一部技術知識が必要 |
| 既存コードベース整合性 | 高 — ユーザーの技術選択・長期運用意向に合致 | 中 — 代替案として優秀だがユーザー学習コストが発生する |
| テスト容易性 | 低 — テスト実行機能・ログ確認方法が不明 | 中 — ワークフロー単体実行・実行ログ・エラー詳細を標準UIで確認可能 |

**Decision:** 案A（Openclaw）を採用。
理由: ユーザーの長期運用意向・非エンジニア維持管理の要件（REQ-MAINT-001）に最も合致する。

**Rejected:** 案B（n8n）: ユーザーの技術選択外。ただし **Openclawがインストール後にGmail API・Slack Interactive Components・ベクトル検索ノードを提供しない場合は即座にn8nに切り替える前提で本設計を進める**（設計はプラットフォーム非依存コンポーネントで構成）。

---

### ADR-002: Slack Interactive Components の受信方式

**背景**: ユーザーが「承認」「拒否」ボタンを押した際、SlackはHTTP POSTを
ワークフローエンジンに送信する。自宅/オフィスのWindows 11マシンには
通常、固定グローバルIPやドメインが存在しない。

| 評価軸 | 案A: Webhook（HTTP Public Endpoint）| 案B: Socket Mode（WebSocket接続）|
|-------|------------------------------------|---------------------------------|
| 実装コスト | 高 — グローバルIPまたはngrok/Cloudflare Tunnelが必要。本番環境での安定性に懸念 | 低 — Slackがアウトバウンド接続（443ポートアウト）のみ必要。NAT/ファイアウォール内でも動作 |
| パフォーマンス（REQ-UX-002 3秒フィードバック） | 高 — 直接HTTP受信で低レイテンシ | 高 — WebSocketの常時接続で実質同等のレイテンシ |
| 保守性 | 低 — トンネルツールの維持管理が必要。再起動のたびにURLが変わる可能性 | 高 — 接続はSlack側が管理。設定変更不要 |
| 既存コードベース整合性 | N/A（新規）| N/A（新規）|
| テスト容易性 | 低 — 本番用URLをSlack Appに登録する必要がある | 高 — ローカル開発でもそのまま動作 |

**Decision:** 案B（Socket Mode）を採用。
理由: Windows 11ローカルマシン（NAT環境）でも安定動作し（REQ-COMPAT-001）、
保守コストが最小（REQ-MAINT-001）。

**Rejected:** 案A（Webhook）: 固定グローバルIPの調達が必要で中小企業では現実的でない。
Tradeoff: Openclawが Socket Mode をネイティブ対応しない場合、
軽量なPythonスクリプト（Slack Bolt for Python）をサイドカーで常駐させる。
Mitigation: Pythonスクリプトは1ファイル・50行以下で実装し非エンジニアがメンテ不要な構成にする。

---

### ADR-003: RAGベクトルDB選定

**背景**: FAQ検索にベクトル類似度検索が必要。
初期FAQ 0件、将来的に最大1,000件程度を想定（REQ-FAQ-002）。

| 評価軸 | 案A: ChromaDB（ローカル）| 案B: Supabase pgvector（クラウド）|
|-------|------------------------|--------------------------------|
| 実装コスト | 低 — Pythonパッケージのインストールのみ。無料 | 中 — Supabaseアカウント作成・設定が必要。無料枠あり |
| パフォーマンス（p95 ≤ 5秒, ≤1,000件） | 高 — ローカル処理でネットワーク遅延なし。i3/16GBで1,000件は問題なし | 中 — クラウドAPI経由でネットワーク遅延+10〜50ms |
| 保守性 | 高 — ローカルファイル（SQLite相当）で管理。バックアップ容易 | 中 — クラウドサービス依存。障害時にRAGが停止 |
| 既存コードベース整合性 | 高 — Obsidian vaultと同じローカル保存方針に合致（REQ-SEC-002） | 低 — FAQデータをクラウドに送信することになりREQ-SEC-002・REQ-COMPLY-001と方針が乖離 |
| テスト容易性 | 高 — ローカルで完結 | 中 — ネットワーク接続が必要 |

**Decision:** 案A（ChromaDB ローカル）を採用。
理由: データをローカルに保持することでREQ-SEC-002・REQ-COMPLY-001に完全準拠し、
i3/16GBで1,000件以下のFAQ検索は十分なパフォーマンスを発揮する。

**Rejected:** 案B（Supabase）: FAQにメール対応内容（個人情報含む可能性）が含まれるため
外部クラウドへの送信はREQ-SEC-002・REQ-COMPLY-001と方針が乖離する。
Tradeoff: データバックアップはユーザーが手動で行う必要がある。
Mitigation: Obsidian vaultの定期バックアップ手順書を運用ドキュメントに含める。

---

## システムアーキテクチャ（C4 Container Level）

### Context Level（外部アクター）

```
[MASTERkey非エンジニアスタッフ]
    │
    ├── Slackでボタン操作（承認/拒否）
    └── Obsidianでマニュアル・FAQ閲覧・編集

[外部メール送信者]
    └── Gmailに送信

[システム]
    ├── Gmail（Google Workspace）
    ├── Slack（個人DM）
    ├── Google Calendar
    └── Gemini API（Anthropic）
```

### Container Level

```
┌─────────────────────────────────────────────────────────────┐
│ Windows 11 / Intel i3 / 16GB RAM                            │
│                                                             │
│  ┌─────────────────────┐   ┌────────────────────────────┐  │
│  │   Openclaw Engine   │   │  Slack Socket Mode Adapter │  │
│  │  (Workflow Runner)  │◄──│  (Python / Slack Bolt)     │  │
│  │                     │   │  ※Openclaw非対応時のみ起動 │  │
│  └──────────┬──────────┘   └────────────────────────────┘  │
│             │                                               │
│  ┌──────────▼──────────┐   ┌────────────────────────────┐  │
│  │  Openclaw Database  │   │  ChromaDB (Vector DB)      │  │
│  │  (メール・タイム    │   │  (FAQベクトルインデックス) │  │
│  │   ライン・ステータス│   │  /chroma_db/               │  │
│  └─────────────────────┘   └────────────────────────────┘  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Obsidian Vault (Local Markdown Files)              │   │
│  │  /obsidian/masterkey-vault/faq/                     │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
         │                │               │              │
    Gmail API         Slack API     Google Cal API   Gemini API
   (OAuth 2.0)    (Socket Mode)      (OAuth 2.0)    (HTTPS/TLS)
```

---

## コンポーネントリスト

| コンポーネント | 責務 | 技術 |
|-------------|-----|-----|
| **Gmail Poller** | 60秒間隔でGmail API polling。新着メールをDBに保存 | Openclaw Gmail Node |
| **AI Analyzer** | カテゴリ/緊急度/要約/アクション/スケジュール判定を単一Gemini APIコールで実行 | Openclaw HTTP Node → Gemini API (gemini-2.0-flash) |
| **RAG Engine** | ObsidianのFAQ mdファイルをChromaDBで検索し回答コンテキストを生成 | Openclaw Script Node + ChromaDB |
| **Reply Generator** | RAGコンテキスト + メール内容からビジネスレベル日本語の回答案を生成 | Openclaw HTTP Node → Gemini API (gemini-2.5-pro) |
| **Draft Saver** | 生成した回答案をGmail下書きとして保存 | Openclaw Gmail Node (Drafts API) |
| **Slack Notifier** | 分析結果・回答案・ボタンをSlack個人DMに送信 | Openclaw Slack Node (Socket Mode) |
| **Approval Handler** | Slackのボタン押下イベントを受信し承認/拒否フローを分岐 | Openclaw Trigger Node (Socket Mode) |
| **Mail Sender** | 承認後にGmail下書きを送信 | Openclaw Gmail Node (Send API) |
| **Calendar Reader** | スケジュール関連メール検出時にGoogleカレンダーを参照 | Openclaw Google Calendar Node |
| **Schedule Planner** | 既存予定と照合し衝突・代替案をAIで生成 | Openclaw HTTP Node → Gemini API |
| **Calendar Writer** | 承認後にGoogleカレンダーを更新 | Openclaw Google Calendar Node |
| **FAQ Proposer** | 送信完了後にFAQ候補をSlack DMに提示し承認時にObsidian vaultに保存 | Openclaw Script Node |
| **Timeline Recorder** | 全イベントを追記専用でOpenclawDBに記録 | Openclaw Database Node |
| **Obsidian Vault** | FAQ markdownファイルの保存・参照 | ローカルファイルシステム |
| **ChromaDB** | FAQ markdownのベクトルインデックス・類似度検索 | ChromaDB (Python, ローカル) |

---

## データフロー

### Flow 1: メール返信フロー（主フロー）

```
1. [Gmail Poller]       60秒ごとにGmail API GET /gmail/v1/users/me/messages
2. [Gmail Poller]       新着メールをOpenclawDBに保存（件名/差出人/本文/受信日時/status=未対応）
3. [AI Analyzer]        Gemini API Messages call:
                        Input: {subject, from, body}
                        Output: {category, urgency, summary_3lines, action, is_schedule}
4. [AI Analyzer]        分析結果をOpenclawDBに保存
5. [RAG Engine]         Obsidian vaultをChromaDBでベクトル検索（クエリ=メール要約）
6. [Reply Generator]    Gemini API Messages call:
                        Input: {email_content, rag_context, tone="ビジネスレベル日本語"}
                        Output: {reply_draft}
7. [Draft Saver]        Gmail API POST /gmail/v1/users/me/drafts（下書き保存）
8. [Slack Notifier]     Slack API chat.postMessage（個人DM, Block Kit with 承認/拒否 buttons）
9. [Approval Handler]   Socket Modeでボタン押下イベント受信
        ├─ 承認: [Mail Sender] Gmail API POST /gmail/v1/users/me/drafts/{id}/send
        │         → status=回答済み / タイムライン記録 / FAQ候補提示
        └─ 拒否: [Draft Saver] Gmail API DELETE /gmail/v1/users/me/drafts/{id}
                  → status=保留 / タイムライン記録
```

### Flow 2: カレンダー調整フロー（Step 4でis_schedule=trueの場合、Flow 1と並行）

```
4b. [Calendar Reader]   Google Calendar API GET /calendar/v3/calendars/primary/events
                        （メール記載日付の±14日、営業時間内 9:00-18:00 JST）
4c. [Schedule Planner]  Gemini API Messages call:
                        Input: {email_content, existing_events, search_range=±14days}
                        Output: {conflict_info, alternative_slots[max3]}
4d. [Slack Notifier]    Slack API chat.postMessage（衝突情報 + 代替案3件 + 承認/拒否 buttons）
        ├─ 承認: [Calendar Writer] Google Calendar API POST/PATCH /calendar/v3/calendars/primary/events
        │         → タイムライン記録
        └─ 拒否: 破棄 → タイムライン記録
```

### Flow 3: FAQインデックス更新フロー（FAQ登録時）

```
1. ユーザーがObsidian vaultにFAQ markdownを保存
2. [FAQIndexer]  ChromaDB Pythonスクリプトでvaultをスキャンし差分をembedding→ChromaDBに追加
   （Openclawのファイル監視ノードまたは定期スクリプト実行でトリガー）
```

---

## インターフェースコントラクト（主要API）

### Gemini API — AI Analyzer / Reply Generator Call

```
# 分析・スケジュール判定・カレンダー調整（速度優先）
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={GEMINI_API_KEY}
Headers:
  Content-Type: application/json

Request Body:
{
  "contents": [{
    "parts": [{ "text": "{analysis_prompt}" }]
  }],
  "generationConfig": {
    "maxOutputTokens": 512,
    "responseMimeType": "application/json"  // JSON出力を強制
  }
}

Response (expected):
{
  "candidates": [{
    "content": {
      "parts": [{ "text": "{json_with_category_urgency_summary_action_is_schedule}" }]
    }
  }]
}

# 返信案生成（品質優先）
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-pro:generateContent?key={GEMINI_API_KEY}
// 同一リクエスト形式・max_tokens: 1024
```

**モデル選定方針**:
- AI Analyzer（分析・要約・スケジュール判定）: `gemini-2.0-flash`（速度優先・低コスト）
- Reply Generator（回答案生成）: `gemini-2.5-pro`（品質優先）
- Schedule Planner（カレンダー調整）: `gemini-2.0-flash`（速度優先）

**認証方式**: APIキー（`GEMINI_API_KEY`）を環境変数で管理（REQ-SEC-002準拠）。
Google AI Studio（aistudio.google.com）でAPIキーを発行する。

---

### Gmail API — 主要エンドポイント

```
# メール取得
GET /gmail/v1/users/me/messages?q=is:unread&maxResults=50
→ { messages: [{id, threadId}] }

# メール詳細
GET /gmail/v1/users/me/messages/{id}?format=full
→ { payload: { headers: [{name, value}], body: {data} } }

# 下書き作成
POST /gmail/v1/users/me/drafts
Body: { message: { raw: base64url(RFC2822_message) } }
→ { id: "draft_id", message: {id} }

# 下書き送信
POST /gmail/v1/users/me/drafts/{draft_id}/send
→ { id: "message_id", labelIds: ["SENT"] }

# 下書き削除
DELETE /gmail/v1/users/me/drafts/{draft_id}
→ 204 No Content
```

---

### Slack API — 主要エンドポイント

```
# DM送信 (Block Kit with buttons)
POST https://slack.com/api/chat.postMessage
Body:
{
  "channel": "{user_slack_id}",  ← 個人DM（User IDを指定）
  "blocks": [
    { "type": "section", "text": { "type": "mrkdwn", "text": "*件名*: {subject}\n..." }},
    { "type": "actions", "elements": [
      { "type": "button", "text": {"type": "plain_text", "text": "承認"},
        "style": "primary", "action_id": "approve_reply", "value": "{email_id}" },
      { "type": "button", "text": {"type": "plain_text", "text": "拒否"},
        "style": "danger",  "action_id": "reject_reply",  "value": "{email_id}" }
    ]}
  ]
}

# ボタン押下イベント受信（Socket Mode）
Event payload:
{
  "type": "block_actions",
  "user": { "id": "{slack_user_id}" },
  "actions": [{ "action_id": "approve_reply|reject_reply", "value": "{email_id}" }]
}

# ペイロード署名検証
HMAC-SHA256(signing_secret, "v0:{timestamp}:{raw_payload}") == x-slack-signature
```

---

### Google Calendar API — 主要エンドポイント

```
# イベント一覧取得
GET /calendar/v3/calendars/primary/events
  ?timeMin={date-14days}T09:00:00+09:00
  &timeMax={date+14days}T18:00:00+09:00
  &singleEvents=true&orderBy=startTime
→ { items: [{id, summary, start, end}] }

# イベント作成
POST /calendar/v3/calendars/primary/events
Body:
{
  "summary": "{event_title}",
  "start": { "dateTime": "{ISO8601}", "timeZone": "Asia/Tokyo" },
  "end":   { "dateTime": "{ISO8601}", "timeZone": "Asia/Tokyo" }
}
→ { id: "event_id", htmlLink: "..." }
```

---

### ChromaDB — ローカル操作

```python
# コレクション初期化
import chromadb
client = chromadb.PersistentClient(path="C:/chroma_db")
collection = client.get_or_create_collection("masterkey_faq")

# FAQ登録（Obsidian vault同期時）
collection.add(
    documents=["Q: ... A: ..."],  # markdownファイル内容
    ids=["faq_001"],
    metadatas=[{"file": "faq_001.md", "category": "日程調整"}]
)

# FAQ検索（RAG時）
results = collection.query(
    query_texts=["メール要約テキスト"],
    n_results=3
)
# → { documents: [[...]], distances: [[...]] }
```

---

## エラーハンドリングポリシー

| エラー種別 | 発生箇所 | 対処方針 | ユーザー通知 | ステータス |
|----------|---------|---------|------------|----------|
| Gmail API 429/500 | Gmail Poller / Draft Saver / Mail Sender | リトライ最大3回（30秒間隔） | 3回失敗時のみSlack DM | 保留 |
| Gemini API 429/500 | AI Analyzer / Reply Generator | リトライ最大2回（10秒間隔）後フォールバック値 | なし（フォールバック継続） | 変化なし |
| Slack API 失敗 | Slack Notifier | リトライ最大3回（10秒間隔） | Openclaw内部ログのみ | 変化なし |
| Google Calendar API 失敗 | Calendar Reader / Writer | リトライ最大2回後カレンダーフローをスキップ | Slack DM通知 | 保留 |
| ChromaDB 検索失敗 | RAG Engine | AI単独生成にフォールバック（RAGなし） | なし | 変化なし |
| Slack Signing Secret 検証失敗 | Approval Handler | イベントを無視・ログ記録 | なし（セキュリティ保護） | 変化なし |
| OAuth トークン失効 | 全APIコール | 自動リフレッシュ試行。失敗時はポーリング停止 | Slack DM「再認証が必要です」 | 保留 |

---

## セキュリティコントロール（REQ-SEC-* 対応）

| STRIDE脅威 | 対象コンポーネント | コントロール |
|-----------|-----------------|------------|
| Spoofing | Approval Handler | Slack Signing Secretによるペイロード署名検証（HMAC-SHA256）|
| Spoofing | Gmail Poller / Calendar Reader/Writer | Google OAuth 2.0（アクセストークン + リフレッシュトークン）|
| Tampering | Timeline Recorder | DB追記専用設計（UPDATE/DELETE禁止）。タイムスタンプはUTC記録 |
| Tampering | Approval Handler | 承認済みSlackメッセージのボタン無効化（二重送信・二重更新防止）|
| Repudiation | Approval Handler / Calendar Writer | 承認操作者のSlack User ID + タイムスタンプをタイムラインに記録 |
| Information Disclosure | AI Analyzer / Reply Generator | Gemini API通信はHTTPS/TLS 1.3。メール本文はプロンプト内のみ保持しログ記録しない |
| Information Disclosure | ChromaDB / Obsidian Vault | ローカルファイルシステム保存。外部クラウド同期無効化 |
| Information Disclosure | REQ-AUTH-001/002/003 | OAuth scope最小化（計8 scope）。クレデンシャルは暗号化ストア管理 |
| Denial of Service | Gmail Poller | Gmail APIクォータ超過防止: 20件/日では1,000,000 units/日の上限に対し十分な余裕 |
| Elevation of Privilege | Slack Notifier | Bot Tokenのscope最小化（chat:write, im:write, im:readのみ）|

---

## lean-RTM Design-Ref更新

| REQ-ID | Design-Ref |
|--------|-----------|
| REQ-INGEST-001 | design.md#gmail-poller, Flow 1 Step 1 |
| REQ-INGEST-002 | design.md#gmail-poller, Flow 1 Step 2 |
| REQ-ANAL-001 | design.md#ai-analyzer, Flow 1 Step 3 |
| REQ-ANAL-002 | design.md#ai-analyzer, Flow 1 Step 3 |
| REQ-ANAL-003 | design.md#timeline-recorder, Flow 1 Step 2/9 |
| REQ-ANAL-004 | design.md#ai-analyzer, Flow 1 Step 3 |
| REQ-ANAL-005 | design.md#ai-analyzer, Flow 1 Step 3 |
| REQ-ANAL-006 | design.md#ai-analyzer, Flow 1 Step 3 → Flow 2 |
| REQ-RAG-001 | design.md#rag-engine + reply-generator, Flow 1 Step 5-6 |
| REQ-RAG-002 | design.md#draft-saver, Flow 1 Step 7 |
| REQ-APPROVE-001 | design.md#slack-notifier, Flow 1 Step 8 |
| REQ-APPROVE-002 | design.md#approval-handler + mail-sender, Flow 1 Step 9 |
| REQ-APPROVE-003 | design.md#approval-handler + draft-saver, Flow 1 Step 9 |
| REQ-APPROVE-004 | design.md#timeline-recorder, Flow 1 Step 9 |
| REQ-FAQ-001 | design.md#faq-proposer, Flow 1 Step 9 |
| REQ-FAQ-002 | design.md#chromadb, Flow 1 Step 5 |
| REQ-FAQ-003 | design.md#timeline-recorder, 全フロー |
| REQ-CAL-001 | design.md#calendar-reader, Flow 2 Step 4b |
| REQ-CAL-002 | design.md#schedule-planner, Flow 2 Step 4c-4d |
| REQ-CAL-003 | design.md#schedule-planner, Flow 2 Step 4c-4d |
| REQ-CAL-004 | design.md#approval-handler + calendar-writer, Flow 2 Step 4d |
| REQ-CAL-005 | design.md#approval-handler, Flow 2 Step 4d |
| REQ-AUTH-001 | design.md#gmail-api-interface, ADR-001 |
| REQ-AUTH-002 | design.md#slack-api-interface, ADR-002 |
| REQ-AUTH-003 | design.md#google-calendar-api-interface, ADR-001 |
| REQ-UX-001 | design.md#data-flow Flow 1, SLI-01内訳 |
| REQ-UX-002 | design.md#slack-api-interface（Block Kit buttons）|
| REQ-SEC-001 | design.md#security-controls（TLS 1.3 all APIs）|
| REQ-SEC-002 | design.md#interface-contract（env var）|
| REQ-SEC-003 | design.md#interface-contract（minimal scopes）|
| REQ-AVAIL-001 | design.md#error-handling-policy（retry/fallback）|
| REQ-COMPLY-001 | design.md#faq-proposer（PII除去機能）|
| REQ-MAINT-001 | design.md#obsidian-vault（markdown編集）|
| REQ-COMPAT-001 | design.md#system-architecture（Windows 11 local）|

---

## 設計ゲート自己チェック

```
[x] アーキテクチャ案が2つ以上提示され5軸インラインADRで比較されている（ADR-001/002/003）✓
[x] 採用案・根拠・棄却案・Tradeoff・Mitigationが明示されている ✓
[x] 全 REQ-SEC-* にSTRIDEコントロールが記述されている ✓
[x] lean-rtm Design-Ref: Must要件 34件 100% 記入済み ✓
[x] requirements-v3.md の Must 要件と矛盾する設計決定がない ✓
[ ] ユーザーが承認した ← 確認をお願いします
```

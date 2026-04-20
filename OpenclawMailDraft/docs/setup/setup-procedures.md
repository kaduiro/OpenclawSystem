# Gmail AI Secretary — セットアップ手順書

Created: 2026-04-20 | Version: 1.0
Base documents: tasks.md v1.0, design.md v1.0

---

## 前提

- TASK-001（Openclaw環境構築）完了済み
- WSL2 / Ubuntu が起動でき `cd /mnt/c/Users/akkun/kaduiro/Openclaw` で作業できる
- `openclaw` CLI がインストール済み
- ブラウザで `http://localhost:18789/openclaw` にアクセスできる

---

## TASK-002: Google Cloud Console 設定

**目的**: Gmail API / Google Calendar API の OAuth 2.0 クライアント ID を取得する

### 手順

1. [Google Cloud Console](https://console.cloud.google.com/) にアクセスし、MASTERkey Google Workspace アカウントでログイン
2. 新規プロジェクトを作成（例: `masterkey-ai-secretary`）または既存プロジェクトを選択
3. **APIを有効化**（この2つのみ）
   - 左メニュー「APIとサービス」→「ライブラリ」
   - `Gmail API` → 「有効にする」
   - `Google Calendar API` → 「有効にする」
4. **OAuth 同意画面の設定**
   - 「APIとサービス」→「OAuth 同意画面」
   - User Type: **内部**（Google Workspace 組織内のみ）
   - アプリ名: `MASTERkey AI Secretary`
   - スコープを追加（以下5つのみ）:
     - `https://www.googleapis.com/auth/gmail.readonly`
     - `https://www.googleapis.com/auth/gmail.compose`
     - `https://www.googleapis.com/auth/gmail.send`
     - `https://www.googleapis.com/auth/calendar.readonly`
     - `https://www.googleapis.com/auth/calendar.events`
5. **OAuth 2.0 クライアント ID を作成**
   - 「認証情報」→「認証情報を作成」→「OAuth クライアント ID」
   - アプリケーションの種類: **デスクトップアプリ**
   - 名前: `ai-secretary-desktop`
   - 「作成」後、「JSONをダウンロード」
6. **ファイル配置**
   ```
   # ダウンロードしたJSONをリネームして配置
   cp ~/Downloads/client_secret_*.json \
     /mnt/c/Users/akkun/kaduiro/OpenclawMailDraft/config/google_oauth_credentials.json
   ```
7. **.env に追記**（`/mnt/c/Users/akkun/kaduiro/Openclaw/.env`）
   ```
   GOOGLE_CLIENT_ID=（credentials.json の client_id）
   GOOGLE_CLIENT_SECRET=（credentials.json の client_secret）
   ```

### 完了確認

- [ ] `credentials.json` がローカルに保存されている
- [ ] `git status` で `credentials.json` が表示されない（`.gitignore` 対象確認）
- [ ] 有効化 API が Gmail API と Google Calendar API の2つのみ
- [ ] OAuth scope が上記5つのみ

---

## TASK-003: Slack App 作成・Socket Mode 設定

**目的**: Slack ボタン承認を受け取るための App を作成する

### 手順

1. [api.slack.com/apps](https://api.slack.com/apps) にアクセスし「Create New App」→「From scratch」
   - App Name: `MASTERkey AI Secretary`
   - Workspace: MASTERkey
2. **Socket Mode を有効化**
   - 左メニュー「Socket Mode」→ Enable Socket Mode: **ON**
   - App-Level Token を生成:
     - Token Name: `ai-secretary-socket`
     - Scope: `connections:write` のみ追加
     - 「Generate」→ `xapp-...` トークンをコピー
3. **Bot Token Scopes を設定**
   - 「OAuth & Permissions」→「Scopes」→「Bot Token Scopes」
   - 以下3つのみ追加:
     - `chat:write`
     - `im:write`
     - `im:read`
4. **Interactivity を有効化**
   - 「Interactivity & Shortcuts」→ Interactivity: **ON**
   - Request URL は Socket Mode のため空欄でよい
5. **アプリをワークスペースにインストール**
   - 「OAuth & Permissions」→「Install to Workspace」→「許可する」
   - `xoxb-...` の Bot User OAuth Token をコピー
6. **Signing Secret を取得**
   - 「Basic Information」→「App Credentials」→「Signing Secret」の「Show」
7. **自分の Slack User ID を取得**
   - Slack デスクトップアプリで自分のプロフィールを右クリック→「メンバーIDをコピー」
   - または `https://slack.com/api/auth.test?token=xoxb-...` で確認
8. **.env に追記**
   ```
   SLACK_BOT_TOKEN=xoxb-（Bot User OAuth Token）
   SLACK_APP_TOKEN=xapp-（App-Level Token）
   SLACK_SIGNING_SECRET=（Signing Secret）
   SLACK_USER_ID=U（自分の Slack User ID）
   ```

### 完了確認

- [ ] Socket Mode が有効化されている
- [ ] Bot Token Scope が `chat:write`, `im:write`, `im:read` の3つのみ
- [ ] App Token Scope が `connections:write` のみ
- [ ] .env に全4変数が記録され `.gitignore` 対象

---

## TASK-004: Gemini API キー取得

**目的**: AI 分析・返信生成に使う Gemini API キーを発行する

### 手順

1. [Google AI Studio](https://aistudio.google.com/) にアクセス（個人 Google アカウントで可）
2. 「Get API key」→「Create API key in new project」
3. 発行された `AIza...` キーをコピー
4. **.env に追記**
   ```
   GEMINI_API_KEY=AIza（取得したキー）
   ```
5. **動作確認**
   ```bash
   curl -s \
     "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${GEMINI_API_KEY}" \
     -H "Content-Type: application/json" \
     -d '{"contents":[{"parts":[{"text":"Hello"}]}]}' \
     | grep '"text"'
   ```

### 完了確認

- [ ] レスポンスに `"text"` フィールドが含まれる
- [ ] .env の `GEMINI_API_KEY` にハードコードなし

---

## TASK-005: ChromaDB 環境構築

**目的**: FAQ ベクトル検索用のローカル DB を初期化する

### 手順

1. **Python バージョン確認**
   ```bash
   python3 --version  # 3.10 以上を確認
   ```
2. **依存パッケージインストール**
   ```bash
   pip install chromadb sentence-transformers
   ```
   > `sentence-transformers` は初回に ~500MB のモデルをダウンロードします（時間がかかる）
3. **初期化スクリプト作成**  
   `/mnt/c/Users/akkun/kaduiro/OpenclawMailDraft/scripts/chroma_setup.py`:
   ```python
   import chromadb

   client = chromadb.PersistentClient(path="C:/chroma_db")
   collection = client.get_or_create_collection("masterkey_faq")

   # テスト: ドキュメント追加と検索
   collection.add(
       documents=["Q: テスト A: 正常動作確認用エントリ"],
       ids=["test_001"],
       metadatas=[{"category": "テスト"}]
   )
   results = collection.query(query_texts=["テスト"], n_results=1)
   print("ChromaDB 初期化成功:", results["documents"])

   # テストデータを削除
   collection.delete(ids=["test_001"])
   print("テストデータ削除完了")
   ```
4. **実行**
   ```bash
   cd /mnt/c/Users/akkun/kaduiro/OpenclawMailDraft
   python3 scripts/chroma_setup.py
   ```

### 完了確認

- [ ] `C:/chroma_db/` ディレクトリが作成されている
- [ ] スクリプト実行後「ChromaDB 初期化成功」が出力される
- [ ] `masterkey_faq` コレクションが存在する

---

## TASK-006: Obsidian Vault 構造設定

**目的**: FAQ markdown の保存先を作成し記述ルールを定義する

### 手順

1. **Obsidian がインストールされていない場合**
   - [obsidian.md](https://obsidian.md/) からインストール
2. **Vault を作成**
   - Obsidian 起動 →「フォルダとして開く」→ `C:\obsidian\masterkey-vault` を指定（新規作成）
3. **FAQ ディレクトリを作成**
   ```
   C:\obsidian\masterkey-vault\faq\
   ```
4. **README.md を作成**（`faq/README.md`）:
   ```markdown
   # FAQ 記述フォーマット

   各 FAQ ファイルは以下の形式で記述する。

   ```
   Q: （問い合わせの要約）
   A: （回答内容）
   カテゴリ: 日程調整・スケジュール | 採用・求人 | 派遣スタッフ対応 | 請求・費用 | その他
   登録日: YYYY-MM-DD
   ```

   ファイル名: `YYYY-MM-DD-HHmmss.md`（AI が自動生成する）
   ```
5. **Obsidian Sync が無効なことを確認**
   - 設定 →「コアプラグイン」→ Sync が **オフ** であることを確認
   - サードパーティプラグインの自動同期も無効化する

### 完了確認

- [ ] `C:/obsidian/masterkey-vault/faq/` が作成されている
- [ ] `README.md` に FAQ フォーマットが定義されている
- [ ] Obsidian Sync が無効化されている

---

## TASK-007: Gmail ポーリングワークフロー

**目的**: 60秒ごとに未読メールを取得し Openclaw DB に保存する

### openclaw.json5 への追記

`config/openclaw.json5` の `env` セクションに以下を追加:
```json5
GOOGLE_CLIENT_ID: "${GOOGLE_CLIENT_ID}",
GOOGLE_CLIENT_SECRET: "${GOOGLE_CLIENT_SECRET}",
SLACK_BOT_TOKEN: "${SLACK_BOT_TOKEN}",
SLACK_APP_TOKEN: "${SLACK_APP_TOKEN}",
SLACK_SIGNING_SECRET: "${SLACK_SIGNING_SECRET}",
SLACK_USER_ID: "${SLACK_USER_ID}",
```

`agents.list` に以下を追加:
```json5
{
  id: "gmail-ai-secretary",
  name: "Gmail AI Secretary (MASTERkey)",
  workspace: "${OPENCLAW_WORKSPACE_DIR}",
  model: {
    primary: "google/gemini-2.5-flash",
    fallbacks: ["google/gemini-2.5-pro"],
  },
  timeoutSeconds: 180,
  thinkingDefault: "low",
  tools: { elevated: { enabled: false } },
},
```

### スキル作成

`workspace/skills/gmail-poller/SKILL.md` を作成:
```markdown
# gmail-poller

Gmail の未読メールを取得し Openclaw DB に保存するスキル。

## Workflow

1. Gmail API で未読メールを最大50件取得する（q=is:unread）
2. 各メールの件名・差出人・本文・受信日時を取得する
3. 取得結果を workspace/outputs/mail-inbox/ に YYYY-MM-DD-{message_id}.json として保存する
4. ステータスを「未対応」に設定する
5. 取得失敗時は最大3回（30秒間隔）リトライし、失敗をログに記録する
6. 実行完了後、取得件数をログに出力する
```

### cron 登録（Control UI で実行）

Openclaw Control UI（`http://localhost:18789/openclaw`）で以下を入力:
```
gmail-pollerスキルを毎分（* * * * *）gmail-ai-secretaryエージェントで実行するcronジョブを登録してください
```

### 完了確認

- [ ] 5分間の実行ログで60秒以内のポーリングが確認できる（SLI-03）
- [ ] `workspace/outputs/mail-inbox/` に JSON ファイルが作成される
- [ ] 取得失敗時のリトライログが記録される

---

## TASK-008: AI 分析ワークフロー

**目的**: gemini-2.0-flash で単一コール分析（カテゴリ/緊急度/要約/アクション/is_schedule）

### スキル作成

`workspace/skills/ai-analyzer/SKILL.md` を作成:
```markdown
# ai-analyzer

受信メールを Gemini API で分析し構造化データを返すスキル。

## Workflow

1. workspace/outputs/mail-inbox/ から status=未対応 のメールを取得する
2. 以下のプロンプトで gemini-2.0-flash に単一コールを送信する:
   - prompts/analysis_prompt.txt を参照
3. レスポンスを以下の JSON スキーマで受け取る:
   { "category": "...", "urgency": "高|中|低|なし", "summary": "3行以内",
     "action": "...", "is_schedule": true|false }
4. 分析結果を workspace/outputs/mail-analysis/{message_id}.json に保存する
5. API 失敗時フォールバック: category="その他", urgency="中", summary="", action="", is_schedule=false
```

### プロンプトファイル作成

`workspace/prompts/analysis_prompt.txt`:
```
あなたはMASTERkey株式会社（人材派遣業）のAI秘書です。
以下のメールを分析し、指定のJSON形式のみで回答してください。

件名: {subject}
差出人: {from}
本文:
{body}

以下のJSONを出力してください（説明文・マークダウン不要）:
{
  "category": "日程調整・スケジュール|採用・求人|派遣スタッフ対応|請求・費用|その他" のいずれか1つ,
  "urgency": "高|中|低|なし" のいずれか1つ,
  "summary": "3行以内の要約",
  "action": "必要なアクション（不要なら空文字）",
  "is_schedule": 日程調整が必要な場合はtrue、そうでない場合はfalse
}
```

### 完了確認

- [ ] 分析レスポンスに全5フィールドが含まれる
- [ ] Gemini API コール p95 <= 10秒
- [ ] API 失敗時にフォールバック値が設定される

---

## TASK-009: ChromaDB FAQ インデックス更新スクリプト

**目的**: Obsidian vault の markdown を ChromaDB に差分同期する

### スクリプト作成

`scripts/faq_indexer.py`:
```python
import chromadb
import os
from pathlib import Path

FAQ_DIR = Path("C:/obsidian/masterkey-vault/faq")
CHROMA_PATH = "C:/chroma_db"

client = chromadb.PersistentClient(path=CHROMA_PATH)
collection = client.get_or_create_collection("masterkey_faq")

existing = {m["file"]: m for m in (collection.get()["metadatas"] or [])}
updated = 0

for md_file in FAQ_DIR.glob("*.md"):
    if md_file.name == "README.md":
        continue
    file_id = md_file.stem
    mtime = str(md_file.stat().st_mtime)
    if existing.get(file_id, {}).get("mtime") == mtime:
        continue  # 変更なし
    content = md_file.read_text(encoding="utf-8")
    collection.upsert(
        documents=[content],
        ids=[file_id],
        metadatas=[{"file": file_id, "mtime": mtime}]
    )
    updated += 1

print(f"FAQ インデックス更新完了: {updated}件更新")
```

`scripts/requirements.txt` に追記:
```
chromadb
sentence-transformers
```

### cron 登録（Control UI で実行）

```
faq-indexerスキルを30分ごと（*/30 * * * *）gmail-ai-secretaryエージェントで実行するcronジョブを登録してください
```

### 完了確認

- [ ] FAQ 0件でもエラーなく正常終了する
- [ ] FAQ 100件のインデックス更新が30秒以内に完了する
- [ ] 差分のみ更新される（全件再インデックスされない）

---

## TASK-010: RAG 回答案生成ワークフロー

**目的**: FAQ 類似検索 + gemini-2.5-pro で Gmail 下書きを生成・保存する

### スキル作成

`workspace/skills/rag-reply-generator/SKILL.md` を作成:
```markdown
# rag-reply-generator

ChromaDB でFAQ検索し gemini-2.5-pro で返信案を生成、Gmail下書きに保存するスキル。

## Workflow

1. workspace/outputs/mail-analysis/ から未処理の分析結果を取得する
2. ChromaDB で summary フィールドをクエリとして上位3件を検索する
3. prompts/reply_prompt.txt と FAQ コンテキストで gemini-2.5-pro に送信する
4. 生成された返信案をGmail下書き（Drafts API）に保存する
5. 下書き保存失敗時はリトライ最大2回（15秒間隔）後にステータスを「保留」に設定する
6. 下書き ID を workspace/outputs/mail-drafts/{message_id}.json に記録する
```

### プロンプトファイル作成

`workspace/prompts/reply_prompt.txt`:
```
あなたはMASTERkey株式会社（人材派遣業）のAI秘書です。
以下のメールに対して、ビジネスレベルの日本語で返信案を作成してください。

【受信メール】
件名: {subject}
差出人: {from}
本文: {body}

【参考FAQ】
{faq_context}

【注意事項】
- 丁寧なビジネスメールの文体で記載する
- 事実確認が必要な場合は「確認のうえご連絡いたします」と記載する
- FAQに該当情報がない場合は一般的なビジネス対応で作成する
- 署名は「MASTERkey株式会社」で終える
```

### 完了確認

- [ ] Gmail 下書きフォルダに返信案が保存される
- [ ] 回答案生成 p95 <= 45秒（ベクトル検索 + API）
- [ ] FAQ 0件でも AI のみで回答案が生成される

---

## TASK-011: Slack Socket Mode Adapter セットアップ

**目的**: Slack ボタン押下イベントを受信し Openclaw に転送する Python スクリプトを起動する

### スクリプト作成

`scripts/slack_socket_adapter.py`:
```python
import os
import json
import requests
from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler

app = App(token=os.environ["SLACK_BOT_TOKEN"],
          signing_secret=os.environ["SLACK_SIGNING_SECRET"])

OPENCLAW_WEBHOOK = "http://localhost:18789/openclaw/webhook/slack"

@app.action("approve_reply")
def handle_approve(ack, body, logger):
    ack()
    requests.post(OPENCLAW_WEBHOOK, json=body)

@app.action("reject_reply")
def handle_reject(ack, body, logger):
    ack()
    requests.post(OPENCLAW_WEBHOOK, json=body)

@app.action("approve_calendar")
def handle_cal_approve(ack, body, logger):
    ack()
    requests.post(OPENCLAW_WEBHOOK, json=body)

@app.action("reject_calendar")
def handle_cal_reject(ack, body, logger):
    ack()
    requests.post(OPENCLAW_WEBHOOK, json=body)

@app.action("register_faq")
def handle_faq_register(ack, body, logger):
    ack()
    requests.post(OPENCLAW_WEBHOOK, json=body)

@app.action("skip_faq")
def handle_faq_skip(ack, body, logger):
    ack()

if __name__ == "__main__":
    handler = SocketModeHandler(app, os.environ["SLACK_APP_TOKEN"])
    handler.start()
```

`scripts/requirements.txt` に追記:
```
slack-bolt
requests
```

### Windows 自動起動設定

`scripts/start_slack_adapter.bat` を作成:
```bat
@echo off
cd /d C:\Users\akkun\kaduiro\OpenclawMailDraft
python scripts\slack_socket_adapter.py
```

**タスクスケジューラ登録**:
1. スタートメニューで「タスクスケジューラ」を開く
2. 「基本タスクの作成」→ 名前: `Slack Socket Adapter`
3. トリガー: **コンピューターの起動時**
4. 操作: `scripts\start_slack_adapter.bat` を実行
5. 「完了」

### 完了確認

- [ ] `python scripts/slack_socket_adapter.py` を起動し、Slack からテストメッセージを送ると受信できる
- [ ] Signing Secret によるペイロード署名検証が機能する（不正リクエストが弾かれる）
- [ ] PC 再起動後に自動起動する

---

## TASK-012: Slack 承認通知ワークフロー

**目的**: 分析結果・回答案・承認ボタンを Slack 個人 DM に送信する

### スキル作成

`workspace/skills/slack-notifier/SKILL.md` を作成:
```markdown
# slack-notifier

メール分析結果と回答案をSlack個人DMにBlock Kitで送信するスキル。

## Workflow

1. workspace/outputs/mail-drafts/ から未通知の下書き情報を取得する
2. 以下の情報を含む Block Kit メッセージを構成する:
   - 差出人 / 件名 / 受信日時
   - 緊急度 / カテゴリ / 要約 / 必要アクション
   - 回答案全文
   - 「承認」(primary, action_id: approve_reply) / 「拒否」(danger, action_id: reject_reply) ボタン
   - value にメール ID を埋め込む
3. Slack API chat.postMessage で SLACK_USER_ID の個人DM に送信する
4. 送信失敗時はリトライ最大3回（10秒間隔）
5. 送信成功後、ステータスを「承認待ち」に更新し ts（タイムスタンプ）を記録する
```

### Block Kit テンプレート確認

`templates/slack_approval_block.json` に Block Kit の構造を保存する。
[Slack Block Kit Builder](https://app.slack.com/block-kit-builder/) でレイアウトを確認できる。

### 完了確認

- [ ] Slack DM に全情報（差出人・件名・緊急度・カテゴリ・要約・回答案・ボタン）が表示される
- [ ] Slack DM 送信 p95 <= 5秒
- [ ] Gmail 受信から Slack DM 到達まで p95 <= 180秒（実メール3件で計測）

---

## TASK-013: 承認・拒否ハンドラーワークフロー

**目的**: Slack ボタン押下を受けて Gmail 送信または下書き削除を実行する

### スキル作成

`workspace/skills/approval-handler/SKILL.md` を作成:
```markdown
# approval-handler

Slack ボタン（approve_reply / reject_reply）を受信しGmailを送信または削除するスキル。

## Workflow

### 承認フロー（action_id: approve_reply）

1. Signing Secret でペイロードを検証する（HMAC-SHA256）
   - 検証失敗: イベント無視・ログ記録のみ
2. Slack メッセージのボタンを即時無効化する（二重押し防止）
3. Gmail Drafts API で下書きを送信する（POST .../send）
4. タイムラインに記録する（承認者Slack User ID + タイムスタンプ）
5. ステータスを「回答済み」に更新する
6. faq-proposer スキルを非同期で起動する

### 拒否フロー（action_id: reject_reply）

1. Signing Secret でペイロードを検証する
2. Slack メッセージのボタンを即時無効化する
3. Gmail Drafts API で下書きを削除する（DELETE .../drafts/{id}）
4. タイムラインに記録する（拒否者Slack User ID + タイムスタンプ）
5. ステータスを「保留」に更新する

【絶対条件】approve_reply アクション以外では Gmail 送信を実行しない
```

### 完了確認

- [ ] 承認ボタン押下から Gmail 送信完了まで p95 <= 15秒（SLI-02）
- [ ] 二重押しでメールが2通送信されない
- [ ] 拒否後に Gmail が送信されないこと
- [ ] 承認/拒否操作者の Slack User ID がタイムラインに記録される

---

## TASK-014: タイムライン記録ワークフロー

**目的**: 全イベントを追記専用で記録する

### スキル作成

`workspace/skills/timeline-recorder/SKILL.md` を作成:
```markdown
# timeline-recorder

全イベントを追記専用でOpenclawDBに記録するスキル。

## Workflow

引数: { event_type, message_id, actor_slack_id? }

1. 現在時刻（UTC）を取得する
2. workspace/outputs/timelines/{message_id}.jsonl にイベントを追記する:
   { "event": "{event_type}", "ts_utc": "...", "actor": "{actor_slack_id}", "elapsed_ms": ... }
3. 既存レコードの上書き・削除は行わない（追記専用）
```

### 完了確認

- [ ] 各イベント（受信・分析完了・Slack通知・承認/拒否・送信・エラー）が記録される
- [ ] 追記専用で既存レコードが上書きされない

---

## TASK-015: FAQ 候補提案・Obsidian 登録ワークフロー

**目的**: 承認後に FAQ 登録候補を Slack DM に提示し、承認時に Obsidian に保存する

### スキル作成

`workspace/skills/faq-proposer/SKILL.md` を作成:
```markdown
# faq-proposer

Gmail送信完了後にFAQ候補をSlack DMに提示し、承認時にObsidian vaultに保存するスキル。

## Workflow（非同期・SLI-02に影響しない）

1. 承認済みメールの summary（Q）と 回答案（A）を取得する
2. Slack DM に以下を送信する:
   - Q/A プレビュー
   - 「FAQ登録」(action_id: register_faq) / 「スキップ」(action_id: skip_faq) ボタン
3. 「FAQ登録」押下時のみ C:/obsidian/masterkey-vault/faq/{timestamp}.md に保存する:
   ```
   Q: {summary}
   A: {reply_draft}
   カテゴリ: {category}
   登録日: {YYYY-MM-DD}
   ```
4. 保存後 faq-indexer スキルをトリガーする
```

### 完了確認

- [ ] FAQ 登録ボタン押下時のみ Obsidian vault にファイルが保存される
- [ ] スキップ押下後はファイルが作成されない
- [ ] FAQ 登録後に ChromaDB インデックスが更新される

---

## TASK-016: カレンダー参照・調整案生成ワークフロー

**目的**: is_schedule=true のメールに対し Google Calendar の空き時間と代替案を提示する

### スキル作成

`workspace/skills/calendar-planner/SKILL.md` を作成:
```markdown
# calendar-planner

is_schedule=true のメールに対しGoogleカレンダーを参照し調整案をSlack DMに送信するスキル。
（ai-analyzer と並行して実行される）

## Workflow

1. 分析結果の is_schedule フィールドを確認し、false の場合はスキップする
2. メール本文から日程関連の日付を抽出する
3. Google Calendar API でメール記載日付±14日・営業時間内（月-金 9:00-18:00 JST）のイベントを取得する
4. Calendar API 失敗時: リトライ最大2回後にカレンダーフローをスキップし Slack DMで通知する
5. prompts/schedule_prompt.txt で gemini-2.0-flash に送信し衝突情報と代替案3件を生成する
6. Slack DM に以下を送信する:
   - 衝突する既存イベント（なければその旨）
   - 代替案3件
   - 「承認」(action_id: approve_calendar) / 「拒否」(action_id: reject_calendar) ボタン
```

### プロンプトファイル作成

`workspace/prompts/schedule_prompt.txt`:
```
以下の情報を元に、日程調整の回答案を作成してください。

【受信メール概要】
{email_summary}

【既存カレンダーイベント（±14日）】
{existing_events}

【要件】
- 衝突する既存イベントがあれば列挙する（なければ「空きあり」と記載）
- 月曜〜金曜・9:00〜18:00 JST の範囲で代替案を最大3件提示する
- 出力はJSON形式のみ:
  { "conflicts": [...], "alternatives": [{"date": "YYYY-MM-DD", "time": "HH:MM-HH:MM", "label": "..."}, ...] }
```

### 完了確認

- [ ] is_schedule=false のメールでカレンダー API が呼ばれない
- [ ] 代替案3件が Slack DM に表示される
- [ ] 代替案生成 p95 <= 20秒

---

## TASK-017: カレンダー承認・更新ワークフロー

**目的**: Slack 承認後に Google Calendar にイベントを作成・更新する

### スキル作成

`workspace/skills/calendar-approval-handler/SKILL.md` を作成:
```markdown
# calendar-approval-handler

Slack ボタン（approve_calendar / reject_calendar）を受信しGoogleカレンダーを更新するスキル。

## Workflow

### 承認フロー（action_id: approve_calendar）

1. Signing Secret でペイロードを検証する
2. Slack メッセージのボタンを即時無効化する（二重更新防止）
3. Google Calendar API でイベントを作成または更新する
4. タイムラインに記録する（承認者Slack User ID + タイムスタンプ）

### 拒否フロー（action_id: reject_calendar）

1. Signing Secret でペイロードを検証する
2. Slack メッセージのボタンを即時無効化する
3. 調整案データを破棄する
4. タイムラインに記録する

【絶対条件】approve_calendar アクション以外ではカレンダーへの書き込みを実行しない
```

### 完了確認

- [ ] 承認ボタン押下から Calendar 更新完了まで p95 <= 15秒
- [ ] 拒否後にカレンダーが更新されない
- [ ] 二重押しで2つのイベントが作成されない

---

## TASK-018: セキュリティコントロール検証

**目的**: 全構築完了後にセキュリティチェックリストを実施する

### チェックリスト

`docs/security_checklist.md` を作成し以下を記録する:

| # | 確認項目 | 確認方法 | 結果 |
|---|---------|---------|------|
| 1 | .env に全クレデンシャルが集約されソースコードに平文なし | `grep -r "GEMINI_API_KEY\|xoxb-\|AIza" scripts/ workspace/` | PASS/FAIL |
| 2 | .env が .gitignore に記載されている | `cat .gitignore \| grep .env` | PASS/FAIL |
| 3 | Gmail OAuth scope が5つのみ | Google Cloud Console で確認 | PASS/FAIL |
| 4 | Slack Bot Token Scope が3つのみ | api.slack.com で確認 | PASS/FAIL |
| 5 | Signing Secret 検証コードが存在する | `grep -r "SLACK_SIGNING_SECRET\|HMAC" scripts/` | PASS/FAIL |
| 6 | Obsidian の自動クラウド同期が無効 | Obsidian 設定で確認 | PASS/FAIL |
| 7 | ChromaDB がローカルパスに保存 | `ls C:/chroma_db/` | PASS/FAIL |
| 8 | 全 API 通信が HTTPS | URLに `https://` が含まれることをコードで確認 | PASS/FAIL |

### 完了確認

- [ ] 全8項目が PASS

---

## TASK-019: エンドツーエンドテスト（SLO 検証）

**目的**: 実際のメール3件で全 SLO を検証する

### テスト手順

1. **テストメールを3種類送信**（`115akkun@gmail.com` 宛に別アカウントから送信）
   - メール①: 通常の問い合わせ（例: 「派遣スタッフの交通費について教えてください」）
   - メール②: 日程調整（例: 「来週月曜日14時にお打ち合わせをお願いできますか」）
   - メール③: 長文の求人問い合わせ（200文字以上）
2. **SLO 計測**（`workspace/outputs/timelines/` のログと Slack タイムスタンプで確認）
3. **結果を `docs/e2e_test_results.md` に記録**

### チェックリスト

| # | 確認項目 | 期待値 | 結果 |
|---|---------|-------|------|
| 1 | SLI-01: Gmail受信 → Slack DM 通知（メール①②③） | 3件とも 180秒以内 | PASS/FAIL |
| 2 | SLI-02: Slack 承認 → Gmail 送信 | 15秒以内 | PASS/FAIL |
| 3 | SLI-02: Slack 承認 → Calendar 更新（メール②） | 15秒以内 | PASS/FAIL |
| 4 | 拒否操作後に Gmail が送信されない | 送信なし | PASS/FAIL |
| 5 | 無操作でも Gmail が送信されない | 送信なし | PASS/FAIL |
| 6 | 承認なしで Calendar が更新されない | 更新なし | PASS/FAIL |
| 7 | FAQ が Obsidian vault に正しく保存される | ファイル存在 | PASS/FAIL |
| 8 | タイムラインに全イベントが記録されている | 全件記録 | PASS/FAIL |

### 完了確認

- [ ] 全8項目が PASS

---

## 実装推奨順序まとめ

```
並行グループ1（依存なし）:
  TASK-002  Google Cloud Console
  TASK-003  Slack App
  TASK-004  Gemini API キー
  TASK-005  ChromaDB
  TASK-006  Obsidian Vault

↓ 完了後

並行グループ2:
  TASK-007  Gmail ポーリング ← TASK-002完了後
  TASK-009  FAQ インデクサー ← TASK-005/006完了後
  TASK-011  Slack Adapter  ← TASK-003完了後

↓ 完了後

並行グループ3:
  TASK-008  AI 分析       ← TASK-007/004完了後
  TASK-010  RAG 返信生成  ← TASK-008/009完了後
  TASK-012  Slack 通知    ← TASK-010/011完了後

↓ 完了後

並行グループ4:
  TASK-013  承認ハンドラー ← TASK-011/012完了後
  TASK-014  タイムライン   ← TASK-007/008完了後
  TASK-015  FAQ 提案       ← TASK-013/006完了後
  TASK-016  カレンダー     ← TASK-008/002完了後

↓ 完了後

TASK-017  カレンダー承認 ← TASK-016/011完了後

↓ 全 TASK 完了後

TASK-018  セキュリティ検証
TASK-019  E2E テスト
```

# TASK-001: Openclaw環境構築 セットアップガイド

Created: 2026-04-19 | 対象OS: Windows 11 / Intel i3 / 16GB RAM
REQ-Coverage: REQ-COMPAT-001

---

## ⚠️ 実施前の重要事項

### OpenClawのアーキテクチャについて（設計補足）

調査の結果、**OpenClawはn8nのような「ノード型ワークフロービルダー」ではなく、
「MCPサーバーベースのAIエージェント」**であることが判明しました。

| 比較項目 | 当初の想定 | 実際のOpenClaw |
|---------|----------|--------------|
| 操作方式 | GUIでノードを繋げる | 自然言語でAIエージェントに指示 |
| API連携 | 専用ノード（Gmailノード等） | MCPサーバー（Gmail MCP, Calendar MCP） |
| スケジュール実行 | スケジューラノード | エージェントへの定期指示 |
| Slack連携 | Slack送受信ノード | Slack MCP + Socket Mode Adapter |

**→ tasks.mdのTarget-Filesに「Openclawワークフロー設定ファイル」と書いたものは、
「MCPサーバー設定ファイル + 自然言語プロンプト定義ファイル」に読み替えてください。**

機能要件（REQ-*）はすべてそのまま実現可能です。実装方式が異なるだけです。

---

### セキュリティ警告

OpenClawは強力なAIエージェントですが、以下のリスクを認識してください:

- 2026年2月時点で**40件以上**の深刻な脆弱性パッチが適用済み
  （RCE・プロンプトインジェクション・セッションハイジャック等）
- AIエージェントがPCを自律操作するため、**プロンプトインジェクション攻撃**
  （悪意あるメール本文でAIを誤動作させる攻撃）のリスクが存在する

**緩和策（本プロジェクト設計に組み込み済み）**:
- Gmailのscopeを読み取り専用（`gmail.readonly`）に限定 → REQ-AUTH-001
- 全送信・カレンダー書き込みはSlack承認後のみ → REQ-APPROVE-002 / REQ-CAL-004
- OpenClawを常に最新版に保つ（定期アップデート）

---

## 所要時間

約60〜90分（WSL2未設定の場合）

---

## Step 1: Windows 11 WSL2のセットアップ

OpenClawはWindows上ではWSL2（Windows Subsystem for Linux）経由が推奨です。

### 1-1. WSL2のインストール

**PowerShell（管理者として実行）**で以下を実行:

```powershell
wsl --install
```

インストール完了後、**PCを再起動**してください。

### 1-2. Ubuntuの初期設定

再起動後、スタートメニューから「Ubuntu」を起動し、
ユーザー名とパスワードを設定します（例: ユーザー名 `masterkey`）。

### 1-3. WSL2の動作確認

PowerShellで以下を実行し `WSL version 2` と表示されればOK:

```powershell
wsl --status
```

---

## Step 2: Node.js 24のインストール（WSL2 Ubuntu内）

Ubuntuターミナルを開き、以下を順番に実行します。

```bash
# nvmのインストール
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# シェルを再読込
source ~/.bashrc

# Node.js 24のインストール
nvm install 24
nvm use 24

# バージョン確認（v24.x.x と表示されればOK）
node --version
npm --version
```

---

## Step 3: OpenClawのインストール

### 3-1. インストーラースクリプトの実行

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

インストーラーが以下を自動実行します:
- OS検出
- 依存パッケージの確認・インストール
- OpenClawのダウンロード・配置
- 初期設定ウィザードの起動

### 3-2. インストール完了確認

```bash
openclaw --version
```

バージョン番号が表示されればインストール成功です。

---

## Step 4: 初期設定ウィザード（オンボーディング）

インストール後、自動的にオンボーディングが起動します。
起動しない場合は以下で手動起動:

```bash
openclaw setup
```

### 4-1. モデルプロバイダーの選択

ウィザードで **「Google (Gemini)」** を選択します。

```
? Select your AI model provider:
  ○ Anthropic (Claude)
  ○ OpenAI
  ● Google (Gemini)    ← これを選択
  ○ Other
```

### 4-2. Gemini APIキーの設定

Google AI Studio（[aistudio.google.com](https://aistudio.google.com)）で発行したAPIキーを入力します:

```
? Enter your Gemini API key: AIza**********************
```

### 4-3. 使用モデルの設定

本プロジェクトでは用途に応じて2モデルを使い分けます:

```
? Select default model:
  ● gemini-2.5-pro    ← デフォルト（返信案生成用）
```

※ 分析用の `gemini-2.0-flash` は後述の設定ファイルで個別指定します。

### 4-4. Gatewayの設定

```
? Gateway port: 3000   ← デフォルトのままEnter
? Enable authentication? Yes
? Set gateway password: （任意のパスワードを設定）
```

---

## Step 5: 環境変数ファイル（.env）の作成

プロジェクトルートに `.env` ファイルを作成します。

```bash
# OpenclawMailDraftのWSL2パスに移動
cd /mnt/c/Users/akkun/kaduiro/OpenclawMailDraft

# .envファイルを作成
cat > .env << 'EOF'
# ===== Gemini API =====
GEMINI_API_KEY=ここにAPIキーを貼り付ける

# ===== Google OAuth 2.0 (TASK-002で設定) =====
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/google/callback

# ===== Slack (TASK-003で設定) =====
SLACK_BOT_TOKEN=
SLACK_APP_TOKEN=
SLACK_SIGNING_SECRET=
SLACK_USER_ID=

# ===== OpenClaw Gateway =====
OPENCLAW_GATEWAY_PORT=3000
OPENCLAW_GATEWAY_PASSWORD=

# ===== Local Paths =====
OBSIDIAN_VAULT_PATH=C:/obsidian/masterkey-vault
CHROMA_DB_PATH=C:/chroma_db
EOF
```

### .envをgitignoreに追加（情報漏洩防止: REQ-SEC-002）

```bash
cat > .gitignore << 'EOF'
.env
*.env.local
config/google_oauth_credentials.json
C:/chroma_db/
EOF
```

---

## Step 6: MCP設定ファイルの作成

OpenClawはMCPサーバーを通じて各サービスに接続します。
`openclaw.config.json` を作成します（後続TASKで各MCPを追加していきます）:

```bash
cat > openclaw.config.json << 'EOF'
{
  "version": "1.0",
  "project": "masterkey-ai-secretary",
  "gateway": {
    "port": 3000
  },
  "models": {
    "analysis": "gemini-2.0-flash",
    "reply_generation": "gemini-2.5-pro",
    "schedule_planning": "gemini-2.0-flash"
  },
  "mcp_servers": {
    "gmail": {
      "enabled": false,
      "comment": "TASK-002で設定"
    },
    "google_calendar": {
      "enabled": false,
      "comment": "TASK-002で設定"
    },
    "slack": {
      "enabled": false,
      "comment": "TASK-003で設定"
    }
  },
  "security": {
    "prompt_injection_guard": true,
    "max_email_body_length": 5000,
    "allowed_send_after_approval_only": true
  }
}
EOF
```

---

## Step 7: 動作確認

### 7-1. OpenClaw Gatewayの起動

```bash
openclaw start
```

以下のような出力が表示されればOK:

```
✓ OpenClaw Gateway started on port 3000
✓ Model provider: Google (Gemini)
✓ Default model: gemini-2.5-pro
✓ Config loaded: openclaw.config.json
```

### 7-2. 基本動作テスト

ブラウザで `http://localhost:3000` を開き、チャット画面が表示されることを確認。

テストメッセージを送信:

```
こんにちは。今日は2026年4月19日です。現在の設定を確認してください。
```

AIが応答すればGemini API接続が正常です。

### 7-3. Windows起動時の自動起動設定（タスクスケジューラ）

**PowerShell（管理者として実行）**:

```powershell
# WSL2でOpenClawをバックグラウンド起動するタスクを登録
$action = New-ScheduledTaskAction `
  -Execute "wsl.exe" `
  -Argument "-d Ubuntu -- bash -c 'cd /mnt/c/Users/akkun/kaduiro/OpenclawMailDraft && openclaw start >> /tmp/openclaw.log 2>&1'"

$trigger = New-ScheduledTaskTrigger -AtLogOn

$settings = New-ScheduledTaskSettingsSet `
  -ExecutionTimeLimit (New-TimeSpan -Hours 0) `
  -RestartCount 3 `
  -RestartInterval (New-TimeSpan -Minutes 1)

Register-ScheduledTask `
  -TaskName "OpenClaw-MasterKey" `
  -Action $action `
  -Trigger $trigger `
  -Settings $settings `
  -RunLevel Highest `
  -Force
```

---

## Step 8: TASK-001 完了チェックリスト

以下を全て確認してから次のTASKに進んでください。

```
[ ] WSL2が正常に動作している（wsl --status で確認）
[ ] Node.js 24がインストールされている（node --version で確認）
[ ] OpenClawがインストールされている（openclaw --version で確認）
[ ] Gemini APIキーが設定されGeminiが応答する（チャットテストで確認）
[ ] openclaw.config.jsonが作成されている
[ ] .envファイルが作成されGEMINI_API_KEYが設定されている
[ ] .envがgitignoreに記載されている
[ ] OpenClawがlocalhost:3000で起動している
[ ] Windows起動時の自動起動が設定されている
```

---

## トラブルシューティング

| 症状 | 原因 | 対処 |
|-----|-----|-----|
| `openclaw: command not found` | PATHが通っていない | `source ~/.bashrc` を実行後再試行 |
| Gemini API接続エラー | APIキーが無効 | Google AI Studioでキーを再確認 |
| `port 3000 already in use` | 別プロセスがポート使用中 | `openclaw.config.json`のportを3001に変更 |
| WSL2が起動しない | 仮想化が無効 | BIOS設定でIntel VT-xを有効化 |
| Node.js v24インストール失敗 | nvmが認識されない | ターミナルを再起動して再試行 |

---

## 次のステップ

TASK-001完了後は以下の順で進めてください（並行実施可能）:

- **TASK-002**: Google Cloud Console設定（Gmail API・Calendar API有効化・OAuth設定）
- **TASK-003**: Slack App作成（Bot Token・Socket Mode設定）
- **TASK-004**: Gemini APIキー取得（TASK-001内で実施済みの場合はスキップ）

---

## 参考リンク

- [OpenClaw公式ドキュメント](https://docs.openclaw.ai/ja-JP/start/getting-started)
- [Google AI Studio（Gemini APIキー発行）](https://aistudio.google.com)
- [OpenClaw Gmail MCP連携](https://composio.dev/toolkits/gmail/framework/openclaw)
- [OpenClaw Google Calendar MCP連携](https://composio.dev/toolkits/googlecalendar/framework/openclaw)

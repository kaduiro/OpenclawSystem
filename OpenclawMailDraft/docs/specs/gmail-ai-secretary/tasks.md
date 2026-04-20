# Task Contract: gmail-ai-secretary

Created: 2026-04-19 | Status: Draft (Pending User Approval) | Version: 1.0
Base documents: requirements-v3.md v3.0, design.md v1.0

---

## 実装方針

Openclawはノーコード/ローコードプラットフォームのため、「Target-Files」は
Openclawワークフロー設定・Pythonスクリプト・設定ファイルを指す。
タスクは依存関係に従い順序どおり実施する。

---

## Phase 1: 環境構築（前提条件）

---

**TASK-001: Openclaw環境構築**
REQ-Coverage:        REQ-COMPAT-001
Depends-On:          なし
Target-Files:
  - Openclawインストール（公式手順に従いWindows 11にセットアップ）
  - `.env` （環境変数ファイル雛形）
Completion-Criteria:
  Given: Windows 11 / Intel i3 / 16GB RAMのマシンが存在する
  When:  Openclawをインストールし起動する
  Then:  Openclawの管理画面がブラウザ（localhost）でアクセス可能である
  And:   ワークフローの新規作成・保存・実行ができることを確認する
Estimated-Size: M（30分〜2時間）

---

**TASK-002: Google Cloud Console設定**
REQ-Coverage:        REQ-AUTH-001, REQ-AUTH-003, REQ-SEC-003
Depends-On:          なし
Target-Files:
  - `config/google_oauth_credentials.json`（Google Cloudからダウンロード）
  - `.env`（GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET）
Completion-Criteria:
  Given: Googleアカウント（MASTERkey Google Workspace）が存在する
  When:  Google Cloud ConsoleでOAuth 2.0クライアントIDを作成する
  Then:  有効化されるAPIが Gmail API と Google Calendar API の2つのみである
  And:   OAuth scopeが gmail.readonly + gmail.compose + gmail.send + calendar.readonly + calendar.events の5つのみに制限されている
  And:   credentials.jsonがローカルに保存されソースコードに含まれない
Estimated-Size: M（30分〜1時間）

---

**TASK-003: Slack App作成・Socket Mode設定**
REQ-Coverage:        REQ-AUTH-002, REQ-SEC-003, ADR-002
Depends-On:          なし
Target-Files:
  - `.env`（SLACK_BOT_TOKEN, SLACK_APP_TOKEN, SLACK_SIGNING_SECRET, SLACK_USER_ID）
Completion-Criteria:
  Given: Slackワークスペース（MASTERkey）が存在する
  When:  api.slack.comでSlack Appを作成し設定する
  Then:  Socket Modeが有効化されている
  And:   Bot Token Scopeが chat:write + im:write + im:read の3つのみである
  And:   Interactivity & Shortcuts が有効化されている
  And:   App TokenのScopeが connections:write のみである
  And:   Signing Secretが取得され.envに保存されている（平文ファイルはgitignore対象）
Estimated-Size: M（30分〜1時間）

---

**TASK-004: Gemini APIキー取得**
REQ-Coverage:        REQ-SEC-002, design.md#gemini-api
Depends-On:          なし
Target-Files:
  - `.env`（GEMINI_API_KEY）
Completion-Criteria:
  Given: Googleアカウントが存在する
  When:  Google AI Studio（aistudio.google.com）でAPIキーを発行する
  Then:  APIキーが取得され.envに保存されている
  And:   APIキーはソースコードや設定ファイルにハードコードされていない
  And:   Gemini API（gemini-2.0-flash）へのテストリクエストが成功する
Estimated-Size: S（15分以内）

---

**TASK-005: ChromaDB環境構築**
REQ-Coverage:        REQ-FAQ-002, ADR-003
Depends-On:          なし
Target-Files:
  - `scripts/chroma_setup.py`（ChromaDB初期化スクリプト）
  - `C:/chroma_db/`（ベクトルDBデータディレクトリ）
  - `scripts/requirements.txt`（chromadb, sentence-transformers）
Completion-Criteria:
  Given: Python 3.10以上がWindows 11にインストールされている
  When:  `pip install chromadb sentence-transformers` を実行しchroma_setup.pyを起動する
  Then:  C:/chroma_db/ にPersistentClientが作成される
  And:   `masterkey_faq` コレクションが存在する（空でも可）
  And:   テスト文書の追加・検索が正常に動作する
Estimated-Size: M（30分〜1時間）

---

**TASK-006: Obsidian Vault構造設定**
REQ-Coverage:        REQ-FAQ-001, REQ-FAQ-002, REQ-MAINT-001
Depends-On:          なし
Target-Files:
  - `C:/obsidian/masterkey-vault/faq/`（FAQディレクトリ）
  - `C:/obsidian/masterkey-vault/faq/README.md`（FAQ記述ルール）
Completion-Criteria:
  Given: ObsidianがWindows 11にインストールされている
  When:  Vaultを作成しfaq/ディレクトリを作成する
  Then:  faq/ディレクトリ配下にmarkdownファイルを作成・編集できる
  And:   README.mdにFAQ記述フォーマット（Q:/A:/カテゴリ:）が定義されている
  And:   Obsidian Syncは無効化されている（クラウド同期禁止: REQ-SEC-002）
Estimated-Size: S（15分以内）

---

## Phase 2: Gmail取り込み・AI分析

---

**TASK-007: Gmailポーリングワークフロー**
REQ-Coverage:        REQ-INGEST-001, REQ-INGEST-002, REQ-ANAL-003
Depends-On:          TASK-001, TASK-002
Target-Files:
  - Openclawワークフロー: `gmail_poller.workflow`
Completion-Criteria:
  Given: TASK-001/002完了。Openclawが稼働中
  When:  Openclawスケジューラが60秒間隔でワークフローをトリガーする
  Then:  Gmailの未読メールが全件取得され件名・差出人・本文・受信日時がOpenclawDBに保存される
  And:   ステータスが「未対応」に自動設定される
  And:   取得失敗時は30秒間隔でリトライを最大3回実行しログに記録する
  And:   ポーリング間隔がSLI-03（<=60秒）を満たすことを5分間の実行ログで確認する
Estimated-Size: M（1〜2時間）

---

**TASK-008: AI分析ワークフロー（単一Gemini APIコール）**
REQ-Coverage:        REQ-ANAL-001, REQ-ANAL-002, REQ-ANAL-004, REQ-ANAL-005, REQ-ANAL-006
Depends-On:          TASK-007, TASK-004
Target-Files:
  - Openclawワークフロー: `ai_analyzer.workflow`
  - `prompts/analysis_prompt.txt`（分析プロンプトテンプレート）
Completion-Criteria:
  Given: TASK-007でメールがOpenclawDBに保存されている
  When:  gemini-2.0-flash に単一のMessages APIコールを送信する
  Then:  以下のJSON形式で結果が返り全フィールドがDBに記録される:
         { "category": "日程調整・スケジュール|...|その他",
           "urgency": "高|中|低|なし",
           "summary": "3行以内の要約",
           "action": "必要アクション",
           "is_schedule": true|false }
  And:   Gemini API呼び出し p95 <= 10秒
  And:   API失敗時: category="その他", urgency="中", summary/action=空欄, is_schedule=falseでフォールバック
Estimated-Size: M（1〜2時間）

---

## Phase 3: RAG・回答案生成・下書き保存

---

**TASK-009: ChromaDB FAQインデックス更新スクリプト**
REQ-Coverage:        REQ-FAQ-002
Depends-On:          TASK-005, TASK-006
Target-Files:
  - `scripts/faq_indexer.py`（Obsidian vault → ChromaDB同期スクリプト）
Completion-Criteria:
  Given: C:/obsidian/masterkey-vault/faq/ にmarkdownファイルが存在する
  When:  faq_indexer.pyを実行する（手動またはOpenclawの定期実行）
  Then:  faq/配下の全markdownファイルがChromaDBにembeddingされ保存される
  And:   既存エントリとの差分のみ更新する（全件再インデックス不要）
  And:   FAQ 0件の場合もエラーなく正常終了する
  And:   FAQ 100件のインデックス更新が30秒以内に完了する
Estimated-Size: M（1〜2時間）

---

**TASK-010: RAG回答案生成ワークフロー**
REQ-Coverage:        REQ-RAG-001, REQ-RAG-002
Depends-On:          TASK-008, TASK-009
Target-Files:
  - Openclawワークフロー: `rag_reply_generator.workflow`
  - `prompts/reply_prompt.txt`（返信生成プロンプトテンプレート）
Completion-Criteria:
  Given: TASK-008でAI分析が完了している
  When:  システムがChromaDBでFAQ類似検索（上位3件）を実行しgemini-2.5-proに送信する
  Then:  ビジネスレベル日本語の回答案が生成されGmail下書きフォルダに保存される
  And:   回答案生成の合計処理時間 p95 <= 45秒（ベクトル検索+API生成）
  And:   FAQ 0件の場合もAIのみで回答案を生成し処理を継続する（RAGなしフォールバック）
  And:   Gmail下書き保存失敗時はリトライ最大2回（15秒間隔）後にステータスを「保留」に設定する
Estimated-Size: M（1〜2時間）

---

## Phase 4: Slack承認フロー

---

**TASK-011: Slack Socket Mode Adapterセットアップ**
REQ-Coverage:        ADR-002（Socket Mode採用）
Depends-On:          TASK-003
Target-Files:
  - `scripts/slack_socket_adapter.py`（Slack Bolt for Python, Socket Mode）
  - `scripts/requirements.txt`（slack_bolt追加）
  - `scripts/start_slack_adapter.bat`（Windows起動スクリプト）
Completion-Criteria:
  Given: TASK-003でSlack AppのSocket Modeが有効化されている
  When:  slack_socket_adapter.pyをWindows起動時に自動実行する設定をする
  Then:  Slackのボタン押下イベントを受信しOpenclawのWebhookエンドポイントに転送できる
  And:   NATやファイアウォール内でもパブリックIPなしに動作する
  And:   Signing Secretによるペイロード署名検証が実装されている
  And:   Python起動はWindows タスクスケジューラで自動化（PC起動時に自動開始）
Estimated-Size: M（1〜2時間）

---

**TASK-012: Slack承認通知ワークフロー**
REQ-Coverage:        REQ-APPROVE-001
Depends-On:          TASK-010, TASK-011
Target-Files:
  - Openclawワークフロー: `slack_notifier.workflow`
  - `templates/slack_approval_block.json`（Block Kitテンプレート）
Completion-Criteria:
  Given: TASK-010でGmail下書きが保存されている
  When:  システムがSlack APIでユーザーの個人DMにメッセージを送信する
  Then:  DM内に差出人・件名・緊急度・カテゴリ・要約・必要アクション・回答案全文・
         「承認」（primary）「拒否」（danger）の2ボタンが表示される
  And:   Slack DM送信 p95 <= 5秒
  And:   Gmail受信からSlack DM到達まで合計 p95 <= 180秒（SLI-01: 3件の実メールで計測確認）
Estimated-Size: M（1〜2時間）

---

**TASK-013: 承認・拒否ハンドラーワークフロー**
REQ-Coverage:        REQ-APPROVE-002, REQ-APPROVE-003, REQ-APPROVE-004
Depends-On:          TASK-011, TASK-012
Target-Files:
  - Openclawワークフロー: `approval_handler.workflow`
Completion-Criteria:
  Given: TASK-012でSlack DM承認リクエストが送信されている
  When:  ユーザーが「承認」ボタンを押下する（Signing Secret検証済み）
  Then:  Gmail下書きが送信される（gmail.send scope）
  And:   承認ボタン押下からGmail送信完了まで p95 <= 15秒（SLI-02）
  And:   Slackメッセージのボタンが無効化され二重送信を防止する
  And:   承認操作者のSlack User ID・タイムスタンプがタイムラインに記録される
  And:   メールのステータスが「回答済み」に更新される
  ---
  When:  ユーザーが「拒否」ボタンを押下する
  Then:  Gmail下書きが削除される
  And:   Slackメッセージのボタンが無効化される
  And:   拒否操作者のSlack User ID・タイムスタンプがタイムラインに記録される
  ---
  【絶対条件】「承認」ボタン以外のいかなる操作・状況でもGmailは送信されない
  （タイムアウトなし: ユーザーが操作するまでボタンは有効のまま）
Estimated-Size: M（1〜2時間）

---

## Phase 5: タイムライン・FAQ蓄積

---

**TASK-014: タイムライン記録ワークフロー**
REQ-Coverage:        REQ-FAQ-003, REQ-ANAL-003
Depends-On:          TASK-007, TASK-008
Target-Files:
  - Openclawワークフロー: `timeline_recorder.workflow`（全ワークフローから呼び出し）
Completion-Criteria:
  Given: 各イベント（受信・分析完了・Slack通知・承認/拒否・送信・エラー）が発生する
  When:  タイムライン記録ワークフローが呼び出される
  Then:  イベント種別・タイムスタンプ（UTC）・操作者Slack User ID（あれば）がOpenclawDBに追記される
  And:   既存レコードの上書き・削除は不可（追記専用設計）
  And:   受信からの経過時間が常に算出可能である
Estimated-Size: S（30分以内）

---

**TASK-015: FAQ候補提案・Obsidian登録ワークフロー**
REQ-Coverage:        REQ-FAQ-001
Depends-On:          TASK-013, TASK-006
Target-Files:
  - Openclawワークフロー: `faq_proposer.workflow`
Completion-Criteria:
  Given: TASK-013で承認後Gmail送信が完了している
  When:  システムが非同期でFAQ候補をSlack個人DMに提示する
  Then:  DM内に「FAQ登録」「スキップ」ボタンが表示される（回答案のQ/Aプレビュー付き）
  And:   「FAQ登録」押下時のみ C:/obsidian/masterkey-vault/faq/{timestamp}.md として保存される
  And:   markdownにはQ（要約）・A（回答案）・カテゴリ・登録日が含まれる
  And:   FAQ候補提示はSLI-02（p95 ≤ 15秒）に影響しない非同期処理で実行する
Estimated-Size: M（1〜2時間）

---

## Phase 6: Googleカレンダー連携

---

**TASK-016: カレンダー参照・調整案生成ワークフロー**
REQ-Coverage:        REQ-CAL-001, REQ-CAL-002, REQ-CAL-003
Depends-On:          TASK-008, TASK-002
Target-Files:
  - Openclawワークフロー: `calendar_planner.workflow`
  - `prompts/schedule_prompt.txt`（スケジュール調整プロンプト）
Completion-Criteria:
  Given: TASK-008でis_schedule=trueと判定されたメールが存在する
  When:  Google Calendar APIでメール記載日付±14日・営業時間内（月-金 9:00-18:00 JST）のイベントを取得する
  Then:  衝突する既存イベントがSlack DMで通知される（衝突なしの場合はその旨を通知）
  And:   衝突有無に関わらず空き時間の代替案が最大3件Slack DMに提示される
  And:   代替案生成処理 p95 <= 20秒（gemini-2.0-flash使用）
  And:   Calendar API失敗時はリトライ最大2回後にカレンダーフローをスキップしSlack DMで通知する
Estimated-Size: M（1〜2時間）

---

**TASK-017: カレンダー承認・更新ワークフロー**
REQ-Coverage:        REQ-CAL-004, REQ-CAL-005
Depends-On:          TASK-016, TASK-011
Target-Files:
  - Openclawワークフロー: `calendar_approval_handler.workflow`
Completion-Criteria:
  Given: TASK-016でSlack DM調整案が提示されている
  When:  ユーザーが「承認」ボタンを押下する（Signing Secret検証済み）
  Then:  Google Calendar APIでイベントが作成または更新される
  And:   承認ボタン押下からCalendar更新完了まで p95 <= 15秒（SLI-02）
  And:   Slackメッセージのボタンが無効化され二重更新を防止する
  And:   承認操作者のSlack User ID・タイムスタンプがタイムラインに記録される
  ---
  When:  ユーザーが「拒否」ボタンを押下する
  Then:  調整案がメモリから破棄される
  And:   Slackメッセージのボタンが無効化される
  【絶対条件】「承認」ボタン以外のいかなる状況でもカレンダーへの書き込みは実行されない
Estimated-Size: M（1〜2時間）

---

## Phase 7: セキュリティ検証・エンドツーエンドテスト

---

**TASK-018: セキュリティコントロール検証**
REQ-Coverage:        REQ-SEC-001, REQ-SEC-002, REQ-SEC-003, REQ-AUTH-001/002/003
Depends-On:          TASK-001〜017（全TASK完了後）
Target-Files:
  - `docs/security_checklist.md`（チェックリスト記録）
Completion-Criteria:
  Given: 全ワークフロー・スクリプトが構築されている
  When:  以下のセキュリティチェックリストを実施する
  Then:  全項目がPASSである:
         [ ] .envファイルに全クレデンシャルが集約され、ソースコードに平文なし
         [ ] .envがgitignoreに記載されている
         [ ] Gmail OAuthのscopeが5つのみ（Inspection）
         [ ] Slack Bot TokenのScopeが3つのみ（Inspection）
         [ ] Signing Secretによるペイロード検証コードが存在する（Inspection）
         [ ] Obsidianの自動クラウド同期が無効化されている
         [ ] ChromaDBがローカルパスに保存されている（C:/chroma_db/）
         [ ] 全API通信がHTTPS（aistudio.googleapis.com等のURLで確認）
Estimated-Size: S（30分以内）

---

**TASK-019: エンドツーエンドテスト（SLO検証）**
REQ-Coverage:        REQ-UX-001, REQ-UX-002, REQ-APPROVE-002, REQ-CAL-004
Depends-On:          TASK-001〜018（全TASK完了後）
Target-Files:
  - `docs/e2e_test_results.md`（テスト結果記録）
Completion-Criteria:
  Given: 全コンポーネントが構築されている
  When:  実際のGmailアカウントに3件のテストメール（通常・スケジュール・長文）を送信する
  Then:  以下が全件PASSである:
         [ ] SLI-01: Gmail受信→Slack DM通知 が3件とも180秒以内（タイムスタンプで計測）
         [ ] SLI-02: Slack承認ボタン→Gmail送信 が15秒以内
         [ ] SLI-02: Slack承認ボタン→Calendar更新 が15秒以内
         [ ] 「承認」なしのGmail送信が発生しないこと（拒否・無操作でも送信されない）
         [ ] 「承認」なしのCalendar更新が発生しないこと
         [ ] FAQがObsidian vaultに正しく保存されること
         [ ] タイムラインに全イベントが記録されていること
Estimated-Size: M（1〜2時間）

---

## RTM Gapレポート

| Must要件 | カバーするTASK | カバー状況 |
|---------|------------|---------|
| REQ-INGEST-001/002 | TASK-007 | ✓ |
| REQ-ANAL-001〜006 | TASK-008 | ✓ |
| REQ-RAG-001/002 | TASK-009/010 | ✓ |
| REQ-APPROVE-001 | TASK-012 | ✓ |
| REQ-APPROVE-002/003/004 | TASK-013 | ✓ |
| REQ-FAQ-001 | TASK-015 | ✓ |
| REQ-FAQ-002 | TASK-009 | ✓ |
| REQ-FAQ-003 | TASK-014 | ✓ |
| REQ-CAL-001/002/003 | TASK-016 | ✓ |
| REQ-CAL-004/005 | TASK-017 | ✓ |
| REQ-AUTH-001/002/003 | TASK-002/003/004 | ✓ |
| REQ-UX-001/002 | TASK-012/019 | ✓ |
| REQ-SEC-001/002/003 | TASK-018 | ✓ |
| REQ-AVAIL-001 | TASK-019 | ✓ |
| REQ-COMPLY-001 | TASK-015 | ✓ |
| REQ-MAINT-001 | TASK-006/009 | ✓ |
| REQ-COMPAT-001 | TASK-001/019 | ✓ |

**RTM Gap: ゼロ件 — 全Must要件がカバーされています**

---

## タスクゲート自己チェック

```
[x] 全 Must 要件がカバーされている（RTM Gapゼロ）✓
[x] 全タスクにREQ-Coverageが記載されている ✓
[x] Completion-Criteriaがrequirements-v3.mdから転記・準拠している ✓
[x] Lサイズタスク（>2時間）: ゼロ件 ✓
[ ] ユーザーが承認した ← 確認をお願いします
```

---

## 実装推奨順序（依存グラフ）

```
並行可能グループ1（依存なし）:
  TASK-001（Openclaw）
  TASK-002（Google Console）
  TASK-003（Slack App）
  TASK-004（Gemini APIキー）
  TASK-005（ChromaDB）
  TASK-006（Obsidian Vault）

グループ2（グループ1完了後）:
  TASK-007（Gmailポーリング）← TASK-001/002
  TASK-009（FAQインデクサー）← TASK-005/006
  TASK-011（Socket Mode Adapter）← TASK-003

グループ3（グループ2完了後）:
  TASK-008（AI分析）← TASK-007/004
  TASK-012（Slack通知）← TASK-010/011  ← TASK-010は TASK-008/009完了後

グループ4（グループ3完了後）:
  TASK-013（承認ハンドラー）← TASK-011/012
  TASK-014（タイムライン）← TASK-007/008
  TASK-015（FAQ提案）← TASK-013/006
  TASK-016（カレンダー）← TASK-008/002

グループ5（グループ4完了後）:
  TASK-017（カレンダー承認）← TASK-016/011

グループ6（全TASK完了後）:
  TASK-018（セキュリティ検証）
  TASK-019（E2Eテスト）
```

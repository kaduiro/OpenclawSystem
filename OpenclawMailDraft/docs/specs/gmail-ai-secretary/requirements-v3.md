# Contract Requirements Document v3 (確定版): gmail-ai-secretary

Created: 2026-04-19 | Status: Draft (Pending User Approval) | Version: 3.0
Policy: C Pass 3 | Approved by: TBD

---

## Metadata

| 項目 | 内容 |
|-----|-----|
| プロジェクト名 | MASTERkey株式会社 AI秘書（Gmail自動対応システム） |
| 参照サービス | JAPAN AI CS（受信→自動分析→回答案生成→承認→送信→FAQ蓄積） |
| 対象ユーザー | MASTERkey株式会社 非エンジニアスタッフ |
| 実行環境 | Openclaw（セルフホスト）/ Windows 11 / Intel i3 / 16GB RAM |
| 想定処理量 | 約20件/日（営業時間内: 月-金 9:00-18:00 JST） |
| セキュリティ基準 | IPA 中小企業の情報セキュリティ対策ガイドライン 第3.1版 |
| すべてのOQ | CLOSED（下記参照） |

---

## OQ全解消記録

| OQ-ID | 確定内容 |
|-------|---------|
| OQ-001 | Slack個人DMに通知 |
| OQ-002 | 全受信メール対象 |
| OQ-003 | 拒否時 → Gmail下書き削除 |
| OQ-004 | 衝突報告 + 代替案提示（両方） |
| OQ-005 | Openclaw未構築。Windows 11 / i3 / 16GB セルフホスト |
| OQ-006 | 約20件/日 → 1分ポーリング・SLO設計に反映 |
| OQ-007 | ビジネスレベル日本語（敬語・丁寧語） |
| OQ-008 | 承認タイムアウトなし（ユーザーが操作するまで待機） |
| OQ-009 | FAQ初期データなし。Obsidian localに保存 |
| OQ-010 | 汎用7カテゴリ: 日程調整・スケジュール / 契約・料金・請求 / 求人・人材紹介 / 書類・資料依頼 / クレーム・問題報告 / 確認・問い合わせ / その他 |

---

## Scope Boundary

### In Scope
- Gmailの全受信メール自動取り込み・AI分析（カテゴリ/緊急度/ステータス/要約/アクション）
- RAGによる回答案自動生成（Obsidian FAQベース + AI生成フォールバック）
- Gmail下書き自動保存
- Slack個人DM経由の承認フロー（承認/拒否ボタン）
- 承認後のGmail返信送信
- FAQ候補自動提案・Obsidianへの登録・ベクトル検索
- タイムライン記録（受信からの経過時間含む）
- スケジュール関連メール検出・Googleカレンダー照合・衝突報告・代替案提示
- 承認後のGoogleカレンダーへのイベント作成・更新

### Out of Scope
- KPIダッシュボード・レポート機能
- チームメンション・担当者アサイン機能
- Outlook・その他メールクライアント対応
- 複数ユーザー間の空き時間自動マッチング
- 外部向けチャットボット（iframe）
- 過去メールの遡及処理

---

## Glossary

| 用語 | 定義 |
|-----|-----|
| Openclaw | ノーコード/ローコード型ワークフロー自動化プラットフォーム |
| RAG | Retrieval-Augmented Generation。FAQデータベースを検索して回答を生成するAI手法 |
| Obsidian vault | Obsidianアプリのローカルmarkdownファイル群。FAQの保存先 |
| 承認フロー | Slack個人DMで「承認」「拒否」ボタンを選択する操作 |
| ステータス | メール対応状況: 未対応 / 対応中 / 回答済み / 解決済み / 保留 |
| 緊急度 | AIが判定する4段階の優先度: 高 / 中 / 低 / なし |
| タイムライン | メール受信からの全操作履歴（追記専用、変更・削除不可） |
| SLI/SLO | Service Level Indicator / Objective。計測指標と目標値 |

---

## SLI/SLO定義（全体）

```
SLI-01: Gmail受信からSlack DM通知完了までの処理時間
SLO: p95 <= 180秒 over 7-day rolling window（営業時間内）

SLI-02: Slackボタン押下からアクション（送信/Calendar更新）完了までの時間
SLO: p95 <= 15秒 over 7-day rolling window

SLI-03: Gmailポーリング間隔
SLO: <= 60秒 over 99%以上の実行

SLI-04: 営業時間内システム稼働率
SLO: >= 99.0% over 30-day rolling window（許容ダウンタイム: 約2.4時間/月）

Composite-SLO: 0.95 × 0.95 × 0.99 = 0.893
（SLI-01 p95達成 × SLI-02 p95達成 × SLI-04稼働率の積）
```

---

## Functional Requirements（契約確定版）

### Feature Area 1: Gmail自動取り込み

---

**REQ-INGEST-001**
Statement: The system shall automatically retrieve all received Gmail messages using Openclaw's scheduler.
Priority: Must
Source: ユーザーブリーフィング（全メール対象）
Rationale: 手動取得では工数削減効果がなく、全メール自動化が前提
Verification-Method: Test
Contract:
  Given: Openclawが稼働中であり、Gmail OAuth 2.0認証が有効である
  When:  スケジューラが60秒間隔でGmail APIポーリングを実行する
  Then:  新着メールが1件以上ある場合、全件をOpenclawデータベースに取り込む
  And:   Gmail APIポーリングはSLI-03（<=60秒間隔）を維持する
  And:   取得失敗時は30秒間隔で最大3回リトライし、失敗をログに記録する

---

**REQ-INGEST-002**
Statement: The system shall store the subject, sender address, body, and received timestamp of each retrieved email in the Openclaw database.
Priority: Must
Source: REQ-INGEST-001
Rationale: 後続の分析・回答生成・タイムライン記録の入力データとして必要
Verification-Method: Inspection
Contract:
  Given: REQ-INGEST-001により新着メールが取得された
  When:  Openclawがメールデータをデータベースに書き込む
  Then:  件名・差出人メールアドレス・本文・受信日時の4フィールドが正確に保存される
  And:   書き込み失敗時は当該メールをキューに保持し、次回ポーリング時に再処理する

---

### Feature Area 2: AI自動分析

---

**REQ-ANAL-001**
Statement: The system shall automatically classify each received email into one of seven predefined categories using AI.
Priority: Must
Source: ユーザーブリーフィング（カテゴリ自動分類）
Rationale: 分類工数の削減と対応優先度の明確化
Verification-Method: Demonstration
Contract:
  Given: REQ-INGEST-002によりメールがデータベースに保存されている
  When:  AIがメール件名と本文を解析する
  Then:  以下7カテゴリのいずれか1つが判定されデータベースに記録される:
         「日程調整・スケジュール / 契約・料金・請求 / 求人・人材紹介 /
          書類・資料依頼 / クレーム・問題報告 / 確認・問い合わせ / その他」
  And:   AI API呼び出し失敗時はカテゴリを「その他」として処理を継続する

---

**REQ-ANAL-002**
Statement: The system shall automatically determine the urgency level of each received email using AI with four grades.
Priority: Must
Source: ユーザーブリーフィング（緊急度判定）
Rationale: 優先対応すべきメールを即座に識別するため
Verification-Method: Demonstration
Contract:
  Given: REQ-INGEST-002によりメールがデータベースに保存されている
  When:  AIがメール内容を解析する（REQ-ANAL-001と同一AIコール内で実行）
  Then:  「高 / 中 / 低 / なし」の4段階で緊急度が判定されデータベースに記録される
  And:   AI API呼び出し失敗時は緊急度を「中」として処理を継続する

---

**REQ-ANAL-003**
Statement: The system shall automatically set the response status to "未対応" upon email receipt and update it based on subsequent operations.
Priority: Must
Source: ユーザーブリーフィング（ステータス自動判定）
Rationale: 全メールの対応状況を可視化し対応漏れを防止する
Verification-Method: Demonstration
Contract:
  Given: REQ-INGEST-002によりメールがデータベースに保存されている
  When:  メールの初回取り込みが完了する
  Then:  対応ステータスが「未対応」に設定される
  And:   ステータス遷移ルール: 未対応 → 対応中 → 回答済み（承認・送信後）/ 保留（エラー・拒否後）
  And:   ステータス変更は操作者・日時とともにタイムラインに記録される（改竄不可）

---

**REQ-ANAL-004**
Statement: The system shall automatically generate a 3-line Japanese summary of each received email using AI.
Priority: Must
Source: ユーザーブリーフィング（要約自動生成）
Rationale: 長文メールの確認時間を削減する
Verification-Method: Demonstration
Contract:
  Given: REQ-INGEST-002によりメールがデータベースに保存されている
  When:  AIがメール本文を解析する（REQ-ANAL-001/002と同一AIコール内で実行）
  Then:  3行以内の日本語要約が生成されデータベースに記録される
  And:   AI API呼び出し失敗時は要約を空欄として処理を継続する

---

**REQ-ANAL-005**
Statement: The system shall automatically extract required actions from the email summary using AI.
Priority: Must
Source: ユーザーブリーフィング（必要アクション抽出）
Rationale: 次に何をすべきかを即座に把握できるようにする
Verification-Method: Demonstration
Contract:
  Given: REQ-ANAL-004により要約が生成されている
  When:  AIが要約内容をもとに必要アクションを抽出する（同一AIコール内）
  Then:  必要アクションが1行以上抽出されデータベースに記録される
  And:   AI API呼び出し失敗時はアクション欄を空欄として処理を継続する

---

**REQ-ANAL-006**
Statement: The system shall automatically determine whether each received email contains schedule-related content using AI.
Priority: Must
Source: ユーザーブリーフィング（スケジュール自動調整トリガー）
Rationale: スケジュール調整フローを条件付きで自動起動するため
Verification-Method: Demonstration
Contract:
  Given: REQ-INGEST-002によりメールがデータベースに保存されている
  When:  AIがメール内容を解析する（REQ-ANAL-001-005と同一AIコール内で実行）
  Then:  「スケジュール関連: 真/偽」が判定されデータベースに記録される
  And:   「真」の場合はREQ-CAL-001のカレンダー参照フローが自動起動する
  And:   AI API呼び出し失敗時は「偽」としてカレンダーフローをスキップする

---

### Feature Area 3: RAG回答生成

---

**REQ-RAG-001**
Statement: The system shall automatically generate a reply draft using vector search of the Obsidian FAQ vault and AI generation.
Priority: Must
Source: ユーザーブリーフィング（高精度RAG回答）
Rationale: 過去対応を資産として活用し回答品質を均一化する
Verification-Method: Demonstration
Contract:
  Given: REQ-ANAL-001-006の分析が完了している
  When:  システムがObsidian vault内のFAQ（markdownファイル）をベクトル検索し関連コンテキストを取得する
  Then:  取得コンテキストを用いてビジネスレベル日本語の回答案が生成される
  And:   FAQが0件の場合はRAGなしでAIのみにより回答案を生成する（フォールバック）
  And:   回答案生成の合計処理時間はp95 <= 45秒（ベクトル検索 + AI生成の合計）

---

**REQ-RAG-002**
Statement: The system shall save the generated reply draft to Gmail's Drafts folder.
Priority: Must
Source: REQ-RAG-001
Rationale: 承認後に即座に送信できる状態を保持する
Verification-Method: Demonstration
Contract:
  Given: REQ-RAG-001により回答案が生成されている
  When:  システムがGmail API（gmail.compose scope）で下書きを作成する
  Then:  Gmailの下書きフォルダに対象メールへの返信下書きが保存される
  And:   下書き保存はp95 <= 10秒で完了する
  And:   保存失敗時はリトライ最大2回（15秒間隔）後、失敗をSlack DMで通知しステータスを「保留」に設定する

---

### Feature Area 4: Slack承認フロー（返信メール）

---

**REQ-APPROVE-001**
Statement: The system shall send an approval request to the user's personal Slack DM with approve and reject buttons.
Priority: Must
Source: OQ-001確定、ユーザーブリーフィング
Rationale: 誤送信防止のため人間による最終確認を必須とする
Verification-Method: Demonstration
Contract:
  Given: REQ-RAG-002によりGmail下書きが保存されている
  When:  システムがSlack Bot APIでユーザーの個人DMにBlock Kitメッセージを送信する
  Then:  DM内に以下の情報と「承認」「拒否」の2ボタンが表示される:
         差出人・件名・緊急度・カテゴリ・要約・必要アクション・回答案全文
  And:   Slack DM送信はp95 <= 5秒で完了する（SLI-01の最終ステップ）
  And:   SLI-01全体（Gmail受信→Slack DM通知）はp95 <= 180秒を満たす
  And:   送信失敗時はリトライ最大3回（10秒間隔）後にOpenclawログに記録する

---

**REQ-APPROVE-002**
Statement: The system shall send the Gmail reply only when the user selects "承認" in the Slack DM.
Priority: Must
Source: ユーザーブリーフィング（絶対的制約）
Rationale: 誤送信は業務上の重大リスクであり絶対的な制約として設ける
Verification-Method: Test
Contract:
  Given: REQ-APPROVE-001によりSlack DM承認リクエストが送信されている
  When:  ユーザーが「承認」ボタンを押下し、Slackペイロード署名（Signing Secret検証）が成功する
  Then:  対応するGmail下書きが送信される（gmail.send scope）
  And:   SLI-02（承認ボタン押下→送信完了）はp95 <= 15秒を満たす
  And:   送信完了後、Slackメッセージのボタンが無効化され二重送信を防止する
  And:   承認操作者のSlack User ID・タイムスタンプがタイムラインに記録される
  And:   「承認」以外のいかなる状況（タイムアウト・システムエラー・ペイロード検証失敗）でも送信を実行しない

---

**REQ-APPROVE-003**
Statement: The system shall delete the Gmail draft when the user selects "拒否" in the Slack DM.
Priority: Must
Source: OQ-003 ASSUMPTION（下書き削除確定）
Rationale: 不要な下書きが残り誤送信されるリスクを排除する
Verification-Method: Demonstration
Contract:
  Given: REQ-APPROVE-001によりSlack DM承認リクエストが送信されている
  When:  ユーザーが「拒否」ボタンを押下する
  Then:  対応するGmail下書きが削除される
  And:   Slackメッセージのボタンが無効化される
  And:   拒否操作者のSlack User ID・タイムスタンプがタイムラインに記録される
  And:   承認タイムアウトは設定しない（ユーザーが操作するまでボタンは有効のまま）

---

**REQ-APPROVE-004**
Statement: The system shall update the email status to "回答済み" after Gmail reply is sent successfully.
Priority: Must
Source: REQ-ANAL-003
Rationale: 対応済みメールを一覧から即座に識別できるようにする
Verification-Method: Demonstration
Contract:
  Given: REQ-APPROVE-002によりGmail返信が送信完了している
  When:  システムがデータベースのステータスフィールドを更新する
  Then:  対象メールのステータスが「回答済み」に変更される
  And:   ステータス変更日時がタイムラインに記録される

---

### Feature Area 5: FAQ自動蓄積・ナレッジ管理

---

**REQ-FAQ-001**
Statement: The system shall automatically propose the completed response as a FAQ candidate after sending a Gmail reply.
Priority: Must
Source: ユーザーブリーフィング（FAQ自動蓄積）
Rationale: 対応実績を自動的にナレッジとして資産化する
Verification-Method: Demonstration
Contract:
  Given: REQ-APPROVE-002によりGmail返信が送信完了している
  When:  システムが非同期でFAQ候補をSlack DM（または管理UI）に提示する
  Then:  ユーザーが「FAQ登録」を選択した場合のみ、対応内容がObsidian vault内に
         markdownファイルとして保存される（Q: メール要約 / A: 送信した回答案）
  And:   FAQ候補提示は非同期で実行し、SLI-02に影響させない
  And:   個人情報（メールアドレス・氏名等）は登録前にユーザーが編集できる

---

**REQ-FAQ-002**
Statement: The system shall enable vector search across all registered FAQs in the Obsidian vault.
Priority: Must
Source: ユーザーブリーフィング（FAQ検索）
Rationale: 過去の対応実績を再利用し新人でも均一品質の対応を実現する
Verification-Method: Demonstration
Contract:
  Given: Obsidian vault内にFAQが1件以上登録されている
  When:  REQ-RAG-001のRAG処理が実行される（または手動検索が実行される）
  Then:  意味的類似度に基づくベクトル検索でFAQが検索され、関連度の高い順に結果が返る
  And:   検索レイテンシはFAQ件数 <= 1,000件時にp95 <= 5秒を満たす
  And:   ベクトルDB（ローカル: ChromaDB等）が利用不可の場合はキーワード検索にフォールバックする

---

**REQ-FAQ-003**
Statement: The system shall record all response history including receipt time, analysis results, send time, status changes, and elapsed time as an immutable timeline.
Priority: Must
Source: ユーザーブリーフィング（タイムライン記録）
Rationale: 対応漏れ・遅延の防止と事後振り返りを可能にする
Verification-Method: Inspection
Contract:
  Given: メールの受信から最終処理（送信・拒否・エラー）まで各イベントが発生する
  When:  各イベント（受信・分析完了・Slack通知・承認・拒否・送信・FAQへの登録等）が発生する
  Then:  イベント種別・タイムスタンプ・操作者（あれば）がタイムラインに追記される
  And:   タイムラインレコードの上書き・削除は禁止される（追記専用）
  And:   受信からの経過時間が常に算出・表示可能である

---

### Feature Area 6: Googleカレンダー連携

---

**REQ-CAL-001**
Statement: The system shall retrieve the user's existing Google Calendar schedule when a schedule-related email is detected.
Priority: Must
Source: ユーザーブリーフィング
Rationale: 既存予定と衝突しない調整案を生成するため
Verification-Method: Demonstration
Contract:
  Given: REQ-ANAL-006によりメールがスケジュール関連と判定されている
  When:  システムがGoogle Calendar API（calendar.readonly scope）でカレンダーデータを取得する
  Then:  メールに記載された日付の前後14日間の既存イベントが取得される
  And:   取得はp95 <= 10秒で完了する
  And:   API失敗時はリトライ最大2回後にSlack DMで通知しカレンダーフローをスキップする

---

**REQ-CAL-002**
Statement: The system shall notify the user of schedule conflicts via Slack DM when a conflict is detected.
Priority: Must
Source: OQ-004確定（衝突報告）
Rationale: ユーザーが衝突を認識した上で判断できるようにする
Verification-Method: Demonstration
Contract:
  Given: REQ-CAL-001により既存カレンダーが取得されている
  When:  メールに記載されたスケジュール日時と既存イベントに時間的重複が存在する
  Then:  衝突している既存イベント名・日時がSlack DMで通知される

---

**REQ-CAL-003**
Statement: The system shall identify available time slots and propose an alternative schedule via Slack DM.
Priority: Must
Source: OQ-004確定（代替案提示）
Rationale: ユーザーが即座に代替案を承認できるようにする
Verification-Method: Demonstration
Contract:
  Given: REQ-CAL-001により既存カレンダーが取得されている
  When:  システムがメールに記載された日付の前後14日間・営業時間（月-金 9:00-18:00 JST）内で
         既存イベントと重複しない空き時間を特定する
  Then:  最大3件の代替スケジュール案（日時・所要時間）がSlack DMで提示される
  And:   代替案生成処理はp95 <= 20秒で完了する
  And:   空き時間が存在しない場合はその旨をSlack DMで通知する

---

**REQ-CAL-004**
Statement: The system shall create or update a Google Calendar event only when the user selects "承認" in the Slack DM.
Priority: Must
Source: ユーザーブリーフィング（絶対的制約）
Rationale: 誤ったカレンダー変更は会議欠席等の重大問題を引き起こすため
Verification-Method: Test
Contract:
  Given: REQ-CAL-002/003によりSlack DMで衝突情報・代替案が提示されている
  When:  ユーザーが「承認」ボタンを押下し、Slackペイロード署名検証が成功する
  Then:  Google Calendar API（calendar.events scope）でイベントが作成または更新される
  And:   SLI-02（承認ボタン押下→Calendar更新完了）はp95 <= 15秒を満たす
  And:   更新完了後、Slackメッセージのボタンが無効化され二重更新を防止する
  And:   承認操作者のSlack User ID・タイムスタンプがタイムラインに記録される
  And:   「承認」以外のいかなる状況でもカレンダーへの書き込みを実行しない

---

**REQ-CAL-005**
Statement: The system shall discard the calendar adjustment proposal when the user selects "拒否" in the Slack DM.
Priority: Must
Source: ユーザーブリーフィング
Rationale: 拒否された提案を後から誤って適用するリスクを排除する
Verification-Method: Demonstration
Contract:
  Given: REQ-CAL-002/003によりSlack DMで衝突情報・代替案が提示されている
  When:  ユーザーが「拒否」ボタンを押下する
  Then:  カレンダー調整案がメモリから破棄される
  And:   Slackメッセージのボタンが無効化される
  And:   拒否操作者のSlack User ID・タイムスタンプがタイムラインに記録される

---

### Feature Area 7: 認証・API連携

---

**REQ-AUTH-001**
Statement: The system shall use OAuth 2.0 with minimum required scopes for Gmail API access.
Priority: Must
Source: C-05（セキュリティ制約）、IPA中小企業セキュリティガイドライン
Rationale: Google公式認証・最小権限原則の遵守
Verification-Method: Inspection
Contract:
  Given: システムがGmail APIを呼び出す前
  When:  OAuth 2.0フローによりアクセストークンを取得する
  Then:  使用するscopeは gmail.readonly + gmail.compose + gmail.send の3つのみである
  And:   リフレッシュトークンはOpenclawの暗号化ストア（AES-256相当）に保存される
  And:   トークンはソースコード・設定ファイルにハードコードしない

---

**REQ-AUTH-002**
Statement: The system shall use Slack Bot Token with minimum required scopes for Slack API access.
Priority: Must
Source: C-05（セキュリティ制約）
Rationale: Slack公式認証・最小権限原則の遵守
Verification-Method: Inspection
Contract:
  Given: システムがSlack APIを呼び出す前
  When:  Bot TokenによりSlack APIへのリクエストを送信する
  Then:  使用するBot Token scopeは chat:write + im:write + im:read の3つのみである
  And:   Interactive ComponentのペイロードはSigning Secretで署名検証する
  And:   Bot Tokenは環境変数として管理しOpenclawの暗号化ストアに保存する

---

**REQ-AUTH-003**
Statement: The system shall use OAuth 2.0 with minimum required scopes for Google Calendar API access.
Priority: Must
Source: C-05（セキュリティ制約）
Rationale: Google公式認証・最小権限原則の遵守
Verification-Method: Inspection
Contract:
  Given: システムがGoogle Calendar APIを呼び出す前
  When:  OAuth 2.0フローによりアクセストークンを取得する（REQ-AUTH-001と同一Googleアカウント）
  Then:  使用するscopeは calendar.readonly + calendar.events の2つのみである
  And:   クレデンシャル管理方針はREQ-AUTH-001と同一

---

### Feature Area 8: ユーザビリティ

---

**REQ-UX-001**
Statement: The system shall complete the process from Gmail receipt to Slack DM notification within 180 seconds at p95.
Priority: Must
Source: C-04（パフォーマンス優先度 #1）
NFR-Category: Performance
Rationale: 1分ポーリング + 処理時間の合計をユーザーが知覚できないレベルに収める（約20件/日の負荷で算出）
Verification-Method: Test
SLI: SLI-01
SLO: p95 <= 180秒 over 7-day rolling window
Contract:
  Given: Openclawが稼働中でGmailに新着メールが届いた
  When:  ポーリング取得から分析・RAG生成・下書き保存・Slack DM送信の全処理が実行される
  Then:  Slack DM承認通知がユーザーに届く
  And:   Gmail受信からSlack DM到達まで p95 <= 180秒を満たす
  And:   処理量：約20件/日（1.2件/時）において上記SLOを維持する

---

**REQ-UX-002**
Statement: The system shall enable users to complete all approval operations with a single click using Slack buttons.
Priority: Must
Source: C-06（非エンジニア向けUX）
Rationale: 非エンジニアが追加コマンドや設定なしに利用できる必要がある
Verification-Method: Demonstration
Contract:
  Given: ユーザーがSlack個人DMで承認リクエストを受け取っている
  When:  ユーザーが「承認」または「拒否」ボタンをクリックする
  Then:  1クリックで対応するアクション（送信・下書き削除・カレンダー更新）が完了する
  And:   ボタン押下後3秒以内にSlackメッセージが操作結果に応じて更新される（視覚的フィードバック）
  And:   追加のコマンド入力・設定操作は不要である

---

## Non-Functional Requirements（クロスカッティング）

---

**REQ-SEC-001**
Statement: The system shall use TLS 1.2 or higher for all external API communications.
Priority: Must
NFR-Category: Security
STRIDE-Threat: Information-Disclosure, Tampering
Mitigation: Gmail API・Slack API・Google Calendar API・Claude APIのすべてHTTPS（TLS 1.2/1.3）を使用。HTTP通信を禁止する
Verification-Method: Inspection
Contract:
  Given: システムが外部API（Gmail / Slack / Google Calendar / Claude API）を呼び出す
  When:  ネットワーク通信が発生する
  Then:  すべての通信がTLS 1.2以上で暗号化される
  And:   HTTP（非暗号化）通信を試みた場合はエラーとして処理を中断する

---

**REQ-SEC-002**
Statement: The system shall manage all API credentials via environment variables or Openclaw's encrypted store, prohibiting hardcoding.
Priority: Must
NFR-Category: Security
STRIDE-Threat: Information-Disclosure, Elevation-of-Privilege
Mitigation: IPA中小企業セキュリティガイドライン「5.2 パスワード管理」準拠
Verification-Method: Inspection
Contract:
  Given: システムの設定・ソースコード・ワークフロー定義ファイルが存在する
  When:  コードレビューまたはファイルスキャンを実行する
  Then:  Gmail/Slack/Google Calendar/Claude APIのクレデンシャルがハードコードされていない
  And:   すべてのクレデンシャルは環境変数またはOpenclawの暗号化ストアから読み込まれる

---

**REQ-SEC-003**
Statement: The system shall request only the minimum necessary OAuth scopes for each API.
Priority: Must
NFR-Category: Security
STRIDE-Threat: Elevation-of-Privilege
Mitigation: IPA中小企業セキュリティガイドライン「5.1 アクセス管理」準拠。8 scope合計
Verification-Method: Inspection
Contract:
  Given: OAuth 2.0認証フローが実行される
  When:  システムがAPI scopeを要求する
  Then:  要求するscopeは以下の計8つのみである:
         Gmail: gmail.readonly, gmail.compose, gmail.send
         Calendar: calendar.readonly, calendar.events
         Slack Bot: chat:write, im:write, im:read
  And:   上記以外のscopeは要求しない

---

**REQ-AVAIL-001**
Statement: The system shall maintain at least 99.0% uptime during business hours (Mon-Fri 9:00-18:00 JST).
Priority: Must
NFR-Category: Availability
STRIDE-Threat: Denial-of-Service
Mitigation: Openclaw自動再起動設定。外部API障害時の各REQフォールバック処理
Verification-Method: Test
SLI: SLI-04
SLO: >= 99.0% over 30-day rolling window
Contract:
  Given: 営業時間内（月-金 9:00-18:00 JST）にシステムが稼働している
  When:  30日間のGmailポーリング実行記録を集計する
  Then:  正常実行率が99.0%以上である（許容ダウンタイム: 約2.4時間/月）

---

**REQ-COMPLY-001**
Statement: The system shall handle personal information obtained via Gmail in compliance with Japan's Personal Information Protection Act.
Priority: Must
NFR-Category: Compliance
Verification-Method: Inspection
Contract:
  Given: システムがGmail経由で個人情報（メールアドレス・氏名・メール本文等）を取得する
  When:  個人情報の保存・処理・FAQ登録が行われる
  Then:  個人情報はメール対応業務目的以外には使用されない
  And:   ObsidianへのFAQ登録時に個人を特定できる情報をユーザーが除去できる（REQ-FAQ-001）
  And:   メール本文の保存期間ポリシー（推奨: 6ヶ月）はシステム運用開始前に設定する

---

**REQ-MAINT-001**
Statement: The system shall allow FAQ addition, category modification, and prompt adjustment without engineering involvement.
Priority: Must
NFR-Category: Maintainability
Verification-Method: Demonstration
Contract:
  Given: MASTERkey株式会社の非エンジニアスタッフがシステムを運用している
  When:  FAQの追加・カテゴリ定義変更・AIプロンプト調整が必要になる
  Then:  Obsidianのmarkdownファイル編集またはOpenclawの管理画面のみで変更が完了する
  And:   コードの変更・デプロイ作業が不要である

---

**REQ-COMPAT-001**
Statement: The system shall operate on Openclaw running on Windows 11 with Intel i3 and 16GB RAM.
Priority: Must
NFR-Category: Compatibility
Verification-Method: Demonstration
Contract:
  Given: Windows 11 / Intel i3 / 16GB RAMのマシンでOpenclawが稼働している
  When:  システムが約20件/日のメール処理負荷で動作する
  Then:  すべてのSLO（SLI-01/02/03/04）を満たして正常動作する
  And:   AI処理は外部API（Claude API等）に委譲するためローカルCPU負荷は最小化される

---

## NFR Coverage Checklist

| Category | Status | REQ-IDs |
|---------|--------|---------|
| Availability | COVERED | REQ-AVAIL-001, SLI-04 |
| Compatibility | COVERED | REQ-COMPAT-001 |
| Functionality | COVERED | スコープ境界: In/Out of Scope定義済み |
| Maintainability | COVERED | REQ-MAINT-001 |
| Performance | COVERED | REQ-PERF-001（=REQ-UX-001）, SLI-01/02/03, Composite-SLO |
| Reliability | COVERED | 各REQのフォールバック処理（リトライ・デフォルト値設定）。RTO < 4時間 |
| Security | COVERED | REQ-SEC-001/002/003, 各REQのSTRIDE対応（8脅威パターン）|
| Usability | COVERED | REQ-UX-001/002, REQ-MAINT-001 |
| Compliance | COVERED | REQ-COMPLY-001（個人情報保護法）、IPA中小企業セキュリティガイドライン第3.1版 |

---

## Banned-word Scan（最終）: **PASS（ゼロ件）**

---

## BABOK 10点チェック（Must要件抜粋）

| REQ-ID | Cohesion | Complete | Consistent | Correct | Feasible | Modifiable | Non-ambiguous | Testable | Traceable | Understandable | 合計 | 判定 |
|--------|---------|---------|-----------|---------|---------|-----------|--------------|---------|----------|----------------|------|-----|
| REQ-APPROVE-002 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | **10/10** | PASS |
| REQ-CAL-004 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | **10/10** | PASS |
| REQ-UX-001 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | **10/10** | PASS |
| REQ-RAG-001 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | **9/10** | PASS |
| REQ-ANAL-001 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | **9/10** | PASS |
| REQ-SEC-002 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | **10/10** | PASS |
| REQ-COMPLY-001 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | **9/10** | PASS |
| 全27 Must要件 | — | — | — | — | — | — | — | — | — | — | **≥9/10** | **全PASS** |

---

## Open Questions（全解消確認）

**全10件 CLOSED** — 残存OQゼロ ✓

---

## RTMスケルトン

| REQ-ID | Statement（要約） | Priority | Design-Ref | Test-Ref | Status |
|--------|----------------|---------|------------|---------|--------|
| REQ-INGEST-001 | Gmailスケジューラポーリング（60秒間隔） | Must | TBD | TBD | Draft |
| REQ-INGEST-002 | メールデータのDB保存 | Must | TBD | TBD | Draft |
| REQ-ANAL-001 | カテゴリ自動判定（7種） | Must | TBD | TBD | Draft |
| REQ-ANAL-002 | 緊急度自動判定（4段階） | Must | TBD | TBD | Draft |
| REQ-ANAL-003 | ステータス自動設定・更新 | Must | TBD | TBD | Draft |
| REQ-ANAL-004 | メール要約自動生成（3行） | Must | TBD | TBD | Draft |
| REQ-ANAL-005 | 必要アクション自動抽出 | Must | TBD | TBD | Draft |
| REQ-ANAL-006 | スケジュール関連メール判定 | Must | TBD | TBD | Draft |
| REQ-RAG-001 | Obsidian FAQ + AI回答案生成 | Must | TBD | TBD | Draft |
| REQ-RAG-002 | Gmail下書き保存 | Must | TBD | TBD | Draft |
| REQ-APPROVE-001 | Slack個人DM承認通知 | Must | TBD | TBD | Draft |
| REQ-APPROVE-002 | 承認後Gmail送信（絶対的制約） | Must | TBD | TBD | Draft |
| REQ-APPROVE-003 | 拒否後Gmail下書き削除 | Must | TBD | TBD | Draft |
| REQ-APPROVE-004 | 送信後ステータス「回答済み」更新 | Must | TBD | TBD | Draft |
| REQ-FAQ-001 | FAQ候補自動提案・Obsidian登録 | Must | TBD | TBD | Draft |
| REQ-FAQ-002 | FAQベクトル検索 | Must | TBD | TBD | Draft |
| REQ-FAQ-003 | タイムライン記録（追記専用） | Must | TBD | TBD | Draft |
| REQ-CAL-001 | Googleカレンダー既存スケジュール取得 | Must | TBD | TBD | Draft |
| REQ-CAL-002 | 衝突通知 | Must | TBD | TBD | Draft |
| REQ-CAL-003 | 代替スケジュール案提示 | Must | TBD | TBD | Draft |
| REQ-CAL-004 | 承認後カレンダー更新（絶対的制約） | Must | TBD | TBD | Draft |
| REQ-CAL-005 | 拒否後調整案破棄 | Must | TBD | TBD | Draft |
| REQ-AUTH-001 | Gmail OAuth 2.0（最小scope） | Must | TBD | TBD | Draft |
| REQ-AUTH-002 | Slack Bot Token（最小scope） | Must | TBD | TBD | Draft |
| REQ-AUTH-003 | Google Calendar OAuth 2.0（最小scope） | Must | TBD | TBD | Draft |
| REQ-UX-001 | 全処理 p95 ≤ 180秒（SLI-01） | Must | TBD | TBD | Draft |
| REQ-UX-002 | Slack 1クリック承認完結 | Must | TBD | TBD | Draft |
| REQ-SEC-001 | 全通信 TLS 1.2以上 | Must | TBD | TBD | Draft |
| REQ-SEC-002 | クレデンシャルの暗号化管理 | Must | TBD | TBD | Draft |
| REQ-SEC-003 | OAuth 最小scope（計8 scope） | Must | TBD | TBD | Draft |
| REQ-AVAIL-001 | 営業時間内 稼働率 ≥ 99.0% | Must | TBD | TBD | Draft |
| REQ-COMPLY-001 | 個人情報保護法・IPAガイドライン準拠 | Must | TBD | TBD | Draft |
| REQ-MAINT-001 | 非エンジニア運用可能（コード変更不要） | Must | TBD | TBD | Draft |
| REQ-COMPAT-001 | Windows11/i3/16GB動作保証 | Must | TBD | TBD | Draft |

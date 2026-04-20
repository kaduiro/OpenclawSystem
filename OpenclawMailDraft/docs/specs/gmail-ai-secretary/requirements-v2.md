# Contract Requirements Document v2 (NFR・セキュリティ層): gmail-ai-secretary

Created: 2026-04-19 | Status: Draft | Version: 2.0
Policy: C Pass 2 | Banned-word scan: BLOCK（Pass 2以降）
Base document: requirements-v1.md v1.1

---

## Pass 2 方針

v1コンテンツを変更せず、各機能要件にNFRアノテーションを追記する。
クロスカッティングNFRは末尾の「Non-Functional Requirements」セクションに追加する。

---

## OQ全解消サマリー（Pass 2確定）

| OQ-ID | 確定内容 |
|-------|---------|
| OQ-007 | 返信文体: ビジネスレベル日本語（敬語・丁寧語、署名フォーマットはPass 3で定義） |
| OQ-009 | FAQデータなし。初期登録ゼロからスタート。保存先: Obsidianローカル vault（markdownファイル）|
| OQ-010 | カテゴリ未定義 → 汎用7カテゴリを採用（下記定義） |

**汎用カテゴリ定義（人材派遣業高適合・OQ-010確定値）**
```
1. 日程調整・スケジュール
2. 契約・料金・請求
3. 求人・人材紹介
4. 書類・資料依頼
5. クレーム・問題報告
6. 確認・問い合わせ
7. その他
```

**Obsidian連携アーキテクチャ方針（OQ-009より）**
```
FAQはObsidianのローカルvault（markdownファイル）として保存する。
RAGはObsidian vaultをインデックス化しベクトル検索を実行する。
ベクトルDBはローカル（ChromaDB等）またはOpenclawの組み込み機能を使用する。
設計フェーズ（Pass 4）でプラットフォーム選定と具体的な実装方式を確定する。
```

---

## SLI/SLO/SLA 全体定義

### パイプライン処理時間（ユーザー体験の核心）

```
SLI-01: Gmail受信からSlack DM通知完了までの処理時間
SLI定義: Gmail APIポーリングで取得したメールがSlack DM承認通知として送信完了するまでの秒数
SLO: p95 <= 180秒 (3分) over 7-day rolling window (営業時間内: 月-金 9:00-18:00 JST)
SLA: N/A (社内システム)

SLI-02: Slackボタン操作から後続アクション（送信/カレンダー更新）完了までの時間
SLI定義: Slackで「承認」ボタンが押下されてからGmail送信またはCalendar更新が完了するまでの秒数
SLO: p95 <= 15秒 over 7-day rolling window
SLA: N/A

SLI-03: Gmail APIポーリング間隔
SLI定義: 連続する2回のGmail取得実行の間隔（秒）
SLO: <= 60秒 (1分間隔) 99%以上の実行で維持 over 7-day rolling window
SLA: N/A

Composite-SLO (SLI-01 × SLI-02 × SLI-03):
= 0.95 × 0.95 × 0.99 = 0.893 (エンドツーエンドの89.3%達成率)
```

### 可用性

```
SLI-04: システム稼働率
SLI定義: 営業時間内(月-金 9:00-18:00 JST)にGmailポーリングが正常実行されている時間の割合
SLO: >= 99.0% over 30-day rolling window
許容ダウンタイム: 月あたり約2.4時間
SLA: N/A
```

---

## Functional Requirements v2（NFRアノテーション追加）

### Feature Area 1: Gmail自動取り込み

---

**REQ-INGEST-001 v2**
Statement: システムはOpenclawのスケジューラを使用してGmailの受信メールを定期的に自動取得しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Test
---
Performance-Note: SLI-03準拠。ポーリング間隔 <= 60秒。Gmail APIのクォータ上限（1日1,000,000,000ユニット）を超えないこと
Security-Note: STRIDE-Threat: Information-Disclosure, Tampering
  → Google OAuth 2.0 scope: gmail.readonly のみ（書き込み権限を付与しない）
  → アクセストークンはOpenclawの暗号化ストア（AES-256相当）に保存する
  → メール本文はワークフロー処理中のみ保持し、ログに平文で記録しない
Availability-Note: SLI-04準拠。ポーリング失敗時はOpenclawが自動リトライ（最大3回、30秒間隔）

---

**REQ-INGEST-002 v2**
Statement: システムは取得した受信メールの件名・差出人・本文・受信日時をOpenclawのデータベースに記録しなければならない。
Priority: Must | Source: REQ-INGEST-001 | Verification-Method: Inspection
---
Performance-Note: データベース書き込みはREQ-INGEST-001のポーリング処理内で完結すること（SLI-01の一部）
Security-Note: STRIDE-Threat: Information-Disclosure
  → データベースレコードのアクセス制御: Openclawの認証済みユーザーのみ参照可能
  → メール本文は個人情報（PII）を含む可能性あり。保存期間ポリシーをPass 3で定義する
Availability-Note: 書き込み失敗時は対象メールをキューに保持し、次回ポーリング時に再処理する

---

### Feature Area 2: AI自動分析

---

**REQ-ANAL-001 v2**
Statement: システムは受信メールを取得後にAIでカテゴリを自動判定し、データベースに記録しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: カテゴリ判定はSLI-01処理時間内で完結すること（AI API呼び出し p95 <= 10秒）
Security-Note: STRIDE-Threat: Information-Disclosure
  → メール本文を外部AI API（Claude API等）に送信する際はHTTPS通信を使用する
  → 外部AI APIのデータ保持ポリシーを確認しPass 3で記録する（Anthropic: 30日間保持なし）
Availability-Note: AI API呼び出し失敗時はカテゴリを「その他」にデフォルト設定し処理を継続する

---

**REQ-ANAL-002 v2**
Statement: システムは受信メールの内容をAIで解析し、緊急度を4段階（高/中/低/なし）で自動判定しデータベースに記録しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: REQ-ANAL-001と同一AIコール内で判定し追加レイテンシゼロを目標とする
Security-Note: STRIDE-Threat: Information-Disclosure（REQ-ANAL-001と同様）
  → 緊急度判定プロンプトにはメール本文の最小必要部分のみを含める（過剰な情報送信を避ける）
Availability-Note: AI API失敗時は緊急度を「中」にデフォルト設定し処理を継続する

---

**REQ-ANAL-003 v2**
Statement: システムは受信メールの対応ステータスを「未対応」に自動設定し、以降の操作に応じて更新しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: ステータス更新はデータベース書き込みのみ（AI API不要）。p95 <= 2秒
Security-Note: STRIDE-Threat: Tampering
  → ステータス変更の操作者・日時をタイムラインに記録する（監査トレーサビリティ）
  → 「承認」「拒否」以外の経路でのステータス変更は許可しない（手動変更はOut of Scope）
Availability-Note: N/A（データベース書き込みと同一トランザクション）

---

**REQ-ANAL-004 v2**
Statement: システムは受信メールの要点をAIで自動要約し、データベースに記録しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: REQ-ANAL-001/002と同一AIコール内で要約を生成し追加レイテンシゼロを目標とする
Security-Note: STRIDE-Threat: Information-Disclosure（REQ-ANAL-001と同様）
Availability-Note: AI API失敗時は要約を空欄として処理を継続する（致命的エラーとしない）

---

**REQ-ANAL-005 v2**
Statement: システムはメール要約をもとに必要なアクションをAIで自動抽出し、データベースに記録しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: REQ-ANAL-001-004と同一AIコール内で処理する（コール数最小化）
Security-Note: STRIDE-Threat: Information-Disclosure（REQ-ANAL-001と同様）
Availability-Note: AI API失敗時はアクション項目を空欄として処理を継続する

---

**REQ-ANAL-006 v2**
Statement: システムは受信メールにスケジュール変更または追加に関する内容が含まれるかをAIで自動判定しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: REQ-ANAL-001-005と同一AIコール内で判定する（コール数最小化）
Security-Note: STRIDE-Threat: Information-Disclosure（REQ-ANAL-001と同様）
Availability-Note: AI API失敗時はスケジュール判定を「非スケジュール」にデフォルト設定する

---

### Feature Area 3: RAG回答生成

---

**REQ-RAG-001 v2**
Statement: システムはFAQデータベース（Obsidian vault）と登録マニュアルをベクトル検索し、受信メールに最適な回答案を自動生成しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: ベクトル検索 + 回答生成の合計 p95 <= 45秒。Obsidian vault初期サイズ: 0件（増加に伴いインデックス更新時間を監視する）
Security-Note: STRIDE-Threat: Information-Disclosure, Tampering
  → Obsidian vault（FAQ markdownファイル）はローカルに保存し、外部クラウドへの自動同期を無効にする
  → 回答案生成時に外部AI APIに送信されるコンテキスト（メール本文 + FAQ内容）はHTTPS通信のみ
  → 生成された回答案はGmail下書きとして保存するまでメモリ内のみに保持する
Availability-Note: FAQデータがゼロ件の場合でもAIのみで回答案を生成し処理を継続する（RAGなしフォールバック）
  SLI: FAQ件数0件時のフォールバック成功率 >= 95%

---

**REQ-RAG-002 v2**
Statement: システムは生成した回答案をGmailのドラフトフォルダに保存しなければならない。
Priority: Must | Source: REQ-RAG-001 | Verification-Method: Demonstration
---
Performance-Note: Gmail下書き保存 p95 <= 10秒（Gmail API write操作）
Security-Note: STRIDE-Threat: Tampering, Information-Disclosure
  → Gmail API scope: gmail.compose（送信権限は別scope。最小権限原則）
  → 下書き保存失敗時はSlack通知を中断し、エラーをタイムラインに記録する
Availability-Note: Gmail API失敗時はリトライ最大2回（15秒間隔）後にエラーをSlack DMで通知する

---

### Feature Area 4: Slack承認フロー（返信メール）

---

**REQ-APPROVE-001 v2**
Statement: システムは生成した回答案の内容をSlack個人DMでユーザーに通知し、「承認」「拒否」ボタンを提示しなければならない。
Priority: Must | Source: OQ-001 | Verification-Method: Demonstration
---
Performance-Note: Slack DM送信 p95 <= 5秒（Slack API call単体）。SLI-01の最終ステップ
Security-Note: STRIDE-Threat: Spoofing, Information-Disclosure
  → Slack Bot Token（Bot Token Scope: chat:write, im:write）を使用する
  → Bot Tokenは環境変数として管理し、Openclawの暗号化ストアに保存する
  → Slack DMの受信者はメール担当者のSlack User IDに限定する（不特定チャンネルへの誤送信防止）
  → Slackメッセージには回答案の全文を表示する（ユーザーが内容を確認した上で承認できるようにする）
Availability-Note: Slack API失敗時はリトライ最大3回（10秒間隔）後にエラーをOpenclawのログに記録する

---

**REQ-APPROVE-002 v2**
Statement: システムはSlackで「承認」が選択された時のみGmailの返信を送信しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Test
---
Performance-Note: SLI-02準拠。承認ボタン押下からGmail送信完了まで p95 <= 15秒
Security-Note: STRIDE-Threat: Spoofing, Repudiation, Elevation-of-Privilege
  → Slackのinteractive component（Block Kit）のペイロード署名（Slack Signing Secret）を検証する
  → 承認操作者のSlack User IDをタイムラインに記録する（誰が承認したかの監査証跡）
  → 承認済みメールの二重送信防止: 送信完了後は対応するSlackメッセージのボタンを無効化する
Availability-Note: Gmail送信失敗時はリトライ最大2回後、失敗をSlack DMで通知しステータスを「保留」に設定する

---

**REQ-APPROVE-003 v2**
Statement: システムはSlackで「拒否」が選択された時に対象のGmail下書きを削除しなければならない。
Priority: Must | Source: OQ-003 ASSUMPTION | Verification-Method: Demonstration
---
Performance-Note: Gmail下書き削除 p95 <= 10秒
Security-Note: STRIDE-Threat: Repudiation
  → 拒否操作者のSlack User IDとタイムスタンプをタイムラインに記録する
Availability-Note: 下書き削除失敗時はステータスを「保留」に設定し、エラーをSlack DMで通知する

---

**REQ-APPROVE-004 v2**
Statement: システムは「承認」によりメール送信後にメールのステータスを「回答済み」に更新しなければならない。
Priority: Must | Source: REQ-ANAL-003 | Verification-Method: Demonstration
---
Performance-Note: ステータス更新はGmail送信と同一トランザクションで実行する
Security-Note: STRIDE-Threat: Tampering（REQ-ANAL-003と同様）
Availability-Note: N/A

---

### Feature Area 5: FAQ自動蓄積・ナレッジ管理

---

**REQ-FAQ-001 v2**
Statement: システムはメール送信完了後に当該の対応をFAQ候補として自動提案しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: FAQ候補提案はメール送信完了後の非同期処理で実行する（SLI-02に影響させない）
Security-Note: STRIDE-Threat: Information-Disclosure
  → FAQ候補に含まれる個人情報（名前・メールアドレス等）は登録前にユーザーが編集できる仕組みを設ける
  → Obsidian vaultはローカルに保存し、外部クラウドへの自動同期を無効にする
Availability-Note: FAQ候補提案失敗は非致命的エラーとして扱い、メイン処理に影響させない

---

**REQ-FAQ-002 v2**
Statement: システムは登録されたFAQをベクトル検索で横断的に検索できる機能を提供しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: ベクトル検索のレイテンシ p95 <= 5秒（FAQ件数 <= 1,000件時）。件数増加時の性能劣化を監視する
Security-Note: STRIDE-Threat: Information-Disclosure
  → ベクトルDB（ローカル: ChromaDB等）のデータファイルへのアクセス権を Openclawプロセスユーザーのみに制限する
Availability-Note: ベクトルDB利用不可時はキーワード検索にフォールバックする

---

**REQ-FAQ-003 v2**
Statement: システムは各メールスレッドの対応履歴（受信日時・分析結果・送信日時・ステータス変更履歴・経過時間）をタイムラインとして記録しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Inspection
---
Performance-Note: タイムライン書き込みは各イベント発生と同時に実行する（非同期OK）
Security-Note: STRIDE-Threat: Repudiation
  → タイムラインレコードは追記のみ許可し、上書き・削除を禁止する（改竄防止）
  → タイムラインには個人情報（メールアドレス等）を含むためアクセス制御を適用する
Availability-Note: タイムライン書き込み失敗は非致命的として処理を継続する（ただしアラートを出す）

---

### Feature Area 6: Googleカレンダー連携

---

**REQ-CAL-001 v2**
Statement: システムはスケジュール関連メールを検出した時にユーザーのGoogleカレンダーの既存スケジュールを参照しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: Google Calendar API参照 p95 <= 10秒（メールに記載された日付前後1週間のイベント取得）
Security-Note: STRIDE-Threat: Information-Disclosure
  → Google Calendar API scope: calendar.readonly（取得のみ。書き込みはREQ-CAL-004で別scope）
  → カレンダーデータは調整案生成処理中のみ保持し永続化しない
Availability-Note: Calendar API失敗時はリトライ最大2回後、スケジュール調整処理をスキップしSlack DMで通知する

---

**REQ-CAL-002 v2**
Statement: システムは既存スケジュールと新規スケジュールに衝突がある場合、衝突内容をSlack DMで通知しなければならない。
Priority: Must | Source: OQ-004 | Verification-Method: Demonstration
---
Performance-Note: 衝突検出はCalendar API取得後のローカル処理（p95 <= 1秒）
Security-Note: STRIDE-Threat: Information-Disclosure
  → Slack DM通知にカレンダーイベントの詳細（参加者・場所等）を含める際は最小限の情報に留める
Availability-Note: N/A（カレンダーデータ取得成功後のローカル処理）

---

**REQ-CAL-003 v2**
Statement: システムは既存スケジュールと衝突しない空き時間を特定し、代替スケジュール案をSlack DMで提示しなければならない。
Priority: Must | Status: PENDING（空き時間探索範囲はPass 3で確定）
Source: OQ-004 | Verification-Method: Demonstration
---
Performance-Note: 代替案生成はAI API呼び出し p95 <= 20秒（カレンダーコンテキスト込み）
Security-Note: STRIDE-Threat: Information-Disclosure（REQ-CAL-001と同様）
Availability-Note: AI API失敗時は代替案なしで衝突通知のみ送信し処理を継続する
SLI: 空き時間が存在する場合の代替案提示成功率
SLO: >= 90% over 7-day rolling window

---

**REQ-CAL-004 v2**
Statement: システムはSlackで「承認」が選択された時のみGoogleカレンダーのイベントを作成または更新しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Test
---
Performance-Note: SLI-02準拠。承認ボタン押下からCalendar更新完了まで p95 <= 15秒
Security-Note: STRIDE-Threat: Tampering, Elevation-of-Privilege
  → Google Calendar API scope: calendar.events（イベント書き込み専用）
  → Slackペイロード署名検証（REQ-APPROVE-002と同様）
  → 承認操作者のSlack User IDとタイムスタンプをタイムラインに記録する
  → カレンダー更新後は対応するSlackメッセージのボタンを無効化し二重更新を防止する
Availability-Note: Calendar API失敗時はリトライ最大2回後、失敗をSlack DMで通知しステータスを「保留」に設定する

---

**REQ-CAL-005 v2**
Statement: システムはSlackで「拒否」が選択された時にカレンダー調整案を破棄しなければならない。
Priority: Must | Source: ユーザーブリーフィング | Verification-Method: Demonstration
---
Performance-Note: 破棄はメモリからの削除のみ（即時）
Security-Note: STRIDE-Threat: Repudiation（REQ-APPROVE-003と同様）
Availability-Note: N/A

---

### Feature Area 7: 認証・API連携

---

**REQ-AUTH-001 v2**
Statement: システムはGmail APIへのアクセスにOAuth 2.0認証を使用しなければならない。
Priority: Must | Source: C-05 | Verification-Method: Inspection
---
Performance-Note: OAuth 2.0トークンリフレッシュは自動化し、ユーザー操作を不要にする
Security-Note: STRIDE-Threat: Spoofing, Information-Disclosure
  → OAuth scope最小化: gmail.readonly + gmail.compose + gmail.send（3 scopeのみ）
  → リフレッシュトークンはOpenclawの暗号化ストアに保存する（平文禁止）
  → トークン有効期限切れ時はSlack DMでユーザーに再認証を促す
Availability-Note: トークン自動リフレッシュ失敗時はポーリングを一時停止し、Slack DMで通知する

---

**REQ-AUTH-002 v2**
Statement: システムはSlack APIへのアクセスにSlack Bot Token（OAuth 2.0）を使用しなければならない。
Priority: Must | Source: C-05 | Verification-Method: Inspection
---
Performance-Note: N/A（起動時に一度ロード、以降はメモリキャッシュ）
Security-Note: STRIDE-Threat: Spoofing
  → Bot Token Scopeを必要最小限に制限: chat:write, im:write, im:read
  → Signing SecretでInteractive Componentのペイロードを検証する（REQ-APPROVE-002に再掲）
  → Bot Tokenは環境変数で管理し、コードに埋め込まない
Availability-Note: N/A

---

**REQ-AUTH-003 v2**
Statement: システムはGoogle Calendar APIへのアクセスにOAuth 2.0認証を使用しなければならない。
Priority: Must | Source: C-05 | Verification-Method: Inspection
---
Performance-Note: REQ-AUTH-001と同一OAuth 2.0フローで管理する（Googleアカウント共通）
Security-Note: STRIDE-Threat: Spoofing（REQ-AUTH-001と同様）
  → OAuth scope: calendar.readonly + calendar.events（2 scopeのみ）
Availability-Note: REQ-AUTH-001と同様

---

### Feature Area 8: ユーザビリティ

---

**REQ-UX-001 v2**
Statement: システムはGmailの受信からSlack個人DMへの承認通知送信まで、p95で180秒以内に完了しなければならない。
Priority: Must | Source: C-04 | Verification-Method: Test
---
Performance-Note: SLI-01準拠（p95 <= 180秒）。内訳目安: Gmail取得30秒 + AI分析30秒 + RAG生成45秒 + Gmail下書き10秒 + Slack送信5秒 = 合計120秒（p50目標）
Security-Note: N/A
Availability-Note: 180秒超過時はSlack DMでタイムアウト通知を送信し、ステータスを「保留」に設定する
SLI: SLI-01
SLO: p95 <= 180秒 over 7-day rolling window

---

**REQ-UX-002 v2**
Statement: SlackのUIはワンクリック（「承認」または「拒否」ボタン）で操作を完結させなければならない。
Priority: Must | Source: C-06 | Verification-Method: Demonstration
---
Performance-Note: ボタン押下後の視覚的フィードバック（メッセージ更新）は p95 <= 3秒
Security-Note: STRIDE-Threat: Spoofing
  → Slack Interactive Components（Block Kit）を使用し、ボタン押下後はボタンを無効化して二重操作を防止する
Availability-Note: N/A

---

## Non-Functional Requirements（クロスカッティング）

---

**REQ-SEC-001**
Statement: システムはすべての外部API通信にTLS 1.2以上を使用しなければならない。
Priority: Must
NFR-Category: Security
STRIDE-Threat: Information-Disclosure, Tampering
Mitigation: TLS 1.2/1.3強制（Gmail API・Slack API・Google Calendar API・Claude API のすべてでHTTPS使用）
Verification-Method: Inspection
SLI: N/A
SLO: N/A

---

**REQ-SEC-002**
Statement: システムはすべてのAPIクレデンシャル（トークン・シークレット）を環境変数またはOpenclawの暗号化ストアで管理し、ソースコードや設定ファイルへのハードコードを禁止しなければならない。
Priority: Must
NFR-Category: Security
STRIDE-Threat: Information-Disclosure, Elevation-of-Privilege
Mitigation: IPA中小企業セキュリティガイドライン第3.1版 「5.2 パスワード管理」準拠。Openclawの秘密管理機能を使用
Verification-Method: Inspection
SLI: N/A
SLO: N/A

---

**REQ-SEC-003**
Statement: システムはGmail・Googleカレンダー・Slackへのアクセス権限を最小権限の原則に従い必要最小限のOAuth scopeのみ要求しなければならない。
Priority: Must
NFR-Category: Security
STRIDE-Threat: Elevation-of-Privilege
Mitigation: IPA中小企業セキュリティガイドライン「5.1 アクセス管理」準拠
  Gmail: gmail.readonly + gmail.compose + gmail.send
  Calendar: calendar.readonly + calendar.events
  Slack: chat:write + im:write + im:read
Verification-Method: Inspection
SLI: N/A
SLO: N/A

---

**REQ-AVAIL-001**
Statement: システムは営業時間内（月曜〜金曜 9:00〜18:00 JST）に99.0%以上の稼働率を維持しなければならない。
Priority: Must
NFR-Category: Availability
STRIDE-Threat: Denial-of-Service
Mitigation: Openclaw自体の自動再起動設定。外部API障害時のフォールバック処理（各REQに定義）
Verification-Method: Test
SLI: SLI-04（営業時間内のGmailポーリング正常実行率）
SLO: >= 99.0% over 30-day rolling window
許容ダウンタイム: 月あたり約2.4時間

---

**REQ-PERF-001**
Statement: システムのGmailポーリングからSlack DM通知完了までの処理時間はp95で180秒以内でなければならない。
Priority: Must
NFR-Category: Performance
Verification-Method: Test
SLI: SLI-01
SLO: p95 <= 180秒 over 7-day rolling window
SLA: N/A
Hardware Context: Intel i3 / 16GB RAM / Windows 11 ローカル実行。AI処理は外部APIに委譲するためローカルCPU負荷は低い

---

**REQ-COMPLY-001**
Statement: システムはGmailで取得した個人情報（メールアドレス・氏名・メール本文等）を個人情報保護法（日本）の要件に従って取り扱わなければならない。
Priority: Must
NFR-Category: Compliance
Verification-Method: Inspection
SLI: N/A
Mitigation:
  - 個人情報はシステム処理目的以外に利用しない
  - ObsidianへのFAQ登録時に個人を特定できる情報を除去できる仕組みを提供する（REQ-FAQ-001）
  - 保存期間ポリシーはPass 3で定義する

---

**REQ-MAINT-001**
Statement: システムのFAQ追加・カテゴリ定義変更・プロンプト調整はエンジニア不要でOpenclawの管理画面またはObsidianのファイル編集のみで実施できなければならない。
Priority: Must
NFR-Category: Maintainability
Verification-Method: Demonstration
SLI: N/A
Rationale: 非エンジニアのMASTERkey株式会社スタッフが運用できる必要がある

---

**REQ-COMPAT-001**
Statement: システムはWindows 11（Intel i3 / 16GB RAM）上で動作するOpenclawから実行されなければならない。
Priority: Must
NFR-Category: Compatibility
Verification-Method: Demonstration
SLI: N/A
Context: AI処理は外部API（Claude API等）に委譲するため、ローカルマシンのスペックによるAI処理ボトルネックは発生しない

---

## NFR Coverage Checklist

| Category | Status | REQ-IDs または N/A + Rationale |
|---------|--------|-------------------------------|
| Availability | COVERED | REQ-AVAIL-001, SLI-04 |
| Compatibility | COVERED | REQ-COMPAT-001 |
| Functionality | COVERED | スコープ境界: requirements-v1.md に定義済み |
| Maintainability | COVERED | REQ-MAINT-001 |
| Performance | COVERED | REQ-PERF-001, SLI-01/02/03 |
| Reliability | COVERED | 各REQのAvailability-Note（リトライ・フォールバック）。MTBF: N/A（小規模システム）。RTO < 4時間（営業日） |
| Security | COVERED | REQ-SEC-001/002/003, 各REQのSecurity-Note（STRIDE対応） |
| Usability | COVERED | REQ-UX-001/002, REQ-MAINT-001 |
| Compliance | COVERED | REQ-COMPLY-001（個人情報保護法）、IPA中小企業セキュリティガイドライン第3.1版 |

---

## Banned-word Scan Result (Pass 2: BLOCK)

| 検出箇所 | Banned-word | 修正状態 |
|---------|------------|---------|
| REQ-UX-001 v2 | （v1の「待つことなく」） | **修正済み** → 「p95で180秒以内に完了」に置換 |

**PASS（ゼロ件）**

---

## Open Questions（Pass 2更新）

| OQ-ID | 質問 | 優先度 | 状態 |
|-------|-----|--------|------|
| OQ-007 | 文体トーン | Medium | **CLOSED** → ビジネスレベル日本語（REQ-RAG-001 Context） |
| OQ-009 | FAQデータ | Medium | **CLOSED** → ゼロからスタート、Obsidian vault保存（REQ-FAQ-001） |
| OQ-010 | カテゴリ定義 | Medium | **CLOSED** → 汎用7カテゴリ採用（本文冒頭に定義） |
| OQ-008 | 承認タイムアウト設定の要否 | Medium | PENDING → Pass 3で確定（デフォルトなし） |
| OQ-006 | 1日あたり処理メール件数 | Medium | PENDING → Pass 3でSLO見直しの参考に |

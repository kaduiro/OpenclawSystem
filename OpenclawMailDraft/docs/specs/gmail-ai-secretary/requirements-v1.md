# Contract Requirements Document v1 (機能スケルトン): gmail-ai-secretary

Created: 2026-04-19 | Status: Draft | Version: 1.1 (OQ-001/002/004/005 解消後更新)
Policy: C Pass 1 | Banned-word scan: ADVISORY（Pass 1 — ブロックしない）

---

## Business Context

MASTERkey株式会社（人材派遣業）の非エンジニアスタッフは、Gmailの返信対応・スケジュール調整・ナレッジ蓄積に多大な工数を費やしており、対応漏れ・品質の属人化・ナレッジ未蓄積という3つの課題を抱えている。本システムはJAPAN AI CSのコンセプト（受信→自動分析→回答案自動生成→最終確認→送信→FAQ自動蓄積）をOpenclawで実装し、全メール対応フローをAI化する。すべての送信・カレンダー書き込みはSlack個人DM経由のユーザー承認後にのみ実行される。

---

## 処理フロー（全体）

```
Gmail受信
  └→ [自動分析] カテゴリ判定 / 緊急度判定 / ステータス設定 / 要約生成 / 必要アクション抽出
       └→ [RAG回答生成] 過去FAQ・マニュアルから回答案を生成 / Gmail下書き保存
            └→ [Slack個人DM] 承認リクエスト送信（承認/拒否ボタン）
                 ├→ [承認] Gmail返信送信 → [FAQ自動蓄積] FAQ候補提案 → タイムライン記録
                 └→ [拒否] 下書き削除 → タイムライン記録
```

```
Gmail受信（スケジュール関連）
  └→ [カレンダー参照] 既存スケジュール取得
       └→ [調整案生成] 衝突確認 / 代替案提示
            └→ [Slack個人DM] 承認リクエスト送信
                 ├→ [承認] Googleカレンダー更新 → タイムライン記録
                 └→ [拒否] 調整案破棄 → タイムライン記録
```

---

## Scope Boundary

### In Scope
- Gmailの全受信メールの自動取り込みと分析
- 緊急度（4段階）・カテゴリ・ステータスの自動判定
- メール要約（3行）と必要アクション自動抽出
- RAGを用いた回答案自動生成（過去FAQ・マニュアルから）
- Gmail下書き自動保存
- Slack個人DM経由の承認フロー（承認/拒否ボタン）
- 承認後のGmail返信送信
- FAQ候補の自動提案と登録
- FAQ検索（ベクトル検索）
- タイムライン記録（受信からの経過時間含む）
- スケジュール関連メールの検出・カレンダー照合・調整案生成
- 承認後のGoogleカレンダーへのイベント作成・更新

### Out of Scope
- KPIダッシュボード・レポート機能（Phase 2候補）
- チームメンション・担当者アサイン機能（Phase 2候補）
- Gmail・Outlook以外のメールクライアント対応
- 複数ユーザー間の会議調整（空き時間の自動マッチング）
- 外部向けチャットボット（iframeエージェント）
- Openclaw以外のプラットフォームへの移植
- 過去メールの遡及処理

---

## Functional Requirements

### Feature Area 1: Gmail自動取り込み

---

**REQ-INGEST-001**
Statement: システムはOpenclawのスケジューラを使用してGmailの受信メールを定期的に自動取得しなければならない。
Priority: Must
Source: ユーザーブリーフィング（全メール対象）
Rationale: 手動取得では工数削減の効果がないため
Verification-Method: Demonstration
Context: 取得間隔はPass 2（NFR）で定義する

---

**REQ-INGEST-002**
Statement: システムは取得した受信メールの件名・差出人・本文・受信日時をOpenclawのデータベースに記録しなければならない。
Priority: Must
Source: REQ-INGEST-001
Rationale: 後続の分析・回答生成・タイムライン記録の入力データとして必要
Verification-Method: Inspection

---

### Feature Area 2: AI自動分析

---

**REQ-ANAL-001**
Statement: システムは受信メールを取得後にAIでカテゴリを自動判定し、データベースに記録しなければならない。
Priority: Must
Source: ユーザーブリーフィング（カテゴリ自動分類）
Rationale: 分類・整理の工数を削減し、対応優先度を明確化するため
Verification-Method: Demonstration
Context: カテゴリ例（人材派遣業務文脈）：日程調整 / 仕様確認 / 契約・料金関連 / 調査依頼 / その他。カテゴリ定義はPass 2で確定する

---

**REQ-ANAL-002**
Statement: システムは受信メールの内容をAIで解析し、緊急度を4段階（高/中/低/なし）で自動判定しデータベースに記録しなければならない。
Priority: Must
Source: ユーザーブリーフィング（緊急度判定）
Rationale: 優先的に対応すべきメールをすぐに識別するため
Verification-Method: Demonstration
Context: 緊急度判定基準はPass 2で定義する（例: 返信期限の明示・クレーム・至急等のキーワード）

---

**REQ-ANAL-003**
Statement: システムは受信メールの対応ステータスを「未対応」に自動設定し、以降の操作に応じて更新しなければならない。
Priority: Must
Source: ユーザーブリーフィング（ステータス自動判定）
Rationale: 対応漏れを防ぐため、全メールのステータスを可視化する
Verification-Method: Demonstration
Context: ステータス遷移: 未対応 → 対応中 → 回答済み / 解決済み / 保留

---

**REQ-ANAL-004**
Statement: システムは受信メールの要点をAIで自動要約し、データベースに記録しなければならない。
Priority: Must
Source: ユーザーブリーフィング（要約自動生成）
Rationale: 長文メールの確認時間を削減するため
Verification-Method: Demonstration
Context: 要約は3行以内で日本語で生成する

---

**REQ-ANAL-005**
Statement: システムはメール要約をもとに必要なアクションをAIで自動抽出し、データベースに記録しなければならない。
Priority: Must
Source: ユーザーブリーフィング（必要アクション抽出）
Rationale: 次に何をすべきかをすぐに把握できるようにするため
Verification-Method: Demonstration

---

**REQ-ANAL-006**
Statement: システムは受信メールにスケジュール変更または追加に関する内容が含まれるかをAIで自動判定しなければならない。
Priority: Must
Source: ユーザーブリーフィング（スケジュール自動調整）
Rationale: スケジュール調整フローを自動トリガーするため
Verification-Method: Demonstration

---

### Feature Area 3: RAG回答生成

---

**REQ-RAG-001**
Statement: システムはFAQデータベースと登録マニュアルをベクトル検索し、受信メールに最適な回答案を自動生成しなければならない。
Priority: Must
Source: ユーザーブリーフィング（高精度RAG回答）
Rationale: 過去の対応実績から品質の均一な回答を生成し、属人化を解消するため
Verification-Method: Demonstration
Context: RAGの検索対象: FAQデータベース（蓄積済み）、社内マニュアル（登録済みドキュメント）

---

**REQ-RAG-002**
Statement: システムは生成した回答案をGmailのドラフトフォルダに保存しなければならない。
Priority: Must
Source: REQ-RAG-001
Rationale: 承認後に即座に送信できる状態を保持するため
Verification-Method: Demonstration

---

### Feature Area 4: Slack承認フロー（返信メール）

---

**REQ-APPROVE-001**
Statement: システムは生成した回答案の内容をSlack個人DMでユーザーに通知し、「承認」「拒否」ボタンを提示しなければならない。
Priority: Must
Source: OQ-001 解消（個人DM確定）、ユーザーブリーフィング
Rationale: 誤送信防止のため人間による最終確認を必須とする
Verification-Method: Demonstration
Context: Slackメッセージに含める情報: 差出人・件名・緊急度・カテゴリ・要約・必要アクション・回答案本文

---

**REQ-APPROVE-002**
Statement: システムはSlackで「承認」が選択された時のみGmailの返信を送信しなければならない。
Priority: Must
Source: ユーザーブリーフィング（絶対的制約）
Rationale: 誤送信は業務上の重大リスクであるため絶対的な制約として設ける
Verification-Method: Test
Context: 「承認」以外のいかなる状況（タイムアウト・エラー等）でも自動送信は実行しない

---

**REQ-APPROVE-003**
Statement: システムはSlackで「拒否」が選択された時に対象のGmail下書きを削除しなければならない。
Priority: Must
Source: OQ-003 ASSUMPTION（下書き削除）
Rationale: 不要な下書きが残り誤送信されるリスクを排除する
Verification-Method: Demonstration

---

**REQ-APPROVE-004**
Statement: システムは「承認」によりメール送信後にメールのステータスを「回答済み」に更新しなければならない。
Priority: Must
Source: REQ-ANAL-003
Rationale: 対応済みメールを一覧から識別できるようにするため
Verification-Method: Demonstration

---

### Feature Area 5: FAQ自動蓄積・ナレッジ管理

---

**REQ-FAQ-001**
Statement: システムはメール送信完了後に当該の対応をFAQ候補として自動提案しなければならない。
Priority: Must
Source: ユーザーブリーフィング（FAQ自動蓄積）
Rationale: ナレッジを自動的に資産として蓄積し、次回以降の回答精度を向上させるため
Verification-Method: Demonstration
Context: FAQ候補はSlack DMまたは管理画面に提示し、ユーザーが「FAQ登録」を選択した時のみ登録する

---

**REQ-FAQ-002**
Statement: システムは登録されたFAQをベクトル検索で横断的に検索できる機能を提供しなければならない。
Priority: Must
Source: ユーザーブリーフィング（FAQ検索）
Rationale: 過去の回答実績を再利用し、新人でも均一品質の対応を実現するため
Verification-Method: Demonstration

---

**REQ-FAQ-003**
Statement: システムは各メールスレッドの対応履歴（受信日時・分析結果・送信日時・ステータス変更履歴・経過時間）をタイムラインとして記録しなければならない。
Priority: Must
Source: ユーザーブリーフィング（タイムライン記録）
Rationale: 対応漏れ・遅延の防止と事後の振り返りを可能にするため
Verification-Method: Inspection

---

### Feature Area 6: Googleカレンダー連携

---

**REQ-CAL-001**
Statement: システムはスケジュール関連メールを検出した時にユーザーのGoogleカレンダーの既存スケジュールを参照しなければならない。
Priority: Must
Source: ユーザーブリーフィング
Rationale: 既存予定と衝突しない調整案を生成するため
Verification-Method: Demonstration
Context: 参照範囲はメールに記載された日付の前後1週間

---

**REQ-CAL-002**
Statement: システムは既存スケジュールと新規スケジュールに衝突がある場合、衝突内容をSlack DMで通知しなければならない。
Priority: Must
Source: OQ-004 解消（既存予定を優先し衝突を報告）
Rationale: ユーザーが衝突を認識した上で判断できるようにするため
Verification-Method: Demonstration

---

**REQ-CAL-003**
Statement: システムは既存スケジュールと衝突しない空き時間を特定し、代替スケジュール案をSlack DMで提示しなければならない。
Priority: Must
Source: OQ-004 解消（空き時間を優先して代替案を提示）
Rationale: ユーザーが即座に代替案を承認できるようにするため
Verification-Method: Demonstration
Status: PENDING（空き時間の探索範囲・優先ロジックの詳細は Pass 2で定義）

---

**REQ-CAL-004**
Statement: システムはSlackで「承認」が選択された時のみGoogleカレンダーのイベントを作成または更新しなければならない。
Priority: Must
Source: ユーザーブリーフィング（絶対的制約）
Rationale: 誤ったカレンダー変更は会議欠席等の重大問題を引き起こすため
Verification-Method: Test
Context: 「承認」以外のいかなる状況でもカレンダーへの書き込みは実行しない

---

**REQ-CAL-005**
Statement: システムはSlackで「拒否」が選択された時にカレンダー調整案を破棄しなければならない。
Priority: Must
Source: ユーザーブリーフィング
Rationale: 拒否された提案を後から誤って適用するリスクを排除する
Verification-Method: Demonstration

---

### Feature Area 7: 認証・API連携

---

**REQ-AUTH-001**
Statement: システムはGmail APIへのアクセスにOAuth 2.0認証を使用しなければならない。
Priority: Must
Source: C-05（セキュリティ制約）
Rationale: Google公式の認証方式の利用が必須
Verification-Method: Inspection

---

**REQ-AUTH-002**
Statement: システムはSlack APIへのアクセスにSlack Bot Token（OAuth 2.0）を使用しなければならない。
Priority: Must
Source: C-05（セキュリティ制約）
Rationale: Slack公式の認証方式の利用が必須
Verification-Method: Inspection

---

**REQ-AUTH-003**
Statement: システムはGoogle Calendar APIへのアクセスにOAuth 2.0認証を使用しなければならない。
Priority: Must
Source: C-05（セキュリティ制約）
Rationale: Google公式の認証方式の利用が必須
Verification-Method: Inspection

---

### Feature Area 8: ユーザビリティ

---

**REQ-UX-001**
Statement: システムはGmailの受信からSlack個人DMへの承認通知送信まで、ユーザーが処理の完了を待つことなく通知を受け取れる構成でなければならない。
Priority: Must
Source: C-04（パフォーマンス優先度 #1）
Rationale: 動作の遅さがユーザーの業務継続意欲を損なうため
Verification-Method: Test
Status: PENDING（具体的なレイテンシ閾値は Pass 2 NFRで定義）
⚠️ Banned-word Advisory: 「待つことなく」は主観的。Pass 2でp95秒数値に置換すること

---

**REQ-UX-002**
Statement: SlackのUIはワンクリック（「承認」または「拒否」ボタン）で操作を完結させなければならない。
Priority: Must
Source: C-06（非エンジニア向けUX）
Rationale: 非エンジニアが追加コマンドや設定なしに利用できる必要がある
Verification-Method: Demonstration

---

## Open Questions（更新後）

| OQ-ID | 質問 | 優先度 | 状態 |
|-------|-----|--------|------|
| OQ-001 | Slack通知の送り先 | High | **CLOSED** → 個人Slack DM（REQ-APPROVE-001に反映） |
| OQ-002 | 下書き生成の対象メール | High | **CLOSED** → 全受信メール対象（REQ-INGEST-001に反映）|
| OQ-003 | 「拒否」時の動作 | High | **ASSUMPTION** → 下書き削除（REQ-APPROVE-003に反映） |
| OQ-004 | スケジュール調整ロジック | High | **CLOSED** → 衝突報告＋代替案提示の両方（REQ-CAL-002/003に反映） |
| OQ-005 | Openclawのバージョン・機能 | High | **CLOSED** → 環境未構築。Windows11/i3/16GB でセルフホスト予定 |
| OQ-006 | 1日あたりの処理メール件数 | Medium | Open |
| OQ-007 | AI生成文体のトーン・署名フォーマット | Medium | Open |
| OQ-008 | 承認タイムアウト設定の要否 | Medium | Open |
| OQ-009 | FAQの初期データ（既存マニュアル・過去対応履歴）はあるか？ | Medium | Open |
| OQ-010 | カテゴリ定義（人材派遣業務に合わせた分類）の詳細は？ | Medium | Open |

---

## Banned-word Scan Result (Pass 1: ADVISORY)

| 検出箇所 | Banned-word | 修正方針（Pass 2で対応） |
|---------|------------|----------------------|
| REQ-UX-001 | 「待つことなく」（主観的） | p95レイテンシ秒数（例: Slack通知 < 60秒 from 受信）に置換 |

---

## Pass 1 ゲート自己チェック

```
[x] Must要件の >= 80% が PENDING ではない（PENDING: REQ-CAL-003, REQ-UX-001 = 2/22 = 9%）
[x] 全要件に Priority が設定されている
[x] Open Questions セクションが存在する
[x] OQ（High Priority）が全てCLOSEDまたはASSUMPTION化済み
    OQ-001: CLOSED / OQ-002: CLOSED / OQ-003: ASSUMPTION / OQ-004: CLOSED / OQ-005: CLOSED
[x] 1要件 = 1述語（Cohesionチェック）
[×] ユーザーが「機能スコープはおおむね正しい」と確認した ← 未確認
```

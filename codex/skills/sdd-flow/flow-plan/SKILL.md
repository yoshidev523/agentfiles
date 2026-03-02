---
name: flow-plan
description: flow-design で確定した design.md を入力に、実装順序・変更ファイル・テスト観点まで落とし込んだ詳細実装計画 plan.md を作成し、質問ラウンドで不明点を解消して最終承認まで進める
---

## タスク概要

`flow-design` で作成・承認された `design.md` を基点に、実装直前に使える詳細計画を作成するスキルです。  
成果物は `spec/yyyymmdd_{feature}/plan.md` とし、ユーザーとの質問ラウンドを通じて計画の粒度を上げ、最終承認を得ることをゴールにします。

このスキルの対象は「実装計画の具体化」です。コード実装そのものは対象外です。

## 引数

`$ARGUMENTS` から以下を抽出します。

- 対象設計ファイル（必須）
  - 例: `spec/20260301_user-profile/design.md`
  - 例: `20260301_user-profile`
  - 例: `user-profile`
- 特記事項（任意）
  - 例: 優先度、期限、除外したい作業、運用上の制約

設計ファイルが特定できない場合は、候補を提示して `request_user_input` で確定します。

## 成果物

- 実装計画ファイル: `spec/yyyymmdd_{feature}/plan.md`
- `yyyymmdd_{feature}` は対象 `design.md` の親ディレクトリ名を利用する
- 同名ディレクトリがない場合のみ、新規ディレクトリを作成する

## 実行フロー

### 1. 設計ファイルの特定と妥当性確認

1. `$ARGUMENTS` から対象 `design.md` を特定する。
2. 曖昧な場合は `spec/**/design.md` を列挙して候補を提示する。
3. 設計ファイルを読み、最低限以下を確認する。
   - Goal / Background
   - 決定事項（Final Summary）
   - 受け入れ条件（Acceptance Criteria）
   - Approval が `Approved`
4. 未承認または情報不足なら不足項目を明示し、継続可否を `request_user_input` で確認する。

### 2. 計画化に必要な追加情報の収集

1. 設計で未確定の実装判断を抽出する。
2. リポジトリのルールを確認する（例: `AGENTS.md`, `README`, lint/test コマンド）。
3. 実装に関連する既存コードとテストを探索し、再利用できるパターンを把握する。
4. 不足情報を質問候補として整理する。

### 3. plan.md の初版作成（Round 1）

`plan.md` に以下を記載する。

- 実装スコープ（in/out）
- 対応方針（アーキテクチャ・責務分割）
- 変更対象ファイル案（新規/修正）
- 実装ステップ（順序付き）
- テスト戦略（単体/結合/E2E の要否）
- リスクとロールバック方針
- Open Questions
- Round 1 の質問

質問作成ルール:

- 不明点ごとに 1 問
- 選択肢は 3 個を基本（必要なら 4〜5 個）
- 各選択肢に「メリット・デメリット・影響範囲」を付ける
- 推奨案を 1 つ明示する
- 自由入力の「その他」を必ず含める

### 4. 回答収集と計画更新

1. `request_user_input` で質問を提示し、回答を取得する。
2. 回答を `plan.md` の該当 Round に追記する。
3. 回答を反映して以下を更新する。
   - 変更対象ファイル
   - 実装手順
   - テストケース
   - リスクと対策

### 5. 反復ループ（Round 2 以降）

1. 未決事項が残るか判定する。
2. 残る場合は次ラウンド質問を追加し、再度 `request_user_input` を実施する。
3. 過去ラウンドは削除せず、追記型で履歴を残す。

### 6. 最終化と承認

未決事項が解消したら `plan.md` に最終サマリーを追記する。

- 最終実装スコープ
- 実装順序と依存関係
- 変更ファイル一覧（新規/修正）
- テスト実施計画
- リスクと緩和策
- 実装開始条件（Go/No-Go）

最後に `request_user_input` で最終確認を行う。

- 承認
- 修正依頼

修正依頼なら追加ラウンドへ戻り、承認なら完了する。

## plan.md テンプレート

```md
# Implementation Plan: {feature}

## Metadata
- Date: {yyyy-mm-dd}
- Feature: {feature}
- Design: {design.md path}
- Source: {$ARGUMENTS から抽出した情報}

## Objective
- 何を実装するか:
- 実装完了の定義:

## Scope
- In Scope:
- Out of Scope:

## Design Decisions (from design.md)
- 決定事項1:
- 決定事項2:

## File Change Plan
### New Files
1. `{path}`
   - 目的:
   - 主な処理:
   - テスト:

### Update Files
1. `{path}`
   - 変更内容:
   - 影響範囲:
   - テスト:

## Implementation Steps
1. Step 1:
2. Step 2:
3. Step 3:

## Test Strategy
- Unit:
- Integration:
- E2E:
- Non-functional (必要なら):

## Risks & Mitigations
1. Risk:
   - Mitigation:
2. Risk:
   - Mitigation:

## Open Questions (Initial)
1.
2.

## Round 1
### Questions
#### Q1. {質問}
- Option A: {内容}
  - メリット:
  - デメリット:
  - 影響範囲:
- Option B: {内容}
  - メリット:
  - デメリット:
  - 影響範囲:
- Option C: {内容}
  - メリット:
  - デメリット:
  - 影響範囲:
- 推奨: Option {A/B/C}
- その他（自由入力）:

### Answers
- Q1:

### Decision Update
- 決定事項:
- 未決事項:

## Round 2
<!-- 必要な場合のみ追加 -->

## Final Summary
- 最終実装スコープ:
- 変更ファイル一覧:
- 実装順序:
- テスト実施計画:
- リスクと緩和策:
- 実装開始条件:

## Approval
- Status: Pending / Approved
- Final Feedback:
```

## 完了条件

以下をすべて満たしたら完了です。

- 対象 `design.md` が特定され、主要決定事項が `plan.md` に反映されている
- 不明点を解消する質問ラウンドが実施されている
- 変更ファイル・実装手順・テスト戦略が具体化されている
- `Approval` が `Approved` になっている

## 注意事項

- 設計で確定済みの事項は再議論しない。未確定事項のみ質問する。
- 推奨案は必ず 1 つに絞る。
- 情報不足時は推測で埋めず、`request_user_input` で確認する。
- 出力は常に日本語で記述する。

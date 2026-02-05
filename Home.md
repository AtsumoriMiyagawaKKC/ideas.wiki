# GitHub中心 × AIドキュメント自動生成 運用提案書 (Rev. 2.0)

## 1. 背景と課題

現在、プロジェクト情報は以下のように分散し、開発効率と品質を阻害している。

- **AWS**：実際の実装状態（True State）
- **GitHub**：コード・Issue・PR
- **Confluence**：陳腐化した仕様・設計書
- **Jira**：進捗管理

**課題：**
- 実態（AWS/Code）とドキュメントの乖離が恒常化
- 引き継ぎ時に「コードを読め」か「古いドキュメントに騙される」かの二択
- ドキュメント作成が「納品のための作業」化し、開発価値を生まない

---

## 2. 目指す姿（To-Be）：再定義されたSSOT

単に「GitHubに寄せる」のではなく、情報の**性質（レイヤー）**ごとにSingle Source of Truth（SSOT）を定義する。

| レイヤー | 情報の種類 | SSOT（唯一の正） | 管理主体 | 更新手法 |
|---|---|---|---|---|
| **Why** | 要件・背景・意思決定 | **GitHub Issue / ADR** | **人間** | 手動記入（議論・合意） |
| **What** | 仕様・インターフェース | **GitHub Docs (Markdown)** | **AI** | コードから自動**Update** |
| **How** | 実装・ロジック | **GitHub Code** | **人間** | コーディング |
| **State** | インフラ実態 | **AWS (via IaC)** | **Terraform/CDK** | 自動適用 |

### 運用哲学
1.  **Code is Spec**：コード（How）が変われば、仕様書（What）も即座に同期される。
2.  **Context is King**：AIは「仕様」は書けるが「意図（Why）」は書けない。人間はWhyに集中する。
3.  **Update, Don't Append**：差分ログを積み上げるのではなく、常に「最新の仕様書」を上書き更新する。

---

## 3. 責任分界点（RACIチャート）

「AIが勝手にやった」による事故を防ぐため、責任所在を明確化する。

| タスク | 実行 (R) | 説明責任 (A) | 相談 (C) | 報告 (I) |
|---|---|---|---|---|
| ドキュメントドラフト生成 | **AI** | - | - | 開発者 |
| ドキュメントレビュー | **開発者** | **テックリード** | - | - |
| マージ承認 | **テックリード** | EM/PM | - | - |
| 生成ルール（プロンプト）保守 | アーキテクト | アーキテクト | 開発チーム | - |
| セキュリティ事故対応 | 開発者 | CISO/EM | 法務 | 全体 |

**重要なガードレール：**
- AI生成物は「Untrusted（信頼できない）」状態から始まる。
- 人間のレビューと承認（Approve）なしでのマージはCIで強制ブロックする。

---

## 4. 全体アーキテクチャ

以前の「画像比較」や「自然言語比較」は廃止し、**決定論的アプローチ**と**生成的アプローチ**を組み合わせる。

```mermaid
graph TD
    subgraph Human Context
        ADR[ADR / Decision Log]
        Issue[Issue / Requirements]
    end

    subgraph Implementation
        Code[Source Code]
        IaC[Terraform / CDK]
    end

    subgraph AI Pipeline
        Diff[Code Diff]
        Prompt[Specific Prompts]
        Gen[AI Engine (Claude/Gemini)]
    end

    subgraph Output
        Spec[Docs: API/Schema/Flow]
        Drift[Drift Report Summary]
    end

    Human Context --> Gen
    Code --> Diff --> Gen
    Prompt --> Gen
    Gen -- "Update (Overwrite)" --> Spec
    
    IaC -- "Plan / Drift Check" --> Drift
    Drift -- "Raw Log" --> Gen
    Gen -- "Summarize" --> Issue[Drift Issue]
```

---

## 5. ドキュメント生成・運用戦略

### 5.1 生成対象と方針（脱・差分ファイル）
「変更ログ（YYYY-MM-DD-PR.md）」の生成は禁止する。検索ノイズになるためである。
代わりに、**永続的なドキュメントファイル**を対象にUpdateをかける。

| ドキュメント種別 | 生成トリガー | 方針 | AIへの入力コンテキスト |
|---|---|---|---|
| **API仕様書** (OpenAPI等) | コード変更時 | 既存ファイルを**上書き更新** | コード + 既存Spec + 関連Issue |
| **DBスキーマ定義** | Migration追加時 | ER図/テーブル定義を**更新** | DDL + Migrationファイル |
| **Runbook / 手順書** | `ops` ラベルPR | 手順の**追記・修正** | 変更コード + 運用ツール仕様 |
| **変更サマリ (PR desc)** | PR作成時 | PR Descriptionに追記 | `git diff` + コミットログ |

### 5.2 アーキテクチャ・ディシジョン（ADR）
- **原則：人間が書く。**
- AIのサポート：音声会議の文字起こしや、Slackの議論スレッドを要約して「ADRのドラフト」を作成するのは可。ただし、最終的な「決定」の記述は人間が行う。

### 5.3 AWS実態とのギャップ検知（Drift Detection）
- **AIによる画像/JSON比較は廃止**（誤検知・オオカミ少年化防止）。
- **IaCネイティブな手法**を採用：
  1. `terraform plan` または `aws config` でDriftを機械的に検知。
  2. 検知されたRawログをAIに渡し、**「人間にわかる要約と是正アクション」**を作成させる。
  3. これをIssueとして自動起票する。

---

## 6. プロンプトエンジニアリング体制

巨大な `CLAUDE.md` 1ファイル運用は廃止（保守不能・競合リスクのため）。
機能別に分割し、CI/CDパイプライン上で適切なプロンプトを選択・注入する。

**ディレクトリ構成案：**
```text
.github/
  prompts/
    system/
      common-rules.md      # 全体共通（トーン＆マナー、禁止事項）
    tasks/
      generate-api.md      # API仕様生成用プロンプト
      summarize-drift.md   # Drift検知要約用プロンプト
      review-code.md       # コードレビュー用プロンプト
```

---

## 7. セキュリティと品質保証（Quality Gate）

### 7.1 セキュリティ（Data Privacy）
- **入力データの制限**：
  - 機密情報（Secrets, PII, 顧客データ）を含むファイルは `.aiignore` で除外。
  - 送信前に正規表現によるパターンマッチングでマスキング処理を実行。
- **データ利用規定**：
  - AIモデルの学習に利用されない設定（Zero Data Retention / Opt-out）が有効なAPIのみを使用。

### 7.2 品質ゲート（CI/CD）
AIが生成したドキュメントも「コード」として扱う。

1.  **Lint Check**：Markdownの構文エラー、リンク切れを `markdownlint` 等で自動チェック。
2.  **Validation**：API仕様（OpenAPI）等のスキーマ整合性チェック。
3.  **Review Required**：`docs/` 配下の変更を含むPRは、指定されたレビュアー（テックリード等）の承認がないとマージ不可。

---

## 8. 導入ロードマップ（Revised）

### Phase 0: 基盤とルールの整備（2週間）
- セキュリティガイドライン策定（AI入力データの定義）。
- `.github/prompts/` 構成の設計。
- **ADR運用の開始**（人間が書く習慣をつける）。

### Phase 1: 開発者支援PoC（1ヶ月）
- 対象：一部の新規機能開発。
- 機能：
  - PR Descriptionの自動生成。
  - API仕様書の自動更新（Update）。
- **KPI**：ドキュメント作成時間の削減率、開発者の定性評価。

### Phase 2: 運用への組み込み（2ヶ月目〜）
- IaC連携によるDrift検知・要約Issueの自動化。
- 対象リポジトリの拡大。
- **Kill-switch**の実装（AI暴走時にbotを即時停止する仕組み）。

### Phase 3: 完全運用・最適化
- 過去ドキュメント（Confluence）からの移行・統合。
- AIプロンプトの継続的改善（CIによる評価ループ）。

---

## 9. 結論

本提案は、「AIに丸投げして楽をする」ためのものではない。
**「人間が創造的な意思決定（Why）に集中し、AIが正確な記録（What）を担う」**ための、エンジニアリングプロセスの再構築である。

まずは「差分ファイルの生成禁止」と「ADRの必須化」から着手し、健全なドキュメントエコシステムを構築する。

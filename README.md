# MCP Security Design Standard (MSDS)

> **A practical security standard for MCP-based AI agents.**

| 項目 | 内容 |
|---|---|
| 版 | **v1.3**（2026-12-10） |
| 対象プロトコル | MCP 仕様 `2026-07-28`（2026-12-10 時点の最新安定版） |
| 比較表・対応表の最終確認日 | 2026-12-10 |
| 変更点 | [Changelog（v1.2 → v1.3）](#-changelog) |

## ⚠️ Problem Statement: Why This Standard?

AIエージェント、特に Model Context Protocol (MCP) を活用した自律型システムは強力ですが、不適切な設計は深刻なセキュリティリスクを招きます。

- **機密情報の漏洩**: LLMが意図せず内部データの全出力をツールに命じる。
- **不正なAPI実行**: プロンプトインジェクションにより、権限外の操作が実行される。
- **責任境界の喪失**: 事故発生時、LLM・アプリ・ツールのどこに不備があったか特定できない。
- **単一防御への依存**: SDK やサーバー製品にも脆弱性は見つかる。ひとつの防御が破られると、被害が全体に及ぶ。

本標準（MSDS）は、これらのリスクを「完全に遮断することは不可能」という前提に立ちます。実務で適用可能な**最小限かつ強制力のある設計基準**を定義し、AIエージェントの安全な社会実装を支援します。

## 🎯 Who is this for?

- **Backend / Platform Engineers**: MCPサーバーの堅牢な実装を求める開発者
- **Security Engineers**: AIエージェント導入時のセキュリティレビュー担当者
- **Architects**: ゼロトラストに基づいたAIシステム構成を設計するアーキテクト

## 💡 Key Principles

1. **Trustless Execution**: LLMの出力を「信頼できない入力」として扱い、常に外部エンジンで検証する。
2. **Isolated Identity**: エージェントに固有の **Workload Identity** を付与し、実行主体を特定可能にする。
3. **Enforced Policy**: 認可判断をLLMから切り離し、独立したポリシーエンジン（OPA等）で強制する。

## 🔒 Responsibility Boundary

本標準では、ブラストラディウス（Blast Radius：被害範囲）を最小化するため、以下の責任境界を厳格に分離します。

- **LLM**: **推論のみ**（実行権限を持たせない）。
- **Application**: **認証とコンテキスト管理**（ユーザーの身元を保証する）。
- **MCP Server**: **ポリシー強制・検証・DLP**（ルールの門番）。
- **External Tools**: **最小権限での実行**（与えられた仕事のみを行う）。

この分離により、AIの推論ミスがシステム全体の致命傷になる事態を抑え、説明責任（Accountability）を明確にします。

> 4つの責任境界は論理的な区分です。4つの独立したプロセスやサーバーを要求するものではありません。

## ✅ Requirements [MUST/SHOULD]

### 表記と適合の基準

- 本書の **MUST**、**MUST NOT**、**SHOULD**、**MAY** は、大文字で書かれた場合に限り、[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) および [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) に従って解釈します。
- **適合**とは、すべての MUST / MUST NOT を満たすことです。
- SHOULD を満たさない場合は、理由と代替策を記録してください（例外記録）。
- v1.3 で追加した要件（`新規`）は、すべて SHOULD です。v1.2 に対する適合判定には影響しません。

### 1. Identity & Authentication

| ID | 区分 | 主体 | 要件 |
|---|---|---|---|
| MSDS-IA-01 | **MUST** | Application / 運用者 | エージェントには個別の Workload Identity を付与し、匿名実行を禁止すること。 |
| MSDS-IA-02 | **MUST** | 全コンポーネント | 通信には mTLS または OIDC を用い、短命トークン（Short-lived tokens）を使用すること。 |
| MSDS-IA-03 | **MUST NOT** | 全コンポーネント | 長期有効なAPIキーを環境変数やコードに直接保持してはならない。 |
| MSDS-IA-04 | SHOULD（新規） | MCP Server | 受け取ったアクセストークンの発行対象（audience）が自サーバーであることを検証し、そのトークンを下流APIへそのまま渡さないこと。 |

### 2. Authorization & Control

| ID | 区分 | 主体 | 要件 |
|---|---|---|---|
| MSDS-AZ-01 | **MUST** | MCP Server | すべてのツール引数は、実行前に **JSON Schema** による厳格なバリデーションを通過すること。 |
| MSDS-AZ-02 | **MUST** | MCP Server | 認可判断はLLMの推論に依存せず、独立したポリシーエンジンを経由させること。 |
| MSDS-AZ-03 | **MUST NOT** | Application / MCP Server | サニタイズされていないLLM出力を、システムコマンドやシェルスクリプトとして直接実行してはならない。 |
| MSDS-AZ-04 | SHOULD（新規） | MCP Server | ツール単位の許可判断（実行主体・対象・操作）を、MCP の OAuth 認可（サーバーへのアクセス権）とは別に評価すること。 |
| MSDS-AZ-05 | SHOULD（新規） | MCP Server / External Tools | URL やリソース識別子を引数に取るツールは、接続先を許可リストで制限すること。内部サービスやクラウドメタデータへの到達を防ぐ。 |
| MSDS-AZ-06 | SHOULD（新規） | Application / MCP Server | 削除・送金・権限変更など影響の大きい操作には、人間による承認（HITL）を挟むこと。 |

> **補足（非規範）**
> JSON Schema が検証するのは入力の形式です。操作の許可は保証しません。許可の判断は AZ-02 と AZ-04 で行います。
> サニタイズだけで安全性を担保せず、固定された実行経路へ検証済みの引数だけを渡す設計を推奨します。

### 3. Audit & Data Protection

| ID | 区分 | 主体 | 要件 |
|---|---|---|---|
| MSDS-AU-01 | **MUST** | MCP Server / 運用者 | 監査ログは改ざん不能な状態で、組織ポリシーに基づき（推奨90日以上）保管すること。 |
| MSDS-AU-02 | SHOULD | MCP Server | ログには機密を排した **Decision Trace (決定トレース)** を記録し、推論の透明性を確保すること。 |
| MSDS-AU-03 | SHOULD（新規） | MCP Server / 運用者 | 監査ログに、要求主体・対象操作・ポリシー判断・承認者・実行結果・相関IDを記録すること。機密そのものは残さない。 |
| MSDS-DP-01 | **MUST** | MCP Server | 出口（Egress）にDLPフィルタリングを配置し、機密情報の露出を自動遮断すること。 |
| MSDS-DP-02 | SHOULD（新規） | MCP Server | ツールの戻り値や外部から取り込んだコンテンツも信頼できない入力として扱い、LLMへ返す前に検査・マスキングすること。 |

### 4. Supply Chain & Context（v1.3 新設）

| ID | 区分 | 主体 | 要件 |
|---|---|---|---|
| MSDS-SC-01 | SHOULD（新規） | 運用者 | 利用する MCP サーバー・SDK・依存関係のインベントリを管理し、未承認の MCP サーバー（Shadow MCP）を検出して排除すること。 |
| MSDS-SC-02 | SHOULD（新規） | 運用者 | 利用中の SDK・サーバーの脆弱性情報（CVE / GHSA）を監視し、修正版へ更新すること。 |
| MSDS-SC-03 | SHOULD（新規） | MCP Server / 運用者 | ツール定義（説明文・スキーマ）の変更を検知し、承認なしに反映しないこと。 |
| MSDS-CX-01 | SHOULD（新規） | Application | コンテキスト（会話履歴・取得データ）をユーザー・タスク・エージェント単位で分離し、別の主体へ持ち越さないこと。 |

## 🚫 Prohibited Practices (禁止事項)

- バリデーションなしでのLLM出力の直接実行
- 認可メカニズムのバイパス
- 長期有効、または共有された認証情報の使用
- 制御なしでのプロンプトへの機密データ投入

## 🛠️ How to Use

1. **Checklist**: 下記の[監査チェックリスト](#-監査チェックリスト)を、設計レビューやセキュリティ監査に活用してください。
2. **Architecture**: 後述の Reference Architecture をベースに、自社環境のコンポーネントを配置してください。
3. **Policy Implementation**: 各Requirementsに基づき、OPA等のポリシーファイルやバリデーターを実装してください。
4. **適合の記録**: 適合状況と SHOULD の例外記録を、要件IDごとに残してください。

## 🧾 監査チェックリスト

| ID | 確認方法 | 必要な証跡 |
|---|---|---|
| IA-01 | エージェントごとの ID 一覧を確認。匿名接続が拒否されることを試験 | ID 台帳、試験結果 |
| IA-02 | 通信方式とトークン有効期間の設定を確認 | 設定ファイル、IdP 設定の記録 |
| IA-03 | リポジトリと環境変数をシークレットスキャン | スキャン結果 |
| IA-04 | 別の audience のトークンが拒否されることを試験。下流呼び出しが別トークンであることを確認 | 試験結果、設計書 |
| AZ-01 | スキーマ違反の引数が拒否されることを試験 | スキーマ定義、試験結果 |
| AZ-02 | ポリシー判断の入力に LLM の推論が含まれないことを確認 | ポリシーファイル、判定ログ |
| AZ-03 | LLM出力がシェルやコマンドへ直接渡る経路がないことを確認 | データフロー図、コードレビュー記録 |
| AZ-04 | 同じ MCP 接続でも、主体・対象・操作ごとに許可と拒否が分かれることを試験 | ポリシー、判定ログ |
| AZ-05 | 許可リスト外の URL や内部アドレスへの接続が拒否されることを試験 | 許可リスト、試験結果 |
| AZ-06 | 対象操作の一覧と承認フローを確認 | 承認記録 |
| AU-01 | 改ざん検知の仕組みと保管期間の設定を確認 | 設定、保管ポリシー |
| AU-02 | Decision Trace の出力と、機密が含まれないことを確認 | サンプルログ |
| AU-03 | 必須項目が出力されることを確認 | ログ仕様書、サンプルログ |
| DP-01 | 機密パターンを含む応答が遮断されることを試験 | DLP ルール、試験結果 |
| DP-02 | 戻り値内の機密や指示文が検査・マスキングされることを試験 | 検査ルール、試験結果 |
| SC-01 | インベントリと、未承認サーバーの検出運用を確認 | 台帳、検出レポート |
| SC-02 | 脆弱性情報の監視手順と、更新の履歴を確認 | 運用手順書、更新記録 |
| SC-03 | ツール定義の変更が検知され、承認を経ることを確認 | 検知ログ、承認記録 |
| CX-01 | 別ユーザー・別タスクのコンテキストが混在しないことを試験 | 試験結果、設計書 |

## 📐 Reference Architecture

```mermaid
sequenceDiagram
    participant User
    participant App as App (AuthN)
    participant LLM as LLM (Reasoning)
    participant MCP as MCP Server (AuthZ/Policy)
    participant Tool as External Tool

    User->>App: Request
    App->>LLM: Context + Prompt
    LLM->>MCP: Tool Call Request
    Note over MCP: Validate via JSON Schema & Policy Engine (OPA etc.)
    opt High-risk operation (SHOULD: AZ-06)
        MCP->>App: Approval request
        App->>User: Confirm
        User->>App: Approve / Deny
        App->>MCP: Decision
    end
    MCP->>Tool: Authorized Execution (least privilege)
    Tool->>MCP: Result
    Note over MCP: DLP Filtering & Result inspection
    Note over MCP: Audit log (Decision Trace)
    MCP->>LLM: Clean Result
    LLM->>App: Final Response
    App->>User: Response
```

## 🔎 関連する公式・準公式文書との比較

> 最終確認日: 2026-12-10。各文書は更新が続いています。引用する際は、最新の原典を確認してください。

### MSDS の立ち位置

次の文書は、それぞれ性格が異なります。

- **プロトコル仕様**: 通信がどう動くかを定めます。
- **脅威カタログ**: 何が危険かを列挙します。
- **リスクマネジメント枠組み**: 組織がどう管理するかを示します。

MSDS はこれらを置き換えません。設計レビューで Yes / No を判定できる、最小限の要件を提供します。

### 比較表

| 文書 | 発行元・性格 | MSDS との関係 | 状態（2026-12-10 時点） |
|---|---|---|---|
| [MCP 仕様（Authorization / Security Best Practices）](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices) | MCP 公式のプロトコル仕様 | MSDS の前提です。MSDS は、責任境界・実行制御・DLP・監査というシステム設計の観点を扱います。トークンの素通し禁止（IA-04）は、仕様の内容と整合させています。 | 最新安定版は `2026-07-28`。プロトコルレベルのセッションを廃止。認可は任意。Dynamic Client Registration は非推奨。OAuth Client Credentials と Enterprise-Managed Authorization は、[コア仕様の外にある任意採用の公式拡張](https://modelcontextprotocol.io/extensions/auth/overview) |
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/) | OWASP GenAI Security Project。脅威カタログ | 要件を脅威に紐づける際の参照先です | **2026年版**が現行（2026-08-04 公開）。2025年版はアーカイブ。項目番号が変更された（例: Excessive Agency は LLM06:2025 から LLM03:2026 へ） |
| [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/) | 同上。エージェント固有の脅威カタログ（ASI01〜ASI10） | 実行権限・ツール悪用・認証情報の悪用に関する要件と対応します | 2025年12月公開 |
| [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) と [MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet) | OWASP。MCP 特化の脅威カタログと実装ガイド | 対象領域が最も近い文書です。MCP Top 10 は「リスクの一覧」、MSDS は「判定できる要件」です | MCP Top 10 は**ベータ版**の段階。項目名は変わる可能性がある |
| [CoSAI: Model Context Protocol (MCP) Security](https://www.coalitionforsecureai.org/wp-content/uploads/2026/09/model-context-protocol-security-v2.0.pdf) | OASIS Open Project の CoSAI。脅威分類と緩和策 | 詳細な脅威モデルです。MSDS は最小要件に絞っています | v2.0（2026-08-12）。初版（2026-01）は12カテゴリ・約40の脅威を整理 |
| [NIST AI RMF 1.0 と、後継ドラフト SI RMF 2.0](https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks) | NIST。リスクマネジメント枠組み | 組織全体のガバナンスの参照枠です | 2026-12-09 に SI RMF 2.0 の初期公開ドラフトが公開。コメント期限は 2027-02-08。1.0 と後方互換で、4つの機能と72のサブカテゴリは維持 |
| [NIST SP 800-53 Control Overlays（旧 COSAiS、現 COSIS）](https://csrc.nist.gov/projects/cosis) | NIST。SP 800-53 管理策のオーバーレイ | 将来、MSDS の要件を 800-53 管理策へ対応づける際の参照先です | 策定中。単一・複数エージェント向けの利用ケースを含む。2026-10-20 に名称変更 |
| ISO/IEC 27017 | ISO/IEC。クラウドサービスの情報セキュリティ管理策 | クラウド上の MCP 運用統制とサプライチェーン監査の参照先です | v1.2 から位置づけを変更しない |

> NIST は 2026年9月29日の大統領令に従い、公式表記を「Artificial Intelligence」から「Super Intelligence (SI)」へ変更しています。本書は、各文書の公式名称に従って記載しています。

### 要件の対応表

厳密な1対1の対応ではありません。主な対応先を示します。

| MSDS 要件 | OWASP MCP Top 10（ベータ） | OWASP Agentic Top 10 | OWASP LLM Top 10（2026） |
|---|---|---|---|
| IA-01〜04（ID・トークン） | MCP01 トークン管理・秘密情報の露出、MCP07 認証認可の不備 | ASI03 Identity & Privilege Abuse | — |
| AZ-01・AZ-03（検証・直接実行の禁止） | MCP05 コマンドインジェクション | ASI05 Unexpected Code Execution | Improper Output Handling |
| AZ-02・AZ-04・AZ-06（認可・承認） | MCP02 スコープ拡大による権限昇格、MCP07 | ASI02 Tool Misuse and Exploitation | LLM03 Excessive Agency |
| AZ-05（接続先制限） | MCP Security Cheat Sheet（SSRF） | ASI02 | — |
| AU-01〜03（監査） | MCP08 監査・テレメトリの欠如 | — | — |
| DP-01・DP-02（DLP・戻り値の検査） | MCP10 コンテキストの注入・過剰共有 | — | LLM02 Sensitive Information Disclosure |
| SC-01〜03（サプライチェーン） | MCP03 ツール汚染、MCP04 サプライチェーン、MCP09 Shadow MCP | ASI04 Agentic Supply Chain Vulnerabilities | LLM04 Supply Chain |
| CX-01（コンテキスト分離） | MCP10 | ASI06 Memory and Context Poisoning（一部） | — |

### MSDS が扱わない領域（ギャップ）

- **エージェント間の通信・連鎖・暴走**: ASI07（エージェント間通信）、ASI08（連鎖障害）、ASI10（暴走エージェント）に対応する要件はありません。
- **人への過信の悪用**: ASI09 に対応する要件はありません。
- **モデル自体のリスク**: データ・モデルの汚染、過剰なリソース消費などは対象外です。
- **MCP プロトコル固有の対策**: プロキシ型 MCP サーバーの同意フロー（confused deputy 対策）やローカルサーバーの隔離は、MCP 仕様の Security Best Practices に従ってください。
- **管理策への1対1の対応づけ**: NIST SP 800-53 や ISO/IEC 27017 の管理策との対応表は、未作成です。

## 📊 Compliance Mapping

- **NIST AI RMF 1.0 / SI RMF 2.0（ドラフト）**: 全体的なガバナンス構築とリスク管理のフレームワークとして適用。
- **OWASP Top 10 for LLM Applications（2026年版）**: 具体的脅威（LLM01: Prompt Injection等）への対策カタログとして適用。
- **OWASP Top 10 for Agentic Applications / MCP Top 10**: エージェント・MCP 固有の脅威カタログとして適用。
- **ISO/IEC 27017**: クラウド上のMCP運用統制およびサプライチェーン監査に適用。

## ❌ Non-Goals

本標準が目指さないこと：

- プロンプトインジェクションの**完全な阻止**（あくまでリスクの低減と影響制御に注力する）。
- 既存のエンタープライズセキュリティフレームワークの**置き換え**。
- MCP プロトコル仕様の策定、または代替。
- 個別製品の認証・評価。

## 🚀 Versioning

- **Current Version**: v1.3
- 本標準はセマンティックバージョニングを採用しています。
- 次の変更は破壊的変更とみなし、メジャーバージョンを上げます。
  - 既存要件の MUST 化・削除・意味の変更
  - MUST / MUST NOT の追加
- 次のときに内容を見直します。
  - MCP 仕様の新しいリビジョンが公開されたとき
  - OWASP・NIST・CoSAI の関連文書が更新されたとき

### v2.0 に向けた検討事項（未確定）

- SHOULD 要件の一部を MUST へ昇格する。
- 障害時の Fail-Closed を要件化する。
- 実行許可の検証と、リプレイ・二重実行の防止を扱う。
- エージェント間通信を対象に加える。

## 📝 Changelog

### v1.3（2026-12-10）

- 要件に ID と「主体」を付与した（既存9要件の文言は変更なし）。
- 新規要件を10件追加した（すべて SHOULD）: IA-04、AZ-04〜06、AU-03、DP-02、SC-01〜03、CX-01。
- 監査チェックリスト（確認方法・必要な証跡）を追加した。
- RFC 2119 / RFC 8174 の準拠、適合の基準、例外記録の運用を明記した。
- Reference Architecture に、承認フロー（HITL）、結果の検査、監査ログを追加した。
- 公式・準公式文書との比較表、要件の対応表、ギャップ一覧を追加した。
- Compliance Mapping を、2026年12月時点の版（OWASP LLM 2026、NIST SI RMF 2.0 ドラフト ほか）に更新した。
- 「ブラストライジアス」の誤記を「ブラストラディウス」に修正した。
- 責任境界の説明を「防ぐ」から「抑える」に改め、Non-Goals と整合させた。

## 🤝 Contributing

Issues および Pull Requests を歓迎します。
大きな変更を提案する場合は、まずIssueを作成して議論を開始してください。

## 📄 License

- **Documentation**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Sample Code**: [MIT License](https://opensource.org/licenses/MIT)

© 2026 JUICY LTD. / Hitoshi Katsumata / MSDS Project

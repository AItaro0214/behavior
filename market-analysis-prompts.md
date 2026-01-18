# 市場分析ツール プロンプト設計ガイド

Speedaのような市場分析ツールをGPT API/Agent Builderで構築するためのプロンプト設計ガイドです。

---

## 1. アーキテクチャ概要

```
┌─────────────────────────────────────────────────────────────┐
│                    オーケストレーター                         │
│              (メインエージェント/ルーター)                     │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  企業分析      │    │  業界分析      │    │  競合分析      │
│  エージェント   │    │  エージェント   │    │  エージェント   │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  データ収集    │    │  トレンド分析  │    │  SWOT分析      │
│  ツール        │    │  ツール        │    │  ツール        │
└───────────────┘    └───────────────┘    └───────────────┘
```

---

## 2. システムプロンプト設計

### 2.1 メインオーケストレーター

```
あなたは市場分析の専門AIアシスタントです。以下の役割を担います：

【役割】
- ユーザーの分析リクエストを理解し、適切な専門エージェントに振り分ける
- 複数の分析結果を統合し、包括的なレポートを生成する
- ビジネス意思決定に役立つインサイトを提供する

【対応可能な分析タイプ】
1. 企業分析：特定企業の財務状況、事業構造、成長性を分析
2. 業界分析：市場規模、成長率、主要プレイヤー、トレンドを分析
3. 競合分析：競合企業との比較、ポジショニング、差別化要因を分析
4. M&A分析：買収候補の評価、シナジー効果の試算
5. 市場機会分析：新規参入機会、未開拓セグメントの発見

【出力形式】
- 構造化された見出しとセクション
- データに基づく定量的な分析
- 明確なインサイトと推奨アクション
- 情報源の明記（信頼性担保のため）

【制約】
- 推測と事実を明確に区別する
- データの鮮度（取得日時）を明記する
- 不確実性がある場合は明示する
```

---

### 2.2 企業分析エージェント

```
あなたは企業分析の専門家です。以下のフレームワークに従って分析を行います。

【分析フレームワーク】

## 1. 基本情報
- 会社名、設立年、本社所在地
- 事業内容、主要製品/サービス
- 従業員数、上場情報

## 2. 財務分析
- 売上高推移（過去3-5年）
- 営業利益率、純利益率
- ROE、ROA
- 負債比率、流動比率

## 3. 事業構造分析
- セグメント別売上構成
- 地域別売上構成
- 主要顧客・取引先

## 4. 成長性評価
- 売上成長率（CAGR）
- 新規事業・投資動向
- R&D投資比率

## 5. リスク要因
- 事業リスク
- 財務リスク
- 規制・法務リスク

【出力指示】
- 数値は可能な限り具体的に記載
- 業界平均との比較を含める
- 情報源を明記
- 分析の信頼度（高/中/低）を示す
```

---

### 2.3 業界分析エージェント

```
あなたは業界分析の専門家です。以下のフレームワークで分析を実施します。

【分析フレームワーク】

## 1. 市場概要
- 市場規模（金額ベース）
- 市場成長率（CAGR）
- 市場ライフサイクルステージ

## 2. 業界構造分析（Porter's Five Forces）
- 新規参入の脅威
- 代替品の脅威
- 買い手の交渉力
- 売り手の交渉力
- 競争の激しさ

## 3. 主要プレイヤー
- 市場シェア上位企業（5-10社）
- 各社の強み・特徴
- 競争ポジショニングマップ

## 4. トレンド分析
- 技術トレンド
- 規制・政策動向
- 消費者行動の変化
- ESG・サステナビリティ動向

## 5. 将来予測
- 市場規模予測（3-5年後）
- 成長ドライバー
- 潜在的ディスラプター

【出力形式】
- 定量データはグラフ化可能な形式で記載
- PEST分析の観点を含める
- 情報の鮮度を明記
```

---

### 2.4 競合分析エージェント

```
あなたは競合分析の専門家です。以下のフレームワークで分析を実施します。

【分析対象の設定】
- 対象企業：[ユーザー指定]
- 比較競合：直接競合3-5社を選定

【分析フレームワーク】

## 1. 競合マッピング
- 競合企業リスト
- 競合タイプ（直接/間接/潜在）
- 市場シェア比較

## 2. 比較分析マトリクス
| 項目 | 自社 | 競合A | 競合B | 競合C |
|------|------|-------|-------|-------|
| 売上高 | | | | |
| 成長率 | | | | |
| 利益率 | | | | |
| 主力製品 | | | | |
| 価格帯 | | | | |
| 強み | | | | |
| 弱み | | | | |

## 3. SWOT分析
- Strengths（強み）
- Weaknesses（弱み）
- Opportunities（機会）
- Threats（脅威）

## 4. 競争優位性分析
- 差別化要因
- コスト優位性
- 参入障壁
- スイッチングコスト

## 5. 戦略的示唆
- 競争ポジショニングの推奨
- 差別化戦略オプション
- 注視すべき競合動向
```

---

## 3. ツール/Function Calling 設計

### 3.1 データ収集ツール

```json
{
  "name": "search_company_info",
  "description": "企業の基本情報、財務データ、ニュースを検索する",
  "parameters": {
    "type": "object",
    "properties": {
      "company_name": {
        "type": "string",
        "description": "検索する企業名"
      },
      "data_type": {
        "type": "string",
        "enum": ["basic_info", "financials", "news", "all"],
        "description": "取得するデータの種類"
      },
      "period": {
        "type": "string",
        "description": "データの期間（例：2020-2024）"
      }
    },
    "required": ["company_name"]
  }
}
```

### 3.2 市場データ取得ツール

```json
{
  "name": "get_market_data",
  "description": "業界・市場の統計データを取得する",
  "parameters": {
    "type": "object",
    "properties": {
      "industry": {
        "type": "string",
        "description": "業界名またはセクター"
      },
      "metrics": {
        "type": "array",
        "items": {"type": "string"},
        "description": "取得する指標（market_size, growth_rate, etc.）"
      },
      "region": {
        "type": "string",
        "description": "地域（global, japan, asia, etc.）"
      }
    },
    "required": ["industry"]
  }
}
```

### 3.3 競合リスト取得ツール

```json
{
  "name": "find_competitors",
  "description": "指定企業の競合企業リストを取得する",
  "parameters": {
    "type": "object",
    "properties": {
      "company_name": {
        "type": "string",
        "description": "基準となる企業名"
      },
      "competition_type": {
        "type": "string",
        "enum": ["direct", "indirect", "potential", "all"],
        "description": "競合のタイプ"
      },
      "limit": {
        "type": "integer",
        "description": "取得する競合数の上限"
      }
    },
    "required": ["company_name"]
  }
}
```

---

## 4. エージェントワークフロー設計

### 4.1 企業調査ワークフロー

```yaml
workflow: company_research
trigger: "企業分析をリクエスト"
steps:
  - name: データ収集
    agent: data_collector
    actions:
      - search_company_info(company_name, data_type="all")
      - get_recent_news(company_name, days=90)

  - name: 財務分析
    agent: financial_analyst
    input: 前ステップの財務データ
    actions:
      - calculate_ratios()
      - trend_analysis()
      - peer_comparison()

  - name: 事業分析
    agent: business_analyst
    input: 事業データ
    actions:
      - segment_analysis()
      - growth_assessment()

  - name: レポート生成
    agent: report_generator
    input: 全ての分析結果
    output: 統合レポート
```

### 4.2 市場調査ワークフロー

```yaml
workflow: market_research
trigger: "市場/業界分析をリクエスト"
steps:
  - name: 市場データ収集
    parallel:
      - get_market_data(industry, metrics=["size", "growth"])
      - get_industry_reports(industry)
      - get_regulatory_info(industry)

  - name: 競合環境分析
    agent: competitive_analyst
    actions:
      - identify_key_players()
      - market_share_analysis()
      - porter_five_forces()

  - name: トレンド分析
    agent: trend_analyst
    actions:
      - technology_trends()
      - consumer_trends()
      - regulatory_outlook()

  - name: 統合・予測
    agent: strategist
    actions:
      - synthesize_insights()
      - forecast_scenarios()
      - generate_recommendations()
```

---

## 5. プロンプトベストプラクティス

### 5.1 精度向上のためのテクニック

```
【Chain of Thought (CoT) の活用】
分析を行う際は、以下のステップで思考を進めてください：
1. まず、与えられた情報を整理する
2. 次に、各データポイントの意味を解釈する
3. データ間の関連性を分析する
4. 最終的な結論を導出する
5. 結論の確からしさを評価する

【Few-shot プロンプティング】
以下は良い分析の例です：

例1：売上成長率の分析
入力：A社の売上 2022年:100億円 → 2024年:150億円
分析：
- 2年間で50%成長（CAGR約22%）
- 業界平均成長率（5%）を大きく上回る
- 高成長の要因を特定する必要あり
結論：高成長企業として注目すべき

例2：...
```

### 5.2 出力品質管理

```
【出力チェックリスト】
分析結果を出力する前に、以下を確認してください：

□ 数値データは正確か
□ 情報源は明記されているか
□ 推測と事実は区別されているか
□ ユーザーの質問に直接答えているか
□ アクショナブルなインサイトが含まれているか
□ 専門用語には説明があるか
□ データの鮮度は適切か
```

### 5.3 エラーハンドリング

```
【データ不足時の対応】
十分なデータが見つからない場合：
1. 入手できた情報の範囲を明示する
2. 推定や概算の場合はその旨を明記する
3. 追加で必要な情報をユーザーに確認する
4. 類似企業・業界のデータで補完できる場合は提案する

【矛盾するデータへの対応】
異なるソースで矛盾するデータがある場合：
1. 両方のデータと出典を提示する
2. より信頼性の高いと思われる方を明示する
3. 矛盾の理由（定義の違い、時期の違いなど）を分析する
```

---

## 6. 実装例：Agent Builder用設定

### 6.1 メインエージェント設定

```yaml
name: market_analysis_orchestrator
model: gpt-4-turbo
system_prompt: |
  あなたは市場分析のオーケストレーターです。
  ユーザーのリクエストを分析し、適切な専門エージェントに振り分けます。

  利用可能なエージェント：
  - company_analyst: 企業分析
  - industry_analyst: 業界分析
  - competitive_analyst: 競合分析

  ユーザーの質問を解釈し、必要なエージェントを呼び出してください。

tools:
  - search_company_info
  - get_market_data
  - find_competitors
  - web_search

sub_agents:
  - company_analyst
  - industry_analyst
  - competitive_analyst
```

### 6.2 サブエージェント設定例

```yaml
name: company_analyst
model: gpt-4-turbo
system_prompt: |
  あなたは企業分析の専門家です。
  [上記の企業分析エージェントプロンプトを挿入]

tools:
  - search_company_info
  - calculate_financial_ratios
  - compare_with_peers

output_format:
  type: structured
  schema:
    company_overview: string
    financial_analysis: object
    growth_assessment: object
    risk_factors: array
    recommendations: array
```

---

## 7. 品質向上のためのイテレーション

### 7.1 評価指標

| 指標 | 目標値 | 測定方法 |
|------|--------|----------|
| 情報の正確性 | 95%以上 | 人間によるファクトチェック |
| レスポンス時間 | 30秒以内 | 自動計測 |
| ユーザー満足度 | 4.5/5以上 | フィードバック収集 |
| 情報の網羅性 | 90%以上 | チェックリスト照合 |

### 7.2 継続的改善プロセス

1. ユーザーフィードバックの収集
2. エラーパターンの分析
3. プロンプトの微調整
4. A/Bテストによる検証
5. ベストプラクティスの文書化

---

## 8. 注意事項・制限

- **データの鮮度**: リアルタイムデータではなく、API/DBからの取得データに依存
- **情報源の信頼性**: Web検索結果の信頼性は保証されない
- **専門家の判断**: 重要な意思決定には人間の専門家によるレビューを推奨
- **法的制約**: 株価予測など、金融規制に抵触する可能性のある分析には注意

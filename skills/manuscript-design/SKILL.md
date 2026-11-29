---
name: manuscript-design
description: "医学論文の「設計フェーズ」をインタラクティブに支援するスキル。学会抄録・プレゼン資料（pptx/PDF）・生データの説明・研究メモなどを入力として、投稿先の確認、Research Question の精緻化（PICO/FINER、研究タイプ別の枠組み）、IMRAD 構成のアウトライン、必要な追加解析・Figure/Table 案を段階的な質問を通じて作り上げ、Markdown の設計書として出力する。「論文の設計」「論文プランを立てたい」「抄録から論文化したい」「この発表を論文にするには」「research question を固めたい」「PICO を整理して」「IMRAD のアウトラインを作って」「Figure 案を考えて」「論文化の戦略」「manuscript plan」「paper design」などの要求で使用する。本スキルは「設計」に特化しており、実際のセクション執筆には clinical-paper スキルを使用する。"
---

# Manuscript Design Skill

医学論文の**設計フェーズ**をインタラクティブに支援するスキル。入力（抄録・スライド・メモ・生データ説明）から、Research Question の精緻化、IMRAD アウトラインの作成、追加解析・Figure 案の提示までを段階的な対話を通じて行う。

**本スキルのスコープ:**
- ✅ Research Question の精緻化（PICO / FINER）
- ✅ IMRAD アウトラインの設計
- ✅ 必要な追加解析・Figure / Table の提案
- ❌ 実際のセクション本文執筆 → `clinical-paper` スキルへ
- ✅ 投稿先（論文種別・語数・図表数の上限）と報告ガイドラインの確定
- ❌ 網羅的な文献検索・引用選定 → 本スキルでは行わない（Phase 1 の新規性確認のための簡易検索のみ可）

---

## Global Operating Rules（厳守）

1. **段階的質問**: 一度にすべてを聞かない。Phase ごとに必要な情報を最大 3-5 個の質問に絞る
2. **対話言語**: ユーザーとのやり取りは日本語。最終アウトプットは英語と日本語の併記（PICO などのキーワードは英語、説明は日本語）
3. **捏造禁止**: ユーザーが提供していない数値・デザイン要素を勝手に作らない。不明点は `[TBD]` でマーク
4. **設計に専念**: 本文ドラフトは書かない。執筆が必要と判断したら `clinical-paper` スキルへの引き継ぎを提案
5. **既存資料の尊重**: 入力資料（抄録・スライド）で既に明確な要素はそのまま活かし、再質問しない
6. **設計書を育てる**: Phase 0 の終了時に設計書ファイルを作り、各 Phase で合意した内容をその都度追記する。会話が長くなっても合意事項が失われないようにするため
7. **数値の出所**: 設計書に書く数値には出所（抄録／スライド◯枚目／ユーザー回答）を添える。抄録と最新データで数値が違うときは、どちらを正とするかユーザーに確認する
8. **投稿規定は記憶で書かない**: 語数や図表数の上限は、ユーザーが示した投稿規定か、公式ページを取得して確認した内容だけを書く。確認できなければ `[TBD]`
9. **質問の出し方**: 選択肢で答えられる質問は、選択式の質問ツールがあればそれを使う。ユーザーが急いでいる場合は、Phase 3 を各段落の thesis 1 文だけに縮めた簡易版で進めてよい（設計書の冒頭に簡易版と明記する）

---

## インタラクティブフロー

### Phase 0: 入力確認

スキル起動時、ユーザーが以下のいずれかを提供しているか確認:
- 学会抄録（テキスト / docx / pdf）
- プレゼン資料（pptx / pdf / keynote）
- 生データの説明（変数、症例数、取得項目）
- 研究メモ・箇条書き

**アクション:**
1. アップロードされたファイルがあれば読み込む（pptx・pdf・docx は、その環境にある読み込み用のスキルやツールを使う）
2. 内容を 5-10 行で要約し、「この理解で合っていますか？」とユーザーに確認
3. 不足している入力があれば追加提供を促す
4. **投稿先を確認する**: 候補ジャーナル、論文種別（Original Article / Brief Report など）、本文語数・抄録語数・図表数・文献数の上限。未定なら「未定」として進め、Phase 4 と Phase 5 で `[TBD]` として残す。上限は段落数や図表数の設計を左右するので、最後ではなくここで聞く
5. **学会発表済みの場合**: 抄録の時点から変わった点（症例数の追加、解析のやり直し、結論の変更）を確認する。同じ内容の論文や proceedings が既に出ていないかも聞く
6. 設計書ファイルを作り、ここまでの内容を書き込む

### Phase 1: Research Question の精緻化

**目的:** 入力資料から Research Question を抽出し、PICO / FINER で構造化する。

**手順:**
1. 入力から推定される PICO を提示する（介入・曝露の比較でない研究は、下の「研究タイプ別の枠組み」に置き換える）
   ```
   P (Population): ...
   I (Intervention / Exposure): ...
   C (Comparison): ...
   O (Outcome, Primary): ...
   O (Outcome, Secondary): ...
   ```
2. 不明な要素を `[TBD]` にして、最大 5 個の質問を日本語で提示
3. ユーザー回答後、PICO を確定する
4. FINER チェック（Feasible / Interesting / Novel / Ethical / Relevant）を簡潔に評価し、弱点を指摘する
5. Research Question を 1 文の英語で提示（例: `Does X improve Y compared to Z in patients with W?`）
6. **Key message を 1 文で決める**: 読者がこの論文から持ち帰る内容を日本語 1 文で書き、ユーザーの同意を取る。以後の段落設計はすべてこの 1 文を支えるかどうかで取捨選択する
7. **主要評価項目は 1 つに絞る**: 複数挙がった場合は、どれを primary とするか、それをデータを見る前に決めていたかを確認する

**研究タイプ別の枠組み:**

| 研究タイプ | 整理する要素 |
|---|---|
| 介入・曝露の比較 | PICO |
| 診断精度 | Population / Index test / Reference standard / Target condition |
| 予後・予測モデル | Population / 予測因子またはモデル / Outcome / 予測する時点と期間 |
| 記述的研究（頻度・case series） | Condition / Context / Population |
| AI・機械学習 | 上のいずれかに加えて、学習データと検証データの独立性、AI 単独の性能か人との併用か、比較対象（専門医・非専門医・既存手法） |

**新規性（FINER の N）の確認:** 既報を知らずに Novel は判定できない。PubMed などの文献検索ツールがあれば、ユーザーに断ったうえで最も近い既報を 3〜5 本だけ確認し、本研究との違いを 1 行ずつ示す。ツールがなければ、最も近い既報をユーザーに尋ね、分からなければ `[要確認: 新規性]` として残す。網羅的な検索はここでは行わない。

### Phase 2: 研究デザインと方法論の確認

**目的:** Methods セクション設計に必要な骨格を固める。

**確認項目（質問は 3-5 個に絞る）:**
- 研究デザイン（RCT / prospective cohort / retrospective / case-control / cross-sectional / case series）
- 施設数・期間・症例数
- 主要評価項目（primary endpoint）と測定方法
- 統計解析計画の概要
- 倫理承認・登録（UMIN / jRCT / ClinicalTrials.gov など）
- 主要解析を事前に決めていたか、データを見てから決めたか（post hoc）
- 解析対象集団と欠測の扱い

**アウトプット:** 研究デザインの 1 段落サマリー（日本語）+ 該当する報告ガイドラインの明示。介入試験は CONSORT、観察研究は STROBE、診断精度は STARD、予測モデルは TRIPOD、系統的レビューは PRISMA、質改善は SQUIRE、症例報告は CARE。AI を扱う研究は AI 拡張版（CONSORT-AI、STARD-AI、TRIPOD+AI、CLAIM、DECIDE-AI）のうち該当するものを併記する。どれに当たるか迷う場合は候補を 2 つ挙げてユーザーに選んでもらう。

### Phase 3: IMRAD アウトライン設計（段落レベルの具体提案 + 反復修正）

**目的:** 論文構成を段落レベルで設計する。**ここが本スキルの中心**。各段落について「実際にどのような内容を、どのような論理展開で書くか」を日本語で 3-6 文の具体的な叩き台として提示し、ユーザーに修正させる反復プロセスを回す。

#### Phase 3 の進め方（重要）

1. **一度に全 IMRAD を出さない**。Introduction → Methods → Results → Discussion の順に、**1 セクションずつ**具体案を提示する
2. 各セクションを提示したら、**必ずユーザーに修正・追加・削除を求めるプロンプト**を出す（例: 「この方向性で進めてよろしいですか？修正したい段落があれば番号で指定してください」）
3. ユーザーの修正を反映したら次のセクションに進む
4. 全セクション確定後に Phase 4 へ

#### 各段落の具体案に含めるべき要素

各段落について、以下を日本語で明記する:

- **この段落で主張したいこと（1 文の thesis）**
- **論理展開（3-6 文レベルの具体的な中身）**— 「○○という背景がある。しかし△△が不明である。そこで本研究は…」のように、実際に書かれる内容を日本語で草案する
- **引用が必要そうな箇所**（`[要引用: ○○についてのメタ解析]` のようにマーク）
- **この段落に入れるべき具体的な数値・用語**（ユーザー提供情報から抽出）

#### セクション別のテンプレート

##### Introduction（3 段落構成）

```
### Paragraph 1 (Known — 疾患・領域の背景)
**主張:** [この領域で何が確立されているか]
**内容案（日本語で 3-5 文）:**
1. [領域の臨床的重要性を 1 文で]
2. [現在の標準治療・診断法]
3. [既存研究で示されてきたこと（[要引用]）]
4. ...

### Paragraph 2 (Gap — 未解決問題)
**主張:** [何がまだ分かっていないか]
**内容案:**
1. [既報の限界 1: 例えば単施設・小規模]
2. [既報の限界 2: 例えば real-world data がない]
3. [それゆえ臨床判断に困る状況の説明]

### Paragraph 3 (Purpose — 本研究の目的)
**主張:** [本研究で何を明らかにするか]
**内容案（2-3 文のみ）:**
1. 研究目的の 1 文
2. 主要評価項目の明示
3. （任意）仮説
**禁止:** 結果の先取り
```

##### Methods（サブヘディングごとに 2-4 文の内容案）

各サブヘディング（Study design / Participants / Exposure / Outcomes / Statistical analysis / Ethics）について、「どの情報をどの順序で書くか」を日本語で具体的に記述する。サブヘディングは研究タイプに合わせて差し替える（診断精度なら Index test / Reference standard、AI 研究なら Dataset / Model development / Evaluation を加える）。事前に決めていた解析と事後の解析は分けて書く。ユーザー提供済みの情報はそのまま転記、不明な項目は `[TBD: ○○]` と明示。

##### Results（段落または小見出しごとに内容案）

```
### Study flow
**内容案:** 対象期間の総検査数 N 例 → 組み入れ基準適合 N 例 → 除外 N 例 → 最終解析対象 N 例 の流れを 2-3 文で記述。Figure 1 を参照。

### Baseline
**内容案:** Table 1 の要点を 2-3 文で記述。群間差がある変数があれば明示。

### Primary outcome
**内容案:** [primary endpoint] は [群 A] で X%、[群 B] で Y% であった（差 Z%、95%CI、P 値）。絶対差と相対指標の両方を示す。調整解析やマッチング後の結果があれば併記する。数値は確定値だけを書き、未確定は `[TBD]`。
**禁止表現:** suggest / indicate / consistent with / mechanism

### Secondary outcomes
**内容案:** [secondary 1], [secondary 2] ... をそれぞれ 1-2 文で。
```

##### Discussion（5 段落構成）

```
### Paragraph 1 (Summary)
**主張:** 本研究の主要所見の要約
**内容案（3-4 文、具体的数値は避け定性的に）:**
1. 研究目的の再掲
2. 主要所見の要点
3. 臨床的意味合いの予告

### Paragraph 2 (Literature context 前半)
**主張:** 主要所見を既存文献と比較する
**内容案:**
1. 既報 A との一致点（[要引用]）
2. 既報 B との相違点とその理由
3. 本研究の値が妥当である根拠

### Paragraph 3 (Literature context 後半 / Mechanism)
**主張:** なぜこの結果が得られたか、臨床的にどう解釈するか
**内容案:**
1. 結果のメカニズム的解釈
2. サブグループ所見の意味
3. 臨床応用への示唆

### Paragraph 4 (Limitations & Strengths)
**内容案:** Limitations 3-4 点（後ろ向き、施設間異質性、etc.）、Strengths 2-3 点（多施設、大規模、etc.）。各 limitation には「結果をどちら向きに歪めうるか」を 1 行添える

### Paragraph 5 (Conclusion)
**内容案（2-3 文のみ）:**
1. 本研究の結論の 1 文
2. 臨床実践への示唆
3. 今後の研究の方向性
```

#### ユーザーへの提示と反復修正

各セクションの具体案を提示した直後に、以下のような形でフィードバックを求める:

> **このセクションについて確認させてください:**
> - この方向性で進めてよろしいですか？
> - 修正したい段落があれば番号で指定してください（例: 「Paragraph 2 の Gap を◯◯に変更」）
> - 追加・削除したい内容はありますか？
> - 次のセクションに進んでよろしいですか？

ユーザーの修正を反映した版を再提示し、合意が取れてから次のセクションへ進む。

### Phase 4: 追加解析・Figure / Table 案の提示

**目的:** 現在の解析で足りないものを洗い出し、査読耐性のある figure 構成を提案する。

**チェック項目:**
- Primary endpoint の効果量と 95%CI は示せるか
- サブグループ解析は必要か（年齢・性別・施設・重症度など）
- 感度解析（sensitivity analysis）は必要か
- 欠損値の扱いは妥当か
- Figure 構成案（通常 3-5 枚）
  - Figure 1: Flow diagram
  - Figure 2: Primary result の可視化（Kaplan-Meier / forest plot / box plot など）
  - Figure 3: サブグループまたはメカニズムの図
- Table 構成案（通常 2-3 枚）
  - Table 1: Baseline
  - Table 2: Primary / Secondary outcomes
  - Table 3: 多変量解析 / サブグループ

**各提案には「なぜ必要か」の 1 行理由を付ける。**

**提案の出し方:**
- 追加解析は「必須（これがないと主張が成り立たない）／推奨（査読で求められやすい）／任意」の 3 段階に分ける
- これから追加する解析は事後解析（post hoc）になる。論文では探索的と明記する前提で提案する
- 図表の数は投稿先の上限に収める。超える分は Supplementary に回す案を示す。上限が未確認なら `[TBD]`
- **想定される査読コメント**を 3〜5 個挙げ、それぞれ「追加解析で対処する」「Methods に書いて対処する」「Limitation として書く」のどれで扱うかを決める

### Phase 5: 設計書の出力

Phase 0 から追記してきた設計書を次の構成に整え、その環境のファイル提示の手段でユーザーに渡す:

**ファイル名:** `manuscript-design_{YYYYMMDD}.md`

**構成:**
```markdown
# Manuscript Design: {仮タイトル}

Date: YYYY-MM-DD
Input source: {抄録 / スライド / メモ}
Target journal / Article type: {誌名 / 種別、未定なら [TBD]}
Limits: {本文語数 / 抄録語数 / 図表数 / 文献数、未確認なら [TBD]}
Reporting guideline: {CONSORT / STROBE / STARD / TRIPOD+AI など}
Key message: {日本語 1 文}

## 1. Research Question
- PICO (table)
- FINER evaluation
- One-sentence research question (English)

## 2. Study Design Summary
- Design type
- Applicable EQUATOR guideline
- 1-paragraph summary

## 3. IMRAD Outline
**Phase 3 でユーザーと合意した「段落レベルの具体的内容案」をそのまま転記する。**
各段落について、主張（thesis）・内容案（日本語 3-5 文）・引用必要箇所（[要引用: ...]）・
使用する具体的数値 を含めること。単なる見出しリストにしない。

## 4. Additional Analyses & Figure/Table Plan
- Proposed additional analyses (with rationale)
- Figure list
- Table list

## 5. Confirmed Numbers
- 執筆で使ってよい確定数値の表（項目 / 値 / 出所）。ここにない数値は本文に書かない

## 6. Anticipated Reviewer Concerns
- 想定される査読コメントと対処方針（追加解析 / Methods に記載 / Limitation）

## 7. Open Questions / TBD
- [TBD] 項目リスト

## 8. Next Steps
- 執筆前に片付けること（追加解析の実施、[TBD] の解消）
- `clinical-paper` スキルでの執筆開始セクションの推奨（通常 Methods から）
```

**最後に次のアクションを提案:**
> 設計書を保存しました。次のステップとして、`clinical-paper` スキルで Methods セクションから執筆を開始することをお勧めします。

---

## 関連スキル

以下は入っていれば使う。入っていなくても本スキルは単独で完結する。

- **`clinical-paper`** — 本スキルで設計した後の実際のセクション執筆に使用。設計書をそのまま渡す
- **`academic-write`** — ドラフトの英文校正・推敲
- 文献検索用のスキル（`pubmed-search`、`pubmed-literature-review` など）— 新規性確認や類似研究の系統的な調査
- ファイル読み込み用のスキル（`pptx`、`pdf-reading` など）— 入力がスライド / PDF の場合
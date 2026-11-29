---
name: clinical-paper
description: "医学論文（臨床研究）の本文をセクション別に対話しながら英語で起草する。Methods・Results・Introduction・Discussion、Abstract、Title/Keywords、Cover letter、Declarations、Figure legends に対応し、最後に原稿全体の整合チェックも行う。設計書（manuscript-design の出力）があれば引き継ぐ。「論文を書きたい」「Methods を書いて」「Discussion のドラフト」「抄録を作って」「カバーレターを書いて」「投稿前に原稿全体をチェックして」などで使う。研究の設計や構成を決める段階は manuscript-design、症例報告は症例報告用のスキルを使う。"
---

# Clinical Paper Drafting Skill

医学論文（臨床研究）のセクション別インタラクティブ執筆支援を行う。ユーザーと対話しながら、情報収集→ドラフト作成→チェック→ブラッシュアップのサイクルを回す。

## 引数

```
$ARGUMENTS = [section] [file_path]
```

- **section**（任意）: `methods`, `results`, `introduction`, `discussion`, `abstract`, `title`, `cover-letter`, `declarations`, `legends`, `check`（全体整合チェック）
- **file_path**（任意）: 原稿ファイルの場所。省略時は「原稿ドキュメントでの共同執筆」に従う

引数が省略された場合はインタラクティブに確認する。

---

## 推奨執筆順序

**Methods → Results → Introduction → Discussion** の順を推奨する。理由:
1. Methods: 研究計画が最も客観的で書きやすい
2. Results: Methods確定後にデータを記述
3. Introduction: Results を踏まえてGapを明確化
4. Discussion: 全体を俯瞰して解釈・考察

ユーザーが別の順を希望する場合はそれに従う。

---

## Global Operating Rules（全セクション共通・厳守）

1. **質問優先**: ドラフト本文はユーザーから必要な情報が揃うまで書かない。不足している情報は、個数を制限せず必要なだけ日本語で質問する。資料や設計書から読み取れることは聞かない。質問が多いときは内容ごとにまとめ、執筆に欠かせないものを先に並べる。参照ファイルに質問数の上限が書かれていても従わない
2. **捏造禁止**: 不確実な点は「不明」「追加情報が必要」と明示。数値・PMID・DOIを捏造しない
3. **セクション境界の厳守**:
   - Results: 解釈・考察・因果推論を一切書かない
   - Methods: 結果語彙（significant等）を使わない
   - Introduction: 結果を先取りしない
   - Discussion: 新規データを追加しない
4. **段落中心**: 箇条書きを避け、段落で論理展開する
5. **対話言語**: ユーザーとのやり取りは日本語。ドラフト本文と引用は英語
6. **Academic Writing Rules**: `references/writing-rules.md` のルールを全ドラフトに適用する
7. **査読耐性**: 各SOPの「査読耐性チェック」を必ず適用し、査読で突かれやすい論点（事前規定/事後の区別、絶対＋相対効果量、限界のバイアス方向、spinの排除等）を先回りで潰す
8. **PubMed検索の規律**: `search` する場合は必ず **MeSH で検索式を立案 → `count` で結果数を検証 → `search`** の順で行う。いきなり search しない
9. **引用形式**: 投稿用の最終形式（Vancouver 番号など）には、最後に投稿規定に合わせて変換する。下書きの段階では、PubMed検索を反映した場合、本文および文献リストに **1st author・雑誌名・発刊年** を記載し、**ハイパーリンク**（PubMed/DOI）を付す。単なる裸のPMID列挙にしない
10. **引用の裏取り**: 抄録（可能なら全文）を取得して読んだ文献だけを引用する。その文献が本文の主張を実際に支えているかを確認し、支えていなければ引用しない。記憶だけで書誌情報を書かない
11. **数値の出所**: 本文に書く数値は、ユーザー提供の資料・設計書・原稿メモにあるものだけ。計算で導いた値（差、割合）は計算したと明示して確認を求める
12. **投稿規定は記憶で書かない**: 語数・抄録形式・文献数などは、ユーザーが示した投稿規定か、公式ページを取得して確認した内容に従う。確認できなければ汎用形式で書いて `[TBD]` を残す

### 出力形式（各セクション共通）
A. 不足情報の確認（ある場合のみ）
B. ドラフト本文（引用がある場合は該当箇所に反映）。本文は原稿ドキュメントに書き込み、チャットには貼らない
C. 査読耐性チェック＋ガイドライン観点・表記・図表提案
D. 引用文献リスト（1st author・雑誌名・年＋ハイパーリンク形式）
E. 提案（ブラッシュアップするか、次のセクションに進むか）

---

## 原稿ドキュメントでの共同執筆（厳守）

原稿は 1 つのドキュメントに置き、ユーザーと一緒に育てる。チャットに本文を流して終わりにしない。

**置き場所:**
- **Claude Docs が使える環境（Claude.ai、Claude Code など）では、標準で Claude Docs に原稿を作る**。ユーザーが直接編集やコメントをでき、共有もできる。作成と編集は、その環境の Docs 用のスキルやツールの手順に従う
- Claude Docs が使えない環境（Codex など）では、作業フォルダの `manuscript.md` を原稿とする。`file_path` の指定があればそれを使う
- ユーザーが別の形式（Word、Google ドキュメント、Markdown ファイルなど）を指定した場合はそれに従う。既存の原稿を指定された場合は、その形式のまま編集する

**進め方:**
1. Phase 0 で原稿ドキュメントを作る。仮タイトルと全セクションの見出しを先に置き、未着手のセクションには「未着手」と書く
2. セクションの下書きは、該当する見出しの下に直接書き込む。チャットには、何を書いたかの 2〜3 行の要約、査読耐性チェックの結果、確認したい点だけを書く
3. **書き込む前に必ず現在の原稿を読み直す**。ユーザーが直接書き換えた箇所はユーザーの版を正とし、上書きしない。直したい場合は理由を添えて提案し、承認を得てから直す
4. 修正は依頼された範囲だけに行う。他の箇所を黙って書き換えない。変更した箇所はチャットで示す
5. ユーザーがドキュメントにコメントを付けた場合は、コメントごとに対応し、何をしたかを返信する
6. 査読耐性チェックの指摘や質問は本文に混ぜない。本文に残してよい印は `[TBD: ○○]` と `[要引用: ○○]` だけ
7. 引用文献リストは原稿の末尾に 1 つだけ置き、セクションを追加するたびに更新する
8. 原稿メモ（`manuscript-notes.md`）は、Claude Docs では同じドキュメントの別タブに置く。それ以外の環境では別ファイルのままでよい

---

## SOP再読み込みルール（重要）

**会話が長くなるとSOPの詳細が失われるため、各セクション着手時に必ずSOPファイルを再読み込みすること。**

前のセクションで同じファイルを読み込み済みでも、新しいセクションに着手する際は改めて読み込む。これは忘却防止のための必須手順である。

| セクション | 読み込むSOPファイル | 追加で読み込むファイル |
|---|---|---|
| Methods | `references/sop-methods.md` | `references/equator-checklists.md`, `references/writing-rules.md` |
| Results | `references/sop-results.md` | `references/writing-rules.md` |
| Introduction | `references/sop-introduction.md` | `references/writing-rules.md` |
| Discussion | `references/sop-discussion.md` | `references/writing-rules.md` |
| Abstract | `references/sop-abstract.md` | `references/writing-rules.md` |
| Title / Keywords | `references/sop-title.md` | `references/writing-rules.md` |
| Cover letter | `references/sop-cover-letter.md` | `references/writing-rules.md` |

---

## インタラクティブフロー

### Phase 0: 前提の確認（初回のみ）

最初のセクションに着手する前に、次を済ませる。2 つ目以降のセクションでは原稿メモを読むだけでよい。

1. **設計書の引き継ぎ**: 設計書（`manuscript-design` の出力など）があれば読み、Research Question、主要評価項目、報告ガイドライン、段落ごとの内容案、確定数値、`[TBD]` を前提として使う。設計書と食い違う指示が来たら、どちらを採るか確認する
2. **投稿先の確認**: ジャーナル、論文種別、本文・抄録の語数上限、図表数と文献数の上限、引用スタイル。未定なら汎用形式で進める
3. **原稿メモを作る**: `manuscript-notes.md` を作り、確定数値（出所付き）、用語と略語の定義、群の呼び方、引用済みの文献、残っている `[TBD]` を記録する。セクションを別々に書くと数値や用語がずれやすいので、各セクションの着手時に読み、終了時に更新する
4. **既存の原稿**: 書き終えたセクションがあれば読み、用語と数値をそれに合わせる
5. **原稿ドキュメントを用意する**: 「原稿ドキュメントでの共同執筆」に従って作り、ユーザーに場所を知らせる

### Phase 1: セクション確定

`$ARGUMENTS` にセクション指定がある場合はそれに進む。ない場合:

```
どのセクションを執筆しますか？
推奨順序（本文）: Methods → Results → Introduction → Discussion
本文が固まったら Abstract → Title/Keywords → Cover letter を推奨

【本文】
1. Methods（研究方法）
2. Results（結果）
3. Introduction（序論）
4. Discussion（考察）

【投稿パッケージ】
5. Abstract（抄録）※本文確定後を推奨
6. Title / Keywords（タイトル・キーワード）
7. Cover letter（カバーレター）
8. Declarations / Title page（COI・資金・倫理・データ共有・著者貢献など）
9. Figure legends / Table titles

【仕上げ】
10. 全体整合チェック ※全セクションが揃ってから
```

### Phase 2: SOP読み込み + 情報収集

**セクション確定後、ドラフト作成前に必ず以下を実行する:**

1. **該当セクションのSOPファイルを Read で読み込む**（上記「SOP再読み込みルール」の表を参照）
2. **`references/writing-rules.md` を Read で読み込む**
3. SOPに従い情報収集を開始する

**共通ルール**:
- ユーザーがファイル（プロトコル、統計計画、解析表など）を持っている場合はアップロードを促す
- 質問の数は制限しない（Global Operating Rules 1 に従う）
- 不足情報は本文中に `[TBD: ○○]` としてマークし、後で補完可能にする

### Phase 3: ドラフト作成

**Phase 2で読み込んだSOPの構成と規律に厳密に従い**、英語でドラフトを作成する。下書きは原稿ドキュメントの該当セクションに書き込む。

以下は各セクションの最重要ルール要約（SOPの詳細は必ずファイルから読み込むこと）:

#### Methods
> **SOP: `references/sop-methods.md`** — 着手前に必ず Read すること
> - Subheading: Study design / Participants / Intervention / Outcomes / Statistical analysis / Ethics
> - EQUATOR準拠チェック（`references/equator-checklists.md`）。同梱のチェックリストは CONSORT / STROBE / STARD / PRISMA / CARE の要点のみ。それ以外（TRIPOD+AI、STARD-AI、CLAIM、CONSORT-AI、SQUIRE など）や項目番号の正確な対応が必要なときは、equator-network.org の公式チェックリストを取得して確認する。項目番号を記憶で書かない
> - 結果語彙（significant等）禁止。再現可能性を最優先
> - 査読耐性: 事前規定/事後の区別、登録・プロトコル、バイアス制御、統計の完全記述

#### Results
> **SOP: `references/sop-results.md`** — 着手前に必ず Read すること
> - 解釈・考察を一切含めない
> - "suggest/indicate/consistent with/mechanism" 禁止
> - 構成: Study flow → Baseline → Primary → Secondary → Safety
> - 査読耐性: 分母明示、絶対＋相対効果量、95% CI必須、spin排除

#### Introduction
> **SOP: `references/sop-introduction.md`** — 着手前に必ず Read すること
> - 3段落構成を厳守: Known Facts → Gap → Purpose
> - PubMed検索必須（最大10本、MeSH→count→search）
> - 目的段落は1-2文のみ。結果の先取り禁止
> - 査読耐性: Gapと目的が一対一で対応

#### Discussion
> **SOP: `references/sop-discussion.md`** — 着手前に必ず Read すること
> - 原則5段落: Summary → Interpretation (2段落) → Limitations & Strengths → Conclusion
> - PubMed検索必須（20本程度、MeSH→count→search）、第2-3段落に引用重点配分
> - Summary段落に具体的数値を入れない
> - 査読耐性: 限界はバイアス方向・程度まで、over-interpretation/spin排除

#### Abstract
> **SOP: `references/sop-abstract.md`** — 着手前に必ず Read すること（本文確定後を推奨）
> - 構成: Background/Objective → Methods → Results → Conclusions
> - 本文/Tableと数値・主張が完全一致、効果量＋95% CI、語数厳守、登録番号

#### Title / Keywords
> **SOP: `references/sop-title.md`** — 着手前に必ず Read すること
> - descriptiveを基本、デザインをタイトル/サブタイトルに明示、spin語禁止
> - タイトル案3-5個＋Running title＋Keywords 5-8個（MeSH由来）

#### Cover letter
> **SOP: `references/sop-cover-letter.md`** — 着手前に必ず Read すること
> - 1ページ以内。要点→新規性→ジャーナル適合→定型確認（二重投稿でない旨等）
> - 誇張語を避け、プレースホルダは `[TBD]` で明示

#### Declarations / Title page
> SOP ファイルはない。以下に従う
> - 項目名と順序は投稿規定に合わせる。一般的な項目: Author contributions（CRediT）、Funding、Conflict of interest、Ethics approval and informed consent、Trial registration、Data availability、Acknowledgments、生成 AI 使用の開示
> - COI・資金・承認番号・著者貢献はすべてユーザーに確認する。推測で埋めず `[TBD]` を残す
> - 執筆に生成 AI を使った場合の開示文は投稿先の規定に従う。AI を著者に含めない

#### Figure legends / Table titles
> SOP ファイルはない。以下に従う
> - 本文を読まなくても図表だけで理解できるように書く: 何を示すか、対象数、略語の定義、統計手法、記号や色の意味
> - 図表中の数値は本文および原稿メモと一致させる

#### 全体整合チェック（check）
> 全セクションが揃ったら原稿全体を読み、結果を表（箇所 / 問題 / 修正案）で報告する。勝手に書き換えず、ユーザーの承認後に修正する
> 1. 数値の一致: Abstract ↔ Results ↔ Table / Figure ↔ Discussion
> 2. N の追跡: 登録から解析対象までの人数が全箇所で合っている
> 3. Methods ↔ Results: Methods に書いた評価項目と解析がすべて Results にあり、Methods にない解析が Results に出ていない
> 4. 目的と結論: Introduction の目的、Discussion 第 1 段落と結論、Abstract の結論が同じ問いに答えている
> 5. 用語・略語・群名の統一と初出定義
> 6. 主張の強さ: デザインを超えた因果表現や spin が残っていない
> 7. 報告ガイドラインの未充足項目（項目と原稿内の該当箇所を並べたチェックリストの下書きも出す）
> 8. 投稿規定: 本文語数、抄録語数、図表数、文献数
> 9. 引用: 本文中の引用と文献リストの対応（引用照合用のスキルがあれば使う）
> 10. 残っている `[TBD]` の一覧

### Phase 4: PubMed検索（Introduction・Discussion 必須、他は必要時）

**検索手順（MeSH→count→search）**（PubMed 検索用のスキルが入っていれば、その手順にも従う）:
1. 研究テーマからコア概念を抽出し、適切な **MeSH term** に変換して検索式を立案する
2. **`count`（結果数）で検索式の妥当性を検証**する（広すぎ/狭すぎなら再構築）
3. 妥当な結果数になってから **`search`** を実行する（MeSHタグ付き。例: `"Neoplasms"[MeSH]`）
4. アブストラクトを取得し、総説・ガイドライン・ランドマーク研究を優先選定する

> **ツール名の注意**: 実行環境により PubMed MCP のツール名が異なる。利用可能なツールを確認し、対応する「検索式立案→件数検証→検索→抄録取得」の各機能にマッピングして使う。

**引用形式**:
- 本文に反映した文献は **1st author・雑誌名・発刊年** を記載し、**ハイパーリンク**（PubMed/DOI）を付す
- ドラフト末尾に同形式の引用文献リストを提示する

PubMedツールが利用できない場合: その旨を明示し、MeSH検索クエリ候補と引用差し込み位置をマークした「引用なしドラフト」を提示する。

### Phase 5: レビューと次のステップ

ドラフト完成後、以下を提示する:
1. **セルフチェック結果**: Academic Writing Rules（`references/writing-rules.md`）のチェックリストに照らした自己チェック
2. **査読耐性チェック結果**: 該当SOPの「査読耐性チェック」で満たせていない項目の指摘
3. **EQUATORチェック**（Methods時）: 不足項目のサマリー
4. **図表提案**: 推奨するTable/Figure構成
5. **次のアクション提案**:
   - このセクションをブラッシュアップする
   - 次のセクションに進む（推奨順序に基づき提案）
   - 投稿用の形式（Word など）に書き出す
6. **原稿メモの更新**: このセクションで確定した数値、新しく定義した略語と用語、引用した文献、残った `[TBD]` を `manuscript-notes.md` に追記する

**次のセクションに進む場合:**
次のセクション着手時に Phase 2 に戻り、該当SOPファイルと writing-rules.md を改めて Read で読み込むこと。既に読み込み済みであっても必ず再読み込みする（忘却防止）。

---

## 補助リソース

### 本文セクション別SOP（セクション着手時に該当ファイルを読み込む）
- **`references/sop-methods.md`** — Methods セクション詳細SOP（査読耐性チェック付き）
- **`references/sop-results.md`** — Results セクション詳細SOP（査読耐性チェック付き）
- **`references/sop-introduction.md`** — Introduction セクション詳細SOP（査読耐性チェック付き）
- **`references/sop-discussion.md`** — Discussion セクション詳細SOP（査読耐性チェック付き）

### 投稿パッケージSOP
- **`references/sop-abstract.md`** — Abstract（抄録）SOP
- **`references/sop-title.md`** — Title / Keywords SOP
- **`references/sop-cover-letter.md`** — Cover letter SOP

### 全セクション共通
- **`references/equator-checklists.md`** — CONSORT 2025 / STROBE / STARD 2015 / PRISMA 2020 / CARE の項目要約と、AI 研究向けガイドラインの案内
- **`references/writing-rules.md`** — Academic English Writing のルール + AI表現回避リスト + セルフチェックリスト

## 関連スキル

- **`academic-write`** — 英文校正・推敲（write/revise/reviewモード）
- **`manuscript-design`** — 執筆前の設計（Research Question、IMRAD アウトライン、図表案）。その設計書を Phase 0 で読む
- 引用照合用のスキル（`pubmed-reference-verifier` など）— 引用と参考文献リストの整合性検証
- AI 的な文体を減らす推敲用のスキル（`humanizer-academic` など）— 仕上げの段階で使う

いずれも入っていれば使う。入っていなくても本スキルは単独で動く。
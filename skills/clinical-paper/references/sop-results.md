# Results SOP

> **このファイルは Results セクション着手時に必ず読み込むこと。**
> 同時に `writing-rules.md` も読み込むこと。

---

## ゴール

解釈を一切含めず、Methodsで規定した順に結果を過不足なく報告するResults草案を作成する。査読で問われる「数字の透明性」を担保する。

## 入力（ユーザーに求める最小情報）

- 対象背景（Demographics; Table 1相当）: N、年齢、性別、主要共変量、群別比較
- 主要アウトカム（Main Results）: 群別/時点別の数値、効果量、95% CI、P値
- 追跡期間、欠測数、除外数、解析対象（ITT/PP等）

不足があれば質問は最大5個まで。

## ルール（最重要・厳守）

- **解釈・考察・因果推論を一切含めない**
- 禁止語彙: "suggest / indicate / consistent with / associated with（因果含意）/ mechanism / clinically meaningful / importantly / interestingly / as expected"
- 数値の単純羅列を避け、Table/Figure参照の文で導く

## 査読耐性チェック（Results特有・厳守）

1. **全参加者の帰結を追える**: 登録→適格→解析対象の人数が一致し、除外・脱落・欠測の数と理由が明示されている（Figure 1参照）。
2. **分母を常に明示**: 割合には必ず分子/分母を添える（例: 45% [27/60]）。
3. **効果量は絶対＋相対の両方**: リスク差（絶対）とリスク比/オッズ比/ハザード比（相対）を併記する。相対値だけの報告は査読で必ず指摘される。
4. **95% CI を必須化**: P値のみの報告を避け、効果推定値には常に95% CIを添える。
5. **スピン(spin)の排除**: 主要アウトカムが有意でない場合に副次・サブグループを強調しない。主要結果を最初に、事実として述べる。
6. **事前規定 vs 探索的の区別**: サブグループ・感度解析は「事前規定」か「探索的(exploratory)」かを明示する（Methodsと整合）。
7. **有効数字と単位の統一**: P値の表記規則（例: P<0.001）、小数桁、単位を全体で統一する。
8. **本文とTable/Figureの数値一致**: 本文の数値がTable/Figureと矛盾しない。本文はハイライトのみ、網羅はTableに委ねる。

## 推奨構成（Methodsの順序に対応させる）

1. Study flow / analyzed population（Figure 1参照を推奨）
2. Baseline characteristics（Table 1参照）
3. Primary outcome（Table 2 / Figure 2参照）
4. Secondary outcomes（primaryと明確に分ける）
5. Subgroup / sensitivity analyses（事前規定か探索的か明記）
6. Adverse events / safety（該当時）

## 書き方の規律

- 所見は過去形
- Results/Discussionは能動態を優先（`writing-rules.md` 第8項）
- 1文に複数の独立した結果を詰め込まない（第10項）

## ドラフト完成時の出力

- 推奨する図表構成案（Table 1, Figure 1...）と、各図表に載せるべき指標
- 査読耐性チェックで満たせていない項目（絶対効果量の欠落、CI欠落等）の指摘

# Clinical Paper Writing Agent

[English](README.md)

臨床研究の論文を、設計と執筆の2段階で対話しながら進めるための Claude Code / Codex 用プラグインです。対話は日本語、原稿は英語で書きます。

> 学術原稿の作成支援であり、医療行為の助言ではありません。

## 含まれるスキル

| スキル | 役割 | 入力 | 出力 |
|---|---|---|---|
| `manuscript-design` | 設計 | 学会抄録、発表スライド、生データの説明、研究メモ | Markdown の設計書（本文は書きません） |
| `clinical-paper` | 執筆 | 設計書、確定したデータ | 各セクションの英文下書き |

### manuscript-design（設計）

1. **入力の確認**: 資料を読み、理解した内容を要約して確認します。投稿先と語数・図表数の上限もここで聞きます。
2. **Research Question**: PICO / FINER で整理します。診断精度、予測モデル、AI 研究には、それぞれに合った枠組みを使います。
3. **研究デザイン**: デザインを確定し、該当する報告ガイドライン（CONSORT、STROBE、STARD、TRIPOD+AI など）を示します。
4. **IMRAD アウトライン**: Introduction から順に、段落ごとの主張と内容案を1セクションずつ提示し、修正を反映します。
5. **追加解析と図表**: 必須・推奨・任意に分けて提案し、想定される査読コメントへの対処方針も決めます。
6. **設計書の出力**: 確定数値と出所、未決事項（`[TBD]`）を含む設計書を出力します。

### clinical-paper（執筆）

1. **前提の確認**: 設計書を読み、投稿先を確認し、確定数値と用語をまとめた原稿メモを作ります。
2. **セクションの選択**: Methods → Results → Introduction → Discussion の順を勧めます。Abstract、Title / Keywords、Cover letter、Declarations、Figure legends にも対応します。
3. **情報収集と下書き**: セクションごとの手順書に従って必要なだけ質問し、英語で下書きを書きます。情報がない箇所は `[TBD]` と記し、作りません。
   - **原稿は1つのドキュメントで共同執筆します**: Claude Docs が使える環境（Claude.ai、Claude Code など）では標準で Claude Docs、使えない環境では `manuscript.md` に書き込みます。著者が直接書き換えた箇所は上書きしません。
4. **査読耐性チェック**: 事前規定と事後解析の区別、絶対効果と相対効果の併記、限界のバイアス方向、spin の有無などを点検します。
5. **全体整合チェック**: 全セクションが揃ったら、数値の一致、Methods と Results の対応、目的と結論の対応、報告ガイドラインの未充足項目を点検します。

## インストール

### Claude Code

```
/plugin marketplace add masa-med-ai/clinical-paper-writing-agent
/plugin install clinical-paper-writing-agent@clinical-paper-writing-agent
```

### Codex

```
codex plugin marketplace add masa-med-ai/clinical-paper-writing-agent
codex plugin add clinical-paper-writing-agent@clinical-paper-writing-agent
```

## 文献検索について

セッションで使える PubMed 検索ツール（[pubmed-review-tools](https://github.com/masa-med-ai/pubmed-review-tools) プラグインや PubMed コネクタなど）を使います。検索は MeSH で検索式を立て、件数を確かめてから実行します。ツールが使えない場合は、検索式の候補と引用を入れる位置を示した下書きを出すだけで、文献を作ることはしません。

## データを入力する前に

氏名、患者 ID、生年月日など個人を特定できる情報は取り除いてください。研究データの取り扱いは、所属施設の規定と倫理審査で承認された範囲に従ってください。

## 注意

- 出力は下書きです。数値と引用の正確さ、投稿先の AI 利用に関する規定の遵守は、著者の責任で確認してください。
- `references/equator-checklists.md` は、CONSORT 2025、STROBE、STARD 2015、PRISMA 2020、CARE のチェックリストを点検用に日本語で要約したもので、公式の翻訳ではありません。ジャーナルに提出する場合は、[EQUATOR Network](https://www.equator-network.org/) から公式版を入手してください。

## 関連プラグイン

- [case-report-writing-agent](https://github.com/masa-med-ai/case-report-writing-agent): 症例報告の執筆
- [academic-writing-agent](https://github.com/masa-med-ai/academic-writing-agent): 英文の校正と推敲

## ライセンス

MIT。ただし `skills/clinical-paper/references/equator-checklists.md` は各報告ガイドラインのチェックリストを日本語で要約した翻案であり、[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)（非営利・出典表示）で提供します。

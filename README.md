# Clinical Paper Writing Agent

[日本語](README.ja.md)

A plugin for Claude Code and Codex that helps clinical researchers turn a study into a manuscript in two stages, design and drafting, through a guided conversation. The dialogue is in Japanese; the manuscript is written in English.

> This plugin supports academic manuscript writing. It does not give medical advice.

## Skills

| Skill | Stage | Input | Output |
|---|---|---|---|
| `manuscript-design` | Design | Conference abstract, slides, description of raw data, research notes | A design document in Markdown (no manuscript text) |
| `clinical-paper` | Drafting | The design document and finalized data | English drafts of each section |

### manuscript-design

1. **Input check.** Reads your material, summarizes its understanding, and asks for the target journal and its limits on words, figures and tables.
2. **Research question.** Structured with PICO and FINER. Diagnostic accuracy, prediction model and AI studies get a framework that fits them.
3. **Study design.** Fixes the design and names the applicable reporting guideline (CONSORT, STROBE, STARD, TRIPOD+AI and others).
4. **IMRAD outline.** Proposes the claim and content of each paragraph, one section at a time, and revises with you.
5. **Additional analyses, figures and tables.** Sorted into required, recommended and optional, with a plan for the reviewer comments you are likely to receive.
6. **Design document.** Includes the confirmed numbers with their sources and the open items marked `[TBD]`.

### clinical-paper

1. **Preliminaries.** Reads the design document, confirms the target journal, and starts a manuscript note that holds the confirmed numbers and terms.
2. **Section choice.** The recommended order is Methods, Results, Introduction, Discussion. Abstract, Title and Keywords, Cover letter, Declarations and Figure legends are also covered.
3. **Questions and draft.** Follows a procedure for each section, asks as many questions as it needs, and drafts in English. Missing facts are marked `[TBD]`, never invented.
   - **The manuscript lives in one shared document.** Where Claude Docs is available (Claude.ai, Claude Code) the manuscript is written there by default; elsewhere it is `manuscript.md`. Text you edit yourself is not overwritten.
4. **Reviewer-proofing.** Checks prespecified versus post hoc analyses, absolute and relative effect sizes, the direction of bias in each limitation, and spin.
5. **Whole-manuscript check.** Once all sections exist, checks that numbers agree across sections, that Methods and Results correspond, that the conclusion answers the stated aim, and which reporting guideline items are still missing.

## Install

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

## Literature search

The skills use whatever PubMed search tool is available in your session (for example the [pubmed-review-tools](https://github.com/masa-med-ai/pubmed-review-tools) plugin or a PubMed connector). A query is built from MeSH terms and its result count is checked before the search runs. Without a search tool, the draft marks where citations are needed and lists candidate queries; it does not invent references.

## Before you paste data

Remove names, patient IDs, dates of birth and anything else that identifies a person. Handle research data within your institution's rules and the scope approved by your ethics committee.

## Notes

- The output is a draft. The authors remain responsible for the accuracy of the numbers and citations, and for compliance with the journal's policy on AI-assisted writing.
- `references/equator-checklists.md` summarizes the CONSORT 2025, STROBE, STARD 2015, PRISMA 2020 and CARE checklists in Japanese for checking a draft. It is not an official translation. Use the official checklists from the [EQUATOR Network](https://www.equator-network.org/) when a journal asks you to submit one.

## Related plugins

- [case-report-writing-agent](https://github.com/masa-med-ai/case-report-writing-agent): case report writing
- [academic-writing-agent](https://github.com/masa-med-ai/academic-writing-agent): English proofreading and revision

## License

MIT, except `skills/clinical-paper/references/equator-checklists.md`, which is a Japanese summary adapted from the reporting guideline checklists and is provided under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (non-commercial, with attribution to the original guideline groups).

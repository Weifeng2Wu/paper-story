# paper-story

**A storytelling coach for ML/AI papers, distilled from 2,444 accepted 2026 oral/spotlight papers.**

[中文说明](README_zh.md)

`paper-story` is an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude.
It helps you turn finished experiments into a paper whose story reviewers can follow *and believe*:

- writes or rewrites the **introduction**, **abstract** and **title** from your code repository and results;
- designs and critiques **Figure 1**;
- frames the **method section** and the **conclusion**;
- removes generic, machine-sounding prose **without** losing structure;
- keeps every claim **calibrated**: exact numbers, scope stated, cause words only where a controlled test supports them;
- runs a **reviewer-style check** before submission.

Target venues: AAAI, ACL, CVPR, ICLR, ICML (and similar ML/AI venues).

## Story serves the evidence

The skill is built around one rule: **story decides order and emphasis; it never changes what is claimed.**

- Every number comes from an evidence ledger built from your repo, with the same rounding and setting.
- Scope travels with the claim ("for GPT-5", "on English news"). Scope costs words, not numbers.
- Rigor narrows *where* a claim holds, not *how clearly* it is said: inside its scope, a finding is stated plainly.
- Limitations are the **author's call**. The skill lists each one, says which claim it affects and how the draft handles it by default (conservatively), and asks you to decide. It never drops one silently.
- It never invents a citation key, label or bibliography entry: missing ones become visible `\cite{TODO-…}` placeholders that the checker lists.

## Where the advice comes from

Not from writing folklore. Everything is derived from a study of **2026 oral / spotlight / highlight papers**
at AAAI, ACL, CVPR, ICLR and ICML whose LaTeX sources were on arXiv:

| Layer | Size | Method |
|---|---|---|
| Structural statistics | 2,444 papers | scripts over LaTeX sources (no model) |
| Sentence- and story-level statistics | 2,401 papers | `scripts/story_metrics.py` (shipped) |
| Close reading | 996 papers (~200 per venue) | fixed labelling guide, Claude Sonnet |

A pattern counts as a **convention** only when it appears in ≥10% of papers and in at least three of the five
venues; rarer moves are presented as options, never rules. All percentages describe accepted papers; they are
**associations, not causes of acceptance**. Details and caveats: [`paper-story/references/data-provenance.md`](paper-story/references/data-provenance.md).

The paper corpus itself is not redistributed here (the sources belong to their authors); only aggregate
statistics (`assets/norms.json`) and the analysis scripts that run on your own draft are included.

## What's inside

```
paper-story/
├── SKILL.md                     # workflow, rigor floor, writing rules
├── references/
│   ├── intro.md                 # paragraph roles, gap-first stats, number budget, diagnosis list
│   ├── figure1.md               # Figure 1 roles and caption conventions
│   ├── method-abstract-title.md # method opening, abstract moves, title, conclusion
│   ├── prose-and-claims.md      # generic prose, claim calibration, rhythm and density
│   ├── repo-mining.md           # building the evidence ledger from a code repo
│   ├── review.md                # reviewer-style check and triage
│   ├── venues.md                # per-venue differences
│   └── data-provenance.md       # where every number comes from
├── scripts/
│   ├── prose_check.py           # checks a full paper or draft parts (intro.tex, abstract.tex) against corpus norms
│   ├── story_metrics.py         # sentence/story metrics used to build the norms
│   └── scan_repo.py             # inventories a code repo for the evidence ledger
├── assets/norms.json            # corpus quantiles per venue
└── evals/                       # 3 test cases on fictional projects (skill-creator format)
```

`prose_check.py` needs only Python 3 (standard library):

```bash
python paper-story/scripts/prose_check.py paper/            # whole LaTeX project
python paper-story/scripts/prose_check.py intro.tex abstract.tex --bib refs.bib   # draft parts
```

## Install

**Claude Code:** copy the `paper-story` folder into `~/.claude/skills/` (or a project's `.claude/skills/`).

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

**Claude.ai / Claude desktop:** download `paper-story.skill` from the [Releases](../../releases) page and
upload it under Settings → Capabilities → Skills (where your plan supports skills).

Then just ask, in any language, for example:

> Here is my repo (`./`) and results in `results/`. Write the introduction and abstract for an ACL submission.

> My intro reads like AI wrote it. Polish `paper/intro.tex` without changing any claim.

> Give me a Figure 1 idea and check my title and abstract before the ICLR deadline.

## Evaluation

Three test cases on fictional projects (in `paper-story/evals/`): writing an intro and abstract from a code repo,
polishing a generic AI-written intro, and title/abstract/Figure 1 for a benchmark paper. Outputs from four
versions were graded **blind** (story 1–10, rigor 1–10, plus 9–10 checkable criteria per case):

| Version | Story | Rigor | Criteria passed |
|---|---|---|---|
| **paper-story (current)** | 7.7 | **9.0** | **97%** |
| earlier version without the rigor floor | **8.0** | 6.7 | 93% |
| first release | 7.3 | 7.3 | 83% |
| no skill | 6.7 | 5.3 | 79% |

The current version ranked first in all three cases. Caveats: one run per case and version, graded by a model
of the same family, so differences of about one point may be noise. The current version also costs more
(≈200k tokens, ≈14 min per task) because its reviewer passes run as independent sub-agents; those passes are
what found missing closest work and data issues in the tests.

## License

[MIT](LICENSE)

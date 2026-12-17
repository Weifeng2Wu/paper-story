<div align="center">

<img src="assets/banner.svg" width="100%" alt="paper-story">

<p>
<a href="README_zh.md"><img src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-README-E76F51?style=for-the-badge" alt="中文"></a>
<img src="https://img.shields.io/badge/Agent_Skill-Claude-7B61FF?style=for-the-badge" alt="Agent Skill for Claude">
<img src="https://img.shields.io/badge/Venues-AAAI_·_ACL_·_CVPR_·_ICLR_·_ICML-E9A23B?style=for-the-badge" alt="Venues">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3A86FF?style=for-the-badge" alt="MIT"></a>
</p>

</div>

paper-story is a Claude skill for writing ML papers. It writes and revises the introduction, abstract, title and Figure 1 from your code repository and results, and checks the draft against how accepted papers are written.

Those norms come from 2,444 oral, spotlight and highlight papers at AAAI, ACL, CVPR, ICLR and ICML 2026. We computed structural and sentence-level statistics over all of them and read 996 of them closely, about 200 per venue, labelling the role of every introduction paragraph, the gap, the insight, the claims and Figure 1.

## What the corpus shows

<img src="assets/corpus.svg" width="100%" alt="Corpus: 2,444 papers across five venues">

| Topic | Finding |
|---|---|
| Order | In 95% of papers the gap is stated before the method. The first gap sentence comes at a median 12% of the way into the intro; the method at 49%. |
| Insight | Method papers that state an explicit insight also state their novelty explicitly more often (97% vs 84%), and their claims are traceable to evidence more often (42% vs 26%). |
| Numbers | The median intro contains one number. 92% of papers have no paragraph with more than four. |
| Conditions | The most specific quarter of method papers states the conditions of its claims in 80% of cases; the most generic quarter in 40%. |
| Roadmap | 0.2% of intros end with a "the rest of this paper is organized as follows" paragraph. |
| Venues | 67% of CVPR intros end with a bullet list; 39% of ICLR intros end with the results; ICML papers use a formal argument as gap evidence twice as often as the average. |

A pattern is used as a default only when at least 10% of papers use it, in at least three of the five venues. Less common patterns are offered as options.

## Example

<img src="assets/before_after.svg" width="100%" alt="prose_check before and after">

An AI-written intro from our test cases, before and after paper-story. First sentence before:

> *In recent years, large language models (LLMs) have achieved remarkable success across a wide range of tasks, revolutionizing the landscape of artificial intelligence.*

After:

> *Reinforcement learning from verifiable rewards (RLVR) trains a large language model on problems whose answers can be checked automatically, such as competition mathematics.*

Later in the same intro, "many prompts are either too easy or too hard" became "58% of prompts at step 200 receive the same reward on all eight of their rollouts", a number taken from the project's results. The revision also cites three closely related methods that the draft had not mentioned.

## Features

- **From repository to paper.** Reads result tables, logs and notes, records every number and setting in an evidence ledger, and writes from that ledger.
- **Introduction structure.** Orders problem, gap, insight, method and results the way accepted papers at the target venue do.
- **Figure 1.** Chooses what the first figure should show (the problem, the idea or the main result) and drafts the figure brief and caption.
- **Generic prose.** Removes stock openers, inflated words and unsupported superlatives while keeping the structure, and adds what is missing: the insight, the conditions of each claim and pointers to the evidence.
- **Checker.** `prose_check.py` compares a draft with 2,401 accepted papers and reports each issue with its file and line.
- **Review before submission.** A separate review pass looks for missing related work, overclaims and inconsistencies in the data.

## How it works

<img src="assets/workflow.svg" width="100%" alt="Workflow">

The skill follows four rules throughout:

- Numbers come from your repository. A missing citation is written as `\cite{TODO-…}` and listed for you; nothing is invented.
- When a result holds only for one model or dataset, the sentence that states it says so.
- Within that scope, results are stated directly, with their numbers.
- Each limitation is listed with the claim it affects, and you decide how the paper handles it.

## Installation

Claude Code:

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

Claude.ai or the Claude desktop app: download `paper-story.skill` from [Releases](../../releases) and upload it under Settings → Capabilities → Skills.

Example requests:

```text
Here is my repo; results are in results/. Write the intro and abstract for an ACL submission.
Polish paper/intro.tex. It reads like AI wrote it. Do not change any claim.
Suggest a Figure 1 and check my title and abstract for ICLR.
```

## Running the checker alone

The checker needs only the Python 3 standard library. It accepts a LaTeX project or individual files:

```bash
python paper-story/scripts/prose_check.py paper/
python paper-story/scripts/prose_check.py intro.tex abstract.tex --bib refs.bib
```

Part of its output for the draft above:

```text
## 3. Generic prose (layer A) (8)
- intro.tex:1 [intro] stock opener: "In recent years"
  → start from the specific object of study and a fact about it
- intro.tex:16 [intro] roadmap paragraph: "The rest of this paper is organized"
  → remove: only 1.8% of accepted papers have one

## 5. Rhythm and density vs accepted papers (n=2401)
| intro | sentences ending in ", <verb>-ing ..." | 42% | 13% (8%–20%) | above 90% of accepted papers |
```

## Evaluation

<img src="assets/results.svg" width="100%" alt="Blind evaluation results">

We tested three tasks: writing an intro and abstract from a code repository, polishing an AI-written intro, and writing the title, abstract and Figure 1 for a benchmark paper. Outputs were graded blind on storytelling, rigor and 9 to 10 task-specific criteria. paper-story ranked first on all three tasks.

## Repository layout

```
paper-story/
├── SKILL.md            # workflow and writing rules
├── references/         # intro, Figure 1, method/abstract/title, prose, repo mining, review, venues
├── scripts/            # prose_check.py, story_metrics.py, scan_repo.py
├── assets/norms.json   # per-venue statistics
└── evals/              # test cases
```

## License

[MIT](LICENSE). The papers themselves are not included; the repository contains only aggregate statistics.

<div align="center">

<img src="assets/banner.svg" width="100%" alt="paper-story">

<p>
<a href="README_zh.md"><img src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-README-E76F51?style=for-the-badge" alt="中文"></a>
<img src="https://img.shields.io/badge/Agent_Skill-Claude-7B61FF?style=for-the-badge" alt="Agent Skill for Claude">
<img src="https://img.shields.io/badge/Venues-AAAI_·_ACL_·_CVPR_·_ICLR_·_ICML-E9A23B?style=for-the-badge" alt="Venues">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3A86FF?style=for-the-badge" alt="MIT"></a>
</p>

### Write your paper the way 2026's oral papers are written

</div>

We took apart **2,444 oral and spotlight papers from AAAI, ACL, CVPR, ICLR and ICML 2026**, read **996 of them** paragraph by paragraph, and turned how they tell their story into a Claude skill.

Give it your code repository and results. It writes the introduction, abstract, title and Figure 1, and checks your draft sentence by sentence against the papers that got in.

<img src="assets/corpus.svg" width="100%" alt="Corpus: 2,444 papers across five venues">

## Why paper-story

- **Learned from what top papers actually do.** Where the gap goes, how the insight is stated, how many numbers an intro carries, what each venue prefers: all measured on 2,444 accepted papers.
- **Writes straight from your repository.** It reads result tables, logs and notes. Every number in the paper traces back to your repo; no data or citation is ever made up.
- **Removes the AI tone.** "In recent years…", "a novel and effective framework", "extensive experiments demonstrate" are replaced by a concrete problem, concrete numbers and a stated insight.
- **Checks your draft line by line.** The bundled checker compares your draft with 2,401 accepted papers and reports every issue with its line number and a fix.
- **Finds what reviewers would find.** An independent review pass before submission catches missing related work, overclaims and inconsistent numbers.

## Before and after

<img src="assets/before_after.svg" width="100%" alt="prose_check before and after">

The first sentence of an AI-written intro, before:

> *In recent years, large language models (LLMs) have achieved remarkable success across a wide range of tasks, revolutionizing the landscape of artificial intelligence.*

After:

> *Reinforcement learning from verifiable rewards (RLVR) trains a large language model on problems whose answers can be checked automatically, such as competition mathematics.*

The vague "many prompts are either too easy or too hard" became "**58% of prompts at step 200 receive the same reward on all eight of their rollouts**", taken directly from the results. Three closely related papers that the draft had missed are now cited.

## Results

<img src="assets/results.svg" width="100%" alt="Blind evaluation results">

In a blind evaluation on three typical writing tasks (intro and abstract from a code repo, polishing an AI-written intro, title, abstract and Figure 1 for a benchmark paper), paper-story **ranked first on every task**. Against the same model without the skill:

- rigor **9.0** vs 5.3;
- criteria passed **97%** vs 79%;
- storytelling **7.7** vs 6.7.

## How it works

<img src="assets/workflow.svg" width="100%" alt="Workflow">

## Installation

Claude Code:

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

Claude.ai or the Claude desktop app: download `paper-story.skill` from [Releases](../../releases) and upload it under Settings → Capabilities → Skills.

Then ask, in any language:

```text
Here is my repo; results are in results/. Write the intro and abstract for an ACL submission.
Polish paper/intro.tex. It reads like AI wrote it. Do not change any claim.
Suggest a Figure 1 and check my title and abstract for ICLR.
```

## Running the checker alone

Python 3 standard library only. Works on a LaTeX project or individual files:

```bash
python paper-story/scripts/prose_check.py paper/
python paper-story/scripts/prose_check.py intro.tex abstract.tex --bib refs.bib
```

```text
## 3. Generic prose (layer A) (8)
- intro.tex:1 [intro] stock opener: "In recent years"
  → start from the specific object of study and a fact about it
- intro.tex:16 [intro] roadmap paragraph: "The rest of this paper is organized"
  → remove: only 1.8% of accepted papers have one

## 5. Rhythm and density vs accepted papers (n=2401)
| intro | sentences ending in ", <verb>-ing ..." | 42% | 13% (8%–20%) | above 90% of accepted papers |
```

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

[MIT](LICENSE)

<div align="center">

<img src="assets/banner.svg" width="100%" alt="paper-story: Tell the story. Keep the evidence.">

<p>
<a href="README_zh.md"><img src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-README-E76F51?style=for-the-badge" alt="中文"></a>
<img src="https://img.shields.io/badge/Agent_Skill-Claude-7B61FF?style=for-the-badge" alt="Agent Skill for Claude">
<img src="https://img.shields.io/badge/Papers-2%2C444-2A9D8F?style=for-the-badge" alt="2,444 papers">
<img src="https://img.shields.io/badge/Venues-AAAI_·_ACL_·_CVPR_·_ICLR_·_ICML-E9A23B?style=for-the-badge" alt="Venues">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3A86FF?style=for-the-badge" alt="MIT"></a>
</p>

**Your experiments are done. Now make reviewers *follow* the story and *believe* it.**

</div>

---

AI can now draft a whole paper, and most of those drafts read the same way: *"In recent years, LLMs have achieved remarkable success…"*, a *novel and effective framework*, *extensive experiments demonstrate…*. The structure is fine, but the paper says little that a reviewer can check or remember.

**paper-story** fixes this with data, not taste. We analysed **2,444 oral, spotlight and highlight papers from AAAI, ACL, CVPR, ICLR and ICML 2026** and **read nearly 1,000 of them closely**, paragraph by paragraph, to learn how accepted papers actually tell their story. All of it is packed into one skill that writes, rewrites and checks your paper **from your own code and results**.

## 🔍 What 1,000 top papers taught us

<img src="assets/corpus.svg" width="100%" alt="Corpus: 2,444 papers across five venues">

A few of the patterns the skill is built on:

| | Finding from the corpus |
|---|---|
| 🎯 | **The gap comes first.** In 95% of papers the gap appears before the method; it arrives a median **12%** of the way into the intro, and the method not until **49%**. |
| 💡 | **Insight beats adjectives.** Method papers that state an explicit insight state their novelty explicitly far more often (**97% vs 84%**) and make traceable claims more often (**42% vs 26%**). |
| 🔢 | **Few numbers, well placed.** The median intro carries just **1** number; 92% never put more than 4 in one paragraph. |
| 🧾 | **Specific beats generic.** Compared with the most generic quarter, the most specific papers state the conditions of their claims twice as often (**80% vs 40%**). |
| 🚫 | **Roadmap paragraphs are dead.** Only **0.2%** of intros end with "The rest of this paper is organized as follows". |
| 📊 | **Venues differ.** CVPR intros end on a bullet list in 67% of papers; 39% of ICLR intros end on the results; ICML uses formal arguments as gap evidence twice as often as average. |

A pattern becomes a **default** only if it appears in at least 10% of papers and in at least three of the five venues. Anything rarer is offered as an option, never imposed.

## ✨ See the difference

<img src="assets/before_after.svg" width="100%" alt="prose_check before and after">

The same AI-written intro, before and after `paper-story` (from our test suite):

> **Before:** *In recent years, large language models (LLMs) have achieved remarkable success across a wide range of tasks, revolutionizing the landscape of artificial intelligence.*
>
> **After:** *Reinforcement learning from verifiable rewards (RLVR) trains a large language model on problems whose answers can be checked automatically, such as competition mathematics.*

And further in, the vague *"many prompts are too easy or too hard"* becomes a measured, scoped claim: *"58% of prompts at step 200 receive the same reward on all eight of their rollouts"*. The **numbers come straight from the repository**, and the closest prior work that the draft had missed is now credited.

## 🧰 What it does

<table>
<tr>
<td width="33%" valign="top">

### 📦 Repo → paper
Reads your result tables, logs and notes, builds an **evidence ledger**, and writes the intro, abstract and title from it. Every number is traceable.

</td>
<td width="33%" valign="top">

### 🧭 Story spine
Problem → gap → insight → method → evidence, ordered and weighted the way accepted papers at **your target venue** do it.

</td>
<td width="33%" valign="top">

### 🖼️ Figure 1
Picks the right role for your teaser (problem, idea, headline result) and writes the brief and caption.

</td>
</tr>
<tr>
<td valign="top">

### ✂️ De-AI your prose
Three layers: **cut** decoration, **keep** structure, **add** substance (insight, conditions, pointers to evidence).

</td>
<td valign="top">

### 📏 Corpus-calibrated checker
`prose_check.py` compares your draft with the distribution of 2,401 accepted papers, sentence by sentence, and flags each issue with its line.

</td>
<td valign="top">

### 🧑‍⚖️ Reviewer pass
An independent review before you submit: missing closest work, overclaims, data issues. You decide what to do about each limitation.

</td>
</tr>
</table>

## ⚙️ How it works

<img src="assets/workflow.svg" width="100%" alt="Workflow">

**Story serves the evidence.** Story decides the order and the emphasis; it never changes what is claimed.

- **Nothing invented.** Numbers come from your repo; missing citations become visible `\cite{TODO-…}` placeholders that the checker lists.
- **Scope travels with the claim.** "For GPT-5", "on English news": scope costs words, not credibility.
- **Clear, not timid.** Within its scope a finding is stated plainly, with its number.
- **You stay the author.** Limitations are listed with the claim each one affects, and you decide how each is handled.

## 🚀 Quick start

**Claude Code**

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

**Claude.ai / Claude desktop app:** download `paper-story.skill` from [Releases](../../releases) and upload it in Settings → Capabilities → Skills.

Then just ask, in any language:

```text
Here is my repo; results are in results/. Write the intro and abstract for an ACL submission.
My intro reads like AI wrote it. Polish paper/intro.tex without changing any claim.
Give me a Figure 1 idea and check my title and abstract before the ICLR deadline.
```

## 🩺 Use the checker on its own

Pure Python 3 standard library, works on a full LaTeX project or individual draft files:

```bash
python paper-story/scripts/prose_check.py paper/                                  # whole project
python paper-story/scripts/prose_check.py intro.tex abstract.tex --bib refs.bib   # draft parts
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

## 🏆 Results

<img src="assets/results.svg" width="100%" alt="Blind evaluation results">

Three test tasks (intro and abstract from a code repo, polishing an AI-written intro, title/abstract/Figure 1 for a benchmark paper). The outputs were graded **blind** for storytelling, rigor and 9–10 checkable criteria each. paper-story ranked **first on every task**.

## 📁 Repository layout

```
paper-story/
├── SKILL.md            # the workflow and writing rules
├── references/         # intro, Figure 1, method/abstract/title, prose, repo mining, review, venues
├── scripts/            # prose_check.py · story_metrics.py · scan_repo.py
├── assets/norms.json   # per-venue statistics from the corpus
└── evals/              # test cases
```

## 📄 License

[MIT](LICENSE). The paper corpus is not redistributed; only aggregate statistics are included.

<div align="center">
<br>
<b>If paper-story helps your next submission, a ⭐ helps others find it.</b>
</div>

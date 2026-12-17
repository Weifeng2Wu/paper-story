<div align="center">

<img src="assets/banner_zh.svg" width="100%" alt="paper-story：讲好论文的故事，守住每一个证据">

<p>
<a href="README.md"><img src="https://img.shields.io/badge/English-README-E76F51?style=for-the-badge" alt="English"></a>
<img src="https://img.shields.io/badge/Agent_Skill-Claude-7B61FF?style=for-the-badge" alt="Agent Skill for Claude">
<img src="https://img.shields.io/badge/Papers-2%2C444-2A9D8F?style=for-the-badge" alt="2,444 papers">
<img src="https://img.shields.io/badge/Venues-AAAI_·_ACL_·_CVPR_·_ICLR_·_ICML-E9A23B?style=for-the-badge" alt="Venues">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3A86FF?style=for-the-badge" alt="MIT"></a>
</p>

**实验做完了，接下来要让审稿人"看得懂"这个故事，也"信得过"它。**

</div>

---

现在 AI 能一口气写出整篇论文初稿，但这些稿子往往一个腔调：*"In recent years, LLMs have achieved remarkable success…"*、*a novel and effective framework*、*extensive experiments demonstrate…*。结构没毛病，可审稿人读完既核实不了什么，也记不住什么。

**paper-story 用数据而不是个人品味来解决这个问题。** 我们分析了 **AAAI、ACL、CVPR、ICLR、ICML 2026 的 2,444 篇 oral / spotlight / highlight 论文**，并对其中**近 1,000 篇逐段精读**，总结出录用论文到底是怎么讲故事的。这些规律都写进了一个 skill：它基于**你自己的代码和实验结果**，帮你撰写、重写和检查论文。

## 🔍 近 1,000 篇顶会论文告诉了我们什么

<img src="assets/corpus_zh.svg" width="100%" alt="语料：五大顶会 2,444 篇论文">

skill 依据的部分规律：

| | 语料中的发现 |
|---|---|
| 🎯 | **先讲缺口，再讲方法。** 95% 的论文先指出现有方法的缺口，再提出自己的方法。缺口出现在引言约 **12%** 处（中位数），方法要到 **49%** 处才出现。 |
| 💡 | **洞见胜过形容词。** 明确写出核心洞见的方法类论文，更常明确说明创新点（**97% vs 84%**），结论也更常能追溯到证据（**42% vs 26%**）。 |
| 🔢 | **数字少而精。** 引言中数字个数的中位数只有 **1** 个；92% 的论文没有任何一段超过 4 个数字。 |
| 🧾 | **具体胜过空泛。** 最具体的四分之一论文写明结论成立条件的比例，是最空泛的四分之一的两倍（**80% vs 40%**）。 |
| 🚫 | **"本文结构如下"已经过时。** 只有 **0.2%** 的引言以 "The rest of this paper is organized as follows" 结尾。 |
| 📊 | **会议之间有差别。** CVPR 有 67% 的引言以要点列表收尾；ICLR 有 39% 的引言以实验结果收尾；ICML 用形式化论证支撑缺口的比例是平均水平的两倍。 |

只有在 ≥10% 的论文中出现、且在五个会议中至少三个出现的写法，才会作为**默认写法**；更少见的写法只作为可选项，不会强加给你。

## ✨ 看看效果

<img src="assets/before_after_zh.svg" width="100%" alt="润色前后的 prose_check 结果">

同一段 AI 写的引言，用 `paper-story` 润色前后对比（来自我们的测试用例）：

> **润色前：** *In recent years, large language models (LLMs) have achieved remarkable success across a wide range of tasks, revolutionizing the landscape of artificial intelligence.*
>
> **润色后：** *Reinforcement learning from verifiable rewards (RLVR) trains a large language model on problems whose answers can be checked automatically, such as competition mathematics.*

再往后，含糊的 *"many prompts are too easy or too hard"* 变成了有数据、有范围的结论：*"58% of prompts at step 200 receive the same reward on all eight of their rollouts"*。**数字直接取自代码仓库**，原稿漏掉的最相关工作也被补上了引用。

## 🧰 功能

<table>
<tr>
<td width="33%" valign="top">

### 📦 从仓库到论文
读取结果表、日志和笔记，整理成**证据清单**，再据此写引言、摘要和标题。每个数字都有出处。

</td>
<td width="33%" valign="top">

### 🧭 故事主线
问题 → 缺口 → 洞见 → 方法 → 证据，按**目标会议**录用论文的习惯安排顺序和篇幅。

</td>
<td width="33%" valign="top">

### 🖼️ Figure 1
为你的首图选定作用（展示问题、展示思路或展示核心结果），并写好绘图说明和图注。

</td>
</tr>
<tr>
<td valign="top">

### ✂️ 去掉 AI 味
分三层处理：**删**掉空洞修饰，**保**住清晰结构，**补**上实质内容（洞见、成立条件、指向证据的引用）。

</td>
<td valign="top">

### 📏 对照顶会的检查器
`prose_check.py` 逐句把你的草稿和 2,401 篇录用论文的分布对比，每个问题都标出行号。

</td>
<td valign="top">

### 🧑‍⚖️ 审稿人视角
投稿前做一次独立审查：漏掉的相关工作、过度宣称、数据问题。每条局限怎么处理由你决定。

</td>
</tr>
</table>

## ⚙️ 工作流程

<img src="assets/workflow_zh.svg" width="100%" alt="工作流程">

**故事服务于证据。** 故事决定顺序和重点，但绝不改变结论本身。

- **绝不编造。** 数字来自你的仓库；缺的引用写成显眼的 `\cite{TODO-…}`，并由检查器列出。
- **结论带着范围。** "在 GPT-5 上""在英文新闻上"：写明范围只多几个词，不损失可信度。
- **清楚，而不是畏缩。** 在适用范围内，发现要直接说出来，配上数字。
- **你始终是作者。** 每条局限都标明影响哪个结论，由你决定如何处理。

## 🚀 快速开始

**Claude Code**

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

**Claude.ai / Claude 桌面版：** 在 [Releases](../../releases) 下载 `paper-story.skill`，在 设置 → Capabilities → Skills 中上传。

然后直接用中文提需求：

```text
这是我的代码仓库，结果在 results/ 里，帮我写一篇投 ACL 的引言和摘要。
我的 intro 读起来很像 AI 写的，帮我润色 paper/intro.tex，不要改动任何结论。
ICLR 截稿前，帮我想个 Figure 1，再检查一下标题和摘要。
```

## 🩺 单独使用检查器

只需要 Python 3 标准库，既可以检查整个 LaTeX 项目，也可以检查单个草稿文件：

```bash
python paper-story/scripts/prose_check.py paper/                                  # 整个项目
python paper-story/scripts/prose_check.py intro.tex abstract.tex --bib refs.bib   # 草稿片段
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

## 🏆 评测结果

<img src="assets/results_zh.svg" width="100%" alt="盲评结果">

三个测试任务：从代码仓库写引言和摘要、润色一篇 AI 写的引言、为 benchmark 论文写标题、摘要和 Figure 1。所有输出都经过**盲评**，评故事性、严谨性，每个任务另有 9–10 条可核查的标准。paper-story 在**每个任务上都排名第一**。

## 📁 目录结构

```
paper-story/
├── SKILL.md            # 工作流程与写作规则
├── references/         # 引言、Figure 1、方法/摘要/标题、行文、仓库挖掘、审稿、会议差异
├── scripts/            # prose_check.py · story_metrics.py · scan_repo.py
├── assets/norms.json   # 各会议的语料统计
└── evals/              # 测试用例
```

## 📄 许可证

[MIT](LICENSE)。论文语料本身不重新分发，仓库只包含汇总统计。

<div align="center">
<br>
<b>如果 paper-story 帮到了你的下一次投稿，欢迎点个 ⭐，让更多人看到它。</b>
</div>

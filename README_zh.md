<div align="center">

<img src="assets/banner_zh.svg" width="100%" alt="paper-story">

<p>
<a href="README.md"><img src="https://img.shields.io/badge/English-README-E76F51?style=for-the-badge" alt="English"></a>
<img src="https://img.shields.io/badge/Agent_Skill-Claude-7B61FF?style=for-the-badge" alt="Agent Skill for Claude">
<img src="https://img.shields.io/badge/Venues-AAAI_·_ACL_·_CVPR_·_ICLR_·_ICML-E9A23B?style=for-the-badge" alt="Venues">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3A86FF?style=for-the-badge" alt="MIT"></a>
</p>

</div>

paper-story 是一个用于撰写机器学习论文的 Claude skill。它根据你的代码仓库和实验结果，撰写和修改引言、摘要、标题和 Figure 1，并对照录用论文的写法检查草稿。

这些写法来自 AAAI、ACL、CVPR、ICLR、ICML 2026 的 2,444 篇 oral、spotlight 和 highlight 论文。我们对全部论文做了结构统计和句子级统计，并精读了其中 996 篇（每个会议约 200 篇），逐篇标注了引言每一段的作用、研究缺口、核心洞见、结论表述和 Figure 1。

## 语料中的发现

<img src="assets/corpus_zh.svg" width="100%" alt="语料：五大顶会 2,444 篇论文">

| 方面 | 发现 |
|---|---|
| 顺序 | 95% 的论文先指出研究缺口，再提出方法。第一句缺口出现在引言约 12% 的位置（中位数），方法出现在约 49% 的位置。 |
| 洞见 | 明确写出核心洞见的方法类论文，明确说明创新点的比例更高（97% 对 84%），结论能追溯到证据的比例也更高（42% 对 26%）。 |
| 数字 | 引言中数字个数的中位数是 1。92% 的论文没有哪一段超过 4 个数字。 |
| 成立条件 | 最具体的四分之一方法类论文中，80% 写明了结论的成立条件；最空泛的四分之一中只有 40%。 |
| 结构说明段 | 只有 0.2% 的引言以 "the rest of this paper is organized as follows" 段落结尾。 |
| 会议差异 | CVPR 有 67% 的引言以要点列表结尾；ICLR 有 39% 的引言以实验结果结尾；ICML 用形式化论证说明研究缺口的比例约为平均水平的两倍。 |

一种写法只有在至少 10% 的论文中出现、并且在五个会议中至少三个出现时，才作为默认写法；其余的只作为可选项。

## 示例

<img src="assets/before_after_zh.svg" width="100%" alt="润色前后的 prose_check 结果">

下面是测试用例中一段 AI 写的引言，用 paper-story 修改前后的第一句。修改前：

> *In recent years, large language models (LLMs) have achieved remarkable success across a wide range of tasks, revolutionizing the landscape of artificial intelligence.*

修改后：

> *Reinforcement learning from verifiable rewards (RLVR) trains a large language model on problems whose answers can be checked automatically, such as competition mathematics.*

同一段引言后面，"many prompts are either too easy or too hard" 改成了 "58% of prompts at step 200 receive the same reward on all eight of their rollouts"，数字取自项目的实验结果。修改稿还补充引用了原稿没有提到的三篇密切相关的工作。

## 功能

- **从代码仓库写论文。** 读取结果表、日志和笔记，把每个数字和实验设置记入证据清单，再据此写作。
- **引言结构。** 按目标会议录用论文的习惯，安排问题、缺口、洞见、方法和结果的顺序。
- **Figure 1。** 确定首图要展示什么（问题、思路还是主要结果），并写出绘图说明和图注。
- **空泛表达。** 删去套话开头、浮夸用词和没有依据的最高级，保留原有结构，并补上缺少的内容：核心洞见、结论的成立条件、指向证据的引用。
- **检查器。** `prose_check.py` 把草稿和 2,401 篇录用论文作对比，每个问题都给出文件名和行号。
- **投稿前审查。** 单独做一轮审查，找出遗漏的相关工作、过度宣称和数据前后不一致的地方。

## 工作方式

<img src="assets/workflow_zh.svg" width="100%" alt="工作流程">

整个过程遵守四条规则：

- 数字都来自你的仓库。缺少的引用写成 `\cite{TODO-…}` 并列出来，不编造任何内容。
- 只在某个模型或数据集上成立的结果，陈述它的句子会写明这一点。
- 在这个范围内，结果直接写出，并给出数字。
- 每条局限都注明影响哪个结论，由你决定论文里怎么处理。

## 安装

Claude Code：

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

Claude.ai 或 Claude 桌面版：在 [Releases](../../releases) 下载 `paper-story.skill`，在 设置 → Capabilities → Skills 中上传。

使用示例：

```text
这是我的代码仓库，结果在 results/ 里，帮我写投 ACL 的引言和摘要。
帮我润色 paper/intro.tex，读起来像 AI 写的，不要改动任何结论。
帮我设计 Figure 1，并检查投 ICLR 的标题和摘要。
```

## 单独使用检查器

检查器只依赖 Python 3 标准库，可以检查整个 LaTeX 项目，也可以检查单个文件：

```bash
python paper-story/scripts/prose_check.py paper/
python paper-story/scripts/prose_check.py intro.tex abstract.tex --bib refs.bib
```

上面那段引言的部分检查结果：

```text
## 3. Generic prose (layer A) (8)
- intro.tex:1 [intro] stock opener: "In recent years"
  → start from the specific object of study and a fact about it
- intro.tex:16 [intro] roadmap paragraph: "The rest of this paper is organized"
  → remove: only 1.8% of accepted papers have one

## 5. Rhythm and density vs accepted papers (n=2401)
| intro | sentences ending in ", <verb>-ing ..." | 42% | 13% (8%–20%) | above 90% of accepted papers |
```

## 评测

<img src="assets/results_zh.svg" width="100%" alt="盲评结果">

我们测试了三个任务：根据代码仓库写引言和摘要，润色一段 AI 写的引言，为一篇 benchmark 论文写标题、摘要和 Figure 1。所有输出都做了盲评，评分项包括故事性、严谨性，以及每个任务 9 到 10 条具体标准。paper-story 在三个任务上都排第一。

## 目录结构

```
paper-story/
├── SKILL.md            # 工作流程和写作规则
├── references/         # 引言、Figure 1、方法/摘要/标题、行文、仓库挖掘、审稿、会议差异
├── scripts/            # prose_check.py、story_metrics.py、scan_repo.py
├── assets/norms.json   # 各会议的统计数据
└── evals/              # 测试用例
```

## 许可证

[MIT](LICENSE)。仓库不包含论文原文，只包含汇总统计。

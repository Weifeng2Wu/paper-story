<div align="center">

<img src="assets/banner_zh.svg" width="100%" alt="paper-story">

<p>
<a href="README.md"><img src="https://img.shields.io/badge/English-README-E76F51?style=for-the-badge" alt="English"></a>
<img src="https://img.shields.io/badge/Agent_Skill-Claude-7B61FF?style=for-the-badge" alt="Agent Skill for Claude">
<img src="https://img.shields.io/badge/Venues-AAAI_·_ACL_·_CVPR_·_ICLR_·_ICML-E9A23B?style=for-the-badge" alt="Venues">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3A86FF?style=for-the-badge" alt="MIT"></a>
</p>

### 照着 2026 年顶会 oral 论文的写法，写你的论文

</div>

我们拆解了 **AAAI、ACL、CVPR、ICLR、ICML 2026 的 2,444 篇 oral / spotlight 论文**，并逐段精读了其中 **996 篇**，把顶会论文讲故事的方法整理成了一个 Claude skill。

把代码仓库和实验结果交给它，它会写出引言、摘要、标题和 Figure 1，并逐句对照顶会论文检查你的草稿。

<img src="assets/corpus_zh.svg" width="100%" alt="语料：五大顶会 2,444 篇论文">

## 为什么用 paper-story

- **学的是顶会论文的真实写法。** 缺口放在哪里、洞见怎么写、引言放几个数字、各个会议偏好什么结构，都来自 2,444 篇录用论文的统计。
- **直接从代码仓库写论文。** 自动读取结果表、日志和笔记。论文里的每个数字都能在仓库里找到出处，绝不编造数据和引用。
- **去掉 AI 味。** "In recent years…"、"a novel and effective framework"、"extensive experiments demonstrate" 这类套话会被换成具体的问题、具体的数字和明确的洞见。
- **逐行检查草稿。** 自带检查器，把你的草稿和 2,401 篇顶会论文逐项对比，每个问题都标出行号和修改建议。
- **提前替审稿人挑刺。** 投稿前做一轮独立审查，找出漏引的相关工作、过度宣称和数据前后矛盾。

## 效果

<img src="assets/before_after_zh.svg" width="100%" alt="润色前后的 prose_check 结果">

同一段 AI 写的引言，修改前的第一句：

> *In recent years, large language models (LLMs) have achieved remarkable success across a wide range of tasks, revolutionizing the landscape of artificial intelligence.*

修改后：

> *Reinforcement learning from verifiable rewards (RLVR) trains a large language model on problems whose answers can be checked automatically, such as competition mathematics.*

含糊的 "many prompts are either too easy or too hard" 变成了 "**58% of prompts at step 200 receive the same reward on all eight of their rollouts**"，数字直接取自实验结果。原稿漏掉的三篇最相关工作也补上了引用。

## 评测

<img src="assets/results_zh.svg" width="100%" alt="盲评结果">

在三个典型写作任务上做盲评（从代码仓库写引言和摘要、润色 AI 写的引言、为 benchmark 论文写标题摘要和 Figure 1），paper-story **全部排名第一**。和不用 skill 的同一个模型相比：

- 严谨性 **9.0 分**，对比 5.3 分；
- 评分标准通过率 **97%**，对比 79%；
- 故事性 **7.7 分**，对比 6.7 分。

## 工作方式

<img src="assets/workflow_zh.svg" width="100%" alt="工作流程">

## 安装

Claude Code：

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

Claude.ai 或 Claude 桌面版：在 [Releases](../../releases) 下载 `paper-story.skill`，在 设置 → Capabilities → Skills 中上传。

然后直接用中文说需求：

```text
这是我的代码仓库，结果在 results/ 里，帮我写投 ACL 的引言和摘要。
帮我润色 paper/intro.tex，读起来像 AI 写的，不要改动任何结论。
帮我设计 Figure 1，并检查投 ICLR 的标题和摘要。
```

## 单独使用检查器

只依赖 Python 3 标准库，可以检查整个 LaTeX 项目，也可以检查单个文件：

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

[MIT](LICENSE)

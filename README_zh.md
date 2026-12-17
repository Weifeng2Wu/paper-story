# paper-story

**ML/AI 论文的"讲故事"教练，从 2,444 篇 2026 年 oral/spotlight 论文中提炼而来。**

[English](README.md)

`paper-story` 是一个 Claude 的 [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)。
它帮你把已经做完的实验写成一篇审稿人**看得懂、也信得过**的论文：

- 根据代码仓库和实验结果，撰写或重写 **Introduction、Abstract、标题**；
- 设计并点评 **Figure 1**；
- 组织 **方法章节** 和 **结论**；
- 去掉空泛、"AI 味"的表达，同时**不破坏**结构；
- 每个结论都**有据可查**：数字精确、适用范围写明，只有在对照实验支持时才用因果措辞；
- 投稿前做一次**审稿人视角的检查**。

适用会议：AAAI、ACL、CVPR、ICLR、ICML 及同类 ML/AI 会议。

## 故事服务于证据

这个 skill 的核心原则：**故事决定顺序和重点，但绝不改变结论本身。**

- 每个数字都来自从你的仓库整理出的证据清单，保留原有的精度和实验设置。
- 适用范围跟着结论走（"在 GPT-5 上""在英文新闻上"）。写明范围只多几个词，不会多出数字。
- 严谨是限定结论**在哪里**成立，而不是让话说得**含糊**：在适用范围内，发现要直接说清楚。
- 局限由**作者决定**。skill 会逐条列出每个局限影响哪个结论，草稿默认如何（保守地）处理，然后请你决定，绝不悄悄删掉。
- 绝不编造引用、label 或参考文献条目：缺失的一律写成显眼的 `\cite{TODO-…}` 占位符，并由检查脚本列出。

## 建议从哪里来

不是写作经验之谈，而是来自对 AAAI、ACL、CVPR、ICLR、ICML **2026 年 oral / spotlight / highlight 论文**
（arXiv 上有 LaTeX 源码的）的系统分析：

| 层次 | 规模 | 方法 |
|---|---|---|
| 结构统计 | 2,444 篇 | 脚本分析 LaTeX 源码（不用模型） |
| 句子级与故事级统计 | 2,401 篇 | `scripts/story_metrics.py`（随 skill 提供） |
| 精读标注 | 996 篇（每个会议约 200 篇） | 固定标注指南，Claude Sonnet |

只有在 ≥10% 的论文中出现、并且至少在五个会议中的三个出现的写法，才算**惯例**；更少见的写法只作为可选项，
不作为规则。所有百分比描述的是已录用论文的特征，是**相关性，不是录用的原因**。
细节与局限见 [`paper-story/references/data-provenance.md`](paper-story/references/data-provenance.md)。

论文语料本身不在此重新分发（版权归原作者），仓库里只有汇总统计（`assets/norms.json`）和用来检查你自己草稿的脚本。

## 安装

**Claude Code：** 把 `paper-story` 文件夹复制到 `~/.claude/skills/`（或项目的 `.claude/skills/`）。

```bash
git clone https://github.com/Weifeng2Wu/paper-story.git
cp -r paper-story/paper-story ~/.claude/skills/
```

**Claude.ai / Claude 桌面版：** 在 [Releases](../../releases) 页面下载 `paper-story.skill`，
在 设置 → Capabilities → Skills 中上传（需要你的套餐支持 skills）。

然后直接用中文提需求即可，例如：

> 这是我的代码仓库，结果在 `results/` 里。帮我写一篇投 ACL 的 Introduction 和 Abstract。

> 我的 intro 读起来很像 AI 写的，帮我润色 `paper/intro.tex`，不要改动任何结论。

> ICLR 截稿前，帮我想个 Figure 1，再检查一下标题和摘要。

## 评测

三个基于虚构项目的测试用例（见 `paper-story/evals/`）：从代码仓库写 intro 和摘要、润色一篇空泛的 AI 写的 intro、
为一篇 benchmark 论文写标题/摘要/Figure 1。四个版本的输出经过**盲评**（故事性 1–10、严谨性 1–10，
外加每个用例 9–10 条可核查的标准）：

| 版本 | 故事性 | 严谨性 | 标准通过率 |
|---|---|---|---|
| **paper-story（当前版）** | 7.7 | **9.0** | **97%** |
| 加入严谨底线之前的版本 | **8.0** | 6.7 | 93% |
| 第一版 | 7.3 | 7.3 | 83% |
| 不用 skill | 6.7 | 5.3 | 79% |

当前版在三个用例中都排第一。需要说明：每个版本每个用例只跑了一次，评分模型与被测模型同属一个系列，
1 分左右的差距可能是随机波动。当前版成本也更高（每个任务约 20 万 tokens、14 分钟），因为审稿检查由独立的子代理完成；
测试中正是这些检查发现了遗漏的最相关工作和数据问题。

## 许可证

[MIT](LICENSE)

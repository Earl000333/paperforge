# PaperForge

![PaperForge](assets/banner.svg)

> A cool-looking but genuinely usable knowledge base for AI research writing, agent-native prompts, and paper-to-patent rewriting.
>
> 一个面向科研写作、Agent 技能复用、论文转专利的中文知识库项目。

![Prompt Library](https://img.shields.io/badge/Prompt-18-blue)
![Skills](https://img.shields.io/badge/SKILL.md-13-orange)
![Docs](https://img.shields.io/badge/Docs-4-green)
![Paper to Patent](https://img.shields.io/badge/Paper--to--Patent-Ready-red)

## 为什么叫 PaperForge

`PaperForge` 的意思不是“又一个 Prompt 集合”，而是把科研写作过程里真正高频、可复用、可迁移的能力锻造成一套资产：

- 你可以直接复制 Prompt 使用。
- 你可以把它们迁移成 Codex / Claude / Cursor 的 Skill。
- 你可以继续把论文语言改写成专利语言。

## 核心定位

| 方向 | 你会得到什么 |
| --- | --- |
| 科研写作 | 翻译、润色、逻辑检查、实验分析、Reviewer 审视 |
| Agent 复用 | 可迁移的 `SKILL.md` 目录，适合 Codex / Claude / Cursor |
| 知识产权转写 | 新增论文转专利模块，把贡献表达重组为技术方案表达 |

## 这次重构完成了什么

1. 把单文件 README 拆成 `docs/ + prompts/ + skills/ + assets/` 四层结构。
2. 把高频 Prompt 拆成独立文件，便于检索、收藏、引用和迭代。
3. 新增“论文转专利”模块，覆盖技术问题、技术方案、技术效果、实施方式和权利要求草案方向。
4. 把高频能力改造成 Agent 可长期复用的 `SKILL.md`。
5. 重写首页，加入结构树、流程图、导航表和视觉资产，提升公开仓库的第一眼观感。

## 仓库结构

![知识库地图](assets/prompt-map.svg)

```text
PaperForge
├─ assets/                        # 头图、流程图、知识库地图
├─ docs/                          # 中文知识库说明文档
├─ prompts/                       # 独立 Prompt 文件
│  ├─ 01-translation/
│  ├─ 02-revision/
│  ├─ 03-analysis/
│  ├─ 04-visuals/
│  ├─ 05-strategy/
│  └─ 06-patent/
├─ skills/                        # Agent 可复用的 SKILL.md
├─ images/                        # 原项目截图与配图
└─ NOTICE.md                      # 来源与再发布说明
```

## 使用路径

```mermaid
flowchart LR
    A["草稿 / 结果 / 图表 / 论文"] --> B["prompts/<br/>复制即用"]
    A --> C["skills/<br/>给 Agent 长期复用"]
    B --> D["论文写作产出"]
    C --> D
    D --> E["paper-to-patent<br/>专利转写"]
    E --> F["技术问题 / 方案 / 效果 / 权利要求草案"]
```

## 快速导航

### 1. 直接复制 Prompt

进入 [prompts/README.md](prompts/README.md)：

- 翻译：中转英、英转中、中转中
- 改写：缩写、扩写、英文润色、中文润色、逻辑检查、去 AI 味
- 分析：实验分析、Reviewer 视角审查
- 可视化：论文架构图、绘图推荐、图表标题
- 转化：论文转专利

### 2. 直接迁移 Skill

进入 [skills/README.md](skills/README.md)：

| 工具 | 建议位置 |
| --- | --- |
| Codex | `~/.codex/skills/<skill-name>/SKILL.md` |
| Claude Code | `.claude/skills/<skill-name>/SKILL.md` |
| Cursor | `.cursor/skills/<skill-name>/SKILL.md` 或兼容目录 |

### 3. 先读文档再用

如果你要系统理解这套结构，建议先看：

1. [docs/knowledge-base.md](docs/knowledge-base.md)
2. [docs/skill-adoption.md](docs/skill-adoption.md)
3. [docs/paper-to-patent-guide.md](docs/paper-to-patent-guide.md)
4. [docs/structure-tree.md](docs/structure-tree.md)

## Prompt 总表

| 类别 | 模块 | 文件 |
| --- | --- | --- |
| 翻译 | 中转英 | [prompts/01-translation/zh-to-en.md](prompts/01-translation/zh-to-en.md) |
| 翻译 | 英转中 | [prompts/01-translation/en-to-zh.md](prompts/01-translation/en-to-zh.md) |
| 翻译 | 中转中 | [prompts/02-revision/zh-to-zh-academic-rewrite.md](prompts/02-revision/zh-to-zh-academic-rewrite.md) |
| 改写 | 缩写 | [prompts/02-revision/shorten.md](prompts/02-revision/shorten.md) |
| 改写 | 扩写 | [prompts/02-revision/expand.md](prompts/02-revision/expand.md) |
| 改写 | 英文润色 | [prompts/02-revision/english-polish.md](prompts/02-revision/english-polish.md) |
| 改写 | 中文润色 | [prompts/02-revision/chinese-polish.md](prompts/02-revision/chinese-polish.md) |
| 改写 | 逻辑检查 | [prompts/02-revision/logic-check.md](prompts/02-revision/logic-check.md) |
| 改写 | 去 AI 味（LaTeX 英文） | [prompts/02-revision/de-ai-latex.md](prompts/02-revision/de-ai-latex.md) |
| 改写 | 去 AI 味（Word 中文） | [prompts/02-revision/de-ai-word.md](prompts/02-revision/de-ai-word.md) |
| 分析 | 实验分析 | [prompts/03-analysis/experiment-analysis.md](prompts/03-analysis/experiment-analysis.md) |
| 分析 | Reviewer 视角审查 | [prompts/03-analysis/reviewer-audit.md](prompts/03-analysis/reviewer-audit.md) |
| 可视化 | 论文架构图 | [prompts/04-visuals/paper-architecture-diagram.md](prompts/04-visuals/paper-architecture-diagram.md) |
| 可视化 | 实验绘图推荐 | [prompts/04-visuals/experiment-figure-recommendation.md](prompts/04-visuals/experiment-figure-recommendation.md) |
| 可视化 | 图标题生成 | [prompts/04-visuals/figure-caption.md](prompts/04-visuals/figure-caption.md) |
| 可视化 | 表标题生成 | [prompts/04-visuals/table-caption.md](prompts/04-visuals/table-caption.md) |
| 策略 | 模型选择 | [prompts/05-strategy/model-selection.md](prompts/05-strategy/model-selection.md) |
| 专利 | 论文转专利 | [prompts/06-patent/paper-to-patent.md](prompts/06-patent/paper-to-patent.md) |

## Skill 总表

| Skill 名称 | 用途 | 目录 |
| --- | --- | --- |
| `paper-zh-to-en` | 中文科研草稿转英文论文 LaTeX | [skills/paper-zh-to-en/SKILL.md](skills/paper-zh-to-en/SKILL.md) |
| `paper-en-to-zh` | 英文论文片段直译为中文 | [skills/paper-en-to-zh/SKILL.md](skills/paper-en-to-zh/SKILL.md) |
| `paper-zh-rewrite` | 中文草稿改写为规范论文段落 | [skills/paper-zh-rewrite/SKILL.md](skills/paper-zh-rewrite/SKILL.md) |
| `paper-shorten` | 段落压缩与减字 | [skills/paper-shorten/SKILL.md](skills/paper-shorten/SKILL.md) |
| `paper-expand` | 段落扩写与逻辑补全 | [skills/paper-expand/SKILL.md](skills/paper-expand/SKILL.md) |
| `paper-polish-en` | 英文论文深度润色 | [skills/paper-polish-en/SKILL.md](skills/paper-polish-en/SKILL.md) |
| `paper-polish-zh` | 中文论文学术化润色 | [skills/paper-polish-zh/SKILL.md](skills/paper-polish-zh/SKILL.md) |
| `paper-logic-check` | 检查论证链、实验闭环与表述跳跃 | [skills/paper-logic-check/SKILL.md](skills/paper-logic-check/SKILL.md) |
| `paper-humanize-latex` | 消除英文 LaTeX 中的 AI 痕迹 | [skills/paper-humanize-latex/SKILL.md](skills/paper-humanize-latex/SKILL.md) |
| `paper-humanize-word` | 消除中文 Word 正文中的 AI 痕迹 | [skills/paper-humanize-word/SKILL.md](skills/paper-humanize-word/SKILL.md) |
| `paper-experiment-analysis` | 从实验结果提炼结论与叙述 | [skills/paper-experiment-analysis/SKILL.md](skills/paper-experiment-analysis/SKILL.md) |
| `paper-reviewer-audit` | 用审稿人视角做全局审视 | [skills/paper-reviewer-audit/SKILL.md](skills/paper-reviewer-audit/SKILL.md) |
| `paper-to-patent` | 从论文语言转成专利写作语言 | [skills/paper-to-patent/SKILL.md](skills/paper-to-patent/SKILL.md) |

## 新增重点：论文转专利

![论文转专利流程图](assets/patent-flow.svg)

| 论文信息 | 专利写作中的等价物 |
| --- | --- |
| 研究问题 | 要解决的技术问题 |
| 方法创新点 | 发明构思 / 技术方案 |
| 模块结构 | 系统组成 / 装置单元 |
| 算法流程 | 方法步骤 |
| 实验结果 | 技术效果 |
| 消融与对比 | 方案必要性与效果支撑 |

进入 [prompts/06-patent/paper-to-patent.md](prompts/06-patent/paper-to-patent.md) 可以直接开用；想长期固定在 Agent 里，就迁移 [skills/paper-to-patent/SKILL.md](skills/paper-to-patent/SKILL.md)。

## 来源与公开发布说明

这个目录最初内容来自公开仓库 `Leey21/awesome-ai-research-writing` 的本地副本重构版本，并加入了新的结构化拆分、知识库文档、专利模块与技能化改造。公开发布前请先阅读 [NOTICE.md](NOTICE.md)。
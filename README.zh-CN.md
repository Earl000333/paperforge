# PaperForge

![PaperForge](assets/banner.png)

[English](README.md) | **简体中文**

PaperForge 是一个面向 AI 科研写作、Agent 技能复用、论文转专利写作的双语仓库。项目将 Prompt 模板、`SKILL.md` 技能包、写作文档和视觉资产组织为一套便于浏览、复用与扩展的结构。

## 内容范围

| 方向 | 内容 |
| --- | --- |
| 科研写作 | 翻译、改写、润色、逻辑检查、实验分析、Reviewer 视角审查 |
| Agent 复用 | 面向 Codex、Claude Code、Cursor 的 `SKILL.md` 技能包 |
| 专利写作 | 技术问题抽取、技术方案组织、实施方式撰写与权利要求草案方向 |

## 仓库结构

![知识库地图](assets/prompt-map.svg)

```text
PaperForge
├─ assets/                        # 头图、地图、流程图
├─ docs/                          # 知识库说明与方法文档
├─ prompts/                       # 可直接复制使用的 Prompt 模板
│  ├─ 01-translation/
│  ├─ 02-revision/
│  ├─ 03-analysis/
│  ├─ 04-visuals/
│  ├─ 05-strategy/
│  └─ 06-patent/
├─ skills/                        # Agent 可复用的 SKILL.md
├─ images/                        # 配图与截图
├─ README.md
└─ README.zh-CN.md
```

## 入口

### Prompt 模板库

[prompts/README.md](prompts/README.md)

- 中英互译与中文学术改写
- 缩写、扩写、英文润色、中文润色
- 逻辑检查与去 AI 味
- 实验分析与 Reviewer 视角审查
- 图、表、架构图相关写作
- 论文转专利写作

### Skill 技能包

[skills/README.md](skills/README.md)

| 工具 | 目录位置 |
| --- | --- |
| Codex | `~/.codex/skills/<skill-name>/SKILL.md` |
| Claude Code | `.claude/skills/<skill-name>/SKILL.md` |
| Cursor | `.cursor/skills/<skill-name>/SKILL.md` 或兼容目录 |

### 文档

1. [docs/knowledge-base.md](docs/knowledge-base.md)
2. [docs/skill-adoption.md](docs/skill-adoption.md)
3. [docs/paper-to-patent-guide.md](docs/paper-to-patent-guide.md)
4. [docs/structure-tree.md](docs/structure-tree.md)

## Prompt 索引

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

## Skill 索引

| Skill | 用途 | 文件 |
| --- | --- | --- |
| `paper-zh-to-en` | 中文科研草稿转英文论文 LaTeX | [skills/paper-zh-to-en/SKILL.md](skills/paper-zh-to-en/SKILL.md) |
| `paper-en-to-zh` | 英文论文片段直译为中文 | [skills/paper-en-to-zh/SKILL.md](skills/paper-en-to-zh/SKILL.md) |
| `paper-zh-rewrite` | 中文草稿改写为学术中文段落 | [skills/paper-zh-rewrite/SKILL.md](skills/paper-zh-rewrite/SKILL.md) |
| `paper-shorten` | 英文论文段落压缩与减字 | [skills/paper-shorten/SKILL.md](skills/paper-shorten/SKILL.md) |
| `paper-expand` | 英文论文段落扩写与逻辑补全 | [skills/paper-expand/SKILL.md](skills/paper-expand/SKILL.md) |
| `paper-polish-en` | 英文论文深度润色 | [skills/paper-polish-en/SKILL.md](skills/paper-polish-en/SKILL.md) |
| `paper-polish-zh` | 中文论文学术化润色 | [skills/paper-polish-zh/SKILL.md](skills/paper-polish-zh/SKILL.md) |
| `paper-logic-check` | 检查论证链与证据支撑 | [skills/paper-logic-check/SKILL.md](skills/paper-logic-check/SKILL.md) |
| `paper-humanize-latex` | 消除英文 LaTeX 中的 AI 痕迹 | [skills/paper-humanize-latex/SKILL.md](skills/paper-humanize-latex/SKILL.md) |
| `paper-humanize-word` | 消除中文 Word 正文中的 AI 痕迹 | [skills/paper-humanize-word/SKILL.md](skills/paper-humanize-word/SKILL.md) |
| `paper-experiment-analysis` | 从实验结果提炼分析段落 | [skills/paper-experiment-analysis/SKILL.md](skills/paper-experiment-analysis/SKILL.md) |
| `paper-reviewer-audit` | 用审稿人视角做整体审视 | [skills/paper-reviewer-audit/SKILL.md](skills/paper-reviewer-audit/SKILL.md) |
| `paper-to-patent` | 从论文语言转成专利写作语言 | [skills/paper-to-patent/SKILL.md](skills/paper-to-patent/SKILL.md) |

## Paper-to-Patent 模块

![论文转专利流程图](assets/patent-flow.svg)

| 论文信息 | 专利写作中的对应表达 |
| --- | --- |
| 研究问题 | 技术问题 |
| 贡献点 | 技术方案 |
| 模块结构 | 装置单元或方法步骤 |
| 算法流程 | 实施流程 |
| 实验结果 | 技术效果 |
| 对比分析 | 方案边界与可行性支撑 |

Prompt 入口： [prompts/06-patent/paper-to-patent.md](prompts/06-patent/paper-to-patent.md)

Skill 入口： [skills/paper-to-patent/SKILL.md](skills/paper-to-patent/SKILL.md)
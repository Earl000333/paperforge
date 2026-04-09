# AI 科研写作与专利转写知识库

![项目头图](assets/banner.svg)

> 把零散 prompt，整理成可以直接检索、复用、迁移、发布的中文科研写作知识库。

![Prompt Library](https://img.shields.io/badge/Prompt-18-blue)
![Skills](https://img.shields.io/badge/SKILL.md-13-orange)
![Knowledge Base](https://img.shields.io/badge/Docs-4-green)
![Patent Rewrite](https://img.shields.io/badge/Patent-Ready-red)

## 项目定位

这个仓库面向三类真实需求：

| 人群 | 典型痛点 | 你会在这里找到什么 |
| --- | --- | --- |
| 论文作者 | Prompt 散落在聊天记录里，复用困难 | 分类清晰的 Prompt 模板库 |
| AI Agent 用户 | 想在 Codex、Claude、Cursor 中长期复用能力 | 可直接迁移的 `SKILL.md` 技能目录 |
| 论文转专利写作者 | 不知道如何把论文语言改写成专利语言 | 单独拆出的“论文转专利”模板与方法说明 |

## 这次重构做了什么

1. 把单文件 README 拆成 `docs/ + prompts/ + skills/ + assets/` 四层结构。
2. 把核心 Prompt 拆成独立文件，便于收藏、二次改写、单独引用。
3. 新增“论文转专利”模块，覆盖技术方案抽取、权利要求重写、专利写作风格迁移。
4. 把高频 Prompt 改造成适合 Codex / Claude / Cursor 的 `SKILL.md` 风格。
5. 重写首页信息架构，增加结构树、流程图、导航表、视觉资产与使用说明。

## 仓库地图

![知识库地图](assets/prompt-map.svg)

```text
awesome-ai-research-writing-main
├─ assets/                        # 首页视觉资产与流程图
├─ docs/                          # 中文知识库说明文档
│  ├─ knowledge-base.md
│  ├─ paper-to-patent-guide.md
│  ├─ skill-adoption.md
│  └─ structure-tree.md
├─ prompts/                       # 独立 Prompt 文件
│  ├─ 01-translation/
│  ├─ 02-revision/
│  ├─ 03-analysis/
│  ├─ 04-visuals/
│  ├─ 05-strategy/
│  └─ 06-patent/
├─ skills/                        # 适配 Agent 的 SKILL.md 技能包
│  ├─ paper-zh-to-en/
│  ├─ paper-polish-en/
│  ├─ paper-reviewer-audit/
│  └─ paper-to-patent/
├─ images/                        # 原项目截图与配图
└─ NOTICE.md                      # 来源与公开发布注意事项
```

## 使用路径

```mermaid
flowchart LR
    A["原始材料<br/>论文草稿 / 结果 / 图表"] --> B["prompts/<br/>直接复制模板"]
    A --> C["skills/<br/>在 Agent 中长期复用"]
    B --> D["论文写作产出"]
    C --> D
    D --> E["专利转写模块<br/>paper-to-patent"]
    E --> F["专利摘要 / 背景技术 / 具体实施方式 / 权利要求草案"]
```

## 快速开始

### 路径 1：直接复制 Prompt

进入 [prompts/README.md](prompts/README.md)，按场景挑选模板：

- 翻译：中转英、英转中、中转中
- 改写：缩写、扩写、英文润色、中文润色、逻辑检查、去 AI 味
- 分析：实验分析、Reviewer 视角审查
- 可视化：论文架构图、实验绘图推荐、图表标题生成
- 转化：论文转专利

### 路径 2：直接迁移 Skill

进入 [skills/README.md](skills/README.md)，把对应技能目录复制到你的 Agent 环境：

| 工具 | 推荐位置 |
| --- | --- |
| Codex | `~/.codex/skills/<skill-name>/SKILL.md` |
| Claude Code | `.claude/skills/<skill-name>/SKILL.md` |
| Cursor | `.cursor/skills/<skill-name>/SKILL.md` 或其兼容技能目录 |

### 路径 3：先读知识库，再挑模板

如果你是第一次接触这套体系，建议先读：

1. [docs/knowledge-base.md](docs/knowledge-base.md)
2. [docs/skill-adoption.md](docs/skill-adoption.md)
3. [docs/paper-to-patent-guide.md](docs/paper-to-patent-guide.md)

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
| `paper-humanize-latex` | 消除英文 LaTeX 里的 AI 痕迹 | [skills/paper-humanize-latex/SKILL.md](skills/paper-humanize-latex/SKILL.md) |
| `paper-humanize-word` | 消除中文 Word 正文里的 AI 痕迹 | [skills/paper-humanize-word/SKILL.md](skills/paper-humanize-word/SKILL.md) |
| `paper-experiment-analysis` | 从实验结果提炼结论与叙述 | [skills/paper-experiment-analysis/SKILL.md](skills/paper-experiment-analysis/SKILL.md) |
| `paper-reviewer-audit` | 用审稿人视角做全局审视 | [skills/paper-reviewer-audit/SKILL.md](skills/paper-reviewer-audit/SKILL.md) |
| `paper-to-patent` | 从论文语言转成专利写作语言 | [skills/paper-to-patent/SKILL.md](skills/paper-to-patent/SKILL.md) |

## 新增重点：论文转专利

![论文转专利流程图](assets/patent-flow.svg)

新增模块不只是“把论文改写得更正式”，而是明确做下面几件事：

| 论文信息 | 专利写作中的等价物 |
| --- | --- |
| 研究问题 | 要解决的技术问题 |
| 方法创新点 | 发明构思 / 技术方案 |
| 模块结构 | 系统组成 / 装置单元 |
| 算法流程 | 方法步骤 |
| 实验结果 | 技术效果 |
| 消融与对比 | 方案必要性与效果支撑 |

你可以直接从 [prompts/06-patent/paper-to-patent.md](prompts/06-patent/paper-to-patent.md) 开始，也可以把 [skills/paper-to-patent/SKILL.md](skills/paper-to-patent/SKILL.md) 复制进 Agent 目录后长期复用。

## 推荐阅读顺序

1. [docs/knowledge-base.md](docs/knowledge-base.md)：看清整个知识库怎么分层。
2. [prompts/README.md](prompts/README.md)：按任务挑 Prompt。
3. [skills/README.md](skills/README.md)：按 Agent 生态挑 Skill。
4. [docs/paper-to-patent-guide.md](docs/paper-to-patent-guide.md)：如果你要做论文转专利，先看这里。

## 公开发布前提示

这个目录最初内容来自公开仓库 `Leey21/awesome-ai-research-writing` 的本地副本重构版本，并加入了新的结构化拆分、知识库文档、专利模块与技能化改造。请在公开发布前先阅读 [NOTICE.md](NOTICE.md)，确认来源、署名与再发布风险。
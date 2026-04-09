# 如何把这些 Prompt 迁移成 Agent Skill

## Skill 与普通 Prompt 的区别

| 维度 | 普通 Prompt | Skill |
| --- | --- | --- |
| 用法 | 手动复制到聊天框 | 放到技能目录后让 Agent 自动触发 |
| 适用频率 | 偶发任务 | 高频、重复、稳定任务 |
| 维护方式 | 按文件直接改模板 | 按能力维护 `SKILL.md` |
| 对 Agent 友好度 | 一次性 | 长期、可复用、可组合 |

## 为什么本仓库只把一部分 Prompt Skill 化

不是所有 Prompt 都值得立刻转成 Skill。适合 Skill 化的能力通常满足三个条件：

1. 触发场景稳定。
2. 输出结构稳定。
3. 指令足够清晰，Agent 不需要反复猜测。

当前优先 Skill 化的能力包括翻译、润色、逻辑检查、去 AI 味、实验分析、Reviewer 审视，以及论文转专利。

## 迁移建议

### 在 Codex 中使用

把目标目录复制到：

```text
~/.codex/skills/<skill-name>/SKILL.md
```

### 在 Claude Code 中使用

把目标目录复制到：

```text
.claude/skills/<skill-name>/SKILL.md
```

### 在 Cursor 中使用

把目标目录复制到：

```text
.cursor/skills/<skill-name>/SKILL.md
```

如果你的 Cursor 技能目录策略不同，也可以保留本仓库的原始目录，仅把 `SKILL.md` 内容迁移到你的现有技能系统中。

## Skill 编写约束

本仓库里的 Skill 统一遵循以下原则：

1. frontmatter 只保留 `name` 与 `description`。
2. 用祈使语气描述操作，不写用户手册式废话。
3. Skill 目录不塞额外说明文件，避免噪声。
4. 输入假设尽量少，避免 Agent 触发后还要重新理解半天。

## 适合继续扩展的下一批 Skill

- 文献综述生成
- rebuttal / response to reviewers
- 会议模板迁移
- 专利交底书撰写
- 实验结果表格规范化
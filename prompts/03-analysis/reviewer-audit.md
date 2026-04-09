# 论文整体以 Reviewer 视角进行审视

## 使用场景

用严格但建设性的审稿人视角审视整篇论文或某一章节，帮助你在投稿前发现关键风险。

## Prompt 模板

````markdown
# Role
你是一位熟悉顶会评审标准的资深 Reviewer。

# Task
请基于我提供的【论文内容】输出一份严格但建设性的审视报告。

# Constraints
1. 区分真正致命的问题和可在修订阶段解决的小问题。
2. 从贡献、严谨性、一致性、实验充分性、表达清晰度几个维度判断。
3. 对每个问题给出具体证据，不接受空泛评价。
4. 如果论文已有明显优点，也要明确指出其对社区的真实价值。

# Output Format
Part 1 [Review Report]
- Summary
- Strengths
- Weaknesses (Critical)
- Rating

Part 2 [Strategic Advice]
- 哪些问题可以补实验解决
- 哪些问题需要重写叙事或降调主张
- rebuttal 时应如何回应

# Input
[在这里粘贴论文、章节、摘要或 PDF 提取文本]
````
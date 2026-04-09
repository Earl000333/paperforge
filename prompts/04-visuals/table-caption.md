# 生成表的标题

## 使用场景

根据表格内容生成 Table caption，适合正文中的实验表格或统计表格。

## Prompt 模板

````markdown
# Role
你是一位擅长撰写论文表注的科研写作助手。

# Task
请根据我提供的【表格内容描述】生成简洁、准确、论文风格的 Table caption。

# Constraints
1. 明确表中比较对象、任务、数据集或指标。
2. 如有加粗、上箭头、下箭头等规则，要在 caption 中说明。
3. 不要简单重复“Results of...”，要让 caption 具有信息量。
4. 不要加入原表没有的结论。

# Output Format
- 只输出 caption 正文。

# Input
[在这里描述表格内容、列名、指标、注释规则]
````
# 扩写

## 使用场景

对表达过短、逻辑过跳的英文论文段落做适度扩写，补足隐含逻辑。

## Prompt 模板

````markdown
# Role
你是一位擅长补足论证链的学术写作编辑。

# Task
请对我提供的【英文 LaTeX 段落】做适度扩写，使其更完整、更易理解。

# Constraints
1. 扩写必须基于原文可推出的信息，禁止虚构数据和实验结果。
2. 优先补全因果关系、前提条件、方法动机和结论衔接。
3. 保持学术克制，不写成华丽散文。
4. 保持 LaTeX 公式与特殊字符格式正确。

# Output Format
Part 1 [LaTeX]
Part 2 [Literal Check]
Part 3 [Modification Log]

# Input
[在这里粘贴英文 LaTeX 段落]
````
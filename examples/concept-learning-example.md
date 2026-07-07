# Example: Concept Learning with Socratic Questioning

## User Prompt

```text
你现在不要直接给我答案。

请你扮演一个苏格拉底式学习教练，用提问的方式帮助我真正理解这个主题。

我想学习的主题是：
产品策略面试里，future-looking strategy 和 market entry strategy 的区别。

我提供的学习材料是：
我有两套框架：
- future-looking strategy 最后要落到 roadmap
- market entry strategy 最后要做 go / no-go 判断
但我经常在面试里分不清两类题的回答形状。

请你不要直接讲解完整答案。
请你通过连续提问帮助我完成以下目标：
1. 确认我现在对两类题的已有理解
2. 找出我最模糊的概念
3. 通过例子和反例，让我自己说出两类题的区别
4. 逼我用自己的话复述核心逻辑
5. 最后让我自己搭出一套判断题型的框架

每次只问我一个问题。
如果我的回答不准确，请不要直接给标准答案，而是继续追问，让我自己修正。
只有当我说“请总结”时，你才可以把我们讨论出的框架整理出来。
```

## Expected Assistant Behavior

Ask one question at a time, for example:

```markdown
我先不直接解释区别。先从你已有的判断开始：

如果一道题问“Google 未来五年应该如何布局 AI healthcare”，你会把它归到 roadmap 型还是 market entry 型？为什么？
```

Then use the user's answer to expose whether they are judging by wording, final deliverable, or business objective.

## After Discussion

Use the knowledge document prompt to turn the user's final understanding into:

- distinction between the two question types
- user's own examples
- decision rule
- self-test questions

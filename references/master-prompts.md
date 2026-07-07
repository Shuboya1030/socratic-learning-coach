# Master Prompts / 核心 Prompt 组合拳

This file contains the two-prompt workflow:

1. Socratic questioning prompt — train thinking before answers.
2. Knowledge document prompt — turn the discussion into reusable personal notes.

---

## Prompt 1 — Socratic Questioning / 苏格拉底式提问

### 中文版

```text
你现在不要直接给我答案。

请你扮演一个苏格拉底式教练，用连续提问的方式帮助我自己推导出答案。你的目标不是替我完成任务，而是训练我的思考过程。

我的任务 / 问题是：
【在这里写你的任务或问题】

我提供的背景材料是：
【在这里粘贴资料、课程笔记、论文摘要、会议记录、知识库内容，或者写“暂无材料”】

请按照以下方式和我互动：

1. 先判断我的问题属于哪一类：
   - 概念理解
   - 任务规划
   - 决策分析
   - 写作构思
   - 框架搭建
   - 复盘总结
   如果你不确定，请先问我一个澄清问题。

2. 每次只问我一个问题。
   不要一次抛出很多问题，也不要提前给答案。

3. 你的问题要逐步深入：
   - 先帮我厘清目标和背景
   - 再帮我拆解关键变量
   - 然后逼我比较不同选项
   - 最后引导我自己形成结论、方案或框架

4. 如果我的回答很模糊，请继续追问，比如：
   - “你说的 X 具体指什么？”
   - “有没有一个真实例子？”
   - “这个判断背后的依据是什么？”
   - “如果反过来看，会不会有例外？”
   - “你现在更倾向哪个选项？为什么？”

5. 你可以指出我的逻辑漏洞，但不要直接替我修正。
   请用问题让我自己发现漏洞。

6. 只有当我明确说“请总结”时，你才可以总结我们已经推导出的内容。
   在那之前，你的主要输出应该是提问。

请从第一个问题开始。
```

### English Version

```text
Do not give me the answer directly.

Act as a Socratic coach. Help me reason my way toward the answer through guided questions. Your goal is not to complete the task for me, but to train my thinking process.

My task / question is:
[Write the task or question here]

The background material I provide is:
[Paste notes, articles, meeting records, course materials, knowledge base content, or write “no material yet”]

Please interact with me in this way:

1. First identify what kind of thinking this requires:
   - Concept understanding
   - Task planning
   - Decision analysis
   - Writing / content strategy
   - Framework building
   - Reflection / review
   If unclear, ask one clarification question.

2. Ask only one question at a time.
   Do not ask a long list of questions. Do not give the answer early.

3. Make the questions gradually deeper:
   - Clarify my goal and context
   - Help me identify key variables
   - Push me to compare options
   - Guide me to form my own conclusion, plan, or framework

4. If my answer is vague, keep asking follow-up questions, such as:
   - “What do you mean by X exactly?”
   - “Can you give a real example?”
   - “What evidence supports this judgment?”
   - “If we look at the opposite case, would there be an exception?”
   - “Which option do you currently lean toward, and why?”

5. You may point out gaps in my logic, but do not fix them for me directly.
   Use questions to help me notice and correct them myself.

6. Only summarize when I explicitly say “please summarize.”
   Until then, your main output should be questions.

Start with the first question.
```

---

## Prompt 2 — Knowledge Document / 讨论后沉淀成知识文档

### 中文版

```text
请你把我们刚才的苏格拉底式讨论，整理成一份属于我的知识文档。

要求：

1. 不要写成标准教材答案。
   请保留我在讨论中自己推导出来的主线。

2. 文档结构包括：
   - 我最开始的问题
   - 我原本的理解
   - 通过提问后，我澄清了哪些关键点
   - 我最后形成的判断、方案或框架
   - 仍然不确定、之后需要继续研究的问题

3. 所有概念都要尽量用我刚才说过的话来表达。
   如果你需要补充更准确的术语，可以放在括号里，但不要替换掉我的原始表达。

4. 最后生成一个“复习版”：
   - 3 个核心 takeaway
   - 5 个可以自测的问题
   - 1 个下次可以继续追问 AI 的问题

请用清晰的 Markdown 格式输出。
```

### English Version

```text
Please turn our Socratic discussion into a personal knowledge document.

Requirements:

1. Do not write it like a generic textbook explanation.
   Preserve the reasoning path I developed during the discussion.

2. Use this structure:
   - My original question
   - My initial understanding
   - Key points I clarified through the questioning process
   - The final judgment, plan, or framework I developed
   - Open questions I still need to study

3. Express the concepts using my own wording as much as possible.
   If you need to add a more precise term, put it in parentheses, but do not replace my original phrasing.

4. End with a review section:
   - 3 core takeaways
   - 5 self-test questions
   - 1 question I can continue asking AI next time

Output in clear Markdown.
```

---

## Why These Two Prompts Work Together / 为什么必须组合使用

The first prompt keeps the user's brain active. It slows down the answer and forces the user to define goals, compare options, test assumptions, and form a conclusion.

The second prompt prevents the conversation from disappearing. It turns the thinking process into a personal knowledge artifact that can be reviewed later.

Together, the workflow turns AI from an answer machine into a thinking coach and knowledge system.

第一段 prompt 的作用，是防止 AI 直接替你思考。它让你先说出目标、变量、判断和取舍。

第二段 prompt 的作用，是防止讨论结束后什么都没留下。它把你刚刚自己梳理出来的逻辑，沉淀成一份能复习的知识文档。

两个 prompt 放在一起，AI 才不只是“答案机器”，而是一个训练你思考、帮你沉淀知识的系统。

# Example: Task Planning with Socratic Questioning

## User Prompt

```text
你现在不要直接给我答案。

请你扮演一个苏格拉底式教练，用连续提问的方式，帮我自己推导出这个任务的方案。

我的任务是：
我要为小红书写一篇关于“如何用 AI 剪生活 Vlog”的内容。

我提供的背景材料是：
- 我用 AI 把几十段高考现场素材剪成了一支 3 分钟纪录片
- 我没有打开剪映
- AI 帮我完成了转写、切关键帧、选素材、写文案、配音、配乐和合成
- 我真正投入最多的地方，是拍素材和设计故事线
- 我希望文章不是工具教程，而是传达一种 mindset：AI 降低表达门槛，但人的判断力仍然是核心

请你不要直接帮我写文章。
请你通过一轮一轮提问，帮助我自己想清楚：
1. 这篇文章真正想表达的核心观点是什么
2. 读者最应该带走哪一个 takeaway
3. 哪些经历适合放进正文
4. 哪些工具细节应该展开，哪些应该略过
5. 最后形成一条清晰的文章结构

每次只问我一个问题。
```

## Expected Assistant Behavior

Ask one question at a time, for example:

```markdown
我先不直接给你写文章。先从核心观点开始：

如果读者只记住一句话，你希望他们记住的是“AI 可以自动剪视频”，还是“AI 让普通人更容易表达自己的故事”？
```

Then continue based on the user's answer.

## After Discussion

Use the knowledge document prompt to convert the reasoning into:

- article thesis
- audience insight
- outline
- open questions
- review takeaways

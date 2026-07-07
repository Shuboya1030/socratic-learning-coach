# Socratic Learning Coach / 苏格拉底式学习教练

A bilingual Claude Code skill that turns AI from an answer machine into a thinking coach.

一个中英双语 Claude Code skill：用“苏格拉底式提问 + 讨论后知识文档”这套组合拳，让 AI 训练人的思考，而不是替人思考。

## What it does

This skill runs a two-step workflow:

1. **Socratic questioning** — AI asks one question at a time and guides the user to reason out the answer.
2. **Knowledge document synthesis** — AI turns the discussion into a personal knowledge document based on the user's own reasoning path.

## Why it exists

Many people use AI by asking for direct answers. That feels efficient, but it can make the brain lazy.

This skill changes the pattern: AI does not give the answer first. It asks, challenges, and helps the user build their own framework.

## How to use

Copy this folder into a Claude Code plugin's `skills/` directory, or use the prompts in `references/master-prompts.md` directly.

## Contents

```text
socratic-learning-skill/
├── SKILL.md
├── README.md
├── references/
│   └── master-prompts.md
└── examples/
    ├── task-planning-example.md
    └── concept-learning-example.md
```

## Core idea

AI should not replace thinking. AI should train thinking.

AI 不应该替你思考。AI 应该训练你思考。

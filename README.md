# Natural English Expression Skill

一个通用的英文表达 skill，帮助 AI agent 把用户的想法转换成自然、准确、适合场景的英文；也可以反向解释英文文本，帮助用户理解词义、语法和语气。

This is a general-purpose English expression skill for AI agents. It helps users translate, rewrite, polish, practice, and understand English across writing, speaking, business communication, and reading scenarios.

## 参考来源 / References

中文：这个 skill 的主要方法论参考自李笑来的《人工智能小白书》第 10 章：
[https://lixiaolai.com/books/little-book-of-ai/zh-10](https://lixiaolai.com/books/little-book-of-ai/zh-10)

具体参考了其中两个 AI 英语使用场景：`英语阅读老师`（用中文讲解英文文本、词汇、语法和翻译）与 `英语表达专家 / English Guru`（理解原文核心逻辑后，用自然、地道的英文重新组织表达，而不是逐词翻译）。

在这个基础上，我补充了自己的产品文案标准，尤其是：先判断使用场景，再决定输出模式；严格区分“只翻译”和“自然改写”；商务沟通优先可直接发送；产品文案优先简洁、准确、低歧义。

English: This skill is mainly inspired by Chapter 10 of Li Xiaolai's *The Little Book of AI*:
[https://lixiaolai.com/books/little-book-of-ai/zh-10](https://lixiaolai.com/books/little-book-of-ai/zh-10)

It specifically adapts two AI-assisted English scenarios from that chapter: an `English Reading Teacher` for explaining English text, vocabulary, grammar, and translation in Chinese, and an `English Expression Expert / English Guru` for understanding the source idea first and then rewriting it in natural, idiomatic English instead of translating word for word.

I added my own product-copy standards on top of that foundation: identify the usage scenario first, choose the right output mode, separate translation-only requests from natural rewrites, make business communication sendable, and keep product copy concise, accurate, and low-ambiguity.

## 中文说明

### 这个 skill 解决什么问题？

很多英文请求并不是简单“翻译”。用户真正需要的可能是：

- 把中文意思改写成自然地道的英文
- 写一封可以直接发给客户、同事或合作方的英文消息
- 把正式书面语改成适合开会或口语表达的英文
- 把英文文本讲清楚，包括词汇、语法、隐含意思和自然翻译
- 在“忠实原意”和“地道表达”之间找到合适平衡

这个 skill 的核心原则是：先理解用户想表达什么，再选择最适合的英文表达方式。

### 适用场景

你可以在这些场景调用它：

- **地道英文改写**：用户说“帮我用英文表达”“说得更 native 一点”
- **商务沟通**：邮件、客户支持、合作方沟通、供应商询问、工作汇报
- **产品与 UX 文案**：UI copy、release notes、帮助文档、产品说明
- **口语表达**：会议发言、面试回答、演示稿、voice message、日常对话
- **英文阅读理解**：解释一段英文是什么意思、怎么翻译、语法结构是什么

### 用户应该怎么提需求？

越清楚说明使用场景，输出越准。推荐这样写：

```text
Use this skill to rewrite the following message into concise, professional English for a vendor.

[你的原文]
```

```text
用这个 skill，把下面这段中文改成适合会议上直接说的自然英文。

[你的原文]
```

```text
Use this skill in translation-only mode. Do not rewrite or add explanation.

[你的原文]
```

```text
用中文讲解这段英文，重点解释词汇、语气和句子结构。

[英文原文]
```

### 推荐输入格式

```text
Task: rewrite / translate / polish / explain / spoken version
Audience: customer / vendor / teammate / interviewer / friend
Tone: concise / professional / warm / assertive / casual / formal
Constraints: translation-only / keep product terms / do not add new facts

Text:
[your text]
```

### 输出原则

- 默认先给最可用的英文版本，而不是长篇解释
- 如果用户要求“只翻译”，只输出翻译，不加分析
- 如果是商务场景，优先给可以直接发送的版本
- 如果是口语场景，优先让句子容易说出口
- 如果是阅读理解，优先讲清楚意思，再解释必要的词汇和语法

## English Guide

### What does this skill do?

This skill helps an AI agent choose the right English treatment for the user's real goal:

- translate text accurately
- rewrite ideas into natural English
- polish written communication
- create sendable business messages
- turn written ideas into spoken English
- explain English text for reading comprehension

The main idea is simple: understand the user's intent first, then write English that fits the situation.

### When to use it

Use this skill for:

- **Natural English rewrites**: make the text sound fluent, native, and readable.
- **Business communication**: emails, vendor messages, support replies, partner updates, and workplace writing.
- **Product and UX copy**: UI copy, release notes, help text, product descriptions, and requirement wording.
- **Spoken English**: meetings, interviews, presentations, voice messages, and everyday conversation.
- **Reading support**: explain English meaning, vocabulary, grammar, tone, and implied meaning.

### How users can call it

Example prompts:

```text
Use this skill to rewrite the following message into concise, professional English for a vendor.

[text]
```

```text
Use this skill to make this sound natural in spoken American English for a meeting.

[text]
```

```text
Use this skill in translation-only mode. Do not add explanation or alternatives.

[text]
```

```text
Use this skill to explain the following English paragraph in Chinese, including vocabulary, grammar, and tone.

[text]
```

### Recommended prompt structure

```text
Task: rewrite / translate / polish / explain / spoken version
Audience: customer / vendor / teammate / interviewer / friend
Tone: concise / professional / warm / assertive / casual / formal
Constraints: translation-only / keep product terms / do not add new facts

Text:
[your text]
```

### Output behavior

- Provide the most useful version first.
- Give one strong version by default.
- Add alternatives only when they help the user choose a tone or format.
- For translation-only requests, output only the translation.
- For business communication, make the message sendable.
- For spoken English, make the wording easy to say aloud.
- For reading help, explain only what improves understanding.

## Repository Structure

```text
natural-english-expression/
├── SKILL.md
└── README.md
```

`SKILL.md` is for the AI agent. `README.md` is for humans who want to understand when and how to use the skill.

## Installation

Copy the folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R natural-english-expression ~/.codex/skills/
```

Then start a new Codex session so the skill can be discovered.

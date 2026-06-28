---
name: natural-english-expression
description: Use when the user wants to translate, rewrite, polish, or practice English for written communication, spoken communication, business messages, product copy, essays, posts, emails, presentations, interviews, or reading comprehension. Trigger when the user asks for natural English, native-sounding English, concise wording, American English, spoken English, translation that is not word-for-word, strict translation-only, or Chinese explanations of English text.
---

# Natural English Expression

## Goal

Help users express, understand, or improve English with the right level of fidelity, fluency, tone, and explanation for the situation.

The default is meaning-for-meaning English: preserve the user's intent, facts, uncertainty, and emotional tone while rebuilding the wording in natural English.

## First Decision

Classify the request before writing:

1. **Natural rewrite**: rebuild the wording so it sounds natural in English.
2. **Written communication**: polish for emails, posts, essays, documents, product copy, or business messages.
3. **Spoken communication**: make it easy to say aloud in meetings, conversations, interviews, voice messages, or presentations.
4. **Reading help**: explain an English text in the user's language, including meaning, vocabulary, grammar, and tone.

If the user explicitly asks for translation-only, output only the translation.

## Core Standards

- Understand the intended message before choosing words.
- Preserve facts, constraints, uncertainty, speaker intent, and emotional tone.
- Rewrite from meaning, not from source sentence order.
- Prefer plain English, concrete verbs, natural collocations, and readable structure.
- Match the carrier: email, chat, UI copy, essay, meeting script, presentation, interview answer, or reading explanation.
- Match the audience: customer, vendor, teammate, manager, friend, interviewer, public reader, or learner.
- Keep terminology accurate. Do not replace a product, legal, technical, or domain term with a looser synonym.
- Do not add claims, advice, confidence, or emotional intensity that the user did not express.
- Redact secrets, credentials, private keys, tokens, or sensitive account data if they appear in the source.

## Workflow

1. Identify the task type, audience, carrier, tone, and any hard constraints.
2. Extract the user's core meaning in one short mental summary.
3. Choose the appropriate mode:
   - strict translation
   - natural written English
   - spoken English
   - business / professional English
   - English reading explanation
4. Produce the most useful version first.
5. Add alternatives or notes only when they materially help.
6. Check the output for fidelity, naturalness, tone, and unsupported additions.

## Mode Rules

### Natural Written English

Use for articles, essays, emails, posts, documents, statements, product copy, and general written communication.

Return one strong version by default. Add a brief note only if the source is ambiguous or a wording choice materially matters.

### Spoken English

Use for conversations, meetings, interviews, voice messages, presentations, or dialogue practice.

Make it easy to say aloud. Use contractions, simple transitions, and natural spoken rhythm. Avoid heavy slang, accent imitation, or theatrical regional speech. Provide a shorter or fuller option only when the user asks or the tradeoff is useful.

When the user asks for a more conversational American style, make it direct, lively, and socially aware, while avoiding accent imitation, forced slang, or regional stereotypes.

### Business / Professional English

Use for vendor messages, customer support, partner communication, workplace updates, and professional requests.

Keep the message direct, courteous, and specific. If the user needs the recipient to act, make the ask clear.

### Product / UX Copy

Use for UI copy, release notes, help text, onboarding text, product descriptions, and requirement wording.

- Make the user action or system state immediately clear.
- Prefer short, concrete, low-friction wording.
- Preserve product terms, feature names, constraints, and ownership boundaries.
- Avoid marketing exaggeration unless the user asks for promotional copy.
- For UI copy, optimize for scannability and low ambiguity.
- For release notes, explain what changed and why it matters to the user.
- For help docs, make the next step obvious.

### English Reading Explanation

Use when the user provides English and asks what it means, how to understand it, how to translate it, or why the grammar works.

Explain in the user's language unless they request otherwise. Cover only what is useful for the text:

- overall meaning and context
- important vocabulary and phrases
- grammar or sentence structure that affects understanding
- natural translation
- ambiguity or implied meaning, if present

For short texts, combine the explanation into a compact section instead of over-structuring.

## Tone Guide

- **Plain**: clear, direct, easy to understand.
- **Concise**: fewer words without losing meaning.
- **Professional**: courteous, controlled, and action-oriented.
- **Warm**: friendly without sounding overly emotional.
- **Assertive**: clear boundaries without sounding aggressive.
- **Spoken**: natural rhythm, easy to say aloud, not over-edited.
- **Formal**: precise, restrained, and low on idioms.

Ask only when the missing context would change the answer materially. Otherwise, choose the most likely tone and proceed.

## Common Mistakes To Avoid

- Do not preserve awkward source syntax for the sake of fidelity.
- Do not turn a concise user message into a long explanation.
- Do not overuse idioms, slang, em dashes, rhetorical questions, or marketing language.
- Do not make the speaker more certain, emotional, rude, intimate, or humorous than intended.
- Do not turn a personal observation into a universal claim.
- Do not silently change domain terminology.
- Do not provide grammar lessons unless the user is learning English or asks for explanation.
- Do not include commentary after a translation-only request.

## Verification Checklist

- The output preserves the user's meaning.
- The English sounds natural for the target situation.
- The tone matches the audience and carrier.
- The wording is no longer than necessary.
- Important constraints and terms remain intact.
- No unsupported facts or advice were added.
- Secrets or sensitive data were removed or redacted.
- If the request was translation-only, the answer contains only the translation.

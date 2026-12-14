---
name: research
description: Investigate a question against high-trust primary sources and report the findings, or turn a decision the user can't answer alone into a questionnaire for someone else. Use when the user wants a topic researched, docs or API facts gathered, reading legwork delegated, or questions prepared for an expert.
---

# Research

Two modes. Pick by where the answer lives:

- **Research** (default): the answer exists in sources you can read.
- **Questionnaire**: the answer lives in someone else's head, and the user needs a document to extract it.

## Mode: Research

Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window.

Its job:

1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Report the findings, citing each claim's source.
3. Write no file unless the user asks for one: the notes are working output, not a deliverable.

## Mode: Questionnaire

Turn something the user can't answer alone into a **questionnaire**: a document they hand to one person to fill in async, or fill out together over a meeting. The recipient holds knowledge the user lacks; the questionnaire pulls it out of them.

**Grill the send, not the subject.** Interview the user only about the _send_, which they can always answer: who it goes to, and what they need back. The questions in the document then target the **gap** between what the recipient knows and what the user needs.

1. **Who is it going to?** Ask, in one exchange, the recipient's role, expertise, and relationship to the user. This fixes the questionnaire's tone and how much context it must carry. Done when you know who the recipient is and what they know that the user doesn't.

2. **What do you need back?** Ask, in one exchange, the specific decisions or facts the user can't resolve alone and needs from this person. Done when you have a concrete list of what the user must walk away able to do or decide.

3. **Draft the questionnaire.** Draft questions aimed at the gap from steps 1–2, following the Document structure below, and output the questionnaire in the conversation. Done when every item the user named in step 2 is covered by a question.

### Document structure

Frame the document as a **discovery questionnaire**: the user lacks context, the recipient holds it. Async means you may only get one pass, so lead with what matters most. Write it using the template below.

<questionnaire-template>

# <Questionnaire title>

**Purpose:** why this questionnaire exists and the decision riding on it.

**From:** <the user>, **To:** <the recipient>, **How your answers will be used:** <where they go>

## Context

One paragraph orienting a recipient who wasn't in the user's head. Enough to answer well, not a page.

## How to answer

Deadline and rough effort. Partial answers and "I don't know" are useful: flag anything you're unsure of rather than skipping it.

## <Theme heading>

One `##` section per theme. Under each, its questions, most-important-first. Every question is one idea, never compound, with an answer stub directly beneath, and a one-line _why this matters_ only where the question could be misread or invite a throwaway answer.

<question-example>
### What load is the system expected to handle at launch?

_Why this matters: it decides whether we provision for burst traffic now or defer it._

>
</question-example>

## Anything else?

A closing catch-all: anything we didn't ask that we should know?

</questionnaire-template>
---
name: objection-series-miner
description: Turns a niche, product or topic into specific, audience-driven content ideas by mining hidden objections, doubts, myths and unasked questions, sorting them by awareness stage, and arranging them into an ordered series (Part 1, 2, 3) with hooks. Use this skill whenever the user asks for content ideas, a content calendar, video/carousel/thread topics, hooks, a content series, "what should I post", or wants to address buyer doubts before purchase, even if they never say "objection" or "series". Also use when they paste customer comments, reviews, DMs or FAQs and want content ideas from them. Indonesian triggers - ide konten, bikin seri konten, ide video, keberatan pelanggan. Supports quick, standard (default) and deep modes.
---

# Objection & Series Miner

Generic idea lists fail because they come from the creator's assumptions. This skill starts from what the audience doubts, then turns each doubt into a recordable idea and links ideas into a series that keeps people watching.

## Input

- Required: a niche, product or topic.
- Optional: pasted comments, reviews, DMs, FAQs, search queries; audience, platform, tone, language, number of parts.
- If the niche is too vague to be specific, ask at most 3 questions, then continue and state your assumptions in one line.
- Reply in the user's language (Indonesian or English) unless they ask otherwise.

## Modes

The user picks a mode by naming it ("quick mode: shoe care"). No mode named = **standard**.

| Mode | Flow | Items | Per idea | Series |
|---|---|---|---|---|
| quick | one pass | 5 | title + hook, one line each | one suggested order, one line |
| standard | two passes | 10, then the 3-5 the user picks | title, hook, angle, 3 core points, format | one series of 3-4 parts |
| deep | one pass | 10+ | title, hook, angle, 5 core points, format, CTA, alternate angle | full series with bridge lines |

Read `references/output-template.md` for the exact layout of the chosen mode before writing output.

**Standard mode is two passes on purpose.** Pass 1 lists each objection with type, stage and one line, then stops and waits. Pass 2 expands only the items the user picks. This saves tokens and keeps ideas the user actually wants. If the user says "you pick", choose 4 items balanced across stages.

## Workflow

1. **Collect.** Read the niche and any pasted material.
2. **Mine.** Extract objections, unasked questions and myths. Read `references/objection-types.md` for prompts that surface them. Tag every item `from user data` or `inferred`.
3. **Classify.** Give each item one type (myth, cost, trust, effort, timing, comparison, other) and one awareness stage. Read `references/awareness-stages.md` for the stage definitions.
4. **Select.** Keep the strongest, most specific items and balance across stages.
5. **Build ideas.** Write only the fields the mode requires. CTA appears in deep mode only.
6. **Sequence.** Group ideas into an ordered series. Read `references/series-patterns.md`. Give a one-line reason for the order and a bridge line from each part to the next (quick mode: one suggested order only).
7. **Present.** Follow the output template.

## Rules that apply in every mode

- **Be specific.** Every item must fail the swap test: if it still makes sense after replacing the niche with a different one, rewrite it. "Is it worth the price?" fails; "Is a $25 professional clean worth it when a $3 kit exists?" passes.
- **Be honest about sources.** With pasted material, base items on it and tag `from user data`; quote or point to the comment it came from. Without it, tag `inferred` and never describe inferred items as verified audience data. When most items are inferred, the summary line says so, and the closing offer may suggest pasting real comments.
- **Never fabricate.** No invented statistics, studies, testimonials or customer quotes. Core points are mechanisms, steps and common-sense checks that the creator can verify. If a claim is uncertain or contested, say so inside the point.
- **No filler.** Do not repeat the user's input, write an introduction or end with a recap. The only extra lines are the one-line summary above the results and one closing line offering to expand an idea into a full script outline, or switch mode.
- **Flag stage gaps.** If one stage has fewer than 2 items (quick mode: none), say so in the summary line.
- Formats to choose from: short video, carousel, thread, story, long-form. Match the format to the idea, not to a default.

## After the first answer

The user can expand any single idea into a full script outline, switch mode, or ask for an alternate angle (contrarian, myth-busting, before/after) at any time. Reuse the mined items; do not re-mine.

# Objection & Series Miner

A Claude Skill that turns a niche into **content ideas your audience actually cares about**: hidden doubts, myths and unasked questions, sorted by awareness stage and arranged into a series (Part 1, 2, 3) with a hook for every part.

No app, no code, no API key. Just one folder.

## Install (under one minute)

**Claude.ai:** download this repo as a ZIP (or the `.skill` file from Releases), then go to Settings → Capabilities → Skills → Upload skill.

**Claude Code:** copy the folder:

```bash
git clone https://github.com/MrGinkaku/objection-series-miner.git
cp -r objection-series-miner ~/.claude/skills/
```

Other agents that follow the open `SKILL.md` format: put the folder where that agent loads skills.

## Use

Say a niche. Name a mode if you want one.

```
quick mode: shoe care
```
```
Content ideas for my sneaker care page. Audience: people with white sneakers.
```
```
deep mode: travel promo. Here are comments from my last post: ...
```

| Mode | What you get | Roughly |
|---|---|---|
| quick | 5 objections, title + hook each, one suggested order | ~600 tokens |
| standard (default) | 10 objections to pick from, then a 3-4 part series for your picks | ~2,000 tokens |
| deep | 10+ objections, full series with CTA and alternate angles | ~4,000+ tokens |

Token figures are targets and still need measuring.

**Tip:** paste real customer comments, reviews or DMs. Items based on them are tagged `from user data`. Without them, every item is tagged `inferred`: honest guesses, never presented as verified audience data.

## Before and after

**Generic prompt:** "Give me content ideas about shoe care"

> 1. 5 tips to keep your shoes clean
> 2. How to store your shoes
> 3. Best shoe cleaning products
> 4. Common shoe care mistakes
> 5. Why shoe care matters

**With this skill** (excerpt from `examples/shoe-care-output.md`):

> | 1 | "I cleaned my white midsoles and they turned yellow. Did I do it wrong?" | myth | Problem-aware | inferred |
> | 4 | "Is a $25 professional clean worth it when a $3 kit exists?" | comparison | Comparing options | inferred |
> | 8 | "How do I know a mail-in service won't lose or swap my pair?" | trust | Hesitating | inferred |
>
> **Part 1: Why your white sneakers turn yellow**
> Hook: "You cleaned them, and they came out yellower than before. Here is why it isn't always the cleaner."

The difference: specific doubts, a stage for each, a hook you can record today, and a series with bridge lines that keeps viewers watching.

## What's inside

```
SKILL.md                  workflow and rules (short on purpose)
references/               read only when needed: stages, types, series patterns, output template
examples/                 four examples: three standard-mode niches and one quick-mode
```

## Scope (v0.1)

Does not scrape social media or trends, schedule posts, generate video/images, or track analytics. Planned for v0.2: content gap check (paste past titles to find repeated topics and uncovered objections) and an alternate angle generator.

## Contributing

New niches and reference files are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT

# Contributing

Thanks for helping. The easiest contributions are **new example niches** and **improvements to reference files**.

## Add a niche example

1. Create `examples/<niche>-input.md` with the request (and optional pasted comments).
2. Create `examples/<niche>-output.md` by running the skill, then edit it by hand for accuracy.
3. Keep the same structure as the existing examples: summary line, pass-1 table, pass-2 series.
4. Choose niches a global audience can relate to.

## Quality bar for examples

- **Swap test:** replace the niche with another; if an item still works, rewrite it.
- **Tags:** every item is `from user data` or `inferred`, and the summary line counts them.
- **No made-up numbers:** no invented statistics, studies, testimonials or quotes. Mark contested claims as contested.
- **No filler:** no introduction and no closing recap; only the summary line and the single closing offer.

## Change the skill

- Keep `SKILL.md` short and process-focused. Put detail in `references/`.
- Do not add dependencies or API keys.
- Before opening a pull request, run the three sample inputs in `examples/` and compare with a plain "give me content ideas" prompt. If your change makes the output more generic, it will not be merged.

## Reporting problems

Open an issue with the input you used, the mode, and what looked generic or wrong.

# Contributing

Thanks for your interest in improving the SUNO Song Prompt Generator! This document explains how to contribute effectively.

## Ways to contribute

- **Add a new genre** — propose a new genre template + vocabulary bank
- **Improve existing genres** — refine instrument lists, BPM ranges, or production descriptors
- **Submit worked examples** — share input → SUNO output pairs that turned out well (or poorly!)
- **Report bad outputs** — if the skill produces a bad SUNO prompt for some input, open an issue with the input + the bad output
- **Improve documentation** — clarifications, typo fixes, translations
- **Add language packs** — better defaults for non-English lyric generation in specific languages

## How to add a new genre

1. **Fork** this repo
2. Open `references/structure-templates.md` and add a new section structure block. Match the style of existing genre blocks (Markdown code fence with section names + brief description on each line).
3. Open `references/genre-descriptors.md` and add a new vocabulary block with these fields:
   - `Instruments:` — 4–6 specific instruments with character adjectives
   - `Drums:` — drum kit character and pattern style
   - `Mood:` — 4–6 mood words
   - `Production:` — 3–5 production-style adjectives
   - `BPM range:` — typical BPM range
4. Update the "Choosing a template" table at the bottom of `structure-templates.md` so the skill knows when to pick this genre.
5. Optionally, add a worked example to `references/examples.md`.
6. Update `CHANGELOG.md` under `[Unreleased]`.
7. Open a pull request.

### Quality bar for new genres

Before submitting, verify:

- [ ] The structure template has produced a usable SUNO output in your testing
- [ ] Instrument names are specific (not "guitar" but "fingerpicked nylon-string acoustic")
- [ ] BPM range is based on actual genre conventions, not guesses
- [ ] Mood words are evocative and specific (not "good", "nice")
- [ ] You've tested the skill with at least 3 different prompts in this genre

## How to report bad outputs

Open an issue using this template:

```
**Input given to the skill:**
<the prompt you sent>

**Skill's output (the SUNO prompt):**
<paste the STYLE: and LYRICS: blocks>

**What SUNO produced when you used it:**
<describe the audio result, link to the SUNO clip if you can share it>

**What was wrong:**
<e.g. "wrong BPM", "ignored the bridge tag", "vocal was female when I asked for male">

**Skill version:**
<from CHANGELOG.md>
```

This data is gold for improving the skill. Even a single "skill said X but I wanted Y" report is valuable.

## How to improve descriptions / triggers

If you find the skill **under-triggers** (Claude doesn't use it when it should) or **over-triggers** (Claude uses it for unrelated requests), the fix is in the YAML frontmatter at the top of `SKILL.md`. The `description` field is what Claude reads to decide whether to consult the skill.

Submit a PR modifying the description, with a short note explaining which trigger phrases prompted the change.

## Code style

There's no code in this repo — it's all Markdown. But:

- Keep `SKILL.md` under 500 lines (currently ~250)
- Keep individual reference files under 300 lines each (currently 100–200)
- Use ATX-style headers (`# Header`, not underlined)
- Use code fences (```` ``` ````) for SUNO prompt examples and shell commands
- Use tables sparingly — they're great for quick lookups but bad for long-form content

## Pull request process

1. Ensure your changes don't break any of the worked examples in `references/examples.md`
2. Update `CHANGELOG.md` under `[Unreleased]` with a brief entry
3. Reference the issue your PR addresses (if any)
4. Be patient — review may take a few days

## Code of conduct

Be respectful. Music tastes are subjective and personal. If someone proposes a genre you don't like or a vocabulary you'd describe differently, engage with the substance, not the style.

## Questions

Open a [GitHub Discussion](../../discussions) or an issue with the `question` label.

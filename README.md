# 🎵 SUNO Song Prompt Generator

> An [Anthropic Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turns any musical idea — a vibe, a reference song, or a draft of lyrics — into a production-ready [SUNO](https://suno.com) prompt with a full sonic arc: intro → verses → pre-chorus → chorus → bridge → outro, complete with section-by-section production notes, vocal styling, instrumentation, BPM, key, and mood.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Skill Version](https://img.shields.io/badge/skill-v1.0.0-blue.svg)](./CHANGELOG.md)
[![SUNO Compatibility](https://img.shields.io/badge/SUNO-v3%20%7C%20v4%20%7C%20v4.5-purple.svg)](https://suno.com)
[![Languages](https://img.shields.io/badge/Lyrics-Multilingual-green.svg)](#multilingual-support)

---

## Table of Contents

- [What it does](#what-it-does)
- [Why use this skill](#why-use-this-skill)
- [Example](#example)
- [Installation](#installation)
  - [Claude Code](#option-1--claude-code-recommended)
  - [Claude.ai](#option-2--claudeai-system-prompt-mode)
  - [Anthropic API](#option-3--anthropic-api)
- [Usage](#usage)
- [Supported genres](#supported-genres)
- [File structure](#file-structure)
- [Customizing / extending](#customizing--extending)
- [Multilingual support](#multilingual-support)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## What it does

This skill turns a vague music idea — *"Uzbek synthwave about a lonely night drive"*, *"Billie Eilish-style sad pop"*, *"3-minute ambient for my YouTube channel"* — into a paste-ready SUNO Custom Mode prompt with:

- **STYLE box** — genre, BPM, key, vocal characteristics, lead instruments, rhythm section, texture, production style, mood arc
- **LYRICS box** — structurally tagged lyrics with `[Intro]`, `[Verse]`, `[Pre-Chorus]`, `[Chorus]`, `[Bridge]`, `[Outro]` markers and inline `(production cues)` describing what enters, exits, or changes in each section

It supports three input modes:

| Mode | Trigger | What you get |
|---|---|---|
| **Reference** | "in the style of X" | Original prompt that captures the sonic fingerprint of X (without copying lyrics or melodies) |
| **Genre + lyrics** | You paste lyrics + name a genre | Style box + your lyrics structurally tagged with production cues per section |
| **Mood-only** | "tungi shahar, yolg'izlik" / "rainy afternoon, contemplative" | Both invented from scratch — style box + a full lyric draft tagged section by section |

---

## Why use this skill

SUNO outputs improve dramatically when prompts include all of these:

- ✅ A specific **BPM** as a number, not an adjective ("110 bpm", not "medium tempo")
- ✅ **Named instruments** with character adjectives ("warm Rhodes electric piano", not "piano")
- ✅ **Section tags** describing what enters, exits, or changes
- ✅ A clear **mood arc** — where the song starts emotionally vs. where it ends
- ✅ The right **structure** for the genre (pop ≠ ambient ≠ trap)
- ✅ An **opening element that echoes in the outro** so the track feels resolved

Most casual prompts skip 4 out of 6. This skill captures all of them automatically across **10 genre templates** (pop, lofi, ambient, synthwave, hip-hop, trap, drum & bass, ballad, rock, folk).

---

## Example

**Input (Uzbek):**

> Synthwave qo'shiq — yolg'iz tunda mashina haydovchisi, neon shahar, sog'inch.

**Output (ready to paste into SUNO Custom Mode):**

```
STYLE:
synthwave / outrun, 110 bpm, A minor, mid-register male vocal slightly
breathy with light reverb and subtle chorus effect, detuned analog saw
lead, warm Juno pad, FM bass, gated reverb snare and four-on-the-floor
kick, arpeggiated synth bass, neon-drenched atmosphere with rain sfx in
intro, polished retro production with sidechain pumping on the pad and
tape saturation, mood: lonely and nostalgic at start, driving and
resolved by the end

LYRICS:
[Intro]
(rain sfx, slow Juno pad swell, arpeggiator fades in over 8 bars)

[Verse 1]
(male vocal, dry with slap delay, slight breathiness)
yo'l bo'sh, faqat men va chiroqlar
oynalardan o'tar shahar soyalari
radio o'chgan, faqat yurak ovozi
seni eslatib turar har bir burilishda

[Pre-Chorus]
(snare roll, filter rise on pad, vocal doubles in)
tun bo'ylab haydab ketaman
yulduzlarga qarab haydayman

[Chorus]
(full arrangement — kick drops in, lead synth, doubled vocal)
neon ostida sen yo'qsan
men o'zim, faqat o'zim
shaharlar o'tib boradi
men esa to'xtab qolmayman

[Synth Solo]
(gated reverb lead synth, no vocals, replaces traditional bridge — 16 bars)

[Final Chorus]
(biggest moment — extra harmony layer, more saturation)
...

[Outro]
(arpeggiator alone, rain sfx returns, slow fade over 12 seconds)
```

See [`references/examples.md`](./references/examples.md) for two more full worked examples (English bedroom-pop and Millennium Vibes-style ambient).

---

## Installation

### Option 1 — Claude Code (recommended)

If you have [Claude Code](https://docs.claude.com/en/docs/claude-code) installed:

```bash
# Clone or download this repo
git clone https://github.com/<sarvarbekabdupattoyev>/suno-song-prompt-generator.git

# Move it into your Claude skills directory
mkdir -p ~/.claude/skills
mv suno-song-prompt-generator ~/.claude/skills/
```

The skill will auto-load whenever you ask Claude Code something that matches its triggers (see [Trigger phrases](#trigger-phrases) below).

### Option 2 — Claude.ai (system prompt mode)

Claude.ai doesn't currently support uploaded skill files in the consumer UI, but you can use the skill manually:

1. Open the SKILL.md file from this repo
2. Copy its full contents
3. Paste it into a new Claude.ai conversation as your first message, prefixed with: *"Use the following skill to handle my requests:"*
4. Then send your actual request

For best results, also paste the contents of one or two reference files (e.g., `references/structure-templates.md` and `references/genre-descriptors.md`) so the model has the full context.

### Option 3 — Anthropic API

If you're building a custom application using the [Anthropic API](https://docs.claude.com/en/api/getting-started), include the SKILL.md content in your system prompt and load reference files conditionally based on the user's request:

```python
import anthropic

with open("SKILL.md") as f:
    skill_content = f.read()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=2048,
    system=f"You have access to the following skill:\n\n{skill_content}",
    messages=[
        {"role": "user", "content": "Make me a SUNO prompt for a synthwave track about night driving"}
    ]
)
print(response.content[0].text)
```

For more advanced setups, use [Claude Code subagents](https://docs.claude.com/en/docs/claude-code) or expose this skill via the [Claude Skills API](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) once available.

---

## Usage

### Quick start

Once installed, just ask Claude:

- *"Make me a SUNO prompt for a lofi study beat"*
- *"Suno uchun synthwave prompt yoz, lyrics quyida: [paste]"*
- *"Generate a Billie Eilish-style prompt about isolation"*
- *"3 daqiqalik ambient track Millennium Vibes uchun"*
- *"Trap beat in F minor at 140 bpm — give me the full SUNO prompt"*

### Trigger phrases

The skill triggers reliably on any of:

- "SUNO prompt", "Suno uchun prompt", "qo'shiq prompti"
- "music generation prompt", "song style prompt", "musiqa prompti"
- "ambient track for [purpose]"
- "in the style of [artist/song]"
- Any request mentioning `[Verse]`, `[Chorus]`, `[Bridge]`, `[Outro]` tagging
- Any request involving SUNO v3, v4, or v4.5

### What to give the skill

The more you give, the better the output:

| Minimum | Helpful | Best |
|---|---|---|
| A genre or vibe | + a reference artist/song | + lyrics, BPM, key, mood arc |
| "lofi beat" | "lofi beat like Nujabes" | "lofi beat like Nujabes, 78 bpm, A minor, melancholic but hopeful" |

The skill will fill in any gaps with reasonable defaults from `references/genre-descriptors.md`.

---

## Supported genres

Out of the box, the skill knows structure templates and vocabulary banks for:

| Genre | Sub-styles | Default BPM range |
|---|---|---|
| **Pop** | Mainstream pop, indie pop, synthpop | 100–125 |
| **Lofi Hip-Hop** | Chillhop, study beats | 70–90 |
| **Ambient** | Cinematic, dark ambient, drone | 50–80 (often beatless) |
| **Synthwave** | Outrun, retrowave | 95–125 |
| **Hip-Hop** | Trap, modern, boom-bap | 85–150 |
| **Drum & Bass** | Liquid, neurofunk, jungle | 165–180 |
| **House** | Deep house, classic house | 120–128 |
| **Ballad** | Singer-songwriter, piano ballad | 60–85 |
| **Rock** | Indie rock, alt rock | 110–145 |
| **Folk** | Acoustic, Americana | 80–120 |

Adding a new genre takes ~5 minutes — see [Customizing / extending](#customizing--extending).

---

## File structure

```
suno-song-prompt-generator/
├── README.md                      ← You are here
├── LICENSE                        ← MIT
├── CHANGELOG.md                   ← Version history
├── CONTRIBUTING.md                ← How to contribute
├── .gitignore
├── SKILL.md                       ← The skill itself (workflow + format spec)
└── references/
    ├── suno-syntax.md             ← All [section] tags + (inline meta) tags + v4.5 specifics
    ├── structure-templates.md     ← Section structures for 10 genres
    ├── genre-descriptors.md       ← Vocabulary banks (instruments, BPM, mood, production)
    └── examples.md                ← 3 full worked examples
```

### How progressive disclosure works

The SKILL.md is always loaded when the skill triggers (~250 lines). Reference files are loaded on demand:

- For most requests Claude reads `structure-templates.md` + `genre-descriptors.md` together
- It loads `suno-syntax.md` only when it needs to verify a tag or check v4.5 specifics
- `examples.md` is loaded if the user is new to SUNO and wants to see the format first

This keeps context efficient — you only pay for what you need.

---

## Customizing / extending

### Add a new genre

1. Open `references/structure-templates.md` and add a new section structure block:

   ```markdown
   ## My New Genre

   [Intro]            (description)
   [Verse 1]
   [Chorus]
   ...
   ```

2. Open `references/genre-descriptors.md` and add a new vocabulary block:

   ```markdown
   ## My New Genre

   - Instruments: ...
   - Drums: ...
   - Mood: ...
   - Production: ...
   - BPM range: ...
   ```

3. Update the "Choosing a template" table at the bottom of `structure-templates.md` so the skill knows when to pick it.

### Modify the output format

Edit Step 4 in `SKILL.md`. The current default is two labeled blocks (`STYLE:` / `LYRICS:`) — if you want a different format (e.g., JSON for programmatic use, or a single-block format for older SUNO versions), modify the template there.

### Tighten the trigger description

The trigger description in `SKILL.md`'s YAML frontmatter is what makes Claude decide whether to use the skill. If you find the skill under-triggers (Claude doesn't use it when you wanted), make the description more "pushy" — explicitly list more trigger phrases. If it over-triggers, narrow the description.

For systematic optimization, use Anthropic's [skill-creator](https://github.com/anthropics/anthropic-cookbook/tree/main/skills/skill_creator) tool which can run a description optimization loop.

---

## Multilingual support

The skill is designed to work across languages:

- **Conversation** — Claude responds to you in whichever language you used (Uzbek, Russian, English, Turkish, etc.)
- **Lyrics** — Generated in whatever language you ask for, including mixed-language (e.g., Uzbek verse + English chorus, which SUNO v4.5 handles well)
- **Production directives** — STYLE box, section tags `[...]`, and inline meta-tags `(...)` always stay in **English** because SUNO interprets English production terms most reliably

This is a deliberate design choice. SUNO's training data heavily favors English production vocabulary — using "warm Rhodes electric piano" produces consistent results, while non-English equivalents are interpreted unpredictably.

---

## Roadmap

Things planned or being considered:

- [ ] **Genre coverage** — add Reggaeton, Afrobeats, K-pop, Phonk, Hyperpop templates
- [ ] **Uzbek genre pack** — local genre templates (zamonaviy estrada, milliy/etnik fusion)
- [ ] **Programmatic mode** — JSON output for app integrations
- [ ] **Multi-clip mode** — generate consistent prompts for a multi-track album/EP
- [ ] **Stem-aware prompts** — separate prompts optimized for SUNO's stem export
- [ ] **Eval suite** — automated tests scoring generated prompts on SUNO output quality
- [ ] **Prompt-to-video** — pair with cinematic video prompts for music videos

If you'd like to see something added, open an issue!

---

## Contributing

Contributions are very welcome — especially:

- New genre templates
- Better vocabulary banks for existing genres
- Real-world worked examples (input → SUNO output you got)
- Bug reports for cases where the skill produces bad prompts

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to submit.

---

## License

MIT — see [LICENSE](./LICENSE).

This skill is provided as-is and is not affiliated with [SUNO](https://suno.com) or [Anthropic](https://www.anthropic.com). SUNO and Claude are trademarks of their respective owners.

---

## Acknowledgments

Built with the [Anthropic Claude Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) framework. Inspired by countless hours of trial and error with SUNO across multiple AI music projects.

If this saved you time, ⭐ the repo and share it with someone who's still wrestling with their SUNO prompts.

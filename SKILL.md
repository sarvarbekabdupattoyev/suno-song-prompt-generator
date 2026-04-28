---
name: suno-song-prompt-generator
description: Generate production-ready SUNO music prompts (v4 / v4.5) that describe a song's full sonic arc — intro, verses, pre-chorus build, chorus payoff, bridge, and outro — with second-by-second production notes, vocal styling, instrumentation, BPM, key, and mood. Use this skill whenever the user asks for a SUNO prompt, "Suno uchun prompt", a music generation prompt, a song style prompt, an ambient track for a YouTube channel (including "Millennium Vibes"-style ambient), wants to recreate the style of a reference track in SUNO, or provides their own lyrics that need to be tagged with [Intro] / [Verse] / [Chorus] / [Bridge] / [Outro] sections. Trigger this skill for any SUNO v3, v4, v4.5 request, for "qo'shiq prompti" / "musiqa prompti" requests in Uzbek, and any time the user wants section-by-section breakdowns of how a song starts, develops, climaxes, and ends.
---

# SUNO Song Prompt Generator

Produce SUNO-ready prompts in two labeled blocks: a **STYLE** box (sonic identity) and a **LYRICS** box (structural tags + inline meta-tags + lyrics). The output must be paste-ready for SUNO Custom Mode without further editing.

The skill supports two input modes:
1. **Reference mode** — "in the style of X" → analyze that reference, produce a prompt that captures the sound without copying lyrics
2. **Genre + lyrics mode** — user provides lyrics + a genre/mood → tag the lyrics, write the style box

## Workflow

### Step 1 — Identify input mode

If the user has not made it clear, ask one short question (in their language): "Reference song bormi yoki o'zingiz lyrics yozasizmi?"

Decide:
- They named an artist/song → **Reference mode**
- They pasted lyrics or said "men yozaman" → **Genre + lyrics mode**

### Step 2 — Build the style profile

Capture all of the following before writing anything. Keep it as internal scratch — don't show the raw checklist to the user.

- **Genre + sub-genre** — be specific ("synthwave / outrun", not just "electronic")
- **BPM** — a number, not an adjective ("110 bpm", not "medium tempo")
- **Key & mode** — optional but improves coherence (e.g., A minor, F# Dorian)
- **Vocal**: gender, register, character (airy / breathy / raspy / belted / spoken / whispered), effects (reverb, slap delay, doubling, vocoder, autotune), or "no vocals"
- **Lead instruments** — name 2–4 with character notes ("warm Rhodes electric piano", "detuned analog saw lead")
- **Rhythm section** — drum character (boom-bap / four-on-the-floor / broken trap / brushed jazz / no drums), bass character (sub / picked electric / upright / FM)
- **Texture / atmosphere** — pads, ambient layers, field recordings, vinyl crackle, tape saturation
- **Production** — lo-fi / polished / vintage / modern / sidechained / dry / wet
- **Mood arc** — starting emotion → ending emotion (e.g., "isolated → resolved", "tense → triumphant")

If user only gave a vibe ("tungi shahar, yolg'izlik"), invent reasonable defaults pulled from `references/genre-descriptors.md`.

### Step 3 — Write the section-by-section arc

For each section decide three things: **what enters**, **what changes**, **what the listener feels**. Use the templates in `references/structure-templates.md` — pick one based on genre.

Approximate timing for a standard 2:30–3:00 SUNO track:

| Section | Approx. time | What happens |
|---|---|---|
| Intro | 0:00–0:15 | Establish space; usually 1–2 elements only |
| Verse 1 | 0:15–0:45 | Vocal enters; minimal accompaniment |
| Pre-Chorus | 0:45–1:00 | Build — add element, rise pitch / volume / filter |
| Chorus | 1:00–1:25 | Full arrangement; the hook lands |
| Verse 2 | 1:25–1:50 | Pull back, add 1 new variation (new instrument, harmony) |
| Chorus 2 | 1:50–2:10 | Often slightly bigger than chorus 1 |
| Bridge | 2:10–2:25 | Contrast: new chord, new texture, or breakdown |
| Final Chorus / Outro | 2:25–end | Resolution; fade, tail, or hard stop |

For ambient / lofi / cinematic tracks the timing and section names change — see `references/structure-templates.md`.

**Echo principle:** the closing element should echo the opening element (same pad, same atmosphere, same single instrument). This makes the track feel resolved.

### Step 4 — Format the output for SUNO

Output exactly two labeled blocks. Nothing else above them. A short note below the blocks is fine (1–2 sentences).

```
STYLE:
<200–1000 chars: genre, BPM, key, vocal, instruments, rhythm, texture, production, mood>

LYRICS:
[Intro]
(instrumental, atmospheric — soft pad swell, distant vinyl crackle)

[Verse 1]
(soft male vocal, close-mic, slight reverb)
<lyric line>
<lyric line>
...

[Pre-Chorus]
(building — add hi-hats, vocal doubles, filter rise)
<lyric line>
...

[Chorus]
(full arrangement — punchy kick drops in, layered harmonies)
<lyric line>
...

[Verse 2]
(pull back — drums out, only Rhodes + bass)
...

[Bridge]
(stripped — only piano + voice, modulate to relative major)
...

[Final Chorus]
(biggest moment — strings join, vocal stack widens)
...

[Outro]
(slow fade — reverb tail, last instrument is the pad that opened the track)
```

`[Square brackets]` mark sections. `(parentheses)` are inline meta-tags describing performance / production for the lines that follow.

### Step 5 — Sanity check before delivering

- Style box ≤ 1000 chars (ideal: 300–600 for v4.5)
- Every section has at least one production cue, not just lyrics
- BPM is a number
- Genre stack is at most 1 primary + 1 modifier (not 4)
- Opening element echoes in the outro
- If reference mode: no copyrighted lyrics, no copied hook phrases
- Lyrics language matches what the user asked for; tags and meta-tags stay in English

## Reference mode — copyright guard

When the user names a song or artist as a reference:

- DO describe the sonic fingerprint: "lofi hip-hop in the style of '90s J Dilla — dusty MPC drums, sampled jazz Rhodes chords, off-grid swing, vinyl noise floor"
- DO NOT reproduce lyrics, melodies, or distinctive hook phrases from the reference
- If the user asks for the actual lyrics of a copyrighted song, decline politely and offer original lyrics on the same theme

## Reference files

Read the file that matches the user's situation **before** writing the prompt:

- `references/suno-syntax.md` — full list of section tags, inline meta-tags, v4.5-specific syntax, common pitfalls
- `references/structure-templates.md` — section structures by genre (pop, ambient, lofi, synthwave, hip-hop, drum & bass, ballad)
- `references/genre-descriptors.md` — vocabulary banks per genre (instruments, drum patterns, mood words, production adjectives, BPM ranges)
- `references/examples.md` — three full worked examples showing input → analysis → final SUNO output

For typical use, read `structure-templates.md` + `genre-descriptors.md` together. Read `suno-syntax.md` whenever you're unsure about a tag. Read `examples.md` if the user is new to SUNO and wants to see the format before committing.

## Language

Reply to the user in their language (Uzbek, Russian, English — whatever they used). The SUNO prompt itself — STYLE box + section tags + inline meta-tags — must be written in **English** because SUNO interprets English production terms most reliably. The lyrics inside the LYRICS block can be in any language the user requests.

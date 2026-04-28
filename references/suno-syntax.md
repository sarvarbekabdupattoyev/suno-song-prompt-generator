# SUNO Syntax Reference

Everything you need to know about how SUNO interprets tags, meta-tags, and style boxes — plus what NOT to do.

## Section tags (square brackets)

These mark structural sections. Place each on its own line.

**Standard song sections:**
- `[Intro]` — opening, often instrumental or sparse vocal
- `[Verse]` / `[Verse 1]` / `[Verse 2]` / `[Verse 3]` — narrative sections
- `[Pre-Chorus]` — transitional build before chorus
- `[Chorus]` — main hook, repeated section
- `[Post-Chorus]` — extension after chorus, often hooky
- `[Bridge]` — contrasting section, used once
- `[Hook]` — alternative to chorus in hip-hop
- `[Refrain]` — short repeated line
- `[Final Chorus]` — last chorus, signal SUNO to lift it

**Instrumental sections:**
- `[Instrumental]` — generic no-vocals block
- `[Guitar Solo]` / `[Piano Solo]` / `[Sax Solo]` / `[Synth Solo]` — instrument-specific
- `[Drum Break]` — drums alone
- `[Drop]` — for EDM / DnB / dubstep
- `[Build]` — riser/buildup section
- `[Breakdown]` — stripped-back section

**Endings:**
- `[Outro]` — closing section
- `[Fade Out]` — explicit fade
- `[End]` — hard stop

## Inline meta-tags (parentheses)

Place above the lines they affect. They describe HOW the following content is performed and produced.

**Performance:**
- `(whispered)` `(spoken)` `(belted)` `(falsetto)` `(growled)`
- `(soft)` `(intense)` `(crescendo)` `(decrescendo)`
- `(harmonies)` `(stacked vocals)` `(call and response)`
- `(ad libs)` `(unison vocals)`

**Vocal effects:**
- `(reverb)` `(delay)` `(slap delay)` `(echo)` `(distortion)`
- `(vocoder)` `(autotune)` `(formant shift)`
- `(filtered)` `(low-pass sweep)` `(high-pass)` `(telephone EQ)`
- `(doubled)` `(triple-tracked)` `(panned wide)`

**Atmosphere / SFX:**
- `(rain sfx)` `(crowd noise)` `(vinyl crackle)` `(tape hiss)`
- `(thunder)` `(bird sounds)` `(cafe ambience)`
- `(silence)` `(big drop)` `(beat drops)`

**Energy / dynamics / arrangement:**
- `(soft kick enters)` `(snare on 2 and 4)` `(half-time feel)`
- `(double-time hi-hats)` `(808 sub bass enters)` `(strings swell)`
- `(filter rise)` `(white noise riser)` `(snare roll)`
- `(beat drops out)` `(only piano)` `(full arrangement)`

## Style box guidance

Recommended fields, comma-separated, ~300–600 chars total. Order matters less than coverage:

```
<genre/sub-genre>, <BPM> bpm, <key>, <vocal description>, <lead instruments with character>, <rhythm description>, <texture/atmosphere>, <production style>, <mood arc>
```

Example:
```
synthwave / outrun, 110 bpm, A minor, breathy female vocal with light reverb, detuned analog saw lead and warm Juno pads, gated reverb snare and four-on-the-floor kick, layered arpeggiated bass, neon and rain atmosphere, polished retro production with sidechain compression, nostalgic and driving
```

## v4.5 specifics

- Style box accepts longer descriptions (up to ~1000 chars effectively)
- Better at following multiple section tags in a single song
- Honors timing-style cues like `(at 0:45 the kick drops out)` more reliably
- Supports up to ~4-minute outputs in a single generation
- Mixed-language lyrics work better than v4 (e.g., Uzbek verse + English chorus)
- Supports more nuanced vocal descriptors (e.g., "raspy lower register with slight vocal fry")
- Can interpret "in the style of [genre/era]" in the style box more reliably

## Common pitfalls

**Avoid:**
- Stacking too many genres ("rock pop hip-hop edm") — pick 1 primary, 1 modifier max
- Vague descriptors ("cool", "nice", "epic", "amazing") — they get ignored, be specific
- Asking for >5 instruments — name 3–4 lead voices, the rest goes in "texture"
- Conflicting BPM and feel ("180 bpm slow ballad")
- Using artist names directly in the STYLE box ("like Adele") — describe their sonic fingerprint instead
- Putting lyrics in the style box or production notes in the lyrics box
- Square brackets that aren't standard sections (`[Cool Part]`) — SUNO ignores them

**Prefer:**
- One specific number for BPM
- One key (with optional mode)
- 3–4 named instruments with character adjectives
- Production-style adjectives ("dry", "lush", "compressed", "saturated")
- A clear mood arc (where it starts, where it ends)

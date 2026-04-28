# Song Structure Templates

Pick the template that matches the user's genre, then adapt section count to fit a 2:30–3:00 SUNO output.

## Pop / Singer-Songwriter

```
[Intro]            (4–8 bars, instrumental or hummed motif)
[Verse 1]          (16 bars, vocal + minimal accompaniment)
[Pre-Chorus]       (8 bars, build with new element)
[Chorus]           (16 bars, full arrangement, the hook)
[Verse 2]          (16 bars, slight variation)
[Pre-Chorus]
[Chorus]
[Bridge]           (8 bars, contrast — new chord, half-time, breakdown)
[Final Chorus]     (lifted — key up, extra harmonies, or breakdown-then-back)
[Outro]            (fade or last-line callback to the intro)
```

## Lofi Hip-Hop

```
[Intro]            (vinyl crackle + chord loop, 4 bars)
[Beat]             (drums enter, the loop locks)
[Verse]            (optional — lofi is often instrumental)
[Variation]        (filter sweep, new chord, or melodic flip — 8 bars)
[Beat]             (return to main loop)
[Outro]            (drums drop out, last chord rings, vinyl crackle remains)
```

Lofi often has no vocals at all. If vocals exist, they're low in the mix, often whispered or sampled. Skip `[Verse]` tags entirely and use `[Variation]` / `[Bridge]` blocks for instrumental change-ups.

## Ambient / Cinematic (Millennium Vibes-style)

```
[Intro]            (drone or pad, 30–60s — a single sustained element)
[Development]      (additional layer enters, melodic motif appears)
[Climax]           (full texture — strings, choir, sub-bass, all layers active)
[Decay]            (elements fall away one by one, return to opening texture)
[Outro]            (fade to silence or single sustained note)
```

For long-form ambient (10+ minutes), repeat Development → Climax → Decay cycles with different motifs. SUNO single generations cap at ~4 minutes, so for longer YouTube content the user will need to stitch multiple generations.

Use `[Texture Shift]` instead of `[Chorus]` if you want a section change without dynamic increase.

## Synthwave / Retrowave / Outrun

```
[Intro]            (arpeggiated synth, gradual build, 8–16 bars)
[Verse 1]          (drums kick in with gated reverb, vocal enters)
[Pre-Chorus]       (filter rise on pad, snare roll into chorus)
[Chorus]           (lead synth + vocals + four-on-the-floor)
[Verse 2]
[Chorus]
[Synth Solo]       (gated reverb lead — replaces a traditional bridge)
[Final Chorus]
[Outro]            (arpeggiator alone, fades like the intro)
```

## Hip-Hop / Trap

```
[Intro]            (atmospheric — pad + 808, 8 bars)
[Verse 1]          (16 bars, full beat)
[Hook]             (8 bars, melodic chorus)
[Verse 2]          (16 bars)
[Hook]
[Bridge]           (4–8 bars, often half-time or beat-out)
[Hook]
[Outro]            (beat fades or hard stop with final ad-lib)
```

## Drum & Bass / Electronic

```
[Intro]            (pad + filter sweep, 16 bars)
[Build]            (snare roll + white noise riser)
[Drop]             (bass + drums explode in, the main groove)
[Breakdown]        (filter out drums, melodic interlude)
[Build 2]
[Drop 2]           (bigger — add new element, often a vocal chop or new lead)
[Outro]            (drums out, pad sustains and fades)
```

## Ballad

```
[Intro]            (solo piano or fingerpicked guitar, 8 bars)
[Verse 1]          (voice + accompaniment only)
[Chorus]           (drums enter softly, strings join)
[Verse 2]          (slight arrangement increase — bass, light percussion)
[Chorus]
[Bridge]           (key change up, or stripped-back to voice + piano)
[Final Chorus]     (full orchestral or band arrangement, biggest moment)
[Outro]            (return to opening accompaniment, fade)
```

## Rock / Indie Rock

```
[Intro]            (riff-based, 4 bars, full band or guitar alone)
[Verse 1]          (drums in, bass in)
[Pre-Chorus]
[Chorus]           (loudest part, double-tracked vocals)
[Verse 2]
[Chorus]
[Guitar Solo]      (8–16 bars)
[Bridge]           (often half-time or breakdown)
[Final Chorus]
[Outro]            (riff returns, ringing chord, or full stop)
```

## Folk / Acoustic

```
[Intro]            (fingerpicked guitar or strummed open chords, 4 bars)
[Verse 1]
[Chorus]           (group harmonies enter)
[Verse 2]
[Chorus]
[Bridge]
[Final Chorus]     (full harmony stack)
[Outro]            (instrumental restatement of intro)
```

## Choosing a template

| User says... | Use |
|---|---|
| "song with a chorus", "pop song" | **Pop** |
| "ambient", "background music", "Millennium Vibes", "study music" with no beat | **Ambient** |
| "beat", "instrumental hip-hop", "lofi", "study beats" | **Lofi** |
| "80s", "Stranger Things vibe", "neon", "retro electronic" | **Synthwave** |
| "rap", "trap", "drill", "boom-bap" | **Hip-Hop** |
| "DnB", "drum and bass", "EDM", "festival", "dubstep" | **DnB / Electronic** |
| "emotional", "piano song", "love song", "slow" | **Ballad** |
| "indie", "alt rock", "guitar band" | **Rock** |
| "acoustic", "folk", "campfire" | **Folk** |
| Unclear | **Pop** (safest default) |

# Changelog

All notable changes to this skill are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-04-28

### Added

- Initial release of the SUNO Song Prompt Generator skill
- `SKILL.md` — main workflow (5-step process: identify mode → build style profile → write section arc → format for SUNO → sanity check)
- `references/suno-syntax.md` — full reference of SUNO `[section]` tags, `(inline meta)` tags, style box guidance, v4.5 specifics, and common pitfalls
- `references/structure-templates.md` — section structure templates for 10 genres: Pop, Lofi Hip-Hop, Ambient/Cinematic, Synthwave, Hip-Hop/Trap, Drum & Bass, Ballad, Indie/Alt Rock, Folk/Acoustic, House
- `references/genre-descriptors.md` — vocabulary banks per genre (instruments, drum patterns, mood words, production adjectives, BPM ranges) plus cross-genre vocal and mood word lists
- `references/examples.md` — three full worked examples covering reference mode, genre+lyrics mode, and mood-only mode (English bedroom-pop, Uzbek synthwave, Millennium Vibes-style ambient)
- Multilingual support — replies in user's language, lyrics in any language, production directives kept in English for SUNO compatibility
- Reference mode copyright guard — describes sonic fingerprint without reproducing copyrighted lyrics or melodies

### Compatible with

- SUNO v3, v4, v4.5
- Claude Code
- Claude.ai (manual system-prompt mode)
- Anthropic API

---

## [Unreleased]

### Planned

- Reggaeton, Afrobeats, K-pop, Phonk, Hyperpop genre templates
- Uzbek-specific genre pack (zamonaviy estrada, milliy/etnik fusion)
- JSON output mode for programmatic integrations
- Multi-clip / album-consistent generation mode
- Automated eval suite for prompt quality regression testing

[1.0.0]: https://github.com/<YOUR_USERNAME>/suno-song-prompt-generator/releases/tag/v1.0.0
[Unreleased]: https://github.com/<YOUR_USERNAME>/suno-song-prompt-generator/compare/v1.0.0...HEAD

# GORILLAS — artillery duel for the Jupiter Ace

A from-scratch clone of the *mechanics* of the QBasic `GORILLAS.BAS`
artillery duel (two gorillas, a random skyline, wind-affected banana
parabolas, destructible buildings), written in Ace Forth for the stock
3 KB Jupiter Ace. No original code is used or referenced; everything is
written from scratch.

## Doctrine

- **Spec before code.** This repo starts, like ROGUE, with specs and
  pseudocode only; game code comes after the probes retire the TBDs.
- Confidence marks: [C] confirmed, [S] single-source/strong inference,
  [TBD] to settle before or during implementation.
- Development harness: Andrew's own Jupiter Ace emulator
  (telperion2025/jupiter_ace) — headless scripted runs, SVG screenshots
  (white-on-black), .tap packaging, speaker-event capture.
- Reference spec: docs/design-spec.md (authored in the emulator repo at
  docs/gorillas/design-spec.md; copied here as the game's own home).
- Portable core: docs/core-spec.md — platform-neutral pseudocode the
  Ace Forth implementation realises section by section.

## Status

- Design spec: complete (draft).
- Core spec pseudocode: complete (draft, TBDs marked).
- Probes: 1.1 word-lifecycle PASS 2026-11-27 (in the emulator repo,
  probes/gorillas/). 1.2 plot vocabulary is next; it retires the
  PLOT/UNPLOT TBD in core-spec §0.
- No game code yet, by explicit choice.

## Build ladder

Phase 1 probes → Phase 2 static scene → Phase 3 input → Phase 4 flight
→ Phase 5 game loop → Phase 6 packaging. Each rung ends in a verifier:
a headless emulator run, a screenshot, or a tape round-trip. See
design-spec §10.

## Licence

Copyright (c) 2026 Andrew Christison, under the MIT licence: see [LICENSE](LICENSE).

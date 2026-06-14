---
name: screenplay-breakdown
description: Break a shooting script into production data — scenes, cast, locations, props, wardrobe, SFX/VFX, day/night, and page counts — the backbone of scheduling and budgeting.
type: acquired
company: Rukuö Pictures
slash-command: /screenplay-breakdown
---

# /screenplay-breakdown — Script → production data

**Primary owner: WÖBLA, with TÖRÍ and ÙTÖ.** Converts a script into the
structured breakdown that scheduling, budgeting, shot lists, and continuity
all build on.

## When to invoke

- A shooting script (or locked draft) exists and pre-production needs the
  scene-by-scene production data.
- A production package or schedule is being assembled.

## Inputs

- The shooting script (WÖBLA)
- The director's treatment for intent (WÖTSÖ)

## Procedure

For each scene, extract:
1. **Scene header** — number, INT/EXT, location, day/night, page eighths.
2. **Synopsis** — one line of what happens.
3. **Cast** — speaking + featured characters present.
4. **Background** — extras/atmosphere.
5. **Locations** — practical/build/virtual (flag for KÀLÖ + SIWÖ).
6. **Props & set dressing** — itemized (KÀLÖ).
7. **Wardrobe / makeup** — notable items (KÀLÖ / SÉWÖ).
8. **SFX / VFX** — flag VFX scenes for SIWÖ's `/vfx-brief`.
9. **Sound** — special production-sound needs (KOL).
10. **Stunts / special** — risk flags for ÙTÖ.
11. **Heritage flag** — culturally specific elements → DITSÖ (advisory).

Roll up totals: scene count, page count, location count, cast-day estimates.

## Outputs

- `breakdown.md` (or sheet) under `company/products/.../<work>/breakdown/`
- Per-department pull lists (props, cast, locations, VFX)
- ATLAS task status via `atlas_cli.py log-task`

## Quality gate

SÒRKULA `/review`. Breakdown must reconcile with the current script revision
(coordinate with TÖRÍ on continuity of revisions).

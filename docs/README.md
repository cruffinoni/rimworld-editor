# RimWorld Editor — Documentation

This directory is the project's source of truth for **what we are building, why, and how**.
It replaces the former `project-revival.md` and `GENERATED_CORE_NOTES.md`.

## What this project is

A savegame editor for RimWorld. It does not try to be a general-purpose mod tool.
It tries to be a tool that **never loses data**, that understands the parts of the save it models,
and that tells you honestly about the parts it does not.

## Reading order

| # | Document | What it answers |
|---|---|---|
| 1 | [vision.md](vision.md) | What the project is, the engine/editor split, and the history that led here |
| 2 | [architecture.md](architecture.md) | The four engine artifacts, the typed Go model, binding and commit |
| 3 | [save-format.md](save-format.md) | What RimWorld's Scribe format actually looks like (evidence-based) |
| 4 | [requirements-engine.md](requirements-engine.md) | What the engine must and must not do |
| 5 | [requirements-editor.md](requirements-editor.md) | What the editor must and must not do |
| 6 | [decisions.md](decisions.md) | The decisions we made, with context and consequences |
| 7 | [layout.md](layout.md) | Recommended repository and documentation tree |
| 8 | [roadmap.md](roadmap.md) | Phases, the first vertical slice, and risks |
| 9 | [measurements.md](measurements.md) | Everything measured on the real game, saves and old code |

## The three invariants

Every design choice is downstream of these:

1. **Safety.** An unedited save is written back byte-for-byte identically. No exceptions, no "almost".
2. **Fidelity.** The schema explains the save, and where it does not, the engine says so explicitly (per field, per class), rather than guessing or dropping.
3. **Explicitness.** Unknown data is preserved and reported. Nothing is silently discarded, and nothing panics.

## Current status

Design agreed. Implementation not started in the new shape.
The old code (XML-sample inference, reflection encoder, `generated/`) is to be retired, not extended.
See [layout.md](layout.md) for the migration map and [roadmap.md](roadmap.md) for the first slice.

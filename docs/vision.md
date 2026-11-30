# Vision

## The product

A personal RimWorld savegame editor written in Go. It reads a save, lets you inspect and modify
game entities (pawns, health, skills, relations, factions, world), and writes the save back safely.

It is not a modding framework and not a general-purpose XML editor. Its value is:
**typing for what is known, preservation for what is not.**

## Engine and editor

Two parts, with a deliberate boundary:

**The engine understands.** It turns two inputs into one editable model:

- **Vocabulary** — from the game's code (`Assembly-CSharp.dll`, DLC assemblies, later mod DLLs):
  which types exist, which fields each `ExposeData` declares, their declared types, inheritance,
  which subtypes may appear under which field, and how Scribe renders each value.
- **Utterance** — from the save file: the actual instance graph, including runtime-selected
  subtypes and anything mods added.

The engine produces three things: a **schema** (compiled, versioned), a **document**
(lossless representation of the save), and a **binding** between them (typed values plus an
explicit list of what could not be bound).

**The editor attributes meaning.** It knows that `Pawn.hediffs` are the positive and negative
conditions affecting a pawn's health, that `skills` are editable levels, that `relations` connect
pawns. It operates on bound, typed data and never parses XML.

The boundary matters: game *logic* belongs to the editor, game *serialization* belongs to the engine.
The previous implementation already respected this split; it is kept.

## Why the previous approach failed

The first implementation (2022–2023, refactored 2024–2025) generated Go structures by inferring
types from XML samples. That was the central mistake, and it fails in a way that is invisible
until it is fatal.

A save is a snapshot. It contains no types, no field declarations, no relationships — only names
and text. Inferring the vocabulary from snapshots means:

- the same tag means different things in different classes (measured: `id` appears 52,043 times,
  551 of them numeric and 51,492 as strings; `immunity` appears as 5 floats and 572 objects;
  `thing` as 10 def references and 68 objects);
- types are only as complete as the samples: fields that were default in the sample are missing;
- collections, single-element lists and fixed-size arrays are guessed from counts
  (the old generator emitted `[23]*Components` from a sample);
- every new mod, game version or save configuration invalidates the model.

The old generator had 1.5k lines of reconciliation heuristics (`mismatch*.go`, `array.go`,
`custom_type.go`) to paper over this, plus a fallback that collapsed whole subtrees to
`*domain.Element` and occasionally panicked. It could not be fixed, because the information
it needed was never in the input.

The editor itself was not wrong. The engine was answering the wrong question.

## The shift

**The save is a snapshot without context. The code is context without instances.**
The engine needs both, for different reasons:

- code gives the **vocabulary** (names, types, shapes, defaults, dispatch);
- the save gives the **utterance** (instances, mod classes, version-specific values).

And the save is also the **falsification corpus**: if the extracted schema cannot explain a
vanilla save, the schema is wrong. That is how correctness is measured — not by counting how
many types were generated.

## Principles

1. **The declaration decides the type.** Not the tag, not the path, not the sample.
2. **Unknown is a state, not an error.** It is preserved, attributed to a field, and reported.
3. **The document is the source of truth for writing.** Typed values are a view; the serializer
   works from the tree.
4. **Only changed fields are re-encoded.** Everything else is written back verbatim.
5. **Nothing panics on user data.** Errors are values; unbound data is kept.
6. **Determinism.** Same inputs produce the same generated code, the same names, the same output.
7. **Start with vanilla, leave room for the rest.** Vanilla is the reference implementation of
   "strong"; mods are the stress test of "room for the unknown".

## Non-goals

- Supporting arbitrary mods on day one.
- Reimplementing RimWorld's game logic.
- Redistributing decompiled or generated game code (personal use, no distribution).
- A GUI before the engine and CLI are trustworthy.

## Definition of success

The project is successful when:

- a real 55 MB, 819-mod save can be loaded, inspected and edited, and written back
  without touching a single byte outside the edited fields;
- the vanilla schema explains every non-structural node of a vanilla save, and the engine reports
  exactly which nodes of a modded save it does not explain;
- adding a modded class is a schema/data extension, not a change to the editor's code or a panic.

# Engine requirements

The engine is the `internal/document` + `internal/schema` + `internal/binding` + `internal/commit`
group, plus the extractor and codegen. The editor is a consumer.

## Functional requirements

**E1 — Schema extraction.** From a game assembly set, produce a descriptor set containing, for
every serializable type: full and simple name, assembly, base type, abstract flag, ordered field
list (label, Scribe kind, declared type, generic arguments, default, forceSave, dispatch mode),
enum members, and the resolved `Class` dispatch registry.

*Acceptance:* the registry covers 100% of concrete serializable types in the assembly
(1,822 for vanilla 1.7), and no type with an `ExposeData` declaration is missing.

**E2 — Deterministic code generation.** Descriptor set to Go package(s) with structs, interfaces,
enums and registry. Same input produces byte-identical output.

*Acceptance:* running codegen twice yields no diff; no random identifiers anywhere.

**E3 — Lossless document.** Parse a save into a document that preserves element order, attribute
order, text, comments, processing instructions, empty-vs-self-closing form, BOM and exact byte
spans.

*Acceptance:* parse, then write with no edits, is byte-identical on every corpus file.

**E4 — Typed binding.** Decode the document into generated Go values, recording per field:
source node, raw text, and status (`Bound`, `Default`, `Unbound`).

*Acceptance:* every field of a vanilla save binds as `Bound` or `Default`; every failure is
attributable to a specific field and path.

**E5 — Polymorphism.** Dispatch on `Class` through the registry. Unknown or abstract class:
instantiate the declared base type, decode known fields, preserve the rest, mark `Partial`.

*Acceptance:* a save containing mod classes loads without error and reports exactly those classes.

**E6 — Diff commit.** Only fields whose value changed are re-encoded. Unchanged nodes are emitted
from their spans. Scribe rules are applied: default omission, forceSave, the three null forms,
enum/bool/Vector3 formatting, `Class` attribute, list insert/delete, `EnterNode` blocks.

*Acceptance:* editing one scalar in a 55 MB save changes exactly one node in the output; nothing
else differs.

**E7 — Unbound data is never written.** Fields that failed to bind are skipped by the commit; a
value that cannot be encoded aborts the commit atomically.

*Acceptance:* no partial or best-effort save is ever produced.

**E8 — Version selection.** Pick the descriptor set from `meta/gameVersion`. If no set matches,
refuse to open with a clear error.

*Acceptance:* opening a 1.5 save with only a 1.7 schema fails cleanly, with no writes.

**E9 — Reporting.** Produce a machine-readable report of unbound fields and classes, per save.

*Acceptance:* the report is the input to the next extractor iteration; it is empty for vanilla.

**E10 — Atomic writes.** Write to a temporary file, sync, rename. Optional timestamped backup of
the original.

## Non-functional requirements

| ID | Requirement |
|---|---|
| N1 | No panic on any corpus or fuzz input. Errors are values. |
| N2 | A 55 MB save loads and binds in under 2 s on the development machine, under 1 GB RSS. |
| N3 | The engine never needs the network. |
| N4 | The extractor runs offline against locally installed assemblies only. |
| N5 | Determinism: extraction, codegen, naming and output bytes. |
| N6 | Corpus-driven: every fidelity failure produces a reproducible case in `testdata/`. |
| N7 | The descriptor format is versioned and documented; it is the seam to the extractor. |

## Explicit non-requirements

- Supporting mods in the schema from day one.
- Recovering arbitrary C# logic (loops, computed labels, conditional writes) with 100% accuracy.
  Unrecoverable constructs must be *detected and declared*, not silently approximated.
- Streaming partial edits of enormous saves before the full-load path is proven.

## Validation gates

1. **Safety gate**: byte-identical round trip on the corpus. Blocks any release.
2. **Fidelity gate**: full re-encode produces a structurally identical tree for vanilla saves.
   Failures are recorded as the engine's backlog, not hidden.
3. **Coverage gate**: registry covers all concrete serializable classes; every unbound field has a
   reason in the report.

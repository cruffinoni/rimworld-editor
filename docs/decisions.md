# Decisions

Short records of the choices that shape the project. Each has the context, the decision and what
it costs.

## D1 — Derive the schema from game code, not from save samples

**Context.** The first implementation inferred types from XML samples. A save is a snapshot without
context; it cannot tell you the declared type of a field, whether a value was omitted because it
was default, or what other classes exist.

**Decision.** The vocabulary (types, fields, shapes, defaults, dispatch) comes from the game
assemblies. The save supplies instances and is used to falsify the schema.

**Consequences.** An extractor and a decompiler/metadata toolchain become part of the build. In
exchange, the vocabulary is complete for vanilla, and type inference/reconciliation disappears.

## D2 — The schema is data; generated Go types are views, not storage

**Context.** Generated structs were the storage model, so anything not generated was lost.

**Decision.** The schema is a committed descriptor set (JSON). Go types are generated from it for
ergonomics. The document is the storage. The editor edits typed values; the writer writes the
document.

**Consequences.** Two artifacts to keep in sync (descriptors and generated code), and a codegen
step. In exchange, versioning, mod extension and unknown data all become representable.

## D3 — The lossless document, with source spans, is the source of truth for writing

**Context.** Rebuilding XML from structs is lossy: unknown nodes, ordering, formatting, comments
and BOM all drift.

**Decision.** Parse the save into a document that keeps every node's original byte span. Untouched
nodes are emitted verbatim; only edited nodes are re-rendered.

**Consequences.** "Byte-identical when unedited" becomes structural, not a formatting gamble.
Memory holds the source plus the tree (acceptable at 55 MB). The writer needs two paths: span copy
and canonical render.

## D4 — Decode, edit, diff, commit

**Context.** Full re-encode loses data; pure path editing loses the typed model.

**Decision.** Decode into typed values with per-field provenance. The editor mutates plain Go
structs. Commit compares new values with the raw values captured at decode and writes only what
changed.

**Consequences.** No dirty-tracking API; diffing must be reliable. Fields that failed to decode are
never written. Scribe's omission rules must be modeled exactly.

## D5 — Unknown data is a first-class state

**Context.** The old binder dropped unknown elements and occasionally panicked.

**Decision.** Every failure to bind is attributed to a field or class and recorded. Unknown nodes
stay in the document. Binding never panics on user data.

**Consequences.** The engine reports rather than guesses, which is also how the extractor backlog
is generated. The editor must present partial objects honestly.

## D6 — Polymorphism uses interfaces, base structs and a generated registry

**Context.** C# has single inheritance and runtime subtype dispatch; Go has neither.

**Decision.** A class with serializable subclasses becomes an interface plus a base struct;
subclasses embed the parent base by pointer. A generated `map[string]func() any` covers every
concrete serializable type. Field access goes through embedding; polymorphic lists are slices of
the interface.

**Consequences.** The editor uses type switches for subtype-specific fields. The registry must be
closed over the full hierarchy, not only over types that declare `ExposeData`.

## D7 — Names come from C# types, disambiguated deterministically

**Context.** The old generator named structs after XML ancestry (93-character names) and resolved
collisions with `rand.Intn(100000)`, making output non-reproducible.

**Decision.** Use the C# simple name. Measured: zero collisions among 1,822 concrete serializable
vanilla types. Collisions (mods, nested types, generics) are resolved with the shortest unique
namespace suffix, recorded in a `names.lock` artifact. Never random.

**Consequences.** Readable, stable names and reviewable renames. Mod collisions change only the
mod's package.

## D8 — One package per generation unit, not per C# namespace

**Context.** Mirroring namespaces looks natural but C# namespaces are mutually recursive
(`Verse` ↔ `RimWorld`); Go forbids import cycles.

**Decision.** One Go package per game version (later per mod), under `internal/schema`.

**Consequences.** Large packages (1,800+ types), which the compiler and gopls handle fine.
Cross-unit references stay acyclic.

## D9 — One schema per game version

**Context.** Field types, classes and defaults change between versions.

**Decision.** Descriptor sets and generated packages are per version. Selection uses
`meta/gameVersion`. No match means refuse to open.

**Consequences.** Older saves require an older descriptor set. Generating a version requires that
version's assemblies.

## D10 — The extractor is a build-time Go tool

**Context.** The extractor must read .NET assemblies. A .NET implementation adds a second toolchain
(`dotnet`, a decompiler, NuGet) to a Go project; the editor needs none of it at runtime.

**Decision.** The extractor is a Go program (`cmd/rwextract`) that reads assemblies directly.
Metadata comes from `github.com/deploymenttheory/go-winmd` (MIT, standard library only); method
bodies and the `#US` heap are implemented in `internal/extract` using `debug/pe` and a small IL
decoder. The descriptor format remains the seam, so the tool can still move to its own repository.

**Consequences.** One language and one build. The metadata library is young (v1.0.0, small user
base), so pin and vendor it, and assert known counts in tests (16,225 TypeDefs and 1,225
`ExposeData` declarations for vanilla 1.7). Roslyn is no longer the default fallback;
decompiled C# would be a last resort.

## D11 — Method bodies: IL analysis in Go, with a validation oracle

**Context.** A naive IL scan extracted 4,299 labels quickly but missed 14% of dynamic labels and at
least one call in `Hediff`. The production extractor needs defaults, `forceSave`, guards and
`base.ExposeData()` position, all encoded in the method body.

**Decision.** Implement a flow-aware IL analyzer in Go. Keep the C# prototype's output as a
validation oracle for the first iteration (same labels, same counts), not as a build dependency.

**Consequences.** No decompiler and no second toolchain. More work on our side (opcode table,
control-flow), but it is bounded and testable. Decompiled C# plus Roslyn remains an option only if
a specific construct proves unreachable from IL.

## D12 — Two test properties, kept separate

**Context.** "Round-trip works" conflates safety and fidelity, and the old project had neither.

**Decision.** Safety: unedited save in, identical bytes out — always required. Fidelity: full
re-encode compared structurally — measures schema completeness and produces the backlog.

**Consequences.** Safety is cheap and blocks releases. Fidelity is allowed to fail visibly, with a
report.

## D13 — Retire the old implementation rather than extend it

**Context.** The old engine's core assumptions (sample inference, struct-as-storage, reflection
encoder) are the problem. Its bugs (map key/value desync, no-op slice writes, fixed-size arrays
from samples, unknown-data drops) are symptoms.

**Decision.** Keep the salvageable pieces (discovery, logging, the node idea) and remove the
inference engine, the reflection encoder and the `generated` package. See [layout.md](layout.md).

**Consequences.** A visible step backwards before progress, but no attempt to fix a model that
cannot be fixed.

## D14 — Vanilla first; mods are a schema extension

**Context.** The development machine has ~870 mods; the real save has 819 mod ids and 781 distinct
`Class` values. Vanilla is a small part of real usage but the only tractable first target.

**Decision.** Ship vanilla 1.7 first. Design for mods (per-mod descriptor sets, per-class reporting),
but do not block on them.

**Consequences.** The first usable tool will not understand most mod content. It must still load,
preserve and report it.

## D15 — Personal use, no redistribution of game-derived artifacts

**Context.** The schema and generated types are derived from decompiled/annotated game code.

**Decision.** The project is personal. Do not publish generated schemas or types without checking
Ludeon's terms.

**Consequences.** No distribution concerns for now; revisit before any public release.

## Rejected alternatives

- **Hand-written versioned schemas.** Enormous maintenance, and exactly what the code can generate.
- **Inferring from more save samples.** More samples cannot produce declarations, defaults or the
  set of possible subtypes.
- **Editing JSON schemas at runtime instead of typed Go.** Loses compile-time ergonomics and the
  point of the project.
- **Full re-encode as the write path.** Makes byte-identity impossible and data loss permanent.
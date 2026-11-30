# Architecture

## The four artifacts

~~~
Assembly-CSharp.dll / DLCs / mod DLLs          savegame (.rws)
              |                                      |
       [1] extractor                          [3] document
              |                                      |
       schema descriptors (JSON)                     |
              |                                      |
       [2] Go codegen --> typed model                |
              |                                      |
              +------------ [4] binding -------------+
                                   |
                              typed values
                                   |
                               editor
                                   |
                              commit (diff)
                                   |
                              document -> file
~~~

1. **Schema** — descriptors compiled from code. Build-time artifact, versioned.
2. **Typed model** — generated Go structs/interfaces plus a `Class` registry. Compile-time view.
3. **Document** — the lossless save representation. Runtime source of truth.
4. **Binding + commit** — decode into typed values, diff the edits, apply only what changed.

The editor sees only (2) and (4). It never sees (1), and it never parses (3) directly.

## 1. Schema

A descriptor set is produced for one game version from one assembly set. Minimum content per type:

| Field | Why |
|---|---|
| full name, simple name, assembly | identity and naming |
| base type, abstract flag | hierarchy and dispatch |
| ordered fields: label, Scribe kind | the wire contract |
| declared type + generic arguments | the Go type |
| default value + `forceSave` | omission on write |
| guard (conditional wrapper), if detected | "may be absent" |
| dispatch mode (`Class` or none) | polymorphism |
| enum members and their names | value encoding |

Extraction strategy — all in Go, no .NET toolchain at build time:

- **Metadata**: `github.com/deploymenttheory/go-winmd` (MIT, standard library only) reads the PE
  container, the heaps and the ECMA-335 tables — TypeDef/TypeRef with base types and flags,
  Field, MethodDef with RVA, interfaces, generic parameters, custom attributes and constants.
  Verified against `Assembly-CSharp.dll`: 16,225 TypeDefs and 1,225 `ExposeData` declarations,
  matching the independent C# reader exactly.
- **Method bodies**: the library deliberately stops at table metadata. The extractor adds two
  pieces: RVA → file offset via `debug/pe` (standard library), and an IL decoder (method headers,
  opcode table, operand sizes). The C# prototype did this in ~150 lines; in Go it is a
  self-contained package.
- **User strings**: `ldstr` labels live in the `#US` heap, which the library does not expose.
  The extractor parses that heap directly (about 40 lines).
- **Semantics**: Scribe call recognition, default and `forceSave` recovery, guards and
  `base.ExposeData()` position follow the same rules as the prototype, validated against real
  saves. A naive linear scan extracted 4,299 labels from 4,303 call sites in 2.6 s but missed
  dynamic labels (609 sites) and at least one call in `Hediff`; production needs data-flow
  awareness.
- **Fallback**: decompiled C# plus Roslyn remains an option if IL analysis proves insufficient for
  a construct, but it reintroduces the .NET dependency and is not the default.

The schema is **data**, not code. It is committed as JSON, diffable between versions, and used by
codegen and by the runtime validator. It is not the editor's API.

## 2. Generated Go model

The generator emits one package per game version (e.g. `internal/schema/v1_7`), deterministically.

### Types

- A class **without** serializable subclasses becomes a plain struct with plain fields
  (`int`, `float32`, `bool`, `string`, enums, pointers for nullables, slices/maps).
- A class **with** serializable subclasses becomes an interface plus a base struct.
  Concrete subclasses embed the parent base by pointer, so fields are promoted.

~~~go
// C#: class Hediff : IExposable  (concrete, 52 subclasses)
type Hediff interface {
    hediff()
    Base() *HediffBase
}

type HediffBase struct {
    LoadID   int
    Severity float32
    Def      string
    Part     *BodyPartRecord
}
func (*HediffBase) hediff() {}
func (h *HediffBase) Base() *HediffBase { return h }

// C#: class Hediff_Injury : Hediff
type Hediff_Injury struct {
    *HediffBase
    InfectionChanceFactor float32
    IsPermanent           bool
    PainCategory          PainCategory
}
~~~

Measured universe (vanilla 1.7): 1,949 serializable types, 1,822 concrete, 127 abstract,
205 base classes need an interface, max depth 7. Polymorphism is concentrated:
`JobDriver` (303 types), `QuestPart` (247), `Thing` (219), `ThingWithComps` (167),
`Building` (100), `LordJob` (72), `Hediff` (52).

### Registry

A generated `map[string]func() any` mapping the C# class name to a constructor, covering
**every concrete serializable type**, not only those that declare `ExposeData`. A subclass that
does not override `ExposeData` still serializes with inherited fields and appears in saves under
its own `Class`. Missing this closure is why sample-based generation could never be complete.

### Field order

The descriptor stores the **resolved field order for each concrete class**, produced by walking the
hierarchy and placing the parent's fields where `base.ExposeData()` is called (usually first).
This matters when inserting nodes; existing nodes are never re-ordered.

### Naming

- Go name = C# simple name. Measured: **zero simple-name collisions** among 1,822 concrete
  serializable types in vanilla.
- Collisions (mods, nested types, generic instantiations) are resolved deterministically with the
  shortest unique namespace suffix, recorded in a `names.lock` artifact. Never random.
- Generated helpers (`XBase`, `XDefault`, `Base()`, `Class`, `Raw`) have reserved names;
  a game type never gets renamed to avoid a helper.

## 3. Document

A lossless representation of the save:

- element nodes with ordered attributes (`Class`, `IsNull`, …), text, children, and the
  empty-vs-self-closing distinction;
- comments, processing instructions and document-level trivia;
- **the original byte span of every node**.

Preserving spans is the key trick: an untouched node is emitted from its original bytes, so
whitespace, attribute quoting, indentation, comments and the BOM cannot drift. Only nodes that
the commit actually modifies are re-rendered (in RimWorld style: tabs, one element per line).
This makes "byte-identical when unedited" a structural property rather than a formatting gamble.

The document is also where unknown data lives. It needs no placeholders, no `any`, no lossy
conversion: it is simply never decoded.

## 4. Binding and commit

### Decode

Binding walks the document against a descriptor and produces typed values plus per-field
provenance:

- the node the value came from;
- the raw text/attributes at decode time;
- a status: `Bound`, `Default` (absent → default value), `Unbound` (present but not understood).

Binding is **positional with label verification**, not label lookup. This handles duplicate labels
(C# field hiding with `new`), unknown nodes inserted by mods, and ordering drift.

`Class` dispatch uses the registry. Unknown class → instantiate the declared (base) type, decode
what is known, leave the rest in the tree, mark the value `Partial`.

### Commit

For every bound field, compare the (re-encoded) new value with the raw value captured at decode:

- equal → do nothing;
- different → write the field, applying Scribe rules:
  - default value and not `forceSave` → **remove** the node;
  - deep null → `<x IsNull="True" />`; reference null → `<x>null</x>`;
  - enum → member name; bool → `True`/`False`; `Vector3` → `(x, y, z)`;
  - list item insert/delete → insert/remove `<li>` in the right position;
  - new object → encode in descriptor order, defaults omitted;
  - `Class` attribute → the concrete Go type's C# name, only when it differs from the declared type.
- `Unbound` fields are never written. A value that cannot be re-encoded aborts the commit;
  no partial save is produced.

### External surface

~~~go
doc, err := engine.Open(path)        // parse + select schema by meta/gameVersion
colony := doc.Colony()               // typed root, decoded lazily or eagerly
pawn := colony.Pawn(3)
for _, h := range pawn.HealthTracker.Hediffs {
    if h.Base().Severity > 3 { h.Base().Severity = 3 }
}
err = doc.Commit()                   // diff-apply into the document
err = doc.Write(path)                // atomic write
~~~

Escape hatch for data the schema does not cover yet: `doc.Node(path)` returns the document node.
That is an exception for the engine's own tooling, not the editor's primary API.

## Failure model

- No panics on save data. Malformed or unknown input produces errors and `Unbound` fields.
- A missing schema for the save's version is an error at open, not a best-effort guess.
- A save that fails the safety check (unedited bytes differ) is a bug and blocks the release.

## Versioning and mods

- One descriptor set + Go package per game version. Selection uses `meta/gameVersion`.
- Mods extend the schema: extract their assemblies into a separate descriptor set
  (`schema/mods/<modid>`) consumed by the same binder. Vanilla descriptors never change because
  of a mod.
- A save's `meta/modIds` is used to report which classes came from mods that are not in the
  schema — the "unresolved" report.

## Testing: two properties, two tests

1. **Safety** (must always pass): load an unedited save, commit nothing, write. Output must be
   byte-identical. This is guaranteed by the span design and is cheap to test on every corpus file.
2. **Fidelity** (measures the schema): force a full re-encode from typed values and compare
   semantically with the original. Failures are the unresolved list — the actual backlog of the
   extractor. A byte comparison is too strict here; structural equality is the right measure.

Corpus: real saves (vanilla and modded), the synthetic 1.7 sample, and fuzz-generated malformed XML.

## Open questions

- Default values and `forceSave` are inferred from call arguments today; ground-truth them against
  real saves (absent vs present fields) and the decompiled calls.
- Conditional serialization guards (`if (Scribe.mode == …)`) are only partially recoverable;
  treat as "may be absent" and never write a guarded field whose guard cannot be evaluated.
- Whether the extractor lives in this repository (`cmd/rwextract`) or as a separate project.
  The descriptor format is the seam; keep it stable either way.

# Recommended tree layout

## Repository

~~~
rimworld-editor/
├── cmd/
│   ├── rwe/                     # editor binary (CLI, cobra)
│   ├── rwextract/               # assemblies -> descriptor JSON (Go)
│   └── rwgen/                   # descriptor JSON -> Go package (codegen)
├── internal/
│   ├── document/                # lossless save document
│   │   ├── node.go              # element/attribute/text model + source spans
│   │   ├── parse.go             # streaming parse, preserve trivia and spans
│   │   ├── write.go             # span-based writer + canonical rendering for edited nodes
│   │   └── node_test.go
│   ├── schema/
│   │   ├── descriptor.go        # schema model (types, fields, kinds, defaults)
│   │   ├── registry.go          # Class -> constructor interface
│   │   ├── selector.go          # meta/gameVersion -> descriptor set
│   │   └── v1_7/                # GENERATED: structs, interfaces, registry
│   ├── binding/                 # document -> typed values + provenance
│   ├── commit/                  # diff -> document mutations
│   ├── rimworld/                # install/save discovery, mods config, versions
│   ├── editor/                  # semantic operations (pawn, health, faction, world)
│   ├── extract/                 # PE/metadata/IL analysis + Scribe rules
│   └── cli/                     # command wiring, output, dry-run/backup
├── schema/
│   ├── vanilla-1.7.json         # COMMITTED descriptor set (source of truth)
│   └── mods/<modid>.json        # later
├── testdata/
│   ├── saves/                   # small fixtures; large saves referenced by env var
│   └── golden/                  # expected outputs
├── pkg/
│   └── logging/                 # keep
├── docs/
└── Makefile
~~~

### Why this shape

- **One package per generation unit, not per C# namespace.** Mirroring `Verse` / `RimWorld` into
  Go packages creates import cycles, because the namespaces reference each other
  (`Verse.Pawn` ↔ `RimWorld.Map`). Go forbids cycles; the compiler would reject it.
  One package per game version (later: per mod) is the correct granularity.
- **`internal/schema/v1_7` is generated, isolated and replaceable.** `generated/` at the module
  root was public API by accident; generating into `internal/` avoids that commitment.
- **`schema/*.json` is committed.** It is the reviewable, diffable source of truth for codegen and
  the runtime validator. The Go package is derived from it.
- **`internal/extract` (with `cmd/rwextract`) is a build-time Go tool.** It reads assemblies
  directly, so the project keeps one toolchain. It can move to its own repository without touching
  the editor, as long as the descriptor format stays stable.
- **`internal/editor` contains semantics only.** Anything RimWorld-specific about *meaning*
  (what a hediff is, what a skill is) lives here; anything about *serialization* lives in the
  engine packages.
- **Large saves are not committed.** Fixtures are small and synthetic; the big corpus is
  referenced through a path or environment variable.

## Migration map

| Current | Disposition |
|---|---|
| `internal/xml/domain` | Replace with `internal/document` (keep the linked-node idea, add spans, ordering, trivia) |
| `internal/xml/decoder`, `binder`, `encoder/reflection` | Delete; replaced by `binding` + `commit` |
| `internal/xml/query`, `collection`, `scalar`, `multiple`, `algorithm`, `iterator` | Delete; no longer needed outside the document |
| `internal/codegen` | Delete the inference engine (`generate`, `struct`, `array`, `custom_type`, `mismatch*`, `duplicate`); keep `writer/` as a starting point for `rwgen` |
| `generated/` (322 files, 1.4 MB) | Delete; replaced by `internal/schema/v1_7` |
| `cmd/app`, `cmd/cycle`, `cmd/gen_go`, `cmd/gen_xml` | Replace with `cmd/rwe` and `cmd/rwgen` |
| `internal/application` | Split into `internal/cli` (commands) and `internal/editor` (semantics) |
| `internal/rimworld/discovery` | Keep, move to `internal/rimworld` |
| `internal/rimworld/gamedata` | Delete (it regenerated Go at runtime from defs) |
| `pkg/logging`, `pkg/runtimepath` | Keep; fold `runtimepath` into `internal/rimworld` if it stays small |
| `config/` | Keep minimal; add corpus path and backup policy |
| `vendor/` | Delete or regenerate; it is untracked and currently breaks `make check` |
| `docs/project-revival.md`, `docs/GENERATED_CORE_NOTES.md` | Removed; superseded by this directory |

## Documentation tree

~~~
docs/
├── README.md                    # index, invariants, status
├── vision.md                    # what and why, history, principles
├── architecture.md              # four artifacts, Go mapping, binding, commit, testing
├── save-format.md               # Scribe encodings, nulls, defaults, polymorphism
├── layout.md                    # this file
├── requirements-engine.md       # engine musts and acceptance criteria
├── requirements-editor.md       # editor musts and invariants
├── decisions.md                 # decisions with context and consequences
├── roadmap.md                   # phases, first slice, risks
└── measurements.md              # evidence appendix
~~~

# Roadmap

Each phase has a gate. Do not start the next phase before the gate passes.
The order is chosen so that the riskiest assumption is tested first with the least code.

## Phase 0 — Clean slate (1–2 days)

**Deliverables**

- Remove `vendor/` or regenerate it; `make check` must pass again.
- Decide the fate of the existing tests: fix the failing generator tests or delete them together
  with the code they test. Do not leave CI disabled.
- Add the corpus: one small vanilla save, the 55 MB modded save referenced by path, the synthetic
  1.7 sample.
- Move the documentation (this directory) and retire the old docs.
- Pin and vendor the Go metadata library (`go-winmd`); add a test asserting the known counts
  (16,225 TypeDefs, 1,225 `ExposeData` declarations) against the installed assembly.
- Create the new directory skeleton from [layout.md](layout.md) without deleting the old packages
  yet.

**Gate:** a clean branch where build, tests and docs agree with reality.

## Phase 1 — Document and span writer (3–5 days)

**Deliverables**

- `internal/document`: parser that preserves order, attributes, text, comments, PIs, BOM and byte
  spans; writer that copies untouched spans and re-renders edited nodes.
- A test that parses every corpus save and writes it back byte-identically.
- Fuzz test: malformed XML never panics.

**Gate (safety):** 100% byte-identical round trip on the corpus. This is the project's first real
guarantee.

## Phase 2 — Vertical slice (5–7 days)

**Deliverables**

- Descriptor format v0 and a minimal Go extractor (`cmd/rwextract`) for four classes:
  `Hediff`, `Hediff_Injury`, `Pawn_HealthTracker`, `HediffSet`.
- Codegen for those types into `internal/schema/v1_7` (structs, interface, registry).
- Binder: decode a real pawn's health tree; per-field provenance and status.
- Commit: change one `severity`; output must differ in exactly one node.
- A CLI command that prints a pawn's hediffs and applies one severity change.

**Gate:** load the 55 MB save, change one hediff severity, write, and diff the output: one changed
node, byte-identical everywhere else. The save must still load in RimWorld (manual check).

This phase validates every architectural claim at once: extraction, typed model, document,
binding, diff commit, safety.

## Phase 3 — Vanilla schema (2–3 weeks)

**Deliverables**

- Full extractor: all 1,225 `ExposeData` declarations, plus the closure of 1,822 concrete
  serializable types in the registry.
- Encoding rules: defaults and forceSave, the three null forms, enums, Vector3, references,
  collections, maps, `EnterNode` blocks.
- Registry-based dispatch, including unknown-class fallback.
- Fidelity report: full re-encode compared structurally against every corpus save; failures listed
  by class and field.
- Descriptor diffs between extractor runs are reviewable.

**Gate (fidelity):** zero unexplained nodes on a vanilla save; a short, explicit unresolved list
for the modded save.

## Phase 4 — Editor semantics (2–3 weeks)

**Deliverables**

- CLI commands for the domains listed in [requirements-editor.md](requirements-editor.md).
- Dry-run diff preview, backups, atomic writes.
- Diagnostics command: unbound classes and fields per save.
- End-to-end acceptance: list pawns, edit hediffs, skills and faction goodwill, preview, write,
  verify safety and fidelity.

**Gate:** a complete edit session on a real modded save, with the safety check passing on the
result.

## Phase 5 — Mods (open-ended)

**Deliverables**

- Extract descriptors for the enabled mod set (2,561 DLLs in 870 mods on the development machine).
- Per-mod descriptor sets and generated packages, composed at load from `meta/modIds`.
- Collision handling across mods (namespaced naming, `names.lock` diffs).
- Reporting for classes from mods that are installed but not extracted.

**Gate:** the modded save's unresolved list is empty or explainable, and edits to modded content
are either typed or explicitly refused.

## What we deliberately postpone

- GUI/TUI.
- Editing unknown/mod classes without a descriptor.
- Batch processing, scripting beyond a single save.
- Migration of saves between game versions.
- Game-def (XML) editing.

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Extraction misses dynamic labels or conditionals | wrong schema, unbound fields | per-field reporting, positional binding, IL flow analysis validated against the C# oracle (D11) |
| Wrong encoding rule writes invalid XML | save fails to load | fidelity corpus + load test in game before release |
| Scope creep into mods | vanilla never ships | D14: mods are a schema extension, not a prerequisite |
| Memory/time on 55 MB | unusable tool | spans instead of re-rendering, lazy binding, measured budget (N2) |
| Descriptor/generated-code drift | stale types | codegen is deterministic and committed; regenerate in CI |
| Motivation loss (the original failure mode) | project abandoned again | vertical slice ships in week two; each phase has a usable artifact |

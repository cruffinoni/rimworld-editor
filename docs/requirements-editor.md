# Editor requirements

The editor turns bound, typed data into commands a human can use. It owns game *meaning*; it never
owns serialization.

## Functional requirements

**ED1 — Typed operations over bound data.** Editing code uses generated types and fields, not
paths, not maps, not type assertions on `any`.

~~~go
pawn := colony.PawnByID(3)
for _, h := range pawn.HealthTracker.Hediffs {
    if injury, ok := h.(*schema.Hediff_Injury); ok && injury.Severity > 3 {
        injury.Severity = 3
    }
}
~~~

**ED2 — Semantic domains, at least:** pawns (identity, story, age, needs), health (hediffs,
injuries, body parts), skills and passions, relations and social, factions (name, goodwill,
relations, leader), world (colonies, settlements, caravans), map entities (things, buildings,
zones, areas).

**ED3 — Explicit unknown handling.** Objects whose class is not in the schema are listed with
their base fields, marked as partial, and are *read-only* for the fields the schema does not know.
They are never hidden and never silently dropped.

**ED4 — Change preview.** Before writing, show a diff of the nodes that will change, computed from
the same commit pass that will be applied. Dry-run by default.

**ED5 — Backup and atomic write.** Timestamped backup of the original; write to a temp file and
rename. A failed commit leaves the original untouched.

**ED6 — Version and mod awareness.** Report the save's `gameVersion` and the mods in `meta/modIds`;
warn when the schema version does not match, and refuse to write if it does not.

**ED7 — Diagnostics.** Commands to list unbound classes/fields, unresolved defs, and the schema
version in use. This is how the user decides what to extract next.

**ED8 — CLI first.** A `cobra` command tree with subcommands per domain, non-interactive flags for
scripting, and a readable result summary. A TUI or GUI is optional later.

## Invariants

1. The editor never opens the save file directly; it only receives bound data and a commit handle.
2. No operation may write a field it did not explicitly change.
3. No operation may proceed if the save fails the safety check.
4. Any semantic operation that cannot be expressed on the bound model must fail loudly, not
   approximate.

## Non-goals

- Editing arbitrary XML by hand.
- Implementing game simulation (needs, jobs, AI).
- Mod management (load order, conflicts).
- Multi-save batch processing before the single-save path is trusted.

## Acceptance for the first usable milestone

- List pawns of a save, with name, faction, age and health summary.
- Set a hediff's severity and remove a hediff; change a skill level; change faction goodwill.
- Preview the exact XML changes; apply them; verify the safety and fidelity gates.
- Everything else in the save is byte-identical.

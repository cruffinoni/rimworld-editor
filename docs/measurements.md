# Measurements and evidence

Everything below was measured on the development machine during the design discussion.
Commands are listed so the numbers can be reproduced.

## Environment

| Item | Value |
|---|---|
| RimWorld | `1.7.5021 rev1365` (`Version.txt`) |
| Game install | `/mnt/d/Program Files (x86)/Steam/steamapps/common/RimWorld` |
| Workshop content | ~870 items, 11 GB, 2,561 DLLs |
| Go | 1.27.2 |
| .NET SDK | 8.0.134 |

## The assembly (vanilla 1.7)

Measured with `System.Reflection.Metadata` over `Assembly-CSharp.dll`.

| Metric | Count |
|---|---|
| Types | 16,225 |
| Types declaring `ExposeData` | 1,225 |
| Serializable types (chain reaches an `ExposeData` declaration) | 1,949 |
| — concrete (can appear in a save) | 1,822 |
| — abstract | 127 |
| Base classes with serializable subclasses (need an interface) | 205 |
| Max inheritance depth | 7 |
| Simple-name collisions among concrete serializable types | **0** |

Largest families:

| Base | Types in family |
|---|---|
| `Verse.AI.JobDriver` | 303 |
| `RimWorld.QuestPart` | 247 |
| `Verse.Thing` | 219 |
| `Verse.ThingWithComps` | 167 |
| `Verse.Building` | 100 |
| `Verse.AI.Group.LordJob` | 72 |
| `Verse.Hediff` | 52 |

## IL extraction prototype

A ~150-line C# program using `System.Reflection.Metadata`, decoding IL linearly and collecting
`ldstr` labels preceding calls to types whose name starts with `Scribe`.

| Metric | Value |
|---|---|
| Runtime | ~2.6 s |
| `ExposeData` methods | 1,225 |
| With at least one detected Scribe call | 1,175 |
| Scribe call sites | 4,303 |
| Labels extracted | 4,299 |
| Distinct labels | 2,519 |
| Call sites with a non-literal label | 609 (14%) |
| `ExposeData` methods with no detected call | 50 |

By Scribe helper:

| Helper | Calls |
|---|---|
| `Scribe_Values.Look` | 2,528 |
| `Scribe_Collections.Look` | 540 |
| `Scribe_References.Look` | 520 |
| `Scribe_Defs.Look` | 383 |
| `Scribe_Deep.Look` | 289 |
| `Scribe_TargetInfo.Look` | 32 |
| `Scribe_BodyParts.Look` | 5 |
| `Scribe.Universal.Look` | 2 |
| `Scribe.EnterNode` / `ExitNode` | 2 / 2 |

Known limitations of the prototype: linear scan without control-flow analysis; it missed the
`abilities` collection in `Hediff` and cannot associate labels computed at runtime. It proves the
volume and cost, not the production quality.

Sample output for the four target classes:

- `Pawn_HealthTracker`: 10 labels (`healthState`, `forceDowned`, `beCarriedByCaravanIfSick`,
  `hediffSet`, `surgeryBills`, `immunity`, …)
- `Faction`: 26 labels
- `Pawn`: 70 labels (mostly `Scribe_Deep.Look` into trackers)
- `Map`: 15 labels plus an `EnterNode`/`ExitNode` block for `things`

## A real save

`/home/dayrion/dev/rimworld-factions/Res Publica Virtutis-debug.rws` (1.7.5005 rev1082).

| Metric | Value |
|---|---|
| Size | 55,114,313 bytes |
| `<modIds>` entries | 819 |
| Distinct `Class` values | 781 |
| Distinct element names | 3,007 |
| `<li>` lines | ~398,519 |
| `<li Class="…">` | 15,100 |
| `IsNull="True"` | 143,215 |
| Reference `null` text | 34,414 |
| `<li>null</li>` | 79 |
| `<keys>` blocks (maps) | 548 |
| Element names matching extractable vanilla labels | 931 of 3,007 |

Shape variance (the reason sample inference fails):

| Tag | Text occurrences | Nested occurrences |
|---|---|---|
| `id` | 52,043 total, 51,492 non-numeric | 551 numeric |
| `immunity` | 5 floats | 572 objects |
| `thing` | 10 def references | 68 objects |
| `map` | 48,366 references | 1 object |
| `li` | 365,550 scalars | 30,732 objects |

Default-omission evidence:

| Field | Occurrences | Note |
|---|---|---|
| `stackCount` | 3,118 | never for a stack of 1 |
| `debugRotLocked` | 0 | default `false` |
| `recordedTale` | 0 | default `false` |
| `visible` | 860 | forced even though default is `true` |
| `severity` | many | float32 artifacts like `0.00100000005` |

## The old implementation

| Metric | Value |
|---|---|
| `generated/` | 322 files, 1.4 MB, ~23,700 lines |
| Boilerplate stub methods | ~62% of generated lines |
| Fields typed `string` | 729 |
| Fields typed `*domain.Element` | 3 |
| Frozen array sizes from samples | `[23]`, `[62]`, `[31]`, `[16]`, `[15]` |
| Test files | 6 (one is an empty function) |
| Failing codegen subtests | 13 of 21 |
| CI | tests disabled in `c731fc7` |

Reproduced failure: running `gen_xml` on the real save panics before finishing the bind:

~~~
panic: lazyCheck: type mismatch: expected int64, got string (data: 214560,0)
  internal/xml/domain/data.go:73  (*Data).lazyCheck
  internal/xml/binder/xml.go:56   attributeDataToField
~~~

This is the clearest evidence that sample-derived types do not survive real data: the model is
1.4-era, the save is 1.7, and the failure mode is a panic rather than a reported unbound field.

## How the numbers were obtained

- Assembly metadata and IL: a C# console app using `System.Reflection.Metadata` and
  `System.Reflection.PortableExecutable`, run against `Assembly-CSharp.dll`.
- Save statistics: `grep`/`awk` and a small Python script over the `.rws` file.
- Old implementation: file counts, line counts, pattern counts in `generated/` and `internal/`.
- Runtime failure: building `cmd/gen_xml` with `GOFLAGS=-mod=mod` and running it against the save.

## Go extractor prototype

The extractor does not need .NET. Using `github.com/deploymenttheory/go-winmd` v1.0.0 (MIT,
standard library only) and `debug/pe`, a Go program opened `Assembly-CSharp.dll` directly:

| Metric | Value |
|---|---|
| Metadata version | v4.0.30319 |
| TypeDefs | 16,225 |
| Methods | 91,635 |
| Fields | 63,967 |
| TypeRefs | 643 |
| Types declaring `ExposeData` | 1,225 |
| Simple-name collisions across all 16,225 types | 448 groups (5,423 types) |
| Simple-name collisions among the 1,822 serializable types | 0 |

The TypeDef and `ExposeData` counts match the C# reader exactly. The all-types collision figure is
also the reason only serializable types are generated: collisions exist in the full type set, but
not in the set we emit.

What the library does not provide, and `internal/extract` must implement: method bodies (the
`MethodDef` row carries an RVA; `debug/pe` maps it to a file offset) and the `#US` user-string
heap that resolves `ldstr` labels. Both are small, bounded pieces.

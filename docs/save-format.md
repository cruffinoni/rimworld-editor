# The RimWorld save format (Scribe)

Everything below was verified against RimWorld `1.7.5021 rev1365` and a real `1.7.5005 rev1082`
save unless marked *(inferred)*. See [measurements.md](measurements.md) for the raw numbers.

## Shape

~~~xml
<?xml version="1.0" encoding="utf-8"?>
<savegame>
    <meta>
        <gameVersion>1.7.5005 rev1082</gameVersion>
        <modIds><li>garethp.modlistconfigurator</li>…</modIds>
        <modSteamIds>…</modSteamIds>
        <modNames>…</modNames>
    </meta>
    <game>
        <maps><li>…</li></maps>
        <world><li>…</li></world>
    </game>
</savegame>
~~~

RimWorld serializes through `Scribe` from `ExposeData()` methods. Each call writes an XML element
whose **name is the label argument**; values are either text or nested elements. There is no type
information in the file beyond the `Class` attribute used for polymorphism.

## Value encodings

| C# kind | XML | Example from a real save |
|---|---|---|
| `int` | decimal text | `<loadID>192</loadID>` |
| `float` | invariant text, float32 artifacts possible | `<severity>4</severity>`, `<severity>0.00100000005</severity>` |
| `bool` | `True` / `False` | `<beenRevealed>True</beenRevealed>` |
| `enum` | member name | `<painCategory>MediumPain</painCategory>` |
| `string` | text | `<combatLogText>…</combatLogText>` |
| `Vector3` | `(x, y, z)` | `<pos>(129, 0, 117)</pos>` |
| Def reference | def name | `<def>Scratch</def>`, `<stuff>BlocksSlate</stuff>` |
| object reference | id or `null` | `<combatLogEntry>null</combatLogEntry>` |
| deep object | nested elements | `<part><body>Human</body><index>0</index></part>` |
| collection | `<li>` items | `<hediffs><li>…</li></hediffs>` |
| map | `<keys>` + `<values>` | 548 `<keys>` blocks in one save |

## Nulls: three different spellings

This is one of the details only the call site can disambiguate:

- **Deep object null**: `<abilities IsNull="True" />` — 143,215 occurrences in one save.
- **Reference null**: `<combatLogEntry>null</combatLogEntry>` — 34,414 occurrences.
- **Null item in a collection**: `<li>null</li>` — 79 occurrences.

Writing the wrong one produces XML RimWorld will not load correctly.

## Defaults are omitted

RimWorld skips a value when it equals its default and `forceSave` is false *(inferred rule;
strongly supported by observation)*. Consequences:

- `<stackCount>` appears 3,118 times, but never for a stack of 1;
- `<debugRotLocked>` and `<recordedTale>` appear 0 times (default `false`);
- `Hediff.visible` *is* written when forced, even though `true` is the default.

The engine therefore needs, per field, the **default value** and the **forceSave flag**. Writing
`0` where the default is `0` is wrong; the node must be removed. Writing a forced field is
mandatory even when it equals its default.

## Ordering and inheritance

- Fields appear in C# declaration order, base class first, subclass fields after.
- `base.ExposeData()` is called explicitly by C#. Almost always first; the extractor must record
  the position (and whether it is conditional).
- A subclass appears as `<li Class="Hediff_Injury">` **only when its runtime type differs from the
  field's declared type**. No `Class` attribute means "exactly the declared type".

## Polymorphism

Declared `Hediff`, actual `Hediff_Injury`:

~~~xml
<li Class="Hediff_Injury">
    <loadID>192</loadID>
    <severity>4</severity>
    <def>Scratch</def>
    <part><body>Human</body><index>0</index></part>
    <infectionChanceFactor>1</infectionChanceFactor>
    <isPermanent>True</isPermanent>
    <painCategory>MediumPain</painCategory>
</li>
~~~

Mods add classes the schema may not know:

~~~xml
<li Class="VanillaPsycastsExpanded.Hediff_PsycastAbilities">
    <loadID>137</loadID>
    <severity>1</severity>
    <def>VPE_PsycastAbilityImplant</def>
    …
    <level>13</level>
    <experience>29.0811195</experience>
</li>
~~~

The base fields decode; `level` and `experience` do not. They stay in the document, untouched.

## The same tag means different things

A tag is not a type. Measured in a single save:

| tag | occurrences as text | occurrences as nested object | explanation |
|---|---|---|---|
| `id` | 51,492 | 551 numeric | string id vs integer id in different classes |
| `immunity` | 5 floats | 572 objects | scalar field vs `Immunity` handler |
| `thing` | 10 def references | 68 objects | `Scribe_Defs.Look` vs `Scribe_Deep.Look` |
| `map` | 48,366 references | 1 object | map reference by id vs map object |
| `li` | 365,550 | 30,732 | scalar list items vs object list items |

This is why per-path or per-tag type inference cannot work, and why the descriptor is keyed by
`(class, field)` and the binder resolves within the class it is currently decoding.

## Collections

- Lists are always `<li>` items, including lists of one element and fixed-size arrays.
  There is no count on the element; an empty list is `<x />` or `<x></x>`.
- `Scribe_Collections.Look` with `LookMode.Reference` writes ids (or `null`), with `LookMode.Deep`
  writes objects, with `LookMode.Value` writes scalars.
- Maps are `<keys>…<values>…` with parallel `<li>` lists.
- `Scribe.EnterNode` / `Scribe.ExitNode` (for example the map `things` block) wrap a block of
  children without introducing a typed value; the schema must represent those blocks as nodes,
  not fields.

## Version metadata

`<meta><gameVersion>` is the only version marker. `<meta><modIds>` lists mod identifiers.
Neither says which classes are present in the save; that is only discoverable by walking it.

## Consequences for the engine

- The schema must carry: Scribe kind, declared type, generic arguments, default, forceSave,
  dispatch mode, ordered field list, and (where known) guards.
- The binder must be positional and label-verifying, not label-looking-up.
- The commit must follow the omission and null rules, or a save will load with wrong values.
- Anything not covered must remain in the document and be reported, never guessed.

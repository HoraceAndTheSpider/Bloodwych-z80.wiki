# ZX Spectrum - Level Data and Tower Structure

## Plain-language overview

The **Level Data TZX** contains the authored state of the dungeons: player starts, floor geometry, map cells, monsters, objects, events and special locations. Each tower/segment is stored as one fixed-size loaded payload.

This page describes the supplied ZX format only. Whether CPC/C64 use the same payload is a high-value comparison question, not yet a settled fact.

## Tower payload — PROVEN

Each tower payload is:

```text
$08CB bytes
```

The supplied tower flags/names are:

```text
d  Keeps
e  Serpents
f  Serpent2
g  Moons
h  Moon2
i  Dragons
j  Dragon2
k  Archaus
l  Chaos2
m  Zendiks
```

The Spectrum block also contains a flag byte and parity byte in the TZX container. Offsets on this page refer to the `$08CB` loaded payload and exclude those wrapper bytes.

## Complete top-level payload layout

| Loaded offset | Size | Meaning | Confidence |
|---|---:|---|---|
| `$000-$005` | 6 | P1/P2 starting X/Y/floor | PROVEN |
| `$006-$015` | 16 | eight independent crystal/gem special-location records | PROVEN structure |
| `$016-$01D` | 8 | two teleport endpoint pairs | PROVEN |
| `$01E` | 1 | progression requirement on normal segments; Zendik exceptional | STRONG/PROVEN use |
| `$01F` | 1 | segment/tower number | PROVEN |
| `$020-$021` | 2 | runtime/scratch state; preserve raw | OPEN semantics |
| `$022-$03F` | 30 | five × 6-byte floor descriptors | PROVEN |
| `$040-$44B` | `$40C` | packed map workspace | PROVEN |
| `$44C-$473` | 40 | 10 × 4 monster-team index table | PROVEN |
| `$474` | 1 | authored monster count/state | PROVEN |
| `$475-$714` | `$2A0` | 42 × 16-byte monster allocation | PROVEN |
| `$715-$716` | 2 | object-arena used length, little-endian | PROVEN |
| `$717-$816` | 256 | packed object arena | PROVEN |
| `$817-$8CA` | 180 | 45 × 4 Event/action area | PROVEN |

### Zendik exception

Zendik uses Event slots 0-35 normally. Slots 36-44 are reused for protected ending-message storage rather than spare Event capacity. An editor must not treat those records as free.

## Runtime relocation — PROVEN

The first six loaded bytes are handled separately. For payload offsets `$006+`:

```text
runtime address = $9DBD + loaded offset
```

Useful anchors include:

```text
$006 -> $9DC3 special crystal/gem location records
$016 -> $9DD3 teleport endpoint pairs
$022 -> $9DDF floor descriptors
$040 -> $9DFD map workspace
$474 -> $A231 monster count/state
$475 -> $A232 monster records
$715 -> $A4D2 object used length
$717 -> $A4D4 object arena
$817 -> $A5D4 Event table
$8A7 -> $A664 Zendik ending text / Event slot 36
```

## Floor descriptors — PROVEN

Five floor descriptors are stored at `$022-$03F`, six bytes each:

```text
+$00      width
+$01      height
+$02-$03  map-workspace offset, big-endian
+$04      Y alignment
+$05      X alignment
```

The active floor bitmap is `width × height` bytes starting at `map workspace + offset`.

### Important correction: Y then X

Earlier work temporarily interpreted `+$04/+05` as X/Y. Cross-floor alignment proves the correct order is **Y then X**.

Serpents provides a clear regression case:

```text
Floor 0: 10 × 6, +4/+5 = 15,0
$29 ladders at local (1,5) and (7,5)

Floor 1: 21 × 21, +4/+5 = 0,0
$31 ladders at local (1,20) and (7,20)
```

Using `Y=15, X=0` places the Floor-0 ladders at world `(1,20)` and `(7,20)`, exactly over the Floor-1 counterparts.

A second correlation uses `$19` ceiling holes and `$21` floor pits across the next floor boundary and produces the same result.

## Local map coordinates versus world alignment

The alignment offsets are for comparing floors in a common tower coordinate system. They **do not change the floor-local map coordinates stored in Events, objects or other packed resources**.

In plain language: a cell can be local `(1,5)` on one floor but line up over local `(1,20)` on another floor because the floors have different Y offsets.

## Map workspace

The map workspace is fixed at `$040-$44B`, but each active floor uses only its descriptor-defined area. Floor maps are packed into this workspace by offset.

The current editor uses a world-aligned presentation for layout checking while preserving the actual local `width × height` editable grid.

## Preservation requirements

A safe Level editor must:

- preserve unused map-workspace bytes;
- preserve the object-arena tail after the current used length;
- preserve unknown monster/runtime fields;
- protect Zendik ending-message bytes;
- maintain object-presence and actor-occupancy map bits when moving semantic records;
- recalculate only the Spectrum parity associated with an actually changed data block;
- produce a byte-identical no-op export.

See [Map Cells and Features](ZX-Spectrum-Map-Cells-and-Features), [Objects](ZX-Spectrum-Objects), [Monsters and Teams](ZX-Spectrum-Monsters-and-Teams) and [Events and Special Locations](ZX-Spectrum-Events-and-Special-Locations) for the internal structures.

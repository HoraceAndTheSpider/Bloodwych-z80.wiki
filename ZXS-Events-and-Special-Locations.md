# ZX Spectrum - Events and Special Locations

## Plain-language overview

Several visible dungeon features are only half the story. A floor pad, switch or reserved source cell may be present in the map byte, while a separate **Event record** says what happens when it is triggered. Crystal/socket identity and teleport endpoint data are also stored in their own Level resources.

The important modelling rule is therefore: **do not merge separate authored resources simply because they point at the same map location.**

# Events

## Event allocation — PROVEN

```text
Level offsets  $817-$8CA
runtime base   $A5D4
count          45 records
record size    4 bytes
```

ZX uses one source-location-keyed Event table for switches, pads/triggers and other map actions.

## Record format — PROVEN

```text
byte 0 bits 0-2   source map-offset bits 8-10
byte 0 bits 3-7   action selector
byte 1            source map-offset bits 0-7
byte 2 bits 0-4   target X
byte 2 bits 5-7   target floor
byte 3            target Y
```

Decode:

```text
source_offset = ((byte0 & $07) << 8) | byte1
action        = (byte0 & $F8) >> 2
target_floor  = byte2 >> 5
target_x      = byte2 & $1F
target_y      = byte3
```

The source is explicit. Sequential “switch number 1, 2, 3...” ordering is not part of the ZX format.

## Mechanically decoded actions

These labels describe the established byte effect. They should not be replaced by an Amiga narrative name unless ZX behaviour independently proves the same meaning.

| Action | Current mechanical effect |
|---:|---|
| `$00` | Remove stone wall |
| `$02` | Clear target bit 4 |
| `$04` | Set target bit 4 |
| `$06` | Toggle target bit 4 |
| `$08` | Random spinner |
| `$0A` | Turn 180 degrees |
| `$0C` | Random ±90-degree spinner |
| `$0E` | Internal Vivify |
| `$10` | External/remains Vivify |
| `$12` | Toggle floor / stone wall |
| `$14` | Create stone wall |
| `$16` | Set target feature/orientation field to `$10` |
| `$18` | Teleport F/X/Y with flash |
| `$1A` | Teleport F/X/Y without flash |
| `$1C` | Advance target orientation/subfield by one `$08` step |
| `$1E` | Toggle target bit 5 |
| `$20` | Tower exit / progression centre-pad path |
| `$22` | Tower exit / progression side-pad path |
| `$24` | Move/shift stone wall to following map byte |
| `$26` | Toggle target feature/subfield state |
| `$28` | Game completion |
| `$2A` | Set target feature/orientation field to `$08` |

## Why map-cell labels are contextual

`$09` is a floor pad/trigger family, not universally a Vivify pad.

In the Keep:

```text
Event slot 16 -> Floor 2, X 8,  Y 1 -> source cell $09 -> action $22
Event slot 18 -> Floor 2, X 10, Y 1 -> source cell $09 -> action $22
```

Those positions are the two-player progression/tower-exit side pads. The correct editor model is therefore:

```text
raw map family = floor pad / trigger
linked Event   = specific gameplay action
```

## Event capacity

| Segment | Used | Free normal slots |
|---|---:|---:|
| Keeps | 22 | 23 |
| Serpents | 23 | 22 |
| Serpent2 | 37 | 8 |
| Moons | 11 | 34 |
| Moon2 | 32 | 13 |
| Dragons | 27 | 18 |
| Dragon2 | 22 | 23 |
| Archaus | 45 | 0 |
| Chaos2 | 28 | 17 |
| Zendiks | 36 | 0 normal slots |

Archaus is full. Zendik's final nine physical records are protected ending-message storage.

# Crystal / gem special locations

## Eight independent records — PROVEN structure

Loaded Level offsets `$006-$015` contain eight two-byte lookup records.

Packing:

```text
byte 0        map-workspace offset bits 0-7
byte 1 & $0F  map-workspace offset bits 8-11
byte 1 >> 4   variant field

map_offset = ((byte1 & $0F) << 8) | byte0
$0000      = unused
```

The runtime lookup starts at the relocated `$9DC3`, searches two bytes at a time for a matching map offset, then shifts the second byte right four and masks with `AND 7`. This proves that the runtime-significant variant is three bits; the stored top nibble bit should still be preserved on rewrite.

Current friendly variant map:

| Variant | Meaning | Confidence |
|---:|---|---|
| 0 | Serpent crystal | STRONG/PROVEN correlation |
| 1 | Chaos crystal | STRONG/PROVEN correlation |
| 2 | Dragon crystal | STRONG/PROVEN correlation |
| 3 | Moon crystal | STRONG/PROVEN correlation |
| 4 | Tan teleport gem | strong cross-platform correlation |
| 5 | Bluish teleport gem | strong correlation |
| 6 | reserved | OPEN meaning |
| 7 | reserved | OPEN meaning |

Every non-zero supplied record resolves to an active floor cell in the filled-socket wall family. The special-location record supplies identity/context; it does not replace the socket bitmap itself.

# Teleport endpoint pairs

Loaded offsets `$016-$01D` contain two four-byte endpoint-pair records:

```text
+0 endpoint A X
+1 endpoint A Y
+2 endpoint B X
+3 endpoint B Y
```

There is no floor byte in this Level-side record. The editor therefore keeps these pairs as a separate Layout/data resource rather than inventing a floor association.

## Integrity rule

A filled socket map byte, its special-location identity and a linked Event are separate structures. Moving one should not silently rewrite the others unless a future source-proven semantic operation explicitly requires that multi-resource change.

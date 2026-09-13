# ZX Spectrum - Monsters and Teams

## Plain-language overview

The Level payload reserves space for **42 monster/live-entity records** and separately stores up to **10 four-member team definitions**. A team leader carries the map position; additional members can inherit that location rather than each storing a normal X coordinate.

The same 16-byte allocation is also reused by some special/runtime-created entities, so not every non-empty record should automatically be labelled as an ordinary monster.

## Level allocation — PROVEN

```text
$44C-$473  10 teams × 4 monster indexes
$474       monster count/state
$475-$714  42 × 16-byte monster records
```

Unused monster slots are `$FF` filled. `$FF` in a team-member table entry means no member.

## 16-byte monster/live record

Current corrected structure:

| Offset | Meaning | Confidence |
|---:|---|---|
| `+$00` | X; `$FF` marks a secondary team member | PROVEN |
| `+$01` | Y | PROVEN |
| `+$02` | orientation / formation state | STRONG |
| `+$03` | floor | PROVEN |
| `+$04` | action-cycle / timing | STRONG |
| `+$05` | base level | PROVEN/STRONG |
| `+$06` | effective/current level | PROVEN/STRONG |
| `+$07-$08` | current HP, little-endian | PROVEN |
| `+$09` | action/status | STRONG |
| `+$0A` | appearance / graphics selector | **PROVEN correction** |
| `+$0B` | normal object dropped on death | **PROVEN correction** |
| `+$0C` | team relationship | PROVEN/STRONG |
| `+$0D` | special/live-entity class/lifecycle field | STRONG; friendly classes incomplete |
| `+$0E` | runtime visual/status/countdown field | STRONG; high-bit names incomplete |
| `+$0F` | runtime target/reference | STRONG |

Authored Level records normally have `+$0E = 0`. Low bits of `+$0E` include a three-bit runtime countdown.

## Team representation — PROVEN / STRONG

A positioned leader normally carries a team-row index in `+$0C`.

Secondary members use:

```text
X = $FF
+$0C normally = $FF
```

Their location context follows the leader. An independent positioned monster can also use `+$0C=$FF`, so that byte is not simply “team number” for every record.

A semantic team move must update as one transaction:

- leader X/Y/floor;
- secondary inherited context where required;
- team table membership;
- source and destination map occupancy flags.

## Formation permutations — PROVEN

The four four-member permutation rows at `$87B7` are:

```text
2 0 3 1
3 2 1 0
1 3 0 2
0 1 2 3
```

These participate in how team members occupy/view the mini-space arrangement.

## Appearance selector — PROVEN

`+$0A` is passed into the actor compositor.

Direct appearances `$01-$19` use a 25-byte body-selector table at `$86C4`. Appearances `$01-$10` align with the sixteen built-in champions. Encoded appearances `>= $1A` derive body and identity selectors algorithmically.

Depth reduces component count intentionally:

```text
near    5 selected components
middle  2 selected components
far     1 collapsed component
```

The facing/depth package matrix begins at `$877B` and selects image-package and explicit-mask lists.

## Map occupancy

For ordinary non-door cells, map bit 7 is the companion actor-occupancy flag. Monster/team placement must maintain it.

Door cells are an exception because bits 5-7 encode the lock. The editor therefore rejects semantic monster placement on a door rather than corrupting the lock field.

## Special/live entities

The same record allocation can represent generated or special entities. `+$0D` values such as `$65/$75/$78/$7A` and generated `$80+` classes are not yet fully assigned friendly semantic names.

Until creation/update/death paths are mapped, the raw class byte remains more authoritative than a guessed creature label.

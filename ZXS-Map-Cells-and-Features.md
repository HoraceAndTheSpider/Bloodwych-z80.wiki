# ZX Spectrum - Map Cells and Features

## Plain-language overview

Each ZX map square is encoded in **one byte**. The low bits identify the broad cell family, while other bits describe objects, occupancy, feature state, orientation or door locks.

The same bit can mean different things for different base cell types. The most important example is bit 7: on ordinary floor cells it participates in actor occupancy, but on **doors** it is part of the lock/colour field, and on some **wall fixtures** it is part of fixture state.

For that reason map editing should decode the whole cell family before changing individual bits.

## Structural byte model — PROVEN

```text
bits 0-1  base cell type
bit 2     object-stack-present
bits 3-6  feature / orientation / state
bit 7     normally actor occupancy, with important family exceptions
```

Base types:

```text
0  floor / space
1  floor feature
2  door
3  stone wall
```

## Object presence — bit 2

Bit 2 is the persistent companion flag for a packed object stack at the cell. Moving or deleting an object stack must update this bit without disturbing unrelated feature bits.

The object arena remains the authoritative source for the actual object contents; the map bit is a companion presence flag, not a replacement record.

## Occupancy — bit 7

For normal non-door walkable cells, bit 7 records actor/monster occupancy state. Semantic monster/team moves therefore need to update it.

Do **not** apply that rule blindly to all base types.

## Door family — PROVEN

For base type 2:

```text
bits 0-1 = 2    door
bit 3           passage axis: 0=N/S, 1=E/W
bit 4           closed/blocking state
bits 5-7        lock/colour index 0-7
```

The orientation describes the **passage axis**, not the line drawn on the map. Thus an N/S passage is blocked by an E/W barrier.

Current friendly lock names used by the editor are:

| Index | Name | Presentation colour |
|---:|---|---|
| 0 | Unlocked | neutral |
| 1 | Void Lock | black |
| 2 | Common Lock | tan/off-yellow |
| 3 | Snake Lock | green |
| 4 | Chaos Lock | yellow |
| 5 | Dragon Lock | red |
| 6 | Moon Lock | blue |
| 7 | Chromatic Lock | white |

Because bit 7 belongs to the door lock field, semantic actor placement on a door cell is rejected by the editor.

## Floor-feature family

For base type 1 the feature field is `(cell >> 3) & $0F`. Currently established values include:

```text
$09  visible floor pad / trigger
$11  invisible floor pad / trigger
$19  ceiling / upper hole
$21  floor pit
$29  ladder up family
$31  ladder down family
```

A pad byte alone does **not** define its gameplay purpose. The linked Event determines whether it is used for Vivify, teleport, tower progression or another action.

### Vertical relationships — PROVEN

Cross-floor alignment establishes:

```text
$21 floor pit       expects $19 ceiling hole on floor - 1
$19 ceiling hole    expects $21 floor pit on floor + 1
$29 ladder up       correlates with a corresponding downward route above
$31 ladder down     correlates with a corresponding upward route below
```

This relationship is used by the editor's Layout view for validation.

## Wall family and fixtures

For wall cells, the current source-backed model is better expressed using the mask `$60` rather than the older feature-range labels:

```text
cell & $60 = $00   no switch/socket-family overlay
cell & $60 = $20   dark/reserved wall-feature family, using $950D graphics
cell & $60 = $40   switch family, using $88AC graphics
cell & $60 = $60   crystal/gem socket family, using $950D graphics
```

Bits 3-4 retain wall-face orientation:

```text
0 N
1 E
2 S
3 W
```

Bit 7 is a separate fixture-state bit. This is why:

```text
$63  empty socket
$E3  corresponding filled socket
```

For switch-family cells, bit 7 is retained as the used/clicked state.

The `$20` dark/reserved wall fixture is deliberately **not given a stronger gameplay name yet**. It is rendered as a wall-mounted dark fixture while its exact semantic role remains OPEN.

## Reserved Space `$01`

`$01` is an authored **Reserved Space** cell rather than a generic “unknown” byte. Some instances acquire a more specific meaning from linked Events.

A proved example is Serpents floor 3 `(4,5)`: the `$01` source cell is linked to Event action `$0A` (Turn 180), so the editor can present it contextually as a spinner/turn trigger while retaining `$01` as the raw map encoding.

Other `$01` locations remain Reserved Space until their runtime role is proved. Possible anti-magic or other special uses must not be assumed globally.

## Runtime-created magic features

The 68k game has explicit concepts such as Mindrock, Formwall and Firepath. Equivalent ZX runtime behaviour may exist, but an authored Level-TZX byte encoding for those runtime-created states has not yet been proved.

The editor therefore must not invent a ZX Level encoding simply because a 68k semantic name exists.

## Editor rule

A semantic map edit should change only the bits owned by that semantic operation. Raw-byte editing remains available for unresolved structures, but should warn that it does not automatically relocate linked Events, object stacks, monster records or special-location records.

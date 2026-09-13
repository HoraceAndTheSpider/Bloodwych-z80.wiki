# ZX Spectrum - Objects

## Plain-language overview

Bloodwych stores the **location and state of objects in a packed Level arena**, while their names, inventory graphics, colours and first-person perspective graphics are global Game resources.

That means one object code participates in several different lookup systems. An inventory icon is not the same thing as the object drawn on the dungeon floor.

## Object namespace — PROVEN

Normal object codes are:

```text
$00-$4B inclusive
76 entries
```

The numeric ZX object code is the stable key. Friendly names are derived presentation.

Global presentation chain:

```text
object code
 -> object-name token reference
 -> inventory graphic pointer
 -> colour/attribute selector
 -> dungeon perspective family
```

## Packed Level object arena — PROVEN

```text
$715-$716  used length, little-endian
$717-$816  256-byte fixed object arena
```

A stack is variable length:

```text
+0/+1  packed map location + mini-position
+2     number of objects in stack
+3/+4  object code / quantity-or-state
+5/+6  next object code / quantity-or-state
...    two bytes for each further object
```

The location field decodes as:

```text
mini_position = byte0 >> 6
map_offset    = ((byte0 & $3F) << 8) | byte1
```

The exact count-field convention is handled by the current parser; editor writes must preserve the packed used prefix and leave bytes after the used length untouched.

## Why the arena is variable-length

Several items can occupy the same map cell. Rather than repeat a full location record for each item, the game stores the position once and appends `(object,state)` pairs for the stack.

This is conceptually similar to the packed location approach documented in the 68k version, but the ZX byte format above is independently derived and is the authority for ZX editing.

## Map companion flag

Map bit 2 indicates that a packed object stack is present at a cell.

A semantic move therefore updates two things together:

```text
object stack packed location
map source/destination object-presence bits
```

It must not disturb actor occupancy, wall/door state or unrelated feature bits.

## Dungeon perspective graphics — PROVEN

The first-person renderer resolves an object through:

```text
$6C52[object]              -> perspective family 0..17
$6C9E[family*4 + depth]    -> perspective graphic index
$6CE6[index*4]             -> graphic pointer + explicit mask pointer
$6D8A+                     -> native masked bitmap record
```

Dedicated perspective artwork exists. Scaling the inventory icon would be visually convenient but technically wrong.

## Sub-cell placement — PROVEN

The two-bit mini-position is not a fixed screen quadrant. It is rotated according to player facing before the source coordinate tables are consulted.

Transformation:

```text
facing 0: 0 1 2 3
facing 1: 1 3 0 2
facing 2: 3 2 1 0
facing 3: 2 0 3 1
```

The four placement tables begin at:

```text
$8809
$8831
$8859
$8881
```

## Painter order implication

Object subpositions are split around the door layer:

```text
back positions 2/3
 -> door
 -> front positions 0/1
```

This is necessary for correct perspective occlusion.

## Per-item second byte

The second byte paired with each object code is preserved as object quantity/state. Some families clearly use it as quantity or condition, but complete object-specific semantics are not yet proved for every object.

The editor should expose raw state rather than applying a universal “quantity” meaning where the executable does something object-specific.

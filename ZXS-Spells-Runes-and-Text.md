# ZX Spectrum - Spells, Runes and Text

## Plain-language overview

The spellbook interface exposes 32 internal spells. Their visible four-rune sequences are stored in bytes that are **also part of a packed text resource**. This overlapping use is important because it prevents a common false interpretation: the unused upper bits of the rune bytes are not automatically spell flags.

## Rune definitions — PROVEN

The visible spellbook has 32 internal spell entries, each using four bytes beginning at `$6846`.

For each byte:

```text
rune_id = definition_byte & 7
```

Rune IDs `0..7` select eight five-byte glyphs at:

```text
$983F-$9866
```

The text renderer reaches them through the special lowercase `a..h` channel.

## Overlapping packed text — PROVEN correction

The complete range `$6846-$6A59` is consumed as a packed 5-bit text/token dictionary. Therefore the 32×4 rune bytes are not a conventional four-byte spell-mechanics structure.

The same byte can simultaneously contribute:

```text
low 3 bits  -> visible rune ID
full byte   -> packed text/token stream
```

Consequently, changing or labelling upper bits as spell properties without tracing the text use would corrupt a different resource.

## Champion spell state

Within champion data:

```text
+$23       continuing / worn spell packed state
+$24       prepared internal spell index; $FF = none
+$27-$2A   32 learned-spell bits
```

## Continuing spell structure — substantially decoded

```text
state = (magnitude << 3) | effect_id
```

Low-three-bit effect IDs:

| ID | Effect |
|---:|---|
| 0 | Armour |
| 1 | Deflect |
| 2 | Warpower |
| 3 | Vanish |
| 4 | Compass |
| 5 | Levitate |
| 6 | Antimage |
| 7 | Trueview |

The high component behaves as a decaying magnitude/duration value.

## Names and effect dispatch

The executable's packed dictionary supplies authoritative ZX spell text. A separate 32-entry effect-dispatch table has been located, so internal spell index should remain the stable key even when a friendly name is displayed.

Full cost/difficulty/effect mechanics are not all documented yet. The important closed finding is that the upper five bits of the rune-definition bytes are **not free spell flags**.

# ZX Spectrum - Champions and Inventory

## Plain-language overview

The sixteen selectable champions are stored as **global Game templates**, not in the Level Data TZX. Each template contains a small portrait, the champion name and a 43-byte starting-state block.

When a champion is selected, the game copies that 43-byte block into runtime state. These are therefore real authored starting values, not merely menu-display metadata.

## Champion template resource — PROVEN

Templates begin at:

```text
$9B23
16 records
stride $5A
```

Record layout:

```text
+$00-$1D  30-byte 16×15 portrait bitmap
+$1E-$2D  16-byte name field
+$2E       terminator/separator
+$2F-$59  43-byte champion data
```

The selection routine calculates `(index-1) * $5A` and copies the complete 43-byte data block.

## Built-in champion names

1. BLODWYN STONEMAD
2. MURLOCK DARKHART
3. ELEANOR D'AVALON
4. ROSANNE FLYHAND
5. ASTROTH SLAMWORT
6. ZOTHEN RUNEMAKER
7. BALDRICK DUNG
8. ELFRIC THE ROSE
9. SIR,EDWARD LION
10. MEGRIM MOONWYCH
11. SETHRA BHOAGHAIL
12. MR.FLAY SEPULCRE
13. ULRICH STERNAXE
14. ZASTAPH MANTRIC
15. HENGIST HIRUDIN
16. THAI,CHANG YINN

## Starting inventory positions — PROVEN

Within the 43-byte champion-data area:

```text
+$17  hand/equipment position 0
+$18  hand/equipment position 1
+$19  body armour
+$1A  shield
+$1B  general pocket 0
+$1C  general pocket 1
+$1D  general pocket 2
+$1E  general pocket 3
+$1F  general pocket 4
+$20  general pocket 5
```

These are the ten genuine authored equipment/pocket bytes.

## Shared quantities — PROVEN

Objects `$01-$04` keep their quantities separately:

```text
+$13  object $01 quantity
+$14  object $02 quantity
+$15  object $03 quantity
+$16  object $04 quantity
```

A pocket byte stores the object identity; it should not be overloaded with these shared quantities.

## Separate status-display objects

```text
+$21  Coinage indicator object
+$22  Common-Key indicator object
```

These are separately rendered status items, not two additional free pockets.

## Other champion state

Proved/strong fields elsewhere in the 43-byte area include:

- champion ID;
- level/statistics;
- current/maximum HP and Vitality;
- food;
- current/maximum spell points;
- base armour;
- continuing spell state;
- prepared spell;
- four learned-spell flag bytes.

Fields `+$0E-$12` and casting-related `+$25-$26` remain insufficiently named for friendly editor controls and should stay raw/advanced until proved.

## Editing rule

A normal starting-pocket edit should touch one byte in one champion template. A shared-quantity edit should touch its separate quantity byte. Game-TZX parity is derivative container data and should change only as required by an actual payload edit.

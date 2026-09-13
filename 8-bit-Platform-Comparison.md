# 8-bit Platform Comparison

This page records what is currently known — and what is **not yet proved** — about relationships between the ZX Spectrum, Amstrad CPC and Commodore 64 versions.

## Current source set

The main repository currently contains representative source media for all three 8-bit families:

| Platform | Repository source | CPU family | Current reverse-engineering depth |
|---|---|---|---|
| ZX Spectrum | Game TZX, Level Data TZX, TAP/DSK, snapshots | Z80 | Deep / active |
| Amstrad CPC | DSK | Z80 | Reference source present; detailed comparison pending |
| Commodore 64 | D64 | 6502 | Reference source present; detailed comparison pending |

## Shared game design does not automatically mean shared bytes

Bloodwych's towers, objects, monsters, switches, pads, spells and champion concepts exist across ports, so common authored data is plausible. The 68k research also shows that ports often preserve gameplay structure while changing binary layout substantially.

For that reason the project distinguishes three levels of “shared”:

1. **same game concept** — e.g. a Dragon crystal exists on several versions;
2. **same semantic data model** — e.g. two ports may both store floor width/height and map offsets;
3. **byte-identical or directly compatible format** — only this level allows one parser/editor representation to be reused without a platform adapter.

At present, the ZX `$08CB` tower payload is proved only for the supplied ZX Level Data TZX.

## Working hypothesis: authored level data

A useful project hypothesis is that the **8-bit level data may be identical or very closely related**, particularly between ZX and CPC. This is reasonable enough to prioritise comparison, but it is not yet documented as PROVEN.

The verification should compare, in order:

```text
tower/segment count
 -> player-start records
 -> floor descriptors
 -> map workspace dimensions and bytes
 -> object-stack encoding
 -> monster/team allocation
 -> event/action records
 -> special-location records
```

A byte-for-byte or field-for-field match in several independent towers would be strong evidence for a common level model.

## Graphics are expected to be platform-specific

Even if authored map data proves common, graphics should be treated separately.

### ZX Spectrum

Current reconstruction shows primarily 1-bit bitmaps with colour applied through Spectrum attributes, plus source-specific masked compositors and a 104×64 dungeon work buffer.

### Amstrad CPC

The CPC has a different display architecture, pixel packing and colour model. A shared scene or resource identity does not imply a shared bitmap format.

### Commodore 64

The C64 uses a 6502-family CPU and its own bitmap/character/sprite and colour-memory conventions. Executable renderer code and resource layout should be expected to differ substantially.

## Proposed common editor architecture

If Level data proves shared, the editor should still avoid making the renderer shared by accident. A suitable architecture is:

```text
Common semantic tower model (only for fields proved compatible)
        |
        +-- ZX container/parser + ZX renderer/resources
        +-- CPC container/parser + CPC renderer/resources
        +-- C64 container/parser + C64 renderer/resources
```

Where a field differs, the platform adapter owns the difference rather than forcing all versions into the ZX encoding.

## Relationship to the 68k project

The [Bloodwych-68k Wiki](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki) documents many equivalent concepts in detail: multi-floor map geometry, map-based features, packed object locations, monster structures and renderer components. It is therefore a very useful **comparison index and terminology guide**.

However, the 68k map itself is structurally different: for example, the documented Amiga map blocks use two bytes per location and a much larger per-tower map block. That is precisely why conceptual similarity must not be confused with binary compatibility.

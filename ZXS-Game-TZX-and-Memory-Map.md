# ZX Spectrum - Game TZX and Memory Map

## Plain-language overview

The **Game TZX** contains the global program and resources used regardless of which tower is currently loaded. It is where the ZX version keeps most graphics, renderer tables, object presentation data, fonts, champion templates and many global gameplay lookup tables.

The Level Data TZX is separate. That distinction matters when editing: changing a champion template belongs to the Game tape; moving a monster belongs to a Level tower payload.

## Main loaded image — PROVEN

The main Game payload is loaded at:

```text
RAM address   $5B00-$FFFF
size          $A500 bytes = 42,240 bytes
```

For the currently researched source image the extracted payload SHA-256 has been recorded as:

```text
6be0bb5b57ea3a0b7b07bf00fa60c8a929c98c3df749f34d882ad50c319e888b
```

The reference extractor locates the unique standard-speed Spectrum data block containing the `$A500` payload, verifies XOR parity, removes the Spectrum flag/parity wrapper bytes and leaves the payload unchanged.

## Important resource ranges

The following are RAM addresses inside the loaded Game image.

| Address/range | Current interpretation | Confidence |
|---|---|---|
| `$649E-$6845` | self-describing inventory/object bitmap records | PROVEN |
| `$6846-$6A59` | packed 5-bit text/token dictionary | PROVEN |
| `$6846-$68C5` | overlapping 32×4 spell-rune definition bytes | PROVEN |
| `$6A5A-$6AF1` | 76 compressed object-name token references | PROVEN |
| `$6AF2-$6B3D` | object colour-set selectors | PROVEN |
| `$6B3E-$6BA1` | Spectrum object attribute sets | PROVEN |
| `$6BA2-$6C39` | object → inventory graphic pointers | PROVEN |
| `$6C3A-$6C51` | inventory placeholder graphic pointers | PROVEN |
| `$6C52-$6C9D` | object → dungeon perspective family | PROVEN |
| `$6C9E-$6CE5` | family/depth → perspective graphic index | PROVEN |
| `$6CE6-$6D89` | 41 × `(graphic pointer, explicit mask pointer)` | PROVEN |
| `$6D8A-$8277` | sequential masked graphic bank | PROVEN |
| `$8278-$86C3` | actor component packages | PROVEN |
| `$86C4-$877A` | appearance body/identity vector tables | PROVEN |
| `$877B-$87AA` | actor facing/depth package matrix | PROVEN |
| `$87B7-$87C6` | four-member formation permutations | PROVEN |
| `$87CF-$8808` | actor depth / ordinary coordinates | PROVEN / STRONG |
| `$8809-$88A8` | four perspective coordinate tables | PROVEN |
| `$88AC...` | wall-switch descriptor/resources | PROVEN |
| `$897B...` | static door-overlay descriptor/resources | PROVEN |
| `$8A0F...` | dungeon wall pointers, placements and graphics | PROVEN |
| `$8FF7...` | first-person sampling transforms and wall masks | PROVEN |
| `$90B5...` | ceiling/floor textures and feature resources | PROVEN |
| `$950D...` | socket/dark-fixture descriptor/resources | PROVEN |
| `$9617...` | closed-door procedural geometry tables | PROVEN data; portable draw path incomplete |
| `$9731-$983E` | five-byte normal font glyphs | PROVEN |
| `$983F-$9866` | eight five-byte spell-rune glyphs | PROVEN |
| `$9B23-$A0C2` | 16 × `$5A` champion templates | PROVEN |

## Deliberate overlapping resources

The executable sometimes gives the same bytes more than one role. The clearest example begins at `$6846`:

- the **low three bits** of the first `$80` bytes are read as 32 spells × 4 rune IDs;
- the **full bytes** also participate in the packed 5-bit text/token resource.

This is not an extraction error. A raw resource extractor must therefore permit overlapping logical ranges rather than “assigning” every byte to one exclusive file.

## Deterministic extraction

`tools/extract_zx_resources.py` is the reference byte-preserving extractor. Generated resources under `data/extracts/` are derivative views of the original Game TZX.

A generated manifest should preserve:

- source tape identity;
- loaded RAM start/end;
- byte length;
- SHA-256;
- description;
- confidence level.

## Game versus Level ownership

Typical **Game-owned** edits:

- champion starting template values;
- object inventory graphics or colour tables;
- global perspective graphics;
- fonts/runes;
- renderer tables.

Typical **Level-owned** edits:

- floor maps;
- object locations;
- monster positions/teams;
- event source/targets;
- tower special locations.

The UI may show them together but export/write-back should always preserve this ownership boundary.

## Write-back standard

Before Game-TZX editing is treated as safe, tests should prove:

```text
no-op export = byte-identical source
single semantic edit = intended payload byte(s) + necessary parity only
Undo = exact original bytes
TZX timing/container metadata unchanged
```

Unknown bytes should never be normalised merely because a decoded editor view does not currently use them.

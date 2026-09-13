# ZX Spectrum - Graphics and Text Rendering

## Plain-language overview

Most ZX Bloodwych source artwork is stored as **1-bit bitmap data**. Colour is generally applied separately through Spectrum attributes. Several graphics banks are self-describing, and the actor/monster renderer composes multiple masked components rather than storing every final sprite as one bitmap.

This page covers low-level ZX graphics formats. The first-person scene composition itself is described on [ZX Spectrum - First-person Dungeon Rendering](ZX-Spectrum-First-Person-Dungeon-Rendering).

## Spectrum attribute model

Standard attribute byte:

```text
bits 0-2  INK
bits 3-5  PAPER
bit 6     BRIGHT
bit 7     FLASH
```

The extraction rule is therefore: do not bake guessed colour into source bitmap data.

## Self-describing image-only records — PROVEN

Inventory/object graphics use:

```text
width_bytes
height
bitmap[width_bytes * height]
```

`width_bytes` is the horizontal byte width, not pixel width. The renderer consumes rows in the game's storage/draw order; a PNG preview is a derived view.

## Sequential masked graphic bank — PROVEN

The bank `$6D8A-$8277` contains exactly **162 sequential records**:

```text
width_bytes
height
image[width_bytes * height]
mask [width_bytes * height]
```

The final record at `$8274` is:

```text
01 01 00 FF
```

Component metadata begins at `$8278`.

### Important parsing rule

Do not scan arbitrary image or mask bytes for plausible `width,height` pairs. The record starts are established by sequential parsing from `$6D8A`.

## Explicit masks and component packages

Actor component packages select image resources and maintain a **separate explicit mask-pointer list**. The mask pointer chosen by the package is authoritative; it is not always valid to assume that the mask simply follows the image in memory.

## Component placement bytes

Package placement is not a conventional signed `(X,Y)` pair:

- byte 0 is a signed horizontal pixel displacement;
- byte 1 magnitude contributes to vertical placement;
- byte 1 sign also participates in local-side/mirrored compositor selection depending on relative facing.

Treating byte 1 as an ordinary signed Y coordinate loses rendering behaviour.

## 104-pixel actor/dungeon surface

The relevant work surface has:

```text
13 bytes per row
104 pixels wide
```

Pixel-shifted masked drawing is reproduced by normal and mirrored compositors. Mirroring an already-finished sprite is not equivalent to selecting the game's mirrored component path.

## Font and rune glyphs

```text
$9731-$983E  normal five-byte text glyphs
$983F-$9866  eight five-byte spell-rune glyphs
```

The rune glyphs are reached through a special `a..h` text channel.

## Platform boundary

These formats are **ZX Spectrum specific**. Even if CPC or C64 use recognisably similar artwork, their source packing, colour handling and blitters should be documented on separate platform pages after direct extraction.

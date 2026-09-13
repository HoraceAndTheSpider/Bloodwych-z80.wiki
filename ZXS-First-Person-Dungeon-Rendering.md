# ZX Spectrum - First-person Dungeon Rendering

## Plain-language overview

Bloodwych does not draw the first-person dungeon by scaling a generic wall tile. The ZX executable contains a set of perspective wall graphics, placement tables, visibility masks, floor/ceiling textures and feature descriptors. It samples the map around the player, decides which perspective slots remain visible, then paints those slots in a specific order.

The goal of the HTML5 renderer is to reproduce that data path rather than imitate the appearance with new artwork.

## Logical work buffer

The dungeon work area is:

```text
104 × 64 pixels
13 bytes per scanline
```

The source renderer works on this logical monochrome surface before final Spectrum presentation.

## View transform — PROVEN

At `$8FF7` the Game image stores four facing-specific sets of **14 signed coordinate pairs**:

```text
North
East
South
West
```

Samples 0-12 are surrounding map cells. Sample 13 is the current player cell.

The 19 visual wall/painter slots map onto the surrounding samples as:

```text
slot    00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18
sample  00 01 01 02 02 03 03 04 05 06 06 07 07 08 08 09 10 11 12
```

The browser renderer reads this mapping from the machine-readable reference CSV rather than maintaining another independent hard-coded copy.

## Wall visibility and occlusion — PROVEN

Two parallel table sets control which of the 19 slots are drawn:

```text
$9067  13 × three-byte wall draw masks
$908E  13 × three-byte wall occlusion masks
```

For each sampled opaque wall, the renderer:

1. ORs in the wall's draw mask;
2. ANDs the current visibility with the corresponding occlusion mask;
3. applies the resulting visibility to the final wall-slot mask.

This is how nearer walls suppress geometry behind them.

## Ceiling and floor background — PROVEN

```text
$90B5  27 × 13 bytes ceiling texture
$9214  18 × 13 bytes floor texture
```

The texture parity is selected by:

```text
(player_x + player_y + facing) & 1
```

One parity uses the source directly; the other horizontally mirrors each row.

### Display-order correction — emulator validated

A direct same-location comparison against the live Spectrum game proved an important portable-renderer correction:

- the logical work buffer is drawn using the source coordinates described above;
- **final display conversion is vertically inverted**.

In other words:

```text
work-buffer row 63 -> displayed top row
work-buffer row 0  -> displayed bottom row
```

Without this final conversion, all perspective graphics appear upside down and the ceiling/floor appear swapped.

## Wall perspective resources — PROVEN

The wall descriptor uses:

```text
$8A0F  19 wall graphic pointers
$8A37  19 wall placements
$8A5D-$8FF6 self-describing wall graphics
```

Eleven underlying wall graphic shapes are reused across the 19 view slots.

The generic dungeon draw routine is centred around `$F097` and performs the source-specific byte transform/mirroring.

### Central paired wall seam — emulator validated correction

The central paired wall draws an original and mirrored companion. Earlier portable code placed the companion one work-buffer scanline lower. The live game comparison shows both halves use the **same vertical origin**, eliminating a one-pixel step across the centre wall.

## Wall switches and sockets — PROVEN

Perspective wall fixtures are source graphics, not editor icons:

```text
$88AC  switch descriptor/resources
$950D  socket and dark/reserved fixture descriptor/resources
```

The wall map byte selects fixture family with `cell & $60`, while bits 3-4 provide the wall face and bit 7 carries fixture state. Before drawing the overlay, the renderer compares that wall face to the face visible in the current perspective slot.

## Floor-feature dispatch — PROVEN static part

The dispatcher at `$FCBD` masks the map byte with `$38`:

| Mask | Static resource / behaviour |
|---:|---|
| `$00` | no static feature |
| `$08` | `$940D` visible pad/trigger family |
| `$10` | no static draw; invisible trigger variant |
| `$18` | `$92FE` ceiling/upper-hole family |
| `$20` | `$938D` floor-pit family |
| `$28` | `$92FE` plus an additional procedural ladder path |
| `$30` | `$938D` plus an additional procedural ladder path |
| `$38` | `$948D` static family; final friendly semantics not universally named |

The static portion can be rendered safely. The extra ladder procedure remains incomplete.

## Painter order — PROVEN

For each visible **non-wall** slot:

```text
1  floor feature
2  object stacks in mini-positions 2 and 3
3  door
4  object stacks in mini-positions 0 and 1
5  actor / monster / team
```

Walls use their own branch:

```text
main wall geometry
 -> correctly oriented switch/socket fixture overlay
```

This ordering is essential for correct occlusion.

## Doors

### Map semantics — PROVEN

Door passage axis, closed state and lock field are understood in the map byte.

### Static overlay — PROVEN

`$897B` supplies a static door overlay component used by the source renderer.

### Closed-door procedural geometry — OPEN portable implementation

The visible closed-door frame/panel is not contained in `$897B` alone. The source path at approximately `$BBF3-$BD17` combines:

- depth-selected geometry at `$9617/$9637`;
- procedural line/fill helpers;
- the static `$897B` component.

A browser preview that draws only `$897B` will correctly detect the door but will visibly **miss most of the closed door**. This should be reported as an incomplete renderer case, not mistaken for a Level-map decoding failure.

## Browser integration

The HTML5 first-person renderer consumes the same live tape/tower/floor/selection model already used by the top-down renderer. It does not maintain a duplicate editable map.

Current navigation follows the Python/68k viewer convention:

```text
Q/E  turn
W/S  forward/back
A/D  strafe
Arrows absolute map movement
```

The first-person and top-down renderers remain separate consumers of the same model.

## Colour status

The source-backed monochrome geometry path is substantially established. Exact final Spectrum attribute assignment for the full dungeon/actor scene is not yet complete and should not be guessed merely to make the preview colourful.

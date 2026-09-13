# Research Method and Platform Scope

## Why the project separates evidence from interpretation

Bloodwych exists on several machines and many game concepts are visibly shared. That makes cross-platform comparison extremely useful, but it also creates a common reverse-engineering trap: a familiar Amiga or PC structure can look similar enough that its meaning is accidentally imposed on the ZX, CPC or C64 bytes.

The project therefore separates **conceptual comparison** from **platform proof**.

## Authority order — ZX Spectrum

For ZX work, use this order of authority:

1. the current checked-in **ZX Game TZX** and **ZX Level Data TZX**;
2. demonstrated Z80 load/access/update/render behaviour;
3. verified machine-readable tables and canonical findings derived from those bytes;
4. controlled emulator or editor mutation tests;
5. ZX Spectrum documentation relevant to the machine format or CPU behaviour;
6. Amstrad/C64/68k/PC Bloodwych material as comparison only.

The same principle should be applied when CPC and C64 investigation begins: the target platform's own executable/data is primary.

## Confidence labels

### PROVEN

Use **PROVEN** when a meaning is directly supported, for example by:

- executable code indexing the field in a way that establishes its layout;
- a renderer consuming a table at a known address;
- a deterministic record boundary established by sequential parsing;
- a controlled mutation changing the predicted game behaviour;
- emulator comparison confirming a reconstructed rendering rule.

### STRONG

Use **STRONG** where the evidence is substantial but not fully closed. Typical cases are several independent data correlations with one unknown semantic detail remaining.

### TENTATIVE

Use **TENTATIVE** for a useful but not yet dependable working hypothesis. Tentative meanings should not become destructive editor operations or friendly labels that hide the raw byte.

### OPEN

Use **OPEN** for observed bytes, tables or routines whose purpose is still materially unresolved.

## Page style

Technical pages should normally contain both:

- **plain-language explanation** — what the data represents in the game and why it matters;
- **technical definition** — addresses, offsets, bit fields, record lengths, code paths and examples.

The Bloodwych-68k Wiki is a useful model for this style: it documents structures in enough detail to modify them, while still explaining what they represent. The 8-bit Wiki should reach a similar level of completeness without borrowing unproved 68k encodings.

## Platform-specific naming

When a page is only proved for one machine, name it explicitly, for example:

- `ZX Spectrum - Level Data and Tower Structure`
- `ZX Spectrum - First-person Dungeon Rendering`
- future `Amstrad CPC - Graphics and Rendering`
- future `Commodore 64 - Graphics and Rendering`

A platform-neutral page should only contain structures shown to be genuinely shared, or should clearly label unverified comparisons.

## Addresses and offsets

For ZX pages:

- `$5B00`, `$8A0F`, etc. normally mean **Z80 RAM addresses in the loaded Game image** where stated;
- `$000`, `$817`, etc. on Level pages mean **offsets within one `$08CB` Level payload**, excluding Spectrum flag/parity bytes;
- runtime-relocated Level addresses are shown separately where known.

Always state which address space is being used when there could be ambiguity.

## Byte preservation

Reverse engineering is not permission to normalise unknown bytes.

Editor/export rules should preserve:

- untouched TZX blocks and timing metadata;
- unknown/reserved bytes;
- unused object-arena tail bytes;
- unused record slots unless a semantic edit deliberately consumes one;
- source Game and Level tapes as immutable inputs;
- platform-specific data not understood by the current tool.

A no-op export should be byte-identical to the source.

## Cross-platform comparison rule

The project currently suspects significant commonality between the 8-bit Level formats. The correct way to establish this is systematic comparison:

1. identify equivalent tower/segment resources on each platform;
2. compare record boundaries and payload lengths;
3. compare floor/map geometry after accounting for container format;
4. compare objects, monsters, events and special-location structures;
5. only then promote a structure to a shared 8-bit model.

Graphics should be assumed **platform-specific** until proved otherwise, even where the scene composition is conceptually the same.

## Documentation lifecycle

Permanent pages describe findings. Historical Stage documents and chat handovers are supporting provenance, not the final knowledge architecture.

Only [Current Status](Current-Status) is allowed to carry the rolling project plan. A technical page may say an individual field is OPEN, but should not grow its own separate backlog.

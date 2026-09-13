# Bloodwych 8-bit ReSource Wiki

This Wiki is the durable technical reference for the **8-bit versions of Bloodwych**, with the **ZX Spectrum version as the current primary reverse-engineering target**.

The immediate work is being carried out in [`HoraceAndTheSpider/Bloodwych-z80`](https://github.com/HoraceAndTheSpider/Bloodwych-z80). The longer-term aim is broader than one machine: the same research should ultimately support the **ZX Spectrum, Amstrad CPC and Commodore 64** versions, while keeping platform-specific executable code, graphics and rendering behaviour clearly separated.

The older [Bloodwych-68k Wiki](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki) is an important structural and historical reference for this project. It demonstrates the level of detail intended here: data structures, memory locations, examples, renderer behaviour and editing implications should be documented together. However, **68k semantics are comparison evidence only**. They must never be copied onto an 8-bit structure without independent evidence from that platform.

## What this Wiki is for

The Wiki has two jobs:

1. preserve reverse-engineering findings so they do not need to be rediscovered in later development threads;
2. explain those findings well enough that they can be used to build trustworthy editors, renderers, extractors and eventually complete source reconstructions.

Technical detail is encouraged. Every page should also explain in plain language what the structure means and why it matters.

## Platform scope

| Platform | CPU | Current status | Data source in repository | Notes |
|---|---|---|---|---|
| ZX Spectrum | Z80 | **Primary active target** | Game TZX, Level Data TZX, TAP/DSK, snapshots | Deep reverse engineering, HTML5 editor and source-driven renderer in progress |
| Amstrad CPC | Z80 | Future comparative target | CPC DSK | Likely to share substantial game logic/data concepts with ZX, but must be verified independently |
| Commodore 64 | 6502 | Future comparative target | C64 D64 | Likely to share game design/data concepts; executable code and graphics implementation will differ |
| Amiga / Atari ST / PC | 68000 / x86 | External comparison | Separate 68k project | Useful terminology and design comparison; not proof of 8-bit byte meanings |

A working hypothesis is that some authored **level data may be shared or closely related across the 8-bit ports**. That is not yet a universal claim. Cross-platform pages will only call a structure shared once it has been compared directly.

## Evidence labels

The Wiki uses four confidence levels:

- **PROVEN** — directly established by 8-bit source bytes, executable code access, deterministic extraction or emulator validation.
- **STRONG** — supported by several correlations or a nearly complete code path, but one part of the interpretation remains unresolved.
- **TENTATIVE** — a useful working hypothesis with limited evidence. It must not become an editor-facing semantic label without further proof.
- **OPEN** — observed data or behaviour whose meaning is not yet established.

Where a page gives RAM addresses, file offsets or bit layouts, it should say which platform they belong to.

## Core reference

### Project and comparison

- [Research Method and Platform Scope](Research-Method-and-Platform-Scope)
- [8-bit Platform Comparison](8-bit-Platform-Comparison)
- [Current Status](Current-Status) — **the only page used for progress, priorities and next steps**

### ZX Spectrum data structures

- [ZX Spectrum - Game TZX and Memory Map](ZX-Spectrum-Game-TZX-and-Memory-Map)
- [ZX Spectrum - Level Data and Tower Structure](ZX-Spectrum-Level-Data-and-Tower-Structure)
- [ZX Spectrum - Map Cells and Features](ZX-Spectrum-Map-Cells-and-Features)
- [ZX Spectrum - Events and Special Locations](ZX-Spectrum-Events-and-Special-Locations)
- [ZX Spectrum - Objects](ZX-Spectrum-Objects)
- [ZX Spectrum - Monsters and Teams](ZX-Spectrum-Monsters-and-Teams)
- [ZX Spectrum - Champions and Inventory](ZX-Spectrum-Champions-and-Inventory)
- [ZX Spectrum - Spells, Runes and Text](ZX-Spectrum-Spells-Runes-and-Text)

### ZX Spectrum graphics and rendering

- [ZX Spectrum - Graphics and Text Rendering](ZX-Spectrum-Graphics-and-Text-Rendering)
- [ZX Spectrum - First-person Dungeon Rendering](ZX-Spectrum-First-Person-Dungeon-Rendering)

### Tooling and source reconstruction

- [Editor Architecture and Data Integrity](Editor-Architecture-and-Data-Integrity)
- [ZX Spectrum - SkoolKit Source Plan](ZX-Spectrum-SkoolKit-Source-Plan)

## Authority and source preservation

For ZX Spectrum work, the current checked-in **Game TZX** and **Level Data TZX**, demonstrated Z80 behaviour and controlled emulator validation are the authority. Derived CSV, JSON, PNG and HTML views are useful, but they are not the original data.

The repository deliberately keeps **Game** and **Level** data separate:

- **Game TZX** contains global executable code and resources such as graphics, renderer tables, object definitions, champion templates, fonts and spell-related data.
- **Level Data TZX** contains authored tower resources such as floor maps, starts, objects, monsters, events and special locations.

An editor may display both together, but it must always know which source tape owns each byte.

## Documentation rule

This Wiki is organised by subject, not by research thread or development stage. Historical Stage 5/Stage 6 documents in the main repository remain useful provenance, but permanent findings belong here.

**Only `Current-Status` should contain a rolling development plan or “what next” list.** Topic pages may mark a field or routine as OPEN, but they should remain reference pages rather than progress logs.

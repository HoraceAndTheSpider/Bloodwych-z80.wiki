# ZX Spectrum - SkoolKit Source Plan

## Long-term objective

A major long-term goal is a **complete, maintainable SkoolKit source/disassembly of the ZX Spectrum version of Bloodwych**.

The intention is not merely to dump decoded Z80 instructions. The useful end product should connect executable code to the data structures documented throughout this Wiki: renderer tables, Level loading, objects, monsters, events, champion state, spell logic and other global systems.

## Why SkoolKit is valuable

The current reverse engineering already knows many isolated addresses and data ranges. A full SkoolKit project would provide a durable framework for:

- named code routines;
- cross-references to data tables;
- comments explaining byte/bit semantics;
- stable labels replacing raw addresses over time;
- reproducible HTML/text documentation;
- regression comparison when new labels or interpretations are introduced;
- eventual source-level modification or reassembly experiments where practical.

## Authority rule

The SkoolKit source must be built from the same authoritative Game image used by the project. Labels should follow evidence rather than optimism.

Unknown routines may retain address-derived names until their purpose is proved.

Good progression:

```text
L_BBF3
 -> DrawDoorSomething        (only when structural purpose is established)
 -> DrawClosedDoorGeometry   (when exact routine role is proved)
```

Avoid naming a routine from its visual effect on another platform alone.

## Proposed source organisation

A future source could be divided conceptually into:

- startup / loading / relocation;
- input and main loop;
- Level loading and runtime workspace;
- map access and movement;
- first-person rendering;
- graphics blitters;
- objects/inventory;
- champions/statistics;
- spellbook and spell effects;
- monsters/AI/teams;
- events/actions;
- text/font/UI;
- global data tables.

The exact boundaries should follow code flow rather than forcing artificial modules.

## Existing material that can seed labels

Current proved addresses already provide useful anchors, for example:

```text
$649E... object inventory graphics
$6846... text/rune overlap
$6C52... object perspective families
$6D8A... masked graphics
$8278... actor component packages
$877B... actor facing/depth packages
$88AC... switch perspective resources
$897B... door static overlay
$8A0F... dungeon walls
$8FF7... view transforms
$9067/$908E wall visibility/occlusion
$90B5/$9214 ceiling/floor textures
$950D... socket resources
$9617/$9637 door geometry tables
$9731... font
$9B23... champion templates
```

These data labels should link back to Wiki pages or generated reference tables rather than duplicating explanations in incompatible forms.

## Suggested development stages

This page is a **design reference**, not the rolling project plan. The practical order when the SkoolKit strand begins is likely to be:

1. reproduce the exact loaded Game image and establish SkoolKit control files;
2. mark already-proved data ranges to prevent them being mis-disassembled as code;
3. import known routine entry points and cross-references from current research;
4. generate an address-stable baseline source;
5. progressively relabel routines only when behaviour is supported;
6. validate changes against the original binary/disassembly output.

Actual priority and timing belong on [Current Status](Current-Status).

## Relationship to the editor

The SkoolKit project should become another evidence source for the editor, not a separate interpretation universe. When a routine proves a field meaning, the corresponding canonical Wiki page and machine-readable table should be updated at the same time.

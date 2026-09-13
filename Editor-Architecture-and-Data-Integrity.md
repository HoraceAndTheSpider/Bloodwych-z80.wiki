# Editor Architecture and Data Integrity

## Plain-language overview

The editor is a **consumer of the reverse-engineered model**, not the authority for it. The safest design is one byte-preserving data model with several presentation layers: top-down map, first-person renderer, object/monster editors and raw-data inspection all look at the same underlying source bytes.

The project should avoid “fixing” the data to suit the UI.

## Two independent primary sources

The editor combines:

```text
Game TZX       global code/resources
Level Data TZX tower-specific authored data
```

They are loaded together for convenience but remain separately attributable and separately exportable.

## Startup behaviour

The preferred editor startup is:

- auto-load the checked-in default Level TZX;
- auto-load the checked-in default Game TZX;
- allow the user to replace either source later with a modified file;
- when served locally, prefer the local checkout files;
- when direct `file://` browser restrictions block local `fetch`, permit raw-GitHub defaults or manual file overrides.

This lets ordinary testing start immediately while retaining modified-file workflows.

## Shared model, separate renderers

The top-down map and authentic first-person dungeon view are intentionally separate renderers:

```text
                   +--> top-down map renderer
source byte model -+--> first-person source renderer
                   +--> properties/editors
                   +--> audit/data views
```

They should not duplicate reverse-engineered constants unnecessarily.

## Machine-readable reference tables

Large proved lookup tables belong under `data/reference/` as CSV/JSON where practical. Renderers and editors should consume those files or read tables directly from the Game image rather than embedding competing copies of the same reverse-engineered constants.

Reference generators currently include:

```bash
python tools/extract_zx_resources.py
python tools/build_reference_tables.py
python tools/selftest.py
```

Generated resource blocks are derivative; the TZX sources remain authoritative.

## Semantic transactions

A user action may need to touch several bytes. Those bytes should be treated as one transaction so Undo restores the exact previous state.

Examples:

### Move object stack

```text
packed object location changes
source map bit 2 cleared if no stack remains
destination map bit 2 set
unrelated map bits preserved
```

### Move monster/team

```text
leader location changes
secondary team context retained/updated
source actor occupancy cleared if appropriate
destination actor occupancy set
door destinations rejected
```

### Move Event source

```text
encoded source map offset updated
Event target/action bytes otherwise preserved
```

## Unknown bytes remain first-class data

Where semantics are incomplete the editor should show:

- raw byte value;
- known structural interpretation;
- confidence level;
- advanced editing only where safe.

Unknown fields should not be silently zeroed or recalculated.

## Browser freeze lesson

A recent map-click freeze was caused by UI plumbing rather than Level data: a `MutationObserver` watching the cell-property panel rewrote text inside its own watched subtree and could continually retrigger itself.

The general lesson is that reverse-engineering UI should keep rendering and observer side effects bounded. Debug mode is available with `?bwdebug=1` / `#bwdebug` to record clicks, render timings, observer activity and browser errors.

## Local testing

A lightweight repository-local server is preferred for exact checkout testing because browsers restrict `fetch()` from `file://` pages. The launcher should remain standard-library/simple and should not introduce a build dependency merely to load TZX/CSV files.

## Export validation standard

Before any source format is considered safely editable:

```text
no-op export byte-identical
single-field edit changes only intended logical bytes + required checksum/parity
Undo restores exact source bytes
unused tails preserved
container timing/metadata preserved
representative semantic edits verified by reparse and, where possible, emulator run
```

## Packaging discipline

Repository update ZIPs and Wiki update ZIPs are different deliverables.

- **Repository ZIP:** paths relative to repository root; files are add/replace unless an explicit deletion is stated.
- **Wiki ZIP:** Markdown pages intended for the GitHub Wiki clone only.

Because Finder folder merging can behave unexpectedly depending on how a directory is copied/replaced, update packages should be explicit about whether a directory is a full replacement or contains only changed files. A partial update must never imply deletion of sibling files that are not present in the ZIP.

# Changelog

Repository changes use Keep a Changelog sections and Semantic Versioning. `VERSION` is the repository version; releases have annotated `vX.Y.Z` Git tags pushed to GitHub. Imported widget and dataset histories keep their original version labels.

## [Unreleased]

## [0.4.5] - 2026-11-27

### Changed

- `just test` runs through `~/.shell/scripts/test-progress` when it is installed: results
  stream with a live view, and each run is kept in `~/.local/state/test-progress`
  (`TEST_PROGRESS_MODE=pane` or `events just test` picks the view). Without it the recipe
  runs unittest as before.

## [0.4.4] - 2026-11-14

### Added

- WL-025: Minerva handoff with authoritative reading order, current implementation and evidence, development commands, transfer boundaries, and a ready-to-use next-agent prompt. Preserve the previous 0.4.3 handoff.
- WL-026: Record Minerva’s missing Node.js syntax-check dependency and the SSH PATH adjustment for its existing just installation.

## [0.4.3] - 2026-10-31

### Changed

- Task highlights for this release: WL-024, T011, T040 and T078.
- Comparison sheets highlight tasks completed in the current release, show four highest-priority pending tasks with verification counts for the rest, and mark mapped app areas.
- Render captures at device scale factor 2; retain clean actual screenshots with separate annotated copies.

## [0.4.2] - 2026-10-31

### Added

- Exhaustive Chrome offline artwork regression: 172 Deep Time intervals and 363 Mythology figures, with all 1,070 hero/thumbnail images decoded from isolated standalone HTML and compared byte-for-byte against adjacent assets.
- `just artwork-test`, source/manifest/asset freshness and complete-coverage checks for registered artwork evidence, plus corruption and incomplete-evidence regression tests.

### Changed

- Closed T011, T040 and T078 with fresh image-coverage and Shared Taxa integrity evidence; kept separate bundle-edition and scientific/cultural review requirements open. Widget source bytes and versions are unchanged.

## [0.4.1] - 2026-10-30

### Added

- Root justfile with discoverable build, audit, unit-test, combined-check, localhost-server, browser-test, and comparison/feh commands; Python dependency installation and interpreter override are supported.
- Documented common commands, browser option forwarding, and evidence/version requirements. Existing widget sources and registered evidence remain unchanged.

## [0.4.0] - 2026-10-30

### Added

- Brain Atlas 1.22.0 with a compact native projection/depth header, larger selected-region context, unobstructed interactive map, and responsive scientific details.
- Source-preservation tests and browser checks for all native projections, selected-marker identity/bounds, depth strength cues, time filtering, and usable hierarchy controls.

### Changed

- Moved the orientation reference and depth context off the map; retained explicit schematic/estimated/not-volumetric labels and original native calculations.
- Updated current-build links and Brain comparison configuration to demonstrate OFC with Medium estimated depth enabled. Startup defaults remain unchanged.

### Fixed

- Corrected a mobile grid specificity conflict that could collapse the hierarchy despite no horizontal overflow.

## [0.3.0] - 2026-10-30

### Added

- Mythology Atlas 1.14.0 with an artwork-first figure stage, clear view controls, compact search header, and refined profile styling.
- Verified existing Greek Zeus concept artwork embedded offline with its modern/AI interpretation disclosure; no new artworks or cultural approvals.
- Source-preservation and featured-asset tests plus browser checks for mode/selection retention, filters, names, genealogy navigation, and all five traditions.

### Fixed

- Related-figure thumbnails resolve within the selected tradition instead of searching Greek first.
- New figure profiles reset to their heading, and artwork mode hides genealogy-only legends.
- Regression screenshots reset scrolling instantly so inherited smooth scrolling cannot crop the page header.

### Changed

- Current-build launch page now opens Mythology 1.14.0 while preserving the original standalone and imported dashboards.

## [0.2.0] - 2026-10-30

### Added

- Deep Time Atlas 1.19.0 with a compact topic/search header, clearer interval scene, and larger clickable preview cards showing source age ranges and selected state.
- A current-build launch page linking registered widget sources while retaining original dashboards and standalone imports.
- Deterministic standalone building and preservation tests proving the original scientific/control source is retained alongside the presentation adapter.
- Browser checks for header compactness, preview navigation and ages, recent Holocene precision, and reduced-motion behavior.

### Changed

- Moved Deep Time's existing topic/search controls into its responsive header while retaining scientific panels, filters, timeline bars, taxon profiles, and artwork disclosures.
- Recorded the new active standalone source independently of historical 1.18; repository and widget releases now use explicit three-part versions.

### Fixed

- Preserved four-decimal recent interval ages in the new preview labels.
- Shut down Chrome gracefully before temporary-profile cleanup, retaining bounded fallbacks for stuck processes.

## [0.1.1] - 2026-10-30

### Added

- Repeatable real-browser interaction checks for Deep Time, Brain, and Mythology at 390, 768, and 1440 pixels, covering navigation, search/filter resets, selected details, keyboard focus, history dialogs, and overflow.
- Versioned browser reports, selected-state screenshots, and fresh actual-versus-goal comparisons with automatic feh preview.

### Changed

- Replaced historical completion claims for Deep Time neighboring navigation, linked taxon cards, and five topic tabs with current browser evidence in the live TODO.
- Recorded browser regression coverage and remaining platform/scientific limits in the component specs and handoff. Original widget/data bytes and component versions are preserved.

## [0.1.0] - 2026-10-30

### Added

- Imported the Atlas master dashboard, seven unchanged widget sources, artwork tools, assets, goal references, and historical documentation with a checksum inventory.
- Verified Shared Taxa v1.0 source integrity and restored missing original evidence archives and README.
- Added curated context, component specs, visual direction, local launch instructions, and repeatable integrity/schema/JavaScript checks.
- Added a categorized, prioritized living TODO covering all 84 historical goals, 28 issues, and 25 suggestions with stable IDs and acceptance criteria.
- Added repository SemVer, changelog, annotated-tag and commit/push batch workflow, and project consistency checks.
- Added repeatable fresh-browser actual-versus-goal comparison images with completed/pending task columns, provenance, and automatic feh opening.

### Changed

- Recorded verified imported source identities in the manifest while preserving component versions, scientific records, and historical release entries.
- Made task/spec/changelog synchronization and Atlas visual evidence required parts of every relevant batch.

## Earlier unversioned history

- `f9f88dc`: initial migration scaffold. No earlier repository release tags existed. Imported component release histories remain in their original HTML and documentation.

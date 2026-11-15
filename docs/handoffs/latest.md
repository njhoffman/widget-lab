# Minerva development handoff — repository 0.4.4

Date: 2026-11-14 (America/Chicago). User requested moving management to
`nicholas@minerva:~/git/widget-lab`. Base: `eb67481`, annotated tag `v0.4.3`.
This is a documentation/transfer batch; widget bytes, component versions,
scientific records, browser storage formats, and registered evidence are unchanged.

## Start here

Work in `/home/nicholas/git/widget-lab` on Minerva, branch `main`.
Origin is `git@github.com:njhoffman/widget-lab.git`. Read, in order:

1. `project_manifest.json` (current registered sources and verification scope).
2. `AGENTS.md`, `TODO.md`, and `docs/development-workflow.md` (binding workflow).
3. `docs/context/atlas_master.md`, `shared_taxa.md`, and `quiz_master.md`.
4. `docs/decisions/` and the relevant `atlas/specs/` or `quiz/specs/` document.

Curated context accumulates historical sections: use the manifest and latest
release/handoff for current versions. Previous handoff preserved at
`docs/handoffs/2026-10-31-release-0.4.3.md`.

## Current implementation and next work

Open `atlas/current.html` for current registered builds. Imported dashboards are
historical and may point to older widgets. Current primary widgets are Deep Time
1.19.0, Brain 1.22.0, and Mythology 1.14.0. Their editable presentation sources are
under `atlas/widgets/{deep-time,brain,mythology}/src/`; use the corresponding
`tools/build_*.py` builders. Preserve imported standalone baselines and their
scientific data/control code. Do not edit generated HTML without matching source.

The last feature release refined all three primary layouts; 0.4.2 verified offline
artwork and 0.4.3 improved comparison readability. WL-006 remains in progress for
further approved visual work. No new widget implementation was selected in this
handoff. Work approved p1 scope first; proposed, triage, and needs-verification
backlog items do not authorize speculative changes. WL-026 records the Minerva
Node.js setup gap.

Shared Taxa v1.0 is verified for byte/schema integrity (90 files), not scientific
accuracy; 57 documented ambiguities remain. Preserve stable IDs, crosswalks,
curated/inferred distinctions and source ages. Quiz sources/releases are still
unverified (`null`); do not infer a Quiz v1.0 or begin speculative features.
Brain depth remains schematic/estimated, not registered volumetric anatomy.
Artwork availability does not establish rights or scientific/cultural approval.
Windows folder integration, storage/persistence, broad accessibility, and subject
review remain outside existing coverage.

## Evidence to retain

- Latest actual-versus-goal comparisons: `docs/visual-reviews/0.4.3/` (all seven).
- Registered Chrome/Linux interaction matrix: `docs/browser-tests/0.4.2/report.json`
  (45 scenarios, three widgets at 390/768/1440px).
- Registered isolated offline artwork: `docs/artwork-tests/0.4.2/report.json`
  (172 intervals, 363 tradition-specific figures, 1,070 image decodes/parity).
- Migration/source inventories and dataset reports: `docs/migration/`.

These are historical evidence with source freshness checks, not fresh Minerva
interactive/scientific results. This docs-only batch retains them under the
workflow exception for unchanged widget/goal hashes.

## Minerva environment and commands

SSH inspection found a clean `main` checkout at `eb67481`; GitHub read access works.
Python 3.12.3, pip, jsonschema, websocket-client, Chrome 157.0.8103.78, feh 3.10.1,
and just 1.59.0 are present. `just` is `/home/nicholas/.local/bin/just`, outside the
noninteractive SSH PATH. Node.js (`node`, `nodejs`, and npm) was not found on that
PATH. Atlas audit checks 1,321 imported files and 543 artwork records without
integrity errors but exits incomplete because JavaScript syntax checking needs
`node`. No system packages or shell configuration were changed by this handoff.

For a development shell:

```sh
cd ~/git/widget-lab
export PATH="$HOME/.local/bin:$PATH"
just --list
# Install/expose a supported Node.js runtime as `node`, then:
node --version
just check
```

If Python dependencies need recreating, use an isolated environment:

```sh
python3 -m venv /tmp/widget-lab-venv
/tmp/widget-lab-venv/bin/python -m pip install -r requirements-dev.txt
just python=/tmp/widget-lab-venv/bin/python check
```

`just check` audits integrity/syntax, runs unit tests, and checks release/task/saved
evidence consistency. `just build` regenerates current standalones and launch page.
Do not run historical Shared Taxa builders against published data. For app use,
Node.js is unnecessary; serve the current HTML with:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory atlas
```

Open `http://localhost:8765/current.html` on Minerva. From another computer, use
`ssh -N -L 8765:127.0.0.1:8765 nicholas@minerva` while that server is running, then
open the same URL locally. No server is left running by this handoff.

For future widget batches, select the new VERSION before fresh full browser and
comparison capture. `just browser-test`, `just artwork-test` (when sources/assets
change), and `just compare --widgets ...` write versioned evidence; do not overwrite
old evidence. Comparison capture must open PNGs in feh; use `--no-open` only for
headless verification and disclose unavailable desktop viewing.

## Transfer boundaries and release rules

Git is the transfer mechanism: this release is pushed atomically to origin and
Minerva is updated by fast-forward only after checking for local changes. Do not
copy `.local/`, `incoming/`, raw ChatGPT exports/transcripts, credentials, SSH keys,
Codex sessions, or unrelated personal configuration. All required curated project
context is tracked. No browser profiles were transferred: existing localStorage,
IndexedDB, and user progress on another computer do not move with Git. Any desired
personal state transfer needs a separate explicit export/import task.

The repository authorizes each completed batch to update TODO/changelogs/manifest/
handoff, run checks, bump VERSION once, review staged diff, commit, create an
annotated SemVer tag, and atomically push commit/tag. Root repository version is
separate from component versions. No force pushes, tag rewrites, deployment, source
deletion, or GitHub Release publishing is included. Tool sandbox approvals may
still apply. No tool permissions or sessions are assumed to transfer to Minerva.

## Ready-to-use next-agent prompt

> Continue managing Widget Lab in ~/git/widget-lab on Minerva. Read
> project_manifest.json first, then AGENTS.md, TODO.md, docs/handoffs/latest.md,
> docs/development-workflow.md, curated context/decisions and relevant specs.
> Verify git status and release/tag before changes. The handoff is repository
> 0.4.4; widgets/evidence remain at the versions registered in the manifest.
> Check WL-026: expose ~/.local/bin on PATH and provide Node.js before expecting
> just check to pass. Preserve original scientific sources, stable IDs/storage,
> historical changelogs and approval boundaries. Use TODO as the live backlog;
> agree on the next approved batch before implementing new features. Finish
> authorized batches with checks, synchronized docs, one SemVer bump, staged
> review, commit, annotated tag and atomic push. Do not inspect private imports.

## Batch audit and validation

Task: WL-025; environment finding: WL-026. No specification changes (visual direction
remains r6; primary component specs retain their existing revisions).
Changed files: VERSION, project_manifest.json (repository version only), TODO.md,
CHANGELOG.md, this handoff, and the archived 0.4.3 handoff.
Validation on 2026-11-14:

- Source computer: `just check` passes (90 dataset files, 15 schemas, 1,321
  imported files, 543 artwork records, 62 scripts across 18 HTML files,
  all 16 unit tests, and release/task/registered-evidence checks).
- Minerva at the unchanged 0.4.3 application baseline: migration audit passes,
  all 16 unit tests pass, and project/evidence consistency passes. Atlas audit
  returns incomplete solely because Node.js is unavailable; no integrity errors.
- GitHub read access from Minerva succeeds. Final release delivery uses
  fast-forward-only synchronization to annotated `v0.4.4`; the closing agent
  verifies matching commit/tag, clean status and 0.4.4 project consistency and
  reports the actual outcome in the final response.

No fresh browser run, artwork decode run, comparison capture, or feh launch was
needed for this documentation-only change. Historical screenshots are retained
and not presented as fresh. WL-026 remains open; a complete Minerva `just check`
is not claimed.

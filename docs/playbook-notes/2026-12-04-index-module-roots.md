# 2026-12-04: Playbook index module roots

## WHAT
- Add `index.moduleRoots` and `index.testRoots` to `playbook.config.json` (config only; no code, workflow or ignore-file change).
- `moduleRoots`: `apps/*`, `ops/*`, `packages/atlas-contracts`, `schemas`.
- `testRoots`: `tests`.

## WHY
- Playbook's default module detection looks at `src/*` and workspace packages. ATLAS has neither, so `playbook index` reported 0 modules and `playbook doctor` kept the `no repo index` warnings. Playbook PR #82 (merged `b353ccf6`) added the opt-in keys for this layout.
- Each root and why it is in:
  - `apps/*`: one folder (`twitch-extension`, 2 JavaScript files). Cheap, and a future app is picked up automatically.
  - `ops/*`: the real code of the control plane, 14 folders (`atlas`, `backup`, `bootstrap`, `codex`, `cortex`, `doctor`, `events`, `knowledge`, `memory`, `playbooks`, `scripts`, `stack`, `validation`, `workflows`). A wildcard is right here because every folder under `ops/` is a code area. The loose file `ops/_atlas.py` is not a folder and is not a module.
  - `packages/atlas-contracts`: the only package with source (JavaScript and TypeScript, 83 tracked files). Named literally on purpose: the other folders under `packages/` (`bundles`, `patches`, `prebuilt`, `releases`, `snapshots`) are artifact buckets holding exports and patches, not code, so `packages/*` would make five false modules.
  - `schemas`: the JSON schemas that the contracts and the Python validators read. 93 tracked data files and no code, but a schema edit is a real change surface, so `graph impact` and digests should resolve it to an owner.
- Left out on purpose: `docs/` (hundreds of records, not a module; Playbook's docs hints already search it), `data/`, `branding/` (static assets), `tests/` as a module (it is the test tree, see `testRoots`), `runtime/`, `repos/`, `tmp/` (ignored by `.playbookignore`).
- `testRoots: ["tests"]` has a real but small mapping: `tests/validation/` is the test folder for `ops/validation`, and `ops/atlas/tests` is found by Playbook's default check. The 199 files directly under `tests/` are flat (`tests/test_*.py`, a few `.mjs`) and Playbook does not map flat files to modules, so most modules still show `tests_present: false`. That is a tool limit, not a statement that those modules have no tests.

## Rule
- A module is a folder named in `index.moduleRoots`; add a root here when a new top-level code folder appears. Do not use `packages/*` or `**` (`**` is rejected by the engine; `packages/*` would add the artifact buckets).
- `index.moduleRoots` replaces default module detection (`src/*`, workspace). ATLAS has neither, so nothing is lost.
- Keep generated or bulky non-code folders in `.playbookignore`, not in `moduleRoots`.

## Honest limits
- ATLAS is mostly Python (518 tracked `.py` files against 68 JavaScript and TypeScript files). Playbook builds import edges only from JavaScript and TypeScript relative specifiers, so Python imports produce no edges.
- The real graph is therefore thin: 17 modules and 1 edge (`atlas` depends on `atlas-contracts`). `query impact` for the 16 other modules shows no dependencies and no dependents. Treat the index as an ownership map (which folder owns which file, digests, test presence), not as a dependency graph of the system.

## Evidence
- `playbook index` (runtime built at `b353ccf6`) in a clean worktree off `origin/main` `8d29e288` with this config: 17 modules, 1 edge. Without the key it found 0 modules.
- `playbook query impact`:
  - `atlas-contracts`: path `packages/atlas-contracts`, 83 files, direct dependents `[atlas]`.
  - `atlas`: path `ops/atlas`, 296 files, dependencies `[atlas-contracts]`, dependents `[]`.
  - `memory`: path `ops/memory`, 5 files, no edges (Python only).
- `playbook graph impact packages/atlas-contracts/scripts/validate-artifact.mjs`: resolves to `atlas-contracts`, dependent `atlas` at depth 1.
- `playbook query tests`: `atlas` and `validation` are `tests_present: true`; the other 15 are false (see the flat-tests limit above).
- `playbook doctor --json`: before the index, 6 warnings (`repo-index.missing`, `risk.skipped.repo-index-missing`, `artifact.schema-versioning`, `memory-artifacts-missing`, and two `archive-name` docs warnings). After: 3 warnings. The three index-related ones are gone and the repo index shows as present, with one info line per module. Still open: `memory-artifacts-missing` (needs `.playbook/memory`, local state) and the two `docs/archive` file-name warnings, which this change does not touch.
- `playbook verify --json` through the runtime: `ok: true`, no findings.
- Pin compatibility (the important risk): CI runs the released v0.76.0 engine, which predates `index.moduleRoots`. Installed with `ops/scripts/playbook/playbook-runtime.mjs --install-official-fallback` using the tarball URL and SHA-256 read from `.github/workflows/playbook-verify.yml` (hash verified by the bridge) into an empty scratch folder, then `verify --json` through the bridge with `PLAYBOOK_BIN`, as the workflow does: `ok: true`, no findings, with the new `index` block present. The v0.76.0 engine does not reject or react to the key (`verify` never reads it).
- `.playbook/` stays ignored; tracked changes are `playbook.config.json` and this note.

## Status
- ON for `playbook index`, `query`, `graph impact`, `doctor` with a Playbook runtime built at `b353ccf6` or newer.
- Advisory and non-blocking: the CI job stays pinned to v0.76.0, which does not use these keys, so CI behavior is unchanged. Moving the pin to a release that reads them needs a Playbook release, which needs Zac's yes.
- Re-check when: a new top-level code folder is added, or when Playbook gains Python import edges.

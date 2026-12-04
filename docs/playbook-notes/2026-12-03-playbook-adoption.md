# 2026-12-03: Playbook adoption (config + CI only)

## WHAT
- Add `playbook.config.json` and `.playbookignore` at the repo root; add `.playbook/` to `.gitignore` (generated runtime state).
- Add a separate workflow, `.github/workflows/playbook-verify.yml`, with one job that runs `playbook verify` from the released v0.76.0 tarball, refused unless its SHA-256 matches. The runtime bridge is a verbatim copy of the one in fawxzzy-fitness, stored at `ops/scripts/playbook/playbook-runtime.mjs`.
- Record that the Playbook freeze was lifted on 2026-12-03 (`docs/atlas-book/INDEX.md`, one table row, no line shift).

## WHY
- ATLAS had no Playbook config, no CI job and no scan scope, so `playbook doctor` reported `config-missing` and `missing-playbookignore` and the adoption matrix row was `missing`.
- Zac lifted the freeze on 2026-12-03 with this scope: ATLAS adoption, Playbook engine changes, Claude-side wiring. A Playbook release, tag or publish, and any rule that blocks or edits, still need his yes (this PR adds one blocking rule, `generatedFilesInSync`, as part of the adoption he approved; it is listed below so he can veto it).

## Rule matrix

### `generatedFilesInSync`: ON for the project-board owner exports only
- Rule: when a changed file matches `inputs` and no changed file matches `outputs`, verify fails.
- Pair: inputs `docs/registry/ATLAS-FULL-SYSTEM-REEVALUATION-LANES.json`, `docs/atlas-book/02-lanes-and-markers.md`, `docs/registry/ATLAS-RUNTIME-PLACEMENT-REGISTRY.v1.json` -> outputs `docs/registry/project-board-owner-exports/{atlas,cortex}.project-board.owner-export.v1.json`; regenerate: `python ops/atlas/project_board_owner_export.py`.
- Evidence: the exporter has a real `--check` mode (`python ops/atlas/project_board_owner_export.py --check`, exit 0 on a clean `origin/main` checkout with no `repos/`). The export's `source_revision` is a sha256 of the normalized bytes of exactly these three data inputs. The exporter script itself is NOT an input (review finding on the first revision): a comment-only edit to it changes no output byte, so regeneration is byte-identical and a script-as-input rule would fail verify with no honest fix. A script edit that does change the output is caught by the separate CI step `python ops/atlas/project_board_owner_export.py --check` (see CI), which compares the committed exports to a fresh regeneration. The schema and `ops/validation/runtime_placement_contract.py` are also left out: they only validate and never change the output bytes.
- Limit of the rule: it proves only that SOME output file changed alongside a data input, not that the outputs are right. The `--check` step closes that gap.
- Status: ON.

### `generatedFilesInSync`: OFF for `stack.lock.yaml` (+ `lock_digest`)
- Reason: `ops/stack/generate_lockfile.py` has no `--check` mode, and its output comes from the live git state of the child repos under `repos/` (untracked, absent in CI), not from committed inputs. Re-pin PRs (for example #228) legitimately change `stack.lock.yaml` with no `stack.yaml` change, so an inputs-to-output rule would fail falsely.
- Re-check when: the generator gains a check mode that works from committed inputs.
- Status: OFF.

### `generatedFilesInSync`: OFF for `docs/registry/STACK-REPO-INVENTORY.json` and `docs/audits/STACK-REPO-INVENTORY.md`
- Reason: `ops/stack/export_repo_inventory.py` has no `--check` mode and no render-only mode. The one command rewrites the JSON and the Markdown together from live `repos/` state, so there is no honest regenerate command for a JSON-to-Markdown pair. The inventory is not derived from `stack.lock.yaml` alone either (scoped lock refreshes leave rows stale on purpose, see #228).
- Re-check when: a `--check` or `--render-only` flag exists (the Markdown is already a pure function of the JSON, `render_repo_inventory_markdown`).
- Status: OFF.

### `migrationsAppendOnly`: OFF
- Reason: there is no `supabase/` folder and no `*.sql` or migrations folder tracked on `origin/main`, so the rule has nothing to guard. Fitness and Web run it ON for `supabase/migrations/**/*.sql`.
- Re-check when: migrations are ever added to this repo.
- Status: OFF.

### `requireNotesOnChanges`: OFF
- Reason: ATLAS merged 0 PRs in the 14 days before 2026-12-03 (last merge 2026-11-15, #237) and is a documentation/control repo with its own durable records (receipts, Book closeouts, board registry). A notes rule would add a second paper trail to every docs PR. The rule is not defaulted on either: the config sets it to an empty list, because Playbook's built-in default (`src/**`, `app/**`, `server/**`, `supabase/**`) would otherwise apply.
- Re-check when: code-changing PRs become frequent or notes-missing becomes a repeated first-push failure. This note itself follows the one-file-per-change convention.
- Status: OFF.

### `requireTestRegistration`: OFF
- Reason: 243 test files (python `unittest` and node `*.test.mjs`) are tracked under `tests/`, `ops/atlas/` and `ops/atlas/tests/`, but only 32 are named in any workflow. The workflows are path-filtered per topic and the rest are run by `python -m unittest` discovery or `validate_stack`. A registry rule would fire on most new test files and could only be satisfied by inventing a registration, or by a `covered` glob wide enough to make the rule meaningless.
- Re-check when: CI runs tests by discovery of a single entry point, or the registered/unregistered split is cleaned up.
- Status: OFF.

## Other config choices
- `verify.local.enabled` is `false`: ATLAS has no `verify:local` script and no root `package.json`.
- `analyze.detectors` is empty (the default detectors are nextjs/supabase/tailwind, none of which apply) and `verify.policy.rules` is empty (the default `protected-doc.governance` needs `docs/PROJECT_GOVERNANCE.md`, which does not exist here).
- `.playbookignore`: the `.git/` suggestion from `playbook ignore suggest` plus `node_modules/` and local caches, and the top-level folders `/repos/`, `/runtime/`, `/tmp/`, `/worktrees/`, `/recovery-snapshots/`, `/output/`, `/archive/`, `/secrets/`. The folders are anchored with a leading slash so they match only at the repo root: an unanchored `archive/` also hid the three tracked files under `docs/archive/`. The five `docs/ops/TMP-*.md` suggestions are NOT ignored: they are tracked documents that the suggester flagged only because of the "TMP" in their names (`review-first`, class unknown).

## CI
- Workflow `Playbook Verify`, job `playbook-verify`: `permissions: contents: read`, no secrets, no path filter (so it reports on every pull request), `fetch-depth: 0` so verify can diff against `origin/main`.
- The tarball URL and SHA-256 are copied from fawxzzy-fitness (`scripts/playbook-runtime.mjs`, `.github/workflows/ci.yml`), not typed.
- Deviation, on purpose: ATLAS has no root `package.json`, which the copied bridge reads when it resolves the CLI by itself (it fails with `ENOENT ... package.json`). The job therefore passes the installed CLI through the bridge's own `PLAYBOOK_BIN` override. The bridge file is unchanged.
- Second job in the same workflow, `owner-export-check` ("Owner exports match regeneration"): `permissions: contents: read`, no secrets, `actions/checkout@v4` and `actions/setup-python@v5` (Python 3.12, as in the other ATLAS workflows), no extra installs, runs `python ops/atlas/project_board_owner_export.py --check`. No path filter and no `continue-on-error`, so it cannot pass vacuously.
- Both jobs are ADVISORY. The `main-governance` ruleset requires only `validate` (from the Creation OS Knowledge Candidates workflow), so nothing blocks a merge on either job until Zac separately makes one of them a required check. That ruleset change is his decision and is not part of this PR.

## Evidence
- `playbook verify --json` run through the bridge with the v0.76.0 tarball: `ok: true`, no findings.
- For the one active pair, simulated in a scratch branch: a data input changed alone fails, input plus output passes, output alone passes (the rule only looks at inputs without outputs).
- Revision 2 (after review HOLD): a comment-only edit to the exporter script now passes verify; a marker-book edit fails verify unless both owner exports change; `--check` exits 0 on a clean checkout.
- Source proof only: this is not adoption, deployment or acceptance evidence.

## Status
Source-prepared in a pull request; not merged. The Playbook job is ADVISORY: `main-governance` requires only `validate`, so nothing blocks a merge until Zac makes it a required check. A required-check ruleset, the Playbook adoption export and any further rule remain separate steps.

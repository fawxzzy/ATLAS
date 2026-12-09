# 2026-12-09: Playbook pin moved to v0.79.0

## WHAT
- `.github/workflows/playbook-verify.yml`: the tarball URL and SHA-256 now name the released `v0.79.0` asset (was `v0.76.0`).
- `ops/scripts/playbook/playbook-runtime.mjs`: `DEFAULT_PLAYBOOK_VERSION` and `DEFAULT_OFFICIAL_FALLBACK_SHA256` match the workflow.
- The verify job is renamed from `Playbook verify (v0.76.0)` to `Playbook verify (pinned)`.
- No change to `playbook.config.json` or `.playbookignore`.

## WHY
- v0.79.0 is the first release since v0.76.0. It carries the `index.moduleRoots` support ATLAS already configures (the v0.76.0 engine ignored the key), the stricter verify config checks, and the line-ending-safe release and changelog reads.
- The job name is a required check in the `main-governance` ruleset, matched by name. With the version in the name, every re-pin would need a ruleset edit in the same step, and a missed edit blocks every pull request with a check that never reports. A name without the version makes the next re-pin a two-value change.

## Rule
- A re-pin changes the tarball URL and hash in the workflow and the two defaults in the bridge, together, with the hash taken from the downloaded release asset (never typed).
- Do not put a version, date or other moving value in the name of a job that a ruleset requires.

## Failure Mode
- Renaming a required job without changing the ruleset: the old name never reports, the pull request stays blocked as "expected", and nothing fails loudly.
- An uncommitted edit to a generated-file input does not trip `generatedFilesInSync`: the rule reads the committed diff against the base. Prove a rule with a committed change, not a working-tree edit.

## Decision
- The ruleset's required check is changed from `Playbook verify (v0.76.0)` to `Playbook verify (pinned)` once this pull request's checks are green, and before the merge. This is an owner-side step outside the repository; the previous ruleset body is kept as the rollback.

## Behaviour changes in v0.79.0, checked against this repo
- Unknown or out-of-phase `--rule` id now fails: not used here (the workflow and the bridge pass no `--rule`).
- Wrong-type rule or policy config now fails with `config.invalid`: every rule value in `playbook.config.json` is an array and `verify.policy.rules` is an array; verify passes.
- Globs with a leading `/`, `./` or a backslash are normalised: the `generatedFilesInSync` inputs and outputs are plain relative paths; no change.
- A line-ending-only changelog change no longer counts as updated: no changelog rule is on here.
- `index` output: still 17 modules with the configured `index.moduleRoots`.

## Evidence
- Tarball: 1493286 bytes, SHA-256 verified by the bridge during `--install-official-fallback` into an empty folder; the installed CLI prints `0.79.0`.
- `verify --json` through the bridge with `PLAYBOOK_BIN`, as the workflow runs it, on this branch: exit 0, `ok: true`, 0 findings.
- Negative check on a throwaway local commit, never pushed (an input of the owner-export rule changed, outputs not regenerated): `verify --json` exit 3, `ok: false`, one `generatedFilesInSync` finding. The same edit left uncommitted passed (exit 0), which is the failure mode above.

## Status
- ON once merged: the required check runs the v0.79.0 engine.
- Re-check when: the next Playbook release, or a new rule is switched on in `playbook.config.json`.

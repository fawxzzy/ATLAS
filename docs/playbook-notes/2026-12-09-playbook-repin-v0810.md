# 2026-12-09: Playbook pin moved to v0.81.0

## WHAT
- `.github/workflows/playbook-verify.yml`: the tarball URL and SHA-256 now name the released `v0.81.0` asset (was `v0.79.0`).
- `ops/scripts/playbook/playbook-runtime.mjs`: `DEFAULT_PLAYBOOK_VERSION` and `DEFAULT_OFFICIAL_FALLBACK_SHA256` match the workflow.
- No change to the job name (`Playbook verify (pinned)`), `playbook.config.json` or `.playbookignore`.

## WHY
- v0.79.0 was the previous pin. v0.80.0 was never released (source only), so v0.81.0 is the next release to adopt.

## Rule
- A re-pin changes the tarball URL and hash in the workflow and the two defaults in the bridge, together, with the hash taken from the release asset (never typed).

## Pattern
- Because the required job name has no version in it, a re-pin is a four-value change and needs no ruleset edit.

## Failure Mode
- Writing a version that was never released (v0.80.0) as a pin: the download 404s in CI and the required check fails.

## Decision
- Pin v0.81.0 with the hash GitHub reports for the asset; no owner-side ruleset step is needed.

## Behaviour changes in v0.81.0, checked against this repo
- Unknown id in `verify.policy.rules` is `config.invalid`: `verify.policy.rules` is an empty array here; verify passes.
- Exclude globs normalised and `.playbookignore` leading `/` anchors to the repo root: the `generatedFilesInSync` paths are plain relative paths; `.playbookignore` entries were not changed; verify passes.
- Release governance fails closed with managed changelog markers: not applicable, `docs/CHANGELOG.md` does not exist.
- Global `--format` / `--out` before the command and `--out` for `deps`, `explain`, `ask`, `graph`: not applicable, the workflow and the bridge pass neither flag.
- `playbook commit` passes no Playbook flags to git: not applicable, not used here.
- `memory candidates` hides promoted candidates: not applicable, not used here.

## Evidence
- Tarball: 1519485 bytes, SHA-256 verified by the bridge during `--install-official-fallback` into an empty folder; the installed CLI prints `0.81.0`.
- `verify --json` through the bridge with `PLAYBOOK_BIN`, as the workflow runs it, on this branch: exit 0, `ok: true`, 0 findings.

## Status
- ON once merged: the required check runs the v0.81.0 engine.
- Re-check when: the next Playbook release, or a new rule is switched on in `playbook.config.json`.

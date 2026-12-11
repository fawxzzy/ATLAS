# 2026-12-11: Playbook pin moved to v0.82.0

## WHAT
- `.github/workflows/playbook-verify.yml`: the tarball URL and SHA-256 now name the released `v0.82.0` asset (was `v0.81.0`); SHA-256 `57b5afe6fa87a1ad5e132644ea61b38c53c976de33485afa5e4e86800fa060df`, equal to the digest GitHub reports for `playbook-cli-0.82.0.tgz`.
- `ops/scripts/playbook/playbook-runtime.mjs`: `DEFAULT_PLAYBOOK_VERSION` and `DEFAULT_OFFICIAL_FALLBACK_SHA256` match the workflow.
- No change to the job name (`Playbook verify (pinned)`), `playbook.config.json` or `.playbookignore`.

## WHY
- v0.82.0 (tag on Playbook `main` `9eca8e8f`, PR #87) is the current release. It honours `--out` per command or rejects it (exit 1) for commands and subcommands that write no artifact (`session show|pin|resume|clear|cleanup`, `changelog validate|append`, `learn doctrine`, `commit`, and every command outside the CLI's `--out` list), writes `--out` files as an artifact envelope, reads value options given before a subcommand, and warns `verify.policy.rules.no-hook` under `verify --policy`.
- This repo calls the CLI only as `verify` (no `--out`, no `--policy`), so none of these changes its result. The local v0.82.0 build ran `verify --json` on this tree before the tag: exit 0, 0 failures.

## Rule
- A re-pin changes the tarball URL and hash in the workflow and the two defaults in the bridge, together, with the hash read from the downloaded release asset (never typed).

## Pattern
- Before tagging a release that rejects a flag, search every consumer workflow, action and script for callers of that flag.

## Failure Mode
- A release that starts rejecting a flag breaks any CI step that still passes it (Playbook's own `test-triage --out` step was caught in review of PR #87 before merge).

## Decision
- Pin v0.82.0 only. Tooling pin; no runtime behaviour change in this repo, no deploy.

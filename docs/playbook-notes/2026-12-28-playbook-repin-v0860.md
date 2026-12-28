# 2026-12-28: Playbook pin moved to v0.86.0

## WHAT
- Pinned Playbook CLI is now v0.86.0 (SHA-256 `150036fc2e019b7f678d672b41042a1cabfd0e12937809b3318ecd52a7f0155d`, hashed from the downloaded release asset (1540357 bytes) and equal to the digest GitHub reports).
- `ops/scripts/playbook/playbook-runtime.mjs`: DEFAULT_PLAYBOOK_VERSION and DEFAULT_OFFICIAL_FALLBACK_SHA256 (tarball URL and package spec derive from the version)
- `.github/workflows/playbook-verify.yml`: PLAYBOOK_OFFICIAL_FALLBACK_SPEC and PLAYBOOK_OFFICIAL_FALLBACK_SHA256 env of the verify job

## WHY
- Adds emulation-receipt.v1 + opt-in requireEmulationHarness requireReceipt (PR #106); requireEmulationHarness rule (PR #105); prepush deps hint (#104). No behaviour change unless a repo opts in.

## Rule
- A re-pin changes the version, the tarball URL and the SHA-256 together, in every file that carries them, with the hash read from the release asset (never typed).

## Pattern
- Before a release that rejects or changes a flag, search every consumer workflow and script for callers of it.

## Failure Mode
- A pin changed in only one of the runtime script, its test and the CI workflow makes local verify and CI validate different Playbook builds.

## Decision
- Pin v0.86.0 only. Tooling pin; no runtime behaviour change in this repo, no deploy.

## Evidence
- this pull request's Playbook verify job and local `PLAYBOOK_BIN=<worktree>/.playbook/runtime/node_modules/.bin/playbook node ops/scripts/playbook/playbook-runtime.mjs verify` on the pinned v0.86.0 build (the runtime downloads the tarball and checks the SHA-256).

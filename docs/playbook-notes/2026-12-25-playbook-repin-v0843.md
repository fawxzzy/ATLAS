# 2026-12-25: Playbook pin moved to v0.84.3

## WHAT
- Pinned Playbook CLI is now v0.84.3 (SHA-256 `20e52933337a0ec53aa60f9cb5ef9fe24d6c09e1875cf7e4f1b195a99ca04028`, hashed from the downloaded release asset (1528654 bytes) and equal to the digest GitHub reports).
- `ops/scripts/playbook/playbook-runtime.mjs`: DEFAULT_PLAYBOOK_VERSION and DEFAULT_OFFICIAL_FALLBACK_SHA256 (tarball URL and package spec derive from the version)
- `.github/workflows/playbook-verify.yml`: PLAYBOOK_OFFICIAL_FALLBACK_SPEC and PLAYBOOK_OFFICIAL_FALLBACK_SHA256 env of the verify job

## WHY
- Re-pin to the v0.84.3 release (source of main de47df07: v0.83 lanes, doctor/help/ask fixes, learning-loop closure); GitHub release only, no npm.

## Rule
- A re-pin changes the version, the tarball URL and the SHA-256 together, in every file that carries them, with the hash read from the release asset (never typed).

## Pattern
- Before a release that rejects or changes a flag, search every consumer workflow and script for callers of it.

## Failure Mode
- A pin changed in only one of the runtime script, its test and the CI workflow makes local verify and CI validate different Playbook builds.

## Decision
- Pin v0.84.3 only. Tooling pin; no runtime behaviour change in this repo, no deploy.

## Evidence
- this pull request's Playbook verify job and local `PLAYBOOK_BIN=<worktree>/.playbook/runtime/node_modules/.bin/playbook node ops/scripts/playbook/playbook-runtime.mjs verify` on the pinned v0.84.3 build (the runtime downloads the tarball and checks the SHA-256).

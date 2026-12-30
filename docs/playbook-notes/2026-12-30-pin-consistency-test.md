# 2026-12-30: pin-consistency test for the Playbook pin trio

## WHAT
- `tests/playbook_pin_consistency.test.mjs` reads version, URL and SHA-256 from `ops/scripts/playbook/playbook-runtime.mjs` and from every workflow carrying the pin env, and fails with file:line and both values when they differ or when no workflow carries the pin.
- `.github/workflows/playbook-verify.yml` runs it (`node --test`) in the `playbook-verify` job, which has no path filter, so it runs on every pull request.

## WHY
- A pin changed in only one of the runtime script and the workflow makes local verify and CI validate different Playbook builds.

## Rule
- The test holds no pin literal; a re-pin edits the two files only. `PLAYBOOK_PIN_ROOT` points it at a scratch copy for mutation proofs.

## Pattern
- A guard test is only real if a CI step names it: the step is added in the same PR.

## Failure Mode
- A consistency test no workflow runs passes vacuously.

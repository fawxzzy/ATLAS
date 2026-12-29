# 2026-12-29: Playbook pin moved to v0.90.0 and ATLAS joined (spec step 4)

## WHAT
- Pinned Playbook CLI is now v0.90.0 (SHA-256 `662ff2db7a7214e9b4642a7a7759cbe0cf841515ba9111358dc28c9b38782100`, equal to the digest GitHub reports for `playbook-cli-0.90.0.tgz` and to `sha256sum` of the downloaded asset).
- `ops/scripts/playbook/playbook-runtime.mjs`: DEFAULT_PLAYBOOK_VERSION and DEFAULT_OFFICIAL_FALLBACK_SHA256.
- `.github/workflows/playbook-verify.yml`: PLAYBOOK_OFFICIAL_FALLBACK_SPEC and PLAYBOOK_OFFICIAL_FALLBACK_SHA256 (job names unchanged).
- `playbook join --write` (0.90.0): `playbook.config.json` gains `verify.rules.requireAgentEntry`; `AGENTS.md` gains the block between the PLAYBOOK:AGENT_ENTRY markers (32 lines appended, no existing line changed).

## WHY
- Spec step 4: ATLAS joins the agent-entry contract so agents are told to run verify before a PR.

## Rule
- A re-pin changes the version, the tarball URL and the SHA-256 together in every file that carries them, with the hash read from the release asset.

## Pattern
- Generated blocks (agent entry) are changed only by `playbook join --write`, never by hand.

## Failure Mode
- A join stub that points at files that do not exist (the emulation manifest in a repo with no UI) reads as a claim that a harness exists.

## Decision
- `docs/emulation-harness.json` stub from join was NOT committed: ATLAS has no UI or harness and the stub names nonexistent paths; it is not enforced and `join --check` exits 0 without it. The rendered AGENTS.md block already says the receipt is not enforced yet.

## Evidence
- `playbook join --check` exit 0 and `playbook verify --json` ok on the pinned 0.90.0 build.

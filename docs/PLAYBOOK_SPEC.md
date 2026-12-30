# Playbook spec (single source of truth)

Status: current. Written 2026-12-28. Owner: the stack owner. Every session that plans or builds Playbook work reads this first.
Scope: the Playbook product (`fawxzzy/playbook`), its wiring into the stack repos, and the Claude-side tooling that feeds it.
Rule for conflicts: where an older doc disagrees with this one, this one wins; section 6 lists what it replaces.
Evidence order: Git/GitHub > release asset > ledger/closeout > older docs. Anything not checked against `origin/main` or live GitHub is marked UNVERIFIED.

## 1. Purpose

Playbook is a deterministic repo runtime and trust layer: `verify -> plan -> apply -> verify`, repo-local state in `.playbook/`, consumers pin a GitHub release tarball by SHA-256.
Its center, from 2026-12-28 on, is a **pattern recognition engine**: all work data goes in, recurring patterns come out, they are fed back to Claude and any other agent, and the effect is measured.
Show a working, measured loop (data in, pattern found, change made, result checked), not more design docs.

### 1.1 The loop

| Stage | What it does | Where it lives | Real today? |
|---|---|---|---|
| Inputs | Gate blocks, CI failures, CI causes, PLAYBOOK_NOTES, closeout lessons, ledgers, session signals, fix commits, memory feedback, review findings, emulation receipts | Claude-side writer `~/.claude/scripts/work-events.mjs` (built 2026-12-28) | Yes for 10 input sources (plus `loop` meta rows); review findings and emulation receipts have 0 rows |
| Contract | One JSONL row per event: `schema, ts, repo, source, kind, key, detail, ref` (`work-event.v1`) | `docs/PATTERN_ENGINE.md` in the Playbook repo (#109) | Yes |
| Detection | Cluster by `key` (failure class), rank by distinct sources then count, rate per PR; deterministic (`now` = newest event) | Playbook `packages/engine/src/patterns/workEvents.ts` + CLI `playbook patterns` (#109); Claude-side `work-events-lib.cjs` | Yes, two implementations (see 4.2) |
| Feedback to Claude | Session brief line "work patterns, last 30 days" (top 3 per repo) | `~/.claude/boot.js` | Yes |
| Feedback as rules | Tier-1 auto reminders: a class with 5+ hits from 2+ sources in 30 days gets an expiring text reminder | `~/.claude/skills/playbook/reminders.cjs` (`auto-pattern-*`) | Yes |
| Feedback to any agent | Top patterns in lane-worker / reviewer briefs and in the `AGENTS.md` agent-entry block | `topPatternsForBrief` in the engine; brief templates | No: built in the engine, not wired into any brief |
| Measurement | Per admitted change: rate per PR in the 14 days after vs the 30 days before; down 30%+ renews, anything else expires; one `loop-result` row each | `work-events.mjs judge`; `playbook patterns --judge` | Yes: 3 judgements so far (section 7) |

### 1.2 What the engine is not
- Not an authority. It proposes; promotion of anything that blocks or edits needs the owner's yes (section 5, hard stops).
- Not a memory store. Durable rules stay where section 2 puts them.
- Not causal proof. A per-PR drop after a reminder is a signal with small numbers, not evidence that the reminder caused it.

### 1.3 Commands (what to run)

| Need | Command | Side |
|---|---|---|
| Top recurring classes, all repos or one | `node ~/.claude/scripts/work-events.mjs patterns [--days 30] [--repo R] [--json]` | Claude |
| Add one event by hand (e.g. a review finding) | `node ~/.claude/scripts/work-events.mjs add --source S --kind K --repo R --ref REF [--key CLASS] --detail "..."` | Claude |
| Re-read every existing source once (idempotent) | `node ~/.claude/scripts/work-events.mjs backfill [--gh]` | Claude |
| Judge every tier-1 reminder (writes `loop-result` rows, never edits the reminder store) | `node ~/.claude/scripts/work-events.mjs judge [--dry]` | Claude |
| The session-brief line | `node ~/.claude/scripts/work-events.mjs brief [--repo R]` | Claude |
| Same engine from the product (released in v0.90.0) | `playbook patterns [--events F] [--days 60] [--repo R] [--now ISO] [--judge] [--json]` | Playbook |
| Repo gate | the repo's pinned `playbook verify` (each repo's bridge script) | Playbook |
| Join a repo (released in v0.90.0) | `playbook join [--write | --check] [--json]` | Playbook |

Kill switches: `WORK_EVENTS_OFF=1` (no log writes), `PR_WATCH_NO_CI_FEED=1` (no CI-red rows; used by tests to stop log pollution).

### 1.4 Known limits (2026-12-28)
- The per-PR denominator comes from `~/.claude/state/playbook-pr-paths.json`; `pr-merged` rows are not emitted yet, so the denominator is thin for some repos.
- The #109 prototype run judged the four notes-cause reminders admitted 2026-12-09: all four "expire (not dropped)".
- No organic (non-subagent) use of the CLI's ask/explain/doctor/query/graph/learn/plan/apply: 72 of 74 counter rows came from subagents (value audit, 2026-12-28).

## 2. Boundaries

### 2.1 Who owns what

| Layer | Owns | Must not own |
|---|---|---|
| Playbook (`fawxzzy/playbook`, public, MIT) | Repo-local verify rules, plan/apply, `work-event.v1` contract, pattern engine, `join`, emulation manifest and receipt contracts, doctrine (promoted cross-repo rules) | Stack-wide truth, admission, leases, deploys, product proof, runtime hosting. "Playbook should not encapsulate Atlas" (atlas-book/19) |
| ATLAS (this repo, public) | Stack truth, identity, authority, admission, receipts (`atlas.execution-receipt.v2`), owner exports, this spec | Playbook product code or roadmap (`docs/PLAYBOOK_PRODUCT_ROADMAP.md` is an ownership pointer) |
| CORTEX | Read-only advisory | Execution authority |
| Claude side (`~/.claude`, local, not in any repo) | The live work-event log, writers, PR gate, PR watch, reminders, admit store, digest, session brief, MCP `playbook_run` / `playbook_digest` | Anything another session cannot reproduce from Git; secrets |
| Codex | Nothing. Retired 2026-11-05; its data is read-only history | |

Boundary rules kept: no silent Playbook promotion; a Playbook plan never becomes ATLAS admission; a Playbook receipt never replaces `atlas.execution-receipt.v2`; a CORTEX recommendation never becomes execution authority.

### 2.2 Memory homes (proposed split, owner decision open, section 8)

| Home | Holds | Lifecycle |
|---|---|---|
| Work-event log (Claude side) | Raw recurring-failure evidence | Append-only, deduped on `source|ref|key` |
| Tier-1 reminders (Claude side) | Text-only, expiring lines admitted by `reminders.cjs` | Renew or expire on the judge result |
| Admit store (Claude side) | Draft lessons awaiting the owner | Owner admits or declines |
| Playbook doctrine | Promoted, cross-repo, reviewed rules | Owner-approved promotion only |
| ATLAS Engineering Memory | Enforcement of stack rules (accepted 2026-08-21) | ATLAS-owned |

### 2.3 The four meanings of "playbook"

| Meaning | Where | In scope of this spec? |
|---|---|---|
| (a) The Playbook product | `fawxzzy/playbook` | Yes |
| (b) Third-party playbook packs | `docs/playbooks`, `ops/playbooks/*.ps1`, `runtime/cortex/catalog/playbooks`, ingest pipeline | No (frozen; only a synthetic demo pack exists) |
| (c) Generic workflow docs named "playbook" | Various `docs/**` | No |
| (d) Fitness "progression playbooks" | Fitness app feature | No (product feature, unrelated) |

## 3. Connections

### 3.1 Current pins and wiring (checked 2026-12-28)

| Repo | Pin | Evidence | Wiring | Gaps |
|---|---|---|---|---|
| ATLAS | v0.86.0, SHA-256 `150036fc2e01...0f155d` | `.github/workflows/playbook-verify.yml` on `origin/main` 2c6ee26d (#245) | Required job "Playbook verify (pinned)" + "Owner exports match regeneration"; rule `generatedFilesInSync` for owner exports | No agent-entry block, no harness (none needed: no UI) |
| Mazer | v0.86.0 | Re-pin PR #956 merged 2026-12-28 (title; pin file not re-read) | Bridge script + pinned tarball + `playbook:verify` + one blocking CI job; Claude-side local gates blocking at merge since 2026-12-27 | Emulation harness not built |
| Fitness | v0.86.0 | Re-pin PR #336 merged 2026-12-28 (title) | Primary pilot: `scripts/playbook-runtime.mjs` + CI job | No emulation harness |
| FawxzzyWeb | v0.86.0 | Re-pin PR #272 merged 2026-12-28 (title) | Bridge + pinned tarball; board owner-only | No harness; verify step in `ci.yml` flagged missing by the 12-28 audit (UNVERIFIED) |
| Playbook itself | source 0.88.1 on 2026-12-28; released as v0.90.0 on 2026-12-29 | `packages/cli/package.json` on `origin/main` eda4d5ee (#111) | CI `ci`, `verify`, `demo-validate`, `security-program`, `ci-windows` (all required, ruleset `main-governance` 27286520, read live 2026-12-28); dogfoods `join` since #111 | Not in the Claude-side PR-gate repo set (owner decision) |

### 3.2 What each repo feeds the engine
Every repo id above (`mazer`, `fitness`, `web`, `atlas`, `playbook`, plus `global`) already has rows in the work-event log: mazer 469, fitness 364, playbook 279, global 200, web 174, atlas 157 (1,643 rows on 2026-12-28).

### 3.3 Re-pin procedure (all consumers, one PR per repo)
1. Release exists with asset `playbook-cli-<version>.tgz`; take its SHA-256 from the release, not from a local build.
2. Change the spec URL and SHA-256 in the CI workflow and in the bridge script together (ATLAS: `.github/workflows/playbook-verify.yml` env and the defaults in `ops/scripts/playbook/playbook-runtime.mjs`).
3. Title `chore(playbook): re-pin to v<version>`; the job name carries no version, because the ruleset matches required checks by job name.
4. Merge only on green; record the four PR numbers in section 7.

### 3.4 New project onboarding (target, after build step 3)
1. `playbook join --write` in the new repo: writes `playbook.config.json`, the `AGENTS.md` block between `PLAYBOOK:AGENT_ENTRY` markers, `docs/emulation-harness.json`, `.github/workflows/playbook-verify.yml` (`join --check` proves it stays in sync).
2. Pin the release tarball by SHA-256 in the workflow and the bridge script, in the same PR (a pin changed in only one of them makes local verify and CI disagree).
3. Add the repo to the Claude-side PR-gate repo set and to the work-event writer's repo map.
4. If the repo has UI: build the emulation harness before opting in to `requireEmulationHarness` / `requireReceipt`.

## 4. Pieces

Status: built+used / built+unused / not built. Decision: keep / cut / build next. "Used" means real runs on real work, not tests.

### 4.1 Piece table

| # | Piece | Source doc | Status | Decision | Evidence |
|---|---|---|---|---|---|
| 1 | `verify` with pinned release in CI | README, AGENTS.md | built+used | keep | ATLAS required job; 4 consumer re-pins to v0.86.0 merged 2026-12-28 |
| 2 | GitHub-release tarball + SHA-256 distribution | WIRING 2026-11-14 | built+used | keep | v0.86.0 asset `playbook-cli-0.86.0.tgz`, published 2026-12-28T20:06:14Z |
| 3 | npm distribution | PRODUCT_ROADMAP, BUSINESS_STRATEGY | not built | cut | Owner 2026-12-24: release with no npm; npm publish is a hard stop |
| 4 | Rule `requireNotesOnChanges` (PLAYBOOK_NOTES) | AGENTS.md | built+used | keep | `missing-playbook-note` is the #2 class: 74 events / 6 sources (60d, #109 run) |
| 5 | Rule `generatedFilesInSync` | README | built+used | keep | ATLAS owner-export rule in `playbook.config.json` |
| 6 | Claude-side PR gate (`pr-gate.mjs`, blocks `gh pr create` until verify passes on the exact head) | WIRING | built+used | keep | Playbook-class red CI 40 -> 0 from 2026-11-27 (value audit; confounded) |
| 7 | CI-red feed (`pr-watch.mjs` ci-first-red rows, `pr-gate stats` "Gate vs CI", `ci-red-backfill.mjs`) | value audit s5 | built+used | keep | First reading 2026-12-28: 12 catches, 1 CI red, 1 CI green, 10 no data |
| 8 | `work-event.v1` contract | PATTERN_ENGINE.md (#109) | built+used | keep | Claude-side log rows all carry `schema: work-event.v1` |
| 9 | Claude-side work-event writer + `patterns` / `judge` / `brief` | `~/.claude/scripts/work-events.mjs` | built+used | keep | 1,643 rows, 10 input sources + `loop`, 6 repo ids |
| 10 | Playbook CLI `playbook patterns [--judge]` | PATTERN_ENGINE.md (#109) | built+used | done 2026-12-29 (released v0.90.0; step 5 part 2) | Claude-side `work-events` `patterns` / `judge` / `brief` run on the pinned 0.90.0 CLI |
| 11 | Session-brief pattern line | `~/.claude/boot.js` | built+used | keep | Boot brief shows top 3 classes per repo |
| 12 | Tier-1 auto-pattern reminders + judge | `reminders.cjs` | built+used | keep | 3 `loop-result` rows, 1 baseline row |
| 13 | `topPatternsForBrief` into agent briefs | PATTERN_ENGINE.md | built+unused | build next | Not referenced by lane-worker or brief templates |
| 14 | `pr-merged` / `pr-opened` rows | PATTERN_ENGINE.md | not built | build next | 0 rows of either kind in the log |
| 15 | Review findings as work events (`reviewer-agent` source) | `agents/reviewer.md` | built+unused | build next (make it fire) | 0 rows from that source |
| 16 | `playbook join` + `requireAgentEntry` | AGENT_ENTRY.md, commands/join.md (#108) | built+used | done 2026-12-29 (v0.90.0, all 4 consumers joined) | Released in v0.90.0; dogfooded in the Playbook repo by #111; consumers: ATLAS #250, Mazer #961, Web #279, Fitness #341 |
| 17 | `requireEmulationHarness` (7 device categories) | #105, v0.85.0 | built+unused | build next (Mazer first) | 0 repos opted in |
| 18 | `emulation-receipt.v1` + `requireReceipt` + writer | #106, v0.86.0 | built+unused | build next | No harness exists in any consumer |
| 19 | Mazer / Fitness / Web emulation harnesses | ledger 2026-12-28 (standing rule) | not built | build next (Mazer first) | Ledger "Mazer harness is not built; Fitness and Web have none" |
| 20 | ask / explain / doctor / query / graph | README, 12-24 review s10 | built+unused | decide 2027-01-08 (default freeze) | 0 organic runs |
| 21 | learn / plan / apply (above change Level 2) | README | built+unused | decide 2027-01-08 | 0 organic runs; apply above Level 2 needs owner yes |
| 22 | Legacy `patterns <subcommand>`, memory, improve, compaction, promote, knowledge, pattern-card surfaces | PATTERN_ENGINE.md "to retire" | built+unused | cut after #10 and #13 cover them | Value audit 2026-12-28: 0 of 15 candidates promoted |
| 23 | Admit store + draft lessons | WIRING (two tiers, 2026-11-26) | built+unused | keep, propose-only | 4 drafts + 2 Mazer memory rules await the owner (digest 2026-12-28) |
| 24 | Weekly digest / scoreboard / due readings | WIRING | built+used | keep | Digest 2026-12-28 generated |
| 25 | MCP `playbook_run` / `playbook_digest` | WIRING | built+used (light) | trim | Call counts UNVERIFIED |
| 26 | Committed cli-wrapper runtime copy (~28.5k lines) | value audit s5 | built (unwanted) | cut | Value audit 2026-12-28 |
| 27 | Per-change releases | 12-24 review gap 6 | built+used | cut (batch releases) | Tags v0.76.0 .. v0.86.0; 0.87/0.88 source released as part of v0.90.0 (2026-12-29) |
| 28 | Pattern graph / attractor score / Zettelkasten / RUN_CYCLE / LEARNING_STATE / Failure Intelligence | docs/contracts (Playbook repo) | not built (contracts only) | cut, superseded by #8-#12 | PATTERN_ENGINE.md replaces them |
| 29 | KnowledgeCandidate v2 -> `knowledge atlas-admit` | Playbook PR #25 | built+unused | cut | Consumer proof fails untrusted at newer heads |
| 30 | Doctrine adoption registry | ATLAS-PLAYBOOK-DOCTRINE-ADOPTION.json | built+unused | keep frozen | Verified vs Playbook 952b63aa, 20/20 (2026-07-13); not refreshed |
| 31 | Adoption matrix (`ops/atlas/playbook_adoption_matrix.py`) | atlas-book/19 | built+unused | cut (section 3.1 replaces it) | 0 verified of 13 (2026-08-26, same on 2026-11-13) |
| 32 | Observer loopback server (127.0.0.1:4300) | Playbook PR #27 | built+unused | keep frozen | Stopped, restorable |
| 33 | Candidate commands `pattern route`, `doctrine draft`, `closeout review`, `workflow audit` | atlas-book/09 | not built | cut (engine covers the need) | No source on `origin/main` |
| 34 | CORTEX/Playbook typed envelope adapters, three-layer confidence routing | atlas-book, CODEX doc | not built | cut | Designed only |
| 35 | Hosted/paid product, revenue plan | BUSINESS_STRATEGY | not built | cut | Archived by #107 (2026-12-28) |
| 36 | Convergence scan, pack import, Supabase observation adapter | Restart roadmap 2026-05-03 | not built | cut | Superseded by this spec |
| 37 | Third-party pack ingest (meaning b) | PLAYBOOK-INGEST-PIPELINE | built+unused | keep frozen | Only a synthetic demo pack |
| 38 | `ci-windows` required check | ledger decision 2026-12-28 | built+used | keep | Live ruleset `main-governance` (27286520) requires it (read 2026-12-28); see section 8 for the conflict with the recorded 3-more-clean-PRs decision |
| 39 | Repo index / self-graph | 12-24 review gaps 2-3 | built+unused | cut unless #20 is kept | Boot brief: "repo index: missing" |

### 4.2 Design calls
- **One engine.** Two clustering implementations exist (Playbook `workEvents.ts`, Claude `work-events-lib.cjs`). The Playbook engine owns the contract; the Claude side keeps the writer and the log. Build step 5 proves parity on one shared fixture, then the Claude side calls the released `playbook patterns --json`. Rejected: keep both (silent drift); move the log into a repo (the log has cross-repo, machine-local evidence and belongs to no single repo).
- **Structured sources first.** Judge only on structured sources (gate, CI, receipts, merged PRs); free-text sources (notes, lessons, ledgers) find candidates but do not decide renew/expire.
- **Lean gate.** The PR gate stays pre-flight, not a safety net: 28 incidents = 14 real catches, 9 forced runs, 2 false positives, 3 unknown, 0 product bugs (12-24 review s11). Rule: if more than 90% of gate catches would also have gone red in CI, make the gate advisory.

## 5. Build order

One PR each, merged only when every required check is green on the exact head. Hard stops need the owner's explicit yes, every time: **npm publish, `patterns promote`, `memory promote`, `improve approve`, apply above change Level 2, each release/tag, anything touching a database or credentials.**

| # | Step | Repo | Acceptance check | Hard stop |
|---|---|---|---|---|
| 1 | This spec + pointers in `AGENTS.md` and the two conflicting docs | ATLAS | Playbook verify (pinned) + owner-export check green | - |
| 2 | DONE: #111 merged 2026-12-28 (eda4d5ee): BOM-safe config, join dogfood, `pnpm check:all` | playbook | All 5 required checks green on the exact head, incl. `ci-windows` | - |
| 3 | DONE: released as v0.90.0 (published 2026-12-29T09:03:41Z, asset `playbook-cli-0.90.0.tgz`) instead of v0.88.x; join + patterns + #111 included. Release asset + SHA-256 published; `playbook patterns --help` works from the tarball | playbook | Release asset + SHA-256 published; `playbook patterns --help` works from the tarball | Release yes |
| 4 | DONE 2026-12-29: all 4 consumers on v0.90.0 with the generated `PLAYBOOK:AGENT_ENTRY` block and `requireAgentEntry`: ATLAS (#250 re-pin), Mazer #961 (af41453f), Web #279 (cf768265), Fitness #341 (0ebe1ae0, plus a null-safe fix for the emulation harness). Mazer, Web and Fitness run `join --check` inside their existing CI job and dropped the extra generated `playbook-verify.yml` (no new required-check name); ATLAS keeps the generated `playbook-verify.yml` | ATLAS, Mazer, Fitness, Web | Consumer CI green; `playbook join --check` exits 0 | - |
| 5 | PART 1 DONE: #112 merged 2026-12-28 (81cd3d93), shared-fixture parity proven. PART 2 DONE 2026-12-29: work-events `patterns`/`judge`/`brief` run on the released Playbook CLI 0.90.0 (sha256 pinned), 25 tests incl. 11 parity tests (ATLAS #250 re-pin) | playbook + Claude side | Same fixture gives identical clusters and judge output in both | - |
| 6 | DONE on the Claude side 2026-12-28: `work-events.mjs agent-brief` block in the lane-worker, reviewer and project-batch briefs, drift test. Agent-entry block: lives in each consumer's `AGENTS.md` (step 4, done 2026-12-29); see 5.1 | Claude side, playbook | A dispatched brief contains the line; drift test fails if removed | - |
| 7 | DONE on the Claude side 2026-12-28: `pr-merged` rows (pr-watch merge, feed, `work-events.mjs merged`), review verdict/finding rows, emulation-run rows; judge uses the `pr-merged` denominator | Claude side | Rows present after the next merge; judge uses the `pr-merged` denominator | - |
| 8 | DONE 2026-12-29 in all three: Mazer #957 (edbd1c41), Fitness #338 (77b17ff3), Web #274 (61ef2ca3) each added the emulation harness, manifest and receipt and opted in to `requireEmulationHarness` / `requireReceipt`; CI runs the harness, then verify. Seen the same day: Fitness `pr-gate` failed `receipt-stale` / `receipt-exit-status` on a stale or red receipt and passed on a fresh green one (head 5ad4e8b5) | Mazer, Fitness, Web | Verify fails with no receipt and passes with a fresh one | - |
| 9 | Re-measure on 2027-01-08: gate (90% rule), learning loop (renews vs expiries), ask/explain/doctor/query (organic runs) | ATLAS (this spec) | Numbers recorded in section 7; keep/freeze decision in section 8 | Owner decision |
| 10 | Cut: legacy pattern/learning/promotion surfaces (piece 22), committed cli-wrapper copy (26), unused commands per step 9, MCP trim (25) | playbook | Verify + tests green; command count before/after recorded | - |

### 5.1 Final status (read 2026-12-30)

| Step | State | Evidence |
|---|---|---|
| 1 | Done | #246 (this spec) |
| 2 | Done | Playbook #111 (eda4d5ee) |
| 3 | Done | Release v0.90.0 (2026-12-29T09:03:41Z) |
| 4 | Done | Mazer #961, Web #279, Fitness #341, ATLAS #250; join follow-up: Playbook #117 (`join --write` skips the generated `playbook-verify.yml` when `ci.yml` already runs verify) |
| 5 | Done (both parts) | Playbook #112; ATLAS #250 |
| 6 | Done | Lane-worker, reviewer and project-batch briefs carry the `work-events.mjs agent-brief` line; drift tests 26/26 pass; removing the line turns the test red (mutation checked 2026-12-30). The agent-entry block itself lives in each consumer's `AGENTS.md` (step 4) |
| 7 | Done | Claude side, 2026-12-28 |
| 8 | Done | Mazer #957, Fitness #338, Web #274 |
| 9 | Not done: dated 2027-01-08. Automated: scheduled reading `step9-remeasure-decide` (R9, act mode, 60 min) is registered for 2027-01-08 and rehearsed end to end on 2026-12-30 (scratch store, real runner, exit 0). It re-measures, decides every freeze or cut only by `step9-10-rules.json` (UNKNOWN or missing input = hold), applies the gate switch and recorded freezes, and opens and merges the docs-only spec PR | Dated work: it cannot run before 2027-01-08. The keep/freeze rules were set by the owner in advance; section 8 item 4 is the rule set, not a manual step |
| 10 | Not done: runs after step 9 on 2027-01-08. Automated: scheduled reading `step10-cuts` (R10, act mode, 145 min) carries out each cut R9 decided (one lane-worker per cut, reviewer PASS, merge on a green exact head), recounts CLI commands and opens and merges the second docs PR; no decision file = hold and re-read | Dated work. Release, tag and publish stay with the owner as one ledger line |

Verdict: build steps 1-8 are done and evidenced. Steps 9 and 10 are not done because their date (2027-01-08) has not come; the 2027-01-08 scheduled run now does both on its own (re-measure, then the cuts or freezes it decides), with holds instead of guesses. Not yet proven live: only the isolated 2026-12-30 rehearsal and dry run exist.

## 6. Superseded docs and plans

| Older doc / plan | Replaced by | Date |
|---|---|---|
| Reduced scope / "KEEP FROZEN" for Playbook expansion (atlas-book INDEX rev 69, 2026-11-13) | Freeze lifted by the owner; INDEX already updated | 2026-12-03 |
| PLAYBOOK-WIRING "development closed at 0.73.0" (2026-11-14) | Freeze lift, then this spec | 2026-12-03 / 2026-12-28 |
| Playbook PRODUCT_ROADMAP future sections, AUTOMATION_SYNTHESIS_VISION, BUSINESS_STRATEGY (Playbook repo) | Archive PR #107 + this spec | 2026-12-28 |
| Restart roadmap 2026-05-03 (convergence scan, pack import, Atlas projection, Supabase adapter, doctrine loop) | Section 5 of this spec | 2026-12-28 |
| Pattern/knowledge lifecycle contracts (PATTERN_GRAPH, ZETTELKASTEN, RUN_CYCLE, LEARNING_STATE, Failure Intelligence) | `docs/PATTERN_ENGINE.md` (#109) | 2026-12-28 |
| `docs/PLAYBOOK_ENGINE_SPEC.md` (Playbook repo, already a pointer stub) | This spec for status; PATTERN_ENGINE.md for the contract | 2026-12-28 |
| Lean-gate direction of the 2026-12-24 review | Kept, refined: the gate feeds the pattern engine | 2026-12-28 |
| Build log in s9 of the 2026-12-24 review and s8 of the 2026-12-28 value audit (both local working docs, not on `origin/main`) | Section 7 of this spec | 2026-12-28 |
| `docs/PLAYBOOK_NOTES.md` here (Codex-era diary, last entry 2026-06-19) as a status source | This spec (the diary stays as history) | 2026-12-28 |
| Status updates in `docs/architecture/ATLAS-CORTEX-PLAYBOOK-CODEX.md` (pins 0809b38e / 0.55.0, Codex executor) | Section 3.1 (the boundary contract in that doc still holds) | 2026-12-28 |
| Adoption matrix "0 verified of 13" as the adoption view | Section 3.1 | 2026-12-28 |

## 7. Build log

Newest last. Only verified facts; times are UTC.

| Date | Event | Evidence |
|---|---|---|
| 2026-12-24 | Review at v0.82.0 (main 9eca8e8f): 61 commands, 64 roadmap cards, ranked gap list; owner answers: lean gate + close the learning loop, archive aspirational docs, no npm | Local review doc (not on `origin/main`) |
| 2026-12-25 | v0.84.3 released; re-pins Mazer #930, Fitness #335, Web #268, ATLAS #244 merged | GitHub tags and PRs |
| 2026-12-27 | Mazer local gates blocking at merge (Claude side) | Ledger |
| 2026-12-28 | #104 merged (cd166cef) | Playbook `origin/main` log |
| 2026-12-28 | #105 merged (468fe8e5): `requireEmulationHarness`, 0.85.0 | Playbook log |
| 2026-12-28 | #106 merged (f9d9ba30): `emulation-receipt.v1` + `requireReceipt`, 0.86.0 | Playbook log |
| 2026-12-28 | `ci-windows` required in ruleset `main-governance` (ruleset 27286520: ci, verify, demo-validate, security-program, ci-windows) after #104-#106 passed it first run | Live ruleset read; value audit s8 |
| 2026-12-28 | **v0.86.0 released** 20:06:14Z, tag at f9d9ba30, asset `playbook-cli-0.86.0.tgz` | GitHub release |
| 2026-12-28 | **#107 merged** 20:24:03Z (e9f4e46b): never-built roadmap/architecture sections archived | Playbook log |
| 2026-12-28 | Re-pins to v0.86.0 merged ~21:02Z: ATLAS #245, Mazer #956, Fitness #336, Web #272 | GitHub PRs |
| 2026-12-28 | #108 merged 21:16:24Z (ab81d9d0): `playbook join` + `requireAgentEntry`, 0.87.0 source | Playbook log |
| 2026-12-28 | **#109 merged** 21:40:15Z (5a05cbcb): `work-event.v1` + pure pattern engine + `playbook patterns --judge`, 0.88.0 source | Playbook log |
| 2026-12-28 | Pattern scout (#109 run, 60d window): 2,613 valid rows, 2,019 in window, 89 PRs. Top classes: test-failure 103/6 sources, missing-playbook-note 74/6, vercel-deploy-alias 61/3, stale-generated-export 56/5, shell-quoting-windows 27/4, type-or-build-break 17/4, crlf 13/4, layout-safe-area-cls 13/4, false-success-signal 8/3, stale-checkout-worktree 7/3 | #109 PR body |
| 2026-12-28 | Judge on the 4 notes-cause reminders admitted 2026-12-09: all expire (per-PR change -24%, -4%, +470%, +1553%) | #109 PR body |
| 2026-12-28 | Claude-side log: 1,643 rows; sources gh-run-fail 859, session-signal 199, ledger 180, playbook-note 125, ci-cause 104, pr-gate 85, closeout-lesson 40, fix-commit 29, memory-feedback 10, kit-doc 8, loop 4 | `work-events.jsonl` read |
| 2026-12-28 | First measured loop results: `auto-mazer-test-failure` **renew** (0.082 -> 0.055 per PR, -33%); `auto-web-test-failure` expire (+163%); `auto-signal-sleep-polling` expire (+654%); baseline set for `auto-pattern-shell-quoting-windows` (0.030 per PR) | `loop` rows in the log |
| 2026-12-28 | CI-red feed first reading: 12 gate catches, 1 also CI red, 1 CI green, 10 no data | Value audit s8 |
| 2026-12-28 | **#111 merged** 22:07:35Z (eda4d5ee): BOM-safe config, join dogfood, `pnpm check:all`; CLI source 0.88.1. Build step 2 done. #110 closed (same title) | GitHub PR; `packages/cli/package.json` |
| 2026-12-28 | This spec written; build step 1 PR opened | This PR |
| 2026-12-28 | **#112 merged** 23:37:32Z (81cd3d93), reviewer PASS, 15 of 15 checks on the exact head: engine bookkeeping equals the Claude lib `isInfo`; shared parity fixture covers every bookkeeping kind. Build step 5 part 1 done. Known gap: the lib does not yet treat `change-admitted` as bookkeeping (the engine skips it) | GitHub PR #112; parity script PASS (6 cluster cases, 16 judgements) |
| 2026-12-28 | Build steps 6 and 7 done on the Claude side: top-patterns line in lane-worker, reviewer and project-batch briefs (drift test), `pr-merged` / review / emulation rows; first `pr-merged` row for playbook#112 written; 40 of 40 tests pass | `work-events-step67.test.mjs`, `brief-block.test.mjs`, `work-events.test.mjs`; log row `pr:playbook#112` |
| 2026-12-28 | Main CI failures at 21:02Z after the 0.86.0 re-pin merges: Fitness `All tests` (run 52384962669) and Web `E2E webkit account-portal` (run 52384976573); both passed on their PRs. Fitness: fixed by fitness#337 (retry transient schema fetch failures), merged 2026-12-29T02:07Z, main run on #337 green. Web: later main runs (#271, #272) green; failure-artifact upload merged in Web#273 to catch a recurrence | GitHub runs |
| 2026-12-29 | Playbook #114 merged (7640f636, #113 follow-ups); **#115 merged** (2eb501f9): vendors the anti-stall open-work package under `integrations/claude-open-work/` with `MANIFEST.json` sha256 and `scripts/open-work-parity.mjs` (`--check` / `--installed` PASS; 14 parity tests replay the 3 recorded stalls). Wake mod (46 tests) installed in `~/.claude`, outside the repo | Playbook log; parity script |
| 2026-12-29 | Mazer #961 merged (af41453f, playbook join); **Mazer #962 merged** (bf1737d0): vendors `scripts/core-reuse-check.mjs` into `verify.yml` + `playbook.config.json` ("Mazer vendor" step done) | GitHub PRs |
| 2026-12-29 | Fitness #340 merged (82188e7d); FawxzzyWeb #278 merged (e63f99e0, handoff allowlist) | GitHub PRs |
| 2026-12-29 | Deploys: Web portal built from e63f99e0 as `fawxzzyweb-32pmznks2`, 3 aliases moved; Fitness 82188e7d live as `fawxzzy-fitness-qvgm8kf0d`, `/api/app-version` buildId = 40-hex sha, account-check / p6d / p9 pass (p6d needed wait `load`, not `networkidle`). Rollbacks: Fitness alias back to `fawxzzy-fitness-f6psr27lc` (0c00bdfd); Web aliases back to `fawxzzyweb-mgaekq03o` | Deploy readbacks |
| 2026-12-29 | Step 5 part 2 done: work-events `patterns` / `judge` / `brief` on released CLI 0.90.0 (sha256 pinned), 25 tests incl. 11 parity tests (ATLAS #250 re-pin to v0.90.0) | ATLAS #250 |
| 2026-12-29 | Follow-ups noted: prepush typecheck should skip repos whose profile typecheck is null; run wake-module tests in CI; pr-gate / prepush should name the emulation-receipt requirement up front (Web worktrees fail first run with receipt-missing); p6d script trap (`networkidle`) | Lane notes |
| 2026-12-29 | Emulation opt-in (step 8) done in all three: Fitness #338 (77b17ff3) and Web #274 (61ef2ca3) merged earlier the same day, Mazer #957 (edbd1c41) | GitHub commit history of `docs/emulation-harness.json` |
| 2026-12-29 | **Step 4 done:** Web #279 merged (cf768265, 10/10 checks on ac9f3f52) and Fitness #341 merged (0ebe1ae0, 4/4 checks on 5ad4e8b5); with Mazer #961 and ATLAS #250 all 4 consumers have the agent-entry block, `requireAgentEntry` and v0.90.0. Release v0.90.0 (2026-12-29T09:03:41Z) closes step 3 | GitHub PRs; `gh release view v0.90.0` |
| 2026-12-29 | Fitness #341 root cause: `scripts/emulation/run.mjs` read `document.body.innerText` without a null check, which under `next dev` page reloads showed as a false "stuck on Opening Fitness" fail plus an `innerText` pageerror and kept the local receipt red (3 local runs, a different victim each time). Fixed null-safe (2 lines); playthrough 60 pass, 0 fail, 0 console errors. One earlier local run also logged "Maximum update depth exceeded" in the session logger (webkit); it did not recur in 2 later runs and is UNVERIFIED and not fixed | Fitness #341; `pr-gate` logs |
| 2026-12-29 | Follow-ups noted: `join --write` should skip the generated `playbook-verify.yml` when `ci.yml` already runs verify (Mazer, Web and Fitness each deleted it by hand); `wt-new.mjs` default worktree names should carry the project id (a Web lane's first name collided with a Mazer worktree) | Lane reports |
| 2026-12-30 | Playbook #116 merged (e16e5584, 15/15 checks): the four #113 P3 fixes in `core-reuse-check` (justification shadowing, expiry cap, rename note, is-main filter). Playbook #117 merged (89a2ca59 on head 65633169, 15/15 checks; independent reviewer PASS after two HOLDs): `join --write` skips the generated `playbook-verify.yml` when `ci.yml` runs verify. Playbook #118 merged (0893c81c on head 7acbdbfe): the receipt-missing fix text names `playthrough.command` from the manifest | GitHub PRs |
| 2026-12-30 | Pin-consistency test (runtime script vs every CI workflow) merged in all six consumers: Mazer #965, ATLAS #253, Finance #21, app-kit #2, Fitness #343, Web #287 | GitHub PRs |
| 2026-12-30 | Fitness #342 merged (main a07ec0b6): session-logger report callbacks held in refs, fixing the "Maximum update depth exceeded" UNVERIFIED item of 2026-12-29. Deployed unaliased (`dpl_BC7BnckZEtyRViFV35GdUYwkmwNu`), `buildId` readback a07ec0b6, alias moved | GitHub PR; deploy readback |
| 2026-12-30 | Claude side: `wt-new.mjs` default worktree dir now carries the project id (closes the 2026-12-29 collision follow-up); copied-code audit follow-ups (Mazer `coreReuse` config, Nat1-Games icons, socials-os scripts, DiscordOS chained scripts, lifeline helper, vendored `playbook-runtime.mjs` drift check) are listed and not started | Ledger 2026-12-29; `wt-new.test.mjs` 15/15 |

## 8. Open items needing the owner

| # | Item | Recommendation | If ignored |
|---|---|---|---|
| 1 | DONE: release shipped as v0.90.0 (2026-12-29T09:03:41Z, `playbook-cli-0.90.0.tgz`); join + patterns + #111 included | - | - |
| 2 | Add the Playbook repo to the Claude-side PR-gate repo set | Yes | Playbook PRs skip the pre-flight gate the other 4 repos get |
| 3 | Pending learning items: 4 draft lessons, 2 Mazer memory rules, 1 Mazer improvement candidate (re-raised +4 events) | Review in one sitting; decline what the engine already covers | They stay propose-only forever; no harm beyond clutter |
| 4 | 2027-01-08: keep or freeze ask/explain/doctor/query/graph and the promotion machinery | Freeze anything with 0 organic runs; then cut in step 10 | The unused surface keeps costing review and CI time |
| 5 | Memory-home split in 2.2 (log + reminders live; doctrine = promoted cross-repo only; ATLAS Engineering Memory = enforcement) | Accept as written | Three homes keep overlapping with no stated relationship |

| 6 | `ci-windows` is already required in ruleset `main-governance` (27286520, verified live 2026-12-28), but the owner's 2026-12-28 ledger note says it should become required only after 3 more clean first-run PRs (UNVERIFIED conflict: whether #104-#106 were meant to count as those 3) | Keep it required; #104-#106 and #111 passed it | If removed, Windows-only breaks reach main unblocked again |

## 9. Keeping this spec current

- Every Playbook PR, release or re-pin adds one row to section 7 in the same lane (date, event, PR/sha evidence). No row, no claim of done.
- A piece changes status in section 4 only with evidence (merged PR, release asset, log rows). "Used" needs real runs on real work.
- A finished build step is struck in section 5 by adding its PR number; the order changes only by an owner decision, recorded in section 7.
- New plans go into this file. A separate plan doc for Playbook is a conflict; add it to section 6 instead.
- Numbers (rows, rates, catches) carry the date read; re-read before quoting them in a report.

UNVERIFIED in this spec: consumer pin files (PR titles only); Web `ci.yml` verify step gap; MCP call counts; organic CLI use before 2026-12-25; Creation OS owner receipt (2026-07-16).

# Fawxzzy App Blueprint

## Status
Canonical standard for every NEW Fawxzzy app (adopted 2026-12-30). Existing apps (Fitness, Mazer, FawxzzyWeb, Finance) are the reference implementations; they move onto the shared code piece by piece, starting with what they would delete (see "Move into app-kit next").

Origin: the owner's work order of 2026-12-30, item 2, verbatim:

> Write a reusable app blueprint from it: the patterns to keep, where each lives as shared code, and what a new app must take from it. Put it in ATLAS and Playbook as the standard for every new app, with a Playbook lesson and gate for this miss (Finance didn't reuse the other apps' patterns, like the drop-down main menu), so a new app can't count as built until it uses the shared shell and components. Shared code, not copies, per his reuse rule.

The same work order describes "the drop-down menu for main tabs used in Fitness and Mazer"; the code shows Fitness replaced its drop-down with a bottom tab bar on 2026-11-26 (area 1), which is why the main nav is recorded below as an open owner decision.

## The rule
A new app is not built until it uses the shared shell and components from `@fawxzzy/app-kit`, imported at a pinned tag. Shared code, not copies: when the kit does not have a piece yet, the piece moves into the kit first and the app imports it. A second hand-copied version, a "port of Fitness's" file or a parity test that pins two copies together does not count.

Enforcement (house tooling, not a Playbook rule):
- Gate **G41** in the `new-app-setup` skill, live tier: an app cannot reach rung 2 ("live (emulated)") while G41 is not OK.
- Scan: `new-app-proof.mjs reuse <app-dir> --ref <other app dir>... --kit <app-kit dir> [--json]` (exit 0 OK, 2 FAIL, 1 bad input). It fails when:
  1. `@fawxzzy/app-kit` is not a dependency pinned at a git tag (`github:fawxzzy/fawxzzy-app-kit#vX.Y.Z`), or `package-lock.json` does not resolve it to a commit sha (a missing `package-lock.json` is a warning; checklist step 1 still requires the lockfile);
  2. non-test source has no value import of a kit module the kit ships today: `layout` (shell), `theme`, `install`, `auth` (apps with accounts), and the main nav does not come from the kit (`app-kit/nav` import or markup on the kit `fx-dock` class);
  3. a source comment says the file is a port or copy of another app ("port of Mazer's", "The words are Fitness's", "Same policy as Fitness's");
  4. a code file is byte-identical (CRLF normalised, over 250 bytes) to a file in a reference app or in the kit (vendored tooling such as `playbook-runtime.mjs` is a warning only).
  A UI file with the same name as one in a reference app (`Sheet.tsx`, `AppShell.tsx`) is a warning.
- Playbook lesson: `docs/playbook-notes/2026-12-30-new-app-setup-41-app-did-not-reuse-shared-patterns.md` in `fawxzzy/playbook` (docs only).
- Sibling check: Playbook `core-reuse-check` (`coreReuse` in a repo's `playbook.config.json`) catches a duplicate core INSIDE one repo; G41 catches copies ACROSS apps.

G41 fired on Finance at origin/main `b4268de` (2026-12-30): kit pinned at `v0.1.0` (lock `0361bbb7`), all five mounts OK, and 8 FAIL findings, every one a hand-port the shared-vs-copied audit had already named: `src/install/{resolveScreenKind,gatePolicy,copy,config,context}.ts`, `src/styles/install.css`, `src/account/{signedOutLaunch,returnNotice}.ts`. Those are items 1 to 3 of the list below.

## Evidence base
App audit of 2026-12-30 (code only, from `origin/main` snapshots: Fitness `a07ec0b63`, Mazer `815a50a4`, FawxzzyWeb `0b7026c`, Finance `b4268de`, app-kit `99dbb71`, tag `v0.1.0` = `0361bbb`). The audit files are working notes and are not tracked here; the facts this standard depends on are copied below. No browser or device was used, so nothing here says two apps behave the same, only what the code is.

Facts that set the baseline:
- Only Finance depends on the kit (`fawxzzy-finance:package.json:28`, `github:fawxzzy/fawxzzy-app-kit#v0.1.0`). Fitness, Mazer and FawxzzyWeb have no `app-kit` reference.
- No UI source file (`.ts/.tsx/.css`) is byte-identical between any two apps or between an app and the kit. The only cross-repo identical files are tooling: `scripts/playbook-runtime.mjs` (two versions across five repos) and `emulation-receipt.mjs` (three copies).
- The install logic, install CSS and install copy exist three ways: Fitness original, Finance hand-port (parity-tested against Fitness), Mazer re-implementation with shared wording.
- The kit's README says "Apps import this package; they never copy its code." The kit was written fresh from the apps' behaviour; the originals in Mazer, FawxzzyWeb and Fitness were not replaced.

Key: **Fact** = read from code at the shas above. **Assumption** = reasoned, not read. **UNKNOWN** = not checked. **Decision** = owner choice with date.

## Kit today and kit target
| Kit module | Status | Gives |
| --- | --- | --- |
| `@fawxzzy/app-kit/auth` | ships (v0.1.0) | OAuth 2.1 + PKCE client for account.fawxzzy.com: `createAccountClient`, `normalizeReturnPath` |
| `@fawxzzy/app-kit/theme`, `/theme/tokens.css` | ships | `initTheme` / `applyTheme`; `--fx-*` RGB-triplet colour, spacing, radius, motion, touch-target tokens; dark, light, system |
| `@fawxzzy/app-kit/layout`, `/layout/layout.css` | ships | `initLayout`; `.fx-app` / `.fx-header` / `.fx-content` / `.fx-dock` shell; `--fx-safe-*`; iOS standalone bottom fix |
| `@fawxzzy/app-kit/install` | ships (controller only) | `createInstallController`, `detectPlatform`, `isStandalone`, `isIosInAppBrowser` |
| `@fawxzzy/app-kit/push` | ships, unused | Web Push client helpers |
| `install` (screen decision, gate policy, copy) + `install/install.css` | to build | items 1-2 below |
| `auth` (signed-out launch, return notice) | to build | item 3 |
| `@fawxzzy/app-kit/loader` | to build | item 4 |
| `@fawxzzy/app-kit/version` | to build | item 5 |
| `@fawxzzy/app-kit/sw` | to build | item 6 |
| `@fawxzzy/app-kit/ui` (sheet, notice, button CSS + focus helpers) | to build | item 7 |
| `@fawxzzy/app-kit/nav` | to build, blocked on the main-nav decision | item 9 |

The kit stays framework-free: React, Next or Phaser wrappers stay in the app, thin, over kit logic and kit CSS.

## Patterns per area
Each row: the pattern to keep, the reference implementation (`repo:path`), where it lives as shared code (today or target module) and what a new app MUST take.

### 1. Main navigation: OPEN DECISION (owner)
Facts:
- Mazer: header drop-down. One three-line button in the header trailing slot turns into an X and drops a glass panel (rows Profile, Leaderboard, Settings, Help, Mail; Guide and Sound as header chips; panel width 216, rows 44, radius 10). Drawn on the Phaser canvas, not DOM: `mazer:src/legacy-runtime/legacyMenuDropdown.ts`, rows `legacyMenuRows.ts`, controller `src/render/menuDropdownButtons.ts`. Owner pick "Menu A: Dropdown panel" (2026-11-19).
- Fitness: bottom tab bar of 4 (Today, Routines, History, Settings): `fawxzzy-fitness:src/lib/app-tabs.ts:11-16`, `src/components/AppTabBar.tsx`, mounted `src/app/layout.tsx:167`. Fitness HAD a header drop-down (44px hamburger, 176px panel) and replaced it on 2026-11-26, commit `0a73128f4` "feat(nav): bottom tab bar replaces the app menu" (an owner decision per the house notes, not stated in the commit; old code recoverable with `git show 0a73128f4^:src/components/AppNav.tsx`).
- Finance: bottom dock of 5 on the kit class: `fawxzzy-finance:src/shell/AppShell.tsx:39-46` (`<nav className="fx-dock">`), tabs `src/shell/routes.tsx:30-36`.
- FawxzzyWeb: top pill link bar (a site, not an installed app): `FawxzzyWeb:src/components/site/site-nav.tsx`.
- No shared main-nav code exists anywhere.

Variants:
| | A. Header drop-down | B. Bottom tab bar |
| --- | --- | --- |
| Shape | 44px menu button in the header trailing slot, morphs to X, panel of rows (44px rows, radius 10), outside tap and Escape close, focus returns to the button | 3-5 tabs in a dock above the bottom safe area, active tab marked, parent tab stays lit on detail screens |
| Reference | Mazer (canvas), Fitness before `0a73128f4` (DOM) | Fitness `AppTabBar`, Finance `.fx-dock` |
| Kit today | none (no DOM drop-down exists on any main) | `.fx-dock` in `layout.css` |
| Kit target | `app-kit/nav` `createMenuDropdown` + `nav.css` (DOM, from the Fitness pre-`0a73128f4` markup and Mazer geometry) | `app-kit/nav` tab model + `.fx-dock` |
| Recorded owner choice | Mazer 2026-11-19; the 2026-12-30 request names it as the pattern Finance missed | Fitness 2026-11-26 |

**Default pending the owner: A, header drop-down**, because it is the most recent owner direction (the 2026-12-30 request). This is provisional, not a pick: it conflicts with the Fitness decision of 2026-11-26, and the owner decides whether A becomes the standard for all apps, B stays the standard for tab-shaped apps, or each app declares one. Until the owner decides:
- a new app MUST take its main nav from the kit, either variant; G41 accepts an `app-kit/nav` import or the kit `fx-dock` class;
- no app builds its own drop-down or tab bar; the first app that needs A builds `app-kit/nav` in the kit;
- Fitness and Finance are not changed by this standard.

### 2. Screen flow and routing
- Pattern: a small, typed route table; tabs map to top-level routes; detail screens name their parent tab; the installed app starts at a fixed start URL; `returnTo` values are validated as same-app paths.
- Reference: Finance `src/shell/router.tsx` (about 80 lines, History API) + `routes.tsx:38-49` (Vite apps); Fitness Next App Router with `isSafeAppPath` (`src/lib/navigation-return.ts`) (Next apps). Mazer is a single-scene overlay state machine (not a model for DOM apps).
- Shared code: return-path check is in the kit (`app-kit/auth` `normalizeReturnPath`). The router stays per app (framework-specific). Assumption: a kit route-table type is not worth extracting until a second Vite app exists.
- MUST take: `normalizeReturnPath` for every `returnTo`; a route table with tab parents.

### 3. Header and back
- Pattern: one header, title left, one trailing control slot; tab screens have no Back; detail screens have a 44px Back on the left (`aria-label="Back"`) with an in-app history fallback and an unsaved-changes guard; the header holds no navigation other than the main-menu button of variant A.
- Reference: Fitness `src/components/ui/app/ScreenHeader.tsx`, `ScreenHeaderBackButton.tsx:7-41`, `useBackNavigation.ts` (sessionStorage stack with `href` fallback). Finance has the kit `.fx-header` with title only; a header Back is NOT FOUND there (Back is per screen at the bottom of forms).
- Shared code: today `.fx-header` (kit `layout.css`). Target: header back control CSS + history helper in `app-kit/nav`.
- MUST take: kit `.fx-header` inside kit `.fx-app`.

### 4. Sheets and modals
- Pattern: ONE bottom-sheet primitive: scrim, focus trap, Escape and backdrop close, focus returns on close, scroll lock, 44px close, safe-area footer; one destructive-confirm dialog on top of it; in-flow notices instead of toasts for errors.
- Reference: Fitness `src/components/ui/Sheet.tsx` ("The ONE bottom sheet", motion, stacking, drag handle) is the fullest; Finance `src/ui/Sheet.tsx` (57 lines, focus trap + Escape only). Same job, no shared code (357 difflines).
- Shared code: target `app-kit/ui` (focus containment, return focus, scroll lock as framework-free helpers + sheet CSS on `--fx-*`). React wrappers stay per app.
- MUST take: the kit helpers once shipped; until then a new app may not copy either Sheet; it adds the helpers to the kit first.

### 5. Cards and lists
- Pattern: one card surface with semantic tones and one radius token; list rows at least 44px (56 preferred) high.
- Reference: Fitness `src/components/ui/card-system/CardSurface.tsx`, `cardTokens.ts`, `--card-radius: 24px`; Finance `.row` (`src/styles/app.css:277-291`, min-height 56, radius 12). Kit `--fx-radius-card` (24) exists and Finance does not use it.
- Shared code: tokens in `app-kit/theme`; card and row CSS target `app-kit/ui`.
- MUST take: kit radius and spacing tokens; no local radius or spacing literals.

### 6. Buttons
- Pattern: one button vocabulary: primary, secondary, quiet, danger (+ promote where needed), icon; sizes 56 / 48 / 44; never below the 44px touch target; visible focus ring.
- Reference: Fitness `src/components/ui/AppButton.tsx` + `appButtonClasses.ts` (5 variants, 3 sizes); Finance `.btn` (`app.css:65-96`, 3 variants on `--fx-touch-target-min`).
- Shared code: target `app-kit/ui` button CSS on `--fx-touch-target-min` (44) and `--fx-touch-target-preferred` (56).
- MUST take: kit touch-target tokens; kit button CSS once shipped.

### 7. Forms and fields
- Pattern: 60px field, radius 22, notched label; one question per step for long entry; errors shown in an in-flow notice slot, never as red inline text.
- Reference: Fitness `.fx-fld` family (`globals.css`), `AuthAccountField.tsx` (named the structural reference by the FawxzzyWeb auth docs); FawxzzyWeb `AuthField` (same design); Finance one-question wizard `src/screens/edit/` with `InlineNotice`.
- Shared code: target `app-kit/ui` field CSS. Account forms (password, email) live only on the account portal; apps never draw them.
- MUST take: no credential forms in the app; in-flow notices for errors.

### 8. Typography
- Facts: Fitness uses a system stack only; Mazer self-hosts Space Grotesk + Oxanium; FawxzzyWeb uses Geist on the public site and a system stack on auth screens; the kit token `--fx-font-sans` names Geist but no font files ship, so Finance renders the platform font.
- Pattern to keep: one font token, a small type scale, an 11px floor.
- Shared code: `app-kit/theme` `--fx-font-*` and scale tokens.
- MUST take: kit font and scale tokens. UNKNOWN: whether Geist is meant to load (owner decision, not in this standard).

### 9. Spacing, radius, touch targets, layout
- Pattern: 16px screen gutter; content max width about 430-480; only the content area scrolls (header and dock fixed in a grid shell); safe-area variables from `env(safe-area-inset-*)`; the iOS standalone bottom fix.
- Reference: kit `layout.css` (`.fx-app` grid, `.fx-content` scrolls, `--fx-safe-*`), used by Finance; Fitness `globals.css:189-219`. The iOS standalone black-gap fix exists four times (Fitness, Mazer, kit, Finance via kit).
- Shared code: `app-kit/layout` (ships).
- MUST take: kit `layout.css` + `initLayout` (G41 "shell" mount). No local safe-area variables.

### 10. Theming and colours
- Facts: Finance is the only app with light, dark and system (kit `applyTheme`); Fitness, Mazer and FawxzzyWeb are dark-only with their own token sets; the kit colour tokens were extracted from FawxzzyWeb `tokens-and-reset.css` and renamed `--fx-*`; per-app accents live in FawxzzyWeb `supabase/functions/_shared/auth-theme.mjs` (fitness, mazer, finance, website).
- Pattern: RGB-triplet tokens, one brand accent per app derived from its icon (gate G19), the accent set as an override file over kit tokens (Finance `src/styles/brand.css`).
- Shared code: `app-kit/theme` (ships).
- MUST take: kit `tokens.css` + `initTheme`, one brand override file, accent registered in the account-host theme registry.
- Conflict (UNKNOWN, owner): `FAWXZZY-THEME-STANDARD.md` names the sage pack and a FawxzzyWeb `trove` adopter; the live apps use the kit `--fx-*` tokens instead. That standard needs a review against this one.

### 11. Icons
- UI icons: inline SVG, 24 viewBox, 2px stroke, no icon library. Reference: Finance `src/ui/icons.tsx`; Fitness inline SVG in `AppTabBar.tsx`.
- App icon pipeline: one pinned source PNG (path + sha256), every surface generated from it, one surface table. Reference: Finance `scripts/render-icons.mjs`, `scripts/brand.mjs`, `brand/icon-surfaces.json` (most complete). Gates G15-G19 and `BRANDING-ASSET-PIPELINE.md` already govern this.
- Shared code: assumption: the render pipeline belongs in a dev-tools package (item 10), not the runtime kit.
- MUST take: the Finance pipeline shape and gates G15-G19.

### 12. Install screen
- Pattern: browser tabs show an install screen; only the installed app opens the app; screen kind chosen per platform and browser (iOS steps, Android prompt, in-app browser, desktop); one word table.
- Reference: Fitness `src/components/install/{InstallRouteSurface,ProtectedAppInstallGate,InstallGateChrome}.tsx` (original); Finance `src/install/*` (hand-port, parity-tested); Mazer `src/boot/{installGate,installPolicy}.ts` (re-implementation, shared wording).
- Shared code: today the controller (`app-kit/install`). Target: screen decision, gate policy and copy in `app-kit/install`, CSS in `app-kit/install/install.css` (items 1-2).
- MUST take: `app-kit/install` (G41 "install" mount) and gate G09/G10. Not allowed: a new hand-port of the Fitness resolver or copy.

### 13. Loading, boot, splash
- Pattern: inline boot splash in `index.html`; loader shows after 150 ms, holds at least 350 ms; boot failsafe 8 s and wait ceiling 15 s; a boot timeout and error boundary render a recovery screen, never an empty `#root` (G39).
- Reference: Fitness `src/lib/app-loader.ts` and Mazer `src/render/appLoader.ts` (constants mirrored by hand, spec `fawxzzy-fitness:docs/design-system/LOADER-SPEC.md`); Finance `src/boot/splash.ts`, `BootRecovery.tsx` (no shared timeline).
- Shared code: target `app-kit/loader` (timeline + constants, item 4).
- MUST take: the loader constants from the kit once shipped; G39 now.

### 14. Sign-in and account screens
- Pattern: apps never draw credential screens; sign-in is a redirect to account.fawxzzy.com (OAuth 2.1 + PKCE); a signed-out installed launch hands off by itself once per window; a stopped sign-in returns with `?notice=` and the app shows an in-flow notice; account management rows link to the portal.
- Reference: kit `app-kit/auth` (client); Finance `src/account/boot.ts`, `signedOutLaunch.ts` (port of Mazer MAZER-ACCT-040), `returnNotice.ts` (port of Mazer); Mazer `src/legacy-runtime/legacyAccountPortal.ts` (own 3k-line client); Fitness cookie + redirect (different architecture). Portal: FawxzzyWeb `src/components/account/account-portal.tsx`, OAuth registry `src/lib/auth/oauth-apps.mjs`.
- Shared code: today `app-kit/auth`. Target: launch decision + return notice in `app-kit/auth` (item 3).
- MUST take: `app-kit/auth` (G41 "auth" mount), registration in the portal OAuth registry (G02), gates G11/G12.

### 15. Empty, error, offline states
- Pattern: in-flow notice, never red text; a first-run card for empty data; a recovery screen for boot or render failure; service-worker app shell for offline navigation, with the account host on the navigation denylist.
- Reference: FawxzzyWeb `src/components/system/system-state.tsx` (10 variants) and `status-copy.ts` (Fitness `errorCopy.ts` copies its words); Finance `src/ui/Notice.tsx`, `src/sw.ts` + `sw-navigation.ts`; Fitness `EmptyState.tsx`.
- Shared code: target `app-kit/ui` (notice CSS), `app-kit/sw` (item 6). Status wording: assumption: one word table in the kit beside the install copy.
- MUST take: in-flow notices; recovery screen (G39); offline receipt (G14).

### 16. Settings
- Pattern: a Settings tab; sections for account (links to the portal), theme (kit `applyTheme`), app data; sign out only here; a build id row.
- Reference: Finance `src/screens/SettingsScreen.tsx`, `settings/AccountSection.tsx`; Fitness `src/app/settings/page.tsx` (`?section=`).
- Shared code: theme switch from `app-kit/theme`; account rows from the `app-kit/auth` client (`client.getPortalUrl()`).
- MUST take: kit theme and portal URL calls; no local theme storage key.

### 17. Build and tooling
- Pattern: build id stamped from `VERCEL_GIT_COMMIT_SHA || GITHUB_SHA` into `app-version.json` and shown in the app; service worker never caches `app-version.json` or the account host; Playbook runtime pinned; proofs leave receipts.
- Reference: Finance `scripts/build-id.ts`, `AppShell.tsx:37` ("Build xxxxxxxx"), `src/sw.ts`; four different version mechanisms exist today.
- Shared code: target `app-kit/version` (item 5); tooling (`playbook-runtime.mjs`, emulation receipts, board scripts) belongs in Playbook or a `@fawxzzy/dev-tools` package (item 10).
- MUST take: the kit as a pinned-tag git dependency (`npm i github:fawxzzy/fawxzzy-app-kit#vX.Y.Z`), a lockfile resolving it to a sha, gates G05 and G41.

## Move into app-kit next (ranked)
Ranked by copies that exist today and how safely they extract (framework-free, pure, already tested in two apps). Each item proves itself in Finance first; Fitness and Mazer adopt the pieces they would DELETE first (items 1, 3, 4, 5, 6).
1. Install screen decision + copy + gate policy: Fitness `InstallRouteSurface.tsx` (`resolveInstallScreenKind`), `ProtectedAppInstallGate.tsx`, `InstallGateChrome.tsx`; Finance `src/install/{resolveScreenKind,gatePolicy,copy,context}.ts`; Mazer `src/boot/{installGate,installPolicy}.ts`. Into `app-kit/install`; removes a three-way copy and the parity test table.
2. Install/auth-screen CSS (`.fx-auth` family): Fitness `globals.css:2744-3237`, Finance `install.css`, FawxzzyWeb `auth-surface.css`. Into `app-kit/install/install.css` on `--fx-*`.
3. Sign-in launch and return glue: Finance `src/account/{signedOutLaunch,returnNotice}.ts` (ports of Mazer). Into `app-kit/auth`; then Mazer's own client moves to the kit; Fitness `account-portal.ts` and `resolveAccountReturnHref` belong here too.
4. App loader timeline: Fitness `app-loader.ts`, Mazer `appLoader.ts`. Into `app-kit/loader`.
5. Update/version probe: one `app-version.json` format + client probe + SW denylist rule. Into `app-kit/version`.
6. Service worker blocks: the legacy-origin cleanup worker (Fitness and Mazer `public/sw.js`, 18 difflines), the navigation-denylist app shell, the push worker half for `app-kit/push`. Into `app-kit/sw`.
7. Sheet, Notice and Button primitives as CSS + focus helpers. Into `app-kit/ui`.
8. Token drift: FawxzzyWeb adopts `--fx-*`, then Fitness maps its `--bg-*` onto them.
9. Main nav: `app-kit/nav`, after the decision in area 1.
10. Tooling (`playbook-runtime.mjs` 5 copies in 2 versions, `emulation-receipt.mjs` 3 copies, `web-repin.mjs`, `public-text-screens.mjs`): Playbook or `@fawxzzy/dev-tools`, not the runtime kit.

## New app checklist (what "built" needs)
1. `npm i github:fawxzzy/fawxzzy-app-kit#vX.Y.Z` (latest tag), lockfile committed.
2. Shell: kit `tokens.css`, `layout.css`, `initTheme`, `initLayout`; `.fx-app` / `.fx-header` / `.fx-content` and the kit main nav.
3. Install: `app-kit/install` controller (and the screen modules once in the kit).
4. Account: `app-kit/auth`, portal OAuth registry entry, no credential screens.
5. Anything the kit lacks: add it to the kit (tag, consumer smoke), then import it. Never copy from another app.
6. Run `new-app-proof.mjs reuse <app> --ref <fitness> --ref <mazer> --ref <web> --ref <finance> --kit <app-kit> --json` on the deployed sha, paste it into the proof bundle as `reuse`, and `check` it with the rest of the `new-app-setup` gates.

## Not verified
- Runtime behaviour of any pattern (code-only audit, no browser, no device).
- Fitness files not read by the audit (`FormField`, `EmptyState`, `src/components/layout/*` internals and others).
- G41 copy markers catch only files that say they are copies; a silent copy that was edited is caught only by the name warning. The hash check catches unedited copies.
- Unmerged branches in any app that may already adopt the kit.

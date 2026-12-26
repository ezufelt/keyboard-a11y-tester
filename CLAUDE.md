# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Keyboard-only + screen-reader web accessibility tester. Drives a real Chromium browser
keyboard-only and emits evidence-linked WCAG findings for two W3C personas simultaneously:
a keyboard-only user ("Ade") and a screen-reader user ("Lakshmi"). Ships primarily as a Claude
Code plugin/skill (see `skills/keyboard-a11y-tester/SKILL.md`), and can also run standalone as
a CLI. The plugin root also carries a spec-conformant `plugin.json` (per
[agent-plugins.org](https://agent-plugins.org/)), alongside Claude Code's own
`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.

The tool is two layers:
- A **deterministic runner** (`scripts/runner.mjs`) that drives the browser and computes the
  machine-decidable subset of WCAG checks.
- An **AI-judgment layer** — the invoking agent itself, per `skills/keyboard-a11y-tester/SKILL.md`
  — which drives one keystroke
  at a time via `serve`/`observe`/`step`, reads each JSON observation, and adds findings that are
  not structurally computable (task completion, logical order, announcement quality), merging them
  with `deterministic-findings.json`.

Full architecture reference: `references/architecture.md`. Full output schema and the WCAG check
table: `docs/interface.md`. Usage: `docs/usage.md`.

## Commands

- Install deps + browser: `npm install && npx playwright install chromium` (or `npm run postinstall-browsers`)
- Lint: `npm run lint` (ESLint flat config, `eslint.config.js`)
- Run all tests: `npm test` (→ `playwright test`, using `@playwright/test` purely as a parallel
  runner/reporter — see Testing below)
- Run one test file: `npx playwright test test/defects.spec.js`
- Run one test by name: `npx playwright test -g "<test name>"`
- Verify local setup: `node scripts/setup-check.mjs`
- Run the tool directly: `node scripts/runner.mjs --url <url>` (batch blind Tab-crawl mode), or
  `node scripts/runner.mjs serve|observe|step|finish|stop` for a live agentic session
- No build/start script exists — there is no build step (see Architecture constraints below).

## Architecture

There is no `src/` directory. The tool is `scripts/runner.mjs`, dispatched by `main()` on the
first CLI arg to one of: `serve`, `observe`, `step`, `finish`, `stop`, or (no subcommand) the
default batch blind Tab-crawl requiring `--url` or a `*.test.yaml` path. A handful of pure,
side-effect-free functions live in `scripts/lib/` instead (`cli-helpers.mjs`: `parseArgs`,
`validatePersona`, `resolveStorageState`, `pickViewport`, `severityFor`, `makeFinding`;
`color.mjs`: `relLum`) — `runner.mjs` calls `main()` unconditionally at module scope with no
`import.meta.url` guard, so importing it directly (e.g. from a test) triggers a live CLI run;
these functions are factored out so they can be imported and property-tested in isolation.

**Browser driving**: `chromium.launch()` (headless, SwiftShader for real pixel rendering), driven
only via real `page.keyboard.press()`/`.type()` — never `.click()`/`.focus()`, never synthetic
`dispatchEvent(KeyboardEvent)`. This is an intentional constraint (see CONTRIBUTING.md), not an
oversight — don't "fix" it. A raw CDP session (`context.newCDPSession(page)`) provides the
ground-truth accessibility tree via `Accessibility.getPartialAXTree`/`getFullAXTree`.

**Per-step capture**: after every keystroke, `recordStep()`/`captureFocused()` capture the active
element's selector, AX name/role/state, whether focus moved, bounding boxes, a cropped screenshot,
computed focus style, and (if the screen-reader persona is active) `sr_announcement`.

**Screen-reader emulation ("Lakshmi")**: `@guidepup/virtual-screen-reader` is not a real screen
reader — it computes an ARIA/accname tree and simulated announcements inside the page's own JS
engine. Its bundle is regex-extracted and re-injected as a classic-script IIFE via
`context.addInitScript` (CSP-safe). Two instances run per page load: a long-lived "monitor" whose
virtual cursor tracks real keyboard focus, and a one-time ephemeral "census" walk that builds the
structural census (`screen-reader-census.json`).

**Focus-indicator pixel detection**: screenshots are diffed with `pixelmatch`/`pngjs` to compute
`focus_visible` (2.4.7 AA presence) and `focus_appearance` (2.4.13 AAA strength) per step.

**Deterministic findings**: `deriveFindingsKeyboard()`, `deriveFindingsScreenReader()`,
`deriveFindingsPageAudit()`, `deriveAllFindings()`, `deriveCrossViewportFindings()` implement the
machine-decidable WCAG checks (keyboard persona: 2.1.1, 2.1.2, 2.4.1, 2.4.3, 2.4.7, 2.4.13, 1.4.1,
3.2.1, 3.3.2, 4.1.2; screen-reader persona: 1.1.1, 1.3.1, 4.1.2, 4.1.3). Full mapping in
`docs/interface.md`.

**Page audit** (shared instrumentation, once per URL — not a third persona): `runPageAudit()`
sweeps the whole DOM through CDP `Runtime.evaluate` with `includeCommandLineAPI: true` — the flag
that exposes Chrome's console-only `getEventListeners()`, the only way to see
`addEventListener`-attached handlers. Produces `page-audit.json` (`background_images` — element
and `::before`/`::after` `url()` images; `suppressed_images` — `alt=""`/`role=presentation`/
`aria-hidden`/unnamed-svg images the AX tree silently drops; `interactive_candidates`;
`roles_missing_required_state`); each backed check files under an existing profile by what it
breaks — function → keyboard (2.1.1 mouse-only control), semantics/perception → screen-reader
(4.1.2 missing role, 4.1.2 missing required state, 1.1.1/F3 background-image-only control,
1.1.1/F39 suppressed-image-only control). The final page is re-audited at end of run/`finish`
(hydration attaches listeners after `load`) and its sizeable image entries get evidence crops
(`screenshots/audit_NNN.png`, via `captureAuditCrops()`) so the AI layer can judge
decorative-vs-meaningful from actual pixels — written for every persona (the screen-reader
persona skips only the per-step `step_*.png` focus pipeline).

**Output**: written per run to `${TMPDIR}/keyboard-a11y-tester/<site-or-case-id>/...`
(`trace.json`, `deterministic-findings.json`, `screen-reader-census.json`, `page-audit.json`,
`run-summary.json`, `cross-viewport-findings.json`, `screenshots/step_NNNN.png`) — **never into
the repo**.

**Live-session control channel**: `serve` binds a Unix socket (Windows: a named pipe) that
`observe`/`step`/`finish`/`stop` connect to; each derives the path independently from the session
dir via `controlSockPath()` in `scripts/lib/cli-helpers.mjs`, so it must stay a pure function of
that dir. It normally sits at `<session-dir>/control.sock`, but AF_UNIX caps the path at 104 bytes
on macOS — and macOS's `/var/folders/…` TMPDIR alone spends ~49 — so when the session path would
overflow, the socket falls back to `<tmpdir>/ka11y-<hash>/control.sock`. Both locations are created
`0700`: the socket grants full control of a possibly-authenticated browser, and on Linux the temp
root is the shared, world-writable `/tmp`.

**No build step**: deliberate (CONTRIBUTING.md: "Don't introduce a bundler/transpiler"). Plain
`.mjs` ES modules (`"type": "module"`), Node ≥22.12. `@guidepup/virtual-screen-reader`'s pre-bundled
browser ESM is consumed via runtime regex-extraction rather than a bundler.

## Testing

Tests spawn `scripts/runner.mjs` as a **black-box child process** against local HTML fixtures —
they do not use Playwright Test's own `page` fixture, since the runner launches its own Chromium
per invocation. Shared spawning/serving helpers live in `test/helpers.js` (fixtures are served over
local HTTP because Chromium rejects storageState localStorage injection for `file://`).

Test files in `test/`: `contract.spec.js` (output shape contract), `defects.spec.js` (seeded-defect
fixtures assert expected findings, plus a false-positive guard via `clean.html`),
`persona-parity.spec.js`, `cross-viewport.spec.js`, `live-session.spec.js` (`serve`/`observe`/
`step`/`finish`/`stop` round trip), `storage-state.spec.js` (auth seeding),
`security.spec.js` (local-hardening regressions: secret-field redaction in the trace/steps, opt-in
CDP debug port, `0700` output dirs, path-traversal sanitization — asserted on the runner's on-disk
output, using the `secret-field.html` fixture), `navigation-status.spec.js` (a >=400 start-page
response aborts instead of auditing the error page, in both batch and `serve`; `--user-agent`
actually reaches the wire — both use status-controlled servers from `test/helpers.js`, not fixture
files).

**Prove a bug-fix or security test red-green before committing it.** These are black-box output
assertions, so a test that never actually exercises the defect passes vacuously. For any regression
or hardening fix, confirm the new test *fails* against the pre-fix runner
(`git checkout <parent> -- scripts/runner.mjs`, run the spec, then `git checkout HEAD -- scripts/runner.mjs`)
and *passes* against the fix. A green-only test is not evidence the guard has teeth — watch it go red
for the expected reason first.

`test/property.spec.js` is the one exception to the black-box-subprocess pattern above: it
imports the pure functions in `scripts/lib/` directly and fuzzes them with `fast-check`
(`severityFor`, `makeFinding`, `validatePersona`, `resolveStorageState`, `parseArgs`,
`pickViewport`, `relLum`). Runs in-process, no browser, no subprocess.

`playwright.config.js`: `testDir: './test'`, `fullyParallel: true`, `workers:` auto-scales to
the local machine's CPU count (capped at 8) outside CI, pinned to `2` in CI.

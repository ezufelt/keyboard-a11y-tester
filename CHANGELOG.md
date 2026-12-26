# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Minimum supported Node.js version is now 22.12 (was 20). Node 20 is end-of-life.

## [1.2.0] - 2026-08-24

### Added
- Per-URL **page audit** (`page-audit.json`, written for every persona in both batch and live
  mode): a whole-DOM sweep using Chrome's console-only `getEventListeners()` (via CDP
  `Runtime.evaluate` with `includeCommandLineAPI`) plus a computed-style pass. Yields three
  data sections — `background_images` (every `url()` background with text/name/interactivity
  context), `interactive_candidates` (elements with pointer handlers, inline `onclick`, or
  locally-set `cursor: pointer` but no interactive semantics), and
  `roles_missing_required_state` — and four new deterministic checks. The audit is shared
  instrumentation, not a new persona: each check files under an existing profile by what it
  breaks (function → keyboard, semantics/perception → screen-reader):
  - **2.1.1** (keyboard) click/pointer-handled element that is neither keyboard-focusable nor
    semantically interactive (mouse-only control), corroborated by `cursor: pointer` or an
    inline `onclick`.
  - **4.1.2** (screen-reader) keyboard-focusable, click-handled element exposing no
    interactive role — reachable, but announced as generic text.
  - **4.1.2** (screen-reader) explicit ARIA role missing its required state attribute
    (`checkbox` without `aria-checked`, `combobox` without `aria-expanded`,
    `slider`/`scrollbar` without `aria-valuenow`).
  - **1.1.1** (screen-reader, WCAG failure F3) interactive control whose only visual content
    is a CSS background image — element-level or `::before`/`::after` — and whose accessible
    name is empty; meaning conveyed visually only.
  - **1.1.1** (screen-reader, WCAG failure F39 family) interactive control whose only content
    is an image explicitly suppressed from assistive tech (`alt=""`, `role="presentation"`,
    `aria-hidden`, unnamed svg) — decorative cannot be right for a nameless control's sole
    content.
- The audit censuses **suppressed images** (`alt=""` / `role=presentation` / `aria-hidden` /
  unnamed inline svg — the images the accessibility tree silently drops, which no census
  could previously see) and, on the final audited page, writes **evidence crops**
  (`screenshots/audit_NNN.png`, referenced from each sizeable image entry's `screenshot`
  field) so the AI layer can judge decorative-vs-meaningful from actual pixels — for both
  `background_images` and `suppressed_images`, under every persona (the screen-reader
  persona still skips the per-step `step_*.png` focus-pixel pipeline). Before capturing,
  the scroll position is swept down the page and restored to fire lazy loaders (native
  `loading="lazy"`, IntersectionObserver swappers) and in-flight image fetches get a
  bounded grace period, so below-fold lazy images crop as their real pixels rather than a
  blank placeholder.
  The final page is re-audited at end of run/`finish`, since frameworks attach listeners
  after `load`. Everything the deterministic subset doesn't flag remains in `page-audit.json`
  as lead material for the AI layer (decorative-vs-meaningful background images,
  framework-delegated handlers that only surface via the cursor signal).

### Fixed
- The census and page-audit timeout guards now clear their losing `setTimeout`: the
  still-scheduled 20s census timer used to hold the Node event loop open after every
  screen-reader batch run had otherwise finished, adding up to 20s of idle wall-clock to the
  process exit.

## [1.1.0] - 2026-08-08

### Added
- Root-level `plugin.json` conforming to the [Agent Plugins 1.0.0](https://agent-plugins.org/)
  spec (published by Vercel, OpenAI, Microsoft, AWS, Cursor, and Google), so this plugin is
  discoverable by any compliant client, not just Claude Code.

### Changed
- `SKILL.md` moved to `skills/keyboard-a11y-tester/SKILL.md`, the layout the Agent Plugins spec
  requires for skill discovery (`skills/<name>/SKILL.md`; there is no root-level fallback in the
  universal spec, only in Claude Code's own loader). `scripts/`, `references/`, `test-cases/`,
  and `docs/` stay at the plugin root unchanged — `SKILL.md` now says to `cd` there first, since
  its own commands are root-relative. Claude Code's `.claude-plugin/plugin.json` and
  `marketplace.json` are unaffected and continue to work as before.

## [1.0.0] - 2026-08-08

First stable release. From here on, the output schema documented in `docs/interface.md`
(`trace.json`, `deterministic-findings.json`, `screen-reader-census.json`, `run-summary.json`,
`cross-viewport-findings.json`) and the CLI surface — the default batch crawl, the
`serve`/`observe`/`step`/`finish`/`stop` subcommands, and their flags — are the project's public
contract: a breaking change to either requires a major version. The prose of individual finding
summaries, and the judgment the invoking agent layers on top per `SKILL.md`, are deliberately
outside that promise.

### Fixed
- `conformance_level` now reports each success criterion's real WCAG level. `makeFinding()`
  hardcoded `'AA'` for every finding except the one 2.4.13 call site that passed `'AAA'`
  explicitly, so the field actually meant "not AAA" and mislabeled all ten Level A checks
  (1.1.1, 1.3.1, 1.4.1, 2.1.1, 2.1.2, 2.4.1, 2.4.3, 3.2.1, 3.3.2, 4.1.2) as AA. A `levelFor()`
  lookup keyed on the SC now supplies the default. This changes output that downstream consumers
  may filter on: those ten SCs now come back as `'A'`, so a filter of
  `conformance_level === 'AA'` will match far fewer findings than before. (#27)

## [0.8.0] - 2026-07-25

### Added
- `--user-agent`: opt-in override for the browser's UA string. Chromium's headless default
  carries a "HeadlessChrome" token that CDN/WAF bot rules routinely reject, so a site that
  loads fine in a headed browser could 403 under the runner with no way to work around it. The
  honest UA remains the default, matching the existing `navigator.webdriver` policy in
  `ensureCaptchaCompat` — a bot signal is only suppressed where a human asked for it.
- CI: CodeQL (`.github/workflows/codeql.yml`) now scans on every PR, not just pushes to `main`.

### Fixed
- The runner no longer audits a non-2xx start page. `page.goto()` resolves successfully on any
  HTTP status — it only rejects on transport errors — so a CDN/WAF 403 or a plain 404 was
  crawled like a real page, producing findings that are confidently wrong rather than absent
  (an error body has no focusable elements, so it read as a 2.1.2 keyboard trap, and the census
  read as a page with no landmarks). `assertNavigable()` now aborts the run on any status
  `>= 400`, in both batch and `serve`, with no override — there's no legitimate reason to audit
  a page the operator never asked for.
- `serve` failed to start on macOS (`listen EINVAL`, no limit named) for any site slug longer
  than about five characters. AF_UNIX caps socket paths at 104 bytes there (108 on Linux), and
  macOS's per-user `/var/folders` `TMPDIR` alone spends ~49 of those before the tool appends its
  own path. `controlSockPath()` (moved to `scripts/lib/cli-helpers.mjs`, since the bound it
  enforces is worth testing directly) now falls back to `<tmpdir>/ka11y-<hash>/control.sock`,
  in its own `0700` directory, when the session-dir path would overflow. Batch mode binds no
  socket and was unaffected.

## [0.7.0] - 2026-07-13

### Changed
- CI (`.github/workflows/test.yml`) now runs the suite on a `ubuntu-latest` / `macos-26` /
  `windows-latest` matrix (`fail-fast: false`) instead of Ubuntu only.
- Performance: a persistent `serve` process now holds the browser/CDP session and in-memory
  session state for the whole live session behind a Unix-domain control socket, instead of each
  `observe`/`step`/`finish`/`stop` reconnecting to Chromium from scratch; full-page frames stay in
  memory instead of round-tripping through disk; batch-mode viewports and per-step page-state reads
  (focus capture, screenshot, screen-reader capture) run concurrently instead of sequentially;
  `observe`/`step`/`finish`/`stop` no longer pay Node's cost of loading Playwright/pngjs/pixelmatch/
  yaml just to forward one request over the socket; the accessible-name lookup skips a redundant CDP
  round trip; and page-readiness detection (`waitForReady`) reacts to actual DOM mutations instead
  of blind fixed-interval polling gated behind a strict network-idle wait. Net effect measured
  against a real site (desktop, keyboard+screen-reader): a realistic 40-keystroke session (apply a
  filter, load more, visit an article, back, visit again, back) dropped from ~55s to ~44s end-to-end
  (~19% faster), averaging ~756ms/keystroke versus ~983ms before (~23% faster). The local fixture
  suite (`npm test`) doesn't move on these changes — its pages are too small/static to exercise
  them — so gains are real-site-only; see `test/perf.spec.js` for fixtures that do exercise them.

### Fixed
- `serve`'s control socket (`control.sock`) failed to start on Windows CI
  (`EACCES: permission denied ...control.sock`), failing `live-session.spec.js` and
  `storage-state.spec.js`'s serve-mode tests on every run: Node on Windows binds a plain
  filesystem path via AF_UNIX, which is unreliable under `windows-latest`'s Temp directory.
  `sessionPaths()` now derives a `\\.\pipe\<dir>`-style named pipe path on `win32` instead of a
  socket file under the session directory; other platforms are unchanged.
- `test/defects.spec.js`'s `clean.html` false-positive guard asserted zero findings of any
  kind, so it flaked on `macos-26` vs `ubuntu-latest`/SwiftShader differences in the AAA-only
  focus-appearance *area* measurement — a platform-rendering variance that only affects the
  informative 2.4.13 sub-check, never AA pass/fail. The guard now asserts zero **AA** findings
  and separately asserts the skip-link's measured contrast stays ≥ 3:1 (the real
  contrast-corruption regression this test exists to catch).
- `test/perf.spec.js`'s two page-readiness timing assertions used a 5000ms budget, which failed
  consistently on `macos-26` CI (observed 5.3-6.4s) even though `waitForReady` was behaving
  correctly — GitHub Actions' macOS runners pay higher Node/Chromium launch overhead than
  `ubuntu-latest`/`windows-latest` (observed ~2-3s and ~3.5-4.6s respectively for the same runs).
  Budget raised to 7000ms, still far below the ~9s+ a genuine "never settles" regression would
  take (it burns the full 8s `maxWaitMs` on top of launch overhead).

## [0.6.0] - 2026-07-11

### Added
- `test/property.spec.js`: property-based tests (new `fast-check` devDependency) for
  `severityFor`, `makeFinding`, `validatePersona`, `resolveStorageState`, `parseArgs`,
  `pickViewport`, and `relLum`.
- `scripts/lib/cli-helpers.mjs` and `scripts/lib/color.mjs`: the pure, side-effect-free
  functions above, extracted from `runner.mjs` so they can be imported directly by tests —
  `runner.mjs` calls `main()` unconditionally at module scope (no `import.meta.url` guard),
  so importing it directly triggers a live CLI run.

### Fixed
- `severityFor` used a plain object literal as a lookup map, so a WCAG value colliding with
  an inherited `Object.prototype` member name (e.g. `"valueOf"`, `"toString"`,
  `"constructor"`) returned that inherited function instead of falling back to `'moderate'`.
  Not reachable today (WCAG values are always internal constants), but caught by a fast-check
  property test and corrected with `Object.hasOwn()`.
- `--max-steps` with a non-positive-integer value (a typo, or `0`/negative) used to parse to
  `NaN` or a non-positive number and propagate silently: the crawl loop
  (`for (let i = 1; i <= maxSteps; i++)`) never executes when `maxSteps` is `NaN` or `<= 0`,
  so the run silently did zero steps and exited as if it had passed. Now validated in
  `parseArgs` and rejected with a one-line error (exit 1).
- `validatePersona`, `resolveStorageState`, `parseArgs`, and `pickViewport` called
  `process.exit(1)` directly on invalid input, making them impossible to unit-test in-process
  (a fuzzed invalid input would kill the test worker). They now throw a plain `Error`, caught
  at every CLI call site to preserve the exact prior behavior (one-line message, exit 1, no
  stack trace).

### Changed
- Local (non-CI) Playwright worker count now scales to `os.cpus().length` (capped at 8)
  instead of a fixed `4` — roughly halves local full-suite wall-clock time on multi-core
  machines (~90s → ~48s measured on an 8-core machine). CI stays pinned at `2` workers.

## [0.5.0] - 2026-07-10

### Added
- `docs/usage.md` and `docs/interface.md` — usage guide and full CLI/output-schema reference,
  split out of README.md.
- `CHANGELOG.md` (this file).
- ESLint (flat config) and a `npm run lint` script.
- CI now also runs `scripts/setup-check.mjs` and the linter, in addition to the functional
  test suite.
- New deterministic check, **3.3.2 (AA, keyboard)**: flags a file input named only by the
  user-agent default ("Choose File") — the control has an ACCNAME so 4.1.2 stays quiet, but
  no author label conveys the field's purpose. Adds an additive `name_source` field (plus
  `input_type` on steps) captured from CDP's winning ACCNAME source.
- Focus-visible detection now follows focus into `<iframe>` content (same-origin or
  cross-origin, e.g. an embedded video player), resolving the real inner control via
  Playwright's frame API instead of stopping at the outer `<iframe>` element. Adds a
  `<outer selector> >>> <inner selector>` selector convention for iframe-crossed steps and a
  best-effort (non-ground-truth) `name_source: "heuristic"` for their accessible name, since
  the real CDP accessibility tree isn't reachable across a cross-origin frame's own target.
- `ancestor_boxes` (trace step field): up to 3 bounded ancestor boxes per focus stop, so the
  2.4.7/2.4.13 pixel-diff can also catch a focus indicator rendered on a wrapping
  `:focus-within` container rather than the focused element itself.
- When neither the focused element's own box nor any ancestor box shows an indicator, the
  2.4.7/2.4.13 pixel-diff now also searches a small bounded radius around the element for a
  connected region of changed pixels (`indicator: "detached"` in the trace). This catches an
  indicator with no DOM relationship to the control at all — a sibling or portaled overlay
  repositioned by JS on focus — which the ancestor-box walk above can't find, since it only
  ever looks up the DOM tree. Still bounded, not a full-frame diff, so unrelated changes
  elsewhere on the page aren't picked up.
- New deterministic check, **4.1.2 (AA, screen-reader)**: flags a broken ARIA ID reference —
  `aria-controls`/`aria-describedby`/`aria-details`/`aria-errormessage` whose value contains
  only ID(s) that resolve to no element. Adds an additive `declared_broken_aria_refs` field to
  `screen-reader-census.json`.
- New deterministic check, **4.1.2 (AA, screen-reader)**: flags a keyboard-focusable control
  that's entirely absent from the screen-reader census (almost always `aria-hidden="true"`
  paired with a focusable `tabindex`) by cross-referencing the keyboard persona's Tab-reachable
  trace against the census for the same page — the first check to correlate both personas'
  data for a single finding.
- `screen-reader-census.json` now also captures `declared_alternate_reading_order`
  (`aria-flowto` relationships) — descriptive only, additional evidence for the AI layer's
  reading-order-vs-visual-order judgment; no deterministic check reads it.
- New top-level output, **`cross-viewport-findings.json`** (batch mode, screen-reader persona,
  only when more than one viewport ran): compares each viewport's census against the others and
  flags a named interactive control present in one but entirely absent from another for the
  same URL, at low confidence (0.4) since this can reflect intentional responsive design.
- 1.4.1 (Use of Color) now resolves deterministically for a full-box `interior-only` fill (e.g.
  a card or large button that swaps its whole background colour on focus instead of drawing a
  ring) instead of always deferring to AI review: a new `color_safe` field on `focus_visible`
  reuses the existing focused/unfocused luminance-contrast measurement (the same >= 3:1 bar
  2.4.13 already uses) to tell a real lightness shift (colourblind-safe even with no ring/
  underline) apart from a near-isoluminant, colour-only change. Confidence raised from 0.3 to
  0.7 for this finding.

### Fixed
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` descriptions still
  described a keyboard-only-only tool after the 0.2.0 screen-reader persona work; only their
  version numbers had been bumped. Both now mention the screen-reader persona, matching
  `package.json`.
- 2.4.13 (Focus Appearance) false positive on indicators that reveal/reposition on focus
  (e.g. an off-canvas skip link that jumps on-screen on `:focus`): once focus moved on, the
  neighbour-frame baseline showed whatever unrelated content normally renders at that spot,
  and diffing against it corrupted the measured contrast. The area/contrast measurement now
  excludes the component's own interior when a ring/edge cue is present, isolating the actual
  indicator from that incidental content.
- 2.4.7 (Focus Visible) false positive when the indicator lives on a `:focus-within`
  container wrapping the control (a common custom-field pattern) rather than the control
  itself — the pixel-diff only ever looked at the focused element's own (padded) box, so it
  never saw the wrapper's border and reported "not visible". Falls back to the new
  `ancestor_boxes` when the element's own box shows no indicator.
- Focus tracked inside an `<iframe>` no longer gets misattributed to the unmoving `<iframe>`
  element itself for every control inside it — previously this both hid each inner control's
  own findings and read as a keyboard trap (2.1.2) to the "focus didn't move" heuristic.
- A full-box background-colour fill on focus (no ring/underline/outline) was misclassified as
  an `"edge"` shape cue: the top/bottom edge bands are subsets of the box, so a uniform fill
  changes them too, same as the interior. This both hid full-fill indicators from the 1.4.1
  Use-of-Color check entirely and corrupted their 2.4.13 contrast measurement (restricted to a
  thin perimeter band meant for genuine rings, instead of the real interior change) — a
  high-contrast fill could be misreported as a "weak" indicator. `edge` now only counts as a
  shape cue when the interior did *not* also change.

## [0.2.0]

### Added
- Screen-reader persona ("Lakshmi"): ARIA/ACCNAME-tree emulation via
  `@guidepup/virtual-screen-reader`, a page-wide structural census
  (`screen-reader-census.json`), and five new deterministic WCAG checks (missing alt text,
  heading-level skips, duplicate unlabeled landmarks, bare-role announcements, silent live
  regions).
- `--persona keyboard|screen-reader|all` flag to select which persona's checks run.
- Functional test suite (`@playwright/test`) covering seeded-defect fixtures, persona
  parity/contract behavior, the live `serve`/`observe`/`step`/`finish`/`stop` session round
  trip, and the `trace.json`/`deterministic-findings.json` output contract.
- CI workflow (`.github/workflows/test.yml`) running the suite on every push/PR.
- CAPTCHA compatibility: page-scoped, human-approved suppression of the automation signal
  only on pages where a CAPTCHA is actually present.
- Claude Code plugin packaging (`.claude-plugin/`) so the tool can be installed as a plugin
  skill, alongside standalone/CLI use.

## [0.1.0]

### Added
- Initial release: deterministic keyboard-only accessibility runner (`scripts/runner.mjs`).
- Full-Chromium, keyboard-only page driving via Playwright, with a raw CDP session for the
  accessibility tree (ground truth for name/role/state).
- Deterministic WCAG AA checks for the keyboard persona ("Ade"): focus-indicator presence
  (2.4.7), color-only indicators (1.4.1), keyboard traps (2.1.2), skip links (2.4.1),
  positive `tabindex` (2.4.3), context changes on focus (3.2.1), and missing accessible
  names (4.1.2) — plus an informative AAA focus-appearance strength check (2.4.13).
- Evidence-linked output: `trace.json` (per-step trace), `deterministic-findings.json`
  (WCAG findings), and cropped focus-region screenshots.
- `scripts/setup-check.mjs` preflight dependency/browser check.
- Saved-scenario support (`*.test.yaml`, see `test-cases/TEMPLATE.test.yaml`) alongside
  ad-hoc `--url` runs.

[Unreleased]: https://github.com/ezufelt/keyboard-a11y-tester/compare/1.2.0...HEAD
[1.2.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/0.8.0...1.0.0
[0.8.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/0.7.0...0.8.0
[0.7.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/0.6.0...0.7.0
[0.6.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/0.5.0...0.6.0
[0.5.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/v0.2.0...0.5.0
[0.2.0]: https://github.com/ezufelt/keyboard-a11y-tester/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ezufelt/keyboard-a11y-tester/releases/tag/v0.1.0

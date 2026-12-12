# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-12-12

### Changed

- Rewrote `README.md` and `README.es.md`. Both now open by saying the repository is the
  SnipShot marketing site, and link to the app repository and to the live site at
  https://snipshotw3.vercel.app/. Phrases such as "una aplicación de captura de pantalla
  moderna" and "potentes funcionalidades de anotación" are gone, and the features table
  says what each feature does. The separate list of annotation tools moved into that
  table, and the app's tech-stack table became one sentence.
- Both READMEs now also cover `npm run clean`, the
  `page.tsx`/`content.tsx` split, the translation files and the Vercel deploy. It installs
  with `npm ci`, since the repository commits `package-lock.json`.
- Upgraded `framer-motion` 14.9.0 → 15.0.2. The site needed no code changes.
- Updated Next.js and `eslint-config-next` 16.4.5 → 16.5.1, and `lucide-react`,
  `simple-icons`, `tailwind-merge`, Tailwind CSS, the Radix UI primitives and the Node
  and React types to their current patches and minors. TypeScript 7 and ESLint 10 stay
  out for the same reasons as in 0.5.1.

### Security

- Patched `cross-spawn` 7.0.6 → 7.1.2, which closes three injection bugs on Windows:
  GHSA-ghv9-86vm-4v8m (CVE-2026-137199, critical), GHSA-m6qr-m48x-3xhh (CVE-2026-137198,
  high) and GHSA-w3gc-668g-rf8f (CVE-2026-137197, high). Only ESLint uses it here.
- Patched `minimatch` 10.2.6 → 11.0.12 (GHSA-g3hv-75wg-m249, CVE-2026-118764, and
  GHSA-c859-jr93-m5j4, CVE-2026-140006, both moderate) by updating `typescript-eslint`
  to 8.75.0, which accepts version 11. `npm audit` now reports 0 vulnerabilities.

## [0.5.1] - 2026-11-03

### Changed

- Updated React and React DOM 19.3.0 → 19.3.1, `eslint-config-next` 16.4.0 → 16.4.5 to
  match Next.js, and `framer-motion`, `lucide-react`, `simple-icons`, Tailwind CSS and the
  Radix UI primitives to their current patches and minors. None of them required code
  changes. TypeScript 7 and ESLint 10 stay out, because `typescript-eslint` 8.72.1 accepts
  TypeScript below 6.1 and three plugins that `eslint-config-next` depends on
  (`eslint-plugin-react`, `eslint-plugin-import`, `eslint-plugin-jsx-a11y`) accept ESLint
  up to 9.

### Security

- Upgraded Next.js 16.4.0 → 16.4.5, which closes three advisories first patched in
  16.4.1. Two are critical unauthenticated remote code executions, one in `use cache`
  functions that return typed arrays (GHSA-673q-mjm6-r5xr) and one in the Image
  Optimization API when it handles SVG files (GHSA-2464-fhr4-w9xw). The third is a
  denial of service in App Router Server Actions (GHSA-p3m5-59mp-jv5r, CVE-2026-94482,
  high). The site defines no `use cache` functions and no Server Actions.
- Patched `zod` 4.6.5 → 4.6.7 (GHSA-mrhx-c7xc-m3w5, CVE-2023-54404, high), which could
  exhaust memory while validating oversized constrained collections. It arrives through
  `eslint-plugin-react-hooks`, whose `^3.25.0 || ^4.0.0` range already admits the fix, so
  no override was needed.
- `braces` 3.0.3 no longer counts against the audit: GitHub withdrew GHSA-vfj7-8cjw-p6xm
  on 2026-10-23.
- `minimatch` 3.1.5 and 10.2.6 remain exposed to GHSA-g3hv-75wg-m249 (CVE-2026-118764,
  moderate), a denial of service through globparts amplification. Only 11.0.1 fixes it,
  and every parent in the tree still declares `^3` or `^10`, ESLint 10 included. It is
  reachable only from lint tooling, through ESLint, its plugins and `typescript-eslint`,
  and `npm audit` reports that chain as 16 moderate findings. Its suggested `--force`
  fix would downgrade ESLint to 4.0.0 and `eslint-config-next` to 12.0.4.

## [0.5.0] - 2026-10-10

### Changed

- Upgraded `framer-motion` 13.3.0 → 14.1.0. The major only removes internal APIs, and
  the site imports nothing but `motion` and `useReducedMotion`, so no code changed.
- Updated `eslint-config-next` 16.3.5 → 16.4.0 to match Next.js, and `lucide-react`,
  `simple-icons`, the Radix UI primitives and `@types/node` to their current patches and
  minors. `@types/node` stays on 24.x, the Node LTS the site runs on.

### Security

- Upgraded Next.js 16.3.5 → 16.4.0, which closes seven advisories. The critical one,
  GHSA-vcvr-r3jv-pc5j, is a remote code execution in `next/og`'s `ImageResponse`, which
  the site does not import. The other six are a server-side request forgery in Image
  Optimization (GHSA-cjq9-62q9-8jv4, high), two cache-poisoning bugs in SSG and ISR
  rendering (GHSA-4jqv-mc3x-m676, GHSA-mcj8-r9mp-w47p), Draft Mode content leaking
  through a pending `use cache` fill (GHSA-3w37-wq28-93x7), and information disclosure in
  metadata image routes (GHSA-f87g-xv8r-7p7x) and in the development server's MCP
  endpoint (GHSA-39w2-rjm5-chcv). 16.3.8 was the first release to fix all seven.
- Patched three transitive packages, each inside its parent's semver range, so no
  override was needed. `sharp` 0.35.4 → 0.35.5 (GHSA-wq5f-xc86-pv6w, CVE-2026-96889 in
  its bundled librsvg) fits the `^0.35.4` that Next.js 16.4.0 declares. `source-map-js`
  1.2.1 → 1.2.2 (GHSA-68fv-2mgg-jv7q, event-loop denial of service through indexed
  source-map section offsets) arrives through `postcss` and Tailwind CSS.
  `brace-expansion` 1.1.18 → 1.1.21 and 5.0.9 → 5.0.12 (GHSA-6j4f-fj2g-mc7p,
  GHSA-qhr7-859c-m2p7, GHSA-q2hr-2g5m-vwhr, denial of service through nested brace
  patterns) arrives through `minimatch` in ESLint and its plugins.
- `braces` 3.0.3 remains exposed to GHSA-vfj7-8cjw-p6xm, a stack-exhaustion denial of
  service through deeply nested patterns, because no patched release exists. It is only
  reachable from lint tooling, via `eslint-config-next` → `@next/eslint-plugin-next` →
  `fast-glob` → `micromatch`. `next build` no longer runs ESLint, so it executes only
  under `npm run lint`, against globs from the project's own config. `npm audit` reports
  that one chain as 5 high-severity findings. Its suggested `--force` fix would
  downgrade `eslint-config-next` to 14.2.35, which fixes nothing.

## [0.4.1] - 2026-09-15

### Changed

- Updated React and React DOM 19.2.8 → 19.3.0 with their type definitions,
  `eslint-config-next` 16.3.1 → 16.3.5 to match Next.js, and `framer-motion`,
  `lucide-react`, `simple-icons` and `tailwind-merge` to their current minors. None of
  them required code changes.

### Security

- Upgraded Next.js 16.3.1 → 16.3.5, which closes two critical remote code execution
  advisories: GHSA-p293-qw3h-jr36, on Windows-hosted servers, and GHSA-2xp9-vwfh-vxw4, in
  the Image Optimization API when it handles AVIF files. 16.3.3 was the first patched
  release.
- Patched two high-severity transitive advisories. `sharp` 0.35.3 → 0.35.4
  (GHSA-rgj7-g3m4-5g8c, vulnerabilities in its bundled libheif) arrived with Next.js
  16.3.5, which now requires `^0.35.4` itself, so no override was needed. `js-yaml` 4.3.1
  → 4.3.2 (GHSA-2883-xcg3-v3hh, `maxTotalMergeKeys` did not limit CPU use for empty merge
  sources, reached via `eslint` → `@eslint/eslintrc`) fell inside its parent's `^4.3.0`.
- `npm audit` reports 0 vulnerabilities.

## [0.4.0] - 2026-08-15

### Added

- Redesigned the homepage around the app's own artifact: the hero sits inside a real
  selection rectangle with the eight drag handles, framing guides, a dimmed surround and
  a pixel readout that measures the frame's border box through a `ResizeObserver`, so it
  tracks the viewport the way it would over a live selection.
- A type system with three roles where there was one flat stack. It leads with the app's
  own fonts, Segoe UI Variable Display for headlines, Segoe UI Variable Text for reading
  and Cascadia Code for dimensions and versions, which is the same optical split Windows
  11 uses. Bricolage Grotesque, Public Sans and IBM Plex Mono back them up for anyone not
  on Windows, and they carry `preload: false`, so a Windows visitor downloads no fonts at
  all.
- The six product screenshots now appear on the homepage, laid out as a contact sheet
  with a staggered middle column. They previously existed only on `/features`.
- The annotation section draws what each tool does. Picking one from the list renders its
  mark on a capture surface: the shapes, a freehand stroke, a marker crossing two lines of
  text, crop corners, a rotation arc. It named nine tools before without showing a single
  one of them.
- Three feature cards the app ships but the site never listed: copy to clipboard, the
  update check that reads GitHub Releases from Settings, and the accessible control
  names introduced in SnipShot 1.2.0.
- `/features`, `/tools` and `/technology` now render the header and footer. Only the
  homepage mounted them, so every sub-page dropped the navigation, the language selector
  and the theme toggle. Both now live in the root layout, which also removes the `<main>`
  wrapper each page was declaring for itself.
- `PageHeader` and `PageCTA`. The three sub-pages repeated their heading block and their
  closing call to action verbatim; only the CTA's description differed.
- A 404 page. The route fell through to Next's default, which never got designed. It now
  opens with an empty selection reading `0 × 0 px`, says the address matches no page, and
  offers the way back plus the three sections.
- The hero's accent word carries the highlighter as ink and hands it to the stroke on
  hover: the word returns to the text color while the amber line draws in from the left.
  The accent stays visible without hovering, which is all a touch screen ever gets.

### Changed

- Repalette: a blue-violet ink and an azure selection stroke replace the default blue,
  with an amber that appears only as the highlighter mark under the hero's accent word.
  Verified at AA in both themes — 17.7:1 body text on light, 15.6:1 on dark, and no pair
  below 4.6:1.
- Every homepage section had the same shape: centered heading, uniform card grid,
  centered ghost link. They now differ structurally — contact sheet, floating toolbar on
  a banded surface, and a two-column spec sheet with a sticky column.
- Rewrote the site's copy to cut marketing filler and say what the app does. "Mejora tu
  productividad con capturas de pantalla profesionales" became the fact a visitor
  actually needs, that the package installs by sideload rather than from the Microsoft
  Store. Sentences like "Elige el modo perfecto para cada situación" and "descubre la
  diferencia" are gone; the feature copy now names the five modes, the three color
  formats and the shapes the toolbar really draws.
- The three sub-pages carried English `metadata` while the site renders `lang="es"` and
  defaults to Spanish. Their titles and descriptions are now Spanish, and they list the
  page's actual contents instead of trailing off in "and more".
- Focus is now visible site-wide as an offset outline in the selection azure, and
  `prefers-reduced-motion` collapses the hero's load sequence.
- Rebuilt the three sub-pages in the homepage's language: `/features` alternates full
  screenshots against the copy, `/tools` is a two-column reference whose icons keep the
  floating toolbar's button chrome, and `/technology` is a spec sheet of hairline rows
  with the versions set in tabular mono.
- The additional-features grid is now reachable. `AdditionalFeatures` was exported but
  never rendered, so the twelve entries — OCR, clipboard, the update check, accessibility
  — existed only in the data layer. It closes the `/features` page.
- `/features` alternates its rows with `order` instead of `direction: rtl`, which flipped
  the text's bidirectionality along with the column.
- The back link is no longer `position: fixed`. It sat at the top-left corner, where it
  collided with the header this release adds to those pages, and it now opens the page
  heading as an inline mono link.
- The floating navigation adopts the rest of the system — hairline border, 12 px corners
  instead of a full pill, and a surface opaque enough (`background/85`) that scrolling
  content no longer reads through the bar and slices the text behind it. It also takes
  its surface at 12 px of scroll rather than 50.
- The current route is marked in the navigation, with an azure underline on desktop, a
  square marker in the mobile menu, and `aria-current="page"` in both. Now that the
  header renders on every route, there was nothing telling you where you were.
- The footer moves onto the same system as the rest of the site: hairline `--rule`
  borders, column labels in mono, and the wordmark matching the header's weight. It is
  seen four times as often since the header and footer moved into the root layout.
- Split the amber into two tokens. The stroke colour reads 1.79:1 against the light
  background, which is fine for a decorative line and nowhere near enough for a word, so
  `--highlighter-ink` carries the text at 4.16:1, past the 3:1 that 72 px type needs.
- The annotation and download sections were both a bordered box with everything centred
  inside it, which is the shape this redesign set out to remove. Neither has a box now:
  the tools sit in a list beside their canvas, and the download splits its pitch from a
  spec sheet listing the system, the architectures, the licence and where the package
  lives. The three requirement chips became four rows that actually answer what you need
  before downloading.
- The sub-page closer lost its box too, and now reads as a heading and description on one
  side with the download and its system requirement on the other, matching the home.
- Below `lg`, the tool picker is a horizontal strip in the shape of the app's floating
  toolbar. Stacked vertically its nine rows ran 514 px tall and pushed the canvas, which
  is the point of the section, well past the fold. The section is 780 px on a 390 px
  screen now, down from 1231.

### Fixed

- The header's scroll listener wrote state on every scroll event even when the value was
  unchanged, and registered without `{ passive: true }`, so the browser could not
  decouple it from scrolling.
- The hero and download eyebrows broke mid-phrase on narrow screens — "Windows 11 ·
  Gratis · Código / abierto". Their letter-spacing now opens up from `0.1em` at `sm`
  rather than being set at `0.18em` everywhere.
- The tool strip's grid column needed `min-width: 0`. A grid item defaults to
  `min-width: auto` and grows with its content, so `overflow-x` never engaged and the
  strip spilled the whole page sideways instead of scrolling inside itself.
- Jumping to `#tools` or `#download` left the heading underneath the fixed header. The
  hook that handles clicks only offset by 25 px, and opening a URL with the hash already
  in it never went through the hook at all. A `scroll-margin-top` on the anchored
  sections covers both.
- Synced the site's content with SnipShot 1.2.0. The capture-mode card said "4 capture
  modes"; the app's `CaptureMode` enum has five, counting the color picker.
- Corrected the C# version in the tech stack, 12 → 14. SnipShot targets .NET 10, whose
  default language version is C# 14.
- Sharpened four feature descriptions against the app's current behaviour: auto-save and
  start-with-Windows are on by default, start-with-Windows launches hidden in the tray,
  hotkey captures raise a native notification, and zoom works with Ctrl+wheel and
  fit-to-window.
- Refreshed the site's own tech-stack table in both READMEs, which 0.3.0 left behind:
  Next.js 16.1.1 → 16.3.1, React 19.2.3 → 19.2.8, Framer Motion 12.x → 13.x, and
  TypeScript 5.x → 6.x. Node.js 20.9 stays the floor — that is what `next@16.3.1`
  declares in `engines`.
- Gave Lucide React a version in that table, 1.x. It was left unversioned back when the
  package sat on 0.x and its version churned without meaning; 0.3.0 moved it to 1.31.0.
- Added a `simple-icons` row (16.x), the only visible dependency the table omitted, and
  split the two icon rows by role so they no longer read alike: Lucide draws the UI
  icons, `simple-icons` the brand marks.

### Removed

- `components/grid-background.tsx`, a full-screen canvas that redrew roughly 2,000 dots
  every frame in an unbounded `requestAnimationFrame` loop, ignored
  `prefers-reduced-motion`, and re-applied `ctx.scale(dpr, dpr)` on every resize without
  resetting the transform. A static CSS pixel grid replaces it.
- Three translation keys the redesign orphaned: `toolsSection.more`, `techSection.more`
  and `download.architectures`, plus the `additionalFeatures` badge that read "Y mucho
  más...", and `download.badge`, whose "Open Source · Licencia MIT" the new spec sheet
  says with the licence row.
- The footer's licence entry was a dimmed `<span>` sitting in a list of links, so it read
  as one that had broken. It links to the repository's LICENSE now.

## [0.3.0] - 2026-08-15

### Changed

- Upgraded Next.js 16.2.11 → 16.3.1, which brings Turbopack build caching, lower
  dev-server memory use, and native Node.js streams in the App Router rendering layer.
- Upgraded four dependencies across a major boundary, none of which required code
  changes: `lucide-react` 0.562.0 → 1.31.0, `framer-motion` 12.34.2 → 13.1.0,
  `@vercel/analytics` 1.6.1 → 2.0.1, and TypeScript 5.9.3 → 6.0.3.
- Aligned `@types/node` with the runtime it actually targets, 20.x → 24.x (Node 24 LTS).
- Updated React and React DOM 19.2.3 → 19.2.8, `eslint-config-next` 16.2.6 → 16.3.1, and
  the Radix UI, Tailwind CSS, `simple-icons`, and `tailwind-merge` lines to their current
  patches and minors.

### Removed

- `experimental.viewTransition` from `next.config.ts`. Next.js 16.3 dropped the flag and
  now fails the build on it as an unrecognized key. The project never rendered React's
  `<ViewTransition>` component, so the flag was dormant and removing it changes nothing.

### Security

- Patched two high-severity transitive advisories: `js-yaml` 4.3.0 → 4.3.1
  (GHSA-5p4m-2wfm-xmqj, quadratic CPU consumption resolving `!!omap`, reached via
  `eslint` → `@eslint/eslintrc`) and `nanoid` 3.3.17 → 3.3.18 (GHSA-2v37-7h3g-55p8,
  custom generators loop indefinitely when size is zero, reached via `postcss`). Both
  fixed versions fell inside their parents' semver ranges, so nothing was downgraded.
- Removed the last two dependency `overrides`. `next@16.3.1` now declares `postcss`
  8.5.23 and `sharp` ^0.35.3 on its own, making both pins redundant — and the `postcss`
  pin had started forcing next's nested copy *past* the version next deliberately pins.
- `npm audit` reports 0 vulnerabilities across 506 packages, and GitHub Dependabot
  reports no open alerts.

## [0.2.0] - 2026-08-03

### Added

- Internationalization (Spanish/English) built on a React context with `localStorage`
  persistence and typed translation dictionaries under `i18n/`.
- Functional language selector wired to the locale context.
- Animated canvas dot-grid background with two soft glow centers, slow drift, a
  breathing pulse, HiDPI support, and theme awareness via `resolvedTheme`.
- Security headers applied to all routes: `X-Frame-Options`, `X-Content-Type-Options`,
  `Referrer-Policy`, `Permissions-Policy`, and `Strict-Transport-Security`.
- Vercel Analytics integration in the root layout.
- Separate `README.md` (English) and `README.es.md` (Spanish) with cross-language
  navigation links, replacing the single bilingual README.
- `CLAUDE.md` documenting stack, structure, i18n rules, and dependency policy.

### Changed

- Redesigned the UI: oklch cool-tinted neutral palette in light mode, navy-charcoal in
  dark; centered hero with revised spacing and typography; refined card styling across
  all sections; slimmer header with subtle backdrop blur and compact nav; tighter footer.
- Data files in `data/` now export locale-aware getter functions instead of static
  constants.
- Sub-page content was extracted into client components so `page.tsx` can keep its
  server-side `metadata` export.
- Root layout is wrapped in `LocaleProvider`.
- Site metadata now points at the `snipshotw3.vercel.app` domain, with a new Open Graph
  image and `summary_large_image` Twitter card.

### Fixed

- Mode toggle now shows the Monitor icon when the system theme is selected, reading the
  theme value directly instead of relying on CSS `dark:` classes.

### Security

- Upgraded Next.js 16.1.1 → 16.2.11 across several rounds, resolving DoS, SSRF, cache
  confusion, and middleware bypass advisories.
- Patched transitive dependencies flagged by npm audit and Dependabot, including
  `@babel/core` (GHSA-4x5r-pxfx-6jf8), `js-yaml` (GHSA-h67p-54hq-rp68), `sharp`
  (GHSA-f88m-g3jw-g9cj), `postcss` (GHSA-r28c-9q8g-f849, GHSA-6g55-p6wh-862q,
  GHSA-qx2v-qp2m-jg93, GHSA-fxqj-rqcc-2cmp), `fast-uri` (GHSA-7p8r-x3mc-p8w7),
  `brace-expansion` (GHSA-rgw5-rvv9-x895), plus `flatted`, `picomatch`, `minimatch`,
  and `ajv`.
- Pruned the dependency `overrides` from eight pins to the two that are genuinely
  load-bearing (`sharp`, `postcss`). The rest were validated against natural dependency
  resolution and found obsolete — several were holding packages *below* their safe
  natural versions, and the `ajv` pin was itself responsible for pulling `fast-uri` into
  the tree.
- Recorded an explicit `allowScripts` approval for `unrs-resolver@1.11.1`, a dev-only
  transitive dependency of `eslint-config-next`.
- `npm audit` reports 0 vulnerabilities.

## [0.1.0] - 2026-01-13

### Added

- Initial SnipShot landing page: Next.js App Router structure, global styles, and the
  home, features, technology, and tools pages.
- Reusable layout, UI, and icon components; shared configuration, data, and type modules.
- Project assets (screenshots, logo, preview GIF), README, and LICENSE.

[Unreleased]: https://github.com/dony-aep/snipshot-landing/compare/main...HEAD
[0.5.1]: https://github.com/dony-aep/snipshot-landing/compare/d9c4c43...main
[0.5.0]: https://github.com/dony-aep/snipshot-landing/compare/050124c...d9c4c43
[0.4.1]: https://github.com/dony-aep/snipshot-landing/compare/63fda97...050124c
[0.4.0]: https://github.com/dony-aep/snipshot-landing/compare/ca6d280...63fda97
[0.3.0]: https://github.com/dony-aep/snipshot-landing/compare/0602290...ca6d280
[0.2.0]: https://github.com/dony-aep/snipshot-landing/compare/060b16f...0602290
[0.1.0]: https://github.com/dony-aep/snipshot-landing/commits/060b16f

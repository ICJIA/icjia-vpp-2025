# Changelog

All notable changes to the Violence Prevention Plan for Illinois: 2025-2029 web application.

---

## Security Summary

This application is deployed as a **static site on Netlify** with no server-side code, which eliminates entire classes of vulnerabilities (SQL injection, SSRF, auth bypass, etc.). The following security measures are in place:

- **Content Security Policy (CSP)**: Restrictive policy with `default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'`. The only external source is the self-hosted Plausible analytics endpoint; fonts, icons, and styles are self-hosted (no jsDelivr / Google Fonts dependency). Shipped via `astro/public/_headers`.
- **HTTP Security Headers**: Full suite including HSTS (1 year + preload), X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy strict-origin-when-cross-origin, Permissions-Policy (camera/mic/geo/payment denied), Cross-Origin-Opener-Policy same-origin.
- **No external scripts/styles**: Fonts (`@fontsource`), icons (astro-icon inline SVG), and CSS are self-hosted and bundled — the only third-party request is the deferred Plausible analytics script.
- **Input Sanitization**: XSS prevention in the search-highlight module — query and content are HTML-escaped before any `<mark>` insertion; search queries limited to 50 characters.
- **No Persistent Storage**: Only sessionStorage used for theme preference — no cookies, no user data stored.
- **Domain Redirect**: Legacy `vpp-2025.netlify.app` redirects to `vpp.icjia.illinois.gov` with 301.
- **Cache Strategy**: HTML files always revalidate (`max-age=0, must-revalidate`); hashed `/_astro/*` assets immutable for 1 year.

**Known limitations**: CSP keeps `'unsafe-eval'` (required by Alpine.js's expression evaluator) and `'unsafe-inline'` (for the inline no-flash theme script + Alpine island handlers), mitigated by the restrictive `default-src`/`connect-src` and `object-src 'none'`.

---

## Accessibility Summary

This application targets **WCAG 2.1 AA compliance** and **Illinois IITAA 2.1 Standards**. As of 2026-06-11, **axe-core reports 0 violations across all 16 pages (AA)** and **Lighthouse reports A11y:100 on all 16 pages** (full Lighthouse on the home page: Performance 100, A11y 100, Best Practices 100, SEO 100 desktop; A11y 100 mobile).

### Accessibility Features
- **Color contrast**: 8:1+ ratios in both light and dark themes (exceeds AA 4.5:1 requirement)
- **Skip links**: Full keyboard navigation with visible skip-to-content links
- **Screen reader support**: `#announcer-polite` / `#announcer-assertive` aria-live regions in `BaseLayout.astro` (search announces result counts), proper landmark roles, aria-labels on all interactive elements
- **Touch targets**: 44px minimum enforced on all interactive elements
- **Reduced motion**: Global `prefers-reduced-motion` support disabling all animations, including page transitions
- **Form accessibility**: Labels, aria-describedby, aria-required, live regions for validation feedback
- **Heading hierarchy**: Proper semantic heading order (H1 > H2 > H3) verified across all pages
- **Theme support**: Dark/light themes (session-only, defaults dark) with a no-flash inline `<head>` script preventing FOUC
- **Images**: Descriptive alt text on all content images, decorative elements marked `aria-hidden="true"`
- **Focus indicators**: 3px outline with 2px offset on all focusable elements, visible in both themes

### Audit History
| Date | Tool | Result |
|------|------|--------|
| 2026-09-16 | WCAG 2.1 AA evaluation (WCAG-EM, all 50 success criteria, every page, both themes; Playwright + axe-core 4.13.0 + pixel measurement) | Web pages partially conformant: 11 failures across 9 success criteria (1.1.1, 1.4.3, 1.4.10, 1.4.11, 1.4.13, 2.4.4, 2.5.2, 2.5.3, 3.1.1). All 11 fixed and re-measured in [2.3.1]. The plan PDF (untagged) was found not to conform and is not part of that release |
| 2026-07-17 | SiteImprove (production = pre-migration Nuxt site) | All 38 Level A + all 11 Level AA rules 100/100; only sub-100 items are 3 AAA rules + 1 editorial check. Branch-only light-mode AA fixes applied in [2.1.1] |
| 2026-06-11 | axecap + lightcap (Astro) | axe AA: 0 violations / 16 pages; Lighthouse A11y:100 / 16 pages; home full audit 100×4 desktop + A11y:100 mobile |
| 2026-04-13 | axecap + lightcap | axe AA: 0 violations / 13 pages; Lighthouse: A11y:100, BP:100, SEO:100 on all 13 pages |
| 2026-04-11 | axe-core 4.11.2 | 0 violations / 13 pages (desktop AA, mobile AA, best practices — 39 audits total) |
| 2026-04-08 | Google Lighthouse | CLS eliminated on all pages; avg perf 77→93; a11y 100 on all pages |
| 2026-03-24 | axe-core 4.10.2 | 0 violations / 20 pages |
| 2025-12-22 | axe-core | 98.8% compliance (all issues fixed) |
| 2025-10-29 | Google Lighthouse + axe | Full audit, all issues resolved |
| 2025-09-15 | Lighthouse | Skip link audit, footer fixes, dark mode fixes |
| 2025-08-11 | Lighthouse | Accessibility + performance optimization |

---

## [2.3.3] - 2026-12-31 — Shared links show their picture on every page

- Eight pages (Download, Highlights and the pages of the plan) gave the address of their preview picture as a path, without the site's name, so Facebook, LinkedIn and messaging apps could not load it. Every page now gives the whole address.

## [2.3.2] - 2026-09-16 — The accessibility statement uses W3C's conformance label

- **"Substantially conform" is gone.** It is not a W3C term. Following the W3C Accessibility Statement Generator, the website is now described as **fully conformant** with WCAG 2.1 at Level AA — "the content fully conforms to the accessibility standard without any exceptions".
- **The claim rests on evidence.** On September 16, 2026 every page was evaluated by hand, in both color themes, against every WCAG 2.1 Level A and AA success criterion. The eleven failures it found were fixed in 2.3.1 and confirmed on the live site: axe-core reports 0 violations in 32 runs across all 16 pages in both themes, no page scrolls sideways at 320px even with a citation tooltip open, and `/plan/` answers with a real 301.
- **Scope is stated.** The status covers every web page, in both themes. A new "Limitations and alternatives" section says the downloadable PDF of the plan has not yet been made accessible, names the site's web pages as the plan's accessible version, and offers the plan in another format, including an accessible PDF, on request. The testing section adds the evaluation by hand.

## [2.3.1] - 2026-09-16 — The eleven failures from the WCAG 2.1 AA evaluation, fixed

The September 16, 2026 WCAG 2.1 Level AA evaluation of the live 2.3.0 site (WCAG-EM, all 50 success criteria, every page in both themes and at phone and desktop widths) found the web pages partially conformant: 11 failures across 9 success criteria. This release fixes all eleven. Each fix was re-measured with the method the evaluation used to find it, on the unmodified 2.3.0 build and on this one, both served locally with the headers from `public/_headers` (CSP enforced), in both themes. The numbers below are before → after.

### Fixed
- **Home: the plan-cover link was named for a picture it is not** (1.1.1, 2.4.4). Its `aria-label` and alt text read "Youth violence prevention summit participants collaborating on community safety initiatives"; the image is the plan's front cover, and the link goes to the download page. The `aria-label` is removed and the alt text now names the link: "Front cover of the Statewide Violence Prevention Plan for Illinois: 2025-2029. Opens the download page." (`data/home.js`, `HomeHero.astro`).
- **Goals and Recommendations: Figure 1's text existed only as pixels** (1.1.1). The figure defines each level of the social-ecological model with examples, and none of it was on the site as text (0 of 10 distinctive phrases on any page). A closed-by-default "Text version of Figure 1" disclosure (`<details>`) now follows the figure with every word in it: each of the four levels as a heading with its two points in a nested list, then the four circle labels. The figure's alt text is shortened to "Where Violence Prevention Efforts Occur: the social-ecological model (text version below)". The transcription was read from the 8001×4500 source image and checked against tesseract OCR of the same image; the plan PDF has no text layer for the figure. The text now also reaches site search and the JSON and YAML exports, which regenerate from the chapter (`goals-and-recommendations.mdx`; summary styles in `global.css`).
- **References: 868px wide at 320px** (1.4.10). Five URLs used as link text are single unbreakable words. Reference links now take `overflow-wrap: anywhere`, which breaks a link only when it cannot fit its line (`global.css`).
- **Citation tooltips on Executive Summary, Public Health Approach and Goals and Recommendations** (`scripts/references.js`):
  - **1.4.10:** at 320px, 5 of 15 tooltips widened the page to 388–416px and were cut off at the edge. The width is now capped at the viewport less 16px each side, long URLs may break anywhere, and the box is clamped inside the viewport and repositioned if the viewport's width changes while one is open.
  - **1.4.13:** a tooltip opened by hovering ignored Escape and sat over the paragraph. Escape is now handled at document level and closes any open tooltip, however it opened. It stays open while the citation or the tooltip is hovered, or while the citation has keyboard focus or was clicked; a keyboard-opened tooltip used to close when the mouse merely passed over the citation.
  - **2.5.2:** it opened on `touchstart`, stayed up for 4 seconds after a finger slid off, and a mouse press opened it through the focus the press gave the citation. The touch handler and its timer are gone; pointers open it on `click` (the up-event), and focus that arrives during a press waits for the click.
  - **Focused citation kept visible** (the evaluation's advisory A1): the tooltip is now sized before it is measured and placed wholly above or below the citation. Citations covered by their own tooltip: 2 → 0 at 1280px, 1 → 0 at 768px, 4 → 0 at 375px.
- **Footer: the inline ICJIA link was set apart only by a faint underline** (1.4.11): 2.01:1 dark and 1.62:1 light against the footer. The underline is now solid in the link colour, 9.90:1 and 5.79:1, and thickens to 2px on hover and focus (`Footer.astro`).
- **Theme switch contrast** (1.4.11). In the light theme at 480px and narrower, where its text label is hidden, the track was 1.47:1 against the pill, the knob 1.62:1 against the track and the sun icon 2.62:1. With the track at `on-surface/70` and the sun at `#c2410c` they measure 5.27, 5.80 and 4.71:1 there, and at least 4.74, 5.80 and 3.81:1 in every light-theme width and hover state. In the dark theme the white knob on the light-blue track was 1.80:1; the knob is now the dark background colour, 9.90:1 (`ThemeToggle.astro`).
- **Theme switch name** (2.5.3). In the light theme it showed "Light" but was named "Toggle dark mode", so "click Light" did nothing for a voice-control user. The visible label is now always "Dark" and the name "Dark mode", with on/off in `aria-checked`. "Dark mode" was tried as the visible label and rejected: it wraps "READ THE PLAN" to three lines at 960–1010px.
- **Download: "Read Online" hover text below 4.5:1 in the light theme** (1.4.3): 4.44:1 in pixels, 4.49:1 by axe-core. Its light-theme text is now emerald-800 `#065f46`: 6.23:1 hovered, active and focused-and-hovered, 7.23:1 at rest (`download.astro`).
- **`/plan/` served a meta-refresh page with no `<html lang>`** (3.1.1). It is now a real 301 to `/plan/front-cover/` in `public/_redirects`, for both `/plan` and `/plan/`, and `src/pages/plan/index.astro` is deleted, as the site documentation's traps section suggested. `/plan` now takes one hop instead of two. The `netlify.toml` note and the sitemap-filter comment in `astro.config.ts` point to the new rule.

### How each fix was verified
- **Names (F1, F9):** Chrome's accessibility tree. The cover link is named by the new alt text in both themes at 1280 and 375px, with no `aria-label`. The switch is "Dark mode" and contains its visible label "Dark" in both themes, in both states, in the header (1280px) and the drawer (600px); `aria-checked` follows the theme; axe-core's `label-content-name-mismatch` goes from 1 violation to 0.
- **Figure 1 (F2):** every line of the figure appears in the text version in order — the title, each level's heading (Societal, Community, Relational, Individual) and its two points, then the four circle labels — checked against the 8001×4500 source image; 10 of 10 test phrases are now on the Goals page and in the JSON export (0 before). The disclosure is announced collapsed, opens and closes with Enter and Space, and has a 44px target with a 2px primary focus outline.
- **Reflow (F3, F4):** `scrollWidth` at 320×640 and 320×256 on all 18 URLs in both themes: References 868 → 320, nothing else over 320. With each of the 15 tooltips opened by focus (both themes), by click and by tap, the widest page goes from 416 to 320px; opened by focus, every tooltip sits within 16–304px, also at 320×256 and after resizing from 1280 to 320px with one open. At 1280px all nine reference links are unchanged, and at 320px the four that already fitted keep the same line breaks.
- **Tooltip behaviour (F5, F10):** hover, then Escape with the pointer on the citation or on the tooltip: visible → hidden, and it stays hidden; it stays open over 5 seconds of hover and 3 seconds on the tooltip itself. Keyboard: Tab opens, Escape closes, Enter reopens, Tab away closes. Touch (CDP emulation, 390×844): after touchStart alone visible → hidden; slide 150px off and lift, visible → hidden; a tap opens on release and stays open (it used to close after 4 seconds) until a tap elsewhere. Mouse, with the hover tooltip dismissed: a press without release leaves it closed, the release opens it, and pressing, dragging off and releasing leaves it closed.
- **Contrast (F6, F7, F8):** computed colours and rendered pixels. The footer underline is a continuous 308px row at 9.90:1 and 5.79:1. The switch's track, knob and icon were measured in both themes at 1280, 600 and 375px, at rest and hovered. "Read Online" was measured at rest, hovered, active, keyboard-focused and focused-and-hovered in both themes, with axe-core passing each light-theme state.
- **`/plan/` (F11):** `/plan/` 200 (a 360-byte stub with no `<html>` or `lang`) and `/plan` 301 → `/plan/` become 301 → `/plan/front-cover/` for both, on a local server applying `_redirects` and `_headers` and again under Netlify CLI 26.1.0 `netlify dev`. The destination page has `lang="en"`.
- **No regressions:** axe-core 4.13.0 WCAG 2.1 A/AA on all 18 URLs × both themes × 1280 and 375px: 0 violations (72 runs), and 0 in 12 more runs with Figure 1's text version open, a citation tooltip open, the drawer open and Read Online hovered. Keyboard: both header menus open with Enter, take Tab and close with Escape; the drawer opens with Enter, keeps focus inside and returns it to the menu button on Escape; search announces "12 results found" and Tab reaches the results; the switch toggles with Space and Enter. The desktop header wraps exactly as in 2.3.0 from 960 to 1920px. No CSP violations or page errors in any run.

### Not in this release
- The accessibility statement and the plan PDF, which the evaluation also assessed, are being handled separately.

Verified: `pnpm build` clean, 17 pages (the `/plan/` stub is no longer built) and 14 sitemap URLs. The JSON and YAML exports regenerated with Figure 1's text in the Goals chapter (39,515 → 41,246 characters).

## [2.3.0] - 2026-09-16 — An accessibility statement, linked from every page

The site had no accessibility statement: no page naming the standard it meets, and no route for a visitor who hits a barrier to report it. The 2026-09-16 Accessibility Check in the ICJIA documentation index flagged this as the site's one gap. The new page follows the agency's existing statement for Safe From the Start (`sfs.icjia.illinois.gov/accessibility.html`) section for section. Every claim in it was checked against this site, and claims that did not hold here were left out.

### Added
- **`/accessibility/`** (`src/content/accessibility.md`), rendered by the existing `[...slug].astro` catch-all, so no route changes were needed; the sitemap picks it up automatically. Sections: conformance status (substantially conforms to WCAG 2.1 AA, tied to IITAA 2.1 and ADA Title II), measures to support accessibility, how the site is tested (axe-core, Lighthouse, Siteimprove; a self-evaluation, not a certification), technical specifications, and feedback via `cja.info@illinois.gov`. Last reviewed September 16, 2026.
- **"Accessibility" footer link** beside "Privacy" (`src/data/nav.js`). The comment above `footerLinks` no longer reads as a reason not to link an accessibility page: the unmigrated legacy `/docs/accessibility` was an audit report, not a statement.

### Fixed
- **The footer's "Accessibility" aria-label said "View Accessibility Audit Report"**, a Nuxt-era mapping in `Footer.astro` that sat dormant until a link used it. On a link to a statement it would have announced the wrong page to screen-reader users and failed WCAG 2.5.3 Label in Name. It is now "View Accessibility Statement".

### How each claim in the statement was verified
- **Landmark regions** (header, navigation, main, footer): live DOM.
- **Keyboard use and visible focus**: every tab stop on the live home page (22) and executive summary showed an author outline or the browser focus ring; the search box shows a border and ring on focus; "Read the Plan" opens with Enter, Tab moves into it, Escape closes it; on the local build at phone width the drawer opens with Enter with focus inside, and Escape closes it and returns focus to the menu button.
- **Skip to main content**: the first tab stop; Enter moves focus to `#main-content`.
- **AA text contrast in both themes**: dark (default) from the 2026-09-16 audit, 162/162; light by running axe-core 4.11.2 WCAG 2.1 A/AA with `sessionStorage.theme = "light"` on six live pages: 0 violations, 296 contrast nodes passing.
- **Reduced motion**: the served CSS gates entrance animations and smooth scrolling behind `prefers-reduced-motion`, and the scroll-to-top and TOC scripts check `matchMedia`.
- **Search result announcements**: `search.astro` writes the result count to the `#announcer-polite` live region.
- **Content readable without JavaScript**: the live executive summary's served HTML carries 5,597 characters of plan text inside `<main>`.

### Fixed
- **Page content reflows at 320 CSS px (WCAG 1.4.10).** At a true 320px viewport the page scrolled sideways by 102px. Two causes, both fixed:
  - The homepage section headings used `text-5xl` (48px) at every mobile width, and "Recommendations" is a single word that cannot wrap — it overflowed its 288px box by 117px. The three section headings (`HomeLetter`, `HomeAction`, `HomeGoals`) are now `text-3xl min-[480px]:text-5xl min-[960px]:text-6xl`, so they drop to 30px only below 480px and keep their original 48px and 60px everywhere else, plus `[overflow-wrap:anywhere]` as a safety net. Two of the three take their text from data, so a longer word could arrive without anyone touching this code.
  - The footer copyright line was `whitespace-nowrap` at 346px; it now wraps inside its already `flex-wrap` container.

  `hyphens: auto` was tried and does not break "Recommendations" in Chrome, so it is not used. Verified in a browser with device emulation (Chrome clamps a real window to 500px, where the fault does not appear): page overflow 0 at 320px, 480px and 1280px, with headings at 30, 48 and 60px respectively.
- **"Skip to navigation" no longer points at nothing on phones.** Below 960px `#site-navigation` is `display: none`, so the link moved focus nowhere. It now carries `max-[960px]:hidden`, appearing exactly when its target does — verified hidden at 320px and 480px, visible with the navigation present at 1280px.

### Scope
- **Downloadable files.** The conformance claim covers the site's web pages; the plan PDF was not assessed. The feedback section invites requests for the plan in a different format.

Verified: `pnpm build` clean (18 pages; `dist/accessibility/index.html` present and in `sitemap-0.xml`); axe-core WCAG 2.1 A/AA on the built `/accessibility/` page returned 0 violations in both themes, and 0 on the home page with the new footer link; the built footer link carries `aria-label="View Accessibility Statement"`, and the old label appears nowhere in `dist/`.

## [2.2.0] - 2026-09-15 — The JSON and YAML downloads carry the plan again

`/download/` and the README have offered `vpp-plan-2025-2029.json` and `.yaml` as "the plan data in machine-readable formats" since April. Both were empty: `pages: []`, `totalPages: 0`, `pageCount: 0`. They were written once on 2026-04-13 by a generator that produced nothing and did not survive into this repository, and nothing rebuilt them afterwards — so anyone who followed those links got a 900-byte envelope with no plan inside it. Verified empty on production before the fix.

### Fixed
- **The exports contain the plan.** Both files now carry all seven plan documents — 39,515 characters of content — with frontmatter, per-page metadata, route paths and absolute URLs. JSON and YAML are generated from the same object, so they cannot disagree.

### Added
- **`astro/scripts/generate-plan-export.js`**, wired into `prebuild` alongside the references and search-index generators. The exports are now rebuilt from `src/content/plan/` on every build, which is what stops this from recurring — a stale artifact committed once was the original defect, not a one-off mistake in its contents.
  - Page order comes from `src/data/planOrder.js`, the array the navigation already uses, so the export reads in plan order (front cover → references) rather than alphabetically. There is deliberately no second list of slugs to drift.
  - The script **fails the build rather than writing an empty export**. An empty file that `/download/` links is worse than a missing one, and silence is how this went unnoticed for five months.
  - Frontmatter is parsed with js-yaml rather than a line-wise regex, so quoted strings and keyword arrays survive (the sibling search-index generator's regex drops them).
- **`js-yaml`** as a devDependency — build-time only, and the serializer the original export was evidently produced with (its `.nan` float encoding is a js-yaml signature).

## [2.1.1] - 2026-07-17 — SiteImprove follow-up: light-mode AA fixes + AAA improvements

Driven by the 2026-07-17 SiteImprove score breakdown of production (still the pre-migration Nuxt site): every Level A (38/38) and Level AA (11/11) rule already scores 100/100 — the four sub-100 items are WCAG AAA (1.4.6 enhanced contrast, 2.5.5 enhanced target size, 1.4.8 line height) or SiteImprove editorial ("overuse of italics"), none required for ADA Title II / IITAA 2.1. Reviewing the Astro branch against those findings surfaced two light-mode AA regressions (invisible to prior axe scans, which audit the dark-default theme); both are fixed here along with the low-risk AAA improvements.

### Fixed
- **Light-mode AA contrast (WCAG 1.4.3)**: plan-page TOC "On this page" label was `text-on-surface/60` = 4.00:1 → now `/75` = 6.34:1 (`ReportNavigation.astro`); image-enlarge hint's dark variant was `dark:text-on-surface/50` = 4.48:1 on surface → now `dark:…/60` ≥ 5.78:1 (`TextCenteredImage.astro`).
- **`.footnotes` light-mode trap**: hardcoded GitHub-dark gray `#8b949e` = 2.95:1 on light backgrounds. Dormant (no content uses footnotes yet) but now theme-split: `#57606a` light (6.12:1) / `#8b949e` dark (6.15:1), matching border colors (`global.css`).
- **Search clear-button icon at the 1.4.11 knife edge**: the ✕ control's `text-on-surface/50` computed to exactly 3.00:1 in light mode — the UI-component minimum with zero margin. Now `/70` (5.36:1 light / 7.31:1 dark); hover unchanged (`search.astro`).

### Changed
- **Line height ≥ 1.5 on all small-text paragraphs (WCAG 1.4.8 AAA)**: `leading-relaxed`/`leading-normal` added to the nine `text-sm`/`text-xs` `<p>` elements that computed to 1.33–1.43 — search state panels + result paths (`search.astro`), news empty state (`news/index.astro`), TOC label (`ReportNavigation.astro`), image caption + hint (`TextCenteredImage.astro`).
- **44×44px pointer targets on the last small controls (WCAG 2.5.5 AAA)**: desktop navbar dropdown buttons and footer bottom-row links get the invisible pseudo-element hit area already used by ThemeToggle — visual size, layout, and the nav underline animation are unchanged. Scanners that measure raw element boxes may not credit these, but the actual pointer target is 44px.
- **Reference citation markers to AAA contrast (WCAG 1.4.6)**: light `#00695c` (6.34:1) → `#00594e` (7.92:1); dark `#4db6ac` (5.99:1 on surface) → `#66c9bf` (7.43:1 on surface, 9.62:1 on plan pages) (`global.css`).

### Not changed (documented decisions)
- **Blockquote italics stay** (`global.css` `font-style: italic`): SiteImprove's "overuse of italics" is an editorial best-practice check, not WCAG — removing italics is a design decision deferred to the team.
- **Muted-text hierarchy stays at `/70`–`/75`** (5.4–6.3:1): passes AA everywhere; pushing all secondary text to 7:1 (AAA) would flatten the visual hierarchy for no compliance gain.

---

## [2.1.0] - 2026-06-11 — Pre-merge Review Fixes (a11y, search, SEO, dead links)

Fixes from the pre-merge assessment of the Astro migration branch: a full code review plus runtime audits (axe-core, Lighthouse, functional browser testing) of every page.

### Fixed
- **Dead footer links on every page**: the legacy `/docs` TypeDoc portal (incl. `/docs/accessibility/`) was not migrated but the footer + README still linked it — links removed until a docs/accessibility page ships (`astro/src/data/nav.js`, `README.md`).
- **Search query blocklist mangled legitimate terms**: "evaluation" became "uation", "important" became "ant" (the blocklist stripped `eval`, `import`, etc.). Removed — the query only ever reaches Fuse and escape-first highlighters, so the blocklist added no safety (`search-highlight.js`).
- **Search**: home-page result rendered an invalid `href="//"`; titles/paths were double-escaped (a future `&`/`'` in a title would display as literal entities) (`search.astro`).
- **Search index polluted with MDX code**: `import … from "….astro"` statements from `.mdx` content leaked into user-visible excerpts; the generator now strips ESM statements (`generate-search-index-defuddle.js`).
- **TOC clicks**: URL hash never updated and the "move focus to heading" call silently failed (headings aren't focusable) — now sets `tabindex="-1"`, focuses the heading, and pushes the hash (`plan/[slug].astro`).
- **Sticky navbar never actually stuck**: the header's `position: sticky` was confined inside the header-height Alpine wrapper div (zero room to travel), so the navbar scrolled off-screen. The wrapper is now `display: contents`, making `<body>` the sticky containing block — the navbar stays pinned while drawer/backdrop keep their root-level z-stacking above the scroll-top FAB (`Header.astro`).
- **Anchor/TOC scroll offset doubled**: `scroll-padding-top: 80px` on `html` and `scroll-margin-top: 80px` on markdown headings are additive per the CSSOM spec, so scroll targets landed 160px down (with no pinned navbar above them, see previous item). Removed the heading `scroll-margin-top`; the single 80px `scroll-padding-top` now lands clicked/linked headings ~15px below the pinned 65px navbar — verified for both TOC clicks and direct `#hash` page loads (`global.css`).
- **Light-mode contrast (WCAG 1.4.3)**: `text-on-surface/55`–`/60` body text computed to 3.4–4.0:1 in light mode (search state panels, news empty state, image-modal hint) and the search input placeholder to ~2.6:1 — bumped to `/70` in light (≥5.3:1) while preserving the passing dark-mode values via `dark:` splits.
- **ThemeToggle pill never rendered its background**: conflicting Tailwind utilities (`bg-transparent` vs `bg-on-surface/5`, `p-0` vs `px-2 py-1`) — conflict removed.
- **Vuetify leftovers**: `rgb(var(--v-theme-primary))` (undefined in this build) on the resources / organizational-highlights placeholder headings → `var(--color-primary)`.
- **hreflang alternates pointed every page at the homepage** — removed (single-language site; alternates were wrong for SEO).

### Added
- **Branded 404 page** (`src/pages/404.astro` → `dist/404.html`, served automatically by Netlify; previously users got Netlify's unbranded default despite `netlify.toml` claiming otherwise).
- **Mobile drawer focus management** (`@alpinejs/focus`, `x-trap.noscroll`): focus trapped while open, body scroll locked, Escape closes and restores focus to the hamburger — the drawer was `aria-modal="true"` with none of that.
- **44px touch targets**: hamburger now 44×44 (`p-2.5`); theme toggle gets a 44px-tall invisible `::after` hit area (visual pill unchanged).
- **Reference tooltips meet WCAG 1.4.13**: pointer can move onto the tooltip to read/select long citations (was `pointer-events: none` + instant hide); 300ms hover grace, Escape dismisses, keyboard show/hide preserved.
- **`/search?q=` deep links** — the WebSite SearchAction JSON-LD advertised `?q=` but the page never read it; now prefills and runs the search.

### Changed
- **Entrance animations are transform-only slide-ups (no opacity fades)** on HomeHero, HomeGoals, HomeAction, and PageTitleSection: automated a11y scanners (axe, SiteImprove) sample mid-fade and flag fading text as false-positive contrast failures — and skip `opacity:0` content entirely. Text is now fully opaque and machine-readable at every animation frame; stagger timing and reduced-motion gating unchanged. Also fixed `.hero-para:nth-child` selectors that never matched (second paragraph skipped its animation).
- **`scroll-behavior: smooth` gated** behind `prefers-reduced-motion: no-preference` (CSS-initiated smooth scrolls ignored the user's motion preference; the global animation guard can't neutralize scroll-behavior).
- **Sitemap excludes** `/news/` (built but unlinked empty placeholder — per direction, News stays dormant and out of any sitemap) and `/plan/` (noindexed meta-refresh redirect; a noindexed URL in a sitemap is contradictory). Now 13 URLs.
- **News collection removed until the section launches**: an empty/missing collection made every build warn; `/news/` still renders its empty state, and re-enable steps (collection + detail route + sitemap) are documented in `content.config.ts`.
- **robots.txt**: dropped stale Nuxt-era rules (`/documentation/`, `/debug-search.html`, `/*sandbox*` — none of these paths exist in the Astro build).

### Verification (2026-06-11, local preview build)
- **axe-core AA: 0 violations across all 16 pages** (every built page except the `/plan/` meta-refresh redirect).
- **Lighthouse A11y: 100 on all 16 pages**; full Lighthouse on home: Performance 100 / A11y 100 / Best Practices 100 / SEO 100 (desktop) and A11y 100 (mobile).
- Light-mode contrast verified by computed blend math (`/70` ≈ 5.3:1 light; preserved dark values ≥4.7:1).
- Functional (real browser input): search results + `<mark>` highlighting + live-region announcements + `?q=` deep link; reference tooltips (hover-persist, focus, Escape); mobile drawer (trap cycles, scroll lock, Escape closes + restores focus); TOC click (hash + heading focus); clean build with zero warnings (17 pages).

---

## [2.0.0] - 2026-05-28 — Migration to Astro / Tailwind / Alpine

Complete rebuild of the site from **Nuxt 4 + Vue 3 + Vuetify 3 + Nuxt Content** to **Astro 6.4 + Tailwind CSS 4 + Alpine.js 3**, pixel-matched to the prior site and verified against the production reference. No Vue/Vuetify ships.

### Changed
- **Framework**: Nuxt/Vue/Vuetify → Astro (static) + Tailwind 4 (utility-first, `@theme` design tokens lifted from the Vuetify palette) + Alpine 3 for the few interactive islands. Package manager yarn → pnpm 10.
- **Content**: Nuxt Content → Astro content collections over the same local markdown/MDX (`astro/src/content/{plan,legal,news}` + top-level pages). Markdown via remark-gfm + rehype-external-links.
- **Chrome**: header (nav, dropdowns, mobile drawer), footer, theme toggle, scroll-to-top rebuilt as native HTML + Tailwind + Alpine.
- **Icons**: Material Design Icons via `astro-icon` (tree-shaken inline SVG) — replaces the `@mdi/font` webfont + jsDelivr CDN dependency.
- **Fonts**: self-hosted via `@fontsource` (Roboto + Raleway, latin subset) — replaces Google Fonts.
- **Images**: optimized with Astro `<Image>` (Sharp) — ~1.6 MB → ~232 KB across the seal, portraits, and lightbox images.
- **Search**: Fuse.js + the defuddle-generated index preserved (same behavior); generators ported to `astro/scripts/`, run at prebuild.

### Added
- Self-hosted Plausible analytics (deferred).
- Per-page SEO via `astro-seo` + JSON-LD (WebPage / GovernmentOrganization / WebSite / Article / BreadcrumbList); sitemap, `robots.txt`, `llms.txt`.
- Tighter CSP shipped in `astro/public/_headers` (drops jsDelivr/Google Fonts, adds `object-src 'none'`).
- Pop-up references/citations, footnote-free; the `/download` page rebuilt with working links + icons.

### Preserved
- Pixel-perfect visual parity, WCAG 2.1 AA / IITAA 2.1 compliance, dark-default session-only theme, the full plan content and routes.

### Verification
- Lighthouse (lightcap): A11y 100 / Best-Practices 100 / SEO 100 across all routes; Performance ~99 on the home page (LCP 3.7s → 2.0s after image + hero fixes).
- Migration record + the ICJIA Astro conversion checklist live under `docs/`.

---

## [1.1.1] - 2026-04-13 — Full Audit Pass & Broken Link Follow-up

### Accessibility
- Run full axecap (axe-core) AA audit across all 13 pages — 0 violations
- Run full lightcap (Lighthouse) audit across all 13 pages — Accessibility 100, Best Practices 100, SEO 100 on every page
- Verify skip-to-content and skip-to-navigation links render on every page (both targets `#main-content` and `#site-navigation` present)

### Fixes
- Strip auto-linked anchor on the `https://isp.illinois.gov/Home/Human Trafficking` reference in `plan/references.md` (Siteimprove broken-link follow-up); zero-width space inserted between protocol colon and `//` to prevent Nuxt Content auto-linkification while preserving visible text

### Notes
- `https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=397` was already stripped to plain text in 1.1.0 (commit ba6fa4f); the 4/13 Siteimprove report predates that fix — no code change required

---

## [1.1.0] - 2026-04-11 — Accessibility Audit, Broken Link Fixes & Image Optimization

### Accessibility
- Run full axe-core accessibility audit across all 13 pages with 3 audit types (desktop AA, mobile AA, best practices) — 39 total audits
- Confirm 0 violations across all audits; only "needs review" items for color-contrast (background images/gradients prevent automated contrast computation) and aria-valid-attr-value (Vuetify menu activator patterns)
- Update accessibility summary to reflect current axe-core 4.11.2 results

### Performance
- Convert site images to WebP where beneficial — total savings ~3.7 MB:
  - vpp-cover_small.png: 2,394 KB → 244 KB (90% reduction)
  - PPT_circles.png: 998 KB → 714 KB (29% reduction)
  - PPT_pyramid.png: 926 KB → 583 KB (37% reduction)
  - illinois-seal.png: 660 KB → 198 KB (70% reduction) — visual display only; PNG retained for apple-touch-icon and structured data
  - icjia-logo.png: 6 KB → 2 KB (62% reduction)
  - vpp-cover.png: 1,210 KB → 146 KB (88% reduction)
- Skipped DirectorAdamsResized.jpg (85 KB) and stratton-lg-cropped.jpg (19 KB) — WebP was larger than originals

### Broken Links (Siteimprove)
- Remove 6 broken external links flagged by Siteimprove across 4 files — link labels preserved, anchor tags removed pending updated URLs from original authors
- Affected links: CDC trauma-informed care (410 Gone), Healthy People 2030 evidence-based resources (404), SAMHSA trauma-informed approach (301→403), ILGA 20 ILCS 3930 statute (404), ISP human trafficking (404), ADA Title II overview (404)

### Configuration
- Regenerate routes.config.json, sitemap.xml, vpp-plan-2025-2029.json, and vpp-plan-2025-2029.yaml with current build timestamps

---

## [2026-04-08] - Performance, Security, AI Readiness & Deployment Fixes

### Performance
- Eliminate Cumulative Layout Shift (CLS) on all 13 pages — was 0.29–1.42, now 0 across the board
- Fix Vuetify `v-main` SSR hydration mismatch — pre-set `--v-layout-top: 64px` CSS variable so content renders at correct position from first paint
- Stabilize footer during hydration — add `flex-shrink: 0` and `contain: layout style` to prevent collapse
- Stabilize `.v-application__wrap` with `min-height: 100vh` to prevent flex redistribution during hydration
- Increase NuxtPage `min-height` from `70vh` to `100vh` — pushes footer below viewport fold so hydration flicker no longer registers as CLS
- Replace `fadeSlideUp` animation (transform-based, caused CLS) with `fadeIn` (opacity-only) in PageTitleSection
- Remove `margin-top: -60px` layout hack from PageTitleSection
- Change MDI icon stylesheet to async preload with `onload` swap + `<noscript>` fallback + font file preload
- Remove unused preconnect/dns-prefetch for `fonts.googleapis.com` and `fonts.gstatic.com` — fonts are built locally
- Silence verbose `console.log()` output in references, footnotes, and WASM monitor plugins

### Security
- Disable source maps in production Vite build — `sourcemap: true` was overriding the top-level Nuxt config, exposing internal code structure
- Remove framework version from generator meta tag — was disclosing "Nuxt 4.0.0", now just "Nuxt"
- Silence all console logging in `search.vue` — 34 `console.log/error/warn` calls were exposing file paths, config, and internal structure in production
- Fix memory leaks in `footnotes.client.js` — add `app:unmounted` cleanup for 2 MutationObservers, global click listener, and init timeout
- Fix memory leaks in `references.client.js` — add `app:unmounted` cleanup for MutationObserver, debounce timer, and init timeout

### Features
- Add JSON-LD structured data on homepage (GovernmentOrganization + WebSite schemas) via `useHead()` in script setup
- Add `article:published_time` and `article:modified_time` meta tags to all content pages
- Add hreflang tags (`en` + `x-default`) for search engine language clarity
- Add preconnect for jsdelivr CDN (MDI icons)
- Add `date` (2025-07-24) and `lastModified` (2026-04-08) frontmatter to all 13 content markdown files

### Fixes
- Fix "Page Not Found" on Netlify — Nuxt app manifest (`/_nuxt/builds/meta/*.json`) 404'd due to CDN cache mismatch; disabled `experimental.appManifest` since static sites don't need it
- Fix homepage hero image stacking below text — replaced `width/height` HTML attributes with CSS `aspect-ratio: 612 / 792` to prevent forcing 612px minimum column width in Vuetify grid
- Fix homepage StructuredData component hydration mismatch — replaced component with direct `useHead()` JSON-LD injection
- Fix Nuxt Content v3 custom frontmatter access — `lastModified` stored in `content.meta`, not top-level
- Replace dynamic `new Date().toISOString()` fallbacks in StructuredData.vue with static dates for consistent SSR output

### Accessibility
- Fix WCAG 2.5.3 (Label in Name) — hero image caption `aria-label` now starts with visible text "Click image to download"

### Performance Results
- Average Lighthouse performance score: **77 → 93**
- Pages scoring 90+: **1 → 12** (of 13)
- CLS passing (< 0.1): **2 → 13** (of 13)
- Accessibility: **100 on all pages** (maintained)
- SEO: **100 on all pages** (maintained)

---

## [2026-03-31] - Keyboard Focus Visibility Fix

### Fixes
- Fix keyboard focus indicators invisible across entire site — Vuetify 2 CSS variables (`--v-primary-base`) replaced with Vuetify 3 equivalents (`rgb(var(--v-theme-primary))`)
- Add missing `.focus-outline-visible` CSS class for scrollable regions

---

## [2026-03-24] - Accessibility, Security & Robustness Audit

### Security
- Fix MutationObserver memory leak in `[...slug].vue` — observer was module-scoped (`let`) instead of component-scoped (`ref`), accumulating observers on each navigation
- Fix MutationObserver in `content-links.client.ts` — plugin observer never cleaned up, added `data-docs-handled` attribute to prevent duplicate listener registration
- Fix search debounce timer not cleaned up on unmount in `search.vue` — stale search timers could fire after navigation
- Add `<NuxtErrorBoundary>` to `app.vue` — component errors now show a friendly fallback instead of crashing the entire application
- Add references.json caching in `useReferences.js` — eliminates N+1 fetch pattern with module-level cache and shared promise for concurrent requests
- Add `Permissions-Policy` header — denies camera, microphone, geolocation, and payment APIs
- Add `Cross-Origin-Opener-Policy: same-origin` header
- Add `form-action 'self'` to CSP — prevents form submission to external origins
- Fix cache strategy — default cache reduced from 1 year to 1 hour; immutable cache only for hashed `/_nuxt/` bundles; images cached for 30 days

### Accessibility
- Fix WCAG heading-order violation on `/news` page — news card titles changed from `<h3>` to `<h2>` to maintain proper heading hierarchy
- Fix page transition `prefers-reduced-motion` — blur/transform animations now explicitly disabled for motion-sensitive users
- Fix footer text contrast in light theme — increased opacity and added explicit `rgba(0,0,0,0.87)` override for WCAG AA 4.5:1 compliance
- Full axe-core 4.10.2 audit across all 20 pages — **0 violations**

### Documentation
- Trim `CLAUDE.md` from 289 lines to ~65 lines — removed discoverable information, kept behavioral rules
- Move `TEST_GUIDE.md` and temp audit entries to `markdown-documentation/`
- Generate `CHANGELOG.md` from git history with security and accessibility summaries

---

## [2026-02-12] - SEO, Testing & Focus Visibility

### Features
- Comprehensive SEO update with Open Graph image and complete meta tags
- Informational meta tags for developer tooling
- Comprehensive test suite with integration and E2E tests (332 tests across 14 files)

### Fixes
- Add visible focus indicators for WCAG 2.4.7 compliance
- Multiple OG image iterations (dark mode colors, centered text, standalone branded card)
- Fix unmount warning

### Maintenance
- Update core dependencies to latest compatible versions
- Create accessibility audit log with WCAG 2.4.7 fix entry

## [2026-01-15] - Documentation Portal

### Fixes
- Simplify docs portal for AAA WCAG 2.1 compliance
- Remove audit-log script
- Restore `generate:serve` command

## [2026-01-12] - Accessibility & Testing

### Fixes
- Accessibility report updates
- Redo tests and a11y / Siteimprove fixes

## [2026-01-05] - Documentation Portal Update

### Features
- Update documentation portal with TypeDoc integration

### Fixes
- TypeDoc Netlify deployment fixes

## [2025-12-22] - Full Accessibility Audit

### Fixes
- Full axe-core accessibility audit — fix all reported issues
- Accessibility audit fixes (December 23)
- Accessibility link in footer corrections (December 26)
- Netlify configuration fix (December 29)

## [2025-10-31] - Netlify Node Version

### Fixes
- Node version configuration for Netlify deployment

## [2025-09-15 to 2025-09-18] - Accessibility & Deployment

### Fixes
- Extensive accessibility fixes in dark mode
- Skip link audit for a11y compliance
- Footer accessibility fixes
- Lighthouse accessibility fixes
- Netlify TOML configuration
- Trailing slash hydration fix

### Maintenance
- Update Nuxt dependencies

## [2025-08-08 to 2025-08-15] - Production Deployment

### Features
- Google Search Console meta tag integration
- NuxtImg for homepage letters

### Fixes
- Redirect `vpp-app.netlify.app` to `vpp.icjia.illinois.gov`
- Update dev URL to live production URL
- Remove contact form, replace with text info
- Update PDF plan with letters
- Accessibility fixes for Lighthouse
- Lighthouse performance optimization
- Hydration error fixes
- Mobile navigation logo fix
- Redundant a11y tooltips cleanup

## [2025-08-01 to 2025-08-07] - Homepage & Bundle Optimization

### Fixes
- Vuetify bundle optimization
- Additional bundle optimizations
- Accessibility edits for homepage
- Homepage alternating sections and layout adjustments
- Privacy and accessibility pages
- Resources and highlights placeholder pages
- Learn more button on home hero
- Favicon fix
- Empty page layouts

## [2025-07-28 to 2025-07-31] - Security & Content

### Features
- State seal as branding icon

### Fixes
- Complete security audit and CSP configuration
- WASM allow in CSP
- Google Fonts CSP fix
- Bottom navigation for plan pages
- TOC styling and focus outline
- Search highlighting and context improvements
- Blockquote styling for accessibility
- Footer styling
- LLMs.txt spec
- Update Nuxt to 4.0.2

## [2025-07-18 to 2025-07-29] - Nuxt 4 Migration & Theme System

### Features
- Complete Nuxt 4 migration with zero breaking changes
- Nuxt 4 directory structure implementation
- Nuxt 4 compatibility mode

### Fixes
- Theme mode moved from localStorage to cookie for SSR/client sync
- Default to dark theme with Vuetify token replacement
- SSR/client hydration issue with theme
- Hydration warnings and timestamps
- Homepage hero and section layout
- Feedback form layout
- Sidebar layout and functionality
- Multiple Netlify build fixes (SQLite, Google Fonts, node-sass, package.json)
- Search index restricted to content directory

## [2025-07-02 to 2025-07-16] - Content & SEO

### Features
- Bundle reporting
- Audit log documentation section

### Fixes
- SEO fixes and robots.txt configuration
- JSDoc for Vue components
- Footer alignment
- Home section ordering
- Hydration warnings
- SSR fixes

## [2025-06-02 to 2025-06-20] - Plan Navigation & References

### Features
- Reference tooltips for citations
- Letters section on homepage
- Multiple download formats including LLMs.txt
- Global site config composable
- Configurable TOC label
- Project documentation
- Navigation arrows for plan pages

### Fixes
- SEO/Google rich results
- Plausible analytics integration
- Theme switch error on server
- Navigation menu organization
- Modal and centered image components
- Footer edits
- Dark mode as default
- Blockquote and callout styling

## [2025-05-25 to 2025-05-31] - Search System

### Features
- Defuddle-enhanced search index for content extraction
- Sitemap generation and validation

### Fixes
- Search input sanitization and XSS prevention
- Search refactoring and case-insensitivity
- TOC configuration and styling
- Catch-all page rendering
- Audit log date corrections

## [2025-05-22 to 2025-05-24] - Content System

### Features
- Debug functionality for content response
- Sample pages for Nuxt Content fetching examples
- JSON config for menus

### Fixes
- Content rendering with error checking
- Dynamic page fetching via Content v3
- Responsive app menu

## [2025-05-17 to 2025-05-21] - Accessibility Foundation

### Features
- Accessibility audit log
- Console logger (auto-disabled in production)
- 404 error handling improvements
- Terms of service scaffold
- VueUse composable guidelines

### Fixes
- Theme switch for accessibility with tooltip
- Accessibility contrast improvements
- Tooltip responsiveness
- Scroll-to-top on refresh and navigation
- Footer positioning for short pages
- Navbar responsiveness

## [2025-05-15 to 2025-05-16] - Initial Release

### Features
- Initial commit with Nuxt Content integration
- Content directory scaffolding
- Node version configuration (.nvmrc)

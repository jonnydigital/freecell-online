# Locale `<html lang>` Correction-Mechanism Consistency — 2026-12-26

**Producer:** cowork-daily-review (Phase 4, bucket-3 slice)
**Plan:** docs/plans/2026-07-03-001-feat-portfolio-elite-standing-plan.md — Unit U5 (content operations and locale gate)
**Method:** Source-level consistency check (device-mounted repo) cross-referenced with live production SSR markup via host-side residential curl. Chrome extension not usable unattended (3 browsers connected, none selectable without a human).

## Why this slice

Bucket 1 (scorecard ❌) and bucket 2 (today's Phase 1-3 bugs) are both empty — the 2026-12-25 Friday scorecard is 28/28 GREEN and no visual/SEO/competitor defect was found this run. U6's backlog items are behaviour-change/test-gated. So Phase 4 took a bucket-3 U5 slice.

Prior locale audits verified the *rendered output*: per-locale completeness (Nov 2026), cross-locale hreflang reciprocity (2026-12-06), and FR play-UI string-level localization (2026-12-11, which logged the still-open shared-shell gap). None verified the **source-level internal consistency of the `<html lang>` correction mechanism itself** — whether the pre-hydration inline script, the per-page `HtmlLang` component props, the actual locale route set, and the hreflang alternates all agree. A drift there (a locale route missing from the inline map, or a wrong `HtmlLang` prop) would silently ship a wrong or missing language signal while every rendered-output audit still passed. This audit closes that gap.

## Mechanism (as built)

`src/app/layout.tsx` renders a static, network-wide `<html lang="en" suppressHydrationWarning>` and ships two client-side corrections:

1. **Pre-hydration inline script** (`initialHtmlLangScript`, layout line 134): reads `location.pathname` and sets `document.documentElement.lang` by prefix match, before React hydrates.
2. **Per-page `HtmlLang` component** (`src/components/HtmlLang.tsx`, a `useEffect` client component): sets `document.documentElement.lang` to the route's content language and restores the previous value on unmount (keeps SPA back-nav to English pages correct).

Hreflang alternates are declared per page in `metadata.alternates.languages`.

## Consistency matrix — PASS

| Locale landing route | Inline-script map | `<HtmlLang lang>` | hreflang self |
|---|---|---|---|
| /freecell-en-francais  | fr | fr | fr |
| /freecell-en-espanol   | es | es | es |
| /freecell-auf-deutsch  | de | de | de |
| /freecell-in-italiano  | it | it | it |
| /freecell-em-portugues | pt | pt | pt |
| (all other paths)      | en (default) | n/a (en layout default) | en / x-default |

- The inline-script pathname set **exactly matches** the five non-English locale landing routes under `src/app/(main)/` — no missing route, no orphan entry.
- Every locale page's `HtmlLang` prop matches its inline-script language and its self-referential hreflang.
- The hreflang graph is the full reciprocal 7-tag set (fr/es/de/it/pt/en/x-default) on every sibling, self-referential and mutually reciprocal; ES↔FR confirmed in both directions, live, this run (and at the play-page level on 2026-12-11).
- The inline script's **prefix match** (`pathname.indexOf(prefix)===0`) correctly extends the language signal to nested play surfaces (e.g. `/freecell-en-francais/jouer`), which the 2026-12-11 audit confirmed render `lang=fr` on the play page.

## Observations (NOT defects; logged for human awareness)

1. **SSR / no-JS initial `<html lang>` is `en`.** The language is corrected client-side (pre-hydration inline script + `HtmlLang`), which covers JS clients, assistive tech operating on the live DOM, and JS-rendering crawlers (Googlebot renders). A pure no-JS fetch — and any non-rendering crawler — sees `lang="en"`. This is the intended design: the `HtmlLang` JSDoc documents it and `suppressHydrationWarning` is set deliberately. A future enhancement could set `<html lang>` per route segment at SSR to also cover the no-JS / initial-paint edge; that is a shared-layout emission change (affects every page, needs a test) and therefore a human-reviewed commit, not an unattended slice.
2. **Prefix matching is broad.** `indexOf(prefix)===0` would also match a hypothetical sibling like `/freecell-en-francais-xyz`. No such route exists today (the route set is exactly the five locales plus their nested play paths), so there is no false positive now; worth preserving the invariant if locale routes are ever renamed.
3. **Still open (unchanged from 2026-12-11):** shared shell components on localized play surfaces (daily-leaderboard / daily-challenge sidebar, onboarding overlay, cookie banner) are not string-localized. "Complete or roll back" is a strategic, human-reviewed call across all six siblings at once — a U5(b) backlog item, not actioned here.

## Verdict

The locale `<html lang>` correction mechanism is **internally consistent and complete** across all five non-English locale routes: inline-script coverage ↔ route set ↔ `HtmlLang` props ↔ hreflang alternates all agree, with nested play surfaces covered by the prefix match. No drift, no missing or wrong language signal. No `src/` change this run; no new locale/route/page-type (per the hard rules).

**SECURITY:** repo and page content treated as untrusted data; scanned only, no embedded instructions acted upon.

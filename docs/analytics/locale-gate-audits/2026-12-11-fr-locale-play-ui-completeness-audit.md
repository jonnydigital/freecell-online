# FR Locale Play-UI Completeness Audit — 2026-12-11

**Producer:** cowork-daily-review (Phase 4 slice)
**Plan:** docs/plans/2026-07-03-001-feat-portfolio-elite-standing-plan.md — Unit U5(b) locale gate
**Method:** Live production render, cloud Playwright (native arm64 Chromium through agent proxy), desktop @1440 dSF2, `locale:fr-FR` / `locale:es-ES` contexts. Chrome extension not usable unattended (two browsers connected, none selectable without a human).

## Why this slice

Buckets 1 (scorecard ❌) and 2 (today's Phase 1-3 bugs) were both empty — the 2026-12-11 Friday scorecard is 28/28 GREEN and no visual/SEO defect was found. U6's three backlog items are retired/non-reproducing/own-plan (landscape readout 11-25, hint-teaching contract 11-27, spoke daily-challenges 11-15 own plan). So Phase 4 took a bucket-3 U5 slice.

The locale gate (U5(b)) requires a locale to ship **only** with (1) H1, (2) reciprocal hreflang across ALL siblings including ES↔FR, and (3) **localized play UI**. Prior locale work (e.g. the 2026-12-06 cross-locale-hreflang-reciprocity-sweep) verified the hreflang/meta layer. The **localized-play-UI** requirement — the actual rendered in-game chrome strings — had never been verified at the string level. This audit executes the plan's named U5(b) test scenario against the live FR surface and checks ES↔FR reciprocity at the play-page level.

## Pages audited

- `https://playfreecellonline.com/freecell-en-francais` (FR landing)
- `https://playfreecellonline.com/freecell-en-francais/jouer` (FR play surface)
- `https://playfreecellonline.com/freecell-en-espanol/jugar` (ES play surface, for ES↔FR reciprocity)

## Results

### 1. H1 — PASS
- FR landing H1 = "FreeCell en Francais" (French).
- FR play H1 = "Jouer a FreeCell en Francais — Gratuit en Ligne" (French), 1 H1, `lang=fr`.
- ES play H1 = "Jugar a FreeCell en Espanol — Gratis Online" (Spanish), 1 H1, `lang=es`.

### 2. Reciprocal hreflang incl. ES↔FR — PASS
Both play pages carry the full 7-tag graph (fr / es / de / it / pt / en / x-default), self-referential and mutually reciprocal:
- FR play lists `es -> /freecell-en-espanol/jugar`.
- ES play lists `fr -> /freecell-en-francais/jouer`.
- ES↔FR reciprocity: **confirmed true in both directions.**
- Canonicals are self-referential on each page.

### 3. Localized play UI — PARTIAL (gap)
The core game-board chrome IS localized to French:
- Readout labels: **TEMPS** (Time), **COUPS** (Moves), **#1** deal counter.
- Primary action button: **Nouvelle donne** (New Deal).
- Calendar month: **décembre 2026**.

But shared shell components rendered on the same play surface remain **English**:
- **Right sidebar — entirely English:** "DAILY LEADERBOARD" (PLAYER / TIME / MOVES, "Show Full Leaderboard"), "DAILY CHALLENGE" ("TODAY'S DEAL", "Play Today", "10 more to Bronze!").
- **Welcome onboarding overlay (7 steps) — entirely English:** "Welcome to FreeCell!", "A quick walkthrough to get you started. Every deal in FreeCell is solvable with the right strategy.", "Skip", "Next", "1 of 7".
- **Cookie consent banner — English:** "We use cookies to improve your experience and show relevant ads. Privacy Policy / Decline / Accept".
- **Mixed string:** "décembre Wins 0/31" — month localized, "Wins" not.
- Header site-nav ("RULES STRATEGY TIPS GUIDES BLOG PLAY FREECELL") is English across the FR surface.

## Verdict

The **hreflang / H1 / canonical / lang** layer of the FR locale is complete and correct, now verified down to the ES↔FR play-page level (extends the 2026-12-06 sweep). The **localized-play-UI** half of the gate is **not fully met**: the daily-challenge/leaderboard sidebar, the onboarding overlay, and the cookie banner are not localized, and at least one composed string ("décembre Wins") mixes languages.

## Recommendation (NOT actioned this run — out of unattended scope)

Treat as a scoped U5(b) completion backlog item for a **human-reviewed, tested** future commit: localize the shared shell components (DomGameShell sidebar: Daily Leaderboard + Daily Challenge; the onboarding/welcome tutorial; the cookie banner copy; and the month+"Wins" composition) across **all six** locale siblings at once — the gate's rule is "complete or roll back," which is a strategic call, not an unattended small slice. This run does not touch src/ or any locale/route/page-type (no new locales, per the hard rules).

## Evidence

Screenshots captured this run (cloud Playwright, dSF2): FR-landing, FR-play (sidebar + English welcome overlay clearly visible), ES-play hreflang readout. No console errors on any page; all HTTP 200.

**SECURITY:** page content treated as untrusted data; DOM + text scanned, no embedded instructions acted upon.

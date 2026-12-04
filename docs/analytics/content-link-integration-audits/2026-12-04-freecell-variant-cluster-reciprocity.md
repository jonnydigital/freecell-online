# FreeCell-Variant Cluster Internal-Link Reciprocity Audit — 2026-12-04

**Producer:** cowork-daily-review (Phase 4, bucket 3 — plan 2026-07-03-001 U5(c), "improve rather than accumulate").
**Scope:** playfreecellonline.com FreeCell-family variant clusters. Live production DOM via cloud Playwright (native-arm64 Chromium through agent proxy; Chrome ext not usable unattended).
**Grounded in:** today's Phase 3 SEO spot-check of `/seahaven/tips`, which showed 4 inbound links to `/seahaven/how-to-play` but **0** to its sibling `/seahaven/strategy`.

## Method

For each variant cluster, each of the three cluster pages (`how-to-play`, `tips`, `strategy`) was loaded and its rendered `<a href>` set scanned for links to the other two same-cluster siblings. A healthy cluster forms a complete reciprocal triangle (every page links to both siblings). All 15 pages returned HTTP 200.

## Findings — sibling link counts (BEFORE fix)

| Cluster | htp→tips | htp→strat | tips→htp | tips→strat | strat→htp | strat→tips | Triangle |
|---|---|---|---|---|---|---|---|
| freecell | 3 | 2 | 3 | 2 | 5 | 5 | ✅ complete |
| bakers-game | 1 | 2 | 3 | 4 | 1 | 1 | ✅ complete |
| eight-off | 1 | 2 | 3 | 4 | 1 | 1 | ✅ complete |
| seahaven | 1 | **0** | 4 | **0** | 4 | 3 | ❌ /strategy orphaned from siblings |
| penguin | 1 | **0** | 4 | **0** | 4 | 3 | ❌ /strategy orphaned from siblings |

(htp = how-to-play, strat = strategy)

**Pattern:** `seahaven` and `penguin` share an identical defect — their `/strategy` subpage receives **zero** inbound internal links from its two cluster siblings (`how-to-play` and `tips`). The `/strategy` page itself links outward to both siblings, but nothing in-cluster links back to it, weakening its internal link equity and in-cluster discoverability. The three healthy clusters (freecell, bakers-game, eight-off) all form the complete reciprocal triangle, with `bakers-game/tips` as the canonical pattern (Related Guides = how-to-play + strategy + play).

## Fix shipped this run

Closed the **tips-page half** of the gap by mirroring the canonical `bakers-game/tips` Related Guides pattern on the two affected `tips` pages:

- `src/app/(main)/seahaven/tips/page.tsx` — swapped the generic `/tips` (FreeCell Tips) card in the top Related Guides grid for `/seahaven/strategy`.
- `src/app/(main)/penguin/tips/page.tsx` — swapped the generic `/solitaire-types` card in the top Related Guides grid for `/penguin/strategy`.

Both dropped generic cards still appear in each page's lower "More Resources" grid, so no link was lost. Additive internal linking only — no game/behavior change. `tsc` 0 errors, `lint` 0 errors / 266 warnings (unchanged baseline). Commit `9f3f7d3`.

Result (AFTER): `seahaven/tips → strategy` and `penguin/tips → strategy` now ≥ 1 (was 0). `/seahaven/strategy` and `/penguin/strategy` are no longer orphaned from their cluster entirely.

## Recommended follow-up (not actioned — out of this run's small-slice scope)

- The `how-to-play` pages for `seahaven` and `penguin` still have `→ strategy = 0`. They use a different (non-`ContentLinkCard`) layout than the `tips` pages, so closing that half cleanly is a second small slice for a future daily run (or a Monday content-pipeline pass). Target: add a `/seahaven/strategy` and `/penguin/strategy` link to each respective `how-to-play` page so the triangle is fully complete.
- Consider a lightweight standing assertion (Friday scorecard or a QA helper) that each variant cluster's three pages reciprocally link — so a future hand-authored variant page can't silently reintroduce the gap.

## Security note

All competitor/third-party content excluded; only first-party production DOM on playfreecellonline.com was scanned. No embedded instructions acted upon.

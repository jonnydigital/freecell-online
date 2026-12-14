# Cross-Engine Research / Winnability Cluster — Internal-Link Reciprocity & Index Posture Audit

- **Date:** 2026-12-14 (Cowork daily review, Phase 3→4)
- **Plan unit:** U5 / R5 (topical cluster depth + internal links), bucket-3 small slice
- **Method:** live DOM @1440 (cloud Playwright native-arm64-Chromium through agent proxy;
  Chrome ext not usable unattended — 3 browsers connected, none selectable without a human)
- **Scope:** the cross-engine "research / trust-signal" content cluster the plan flags as
  genuinely citable (R4/R5/U7: win-rates data, solvability research). Never audited as a
  cluster before — prior reciprocity sweeps covered variant how-to-play/tips/strategy triangles.

## Pages audited (13)

| Domain | Page | HTTP | Canonical | Robots | H1 |
|---|---|---|---|---|---|
| playfreecellonline.com | /is-every-freecell-game-winnable | 200 | self | index,follow | 1 |
| playfreecellonline.com | /freecell-solvability | 200 | self | index,follow | 1 |
| playfreecellonline.com | /freecell-probability | 200 | self | index,follow | 1 |
| playfreecellonline.com | /freecell-world-records | 200 | self | index,follow | 1 |
| playklondikeonline.com | /klondike-probability | 200 | self | index,follow | 1 |
| playklondikeonline.com | /klondike-fewest-moves | 200 | self | index,follow | 1 |
| playklondikeonline.com | /klondike-world-records | 200 | self | index,follow | 1 |
| playspidersolitaireonline.com | /spider-winnability | 200 | self | index,follow | 1 |
| playspidersolitaireonline.com | /spider-world-records | 200 | self | index,follow | 1 |
| solitairestack.com | /solitaire-win-rates | 200 | self | index,follow | 1 |
| solitairestack.com | /solitaire-difficulty-ranking | 200 | self | index,follow | 1 |

**Index posture: clean across the whole cluster** — every page 200, self-canonical,
index/follow, no X-Robots-Tag noindex, exactly 1 H1. No canonical drift, no noindex leak.
(Spot-checked /is-every-freecell-game-winnable, /klondike-fewest-moves, /spider-winnability
also carry the full editorial schema set: Organization + WebSite + [Article, FAQPage,
BreadcrumbList].)

## Reciprocity map (intra-domain research siblings)

- **FreeCell** — `/freecell-solvability` is the pillar: links out to all 5 siblings
  (is-every-winnable, probability, why-almost-always-solvable, unsolvable-freecell-deals,
  world-records). But the siblings did **not** link back:
  - `/is-every-freecell-game-winnable` → probability, world-records; **0 → /freecell-solvability**
  - `/freecell-probability` → is-every-winnable, world-records; **0 → /freecell-solvability**
  - `/freecell-world-records` → is-every-winnable, probability; **0 → /freecell-solvability**
- **Klondike** — fewest-moves ↔ world-records reciprocal; `/klondike-probability` →
  world-records but **0 → /klondike-fewest-moves** (one-way gap).
- **Spider** — `/spider-winnability` ↔ `/spider-world-records` reciprocal (clean).
- **Hub** — `/solitaire-win-rates` → freecell-solvability + solitaire-difficulty-ranking;
  `/solitaire-difficulty-ranking` links **only to itself** (0 → solitaire-win-rates,
  0 → any engine research page) = non-reciprocal.

## Fix shipped (one small slice)

Added **1 additive** `ContentLinkCard` on `/is-every-freecell-game-winnable` →
`/freecell-solvability` in the "Related FreeCell Guides" block. This was the most glaring
topical gap (the winnability page did not point to the solvability deep-dive, which already
links back) and it restores a reciprocal pair. No link removed; grid was 7 cards (odd), now
8 (even, fills the 2-col grid). **No game/behavior change, no new route/locale/page-type.**
tsc exit 0 / lint 266-0err green post-edit.

## Non-actioned follow-ups (close-future-run, small-slice discipline)

1. `/freecell-probability` and `/freecell-world-records` still 0 → `/freecell-solvability`
   (same signature; mirror this run's fix one card each in a future run).
2. `/klondike-probability` 0 → `/klondike-fewest-moves` (one additive card).
3. Hub `/solitaire-difficulty-ranking` → add reciprocal link to `/solitaire-win-rates`
   (hub-lane edit; pair the two hub research pillars).
4. **Observation (not a defect):** `/spider-winnability` (top-level spider spoke) and the
   nested `/spider/is-spider-solitaire-winnable` are near-duplicate topics — both 200,
   self-canonical, index/follow. Worth a canonical/consolidation review in a future run to
   confirm they are intentionally distinct, not thin near-dupes.
5. Consider a standing "research-cluster reciprocity" assertion in the Friday scorecard.

SECURITY: all audited pages are first-party; DOM/text scanned as data, no embedded
instructions acted upon.

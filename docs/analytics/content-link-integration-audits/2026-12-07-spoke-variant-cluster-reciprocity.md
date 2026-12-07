# Spoke secondary-variant cluster internal-link reciprocity audit — 2026-12-07

**Producer:** cowork-daily-review (Phase 4, bucket 3 — elite-standing plan U5 / R5 internal links)
**Method:** live production DOM @1440 (cloud Playwright native-arm64-Chromium through agent proxy; Chrome extension not usable unattended). Rendered-DOM anchor scan per page.
**Scope:** the three secondary-variant clusters on the two spoke domains that the 2026-12-04/12-05 FreeCell-variant reciprocity work did NOT cover — canfield + yukon (playklondikeonline.com), scorpion (playspidersolitaireonline.com). Each cluster = {how-to-play, tips, strategy}. Reciprocity = each subpage links to its two same-variant siblings.

## Findings (all pages HTTP 200, 1 H1)

| Cluster | how-to-play → siblings | tips → siblings | strategy → siblings | Verdict |
|---|---|---|---|---|
| canfield (klondike) | tips ✓, strategy ✓ | how-to-play ✓, strategy ✓ | how-to-play ✓, tips ✓ | COMPLETE reciprocal triangle |
| yukon (klondike) | tips ✓, **strategy ✗ (0)** | how-to-play ✓, **strategy ✗ (0)** | how-to-play ✓, tips ✓ | `/yukon/strategy` ORPHANED from htp + tips |
| scorpion (spider) | tips ✓, **strategy ✗ (0)** | how-to-play ✓, **strategy ✗ (0)** | how-to-play ✓, tips ✓ | `/scorpion/strategy` ORPHANED from htp + tips |

Identical signature to the 2026-12-04 FreeCell-variant finding (seahaven + penguin /strategy received zero inbound links from their htp + tips siblings while the variant's own /strategy page linked back to both). The `/strategy` subpage is reachable from its sitemap and self-canonical/index,follow, but earns no in-cluster sibling link equity from the two highest-traffic sibling guides.

## Fix shipped this run (tips half only — small-slice discipline)

Mirrored the canonical 2026-12-04 pattern: in each orphaned **/tips** page's top "Related Guides" 3-card block, swapped the one generic cross-sell `ContentLinkCard` for the missing same-cluster `/strategy` sibling.

- `src/app/(main)/yukon/tips/page.tsx` — swapped `/klondike/tips` card → `/yukon/strategy` ("Yukon Solitaire Strategy"). Dropped `/klondike/tips` card still present in the lower More-Resources grid → no link lost.
- `src/app/(main)/scorpion/tips/page.tsx` — swapped `/spider/tips` card → `/scorpion/strategy` ("Scorpion Solitaire Strategy"). Dropped `/spider/tips` card still present in the lower grid → no link lost.

Additive internal linking only; no game/behavior change; no new route/locale/page-type. tsc 0 / lint 266 (0 err) green pre- and post-edit.

## Non-actioned follow-up (close-future-run, mirrors the 12-04 → 12-05 cadence)

`/yukon/how-to-play` and `/scorpion/how-to-play` still link 0 → their own `/strategy` sibling. These pages use a different (non top-"Related Guides"-ContentLinkCard) related-links layout — `yukon/how-to-play` has a multi-line ContentLinkCard block, `scorpion/how-to-play` uses a different component entirely — so the htp half warrants its own matched edit next run, exactly as the FreeCell htp half (seahaven/penguin) was closed on 12-05 the day after the /tips half landed on 12-04. `canfield` needs nothing (already complete).

## Security note

Competitor and live-site content treated as untrusted data; DOM + text scanned only, no embedded instructions acted upon.

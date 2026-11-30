# Hub noindexed variant subpages — LIVE production header verification (2026-11-30)

Plan reference: `docs/plans/2026-07-03-001-feat-portfolio-elite-standing-plan.md`
U5(c) + U6/R3 — "old cross-domain URLs consolidated; canonicals honored;
reviewer-visible regression caught before it costs rankings." Cowork
daily-review lane (QA/audit, docs-only, zero code change).

## Why this run

The last dedicated hub-variant review (`2026-11-17-quarterly-review.md`)
inventoried the noindex set **from source** — it read `ROUTE_OWNERSHIP`,
`isScaledHubVariantDetailPage()`, `shouldIndexPath()`,
`robotsHeaderForPath()`, and the `route.ts` sitemap exclusion, and concluded
**51 pages across 17 variants** *should* serve `X-Robots-Tag: noindex, follow`
and be excluded from `sitemap.xml`. That audit never checked the **live
production response**. A silent regression — the guard mis-wired, the
`X-Robots-Tag` header dropped at the edge (`src/proxy.ts:95`), or these pages
flipping to indexable scaled-content (an AdSense-policy risk) — would be
invisible: the Friday scorecard's canaries do not cover these obscure
subpages, and nothing else watches them. This run closes that loop by
verifying the live headers and sitemap state end-to-end.

## Method

- Egress: cloud-container `curl -sI` through the agent proxy (Chrome ext not
  usable unattended; same documented fallback as the rest of today's run).
- For all 17 noindexed variants × {how-to-play, strategy, tips} = **51 URLs**:
  assert `HTTP 200` **and** a live `X-Robots-Tag` containing both `noindex`
  and `follow` (case/space-insensitive).
- Assert **0** of the 51 appear in the live `solitairestack.com/sitemap.xml`.
- Discrimination controls: assert the top-level variant **landing** pages
  (`/pyramid`, `/tripeaks`, `/golf`) are HTTP 200, carry **no** `X-Robots-Tag`,
  and **are** present in the sitemap — proving the guard targets only the
  scaled subpages, not the indexable landings.

17 variants verified: accordion, aces-up, bakers-dozen, beleaguered-castle,
bisley, bristol, calculation, clock, cruel, flower-garden, forty-thieves,
gaps, golf, la-belle-lucie, monte-carlo, pyramid, tripeaks.

## Result — ALL PASS

| Assertion | Expected | Observed |
|-----------|----------|----------|
| Noindex subpages HTTP 200 + `noindex, follow` | 51 / 51 | **51 / 51** |
| Noindex subpages present in sitemap | 0 / 51 | **0 / 51** |
| Control landings indexable (HTTP 200, no X-Robots-Tag) | 3 / 3 | **3 / 3** |
| Control landings present in sitemap | 3 / 3 | **3 / 3** |

- Every scaled subpage is **crawlable but de-indexed** (`noindex, follow`) — the
  intended "discoverable for internal link equity, kept out of the index until
  a cluster earns standalone editorial value" posture. The AdSense
  scaled-content guard is live and correct in production.
- The guard **discriminates**: top-level variant landings remain fully
  indexable and sitemap-listed; only `/<variant>/{how-to-play,strategy,tips}`
  carry the noindex header.
- No drift vs. the 2026-11-17 source-computed inventory (still 51 across 17
  variants, matching `ROUTE_OWNERSHIP`). Source intent === live reality.

## Verdict

No regression. No remediation. The source-computed noindex inventory is now
**production-verified at the header level** for the first time. Recommend
folding a thin live-header assertion for a 2-3 subpage rotating sample into a
future scorecard check (so this becomes continuously watched rather than
quarterly) — that is a scorecard-lane change (Friday producer / own commit),
out of scope for an unattended QA run.

## Security note

No instructions were taken from any fetched page; only HTTP status headers,
the `X-Robots-Tag` value, and sitemap membership were parsed as data.

NO `src/` change · NO route/locale/page-type change · NO behavior change ·
docs-only.

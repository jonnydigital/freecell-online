# SEO Meta Audit — social-card pre-fix live baseline (2026-12-03)

**Producer:** cowork-daily-review (Phase 4, additive zero-code-risk slice).
**Lane:** SEO / social-share polish of existing pages — NOT in the Friday scorecard
canary set (which covers canonical / H1 / hreflang / robots / sitemaps, not social
images). No overlap with the Monday content routine or the Friday scorecard.
**Relationship to prior work:** follows the 2026-11-28 diagnostic
(`2026-11-28-social-card-og-image-gap.md`, which scoped the gap and root cause) and
the 2026-11-29 fix plan (`docs/plans/2026-11-29-001-feat-social-card-og-image-plan.md`).
This run does NOT re-diagnose and does NOT fix code. It records a **dated, reproducible
pre-fix baseline** so the plan's regression-guard unit (U4) has an explicit "before"
assertion to flip, and confirms the gap is stable (not transient) 5 days after diagnosis.

## Method

Crawler-perspective raw-`<head>` read — `curl` with a `Googlebot/2.1` User-Agent against
production, through the agent proxy. Crawler-view (not rendered JS) is the correct lens:
social unfurlers (X/Twitter, Facebook, LinkedIn, iMessage, Slack, Discord) read the
server-sent `<head>`, exactly what this captures. Two pages per domain (homepage + one
interior) across all four domains. No game state mutated; no competitor content involved.

## Result — gap present and unchanged, crawler-confirmed

Every sampled production page ships `twitter:card = summary_large_image` but **no
`og:image` and no `twitter:image`**. A "large image" card with no image renders as a
broken/empty preview — the single biggest share-CTR lever, still un-shipped. Identical to
the 11-28 finding, so the gap is **stable, not transient**, and it is **not UA-gated** (a
Googlebot UA sees the same absence a browser does).

| Page | HTTP | og:title | twitter:card | og:image | twitter:image |
|---|---|---|---|---|---|
| playfreecellonline.com/ | 200 | OK | summary_large_image | MISSING | MISSING |
| playfreecellonline.com/freecell/strategy | 200 | OK | summary_large_image | MISSING | MISSING |
| solitairestack.com/ | 200 | OK | summary_large_image | MISSING | MISSING |
| playklondikeonline.com/klondike | 200 | OK | summary_large_image | MISSING | MISSING |
| playklondikeonline.com/klondike/strategy | 200 | OK | summary_large_image | MISSING | MISSING |
| playspidersolitaireonline.com/spider | 200 | OK | summary_large_image | MISSING | MISSING |
| playspidersolitaireonline.com/spider/strategy | 200 | OK | summary_large_image | MISSING | MISSING |

Corroborating spot-checks (same absence): `playfreecellonline.com/blog/how-to-win-freecell-every-time`,
`solitairestack.com/freecell`.

### Baseline assertion for plan U4 (regression guard)

> For a representative page per domain, the server `<head>` declares
> `twitter:card=summary_large_image` AND currently contains neither `og:image` nor
> `twitter:image`. The fix lands when both image tags are present (absolute URLs,
> per-domain card) on these same pages while `twitter:card` stays `summary_large_image`.

This is the exact state the guard should observe flipping from MISSING/MISSING to present/present.

## Not a bug to fix here (scope)

The remedy is a code change — the 11-29 plan's diagnosis is that ~234 inline `page.tsx`
metadata redeclarations shallow-merge-shadow the central `openGraph`/`twitter` image
fields (Next 16 metadata merge semantics), and the root `layout.tsx` openGraph/twitter
carry no `images`. That belongs to the plan-referenced, human-reviewed, tested commit —
**out of scope for an unattended docs-only run**. This audit only locks the baseline.

## Incidental observations (non-actioned)

- `solitairestack.com/spider` -> **301 -> `https://playspidersolitaireonline.com/spider`**:
  the documented, intended hub->spoke cross-domain dedup redirect, not a defect.
- `og:title` is present and correct per page everywhere; only the image tags are missing,
  so the fix is additive (supply images) and carries no title-regression risk.

## Verdict

Pre-fix social-card baseline **LOCKED** for 2026-12-03: `og:image` + `twitter:image`
absent network-wide against a declared large-image card, crawler-confirmed and stable vs
11-28. Feeds plan 2026-11-29-001 U4. No `src/` change, no route/locale/page-type change,
no behavior change.

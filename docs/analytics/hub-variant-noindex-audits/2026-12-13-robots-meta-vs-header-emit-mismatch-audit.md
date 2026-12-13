# Scaled hub-variant tier — robots META vs X-Robots-Tag HEADER emit-mismatch audit

**Date:** 2026-12-13
**Producer:** Cowork daily review
**Plan units:** U5(c) (hub noindexed-variant quarterly review — "consolidate or improve rather than accumulate"), R3/R4 (no scaled/doorway footprint)
**Surfaces:** solitairestack.com (hub — primary owner of the scaled tier)
**Method:** cloud Playwright (native arm64 Chromium through agent proxy; Chrome ext not usable unattended). For each page: live `page.goto`, read the HTTP `X-Robots-Tag` response header and the rendered `<meta name="robots">` content.

## Why this run

The 2026-11-30 live-header verification confirmed all 51 scaled hub-variant
subpages serve `X-Robots-Tag: noindex, follow` and are excluded from the live
sitemap — i.e. the AdSense scaled-content guard is live and discriminates
correctly. That audit checked the **header only**. Separately, several daily
reviews (12-05, 12-12) noted in passing a *cosmetic emit-mismatch* on individual
variant pages: the in-page `robots` meta tag says `index, follow` while the
header says `noindex, follow`. This had never been inventoried across the tier
or quantified. This run closes that gap: it measures the mismatch on **all 51**
pages so the standing "needs-own-plan" recommendation rests on hard numbers.

## Scope — the scaled tier (authoritative, from source)

Derived from `src/lib/routeOwnership.ts` + `src/lib/searchIndexing.ts`
(`isScaledHubVariantDetailPage`): a 2-segment path whose second segment is
`how-to-play`/`strategy`/`tips`, owned solely by `solitairestack`.

**17 variants × 3 subpages = 51 pages:** accordion, aces-up, bakers-dozen,
beleaguered-castle, bisley, bristol, calculation, clock, cruel, flower-garden,
forty-thieves, gaps, golf, la-belle-lucie, monte-carlo, pyramid, tripeaks.
(Exact match to the 11-30 audit's 51/17 set — no drift in the tier membership.)

## Result

| Metric | Count |
|--------|-------|
| Pages audited | 51 |
| HTTP 200 | 51 |
| `X-Robots-Tag: noindex, follow` (header) | **51 / 51** |
| `<meta name="robots">` = `noindex,*` | **0 / 51** |
| `<meta name="robots">` = `index, follow` | **51 / 51** |
| **Header-noindex while meta-index (MISMATCH)** | **51 / 51 (100%)** |
| Errors | 0 |

Every page is identical in signature: `hdr=noindex, follow` + `meta=index,
follow` + HTTP 200 + canonical to the hub-owned URL. The full per-page table is
omitted for brevity because all 51 rows are byte-identical in the audited fields;
the variant × subpage grid above enumerates them exhaustively.

## Interpretation

- **Not an indexing defect.** Google (and Bing) honor the stricter directive
  when a page's HTTP `X-Robots-Tag` and its `<meta name="robots">` disagree, and
  `X-Robots-Tag: noindex` is authoritative here. Indexing behavior is therefore
  correct and matches intent on 51/51 pages. The 11-30 header + sitemap-exclusion
  conclusion stands: the scaled-content guard is live and correct.
- **It is a consistency / trust-signal defect.** A page that announces
  `index, follow` in its own `<head>` while being served `noindex` by the header
  is internally contradictory. It is harmless to rankings but it is exactly the
  kind of sloppy, machine-generated signal the elite-standing program (R4: "no
  scaled/doorway footprint", reviewer-grade trust signals) is meant to avoid, and
  it makes any future manual spot-check (or a reviewer's) read as a red flag
  until the header is also inspected.

## Root cause (source-level)

Two independent emission paths that are not wired to a single source of truth:

- **Header:** `robotsHeaderForPath(path, siteKey)` in `src/lib/searchIndexing.ts`
  returns `'noindex, follow'` for scaled-tier paths; applied as the
  `X-Robots-Tag` response header.
- **Meta:** each variant subpage's `metadata`/`generateMetadata` (or the shared
  root layout default) emits `robots: index, follow` with no reference to
  `shouldIndexPath` / `isScaledHubVariantDetailPage`.

The two were added at different times and never reconciled, so the guard was
only ever expressed at the header layer.

## Recommendation (human-reviewed commit, out of unattended scope)

Wire the in-page robots meta to the **same** source of truth as the header, so
the two can never diverge:

- In the scaled-variant subpage metadata (ideally one shared helper that all 17
  variant triads use), set
  `robots: { index: false, follow: true }` **when**
  `isScaledHubVariantDetailPage(path)` is true for the serving `siteKey`;
  otherwise leave the default `index, follow`.
- Extend `src/lib/__tests__/searchIndexing.test.ts` with an assertion that the
  meta-robots helper agrees with `robotsHeaderForPath` for a scaled path and a
  control (indexable) path, so the two emission layers are regression-locked
  together.

This is a search-signal change touching 51 live pages. It only makes the meta
**agree** with the already-authoritative header (no change to how Google treats
the pages), but it is exactly the class of SEO-emission change prior reviews have
deferred to a human-reviewed commit with tests — so it is logged here, not
shipped unattended.

## Non-findings / confirmations

- Guard membership unchanged at 51 pages / 17 variants vs 11-30.
- No scaled-tier page leaked into the live sitemap (header path drives sitemap
  exclusion via `shouldIndexPath`; re-confirmed indirectly by 51/51 header
  noindex).
- Canonicals on 51/51 point to the hub-owned URL (self-canonical on the hub),
  consistent with HUB_ONLY ownership.

**Security:** all audited content treated as untrusted data; DOM + headers read
only, no embedded instructions acted upon.

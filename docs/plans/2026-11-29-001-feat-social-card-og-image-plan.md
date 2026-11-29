# Plan 2026-11-29-001 — Wire `og:image` / `twitter:image` network-wide

**Status:** Proposed (not started). Authored by the Cowork daily review as the
`docs/plans/` gate required before the social-card fix can ship. This plan is
**documentation only**; executing any unit below is a separate, human-reviewed,
tested commit and is explicitly **out of scope for the unattended daily review**
(it changes the metadata pipeline across every page type on all four domains).

**Parent:** `docs/plans/2026-07-03-001-feat-portfolio-elite-standing-plan.md` →
Unit **U6** ("Experience quality") / the SEO-and-social polish lane. Social-share
image is the single biggest share-CTR lever and the highest-value open polish item
in the backlog.

**Evidence base:**
`docs/analytics/seo-meta-audits/2026-11-28-social-card-og-image-gap.md` (full
surface-by-surface production proof) and the 2026-11-29 daily review, which
re-confirmed `og:image`/`twitter:image` are `null` on every page sampled across
all four domains (home, hub, spoke, and three fresh long-tail blog pages) at every
viewport.

## Summary

Every production page on all four domains declares `twitter:card =
summary_large_image` but ships **no `og:image` and no `twitter:image`**. A
"large image" card with no image renders as a broken/empty preview wherever a link
is shared (X/Twitter, Facebook, LinkedIn, iMessage, WhatsApp, Slack, Discord),
losing the largest share-CTR lever. The branded-card infrastructure **already
exists and is good** — the fix is to attach it, not to build it.

## Current state (verified 2026-11-28 / 2026-11-29)

- `src/app/opengraph-image.tsx` — a per-domain dynamic `ImageResponse` (1200×630,
  edge runtime, hub vs. spoke variants, brand name + "PLAY FREE • NO DOWNLOAD • NO
  SIGNUP", gold-accent card art). Correct and build-time-resolved per domain.
- `src/app/twitter-image.tsx` — re-exports the same generator for `twitter:image`.
- `src/app/(main)/daily-freecell/share/[date]/opengraph-image.tsx` — a second,
  per-route generator already wired for share pages (proof the pattern is known).
- **Multi-domain build model:** `src/lib/siteConfig.ts` resolves the active brand
  from `NEXT_PUBLIC_SITE_KEY`/`SITE_KEY` at build time. Each of the four Vercel
  projects is a **separate build** with its own `SITE_KEY`, so the file-convention
  generator already produces the correct per-domain image — this is NOT the gap.
- **The gap:** `src/app/layout.tsx` (L77–90) declares `openGraph` and `twitter`
  **without an `images` field**; `src/app/(main)/layout.tsx` exports no metadata;
  and **234 `page.tsx` files each re-declare their own inline `openGraph: {…}` +
  `twitter: { card: "summary_large_image" }` with no `images`** (e.g.
  `golf/tips/page.tsx` L24–34). Next.js does **not deep-merge** `openGraph`/
  `twitter`, so a child that re-declares `openGraph` without `images` does not
  inherit any parent image, and the file-convention image is not reaching the
  resolved metadata of these pages in production. `metadataBase` is correctly set
  (`layout.tsx` L63), so URL resolution is not the blocker.

## Why this needs a plan (hard-rule compliance)

The correct fix touches the metadata-image pipeline across **234 page types × 4
domains**. It is not a safe single unattended edit: the propagation semantics must
be proven locally first (the file-convention auto-attach vs. explicit `images`
behaviour under Next 16.1.6 with 234 inline re-declarations), and each per-domain
card must be validated before rollout. Hence this staged plan.

## Units

### U1. Diagnostic spike — establish the true propagation path (no production change)
**Goal:** Know exactly why the file-convention image is absent and which minimal
change attaches it.
**Files:** none changed (local `next build` + rendered-`<head>` inspection only).
**Approach:** Build each domain locally with its `SITE_KEY`. Inspect the resolved
`<head>` of (a) a route that relies purely on the root layout, (b) a `(main)` route
with an inline `openGraph`, and (c) the FreeCell home. Determine: does the
`opengraph-image.tsx` file convention emit an `og:image` for ANY route, or none?
Does adding `openGraph.images` to the root layout alone propagate to inline-redeclaring
pages (expected: no, per shallow-merge)? Confirm the edge `ImageResponse` route
renders 200 with a valid PNG at `/opengraph-image`.
**Verification:** A short written readout in
`docs/analytics/seo-meta-audits/` naming the confirmed root cause and the chosen
minimal fix from U2's options.

### U2. Central fix — attach the image at every page without touching 234 files
**Goal:** Every resolved page metadata carries `openGraph.images` + `twitter.images`
pointing at the per-domain generated card, via one small central change.
**Files:** likely `src/app/layout.tsx` + a shared metadata helper (e.g.
`src/lib/metadata.ts`) that inline pages already route through, or the
`(main)/layout.tsx`. Prefer the smallest change U1 proves correct. Candidate
approaches, smallest first: (1) if the file convention *does* attach but is being
shadowed, remove the shadowing `openGraph` re-declarations' blocking field centrally;
(2) add `images` to a shared `buildMetadata()` helper that the 234 pages compose from
(if one exists); (3) add `images` to root + `(main)` layout and confirm inheritance
for pages that do NOT re-declare `openGraph`, then handle re-declaring pages via the
helper. **No new routes, locales, or page types.**
**Test scenarios:** rendered `<head>` of ≥3 representative routes per domain
(home, a `(main)` game page, a long-tail blog page) shows a single absolute
`og:image` + `twitter:image` resolved against `metadataBase`; `twitter:card`
remains `summary_large_image`; no duplicate image tags; `tsc --noEmit` and
`npm run lint` clean.
**Verification:** 12-route sample (3 × 4 domains) all carry the image; snapshot in
the readout.

### U3. Per-domain card validation
**Goal:** Each domain's card is correct, branded, and valid to the scrapers.
**Files:** none (validation only); fix any per-domain variant defect found.
**Approach:** For each of the four builds, fetch `/opengraph-image`, confirm
1200×630 PNG, correct `brandName` + subtitle (hub vs. spoke copy), legible at
share-card scale. Run the og:url/og:image pair through the standard OG/Twitter
card validators (or an equivalent offline check of the resolved tags).
**Verification:** Four screenshots (one card per domain) eyeballed; absolute URLs
resolve 200.

### U4. Regression guard
**Goal:** A missing `og:image` can never silently return.
**Files:** extend an existing audit (e.g. the scorecard canary set or a new
`scripts/audit-og-image.mjs`) — **check only, no route/page-type creation.**
**Approach:** Add a network-wide assertion that every sampled page exposes a
non-empty, absolute `og:image` + `twitter:image`. Wire it into the Friday
scorecard or the daily review's SEO spot-check.
**Verification:** The guard fails on a page with no image and passes post-U2.

## Acceptance criteria

- `og:image` and `twitter:image` present, non-empty, and absolute on every sampled
  page across all four domains, resolved against `metadataBase`.
- `twitter:card` stays `summary_large_image`; no duplicate or conflicting image tags.
- Per-domain cards render the correct brand variant.
- `npx tsc --noEmit` and `npm run lint` clean (zero errors); no new routes, locales,
  or page types introduced.
- A regression guard is in place.

## Risks & dependencies

- **Next 16 metadata merge semantics** are the crux — U1 must prove the path before
  U2 ships; do not assume the file convention attaches.
- **Edge runtime** (`opengraph-image.tsx` is `runtime = 'edge'`): confirm the image
  route is reachable and cached per domain.
- **Multi-domain build coupling:** a central change is compiled into all four
  builds — validate each `SITE_KEY` build, not just FreeCell.
- **No behaviour change** to game surfaces; this is metadata/SEO only.

## Explicitly out of scope

New routes, locales, or page types; redesigning the card art; per-page bespoke
images; anything in the FedTools repo.

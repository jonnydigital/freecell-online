# Comparison-page cross-domain canonical consolidation audit — 2026-12-12

**Producer:** cowork-daily-review · **Requirement:** R3 (each domain verifiably
indexed as a standalone property: correct sitemaps, canonicals honored, old
cross-domain URLs consolidated) · **Scope:** docs-only, zero code change.

## Why this audit

Phase 3 long-tail spot-check landed on `/spider/klondike-vs-spider` — a
comparison page that lives *under* a spoke-owned path segment (`/spider/*` is
owned by playspidersolitaireonline.com) but is declared `HUB_ONLY` in
`src/lib/routeOwnership.ts`. That is the only comparison page in the network
whose path nests under a spoke's territory, so its cross-domain behavior had
never been verified live. This audit confirms the whole comparison-page family
consolidates to the hub correctly and records the posture as a stable baseline.

## Declared ownership (source of truth)

`src/lib/routeOwnership.ts` → `ROUTE_OWNERSHIP` declares every `*-vs-*`
comparison page as `HUB_ONLY` (`owners: ['solitairestack']`,
`primaryOwner: 'solitairestack'`):

- `/freecell-vs-spider`, `/freecell-vs-klondike`, `/freecell-vs-bakers-game`,
  `/freecell-vs-eight-off`, `/spider-vs-scorpion`, `/klondike-vs-pyramid`
- `/spider/klondike-vs-spider` ← the one nested under a spoke-owned segment

Intent: comparison content is network-level (hub) editorial; spokes must not
render near-duplicate copies (the exact scaled/duplicate-content footprint that
got solitairestack.com rejected in 2026-05). The hub is the single canonical
owner; spoke requests must consolidate to it.

## Live verification (2026-12-12)

### 1. Spoke requests 301-redirect to the hub (hard consolidation)

| Requested URL (on spoke) | First hop | Redirects to |
|---|---|---|
| playspidersolitaireonline.com/spider/klondike-vs-spider | **301** | solitairestack.com/spider/klondike-vs-spider |
| playspidersolitaireonline.com/spider-vs-scorpion | **301** | solitairestack.com/spider-vs-scorpion |
| playfreecellonline.com/freecell-vs-spider | **301** | solitairestack.com/freecell-vs-spider |
| playklondikeonline.com/klondike-vs-pyramid | **301** | solitairestack.com/klondike-vs-pyramid |

A 301 is a stronger consolidation signal than a canonical tag alone: the spoke
serves **no** 200 duplicate, so there is nothing for a reviewer to flag as
scaled content. The nested `/spider/klondike-vs-spider` behaves identically to
the top-level comparison pages — the spoke-owned `/spider/*` prefix does **not**
leak a 200 for this hub-owned sub-path.

### 2. Hub serves + self-canonicals + sitemaps the pages

- `solitairestack.com/spider/klondike-vs-spider` → HTTP 200, 1 H1
  ("Klondike vs Spider Solitaire"), self-canonical to the hub, `index, follow`,
  no `X-Robots-Tag`, 5 JSON-LD types (Organization, WebSite, Article, FAQPage,
  BreadcrumbList), title 72 chars, meta 125 chars unique.
- `solitairestack.com/spider-vs-scorpion` → HTTP 200 (served on hub).

### 3. Sitemaps discriminate correctly

- Hub sitemap (`solitairestack.com/sitemap.xml`): `/spider/klondike-vs-spider`
  present (count 1).
- Spider-spoke sitemap (`playspidersolitaireonline.com/sitemap.xml`):
  `/spider/klondike-vs-spider` **absent** (count 0).

The spoke neither serves nor advertises the page; only the canonical owner (hub)
does. No conflicting signals anywhere in the graph.

## Verdict

**PASS — comparison-page cross-domain consolidation is coherent and correct.**
Declared `HUB_ONLY` ownership matches live reality on every surface tested:
spoke → 301 → hub, hub self-canonical + indexable + in hub sitemap, spoke
sitemap excludes it. The source-intent (comparison content is hub-only to avoid
a scaled/duplicate footprint) is enforced end-to-end. Nothing to fix.

## Companion long-tail spot-check (Phase 3, same run)

- `/flower-garden/strategy` (freecell owner) — secondary-variant **noindex**
  guard tier: `X-Robots-Tag: noindex, follow` + canonical → hub + robots-meta
  `index, follow` (cosmetic meta/header emit-mismatch, header wins; same posture
  documented 2026-11-30 / 2026-12-05, not a regression). 1 H1, 5 JSON-LD, meta
  158 unique.
- `/canfield/strategy` (klondike spoke) — CLEAN: self-canonical to the spoke,
  `index, follow`, no `X-Robots-Tag`, 5 JSON-LD (Org, WebSite, BreadcrumbList,
  Article, FAQPage), 1 H1, title 63, meta 132 unique, 55 internal / 29 cluster
  links. Core klondike-family variant indexable on its spoke = correct.

## Recommendation (out of unattended scope)

The comparison-page 301 posture is a good candidate for a thin standing
assertion in the Friday scorecard (one rotating check: a sampled spoke request
for a hub-owned comparison page 301s to the hub, and the spoke sitemap excludes
it). Scorecard-lane change — left for the scorecard producer, not actioned here.

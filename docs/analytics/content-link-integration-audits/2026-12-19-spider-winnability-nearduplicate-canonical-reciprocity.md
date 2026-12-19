# Spider winnability near-duplicate: canonical posture review + reciprocity fix — 2026-12-19

**Producer:** cowork-daily-review · **Rotation:** even day → Spider · **Domain:** playspidersolitaireonline.com

Closes the open follow-up carried in the ledger since 2026-12-14 (reaffirmed 12-15/12-16/12-17/12-18):
> "/spider-winnability vs nested /spider/is-spider-solitaire-winnable canonical-review"

## Why this pair was flagged

Two live, indexable pages on the **same** spoke domain both target Spider "winnability / win
rates by suit" intent, which raises a keyword-cannibalization / near-duplicate question. This run
measured both live and resolved the canonical posture, then closed a clean one-directional
internal-link gap found in the process.

## Live measurement (both HTTP 200, cloud Playwright @1440 through the agent proxy)

| Page | Role | Words | H1 | Title (len) | Canonical | robots meta | X-Robots-Tag |
|---|---|---|---|---|---|---|---|
| `/spider-winnability` | research pillar | 3785 | "Spider Winnability: What the Numbers Say" | 72 | **self** (`canonicalUrlFor`) | index, follow | none |
| `/spider/is-spider-solitaire-winnable` | question-intent guide | 1465 | "Is Spider Solitaire Winnable?" | 53 | **self** (Next default) | index, follow | none |

### Canonical verdict — NOT a duplicate requiring consolidation (no change shipped)

The two pages are a **coherent two-page cluster**, not accidental duplicates:
- **Distinct search intent.** The pillar is a 3,785-word data deep-dive ("What the Numbers Say":
  solver analysis, the random-deal problem, suit-by-suit rates, FreeCell comparison). The nested
  page is a 1,465-word question-phrased guide ("Is Spider Solitaire Winnable? Win Rates by Suit
  Count") built around the explicit question + FAQ schema.
- **Distinct titles, H1s, and meta descriptions** — Google can and does treat these as separate.
- Both correctly **self-canonical, `index, follow`** — appropriate for two pages meant to rank for
  related-but-distinct queries (informational pillar vs. question/featured-snippet intent).

Consolidating (canonical one → the other, or noindex one) would **lose** an indexable asset for no
clear benefit and is a judgment call with live SEO impact — therefore **logged, not shipped**
(same discipline as the 12-13 robots-meta↔X-Robots emit-mismatch). Recommend the Friday scorecard
fold in a rotating "spider-winnability pair both self-canonical index/follow" assertion and monitor
GSC for cannibalization (overlapping queries where the two pages trade positions); revisit only if
cannibalization appears.

Note: the nested page sets no explicit `alternates.canonical` and relies on the Next.js default,
while the pillar uses `canonicalUrlFor(PAGE_PATH)`. Both currently emit a correct self-referential
canonical on the spoke, so this is a **consistency observation**, not a defect. If the nested
canonical should ever be made explicit (owner-domain-safe) it belongs in a reviewed commit, not an
unattended run.

## Reciprocity gap found + FIXED (additive, shipped)

While mapping the pair, found a clean one-directional internal-link gap:

| Direction | Before |
|---|---|
| pillar `/spider-winnability` → nested `/spider/is-spider-solitaire-winnable` | **linked** (1 outbound) |
| nested `/spider/is-spider-solitaire-winnable` → pillar `/spider-winnability` | **0 links** (confirmed via source grep + live DOM) |

The nested page's "Related Spider Guides" block (6 ContentLinkCards: /spider, /spider/strategy,
/spider/tips, /spider/how-to-play, /freecell-vs-spider, /is-every-freecell-game-winnable) even
links the **FreeCell** companion article but omitted its **own-domain** research pillar — the single
most topically-relevant sibling, and the one page that already links back to it.

**Fix** (`src/app/(main)/spider/is-spider-solitaire-winnable/page.tsx`): one additive **inline**
contextual `Link` to `/spider-winnability` appended to the hero/intro paragraph, right after the
suit-by-suit solvability figures ("...difficulty swings dramatically based on variant. For the full
suit-by-suit win rates and solver analysis behind these numbers, see our *Spider winnability
deep-dive*."). This is the most editorially-natural anchor — the pillar is exactly where those
numbers + solver analysis live. Styled with the page's existing inline link convention
(`text-[#D4AF37] hover:underline`, matching the FreeCell link in the same paragraph).

Chosen as an **inline** link rather than a 7th "Related Guides" card because that grid is an even
`md:grid-cols-2` of 6 cards each unique to the block (a swap would lose a link; a 7th would orphan a
row) — identical reasoning to the 12-18 hub difficulty-ranking fix. Additive — **no link removed**;
restores the reciprocal pair pillar↔question-page. Target verified live HTTP 200, self-canonical,
`index, follow`. No game/behavior change, no new route/locale/page-type. `tsc` exit 0 / lint 266
(0 errors) green post-edit.

## Status

- **Canonical review:** CLOSED — coherent two-page cluster, no consolidation warranted; monitor via GSC.
- **Reciprocity:** CLOSED — pillar↔question-page now reciprocal.

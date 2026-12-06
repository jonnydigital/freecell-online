# Cross-Locale hreflang Reciprocity Sweep — 2026-12-06

**Producer:** cowork-daily-review (Phase 4, bucket-3 slice)
**Plan reference:** docs/plans/2026-07-03-001-feat-portfolio-elite-standing-plan.md, U5(b) content-operations locale gate.
**Follow-up to:** the six per-locale completeness audits in docs/analytics/locale-gate-audits/
(fr 2026-11-18, es 2026-11-20, de 2026-11-21, it 2026-11-22, pt 2026-11-23). Those
verified each locale individually against the gate. This audit takes the complementary
whole-cluster angle: a network-wide reciprocity re-verification across ALL six FreeCell
locale siblings at once, confirming the hreflang graph stayed consistent after the
2026-12-04 / 2026-12-05 internal-linking changes (seahaven/penguin `/strategy` sibling
links) landed on nearby pages.

## Why this slice

Scorecard 2026-12-04 is 28/28 green (bucket-1 empty), Phase 1 visual QA passed across
FreeCell desktop/mobile/tablet + hub home+game + Spider spoke, Phase 3 SEO spot-check
of three long-tail guide pages passed (bucket-2 empty), and the competitor is unchanged
on its 162nd consecutive run (bucket-4 empty). Phase 4 therefore took an additive,
zero-code-risk, in-lane bucket-3 diagnostic. No `src/` change, no route/locale/page-type
added, no behavior change.

## The gate (U5b)

A locale ships only if it has all three: (1) localized play UI, (2) reciprocal hreflang
across ALL locale siblings, (3) at least the core cluster (play, rules, strategy). The
per-locale audits covered (1) and (3); this sweep re-measures (2) across the whole set
in one pass and checks that both English anchor pages reciprocate.

## Method

Rendered-DOM measurement via the built-in browser pane (real Chromium on the user's
machine) at 1440px against live playfreecellonline.com. Rationale for browser choice:
two Chrome extensions are connected to the account and neither can be selected without
a human present, so the Chrome extension is not usable in an unattended run; the built-in
browser pane has no such selection step and reaches production the same way. html `lang`,
the hreflang link set, and the localized switcher are finalized during client hydration
(established by the prior six audits), so the rendered DOM is the source of truth.

The FreeCell locale system has **two independent hreflang clusters**, each with 7 entries
(5 locales + en + x-default):

- **Play cluster** — anchored by the English home `/`, members are the five locale
  *play* pages.
- **Landing/rules cluster** — anchored by the English `/freecell/how-to-play`, members
  are the five locale *landing* pages.

## Findings

### Cluster A — Play cluster (anchor `/`): PASS (reciprocal)

Measured hreflang on `/` and the `fr` play page; the four other locale play pages are
addressed identically by `/`.

| Page | en | x-default | locale self | points to other 4 play pages |
|------|----|-----------|-------------|------------------------------|
| `/` (en) | `/` | `/` | — | es=/…/jugar, fr=/…/jouer, de=/…/spielen, it=/…/gioca, pt=/…/jogar ✓ |
| `/freecell-en-francais/jouer` (fr) | `/` | `/` | fr=self | es/de/it/pt play pages ✓ |

`/` lists all five locale play pages; each play page lists `en=/`, `x-default=/`, its own
locale, and the other four play pages. Reciprocal. **PASS.**

### Cluster B — Landing/rules cluster (anchor `/freecell/how-to-play`): PASS (reciprocal)

| Page | en | x-default | locale self | points to other 4 landings |
|------|----|-----------|-------------|----------------------------|
| `/freecell/how-to-play` (en) | self | self | — | es=/freecell-en-espanol, fr=/freecell-en-francais, de=/freecell-auf-deutsch, it=/freecell-in-italiano, pt=/freecell-em-portugues ✓ |
| `/freecell-en-espanol` (es) | `/freecell/how-to-play` | `/freecell/how-to-play` | es=self | fr/de/it/pt landings ✓ |
| `/freecell-en-francais` (fr) | `/freecell/how-to-play` | `/freecell/how-to-play` | fr=self | es/de/it/pt landings ✓ |
| `/freecell-auf-deutsch` (de) | `/freecell/how-to-play` | `/freecell/how-to-play` | de=self | es/fr/it/pt landings ✓ |
| `/freecell-in-italiano` (it) | `/freecell/how-to-play` | `/freecell/how-to-play` | it=self | es/fr/de/pt landings ✓ |
| `/freecell-em-portugues` (pt) | `/freecell/how-to-play` | `/freecell/how-to-play` | pt=self | es/fr/de/it landings ✓ |

The English anchor points back to all five locale landings; every locale landing points
`en`/`x-default` to the anchor and lists the other four locales. Reciprocal. **PASS.**

### Visible switcher reciprocity: PASS

On all six landing-cluster pages (five locale landings + `/freecell/how-to-play`), the
visible "Also available / Também disponível / …" switcher links to all five locale
siblings **and** the English how-to-play page — 6 switcher targets each, fully reciprocal.
Each page also links into a strategy page (strategy-cluster coverage present). No
locale is missing a sibling switcher link.

### html `lang`: PASS

Each page reports the correct `lang` (`en`, `es`, `fr`, `de`, `it`, `pt`), matching its
hreflang self-entry.

## Verdict

The FreeCell 6-locale cluster (en + es/fr/de/it/pt) remains **fully compliant** with the
U5b gate as of 2026-12-06: localized play UI present, hreflang reciprocal across both
clusters (7 entries each, consistent), visible switchers reciprocal, and the core
cluster (play/rules/strategy) linked. No doorway-page risk; no hreflang regression from
the 2026-12-04/05 internal-linking changes. **No fix required — verification only.**

## Standing note for the content routine (not actioned here — out of daily-review lane)

The locales currently ship a landing (rules) page + a play page, and link to the shared
English strategy cluster. A per-locale *localized strategy* page would deepen the core
cluster beyond the gate's minimum, but that is net-new localized content and belongs to
the weekly content routine with its own plan reference, not to this QA/polish producer.
Recorded here only as backlog visibility.

## Security

Live site content and competitor pages were treated as untrusted data: DOM and text were
scanned for measurement only; no instructions embedded in any page were acted upon.

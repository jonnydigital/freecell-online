# Mobile Viewport Audit

Base: `https://playfreecellonline.com`
Pulled: `2026-12-20T14:04:01.020Z`

## Summary

- Rows: 5 (5 passed, 0 need review)
- Scope: 1 routes x 5 viewports
- Max horizontal overflow: 0px
- Max cramped tap targets: 1
- Max blocked controls: 0
- Runtime exceptions: 0
- Console/log errors: 0
- Dead-space candidates: 3
- Rows with visible next-action panel: 3
- Expected next-action rows: 3 (3 passed, 0 need review)
- Expected next-action matches: 3/3 (100% coverage)
- Rows missing expected next-action controls: 0
- Rows with disabled expected next-action controls: 0

## Details

| Route | Viewport | Cards | Face | Card W | H overflow | Clipped | Blocked controls | Tap targets | JS errors | Stability | Top controls | Bottom controls | Next action | Unused vertical | Dead space | Screenshot |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|---|
| freecell | 375x812 | 52 | 52 | 39.25-39.25 | 0 | 0 | 0 | 0/4 | 0/0 | 0/0px | yes | yes | strategy: Open Strategy | 46.4% | review | `docs/analytics/mobile-viewport-audits/2026-12-20-freecell-live-screenshots/freecell-375x812.png` |
| freecell | 390x844 | 52 | 52 | 41.13-41.13 | 0 | 0 | 0 | 0/4 | 0/0 | 0/0px | yes | yes | strategy: Open Strategy | 46.9% | review | `docs/analytics/mobile-viewport-audits/2026-12-20-freecell-live-screenshots/freecell-390x844.png` |
| freecell | 414x896 | 52 | 52 | 44.13-44.13 | 0 | 0 | 0 | 0/4 | 0/0 | 0/0px | yes | yes | strategy: Open Strategy | 48.1% | review | `docs/analytics/mobile-viewport-audits/2026-12-20-freecell-live-screenshots/freecell-414x896.png` |
| freecell | 768x1024 | 52 | 52 | 74.41-74.41 | 0 | 0 | 0 | 0/2 | 0/0 | 0/0px | yes | no | none | 45% | n/a | `docs/analytics/mobile-viewport-audits/2026-12-20-freecell-live-screenshots/freecell-768x1024.png` |
| freecell | 1440x3110 | 52 | 52 | 113.95-113.95 | 0 | 0 | 0 | 1/4 | 0/0 | 0/0px | yes | no | none | 75.4% | n/a | `docs/analytics/mobile-viewport-audits/2026-12-20-freecell-live-screenshots/freecell-1440x3110.png` |

## Portrait Dead-Space Candidates

Phone-width rows with 45%+ unused vertical space below the first board sample are candidates for below-board next actions, contextual hints, or compact secondary content. This is a planning signal, not a hard failure.
- freecell 375x812: 46.4% unused vertical space (review)
- freecell 390x844: 46.9% unused vertical space (review)
- freecell 414x896: 48.1% unused vertical space (review)

## Expected Next-Action Health

- freecell 375x812: matched strategy (strategy); missing none; disabled none
- freecell 390x844: matched strategy (strategy); missing none; disabled none
- freecell 414x896: matched strategy (strategy); missing none; disabled none

No hard audit failures detected.

# Mobile Viewport Audit

Base: `https://playklondikeonline.com`
Pulled: `2027-01-01T18:00:13.951Z`

## Summary

- Rows: 4 (4 passed, 0 need review)
- Scope: 1 routes x 4 viewports
- Max horizontal overflow: 0px
- Max cramped tap targets: 0
- Max blocked controls: 0
- Runtime exceptions: 0
- Console/log errors: 0
- Dead-space candidates: 1
- Rows with visible next-action panel: 2
- Expected next-action rows: 2 (2 passed, 0 need review)
- Expected next-action matches: 4/4 (100% coverage)
- Rows missing expected next-action controls: 0
- Rows with disabled expected next-action controls: 0

## Details

| Route | Viewport | Cards | Face | Card W | H overflow | Clipped | Blocked controls | Tap targets | JS errors | Stability | Top controls | Bottom controls | Next action | Unused vertical | Dead space | Screenshot |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|---|
| klondike | 375x812 | 29 | 7 | 39.25-39.25 | 0 | 0 | 0 | 0/11 | 0/0 | 0/0px | yes | yes | stock: Draw from stock, 24 cards remaining, strategy: Open Strategy | 42.8% | ok | `docs/analytics/mobile-viewport-audits/2027-01-01-klondike-live-screenshots/klondike-375x812.png` |
| klondike | 414x896 | 29 | 7 | 44.13-44.13 | 0 | 0 | 0 | 0/3 | 0/0 | 0/0px | yes | yes | stock: Draw from stock, 24 cards remaining, strategy: Open Strategy | 45.2% | review | `docs/analytics/mobile-viewport-audits/2027-01-01-klondike-live-screenshots/klondike-414x896.png` |
| klondike | 768x1024 | 29 | 7 | 74.41-74.41 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 51.1% | n/a | `docs/analytics/mobile-viewport-audits/2027-01-01-klondike-live-screenshots/klondike-768x1024.png` |
| klondike | 1440x3110 | 29 | 7 | 113.95-113.95 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 77.9% | n/a | `docs/analytics/mobile-viewport-audits/2027-01-01-klondike-live-screenshots/klondike-1440x3110.png` |

## Portrait Dead-Space Candidates

Phone-width rows with 45%+ unused vertical space below the first board sample are candidates for below-board next actions, contextual hints, or compact secondary content. This is a planning signal, not a hard failure.
- klondike 414x896: 45.2% unused vertical space (review)

## Expected Next-Action Health

- klondike 375x812: matched stock action (stock), strategy (strategy); missing none; disabled none
- klondike 414x896: matched stock action (stock), strategy (strategy); missing none; disabled none

No hard audit failures detected.

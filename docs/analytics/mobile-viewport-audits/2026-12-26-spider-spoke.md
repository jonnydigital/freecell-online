# Mobile Viewport Audit

Base: `https://playspidersolitaireonline.com`
Pulled: `2026-12-26T14:06:24.000Z`

## Summary

- Rows: 5 (5 passed, 0 need review)
- Scope: 1 routes x 5 viewports
- Max horizontal overflow: 0px
- Max cramped tap targets: 0
- Max blocked controls: 0
- Runtime exceptions: 0
- Console/log errors: 0
- Dead-space candidates: 3
- Rows with visible next-action panel: 3
- Expected next-action rows: 3 (3 passed, 0 need review)
- Expected next-action matches: 6/6 (100% coverage)
- Rows missing expected next-action controls: 0
- Rows with disabled expected next-action controls: 0

## Details

| Route | Viewport | Cards | Face | Card W | H overflow | Clipped | Blocked controls | Tap targets | JS errors | Stability | Top controls | Bottom controls | Next action | Unused vertical | Dead space | Screenshot |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|---|
| spider | 375x812 | 63 | 10 | 32.09-32.09 | 0 | 0 | 0 | 0/14 | 0/0 | 0/0px | yes | yes | stock: Deal next row from stock, 5 deals remaining, tips: Open Tips | 48.8% | review | `docs/analytics/mobile-viewport-audits/2026-12-26-spider-spoke-screenshots/spider-375x812.png` |
| spider | 390x844 | 63 | 10 | 33.59-33.59 | 0 | 0 | 0 | 0/14 | 0/0 | 0/0px | yes | yes | stock: Deal next row from stock, 5 deals remaining, tips: Open Tips | 49.8% | review | `docs/analytics/mobile-viewport-audits/2026-12-26-spider-spoke-screenshots/spider-390x844.png` |
| spider | 414x896 | 63 | 10 | 36-36 | 0 | 0 | 0 | 0/14 | 0/0 | 0/0px | yes | yes | stock: Deal next row from stock, 5 deals remaining, tips: Open Tips | 51.3% | review | `docs/analytics/mobile-viewport-audits/2026-12-26-spider-spoke-screenshots/spider-414x896.png` |
| spider | 768x1024 | 63 | 10 | 61.28-61.28 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 52% | n/a | `docs/analytics/mobile-viewport-audits/2026-12-26-spider-spoke-screenshots/spider-768x1024.png` |
| spider | 1440x3110 | 63 | 10 | 104.22-104.22 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 80.5% | n/a | `docs/analytics/mobile-viewport-audits/2026-12-26-spider-spoke-screenshots/spider-1440x3110.png` |

## Portrait Dead-Space Candidates

Phone-width rows with 45%+ unused vertical space below the first board sample are candidates for below-board next actions, contextual hints, or compact secondary content. This is a planning signal, not a hard failure.
- spider 375x812: 48.8% unused vertical space (review)
- spider 390x844: 49.8% unused vertical space (review)
- spider 414x896: 51.3% unused vertical space (review)

## Expected Next-Action Health

- spider 375x812: matched stock action (stock), tips (tips); missing none; disabled none
- spider 390x844: matched stock action (stock), tips (tips); missing none; disabled none
- spider 414x896: matched stock action (stock), tips (tips); missing none; disabled none

No hard audit failures detected.

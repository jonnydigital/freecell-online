# Mobile Viewport Audit

Base: `https://playfreecellonline.com`
Pulled: `2026-12-23T14:46:24.420Z`

## Summary

- Rows: 20 (20 passed, 0 need review)
- Scope: 4 routes x 5 viewports
- Max horizontal overflow: 0px
- Max cramped tap targets: 1
- Max blocked controls: 0
- Runtime exceptions: 0
- Console/log errors: 0
- Dead-space candidates: 6
- Rows with visible next-action panel: 12
- Expected next-action rows: 12 (12 passed, 0 need review)
- Expected next-action matches: 21/21 (100% coverage)
- Rows missing expected next-action controls: 0
- Rows with disabled expected next-action controls: 0

## Details

| Route | Viewport | Cards | Face | Card W | H overflow | Clipped | Blocked controls | Tap targets | JS errors | Stability | Top controls | Bottom controls | Next action | Unused vertical | Dead space | Screenshot |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|---|
| freecell | 375x812 | 52 | 52 | 39.25-39.25 | 0 | 0 | 0 | 0/4 | 0/0 | 0/0px | yes | yes | strategy: Open Strategy | 46.4% | review | `/tmp/qa-shots-fc2/freecell-375x812.png` |
| freecell | 390x844 | 52 | 52 | 41.13-41.13 | 0 | 0 | 0 | 0/4 | 0/0 | 0/0px | yes | yes | strategy: Open Strategy | 46.9% | review | `/tmp/qa-shots-fc2/freecell-390x844.png` |
| freecell | 414x896 | 52 | 52 | 44.13-44.13 | 0 | 0 | 0 | 0/4 | 0/0 | 0/0px | yes | yes | strategy: Open Strategy | 48.1% | review | `/tmp/qa-shots-fc2/freecell-414x896.png` |
| freecell | 768x1024 | 52 | 52 | 74.41-74.41 | 0 | 0 | 0 | 0/2 | 0/0 | 0/0px | yes | no | none | 45% | n/a | `/tmp/qa-shots-fc2/freecell-768x1024.png` |
| freecell | 1440x3110 | 52 | 52 | 113.95-113.95 | 0 | 0 | 0 | 1/4 | 0/0 | 0/0px | yes | no | none | 75.4% | n/a | `/tmp/qa-shots-fc2/freecell-1440x3110.png` |
| klondike | 375x812 | 29 | 7 | 39.25-39.25 | 0 | 0 | 0 | 0/11 | 0/0 | 0/0px | yes | yes | stock: Draw from stock, 24 cards remaining, strategy: Open Strategy | 42.8% | ok | `/tmp/qa-shots-fc2/klondike-375x812.png` |
| klondike | 390x844 | 29 | 7 | 41.13-41.13 | 0 | 0 | 0 | 0/11 | 0/0 | 0/0px | yes | yes | stock: Draw from stock, 24 cards remaining, strategy: Open Strategy | 43.8% | ok | `/tmp/qa-shots-fc2/klondike-390x844.png` |
| klondike | 414x896 | 29 | 7 | 44.13-44.13 | 0 | 0 | 0 | 0/3 | 0/0 | 0/0px | yes | yes | stock: Draw from stock, 24 cards remaining, strategy: Open Strategy | 45.2% | review | `/tmp/qa-shots-fc2/klondike-414x896.png` |
| klondike | 768x1024 | 29 | 7 | 74.41-74.41 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 51.1% | n/a | `/tmp/qa-shots-fc2/klondike-768x1024.png` |
| klondike | 1440x3110 | 29 | 7 | 113.95-113.95 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 77.9% | n/a | `/tmp/qa-shots-fc2/klondike-1440x3110.png` |
| forty-thieves | 375x812 | 41 | 40 | 32.09-32.09 | 0 | 0 | 0 | 0/11 | 0/0 | 0/0px | yes | no | hint: Show a hint for this game, undo: Undo unavailable (disabled), rules: Open Rules | 42.4% | ok | `/tmp/qa-shots-fc2/forty-thieves-375x812.png` |
| forty-thieves | 390x844 | 41 | 40 | 33.59-33.59 | 0 | 0 | 0 | 0/11 | 0/0 | 0/0px | yes | no | hint: Show a hint for this game, undo: Undo unavailable (disabled), rules: Open Rules | 49.5% | review | `/tmp/qa-shots-fc2/forty-thieves-390x844.png` |
| forty-thieves | 414x896 | 41 | 40 | 36-36 | 0 | 0 | 0 | 0/11 | 0/0 | 0/0px | yes | no | hint: Show a hint for this game, undo: Undo unavailable (disabled), rules: Open Rules | 51.2% | review | `/tmp/qa-shots-fc2/forty-thieves-414x896.png` |
| forty-thieves | 768x1024 | 41 | 40 | 62.06-62.06 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 61.5% | n/a | `/tmp/qa-shots-fc2/forty-thieves-768x1024.png` |
| forty-thieves | 1440x3110 | 41 | 40 | 100-100 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 83.1% | n/a | `/tmp/qa-shots-fc2/forty-thieves-1440x3110.png` |
| yukon | 375x812 | 52 | 31 | 39.25-39.25 | 0 | 0 | 0 | 0/32 | 0/0 | 0/0px | yes | no | hint: Show a hint for this game, undo: Undo unavailable (disabled), rules: Open Rules | 33.8% | ok | `/tmp/qa-shots-fc2/yukon-375x812.png` |
| yukon | 390x844 | 52 | 31 | 41.13-41.13 | 0 | 0 | 0 | 0/32 | 0/0 | 0/0px | yes | no | hint: Show a hint for this game, undo: Undo unavailable (disabled), rules: Open Rules | 34.9% | ok | `/tmp/qa-shots-fc2/yukon-390x844.png` |
| yukon | 414x896 | 52 | 31 | 44.13-44.13 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | hint: Show a hint for this game, undo: Undo unavailable (disabled), rules: Open Rules | 36.4% | ok | `/tmp/qa-shots-fc2/yukon-414x896.png` |
| yukon | 768x1024 | 52 | 31 | 74.41-74.41 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 41.7% | n/a | `/tmp/qa-shots-fc2/yukon-768x1024.png` |
| yukon | 1440x3110 | 52 | 31 | 113.95-113.95 | 0 | 0 | 0 | 0/1 | 0/0 | 0/0px | yes | no | none | 73.5% | n/a | `/tmp/qa-shots-fc2/yukon-1440x3110.png` |

## Portrait Dead-Space Candidates

Phone-width rows with 45%+ unused vertical space below the first board sample are candidates for below-board next actions, contextual hints, or compact secondary content. This is a planning signal, not a hard failure.
- freecell 375x812: 46.4% unused vertical space (review)
- freecell 390x844: 46.9% unused vertical space (review)
- freecell 414x896: 48.1% unused vertical space (review)
- klondike 414x896: 45.2% unused vertical space (review)
- forty-thieves 390x844: 49.5% unused vertical space (review)
- forty-thieves 414x896: 51.2% unused vertical space (review)

## Expected Next-Action Health

- freecell 375x812: matched strategy (strategy); missing none; disabled none
- freecell 390x844: matched strategy (strategy); missing none; disabled none
- freecell 414x896: matched strategy (strategy); missing none; disabled none
- klondike 375x812: matched stock action (stock), strategy (strategy); missing none; disabled none
- klondike 390x844: matched stock action (stock), strategy (strategy); missing none; disabled none
- klondike 414x896: matched stock action (stock), strategy (strategy); missing none; disabled none
- forty-thieves 375x812: matched hint (hint), rules (rules); missing none; disabled none
- forty-thieves 390x844: matched hint (hint), rules (rules); missing none; disabled none
- forty-thieves 414x896: matched hint (hint), rules (rules); missing none; disabled none
- yukon 375x812: matched hint (hint), rules (rules); missing none; disabled none
- yukon 390x844: matched hint (hint), rules (rules); missing none; disabled none
- yukon 414x896: matched hint (hint), rules (rules); missing none; disabled none

No hard audit failures detected.

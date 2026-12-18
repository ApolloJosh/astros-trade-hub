# Model tuning report — 2026-12-18

- Trades analyzed: 94 of 94 (fully valued)
- Median balance: 1.98 (1.0 = model matches market)
- Star-side median: 1.9778096800656275 · Prospect-package median: 1.393339395600289
- Hot Stove: 0.2/10 (Cold) — 1 trades, 3.2 value pts in last 14d

## Suggestions
- Market trades landing 98% lopsided by our values — consider LOWERING sv.tv.prospectAnchors or RAISING sv.tv.wSur (buyers' MLB pieces may be undervalued).
- Prospect-heavy packages exchange at 1.393339395600289x — adjust sv.tv.prospectAnchors DOWN.

Knobs live in config.json under sv.tv (mirror any change in Code.gs).

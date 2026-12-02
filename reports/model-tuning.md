# Model tuning report — 2026-12-02

- Trades analyzed: 93 of 93 (fully valued)
- Median balance: 1.98 (1.0 = model matches market)
- Star-side median: 1.9782608695652175 · Prospect-package median: 1.393339395600289
- Hot Stove: 5.3/10 (Simmering) — 13 trades, 51.1 value pts in last 14d

## Suggestions
- Market trades landing 98% lopsided by our values — consider LOWERING sv.tv.prospectAnchors or RAISING sv.tv.wSur (buyers' MLB pieces may be undervalued).
- Prospect-heavy packages exchange at 1.393339395600289x — adjust sv.tv.prospectAnchors DOWN.

Knobs live in config.json under sv.tv (mirror any change in Code.gs).

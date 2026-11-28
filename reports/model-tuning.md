# Model tuning report — 2026-11-28

- Trades analyzed: 86 of 86 (fully valued)
- Median balance: 1.975 (1.0 = model matches market)
- Star-side median: 1.9748447204968946 · Prospect-package median: 1.3820224719101124
- Hot Stove: 1.7/10 (Cold) — 12 trades, 92.8 value pts in last 14d

## Suggestions
- Market trades landing 98% lopsided by our values — consider LOWERING sv.tv.prospectAnchors or RAISING sv.tv.wSur (buyers' MLB pieces may be undervalued).
- Prospect-heavy packages exchange at 1.3820224719101124x — adjust sv.tv.prospectAnchors DOWN.

Knobs live in config.json under sv.tv (mirror any change in Code.gs).

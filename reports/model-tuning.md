# Model tuning report — 2027-01-02

- Trades analyzed: 94 of 94 (fully valued)
- Median balance: 2.01 (1.0 = model matches market)
- Star-side median: 2.0070278691362295 · Prospect-package median: 1.4857723577235773
- Hot Stove: 0/10 (Cold) — 0 trades, 0 value pts in last 14d

## Suggestions
- Market trades landing 101% lopsided by our values — consider LOWERING sv.tv.prospectAnchors or RAISING sv.tv.wSur (buyers' MLB pieces may be undervalued).
- Prospect-heavy packages exchange at 1.4857723577235773x — adjust sv.tv.prospectAnchors DOWN.

Knobs live in config.json under sv.tv (mirror any change in Code.gs).

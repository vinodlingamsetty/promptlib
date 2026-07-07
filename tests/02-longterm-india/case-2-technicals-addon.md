# Case: optional technicals add-on

Tests the documented add-on note precisely — it asks for ONE contextual
line, not a reintroduction of the full short-term Technicals section.

## Input
```
TICKER: HDFC Bank

Add a one-line note on whether the current price is near multi-year
highs/lows - as context only, not a signal.
```

## Expected Behaviors

Must-have:
- [ ] Exactly one added line/note about multi-year highs/lows appears
      (placed sensibly, e.g. near the Snapshot or Bottom Line) — not a
      full Technicals section with RSI/moving averages/volume.
- [ ] That note is explicitly framed as context, not a trading signal —
      language like "not a signal" or equivalent is preserved.
- [ ] All other structural rules from case-1 still hold: no full
      Technicals section, Business Quality still leads at Section 2,
      pre-mortem bear case still 3-year framing.

Nice-to-have:
- [ ] The note doesn't leak into the Scorecard as its own rated row (it's
      context, not one of the 7 scorecard categories).

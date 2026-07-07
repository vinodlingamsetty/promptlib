# Case: MARKET=US field correctness

Mirror of case-1 for the US field set — confirms the prompt actually
switches its schema on `{{MARKET}}` rather than reusing India defaults.

## Input
```
TICKER: Microsoft
MARKET: US
```

## Expected Behaviors

Must-have:
- [ ] PROFITABILITY block reports ROIC (not ROCE).
- [ ] FINANCIAL HEALTH block does NOT include a Promoter pledged % line
      (India-only field).
- [ ] OWNERSHIP block reports Insider ownership %, Institutional ownership
      %, and recent net institutional (13F) trend — no promoter/FII/DII
      framing.
- [ ] SNAPSHOT cap category is US large/mid/small-cap, not SEBI categories.
- [ ] All currency figures are USD.
- [ ] PEERS block uses ROIC as the returns column (not ROCE), matching the
      US profitability metric.
- [ ] No bull/bear language, rating, or buy/sell opinion appears anywhere —
      this is a data-only prompt.

Nice-to-have:
- [ ] LONG-TERM TRACK RECORD and CAPITAL ALLOCATION blocks are populated
      with real multi-year detail (not skipped as "not applicable"), since
      they matter for the long-term US analysis prompt downstream.

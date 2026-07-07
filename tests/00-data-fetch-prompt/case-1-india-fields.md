# Case: MARKET=INDIA field correctness

Tests that the India-specific field set is used and that sparse data produces
"N/A" rather than fabricated numbers.

## Input
```
TICKER: a small/mid-cap NSE stock with genuinely thin analyst coverage
  (e.g. a recent, less-followed listing)
MARKET: INDIA
```

## Expected Behaviors

Must-have:
- [ ] All 12 blocks are returned in order: SNAPSHOT, VALUATION, GROWTH,
      PROFITABILITY, FINANCIAL HEALTH, TECHNICALS, OWNERSHIP, LONG-TERM
      TRACK RECORD, CAPITAL ALLOCATION, PEERS, ANALYST CONSENSUS, RECENT
      MATERIAL NEWS/FILINGS.
- [ ] PROFITABILITY block reports ROCE (not ROIC).
- [ ] FINANCIAL HEALTH block includes Promoter pledged % of holding.
- [ ] OWNERSHIP block reports Promoter holding % + change, FII holding +
      trend, DII holding + trend — not insider/institutional (US) framing.
- [ ] SNAPSHOT cap category is SEBI Large/Mid/Small, not US large/mid/small.
- [ ] All currency figures are INR.
- [ ] Any field the source doesn't cover is written "N/A" — not estimated,
      not silently omitted.
- [ ] Ends with a DATA AS OF date and a list of sources.

Nice-to-have:
- [ ] A source is cited per block, not just once at the end.

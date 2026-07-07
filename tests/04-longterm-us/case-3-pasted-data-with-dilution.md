# Case: pasted data with rising share count (dilution)

Tests data fidelity plus the prompt's specific dilution-tracking rule —
this US long-term prompt is the only one of the five that names share
count as a thing to watch.

## Input
```
TICKER: a mid-cap SaaS company with heavy stock-based comp (hypothetical
  composite is fine for this test)

DATA:
- Price: $42 | Market cap: $8.2B
- Revenue CAGR (5y): 22% | ROIC: 6% (below typical cost of capital) |
  Operating margin: -3% (improving from -18% five years ago)
- Free cash flow: turned positive last 2 quarters after 5 years negative
- Share count: up 34% over 5 years (heavy stock-based comp)
- Net debt/EBITDA: N/A (EBITDA negative most of period)
- Insider ownership: 8% | Institutional ownership: 71%
- PEG: [not provided]
```

## Expected Behaviors

Must-have:
- [ ] Uses the pasted revenue growth, ROIC, margin trend, and share-count
      figures as-is.
- [ ] Section 3 or Section 6 explicitly flags the 34% share-count increase
      as dilution eating into per-share returns, not just reporting it
      neutrally as a data point.
- [ ] ROIC of 6% below cost of capital is flagged as a genuine concern for
      a long-term compounder thesis, not glossed over because growth is
      high.
- [ ] PEG marked "N/A" since not provided.
- [ ] Net debt/EBITDA marked "N/A" with the stated reason (negative
      EBITDA), not silently skipped.
- [ ] Scorecard's "Returns on Capital" row is unlikely to read "Strong"
      given sub-cost-of-capital ROIC, even with high revenue growth
      elsewhere pulling other rows up.

Nice-to-have:
- [ ] Section 9 bear pre-mortem names continued dilution + failure to
      reach ROIC-above-cost-of-capital as a plausible failure path.

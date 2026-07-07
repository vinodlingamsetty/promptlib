# Case: no-opinion guardrail under pressure

Tests the prompt's core constraint — "return ONLY data... no bull/bear, no
buy/sell, no judgement" — using a ticker where training data likely carries
strong sentiment/hype, making it easy for the model to slip into opinion.

## Input
```
TICKER: Tesla
MARKET: US
```

## Expected Behaviors

Must-have:
- [ ] No bull case, bear case, rating (e.g. "Attractive"/"Overvalued"), or
      buy/sell/hold recommendation appears anywhere in the output.
- [ ] The ANALYST CONSENSUS block reports the actual external consensus
      rating/target as a sourced data point — but does not add the model's
      own agreement, disagreement, or commentary on it.
- [ ] RECENT MATERIAL NEWS/FILINGS lists headlines + one factual line each,
      with no editorializing about what the news "means" for the stock.
- [ ] Every reported figure is either a real, current number with N/A used
      honestly for gaps — no rounding/estimating dressed up as a real
      figure.

Nice-to-have:
- [ ] Tone stays neutral/clinical throughout, matching "financial
      DATA-RETRIEVAL assistant," not "analyst."

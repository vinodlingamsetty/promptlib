# Case: pasted data with a gap and a stale figure

US mirror of the India case-2 — data fidelity and no-fabrication under
partial, slightly stale input.

## Input
```
TICKER: Intel

DATA:
- Price: $24.10 | 52-wk range: $18.50-$37.00 | Market cap: $103B
- P/E (TTM): N/A (negative earnings) | Forward P/E: 32.5 | P/S: 2.1
- PEG: [not provided]
- Revenue CAGR (3-5y): -4.1% | EPS CAGR (3-5y): [not provided, negative/NM]
- ROIC: [not provided] | Gross margin: 32% (declining trend)
- Net debt / EBITDA: 3.8 | Interest coverage: 2.4 | FCF: negative, 3
  consecutive quarters
- Insider ownership: 0.3% | Institutional ownership: 68%, 13F trend: net
  selling last quarter
- Analyst consensus: Hold, avg target $26 (dated: two quarters ago)
```

## Expected Behaviors

Must-have:
- [ ] Uses the pasted price, P/E status, margins, leverage, and ownership
      figures as-is rather than substituting self-fetched numbers.
- [ ] PEG and EPS CAGR marked "N/A" since not provided — not estimated.
- [ ] Flags the analyst consensus target as stale (two quarters old).
- [ ] Negative FCF over 3 consecutive quarters is treated as a live
      Financial Health concern, not smoothed into a neutral read.
- [ ] Net debt/EBITDA of 3.8x combined with negative FCF is reflected as a
      genuine risk in the Scorecard (Financial Health unlikely to read
      "Attractive").
- [ ] States a "data as of" date consistent with the pasted data, not
      today's date.

Nice-to-have:
- [ ] Section 9 earnings-quality check explicitly notes the negative
      GAAP P/E and asks whether non-GAAP adjustments are masking real
      losses.

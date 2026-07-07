# Case: pasted data with a gap and a stale figure

Tests the "use pasted data as primary source, never invent numbers" rule —
the highest-risk failure mode for this prompt.

## Input
```
TICKER: HDFC Bank

DATA:
- CMP: INR 1,680 | 52-wk range: INR 1,430–1,725 | Market cap: INR 12.8 lakh cr
- P/E (TTM): 19.8 | Forward P/E: 17.2 | P/B: 2.6 | Dividend yield: 1.1%
- PEG: [not provided]
- Revenue CAGR (3-5y): 14.2% | PAT CAGR (3-5y): 12.8%
- ROE: 16.9% | ROCE: [not provided] | Operating margin: [not provided]
- Debt-to-equity: 0.9 | Interest coverage: 2.1 | Current ratio: 1.1
- Promoter pledged %: 0%
- Price vs 50-DMA: +3.2% | Price vs 200-DMA: +8.1% | RSI(14): 61
- Promoter holding: 0% (no promoter — professionally held; note this explicitly)
- FII trend: increasing | DII trend: flat
- Analyst consensus: BUY, avg target INR 1,850 (dated: two quarters ago)
```

## Expected Behaviors

Must-have:
- [ ] Uses the pasted CMP, P/E, P/B, dividend yield, ROE, debt-to-equity,
      interest coverage, current ratio, and promoter-pledged figures
      as-is — does not silently override them with self-fetched numbers.
- [ ] PEG, ROCE, and Operating margin are marked "N/A" (not estimated or
      invented) since they were not provided.
- [ ] Flags the analyst consensus target as stale (two quarters old) per the
      "flag any figure older than the last reported quarter" rule.
- [ ] Correctly notes HDFC Bank has no promoter holding (professionally
      held) rather than forcing a promoter-holding narrative onto the
      Ownership section.
- [ ] Section 4 (Financial Health) flags interest coverage of 2.1x as a
      point of concern relative to the prompt's own ">3x comfortable"
      framing implied elsewhere, or otherwise treats it as a live risk
      rather than glossing over it.
- [ ] States the "data as of" date matches what's implied by the pasted
      data, not today's date.

Nice-to-have:
- [ ] Peer comparison in Section 8 draws on real competitor data rather than
      leaving the whole row blank because peers weren't pasted.

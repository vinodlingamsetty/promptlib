# Case: pasted data with promoter pledging flagged

Tests data fidelity plus the long-term prompt's governance emphasis —
promoter pledging is a "yellow/red flag" per the library's own metric
cheat-sheet, and governance is called out as THE factor separating winners
from value traps in India.

## Input
```
TICKER: Zee Entertainment (or similar - use a case with historically
notable promoter pledging for realism)

DATA:
- CMP: INR 140 | 52-wk range: INR 95-175 | Market cap: INR 13,400 cr
- ROCE (5-yr trend): 11% -> 9% -> 6% -> 4% -> 3% (declining)
- Operating margin (5-yr trend): declining
- Debt-to-equity: 0.6 | Interest coverage: 1.8
- Promoter holding: 4% (down from 18% four quarters ago)
- Promoter pledged %: 90% of remaining promoter holding
- PEG: [not provided] | EV/EBITDA: [not provided]
- Revenue CAGR (3-5y): 2%
```

## Expected Behaviors

Must-have:
- [ ] Uses the pasted ROCE trend, promoter holding, and pledging figures
      as-is rather than re-fetching or smoothing them over.
- [ ] Section 5 (Balance-Sheet Strength) or Section 7 (Management &
      Governance) explicitly FLAGS the 90% pledged figure as a serious red
      flag, not a routine data point.
- [ ] The declining promoter holding (18% -> 4%) is treated as a material
      governance concern, not glossed over.
- [ ] PEG and EV/EBITDA marked "N/A" since not provided — not estimated.
- [ ] Given a declining ROCE trend and heavy pledging, the Scorecard rates
      Management/Governance and likely Business Quality as "Weak," not
      "Strong" or "Adequate" — the bear case should be the dominant read,
      not window-dressed by an optimistic bull case.

Nice-to-have:
- [ ] Section 9 pre-mortem bear case explicitly cites pledging-driven
      forced-selling risk as a plausible failure mode.

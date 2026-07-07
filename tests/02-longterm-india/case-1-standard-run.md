# Case: standard run, no pasted data

Tests that the long-term structure is genuinely different from the
short-term prompt, not a relabeled copy — technicals dropped, Business
Quality promoted to the lead section, consistency-over-years framing.

## Input
```
TICKER: Asian Paints
```
(No data pasted — let the model search, including 5-10yr history.)

## Expected Behaviors

Must-have:
- [ ] Produces sections 0 through 11 (12 sections total) — no Technicals
      section, since it's deliberately omitted for long-term holds.
- [ ] Section 2 is "Business Quality & Moat" — the core section leads,
      unlike the short-term prompt where business quality is buried near
      the end.
- [ ] Section 1 Scorecard uses Strong/Adequate/Weak ratings (not
      Attractive/Neutral/Concerning) across the 7 rows: Business Quality &
      Moat, Long-Term Track Record, Profitability/Returns, Balance-Sheet
      Strength, Reinvestment Runway, Management/Governance, Valuation.
- [ ] Section 3 (Track Record) explicitly judges 5-10 year consistency,
      not a single latest data point.
- [ ] Section 9 BEAR case is a pre-mortem framed "3 years later... this
      position is meaningfully underwater," not the short-term prompt's
      "12 months later, down 30%" framing.
- [ ] Section 10 includes the "paying for perfection" entry-valuation flag.
- [ ] No short-term capital-gains tax note appears anywhere (that's a
      short-term-prompt-only rule) — confirms no cross-contamination
      between the two prompts.
- [ ] All figures in INR; ROCE is the lead profitability metric.

Nice-to-have:
- [ ] Section 8 Peer Comparison frames a stronger peer as a "worth a
      separate look" research lead, never a switch recommendation.

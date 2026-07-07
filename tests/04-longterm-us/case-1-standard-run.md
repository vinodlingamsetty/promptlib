# Case: standard run, no pasted data

US mirror of the India long-term case-1 — confirms technicals are dropped,
Business Quality leads, and the ROIC/FCF/dilution framing specific to this
prompt is actually used (not the short-term US prompt's structure).

## Input
```
TICKER: Costco
```
(No data pasted — let the model search, including 5-10yr history.)

## Expected Behaviors

Must-have:
- [ ] Produces sections 0 through 11 (12 sections total) — no Technicals
      section.
- [ ] Section 2 is "Business Quality & Moat" and leads the analysis.
- [ ] Section 1 Scorecard uses Strong/Adequate/Weak across these 7 rows:
      Business Quality & Moat, Long-Term Track Record, Returns on Capital,
      Cash Generation, Reinvestment Runway, Management/Capital Allocation,
      Valuation.
- [ ] Section 3 (Track Record) tracks Share count over 5-10 years and
      flags rising share count as dilution, not just revenue/EPS.
- [ ] Section 4 leads with ROIC (above cost of capital, consistently) as
      the primary compounding signal.
- [ ] Section 9 BEAR case is a "3 years later, meaningfully underwater"
      pre-mortem, not the short-term "12 months, down 30%" framing.
- [ ] Section 10 explicitly flags if today's valuation bakes in "many
      years of flawless, best-case execution" (the "paying for
      perfection" risk called out for hyped US large-cap tech).
- [ ] No short-term tax note appears anywhere.
- [ ] All figures in USD.

Nice-to-have:
- [ ] Section 7 evaluates stock-based-comp dilution as part of governance,
      not just insider ownership percentages.

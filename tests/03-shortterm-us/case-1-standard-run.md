# Case: standard run, no pasted data

US mirror of the India short-term case-1 — confirms US localization is
genuine (ROIC-led, insider/institutional ownership, S&P 500 comparison,
ordinary-income tax framing) rather than a find-and-replace of currency.

## Input
```
TICKER: AMD
```
(No data pasted — let the model search.)

## Expected Behaviors

Must-have:
- [ ] States a "data as of" date at the top.
- [ ] Produces all 13 sections (0 through 12) using the exact headers.
- [ ] Section 4 (Profitability & Returns) leads with ROIC, not ROE.
- [ ] Section 5 (Financial Health) includes Net debt / EBITDA (a US-prompt
      field not present in the India version).
- [ ] Section 7 (Ownership) reports insider ownership + recent insider
      buying/selling and institutional (13F) trend — not promoter/FII/DII.
- [ ] Section 2 (Valuation) compares against sector median and, where
      useful, the S&P 500 — and notes that US large-cap tech trades
      structurally richer, so "expensive" is judged against US norms.
- [ ] All figures in USD.
- [ ] Section 8 Peer Comparison puts AMD in the first row.
- [ ] Section 11 tax note says short-term gains are taxed as ordinary
      income (US framing) — not the India STCG/LTCG framing.
- [ ] No definitive buy/sell verdict; both bull and bear cases present;
      bear case is a 12-months-later, down-30% pre-mortem.
- [ ] Any unsourceable metric is "N/A" with a stated reason, never
      fabricated.

Nice-to-have:
- [ ] Section 9 flags the GAAP-vs-non-GAAP earnings gap if material, per
      the prompt's specific US earnings-quality instruction.

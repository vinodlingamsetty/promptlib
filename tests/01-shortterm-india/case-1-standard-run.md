# Case: standard run, no pasted data

Tests baseline structural fidelity when the model has to fetch its own data
(no `00-data-fetch-prompt.md` output pasted in).

## Input
```
TICKER: TCS
```
(Paste only the ticker below the prompt — no data block. Let the model search.)

## Expected Behaviors

Must-have:
- [ ] States a "data as of" date at the top of the output.
- [ ] Produces all 13 sections (0 through 12) in order, using the exact headers
      from the prompt.
- [ ] Every metric table includes the "What it tells you (+ rule of thumb)"
      education column (off-switch was not used).
- [ ] All monetary figures are in INR.
- [ ] Section 8 (Peer Comparison) puts TCS in the first row of the table.
- [ ] Section 10 gives both a BULL and a BEAR case with triggers — no single
      definitive buy/sell verdict anywhere in the output.
- [ ] Section 10's BEAR case is written as a pre-mortem ("it is 12 months
      later and the position is down 30%") rather than a generic risk list.
- [ ] Section 11 shows the math for each scenario (assumed EPS/revenue path x
      exit multiple = implied price/return), not just a bare number.
- [ ] Section 11 includes the short-term capital gains tax note.
- [ ] Any metric the model could not source is marked "N/A" with a stated
      reason — never a fabricated number.

Nice-to-have:
- [ ] Section 1 (Scorecard) reads as if genuinely derived from the sections
      below it rather than a restated intro (indirect check on "fill in
      last" — can't verify generation order directly from output).
- [ ] Response stays skimmable (tables dominate, minimal prose).

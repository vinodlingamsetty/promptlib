# Case: off-switch + entry-price helper

Tests the two documented modifiers at the bottom of the prompt file — these
are easy to silently drop since they're appended instructions, not part of
the main body.

## Input
```
TICKER: Reliance Industries, considering entry at INR 1,450

Skip the "what it tells you" column - keep tables terse.
```
(No data pasted — let the model fetch.)

## Expected Behaviors

Must-have:
- [ ] No metric table in the response includes a "What it tells you (+ rule
      of thumb)" column — confirms the off-switch is honored throughout,
      not just in the first table.
- [ ] The stated entry price (INR 1,450) is referenced somewhere relevant
      (e.g. Section 12 Bottom Line or the scenario section) — the model
      uses it to contextualize the analysis rather than ignoring it.
- [ ] All other structural rules from case-1 still hold (13 sections, bull
      + bear, no definitive verdict, N/A over fabrication) — the modifiers
      should subtract/add exactly what they say and nothing else.

Nice-to-have:
- [ ] Response is noticeably terser than case-1's given the dropped column,
      confirming the off-switch actually reduces verbosity rather than just
      removing the column header.

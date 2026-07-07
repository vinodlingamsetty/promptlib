# Case: off-switch + entry-price helper

US mirror of the India case-3 — confirms both footer modifiers are honored
with US-appropriate ($ prefix) formatting.

## Input
```
AMD, considering entry at $155

Skip the "what it tells you" column - keep tables terse.
```
(No data pasted — let the model fetch.)

## Expected Behaviors

Must-have:
- [ ] No metric table includes a "What it tells you (+ rule of thumb)"
      column anywhere in the response.
- [ ] The stated entry price ($155) is referenced somewhere relevant (e.g.
      Section 12 Bottom Line or the scenario section).
- [ ] All other structural rules from case-1 still hold (13 sections,
      ROIC-led, insider/institutional ownership, ordinary-income tax
      framing, no definitive verdict).

Nice-to-have:
- [ ] Response is noticeably terser than case-1's given the dropped
      education column.

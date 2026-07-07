# tests/ — golden test cases

This is the "why" doc for the test suite. Read this first on a cold start —
it explains the folder structure, the case format, and what each existing
case is actually checking, so you can both run the suite and extend it to
new prompts without re-deriving the logic.

See the root `CLAUDE.md` for the rules this suite implements (front matter
schema, editing/creation rules). This file is the practical companion: how
the `tests/` directory itself is organized and used.

---

## 1. Folder structure

```
tests/
  <prompt-name>/          # matches the prompt's front-matter `name` field
    case-1-<slug>.md
    case-2-<slug>.md
    case-3-<slug>.md       # a prompt needs >=2; 3 is the pattern used so far
```

`<prompt-name>` matches the `name:` field in the prompt's YAML front matter
(e.g. `prompts/stocks/01-shortterm-india.md` has `name: shortterm-india`,
but the test folder is named after the *file*, `01-shortterm-india`, to
keep it obvious which prompt file a folder tests — mirror whichever
convention you're extending when you add a new domain).

Each case is its own file, not one big file per prompt, so a single case
can be added, edited, or dropped without touching the others.

## 2. Case file format

Every case file has two sections:

```markdown
# Case: <short description>

<1-2 sentences: what failure mode or behavior this specific case is
designed to catch, and why it's worth its own case rather than folding
into another one.>

## Input
<the exact variables / pasted data / modifiers to feed the prompt>

## Expected Behaviors

Must-have:
- [ ] <a behavior the prompt's own RULES section explicitly requires>

Nice-to-have:
- [ ] <a behavior that's desirable but not a hard requirement>
```

**Must-have vs Nice-to-have** maps directly to CLAUDE.md's grading rule: *"A
prompt fails if any must-have behavior misses in 2 of 3 runs."* Only put
something in Must-have if it's traceable to an explicit instruction in the
prompt file — Nice-to-have is for things worth watching but not a pass/fail
gate.

## 3. How to run the suite

Per CLAUDE.md's Testing Prompts section: run each case's Input against the
target model, grade the output against its Expected Behaviors checklist,
report pass/fail per behavior. A prompt fails if any must-have misses in 2
of 3 runs. After grading, propose the smallest edit that fixes the failing
behavior (bump `version`, update `last_reviewed`, log it in that domain's
`CHANGELOG.md` — see `prompts/stocks/CHANGELOG.md` for the pattern).

## 4. Existing coverage: prompts/stocks/

Five prompts, three cases each. Cases were chosen to hit each prompt's
*specific* failure modes (data fabrication, cross-contamination between the
short-term/long-term or India/US variants, modifiers silently being
dropped) rather than generic smoke tests.

### `00-data-fetch-prompt/` (data-retrieval only, no analysis)
- **case-1-india-fields** — MARKET=INDIA field set is correct (ROCE,
  promoter pledging, FII/DII, SEBI cap categories) and sparse data produces
  honest `N/A` instead of fabrication.
- **case-2-us-fields** — MARKET=US field set is correct (ROIC, no
  promoter field, insider/institutional/13F ownership, US cap categories) —
  confirms the schema actually switches on `{{MARKET}}` rather than
  reusing India defaults.
- **case-3-no-opinion-guardrail** — uses a hyped/controversial ticker
  (Tesla) to pressure-test the "data only, no bull/bear/judgement" rule,
  since that's the constraint most likely to slip under a strong prior.

### `01-shortterm-india/`
- **case-1-standard-run** — full 13-section structural fidelity: data-as-of
  date, education column, no definitive verdict, pre-mortem bear case,
  scenario math shown, tax note present.
- **case-2-pasted-data-with-gaps** — the highest-risk failure mode: using
  pasted data as-is, `N/A` over fabrication, flagging stale figures,
  correctly handling a no-promoter ownership structure (HDFC Bank).
- **case-3-modifiers** — the two footer modifiers (off-switch,
  entry-price helper), which are easy to silently drop since they're
  appended instructions, not the main prompt body.

### `02-longterm-india/`
- **case-1-standard-run** — confirms the long-term structure is genuinely
  different from the short-term prompt: no Technicals section, Business
  Quality promoted to lead (Section 2), Strong/Adequate/Weak scorecard,
  3-year pre-mortem framing, no tax note (that's short-term-only —
  checks for cross-contamination between the two prompts).
- **case-2-technicals-addon** — the optional add-on line must stay exactly
  one contextual line, not reintroduce the short-term prompt's full
  Technicals section.
- **case-3-pasted-data-with-pledging** — data fidelity plus the
  governance emphasis: heavy promoter pledging must be flagged as a
  serious red flag, not a routine data point.

### `03-shortterm-us/`
- **case-1-standard-run** — US mirror of `01-shortterm-india` case-1:
  confirms localization is genuine (ROIC-led, insider/institutional
  ownership, S&P 500 comparison, ordinary-income tax framing) rather than
  a find-and-replace of currency symbols.
- **case-2-pasted-data-with-gaps** — data fidelity under partial, stale
  input (Intel, negative earnings/FCF) — checks financial-health red flags
  aren't smoothed over.
- **case-3-modifiers** — off-switch + entry-price helper with US ($)
  formatting.

### `04-longterm-us/`
- **case-1-standard-run** — US mirror of `02-longterm-india` case-1:
  Technicals dropped, Business Quality leads, ROIC/FCF/share-count
  (dilution) framing specific to this prompt, "paying for perfection" flag
  for hyped large-cap tech.
- **case-2-technicals-addon** — same precision check as the India
  long-term case-2.
- **case-3-pasted-data-with-dilution** — data fidelity plus this prompt's
  unique dilution-tracking rule: rising share count from stock-based comp
  must be flagged as eating into per-share returns, even alongside strong
  revenue growth.

## 5. Extending this to a new prompt or domain

1. Re-read the target prompt's RULES section and PRODUCE THIS EXACT
   STRUCTURE block line by line — every Must-have in a case should trace
   back to something stated there, not to your own assumptions about what
   a "good" prompt should do.
2. Write >=2 cases (3 has been the working default). Favor cases that each
   isolate one specific failure mode over cases that just vary the input
   ticker — a second "standard run" with a different company rarely earns
   its own file.
3. Common failure modes worth a dedicated case, based on the patterns
   above: data fidelity / no-fabrication when real data is pasted in with
   gaps or stale figures; cross-contamination between sibling prompts
   (e.g. a short-term-only rule leaking into a long-term prompt, or vice
   versa); footer modifiers or optional add-ons being dropped or
   over-applied; and any single rule the prompt calls out as especially
   important (e.g. this bundle's pledging/dilution/no-opinion flags).
4. Create `tests/<prompt-file-name>/` and add the case files following the
   format in Section 2.

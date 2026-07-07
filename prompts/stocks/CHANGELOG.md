# Changelog

## 2026-07-06 — v1.1 (all files)
- All 4 analysis prompts: scenario sections must now SHOW THE MATH (assumption path
  x exit multiple = implied outcome) and name the assumption doing the most work.
- All 4 analysis prompts: bear case rewritten as a forced pre-mortem ("it's later,
  the position failed — what happened?").
- All 4 analysis prompts: Section 1 scorecard is generated LAST, displayed first,
  to prevent verdict anchoring.
- Unified variable naming to {{TICKER}} everywhere (was {{STOCK_NAME_OR_TICKER}}
  in analysis prompts).
- Renumbered sections: 7.5/7.7 iteration scars removed; clean integer sequence.
- Fetch prompt: [ANALYST CONSENSUS] marked short-term-only; consensus row added to
  short-term Ownership & Market Context so the matched-pair rule holds.
- Added YAML front matter (name, version, tested_on, last_reviewed, variables,
  staleness_triggers) to all prompt files.
- README updated to reflect the above.

## (pre-2026-07-06) — v1.0
- Original bundle.

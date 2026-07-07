# Prompt Library

Personal library of reusable prompt templates. Prompts are the product here —
treat every .md file under prompts/ as production code, not documentation.

## Layout
- `prompts/<domain>/<name>.md` — one prompt per file, YAML front matter required
- `prompts/<domain>/CHANGELOG.md` — one line per prompt change, scoped to that domain
- `snippets/` — shared fragments referenced by prompts (feedback style, output formats)
- `snippets/CHANGELOG.md` — one line per snippet change; note which prompts consume it
- `tests/<prompt-name>/` — golden test cases: input + expected-behaviors checklist
- `tests/README.md` — case format, grading protocol, and a per-prompt breakdown
  of what each existing case covers; read this first on a cold start

## Front matter schema (required on every prompt)
```yaml
name, version, tested_on, last_reviewed, variables, staleness_triggers
```
Reject/fix any prompt file missing these fields.

## Rules for editing prompts
- Make minimal changes. Never rewrite a prompt wholesale unless explicitly asked.
- Preserve my voice and phrasing — edit for function, not style.
- Every functional edit: bump `version`, update `last_reviewed`, add a line to that
  prompt's domain `CHANGELOG.md` (`prompts/<domain>/CHANGELOG.md`).
- If a prompt hardcodes something that exists in `snippets/`, replace it with a
  snippet reference and flag the duplication.
- Variables use `{UPPER_SNAKE}` syntax. Never inline a value where a variable fits.
- When unsure between two approaches to a prompt edit, show both and let me choose.

## Rules for creating prompts
- Check `snippets/` first; compose from existing fragments before writing new text.
- Specify outcomes and constraints, not step-by-step procedures — assume a capable model.
- Add at least 2 golden test cases in `tests/<name>/` with an expected-behaviors checklist.
- Default structure: role, goal, variables, protocol, output format, escape hatches.

## Testing prompts
- To evaluate a prompt: run each case in `tests/<name>/` against the target model,
  grade output against the expected-behaviors checklist, report pass/fail per behavior.
- A prompt "fails" if any must-have behavior misses in 2 of 3 runs.
- After grading, propose the smallest edit that fixes the failing behavior.
- When a new model version is adopted: re-run tests for the 5 most-used prompts
  before updating their `tested_on` field.

## Never
- Never delete a prompt; deprecate by moving to `prompts/_archive/`.
- Never edit front matter `version` history retroactively.
- Never add generic advice ("be clear and specific") to prompt files — every line
  must change model behavior.

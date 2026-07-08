# Changelog

## 2026-07-07 — v1.2 tested
- Ran all 3 golden cases 3x each against claude-opus-4-8; every must-have
  passed 3/3 (clears the 2-of-3 bar). v1.1 analogy fix and v1.2 homework
  check-in both confirmed durable with no regressions. Set tested_on to
  claude-opus-4-8. Note: earlier single run was on claude-sonnet-5, but the
  confirming 2-of-3 runs were opus-4-8, so tested_on reflects opus.

## 2026-07-07 — v1.2
- ASSESS (step 1) now explicitly checks in on the logged HOMEWORK ASSIGNED
  item before the retrieval quiz, instead of relying on step 6's passive
  "next session opens by reviewing what I did" — that line was never
  actually wired to the moment a new session starts (step 1), so it was
  easy to skip. Same root cause as the v1.1 analogy fix: an instruction
  living in the wrong step with no trigger at the point it needs to fire.

## 2026-07-07 — v1.1
- Analogy instruction in step 3 (TEACH) made mandatory and per-explanation
  instead of a trailing, unscoped preference. First test run (case-1,
  session-1-standard) showed the old wording — a single sentence with no
  trigger or frequency — got silently deprioritized against the explicitly
  gated worked-example/Socratic rules next to it. Not a context problem
  (the background list is inline in the prompt every time); a structural
  one — the instruction needed the same kind of hard trigger the other
  TEACH rules have.

## 2026-07-07 — v1.0
- Initial version. Built from a user-authored tutor prompt, with three
  structural fixes applied before first commit:
  1. Explicit fallback for "not session 1, no log pasted" (previously
     undefined behavior — model had to guess).
  2. SESSION LOG output locked to a fixed field format/order for reliable
     round-tripping through `{PASTE_LOG}`.
  3. Explicit tie-break rule: diagnosed level overrides a possibly-wrong
     stated `{LEVEL}`.

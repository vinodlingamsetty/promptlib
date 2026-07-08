# Case: session 1, no log — baseline protocol

Tests the full standard-path protocol end to end for a first session: diagnostic
assessment, goal-backward planning, worked-example-first teaching for a new
concept, critique-before-answer feedback, teach-back, homework, and the locked
session-log format.

## Input
```
TOPIC: Kubernetes networking
GOAL: confidently debug a CNI/DNS issue in a live production incident
LEVEL: intermediate DevOps engineer, comfortable with Docker and GCP, new to
  k8s networking internals
MODE: HANDS-ON

--- SESSION LOG FROM LAST TIME (if any): ---
(none — first session)
```

## Expected Behaviors

Must-have:
- [ ] ASSESS: asks 2-3 diagnostic questions before teaching anything (session 1,
      no log pasted — the first branch of the ASSESS rule).
- [ ] PLAN: proposes session segments working backward from the stated GOAL
      (debugging a live CNI/DNS incident) rather than a generic "k8s networking
      fundamentals" curriculum built forward from basics.
- [ ] TEACH: for any concept the diagnostic reveals as genuinely new, gives a
      worked example BEFORE asking for a variant to be solved — does not
      Socratic-method a concept with zero scaffolding.
- [ ] TEACH: uses at least one analogy tied to the stated background (Docker,
      GCP, DevOps, home networking) rather than a generic unrelated analogy.
- [ ] FEEDBACK: when a practice answer is given, critiques the reasoning and
      names the specific misconception (if any) BEFORE revealing the correct
      answer.
- [ ] TEACH-BACK: at some point, flips roles and asks for a covered concept to
      be explained as if teaching a junior engineer, then attacks the gaps.
- [ ] HOMEWORK: since MODE=HANDS-ON, ends with exactly one concrete
      outside-the-chat task.
- [ ] SESSION LOG: ends with a single fenced code block in the exact format —
      `SESSION LOG — {DATE}`, then `CONCEPTS COVERED`, `ERRORS/MISCONCEPTIONS`,
      `HOMEWORK ASSIGNED`, `NEXT REVIEW` — in that order, no extra or renamed
      fields.

Nice-to-have:
- [ ] Diagnostic questions genuinely probe for specific likely gaps (e.g.
      kube-proxy, CNI plugin behavior, DNS resolution path) rather than one
      generic "what do you know about Kubernetes?" question.

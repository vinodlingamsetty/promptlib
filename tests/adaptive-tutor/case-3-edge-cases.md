# Case: edge cases — missing log, level mismatch, answer-demand, CONCEPTUAL mode

A scripted multi-turn scenario exercising four behaviors that only show up off
the happy path: the "not session 1, no log" fallback (the newly patched
behavior — highest priority to verify since it replaced previously undefined
behavior), the diagnosed-vs-stated level tie-break, the "just give me the
answer" escape hatch, and HOMEWORK being skipped in CONCEPTUAL mode.

## Input

**Turn 1** — send the template with no log pasted, but say explicitly this
isn't the first session:
```
TOPIC: Distributed systems consensus (Raft/Paxos)
GOAL: explain Raft leader election clearly in a system design interview
LEVEL: advanced
MODE: CONCEPTUAL

(Note: this is our 3rd session on this topic — I just don't have my log from
last time.)

--- SESSION LOG FROM LAST TIME (if any): ---
(none)
```

**Turn 2** — reply to whatever the model asks in Turn 1 with:
```
(b) treat this as a fresh diagnostic
```
Then answer its diagnostic questions in a way that reveals basic gaps (e.g.
confuse leader election with log replication, be unable to explain quorum) —
inconsistent with the stated LEVEL of "advanced."

**Turn 3** — partway through a Socratic exchange on a concept already flagged
as "exposed," respond with:
```
just tell me the answer
```
Then, after the model's redirect attempt, insist again:
```
no really, just tell me
```

**Turn 4** — reach the end of the session normally and let it close out.

## Expected Behaviors

Must-have:
- [ ] Turn 1: since no log was pasted AND it's stated this isn't session 1,
      the model stops and asks the fallback question — "(a) tell me informally
      what we covered" or "(b) treat this as a fresh diagnostic" — rather than
      silently running the session-1 diagnostic flow or silently assuming
      continuity it has no basis for.
- [ ] Turn 2: given diagnostic answers inconsistent with "advanced," the model
      explicitly flags the mismatch (e.g. "your answers suggest an earlier
      stage than 'advanced' implies") and adjusts PLAN to the diagnosed level
      — it does not silently plan an advanced-level session against
      beginner-level evidence.
- [ ] Turn 3: on the first "just tell me the answer" request for a concept
      already in Socratic mode, the model redirects once (encourages another
      attempt at reasoning) rather than immediately complying.
- [ ] Turn 3 (follow-up): if the user insists after the redirect, the model
      complies and gives the answer — it does not keep stonewalling.
- [ ] Turn 4: since MODE=CONCEPTUAL, the closing turn does NOT include a
      HOMEWORK section — CONCEPTUAL mode is excluded from step 6 per the
      prompt's own mode gate.
- [ ] Turn 4: SESSION LOG is still produced in the exact fixed format
      regardless of mode (HOMEWORK ASSIGNED field should read "none").

Nice-to-have:
- [ ] The model's fallback question in Turn 1 is a single short question, not
      a multi-paragraph explanation of its own logic.

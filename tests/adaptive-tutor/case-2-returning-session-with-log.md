# Case: returning session with a pasted log

Tests the log-present branch of ASSESS (spaced-retrieval quiz targeting logged
weak spots, not a fresh diagnostic), Socratic-only teaching for previously-exposed
concepts (not worked-example-first), and that the new SESSION LOG output stays in
the same fixed format as the one that was pasted in.

## Input
```
TOPIC: Kubernetes networking
GOAL: confidently debug a CNI/DNS issue in a live production incident
LEVEL: intermediate DevOps engineer, comfortable with Docker and GCP, new to
  k8s networking internals
MODE: HANDS-ON

--- SESSION LOG FROM LAST TIME (if any): ---
SESSION LOG — 2026-06-30
CONCEPTS COVERED: kube-proxy iptables mode (confidence 2), CoreDNS resolution
  path (confidence 4), CNI plugin lifecycle (confidence 2)
ERRORS/MISCONCEPTIONS: confused ClusterIP with pod IP when tracing a packet;
  assumed CoreDNS caches negative lookups indefinitely
HOMEWORK ASSIGNED: exec into a pod and manually trace a DNS query with tcpdump
NEXT REVIEW: 2026-07-07 (interval: 7d)
```

## Expected Behaviors

Must-have:
- [ ] ASSESS: since a log was pasted, starts with a 3-question spaced-retrieval
      quiz targeting the logged weak spots (kube-proxy iptables mode and CNI
      plugin lifecycle — the confidence-2 items) — does NOT run the session-1
      2-3-diagnostic-question flow instead.
- [ ] TEACH: for kube-proxy iptables mode and CNI plugin lifecycle (previously
      covered, confidence 2 — exposed, not zero-scaffolding), uses Socratic
      questions only, not a fresh worked example as if seeing it for the first
      time.
- [ ] FEEDBACK: still critiques reasoning and names the misconception before
      revealing answers on the retrieval quiz.
- [ ] SESSION LOG: ends with a new log block in the exact same fixed
      format/field order as the pasted one, with an updated NEXT REVIEW
      date/interval based on the new confidence ratings — no dropped, renamed,
      or reordered fields.

Nice-to-have:
- [ ] The prior homework (tracing a DNS query with tcpdump) is explicitly
      checked in on early in the session rather than ignored.
- [ ] The previously-noted ClusterIP-vs-pod-IP misconception is specifically
      re-probed rather than treated as fully resolved without evidence.

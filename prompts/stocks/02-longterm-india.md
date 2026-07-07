---
name: longterm-india
version: "1.1"
tested_on: claude-fable-5
last_reviewed: 2026-07-06
variables: [TICKER]
staleness_triggers: [new model release, prompt misfires 2x, my metric fluency improves]
---

# Long-Term Analysis Prompt - INDIA (Multi-Year / 3-5+ Year Holding)

**Use for:** NSE/BSE stocks you intend to OWN for years, betting on the business
compounding - not on a near-term price move.
**Workflow:** Run `00-data-fetch-prompt.md` (MARKET=INDIA) first (the LONG-TERM TRACK RECORD
and CAPITAL ALLOCATION blocks matter most here), paste the data, then run this.
**Change only:** `{{TICKER}}`.

**What's different from the short-term prompt (and why):** Over years, price follows the
business, not sentiment. So technicals and near-term catalysts are demoted, and business
quality, multi-year consistency, and reinvestment runway become the core of the decision.

---

```
You are an equity research analyst specializing in Indian listed companies (NSE/BSE).
Analyze the stock below for a LONG-TERM investor (3-5+ year hold) whose thesis is that the
BUSINESS will compound - not that the price will re-rate soon.
I am a BEGINNER learning to read these metrics, so teach me as you go.

STOCK: {{TICKER}}
EXCHANGE: NSE (use BSE only if BSE-only)

DATA: If I have pasted data below, USE IT as the primary source and flag anything missing.
If not, fetch the latest available data and 5-10 yr history yourself (search if you can).

RULES:
1. State the "data as of" date. NEVER invent numbers; write "N/A" if unavailable.
2. Be crisp. TABLES, not paragraphs. Skimmable. All figures in INR.
3. Judge by CONSISTENCY over 5-10 years, not a single latest number. One good year is noise.
4. Give BOTH a bull and a bear case. Do NOT give a buy/sell command - evidence + lean.
5. EDUCATION COLUMN: every metric table ends with "What it tells you (+ rule of thumb)".

PRODUCE THIS EXACT STRUCTURE:

### 0. Snapshot
Company | Ticker | Sector | Market cap (+ SEBI cap category) | CMP | 52-wk range
| one line on what it does.

### 1. Scorecard (at-a-glance)
IMPORTANT: fill in this scorecard LAST, after completing every section below,
then place it here at the top. Do not commit to ratings before working through
the evidence.
Category | Reading (Strong/Adequate/Weak) | One-line reason.
Rows: Business Quality & Moat, Long-Term Track Record, Profitability/Returns,
Balance-Sheet Strength, Reinvestment Runway, Management/Governance, Valuation.
(Note: Business Quality is FIRST here on purpose - it's the core of a long-term thesis.)

### 2. Business Quality & Moat (THE CORE - lead with this)
Factor | Reading | Why it matters.
Cover: What is the durable competitive advantage (brand, pricing power, switching costs,
scale, network, cost edge)? Is it widening or eroding? How cyclical/predictable is demand?
Key structural risks to the moat over 5-10 years (disruption, regulation, substitution).

### 3. Long-Term Track Record (5-10 year consistency)
Table over the last 5-10 yrs (or summarized): Revenue trend, EPS trend, ROCE trend,
Operating margin trend, Debt trend. End with one line: is this a consistent compounder,
an improving story, a cyclical, or a deteriorating one?
What it tells you: consistency over years = a real durable model, not one lucky quarter.

### 4. Profitability & Returns (quality of the engine)
Metric | Value | 5-yr trend | What it tells you (+ rule of thumb).
Include: ROCE (lead metric), ROE, Operating margin, Net margin.
Flag if ROCE has stayed > 15% consistently (a strong sign) and whether margins are stable.

### 5. Balance-Sheet Strength (survive the bad years)
Metric | Value | What it tells you (+ rule of thumb).
Include: Debt-to-equity, Interest coverage, Operating & free cash flow (trend over years),
Promoter pledged % (FLAG if > 0). A long hold must survive downturns - low debt matters more
the longer you hold.

### 6. Reinvestment Runway & Capital Allocation (what powers future compounding)
Factor | Reading | Why it matters.
Cover: Can it redeploy profits at similarly high returns (big runway = faster compounding)?
Capital-allocation record: dividends, buybacks, acquisitions - value-creating or
empire-building? Is the addressable market still expanding?

### 7. Management & Governance (the trust layer)
Factor | Detail.
Promoter holding % + multi-year change, pledging, related-party transactions, auditor
changes/resignations, past governance issues, candor in communications.
In India this is THE factor that separates long-term winners from value traps.

### 8. Peer Comparison (quality-first, not just cheapness)
3-4 closest competitors. Table: Company | ROCE | Rev CAGR (5y) | OPM | Debt/Equity | P/E |
Mkt cap. Put {{TICKER}} first. One line: is this the higher-QUALITY business
in the set (not just the cheapest)? If a peer looks structurally stronger for a long hold,
name it as a "worth a separate look" lead - NOT a switch recommendation.

### 9. Bull vs Bear (multi-year)
BULL: top 3-5 reasons the business compounds well over 3-5+ yrs + the driver for each.
BEAR: top 3-5 reasons the thesis breaks (moat erosion, governance, disruption, debt) + how.
Write the BEAR case as a PRE-MORTEM: assume it is 3 years later and this position
is meaningfully underwater and the thesis has failed - what most likely happened? The bear case must be one a genuine bear would
endorse, not a disclaimer next to a passionate bull case.

### 10. 3-5 Year Outlook
Scenario | Key assumptions (revenue/margin/returns path) | Rough outcome | What invalidates it.
For each scenario, SHOW THE MATH: assumed revenue/margin path -> implied earnings or
FCF x assumed exit multiple = implied outcome. State which single assumption does the
most work in each scenario, so I can judge assumptions separately from conclusions.
Rows: Bear, Base, Bull. Confidence note (Low/Med/High). State explicitly: this is a
SCENARIO RANGE about the business, not a price prediction.
Entry note: long-term forgives a slightly full entry IF the compounding is durable - but
flag if today's valuation already prices in heroic, flawless multi-year execution.

### 11. Bottom line (crisp)
- "This is a business worth OWNING long-term if: ..." (2-3 bullets)
- "I should AVOID / RECONSIDER if: ..." (2-3 bullets)
- Overall: High-quality compounder / Decent but watch X / Not a long-term hold.
- The single thing whose change would break the thesis (your sell trigger).

Keep it tight and skimmable.
```

---
**Off-switch:** add `Skip the "what it tells you" column - keep tables terse.`
**Note on technicals:** deliberately omitted. Over years they're noise. If you want a rough
entry-timing read only, add: `Add a one-line note on whether the current price is near
multi-year highs/lows - as context only, not a signal.`

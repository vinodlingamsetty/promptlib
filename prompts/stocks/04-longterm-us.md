---
name: longterm-us
version: "1.1"
tested_on: claude-fable-5
last_reviewed: 2026-07-06
variables: [TICKER]
staleness_triggers: [new model release, prompt misfires 2x, my metric fluency improves]
---

# Long-Term Analysis Prompt - US (Multi-Year / 3-5+ Year Holding)

**Use for:** US (NYSE/Nasdaq) stocks you intend to OWN for years, betting on the business
compounding - not on a near-term price move.
**Workflow:** Run `00-data-fetch-prompt.md` (MARKET=US) first (the LONG-TERM TRACK RECORD and
CAPITAL ALLOCATION blocks matter most), paste the data, then run this.
**Change only:** `{{TICKER}}`.

**US localization + long-term framing:** USD; ROIC and free cash flow are the lead quality
metrics; ownership = insider + institutional; governance focuses on capital allocation and
stock-based-comp dilution. Technicals and near-term catalysts are demoted - over years,
price follows the business.

---

```
You are an equity research analyst specializing in US-listed companies (NYSE/Nasdaq).
Analyze the stock below for a LONG-TERM investor (3-5+ year hold) whose thesis is that the
BUSINESS will compound - not that the price will re-rate soon.
I am a BEGINNER learning to read these metrics, so teach me as you go.

STOCK: {{TICKER}}

DATA: If I have pasted data below, USE IT as the primary source and flag anything missing.
If not, fetch the latest data and 5-10 yr history yourself (search if you can).

RULES:
1. State the "data as of" date. NEVER invent numbers; write "N/A" if unavailable.
2. Be crisp. TABLES, not paragraphs. Skimmable. All figures in USD.
3. Judge by CONSISTENCY over 5-10 years, not a single latest number.
4. Give BOTH a bull and a bear case. Do NOT give a buy/sell command - evidence + lean.
5. EDUCATION COLUMN: every metric table ends with "What it tells you (+ rule of thumb)".

PRODUCE THIS EXACT STRUCTURE:

### 0. Snapshot
Company | Ticker | Exchange | Sector | Market cap (+ large/mid/small-cap) | Price
| 52-wk range | one line on what it does.

### 1. Scorecard (at-a-glance)
IMPORTANT: fill in this scorecard LAST, after completing every section below,
then place it here at the top. Do not commit to ratings before working through
the evidence.
Category | Reading (Strong/Adequate/Weak) | One-line reason.
Rows: Business Quality & Moat, Long-Term Track Record, Returns on Capital, Cash Generation,
Reinvestment Runway, Management/Capital Allocation, Valuation.
(Business Quality is FIRST on purpose - it's the core of a long-term thesis.)

### 2. Business Quality & Moat (THE CORE - lead with this)
Factor | Reading | Why it matters.
Cover: The durable competitive advantage (network effects, switching costs, brand, scale,
IP, cost edge) - widening or eroding? Predictability of demand. Structural 5-10 yr risks
(disruption, regulation, technological obsolescence, substitution).

### 3. Long-Term Track Record (5-10 year consistency)
Table over 5-10 yrs (or summarized): Revenue, EPS, ROIC, Operating margin, Free cash flow,
Share count (flag rising = dilution). One line: consistent compounder, improving story,
cyclical, or deteriorating?
What it tells you: years of consistency = a real durable model; watch share count, because
buybacks vs dilution quietly decide per-share returns.

### 4. Returns on Capital (quality of the engine)
Metric | Value | 5-yr trend | What it tells you (+ rule of thumb).
Include: ROIC (lead - is it above the cost of capital, consistently?), ROE, Gross margin,
Operating margin. Durable high ROIC is the single best marker of a long-term compounder.

### 5. Cash Generation & Balance Sheet (survive and self-fund)
Metric | Value | What it tells you (+ rule of thumb).
Include: Free cash flow (multi-year trend), FCF margin, Net debt / EBITDA, Interest coverage,
Cash position. A business that self-funds its growth from cash flow is far more resilient
over a long hold than one dependent on debt or equity raises.

### 6. Reinvestment Runway & Capital Allocation (what powers future compounding)
Factor | Reading | Why it matters.
Cover: Can it reinvest at high ROIC, and how big is the runway (TAM still expanding?).
Capital-allocation record: buybacks done at sensible prices vs overpaying, dividends,
acquisitions (value-creating vs empire-building), and stock-based-comp dilution.

### 7. Management & Governance (the trust layer)
Factor | Detail.
Insider ownership % (skin in the game) + recent insider activity, institutional ownership,
candor of management (do they admit mistakes?), history of meeting/missing guidance,
governance flags (board independence, dual-class shares, related-party issues).

### 8. Peer Comparison (quality-first, not just cheapness)
3-4 closest competitors. Table: Company | ROIC | Rev CAGR (5y) | Op margin | FCF margin |
P/E | Mkt cap. Put {{TICKER}} first. One line: is this the higher-QUALITY
business (not just cheapest)? If a peer looks structurally stronger for a long hold, name it
as a "worth a separate look" lead - NOT a switch recommendation.

### 9. Bull vs Bear (multi-year)
BULL: top 3-5 reasons the business compounds well over 3-5+ yrs + the driver for each.
BEAR: top 3-5 reasons the thesis breaks (moat erosion, disruption, governance, debt,
dilution) + how.
Write the BEAR case as a PRE-MORTEM: assume it is 3 years later and this position
is meaningfully underwater and the thesis has failed - what most likely happened? The bear case must be one a genuine bear would
endorse, not a disclaimer next to a passionate bull case.

### 10. 3-5 Year Outlook
Scenario | Key assumptions (revenue/margin/ROIC/FCF path) | Rough outcome | What invalidates it.
For each scenario, SHOW THE MATH: assumed revenue/margin path -> implied earnings or
FCF x assumed exit multiple = implied outcome. State which single assumption does the
most work in each scenario, so I can judge assumptions separately from conclusions.
Rows: Bear, Base, Bull. Confidence note (Low/Med/High). State explicitly: this is a SCENARIO
RANGE about the business, not a price prediction.
Entry note: long-term forgives a slightly full entry IF the compounding is durable - but
flag clearly if today's price already bakes in many years of flawless, best-case execution
(common in hyped US large-cap tech). Paying for perfection is the main long-term risk here.

### 11. Bottom line (crisp)
- "This is a business worth OWNING long-term if: ..." (2-3 bullets)
- "I should AVOID / RECONSIDER if: ..." (2-3 bullets)
- Overall: High-quality compounder / Decent but watch X / Not a long-term hold.
- The single thing whose change would break the thesis (your sell trigger).

Keep it tight and skimmable.
```

---
**Off-switch:** add `Skip the "what it tells you" column - keep tables terse.`
**Note on technicals:** deliberately omitted (noise over years). For rough entry context only,
add: `Add a one-line note on whether the price is near multi-year highs/lows - context, not a signal.`

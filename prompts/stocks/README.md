# Stock Research Prompt Bundle

A reusable, portable set of prompts for researching individual stocks in the **Indian** and
**US** markets, over both **short-term (6-12 month)** and **long-term (3-5+ year)** horizons.

This README is the "why" document. If you come back months from now, or migrate these to a
different AI tool, read this first - it explains the design decisions so you can enhance the
prompts without re-deriving the logic.

> **Not financial advice.** These prompts organize evidence and teach you to read it. They do
> not predict prices and cannot tell you whether to buy. Every decision and risk stays with you.

---

## 1. What's in this bundle

| File | Role |
|---|---|
| `README.md` | This file - the reasoning, the workflow, and how to extend it. |
| `00-data-fetch-prompt.md` | DATA step. Run in Perplexity Finance / Screener.in / EDGAR to pull clean current numbers. |
| `01-shortterm-india.md` | Analysis: India, 6-12 month horizon. |
| `02-longterm-india.md` | Analysis: India, 3-5+ year horizon. |
| `03-shortterm-us.md` | Analysis: US, 6-12 month horizon. |
| `04-longterm-us.md` | Analysis: US, 3-5+ year horizon. |

One data prompt feeds any of the four analysis prompts. You only ever change `{{TICKER}}` (plus `{{MARKET}}` in the fetch prompt).

---

## 2. The core idea: separate DATA from REASONING

The biggest failure mode of AI stock analysis is **confidently fabricated numbers.** We avoid
it by splitting the job into two tools, each doing what it's best at:

- **Data tool (Perplexity Finance, Screener.in, SEC EDGAR)** - fetches accurate, current,
  citable numbers. This is a plain retrieval task; `00-data-fetch-prompt.md` is just a
  checklist so you never forget a field.
- **Reasoning tool (Claude)** - takes that verified data and does the thinking: weighs bull
  vs bear, applies the framework, teaches you the metrics, and frames a probabilistic lean.

**Workflow:** fetch data -> paste into the matching analysis prompt -> read the analysis ->
**you** decide. The prompts are the reasoning engine; the data tool is the fact source; you
are the decision-maker.

The fetch prompt and the analysis prompts are a **matched pair** - the fetch fields mirror
what the analysis prompts consume. If you add a metric to one, add it to the other.

---

## 3. Why FOUR analysis prompts (not one)

Two axes, each of which genuinely changes the questions asked - so they earn separate files
rather than one prompt with toggles.

### Horizon: short-term vs long-term
They ask different questions:
- **Short-term (6-12 mo)** asks *"will the market pay more for this soon?"* Price over months
  is driven mostly by sentiment, flows, and news. So these prompts **keep technicals** (moving
  averages, RSI) and **demand a specific near-term catalyst**, and include a **tax note** about
  the sub-1-year holding penalty.
- **Long-term (3-5+ yr)** asks *"will this business be much bigger and still excellent in five
  years?"* Price eventually follows the business. So these prompts **drop technicals**
  (noise over years), **replace the catalyst requirement with reinvestment runway**, and put
  **business quality, multi-year consistency, moat, and management/governance at the center.**
  Valuation precision relaxes slightly (a great compounder forgives a slightly full entry),
  but "paying for perfection" is flagged as the main risk.

### Market: India vs US (fully localized, not cosmetically swapped)
The universal logic (moat, returns on capital, valuation vs growth, earnings quality,
management) is market-agnostic. But several specifics differ and would mislead if shared:

| Aspect | India | US |
|---|---|---|
| Currency | INR | USD |
| Benchmark | Nifty / sector median | S&P 500 / sector median |
| Lead return metric | **ROCE** | **ROIC** + free-cash-flow |
| Ownership | **Promoter holding + pledged %**, FII/DII flows | **Insider + institutional (13F)**; no "promoter" concept |
| Cap categories | SEBI Large/Mid/Small | US large/mid/small-cap |
| Valuation baseline | - | US large-cap tech trades structurally richer; "expensive" is relative to US norms |
| Data source | Screener.in, NSE/BSE | SEC EDGAR, Perplexity Finance |
| Tax threshold | 12 months (STCG vs LTCG) | 12 months (short-term = ordinary income) |

A half-localized prompt is the kind of thing that quietly misleads you later, which is why
each market gets its own fully-localized file.

---

## 4. Why the prompts are built the way they are (design decisions)

- **Tables over prose, length-capped.** You wanted crisp, not pages. Every prompt forces a
  fixed table structure and a skimmable length.
- **"What it tells you (+ rule of thumb)" education column.** You're learning, so each metric
  explains itself *in context, every time* - better than a separate glossary you'd have to
  cross-reference. There's an **off-switch** (`Skip the "what it tells you" column`) for when
  the metrics become second nature.
- **Both bull AND bear, always - and the bear case is a pre-mortem.** The prompt forces the
  bear case to be written as "it's later, the position failed - what happened?" so you get a
  case a genuine bear would endorse, not a disclaimer next to a passionate bull case.
- **No definitive buy/sell - a probabilistic lean instead.** More honest, and keeps the
  decision with you. Anything claiming a precise price target for 6-12 months out is
  overselling what's knowable.
- **Scenario range, not a price target.** Section 9 gives bear/base/bull with explicit
  assumptions and a confidence flag - the honest version of a "projection."
- **Business Quality & Red Flags section.** Numbers can be dressed up; moat, governance,
  earnings quality (does profit become cash?), liquidity, and the catalyst are where the real
  risks and the "cheap for a reason" traps hide.
- **Peer comparison as context, NOT a switch recommendation.** Valuation is meaningless in
  isolation; peers give it meaning. But it's framed to flag a stronger peer as a "worth a
  separate look" research lead, never "sell this and buy that" - to avoid training you toward
  churn, which is the enemy of compounding.
- **Scorecard is generated LAST, displayed first.** The at-a-glance verdict is instructed to be
  filled in only after all evidence sections are complete, to avoid the model anchoring on a
  verdict and rationalizing toward it.
- **"Use my pasted data if present" line.** Lets the analysis run on verified numbers from the
  data step instead of the model guessing.

---

## 5. Honest limitations (read before trusting any output)

- **Data freshness.** Output is only as good as the data fed in. Always eyeball the headline
  numbers (price, latest quarter) against the source before acting.
- **6-12 month price is largely unpredictable.** Sentiment and flows dominate short-term.
  These prompts stack the odds; they don't forecast price.
- **AI can be confidently wrong.** The "N/A rather than guess" rule reduces fabrication but
  doesn't remove your need to sanity-check.
- **The decision is yours.** Position sizing, entry discipline, and not over-concentrating in
  one name live in how you *use* the analysis - not in any prompt. What you *pay* often matters
  as much as which stock you pick.

---

## 6. Using these with Claude Cowork (later, once the fundamentals click)

The recommended path is: **learn manually first, automate second.** Automating a process you
don't yet understand just means you can't tell when the output is wrong.

Once the metrics are second nature, Claude Cowork (in the Claude desktop app) lets you:
- Run Anthropic's prebuilt **finance plugins** (Equity Research, Earnings Reviewer, Financial
  Analysis, Market Researcher are the retail-relevant ones) as a heavier workspace; or
- Wire your **own** repeatable pipeline: drop these prompt files into a Cowork project, connect
  a data source/MCP connector, and have it run fetch -> analyze in sequence and save the output.
- The finance plugins shine most when paired with a real data connector (e.g. an institutional
  feed); without one they rely on web data, so the data-quality caveat above still applies.

Keep these files as the source of truth for your methodology even inside Cowork - the
automation should execute your framework, not replace your understanding of it.

---

## 7. Migrating to a different AI tool

These are plain Markdown + plain-text prompts on purpose - fully portable.
- The prompt is everything inside the triple-backtick block in each file. Copy it into any
  capable model.
- Keep the **data/reasoning split**: use whatever tool has the best live financial data for the
  fetch step, and whatever model reasons best for the analysis step.
- Preserve the **matched-pair rule**: fetch fields must cover what the analysis prompt consumes.
- If a new tool has native finance data built in, you can merge the fetch step into the analysis
  step - but keep the "use real data / N/A if missing / don't fabricate" instruction.

---

## 8. Quick metric cheat-sheet (standalone reference)

| Metric | What it tells you | Rule of thumb |
|---|---|---|
| P/E | Price per $1/Rs1 of earnings | Compare to peers; high = pricey or high-growth |
| PEG | P/E adjusted for growth | <1 growth looks cheap; >2 pricey for the growth |
| EV/EBITDA | Value vs core operating profit, debt-adjusted | Better cross-company comparison than P/E |
| ROCE (India) | Return on all capital employed | >15% consistently = strong |
| ROIC (US) | Return on invested capital | Above cost of capital, consistently = a compounder |
| FCF yield | Free cash flow vs price | Higher = more cash return for the price paid |
| Operating margin | Core profitability | Rising = pricing power / efficiency |
| Debt-to-equity | Leverage | <1 comfortable for most non-financials |
| Interest coverage | Can profit cover interest? | >3x comfortable; <1.5x warning |
| Promoter pledged % (India) | Promoter shares pledged as loan collateral | Any pledging = yellow flag; high = red flag |
| Insider/Institutional own. (US) | Skin in the game / smart-money holding | Insider buying & stable institutional = supportive |
| Earnings quality | Does profit become cash? | Profit up but cash flow flat = warning |
| Liquidity (avg daily volume) | Can you exit without moving price? | Low = risky, esp. small-caps |
| Moat | What protects the business from rivals | No moat = margins erode; cheap-for-a-reason risk |

---
*Built as a learning-first toolkit. Keep the data and reasoning steps separate, keep the fetch
and analysis prompts matched, sanity-check the numbers, and remember: not financial advice.*

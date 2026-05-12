---
name: earnings-competitor-brief
description: >
  Build a head-to-head competitor earnings or competitive intel brief as a self-contained HTML
  artifact or PowerPoint deck, using a 19-section template (executive summary → competitor
  standalone → head-to-head vs. the user's company → forward signals). Use this skill whenever
  a user asks for an earnings recap, earnings call brief, post-earnings teardown, competitive
  earnings analysis, or any structured comparison of a competitor's most recent quarter —
  public OR private, any industry. Triggers include "earnings brief for [X]", "[X] Q[N] earnings",
  "[X] latest earnings", "competitor earnings analysis", "competitive brief on [X]",
  "head-to-head earnings vs [X]", "post-earnings teardown of [X]", "analyze [X]'s last earnings
  call", "build me a competitor earnings deck", and any variant where the user names a company
  in a competitive context. Trigger even when "skill" or "brief" isn't said — any request to
  analyze, summarize, compare, or react to a company's quarter or competitive position should
  activate this skill. Handles private companies via a separate Private Competitor Mode (funding,
  hiring, product, press signals). Do NOT trigger for forward-looking M&A speculation unrelated
  to a competitive read, or pure analyst-report summaries with no company-specific hook.
---

# Earnings Competitor Brief

Produce a competitor brief — either a self-contained HTML file or a PowerPoint deck — analyzing
a named competitor and comparing it head-to-head against the user's company. Standard mode covers
public competitors with earnings data. Private Competitor Mode covers private vendors using funding,
hiring, product, and press signals. Applicable to any industry.

All data must come from publicly available sources only. Never fabricate or extrapolate numbers the
company did not disclose — flag gaps explicitly with "N/D" rather than inventing precision.

---

## Step 1 — Collect required inputs

Before running, confirm or collect the following. Check memory and prior conversation context first.

1. **Competitor** — the company to analyze (usually in the prompt)
2. **User's company** — for the head-to-head sections. If memory has it, confirm inline ("comparing
   against [Company] — say if you want a different baseline"). Otherwise ask.
3. **Quarter** — default to the most recently reported quarter; ask only if ambiguous.
   For private companies, use trailing 12 months.
4. **Format** — ALWAYS ASK. No default. HTML (interactive, scrollable, dark theme with pastel
   palette) or PPTX (VP-distributable, edit-friendly)?
5. **Focus areas** — up to 2 emphasis points (e.g., "AI monetization", "EMEA weakness",
   "M&A contribution"). If the user said "default" or already specified, skip.

Combine 4 and 5 into a single elicitation message:
> *"I'll pull [Competitor]'s latest quarter and compare against [User's Company]. Output as
> **HTML** (interactive, scrollable, sharable) or **PPTX** (distributable deck)? Any focus
> areas — AI monetization, regional softness, M&A contribution — or default full coverage?"*

---

## Step 2 — Phase 0: Public/Private Check

Run ONE quick search before any deep data gathering: `[Competitor] SEC filings investor relations`.
Classify into one of three buckets:

| Status | Signal | Action |
|--------|--------|--------|
| **Public, currently reporting** | Active IR site, recent 10-Q | → Phase 1 (standard flow) |
| **Private (or recently went private)** | No SEC filings, or last filing pre-buyout | → Private Competitor Mode |
| **Private subsidiary of public parent** | E.g., an acquired company within a parent's segment | → Hybrid: parent segment data + private signals |

**Always tell the user the classification before proceeding with anything other than the standard
flow.** Example for a private company:
> *"[Competitor] is private, so I can't pull earnings data. Instead I can build a competitive
> intel brief covering: funding history & valuation trajectory, hiring trends, product release
> cadence, customer wins and G2 sentiment, press themes, executive movement. Same 19-section
> HTML/PPTX structure, just different metrics. Want me to proceed?"*

Wait for confirmation before continuing.

---

## Step 3 — Phase 1: Data Gathering (public companies)

Run searches in parallel. For a typical run, execute 6–8 targeted searches:

**Competitor side:**
1. `[Competitor] [Quarter] earnings press release` → press release / 8-K
2. `[Competitor] [Quarter] earnings call transcript` → Seeking Alpha, Motley Fool, company IR
3. `[Competitor] investor presentation [Quarter]` → IR deck
4. `[Competitor] 10-Q` → SEC EDGAR for RPO, billings, segment GM
5. `[Competitor] [Quarter] consensus estimates` → beat/miss vs street

**User's company (matching quarter):**
6. `[User's Company] [Matching Quarter] earnings press release`
7. `[User's Company] [Matching Quarter] earnings call transcript`

For trailing 8–12 quarter series, pull from archived releases or use Macrotrends / Stockanalysis.com.
If trailing data is not available after 2 retries, mark the series as partial — do not invent values.

See `references/data_sources.md` for the full per-metric source map and cross-check hierarchy.

---

## Step 4 — Phase 2: Extract Metrics

Build trailing 8–12 quarter series where available. If a metric is not disclosed, mark **N/D** and
surface the gap explicitly in the brief. Do not fabricate.

Core metrics to extract:
- Revenue ($M), YoY %, QoQ %
- Beat/miss vs consensus (revenue, EPS)
- Organic vs inorganic growth split (back out M&A contribution)
- OpEx breakout as % of revenue (COGS, S&M, R&D, G&A)
- Revenue by segment (as reported)
- Revenue by geography (NA / EMEA / ROW) — report both as-reported and constant currency
- Net new ARR = new logo + expansion − churn
- NRR %, GRR %
- Total RPO and cRPO ($M)
- Subscription GM %, Services GM %, Blended GM %
- FCF margin %, Rule of 40 (revenue growth % + FCF margin %)
- Customer count by ARR tier ($100K+, $1M+)
- AI / next-gen product ARR + attach rate
- Forward FY guidance ($, growth %, change vs prior)
- Calculated billings (deferred revenue rollforward from 10-Q)

**Data-sufficiency gate:** if fewer than 8 of the 14 core metrics above have trailing data,
switch to **snapshot mode** — keep the 19-section structure but replace trailing-trend charts
with single-quarter point-in-time bars or callout boxes. Never pad charts with fabricated history.

---

## Step 5 — Phase 3: Build the 19 Sections

Generate sections in order. For each section:
- **Headline:** state direction + magnitude + context. Not "strong revenue print" — but
  "Revenue +14% YoY to $2.53B — 6th consecutive quarter of deceleration." Lead with the number.
- **Chart:** one Chart.js visualization (see chart types below)
- **Callout:** 2–3 "so what" bullets — VP-readable, not a 10-K
- **Source line:** cite the specific source for data in this section

### Section structure

**Executive Summary (1 section)**

1. **Executive Summary** — Headline result, growth engines, headwinds, AI vector, efficiency.
   5–8 bulleted blocks. No chart. Lead bullets with colored icons (positive/negative/neutral).

**Competitor Standalone (13 sections)**

2. **Beat / Miss vs Consensus** — Revenue and EPS actual vs estimate, trailing 12 quarters.
   Chart: grouped horizontal bars, actual vs estimate. Plot beat magnitude as annotation.

3. **Revenue Trend** — Total revenue $M with YoY% and QoQ% overlaid.
   Chart: stacked bar (subscription vs services) with a line overlay for YoY growth %.

4. **Revenue Growth Bridge** — Organic vs inorganic (M&A) contribution.
   Chart: stacked bar showing organic growth + M&A contribution each quarter.
   Always break out inorganic when M&A contributed materially — bookkeeping growth is not real growth.

5. **OpEx as % of Revenue** — COGS, S&M, R&D, G&A trend.
   Chart: stacked area chart showing each line as % of revenue over time.

6. **Revenue by Segment** — Contribution to YoY growth by segment.
   Chart: grouped bars per quarter with contribution-to-growth breakdown.

7. **Revenue by Geography** — NA / EMEA / ROW contribution to YoY growth, constant currency noted.
   Chart: grouped bars mirroring Section 6 but for geo.

8. **Net New ARR Bridge** — New logo + expansion − churn = net new ARR.
   Chart: waterfall bar showing the three components each quarter.

9. **NRR and GRR Trend** — Plot 120% benchmark line for NRR.
   Chart: dual line, NRR above, GRR below, 120% dashed benchmark.

10. **Total RPO + cRPO** — Absolute and YoY growth.
    Chart: grouped bars for total RPO and cRPO with growth % annotations.

11. **Subscription / Services / Blended Gross Margin** — Margin by stream.
    Chart: three lines over time.

12. **Rule of 40** — Revenue growth % + FCF margin %, plot the 40 line.
    Chart: scatter or bar with 40-line annotation.

13. **Customer Count by ARR Tier** — $100K+ and $1M+ counts, YoY growth.
    Chart: grouped bars for each tier.

14. **AI / Next-Gen Product ARR + Attach Rate** — Flag estimates with EST tag if not disclosed.
    Chart: bar for AI ARR + line for attach rate.

**Head-to-Head (5 sections)**

15. **Revenue Growth: Competitor vs Your Company** — With M&A overlay on competitor.
    Chart: grouped bars, competitor vs user's company, trailing 8 quarters.

16. **NRR Convergence / Divergence** — Competitor NRR vs user's company NRR.
    Chart: dual line, 120% benchmark.

17. **Rule of 40 Side-by-Side** — Efficiency comparison.
    Chart: grouped bars, competitor vs user's company, 40-line.

18. **$100K+ and $1M+ Logo Counts** — Enterprise logo comparison.
    Chart: grouped bars by tier, each company.

19. **Billings Growth vs Revenue Growth — Forward Signal** — Flag divergence.
    Chart: dual line, billings YoY vs revenue YoY. When billings lag revenue, demand may be
    softening. When billings lead, backlog is building.

---

## Step 6 — Phase 4: Render and Present

### HTML output

Read `references/scaffold.html` before building. It contains:
- The full dark-theme layout (background `#080d16`, surface `#0e1623`)
- The pastel color palette (sky blue `#93c5fd` / mint green `#86efac` / lavender `#c4b5fd` /
  butter amber `#fde68a` / soft pink `#fda4af` / teal `#5eead4`)
- A sticky side nav with section links — use JS `scrollIntoView()` handlers (not bare `href="#"`
  anchors, which break in sandboxed iframes)
- Chart.js 4.x setup and global defaults
- Section 03 (Revenue Trend) fully rendered as the pattern — replicate its structure for all other
  sections, filling placeholder datasets with real data

Save the file as `{Competitor}_{Quarter}_Brief.html` in the workspace folder and present to user.

The competitor gets the sky-blue (`#93c5fd`) accent. The user's company gets mint green (`#86efac`).
Use amber for warnings/neutral signals, pink for negative signals, teal for AI metrics.

### PPTX output

Read and follow the `pptx` skill (`/var/folders/_m/vxpqdq396c5_smzxf_3321yw0000gn/T/claude-hostloop-plugins/37006b3663c34e95/skills/pptx/SKILL.md`)
before building the deck.

Pass to the pptx skill: section number, title, headline string, chart data (tidy table), and 2–3
callout bullets per section. Save as `{Competitor}_{Quarter}_Brief.pptx`.

For private competitors, use "TTM" in place of the quarter in the filename.

---

## Private Competitor Mode

Triggered when Phase 0 classifies the competitor as private. Always confirm the plan with the user
before proceeding. Same 19-section structure, different metric sources:

| Section | Standard (Public) | Private Mode |
|---------|-------------------|--------------|
| 1 — Exec Summary | Earnings headline + KPIs | Funding stage + valuation + thesis + key proof points |
| 2 — "Beat/miss" | vs street consensus | Funding rounds: target vs actual raise, lead investor quality |
| 3 — Revenue trend | Reported revenue | Estimated revenue (Pitchbook/Sacra/press leaks) — flagged EST |
| 4 — Growth bridge | Organic vs M&A | Net new customers vs expansion (press + case study cadence) |
| 5 — OpEx | % of revenue | Headcount by function (LinkedIn) — % distribution as proxy |
| 6 — Segment mix | Reported segment | Product line / use case coverage from changelog |
| 7 — Geography | Reported geo | Office locations + hiring concentration by region |
| 8 — Net new ARR bridge | New + expansion − churn | Logo additions (press) − public churn signals |
| 9 — Retention | NRR / GRR | G2 / TrustRadius review trend + sentiment shift |
| 10 — RPO | Reported RPO | Pipeline signals: hiring of CS / implementation roles |
| 11 — Margins | GM by stream | Pricing structure (if public) + discount norms from review sites |
| 12 — Rule of 40 | Growth + FCF | Burn-multiple proxy: round size / annual headcount growth |
| 13 — Customer count | $100K+ logos | Named customer count from website + case study cadence |
| 14 — AI vector | AI ARR + attach | AI-related changelog items + AI-tagged hiring + AI-themed press |
| 15 — H2H revenue | vs user's company | Customer overlap (RFP/deal mentions) |
| 16 — H2H retention | NRR comparison | Win/loss vs user's company (G2 comparison data) |
| 17 — H2H efficiency | R40 | Revenue-per-employee proxy vs user's company |
| 18 — H2H enterprise logos | $100K+ comparison | Shared enterprise logos (case studies on both sides) |
| 19 — Forward signal | Billings vs revenue | Hiring accel/decel, exec movement, product pivot signals |

See `references/data_sources.md` "Private Company Sources" for the full source map.

**Private mode watch-outs:**
- Revenue estimates are wide ranges (often 2–3×) — quote the range, not a point estimate
- LinkedIn headcount is inflated — sanity-check against jobs posted and Glassdoor
- Customer logos on websites overstate paid customers — POCs and lapsed accounts often left up
- Treat single-source estimates as estimates — always add the EST tag in the output

---

## Style Rules

- **Lead with the number.** Headlines state direction + magnitude + context. Not "strong revenue
  print" — but "Revenue +14% YoY to $2.53B — 6th consecutive quarter of deceleration."
- **Break out inorganic growth always.** If M&A contributed materially, show organic vs M&A in
  the bridge. Bookkeeping growth is not real growth.
- **Plot benchmarks.** 120% line for NRR. 40 line for Rule of 40. Let the chart speak.
- **Flag data gaps explicitly.** "AI ARR not disclosed — attach rate qualitative only" beats a
  made-up number. In private mode, label every estimate with the EST badge.
- **Keep callouts to ≤ 3 bullets per section.** This is VP-readable, not a 10-K.
- **Fiscal calendars matter.** Don't mix them silently. Always label periods as reported and
  surface fiscal year offsets in the brief header.
- **Constant currency.** For any company with >20% international revenue, always show both
  as-reported and constant-currency growth where available.

---

## Failure Modes to Avoid

- Don't infer metrics the company didn't disclose (e.g., AI ARR from a qualitative "encouraging attach")
- Don't quote from a single earnings recap blog — cross-check against the press release or transcript
- Don't compare TTM to a single quarter without flagging it
- Don't ignore the M&A delta when computing organic growth — back it out
- In private mode, don't treat single-source estimates as fact
- Don't use bare `href="#section"` anchor links in HTML output — use JS `scrollIntoView()` handlers

---

## When to Suggest a Different Approach

- **Competitor was just acquired / mid-integration** → flag that historical data may not map to
  the go-forward entity; offer a pre/post-deal split
- **User wants forward strategy, not a competitive read** → redirect to a strategic competitive
  analysis; the earnings template isn't the right tool
- **User wants only 1–2 metrics** → just answer in chat; don't build the full 19-section brief

---

## Reference Files

- `references/scaffold.html` — Read this before building any HTML output. Contains the full
  dark-theme layout, pastel palette CSS variables, sticky side nav with JS scroll handlers,
  Chart.js global defaults, and Section 03 (Revenue Trend) fully rendered as the structural pattern.

- `references/data_sources.md` — Per-metric source map for public and private companies,
  cross-check hierarchy, fiscal calendar watch-outs, and AI metric disclosure guidance.
  Read this during Phase 1 and Phase 2 to know where to look for each metric.

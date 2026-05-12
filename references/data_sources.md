# Data Sources for Earnings Metrics

Where to find each metric reliably. Cross-check at least two sources before populating a chart.

---

## Primary Sources (always start here)

**Press release / 8-K** — published the day of the print.
Best for: headline revenue, EPS, segment splits, guidance, customer counts, M&A contribution.
Usually has a fact sheet PDF attached. This is the authoritative number if sources conflict.

**Earnings call transcript** — Seeking Alpha, Motley Fool, or the company's IR replay.
Best for: AI commentary, qualitative color on regions/segments, forward-looking remarks,
retention dynamics, why guidance moved, competitive mentions.

**Investor presentation / earnings deck** — IR site, published same day or next day.
Best for: trailing-quarter charts, KPI definitions, customer cohort data, AI attach rate,
segment GM breakdown. Watch: sometimes shows non-GAAP variants without flagging — always
cross-check against the press release reconciliation.

**10-Q / 10-K filing** — SEC EDGAR.
Best for: deferred revenue rollforward (to back into billings), RPO/cRPO breakdown,
segment gross margins, stock-based compensation, geographic revenue detail, operating lease
obligations. Filed 40–45 days after quarter end — may lag the brief by a few weeks.

---

## Per-Metric Source Map

| Metric | Primary Source | Secondary / Cross-check |
|--------|---------------|------------------------|
| Total Revenue | Press release | 10-Q Income Statement |
| Revenue by Segment | Press release / IR deck | 10-Q Note on Segments |
| Revenue by Geography | 10-Q (geographic footnote) | IR deck (if charted) |
| Organic vs Inorganic | Press release (if disclosed) | MD&A + acquisition close dates |
| Beat / Miss vs Consensus | Yahoo Finance, Visible Alpha, StreetAccount | CNBC, Bloomberg recaps |
| EPS (GAAP and Non-GAAP) | Press release | 10-Q reconciliation table |
| Gross Margin % | Press release | 10-Q Income Statement |
| OpEx by Line | Press release | 10-Q Income Statement |
| Non-GAAP Operating Margin | Press release | Investor deck |
| ARR / Subscription Revenue | Press release | IR deck |
| NRR % | IR deck / earnings call | Investor presentations (trailing) |
| GRR % | IR deck / earnings call | Rarely in press release |
| Total RPO | Press release | 10-Q (Revenue footnote) |
| cRPO (12-month RPO) | Press release | 10-Q |
| Calculated Billings | 10-Q deferred revenue rollforward | Prior-quarter 10-Q for comparison |
| FCF | Press release (cash flow summary) | 10-Q Cash Flow Statement |
| Customer Counts by Tier | Press release / IR deck | Earnings call (qualitative) |
| AI ARR / Attach Rate | Earnings call | IR deck (if disclosed) |
| Forward Guidance | Press release | Earnings call (any updates/changes) |
| Net New ARR Bridge | Rarely disclosed directly | Reconstruct: (current ARR − prior ARR) = net new; then decompose via call commentary |
| Rule of 40 | Calculate: Rev Growth % + FCF Margin % | Use trailing 4Q FCF for smoothing |
| Headcount | Press release (sometimes) | LinkedIn, Glassdoor, earnings call |

---

## Cross-Check Hierarchy

If two sources disagree, trust in this order:
**10-Q > press release > investor deck > earnings call transcript > third-party recap**

Investor decks sometimes show non-GAAP variants without flagging — always verify against the
press release reconciliation table. Earnings call recaps from media sites often round or editorialize.

---

## Watch-Outs

**Fiscal calendars.** Workday FY ends Jan 31. Salesforce FY ends Jan 31. ServiceNow FY ends Dec 31.
Atlassian FY ends Jun 30. Oracle FY ends May 31. Microsoft FY ends Jun 30. Label all periods as
reported (e.g., "WDAY Q4 FY2026 = Jan 31, 2026") and don't silently re-baseline against calendar
quarters. Surface fiscal-year offsets in the brief header for every head-to-head comparison.

**Definition drift.** "$100K+ customers" can mean ACV or ARR — the methodology footnote is the
only thing that matters. If a company changes its definition mid-series, note the break in the chart.

**Constant currency.** EMEA and APAC prints often look worse than reality due to USD strength.
If the company reports constant-currency growth, show both. If only one is reported, note which.

**One-time items.** Acquisition-related deferred revenue write-downs, restructuring charges,
divestitures, and litigation settlements all distort YoY comparisons. Read the MD&A section of
the 10-Q and flag any material one-time items in the brief.

**AI metrics.** Almost no software company discloses hard AI ARR as a separate line. Most give
attach %, deal count, or qualitative commentary ("encouraging traction"). Mark any AI revenue
figure that isn't directly from a press release with the `EST` label.

**Consensus vs whisper.** "Beat consensus" in press recaps usually refers to street consensus
(average sell-side estimate), not the buyside whisper number. Whisper-miss is often the more
interesting story — flag when known from reliable sourcing.

**Calculated billings.** Billings = Revenue + ΔDeferred Revenue (end balance − beginning balance).
Pull both quarters' deferred revenue from the 10-Q balance sheet. Watch for deferred revenue
reclassifications that can distort QoQ comparisons.

---

## Private Company Sources

When Phase 0 routes to Private Competitor Mode, SEC sources don't exist. Use these instead.

### Funding & Valuation
- **Crunchbase** — round history, lead investors, headline valuation
- **Pitchbook** — deeper financial detail (access-gated; free tier has round size)
- **Sacra** — revenue estimates and growth rates for late-stage privates; often the best single
  source for an ARR estimate range with sourcing notes
- **The Information / TechCrunch** — round leaks, secondary trades, revenue leaks
- **SEC Form D** — required filing for private securities; gives raise size but rarely valuation

### Headcount & Hiring
- **LinkedIn company page** — headcount estimate (treat as upper bound — includes alumni)
- **Levels.fyi** — comp benchmarks; engineering team scale proxy
- **Company careers page** — open req count by function; acceleration/deceleration signal
- **Glassdoor** — employee count corroboration; sentiment trends

### Product & Engineering
- **Public changelog / release notes** — cadence and feature themes; compare quarter vs quarter
- **Company blog** — strategic positioning shifts, new product launches
- **GitHub (if repos public)** — commit volume / contributor count
- **G2 review timestamps** — new product modules often appear in reviews before press

### Customer & Competitive
- **G2 / TrustRadius / Gartner Peer Insights** — review volume trend, sentiment, head-to-head
  comparison data vs your company
- **Company customer page** — named logos and case study cadence (note: overstates active paid
  customers — POCs and lapsed accounts are often left up)
- **RFP/RFI mentions** — public procurement databases (SAM.gov, MERX) for government deals

### Press & Sentiment
- **News search, last 12 months** — frequency, themes, tone shift
- **Podcast appearances** — executive talking points and strategic priority signals
- **Executive LinkedIn activity** — what the CEO/CPO is amplifying

### Executive Movement
- **LinkedIn VP+ tracker** — departures and arrivals at the VP and above level
- **The Information / Business Insider** — exec hire/departure reporting

### Private Mode Warning: Estimate Labeling
Every metric sourced from Sacra, Pitchbook, LinkedIn, or press leaks must be labeled EST in the
output. Quote revenue as a range (e.g., "$80–120M ARR estimated"), not a point figure.
Funding round size is usually reliable; valuation is often disputed — flag if only one source
has it. LinkedIn headcount is inflated by 15–30% on average — sanity-check against posted jobs
and Glassdoor reviews. Never state a private company's revenue as fact.

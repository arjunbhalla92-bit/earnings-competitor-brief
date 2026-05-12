# Earnings Competitor Brief

A Claude Cowork skill that builds a **head-to-head competitor earnings brief** as an interactive HTML report or PowerPoint deck — covering any public or private company's most recent quarter across 19 structured sections.

## What it does

Give Claude a competitor name and your company, and it will:

- Fetch earnings data from public sources (press releases, transcripts, 10-Q filings, investor decks)
- Extract and cross-check 14+ core metrics with trailing 8-quarter series where available
- Generate a full 19-section brief with Chart.js visualizations, callout bullets, and source citations
- Flag data gaps explicitly with N/D rather than fabricating numbers
- Handle **private companies** via a separate mode using funding, hiring, product, and press signals

## 19-section structure

| # | Section |
|---|---------|
| 1 | Executive Summary |
| 2 | Beat / Miss vs Consensus |
| 3 | Revenue Trend |
| 4 | Revenue Growth Bridge (organic vs M&A) |
| 5 | OpEx as % of Revenue |
| 6 | Revenue by Segment |
| 7 | Revenue by Geography |
| 8 | Net New ARR Bridge |
| 9 | NRR & GRR Trend |
| 10 | Total RPO & cRPO |
| 11 | Gross Margins |
| 12 | Rule of 40 |
| 13 | Customer Count by ARR Tier |
| 14 | AI / Next-Gen Product ARR & Attach Rate |
| 15–19 | Head-to-Head: revenue growth, NRR, Rule of 40, enterprise logos, forward signal |

## Output formats

- **HTML** — interactive, scrollable, dark theme with pastel palette, sticky side nav, Chart.js charts
- **PPTX** — VP-distributable deck (requires the `pptx` skill)

## Key features

- Fiscal calendar awareness (flags mismatches between companies)
- Constant currency vs as-reported split for international revenue
- Inorganic / M&A contribution broken out from organic growth
- Private Competitor Mode with EST labels on all estimates
- Data sufficiency gate — switches to snapshot mode if trailing data is sparse

## Installing in Cowork

1. Open the Cowork desktop app
2. Go to **Customize → Add marketplace from GitHub**
3. Paste: `https://github.com/arjunbhalla92-bit/earnings-competitor-brief`

## Usage

Just ask Claude naturally:

> *"Build me an earnings brief for Salesforce vs ServiceNow"*
> *"Q4 FY2026 teardown of Workday, HTML output, focus on AI monetization"*
> *"Competitive brief on HubSpot — I'm at Salesforce"*

Claude will ask for output format and any focus areas, then run the full research and build pipeline.

## Reference files

| File | Purpose |
|------|---------|
| `SKILL.md` | Full skill instructions — 6-phase workflow, 19-section spec, private competitor mode |
| `references/scaffold.html` | HTML template with dark theme, pastel palette, sticky nav, Chart.js defaults |
| `references/data_sources.md` | Per-metric source map, cross-check hierarchy, fiscal calendar watch-outs |
| `references/metric-guide.md` | KPI benchmarks for 8 industry archetypes (SaaS, fintech, healthcare, etc.) |

## License

MIT — see [LICENSE](LICENSE)

# Metric Guide: KPIs by Industry

Reference for which operational metrics to prioritize and what healthy benchmarks look like,
organized by industry archetype. Use this to decide which rows to emphasize in Section 7 (KPIs)
and what context to add to the narrative.

Universal financial metrics (revenue, gross margin, operating margin, EPS, FCF) appear in every
analysis and are covered in the main output template. This guide focuses on the
**industry-specific operational KPIs** that sit beneath the financials.

---

## How to use this guide

1. Identify the company's primary archetype below (a company may fit multiple)
2. Check which KPIs from that archetype the company publicly discloses
3. In your analysis, lead with the 3–5 most signal-rich KPIs for that archetype
4. Use the benchmark ranges to contextualize whether a metric is strong, average, or weak

---

## Archetype 1: Cloud / SaaS Software

*Examples: Salesforce, Workday, ServiceNow, Snowflake, HubSpot, Zendesk, Databricks*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Net Revenue Retention (NRR) % | Single best indicator of product stickiness and growth quality |
| Gross Revenue Retention % | Reveals churn independent of upsell |
| ARR ($M) | True scale of recurring business |
| Remaining Performance Obligation (RPO) | Forward revenue visibility; leading indicator |
| Large Customer Count (>$100K or >$1M ARR) | Enterprise traction |
| Headcount (especially R&D vs S&M ratio) | Investment posture |

### Benchmark ranges (2024–2025)
| Metric | Developing | Healthy | Exceptional |
|--------|-----------|---------|-------------|
| NRR | <105% | 110–120% | >125% |
| Gross Retention | <85% | 88–94% | >95% |
| ARR Growth YoY | <15% | 18–30% | >35% |
| Gross Margin | <65% | 70–78% | >80% |
| Operating Margin (adj.) | <5% | 10–22% | >25% |
| FCF Margin | <10% | 18–30% | >35% |

### What to watch
- NRR compression below 110% = churn or downsizing; most important early warning signal
- RPO growth vs revenue growth: RPO growing faster = backlog building; lagging = pipeline weakening
- CAC efficiency: if S&M % of revenue is rising while ARR growth decelerates, efficiency is degrading
- Magic Number (net new ARR / S&M spend): >0.75 is healthy; <0.5 is a problem

---

## Archetype 2: Enterprise Software (Non-Cloud / Hybrid)

*Examples: Oracle, SAP, IBM, Broadcom, Micro Focus*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Cloud Revenue & Cloud Revenue Growth | Migration pace from legacy to cloud |
| Subscription vs License Revenue mix | Recurring vs lumpy revenue ratio |
| Remaining Performance Obligation | Forward backlog |
| Renewal Rate % | Stability of legacy install base |

### Benchmark ranges
| Metric | Healthy | Exceptional |
|--------|---------|-------------|
| Cloud Revenue Growth | 15–25% | >30% |
| Subscription % of Total | >60% | >80% |
| Renewal Rate | >90% | >95% |
| Operating Margin (adj.) | 25–35% | >40% |

### What to watch
- Legacy license revenue decline: how fast is the on-prem install base eroding?
- Cloud attach rate on migrations: are they successfully converting, or losing customers to competitors?

---

## Archetype 3: Consumer Internet / Digital Media / Platforms

*Examples: Shutterstock, Getty, Meta, Snap, Pinterest, Spotify, Netflix, Adobe Stock*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Monthly / Daily Active Users (MAU/DAU) | Engagement and reach |
| Subscriber Count (paid) | Core monetization base |
| ARPU (Average Revenue Per User) | Revenue per engaged user |
| Paid Downloads / Transactions | Volume indicator |
| Churn / Subscriber QoQ change | Retention health |
| Content library size / inventory | Supply-side moat |
| Ad Revenue / ARPU (for ad-supported models) | Monetization efficiency |

### Benchmark ranges
| Metric | Depends heavily on segment |
|--------|--------------------------|
| ARPU Growth | 3–8% YoY is healthy; >10% exceptional |
| Subscriber Growth | Varies; watch QoQ direction |
| Paid DAU/MAU ratio | >5% indicates strong paid conversion |

### What to watch
- Enterprise vs consumer segment divergence: enterprise is stickier; consumer is macro-sensitive
- AI-generated content volume: does it reduce demand for licensed/premium content (cannibalization)?
- Revenue per download trending up = ARPU expansion working; down = pricing pressure
- Platform engagement (if ad-supported): DAU/MAU ratio is more important than raw MAU

---

## Archetype 4: Fintech / Payments / Financial Services

*Examples: PayPal, Stripe (private), Block, Adyen, Visa, Mastercard, Affirm, SoFi*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Total Payment Volume (TPV) / Gross Payment Volume (GPV) | Core transaction scale |
| Take Rate % | Revenue as % of volume processed |
| Active Accounts / Active Users | Monetizable base |
| Transactions per Active Account | Engagement depth |
| Net Interest Income (for lending products) | Yield on capital deployed |
| Loan Originations ($M) | Growth of lending book |
| Net Charge-Off Rate % | Credit quality |
| Customer Acquisition Cost (CAC) | Unit economics efficiency |

### Benchmark ranges
| Metric | Healthy | Watch |
|--------|---------|-------|
| Take Rate | Depends on model; watch for compression | Declining >50bps YoY |
| TPV Growth | >15% YoY | <10% signals share loss |
| Net Charge-Off Rate | <2% for consumer | >4% = credit concern |

### What to watch
- Take rate compression: any squeeze here flows directly to revenue
- Active accounts vs revenue growth divergence: if accounts grow but revenue/account falls, monetization is weakening
- Credit quality metrics in any lending business: charge-offs lag economic cycle by 2–3 quarters

---

## Archetype 5: E-Commerce / Retail / Consumer Goods

*Examples: Amazon (retail segment), Shopify, Wayfair, Etsy, Nike, Procter & Gamble*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Gross Merchandise Value (GMV) | Total transaction scale (marketplace) |
| Take Rate / Commission Rate | Revenue efficiency on GMV |
| Same-store sales / Comparable sales growth | Organic growth stripped of new-store effect |
| Active Buyers / Buyers (trailing 12 months) | Addressable monetization base |
| Orders per Buyer | Purchase frequency |
| Average Order Value (AOV) | Spend intensity |
| Inventory Turnover | Operational efficiency |
| Gross Margin (product) | Pricing power and mix |
| Digital penetration % | Channel shift to online |

### Benchmark ranges
| Metric | Healthy | Watch |
|--------|---------|-------|
| Comp store growth | >2% | Negative = demand problem |
| Gross Margin (apparel/consumer) | 45–60% | Declining = pricing pressure or input cost rise |
| Inventory Turnover | 4–6x | <3x = demand softness or overstocking |

### What to watch
- Gross margin: susceptible to input cost inflation, freight costs, and promotional intensity
- Inventory levels relative to sales: excess inventory forces markdowns → margin compression
- Digital vs physical mix shift: digital typically higher margin at scale

---

## Archetype 6: Healthcare / Life Sciences / Med Tech

*Examples: UnitedHealth, CVS, Intuitive Surgical, Danaher, Abbott, Illumina*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Medical Loss Ratio / MLR (insurance) | Cost efficiency for payers |
| Procedure volume (devices) | Leading indicator of hardware + consumable revenue |
| Installed base (devices / instruments) | Recurring consumables opportunity |
| Recurring revenue % (reagents, consumables, software) | Revenue quality |
| Pipeline / regulatory milestones | Forward value driver |
| Adjusted EPS guidance | Core profitability signal for large-caps |

### What to watch
- MLR for payers: rising MLR = cost pressure; even small BPS changes move EPS significantly
- Procedure volumes: sensitive to hospital capacity, staffing, and macro confidence
- Regulatory pipeline: FDA approvals or delays are binary events that move valuations

---

## Archetype 7: AI Infrastructure / Developer Tools / Semiconductors

*Examples: NVIDIA, AMD, Intel, Arm, MongoDB, Elastic, Cloudflare, HashiCorp*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Data Center / AI Revenue ($M and %) | Core AI exposure |
| Compute / GPU Revenue | Direct AI infrastructure proxy |
| Developer count / active developers | Ecosystem lock-in |
| API calls / tokens consumed (if disclosed) | Usage growth |
| RPO / backlog | Forward demand visibility |
| Gross Margin by segment | Software vs hardware margin mix |

### Benchmark ranges
| Metric | Healthy | Exceptional |
|--------|---------|-------------|
| Data Center Revenue Growth | >30% | >60% |
| Software Gross Margin | 65–75% | >80% |
| Infrastructure Gross Margin | 50–65% | >70% |

### What to watch
- Customer concentration: 1–2 hyperscaler customers can distort growth; look for diversification signals
- Inference vs training revenue: different growth rates and margin profiles
- Inventory / supply chain: semiconductor shortages or gluts drive lumpiness

---

## Archetype 8: Industrial / Manufacturing / Aerospace

*Examples: Honeywell, Siemens, GE, Boeing, Caterpillar, Deere*

### Priority KPIs
| Metric | Why It Matters |
|--------|---------------|
| Book-to-bill ratio | Orders vs shipments; >1.0 = backlog building |
| Backlog ($B) | Forward revenue visibility |
| Organic revenue growth (vs price vs volume) | Quality of growth |
| Segment operating margin | Efficiency by business unit |
| Free cash flow conversion % | Working capital management |
| Input cost / commodity exposure | Margin risk |

### What to watch
- Book-to-bill: most important leading indicator for industrials
- Price vs volume decomposition in organic growth: price-driven growth is less durable
- End-market mix: aerospace, defense, and infrastructure often have different demand cycles

---

## AI Revenue: Universal Disclosure Framework

Companies vary in how they disclose AI revenue. Use this framework regardless of industry:

| Disclosure Type | What to Report in Analysis |
|----------------|---------------------------|
| AI product as a separate revenue line | Report absolute revenue, growth %, and % of total |
| AI usage bundled into existing products | Estimate % contribution from management commentary; note it's an estimate |
| AI licensing / training data deals | Report deal count, TCV if disclosed, deal term, deal size range |
| AI attach/adoption rate | Report % of customers using AI features |
| AI infrastructure spend (for buyers) | Report compute capex or cloud AI spend if disclosed |
| No disclosure | Flag as a watch item — why aren't they breaking it out? |

---

## FX / Currency Guide

For any company with >20% international revenue, currency impact materially affects comparisons:
- Always report both **as-reported** and **constant-currency** growth
- If only one is reported, note which it is
- A large FX headwind (e.g., strong USD vs EUR) can make a healthy business look weak — and vice versa
- Most important FX pairs for US-listed companies: USD/EUR, USD/GBP, USD/JPY, USD/AUD

---

## Red Flags to Proactively Flag in Any Analysis

Regardless of industry, always call these out explicitly in the narrative if observed:

- Revenue beat driven entirely by one-time items (pull-forward, M&A, accounting change)
- Guidance raise smaller than the beat (suggests management is sandbagging — or sees deterioration ahead)
- Gross margin declining while revenue is growing (suggests pricing pressure or rising COGS)
- NRR / net retention falling quarter-over-quarter for two+ consecutive quarters
- Significant revenue concentration (top customer >15% of revenue)
- Large gap between GAAP and non-GAAP earnings with growing stock-based compensation
- Management changing metric definitions or discontinuing a metric (almost always a negative signal)
- Rising DSOs (Days Sales Outstanding) without explanation (can indicate collection issues or channel stuffing)

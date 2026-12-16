# Project Hoogland: Commercial Performance Diagnostic

**An end-to-end data analytics engagement for a Dutch outdoor retailer: from raw transactional data to a governed analytics warehouse, a six-page management dashboard, and a hypothesis-driven statistical analysis - with every finding quantified in euros and labelled as an observed finding, estimated opportunity or scenario.**

<p align="center">
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
</p>

<p align="center">
  <a href="https://app.powerbi.com/view?r=eyJrIjoiYTg1Yzc5NTktY2M0Ny00NGQ1LWFhMjctZjE1NjI0YzEyODc3IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9">🔗 Live Dashboard</a>
</p>

---

## Business Context

Hoogland is a fictional Dutch outdoor retailer modelled on the A.S.Advanture/ Decathlon archetype. 54 stores across the Netherlands and a web shop, €379M net revenue for two fiscal years, 80K loyalty members, 620 SKUs, and two years of transactional data (2024–2025).

The problem is not the topline, it's what's hiding underneath it. Revenue has grown year on year, but management treats that growth as proof of health. It isn't. Beneath the surface, three structural issues are compounding unchecked:
Margin leakage without accountability. The promotional calendar runs continuously: uitverkoop, Black Friday, seasonal campaigns - but nobody measures whether these promotions create net value or simply shift demand forward at a lower margin. Revenue goes up; profitability goes down. The business celebrates the first number and ignores the second.

Capital trapped in the wrong places. The product catalogue has expanded over time, but nobody has asked which SKUs actually earn their shelf space. Slow-moving inventory accumulates across 54 stores, tying up working capital that could be reinvested in proven performers. Meanwhile, high-performing stores are under-allocated relative to their potential, while underperformers consume disproportionate resources. No diagnostic infrastructure. Data sits in disconnected CSV files such as sales, inventory, customers, weather, campaigns - with no governed warehouse connecting them. There is no single source of truth. Leadership decisions are based on topline revenue reports and gut feel, because nobody has built the analytical layer that answers: Which promotion actually made money? Which store deserves more investment? Where is capital being wasted?

This project was built to close that gap: a governed data warehouse, an interactive BI layer, and a statistically validated hypothesis portfolio that quantifies every finding in euros.

---

## Key Findings

> **Simulated data.** Hoogland is a fictional retailer and all data was generated with the scripts in `data_generator/`. Findings describe the simulation, not a real business.

| # | Hypothesis | Method | Result | Headline figure | Label |
|---|-----------|--------|--------|-----------------|-------|
| H1 | Promotions cost margin | Campaign margin rate vs overall average margin rate | 18 of 18 campaigns below average | **€40.5M** less margin on campaign sales than at the average rate | Observed finding |
| H2 | Store performance gap | Sales per m² vs store-type median | 25 of 54 physical stores below their type median | **€7.1M** a year revenue if they reached the median | Estimated opportunity |
| H3 | Online takes sales from stores | Correlation of monthly growth | No sign of cannibalisation | Both channels grew (online +3.5%, stores +2.8%) | Observed finding |
| H4 | Weather drives demand | OLS regression of category sales on temperature | Hiking/camping up, ski/winter down; apparel and footwear no link | **+€4.9M / −€3.1M** in a 5°C-warmer season | Scenario |
| H5 | Loyalty tiers separate valuable customers | RFM / CLV by tier and by decile | Rejected: tiers have the same average value | Top 10% of members worth **17.2×** the bottom 10% | Observed finding |
| H6 | Pareto SKU concentration | Unit concentration analysis | Confirmed | Slowest 50% of products sell **4.6%** of units | Observed finding |

**How to read the figures:** the €40.5M is a margin-rate gap, not a net loss: extra sales the campaigns created are not counted. The €7.1M and weather figures are revenue, not margin. The figures are not added into one total because they measure different things.

> **Correction (Dec 2026).** Earlier versions of this README reported "€40.5M margin destroyed" (tested with difference-in-differences), "€116M trapped in long-tail inventory" and a "€53.6M" total. The promotion analysis is a margin-rate comparison, not a difference-in-differences test. The €116M summed weekly stock values over 104 weeks instead of measuring stock held at one time (average stock is about €1.1M). The €53.6M added revenue, margin and scenario figures that cannot be summed. These figures are withdrawn.

---

## Architecture

The project follows a three-layer **dbt** architecture inside a single-file **DuckDB** warehouse (165 MB, zero infrastructure). Each layer has a clear contract: staging cleans, intermediate enriches, marts aggregate to business grain.

<p align="center">
  <img src="Data_Pipeline_Layers.png" alt="End-to-end data pipeline: CSVs → DuckDB → dbt staging/intermediate/marts → Power BI + Jupyter" width="90%" />
</p>

<p align="center"><em>End-to-end pipeline: 13 raw CSVs → DuckDB → 23 dbt models → 5 analytical marts → Power BI + Python</em></p>

```mermaid
graph LR
    subgraph Sources
        CSV[13 CSV files<br>2.3M rows]
    end

    subgraph DuckDB + dbt
        STG[Staging<br>13 models]
        INT[Intermediate<br>5 models]
        MART[Marts<br>5 tables]
    end

    subgraph Consumers
        PBI[Power BI<br>6 pages]
        JUP[Jupyter<br>6 hypotheses]
    end

    CSV -->|dbt seed| STG
    STG -->|clean, cast, rename| INT
    INT -->|join, enrich, compute| MART
    MART --> PBI
    MART --> JUP
```

### dbt Model Inventory

| Layer | Count | Role | Example |
|-------|-------|------|---------|
| Staging | 13 | Clean, cast, rename. Zero business logic. | `stg_fact_sales`, `stg_dim_store`, `stg_ext_weather_daily` |
| Intermediate | 5 | Join, enrich, compute. Business logic lives here. | `int_sales_enriched`, `int_customer_metrics`, `int_inventory_enriched` |
| Marts | 5 | One analytical table per business question. | `mart_store_performance`, `mart_promo_effectiveness`, `mart_customer_clv` |

### Five Marts and Their Grains

| Mart | Grain | Primary Consumer | Key Measures |
|------|-------|-----------------|--------------|
| `mart_store_performance` | store × day | Dashboard P1 + P2 | Revenue, margin, basket, transactions, rev/sqm |
| `mart_promo_effectiveness` | campaign | Dashboard P3 | Discount depth, margin impact, units lifted |
| `mart_customer_clv` | customer | Dashboard P4 | CLV, RFM scores, tenure, recency |
| `mart_inventory_health` | store × SKU × week | Dashboard P5 | Weeks of cover, stockout flag, est. lost revenue |
| `mart_weather_demand` | store × category × day | Dashboard P6 | Temperature bands, precipitation, weather sensitivity |

---

## Dashboard

**[View the live dashboard →](https://app.powerbi.com/view?r=eyJrIjoiYTg1Yzc5NTktY2M0Ny00NGQ1LWFhMjctZjE1NjI0YzEyODc3IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)**

Six Power BI pages, each connected to exactly **one mart** via the MotherDuck DuckDB connector. No cross-table joins - a deliberate architectural constraint that keeps each page self-contained, auditable, and performant.

A Calendar DAX table (2024–2025) provides TY/LY comparison across all pages with year-slicer interactivity.

### P1: Commercial Overview
<p align="center"><img src="screenshot/Commercial%20overview.png" alt="Commercial Overview dashboard" width="90%" /></p>

Five KPI cards (net revenue, margin %, avg basket, transactions, store count), TY vs LY trend line, revenue by region, revenue by archetype, and top 10 stores ranked by net revenue.

### P2: Store Performance
<p align="center"><img src="screenshot/Store%20Performance.png" alt="Store Performance dashboard" width="90%" /></p>

Revenue-per-sqm benchmarking across 54 physical stores. Shows the 25 stores below their store-type median sales per m² (estimated €7.1M a year revenue opportunity), by region and archetype.

### P3: Promo Effectiveness
<p align="center"><img src="screenshot/Promo%20Effective.png" alt="Promo Effectiveness dashboard" width="90%" /></p>

Campaign-level margin rate and discount depth against the overall average margin rate, for all 18 campaigns (€40.5M margin-rate gap; not a net loss).

### P4: Customer CLV
<p align="center"><img src="screenshot/Customer%20CLV.png" alt="Customer CLV dashboard" width="90%" /></p>

RFM segmentation and CLV distribution across 80K loyalty members. The two loyalty tiers have the same average value; the top 10% of members are worth 17.2× the bottom 10%.

### P5: Inventory Health
<p align="center"><img src="screenshot/Inventory%20Health.png" alt="Inventory Health dashboard" width="90%" /></p>

Weeks-of-cover heatmap by store and category, with stockout and overstock flags.

### P6: Weather Demand
<p align="center"><img src="screenshot/Weather%20Demand%20.png" alt="Weather Demand dashboard" width="90%" /></p>

Temperature-band revenue analysis with precipitation overlay for weather-sensitive categories.

---

## Hypotheses & Statistical Testing

Full methodology and results are in the [EDA notebook](hoogland.ipynb). Each hypothesis follows a structured consulting template: claim → method → statistical test → euro quantification → recommendation.

### H1: Promotions cost margin (Observed finding)
**Claim:** Promotions earn a lower margin rate than normal trading.
**Method:** Campaign margin gap = (campaign margin rate − overall average margin rate) × campaign gross revenue, summed over 18 campaigns. This is a comparison, not a causal test.
**Result:** All 18 campaigns ran below the average margin rate: **€40.5M** less margin than the same sales would have earned at the average rate (seasonal €19.5M, clearance €11.5M, Black Friday €5.5M, gifting €4.0M). This is not a net loss: sales that would not have happened without the promotion are not counted.
**Recommendation:** Before the next promotion calendar, test one clearance sale and one Black Friday event against a control group of comparable stores or products, and keep only formats that add net margin.
**Next step:** a difference-in-differences test against comparable non-promoted stores or weeks.

### H2: Store performance gap (Estimated opportunity)
**Claim:** Some stores sell much less per m² than similar stores.
**Method:** Sales per m² for each physical store against the median of its own store type (city centre, regional, suburban, outlet). Gap = (median − own sales per m²) × floor area × 365.
**Result:** 25 of 54 physical stores are below their type median. Bringing them up to the median is worth about **€7.1M** a year in revenue (not margin; assumes the gap can be closed at no extra cost). Amersfoort, Utrecht and Arnhem have the largest gaps.
**Recommendation:** Diagnose range, availability, staffing and footfall in the ten largest gaps before reallocating stock or space.

### H3: Online takes sales from stores (No evidence)
**Claim:** Online growth cannibalises physical store revenue.
**Method:** Correlation of monthly online and store growth.
**Result:** Both channels grew (online +3.5%, stores +2.8%) and online kept a 28% share. Monthly growth moves together, which fits shared seasonality rather than one channel taking from the other. The correlation itself is driven by seasonality, so it is weak evidence either way.
**Next step:** compare areas where online grew faster with areas where it did not.

### H4: Weather drives demand in some categories (Observed finding + Scenario)
**Claim:** Sales in weather-sensitive categories move with temperature.
**Method:** OLS regression of daily category sales on temperature.
**Result:** Daily sales rise with temperature for hiking (+€8,089 per °C) and camping, and fall for ski and winter (−€5,203 per °C). Lifestyle apparel and footwear show no significant link. Scenario: a season 5°C warmer than average over 120 days adds about **€4.9M** for hiking and costs about **€3.1M** for ski and winter (revenue).
**Recommendation:** Use weather forecasts in replenishment for hiking, camping and ski/winter only.

### H5: Loyalty tiers do not separate valuable customers (Observed finding)
**Claim:** The loyalty tiers identify the most valuable customers.
**Method:** RFM scoring and CLV (net revenue per member over two years) across 80K members, by tier and by decile.
**Result:** "Plus" and "Plus Premium" members have the same average value (€2,644 vs €2,659) and the same RFM scores. The real differences are within the base: the top 10% of members are worth **17.2×** the bottom 10% and generate 28% of customer value.
**Recommendation:** Base loyalty benefits on customer value (RFM / CLV decile) rather than the current tiers.

### H6: Half the range sells almost nothing (Observed finding)
**Claim:** A long tail of slow products takes space, stock and handling without contributing meaningful sales.
**Method:** Product-level unit concentration analysis (Pareto/80-20).
**Result:** The top 20% of products sell 82% of units; the slowest 50% (310 products) sell **4.6%**. Technical apparel holds most of the slow products.
**Recommendation:** Review the slow half of the range, starting with technical apparel: delist or stop reordering products that are slow in every store, unless they complete a range or serve a key customer group.

---

## Project Structure

```
Project-Hoogland-/
├── dbt_hoogland/                          # dbt project
│   ├── dbt_project.yml
│   ├── models/
│   │   ├── staging/                       # 13 stg_* models + _sources.yml
│   │   ├── intermediate/                  # 5 int_* models
│   │   └── marts/                         # 5 mart_* models
│   ├── seeds/                             # .gitkeep (CSVs excluded)
│   ├── snapshots/
│   └── tests/
├── data_generator/                        # Python scripts to generate synthetic data
├── screenshot/                            # 6 Power BI dashboard screenshots
├── hoogland.ipynb                         # EDA notebook — 6 hypotheses
├── Hoogland_Week1_Week2_Progress_Report.pdf
├── Hoogland_Final_Report.pdf
├── Project_Architecture.png               # High-level project architecture
├── Data_Pipeline_Layers.png               # End-to-end pipeline diagram
├── .gitignore
└── README.md
```

---

## Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Database | DuckDB (single file, 165 MB) | Zero infrastructure cost. Embeddable. Runs identically on any analyst's laptop - no server provisioning, no cloud spend for a diagnostic engagement. |
| Transformation | dbt-core + dbt-duckdb | Industry-standard transformation framework. Version-controlled SQL, built-in testing, automatic documentation. The same tooling a candidate would use at scale with Snowflake or BigQuery. |
| Three-layer architecture | staging → intermediate → marts | Separation of concerns. Staging handles ingestion contracts, intermediate owns business logic, marts serve consumers. Changes propagate cleanly. |
| One mart per dashboard page | Hard constraint | Eliminates cross-table joins in Power BI, prevents fan-trap and chasm-trap issues, and makes each page independently testable and auditable. |
| Python over Excel for EDA | scipy, statsmodels, pandas | Reproducible, version-controlled, peer-reviewable. Statistical tests (OLS, Pearson) require proper libraries - Excel cannot provide p-values or confidence intervals at this rigour. |
| Euro quantification | Every finding has a € number and a label | Decision-makers need magnitude to prioritise, and need to know whether a figure was observed, estimated or modelled as a scenario. Figures of different types are never added together. |

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Warehouse | DuckDB 0.10+ | Analytical database - single file, columnar, fast |
| Transformation | dbt-core + dbt-duckdb | SQL-based transformation framework |
| BI connector | MotherDuck `.mez` | Connects Power BI Desktop to DuckDB |
| Dashboard | Power BI Desktop | 6-page interactive dashboard with TY/LY measures |
| Analytics | Python 3.11, pandas, scipy, statsmodels | Hypothesis testing and statistical analysis |
| Visualisation | matplotlib, seaborn | EDA charts and statistical plots |
| Notebook | Jupyter | Reproducible analytical narrative |

---

## Sprint Timeline

| Week | Deliverable | Focus |
|------|------------|-------|
| 1 | Data warehouse foundation | Ingest 13 CSVs via `dbt seed`, build 13 staging models, establish reconciliation gates |
| 2 | Analytical marts | Build 5 intermediate + 5 mart models, validate baseline totals |
| 3 | Power BI dashboard | Connect via MotherDuck, build 6 pages (one per mart), Calendar DAX with TY/LY measures |
| 4 | EDA + reporting | Test 6 hypotheses in Jupyter, write consulting-grade progress and final reports |

---

## Baseline Figures

These totals were reconciled between raw CSVs, dbt models, and Power BI as a data quality gate:

| Metric | Value |
|--------|-------|
| Gross revenue | €393M |
| Net revenue | €379M |
| Gross margin | 45.35% |
| Average basket | €162 |
| Store count | 54 + web shop |
| Loyalty members | 80,000 |
| SKU count | 620 |
| Data period | Jan 2024 – Dec 2025 |

---

## Data Governance

- **Synthetic data only.** All 13 CSV source files were generated programmatically — no real customer, transaction, or commercial data is used. The data generator scripts are included in `data_generator/`.
- **No PII in the repository.** Customer IDs are synthetic hashes. No names, addresses, emails, or identifiable attributes exist in the dataset.
- **GDPR by design.** The warehouse architecture supports right-to-erasure at the customer grain — `mart_customer_clv` is keyed on `customer_id`, enabling targeted deletion without cascading rebuilds.
- **No automated dbt tests yet.** Totals were reconciled manually between source files, dbt and Power BI. Next step: dbt tests for keys, accepted values and reconciliation totals.
- **The `.duckdb` file (165 MB) is excluded from the repository** via `.gitignore`. To reproduce, run `dbt seed` followed by `dbt run` against the source CSVs.

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/HP85-NL/Project-Hoogland-.git
cd Project-Hoogland-

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# Install dependencies
pip install dbt-duckdb pandas numpy scipy statsmodels matplotlib seaborn jupyter

# Build the warehouse (requires source CSVs in dbt_hoogland/seeds/)
cd dbt_hoogland
dbt seed
dbt run

# Run the EDA notebook
cd ..
jupyter notebook hoogland.ipynb
```

---

## Reports

| Document | Description |
|----------|-------------|
| [Week 1–2 Progress Report](Hoogland_Week1_Week2_Progress_Report.pdf) | Situation, decisions, methodology, and rationale for the data warehouse build |
| [Final Report](Hoogland_Final_Report.pdf) | Full write-up with dashboards and all six hypotheses. *Corrected December 2026: a correction note on page 1 explains the withdrawn €116M, €53.6M and "margin destroyed" figures, which are corrected or marked in the text.* |

---

## About This Project

I have been working in the Dutch outdoor retail sector for over four years in different commercial and operational capacities. This domain knowledge, combined with an MBA specialisation in Data Analytics at Wittenborg University of Applied Sciences and hands-on freelance experience in the Netherlands data landscape, drove me to build this project. It is not as an academic exercise, but out of genuine curiosity about what the data in this industry actually reveals when you apply rigour to it.

The engagement mirrors the delivery standards expected by firms such as KPMG, EY, and BCG, and by in-house analytics teams at organisations like Booking.com, ING, ASML, and Ahold Delhaize.

---

<p align="center">
  <strong>Harshil Patel</strong><br>
  <a href="https://www.linkedin.com/in/harshil-patel-188b2274/">LinkedIn</a> · <a href="https://github.com/HP85-NL">GitHub</a>
</p>

# Apex Commerce — B2B SaaS Financial & Subscription Analytics

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop_&_Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-00758F?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Data Modeling](https://img.shields.io/badge/Architecture-Star_Schema-10B981?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)]()

An end-to-end B2B SaaS financial analytics case study analyzing recurring subscription revenue, MRR waterfalls, Net Revenue Retention (NRR), customer churn, and Professional Services billing productivity across 300+ customer accounts using Python and Power BI.

---

## 📌 Executive Summary & Key KPIs

| Key Performance Indicator | Metric Value | Business Meaning & Context |
| :--- | :---: | :--- |
| **Total ARR** | **€19.60M** | Active Annual Recurring Revenue compounding across cloud subscriptions |
| **Net Revenue Retention (NRR)** | **98.7%** | Expansion ARR partially offsetting Contraction & Churn |
| **Active Customers** | **265** | Net active enterprise, mid-market, and SMB paying accounts |
| **PS Revenue per Hour** | **€155.08** | Average professional services delivery billing rate |
| **New ARR Added** | **€21.76M** | High-velocity acquisition engine across core product families |
| **Expansion ARR** | **€3.31M** | Strong upsell/cross-sell adoption, led predominantly by SMBs |

---

## 📊 Business Context & Strategic Insights

### 1. ARR Waterfall & Growth Dynamics
* **The Acquisition Engine:** Apex Commerce demonstrated robust top-line ARR expansion driven by **€21.76M** in new customer acquisitions.
* **The Leaky Bucket:** Gains were counterbalanced by **€4.32M in Churn** and **€1.15M in Contraction**, holding overall NRR to **98.7%**. To reach best-in-class SaaS benchmarks (>110% NRR), customer retention strategies must take priority over pure acquisition.

### 2. Segment Analysis: SMB Expansion vs. Mid-Market Churn
* **SMB Upsell Engine:** The **SMB segment** generated the strongest absolute expansion (**€1.67M**), outpacing both Mid-market (€1.20M) and Enterprise (€433K). Standardized "land and expand" tiering is highly effective for smaller accounts.
* **Mid-Market Vulnerability:** Churn is severely concentrated in the **Mid-Market tier** (**€1.90M** lost ARR). Customer Success interventions, health-scoring triggers, and structured onboarding are urgently required here.

### 3. Professional Services (PS) Profitability
* **European Dominance:** Europe leads Professional Services revenue generation across all categories (>€6.6M in Consulting alone).
* **LATAM Optimization:** Latin America underperforms all territories (averaging €1.0M–€1.9M). Consulting generates universally higher margins than Integrations or Upgrades, indicating a strategic need to pivot resource allocation toward advisory services.

### 4. Trailing Data Lag Investigation
* Recorded subscription changes drop sharply in the trailing 3 months of the dataset (October–December 2025; from ~40/month down to 6 in December).
* **Analytical Finding:** Through rigorous validation against active subscription contracts, this pattern was confirmed as an extraction recording cutoff rather than an organic business collapse. It is transparently surfaced and annotated on dashboards rather than artificially filtered out.

---

## 🏗️ Data Architecture & Star Schema Model

The data pipeline adheres to Kimball dimensional modeling principles, separating transactional fact streams from clean master dimensions.

```
                              ┌──────────────────────────┐
                              │     customers_clean      │
                              │ ──────────────────────── │
                              │ Customer_ID (PK)         │
                              │ Customer_Name            │
                              │ Country, Region, Industry│
                              │ Segment (Ordered Cat)    │
                              └────────────┬─────────────┘
                                           │ 1
                                           │
                                           │ *
┌──────────────────────────┐  *        1 ┌─┴────────────────────────┐        1        * ┌──────────────────────────┐
│         DimDate          ├─────────────┤subscription_changes_clean├───────────────────┤   subscriptions_clean    │
│ ──────────────────────── │             │ ──────────────────────── │                   │ ──────────────────────── │
│ Date (PK)                │             │ Change_ID (PK)           │                   │ Subscription_ID (PK)     │
│ Year, Quarter, Month     │             │ Subscription_ID (FK)     │                   │ Customer_ID (FK)         │
│ YearMonth, DayOfWeek     │             │ Change_Date (Active Date)│                   │ Product_Family           │
│ IsWeekend, FiscalPeriod  │             │ Change_Type              │                   │ Monthly_Price, Status    │
└────────────┬─────────────┘             │ MRR_Change               │                   └──────────────────────────┘
             │ 1                         └──────────────────────────┘
             │
             │ * (Active on Start_Date / Inactive USERELATIONSHIP on End_Date)
┌────────────┴─────────────┐
│      projects_clean      │
│ ──────────────────────── │
│ Project_ID (PK)          │
│ Customer_ID (FK)         │
│ Project_Type, Status     │
│ Start_Date, End_Date     │
│ Hours_Logged, Total_Price│
└──────────────────────────┘
```

### Key DAX Measures
* **Total ARR:** `CALCULATE(SUM(subscription_changes_clean[MRR_Change]), FILTER(ALL(DimDate), DimDate[Date] <= MAX(DimDate[Date]))) * 12`
* **Net Revenue Retention (NRR):** Ending ARR compared against Beginning ARR adjusted for expansion, contraction, and cancellations over a 12-month trailing horizon.
* **Revenue per Hour:** `DIVIDE([Total Services Revenue], [Total Hours Logged], 0)`
* **Period-Specific Services Revenue:** Leverages `USERELATIONSHIP(projects_clean[End_Date], DimDate[Date])` to accurately recognize completed project billing.

---

## 🧹 Data Engineering & Cleansing Rigor (Python)

All preprocessing is encapsulated in [`code/prepare_data.ipynb`](code/prepare_data.ipynb):

1. **Identifier Coercion & Stripping:**
   * Cleansed floating-point anomalies (e.g. `100067.0`), leading `"C"` prefixes, and whitespace from `Customer_ID`.
2. **Duplicate Customer Entity Resolution:**
   * Detected **30 duplicate ID pairs (60 rows)**.
   * Compared entity names across pairs: 27 pairs had exact matches, while 3 differed only by legal-entity suffixes (`Vertex Industrial BV` vs. `Vertex Industrial B.V.`).
   * Merged duplicate rows deterministically using populated `Region` first and longest string name as tiebreaker.
   * Audited and flagged **17 name collisions** (distinct legal entities in separate countries sharing names, such as *Atlas Wholesale S.A.* in Singapore and Canada).
3. **Missing Value Imputation:**
   * Imputed missing `Region` entries (32 records) using the statistical mode of the respective `Country`.
   * Assigned `"Unknown"` to unresolvable `Industry` records (5 instances).
4. **Ordered Categorical Typing:**
   * Formatted customer `Segment` as an ordered categorical (`SMB` → `Mid-market` → `Enterprise`) guaranteeing correct sorting in visual hierarchies.

---

## 📁 Repository Structure

```
saas-revenue-analytics/
├── data/                                 # Raw source tables (CSV)
│   ├── customers.csv
│   ├── subscriptions.csv
│   ├── subscription_changes.csv
│   └── projects.csv
├── output/                               # Model-ready cleansed datasets (CSV)
│   ├── customers_clean.csv
│   ├── subscriptions_clean.csv
│   ├── subscription_changes_clean.csv
│   └── projects_clean.csv
├── code/                                 # Python ETL pipeline
│   ├── prepare_data.ipynb                # End-to-end data profiling & cleaning
│   └── requirements.txt                  # Python dependencies
├── documentation/                        # Technical & business documentation
│   ├── README.md                         # Reproduction & environment guide
│   ├── DATA_DICTIONARY.md                # Schema definitions & descriptions
│   ├── assumptions_and_data_quality.md   # Data quality log & evidence
│   └── transformation_summary.md         # Data pipeline transformation steps
├── powerbi/                              # Power BI semantic model & report
│   └── Apex_Commerce_SaaS_Analytics.pbix # Interactive dashboard file
├── executive_summary/                    # Strategic business takeaways
│   └── executive_summary.md              # 1-page executive memo
└── presentation/                         # Stakeholder walkthrough deck
    └── Apex_Commerce_Executive_Presentation.html  # Interactive Reveal.js slide deck
```

---

## 🚀 How to Run & Reproduce

### 1. Python ETL Pipeline
```bash
# Clone the repository
git clone https://github.com/Mahmoud-Elmahdy/saas-revenue-analytics.git
cd saas-revenue-analytics

# Install dependencies
pip install -r code/requirements.txt

# Run the cleaning notebook
# Execute code/prepare_data.ipynb (Restart & Run All)
```

### 2. Power BI Dashboard Setup
1. Open [`powerbi/Apex_Commerce_SaaS_Analytics.pbix`](powerbi/Apex_Commerce_SaaS_Analytics.pbix) in Power BI Desktop.
2. In the Home ribbon, click **Transform Data** > **Edit Parameters**.
3. Update **`OutputFolderPath`** to point to your local absolute path of the `output/` folder (e.g. `C:\Projects\saas-revenue-analytics\output\`). *Remember to include the trailing slash.*
4. Click **Close & Apply**.

### 3. Executive Presentation
Open [`presentation/Apex_Commerce_Executive_Presentation.html`](presentation/Apex_Commerce_Executive_Presentation.html) in any modern web browser to view the interactive presentation deck (built with Reveal.js).

---

## 👤 Author
**Mahmoud Elmahdy**  
*Senior Data Analyst / BI Engineer*  
* [LinkedIn](https://www.linkedin.com/in/mahmoud-elmahdy/) • [Portfolio](https://mahmoud-elmahdy.github.io)

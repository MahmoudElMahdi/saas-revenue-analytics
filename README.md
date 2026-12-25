<p align="center">
  <img src="assets/apex_commerce_logo_transparent.png" alt="Apex Commerce" width="320" />
</p>

# Apex Commerce — B2B SaaS Financial & Subscription Analytics
🚀 **[Launch Live Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNTBiNWVkM2QtMTUwZi00ZjlhLTg0NzgtMTNiOWFlNTUzMWI1IiwidCI6IjFjMDczMzM0LWM0M2QtNGY2NC1hZjY1LWI3MmM2Y2UwMGI0MCJ9)**

[![Power BI](https://img.shields.io/badge/Power_BI-PBIP_&_Semantic_Model-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-00758F?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Data Modeling](https://img.shields.io/badge/Architecture-Dual--Fact_Star_Schema-10B981?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)]()

An end-to-end B2B SaaS financial analytics case study analyzing recurring subscription revenue, MRR/ARR waterfalls, Net Revenue Retention (NRR), customer churn, and Professional Services billing productivity across 300 customer accounts using Python and a Kimball Dual-Fact Star Schema in Power BI.

---

## 📌 Executive Summary & Key KPIs

| Key Performance Indicator | Metric Value | Business Meaning & Context |
| :--- | :---: | :--- |
| **Total ARR (2025-12)** | **€19.60M** | Active Annual Recurring Revenue (`€19,595,400`) compounding across cloud subscriptions |
| **Latest NRR / GRR (2025-12)** | **98.7%** | Net & Gross Revenue Retention (`98.66%`) in the latest reporting month |
| **Active Customers (2025-12)** | **265** | Net active paying accounts (out of **300** total customers; **407** active subscriptions with `Ending_MRR > 0`) |
| **PS Revenue per Hour** | **€155.08** / **€151.83** | Latest Start-Date month (`2025-12`: **€155.08/hr**); overall PS portfolio average (**€151.83/hr** across 486,714 hrs) |
| **New ARR Added** | **€21.76M** | High-velocity acquisition engine (`€21,759,000`) across 498 subscriptions |
| **Expansion ARR** | **€3.31M** | Upsell/cross-sell adoption (`€3,313,200`), led predominantly by SMBs (`€1.68M`) |

---

## 📊 Business Context & Strategic Insights

### 1. ARR Waterfall & Growth Dynamics
* **The Acquisition Engine:** Apex Commerce demonstrated strong top-line ARR growth driven by **€21.76M** (`€21,759,000`) in new customer acquisitions and **€3.31M** (`€3,313,200`) in expansion.
* **The Leaky Bucket:** Gains were counterbalanced by **€4.33M** (`-€4,325,400`) in Churn and **€1.15M** (`-€1,151,400`) in Contraction, landing overall ending ARR at **€19.60M** (`€19,595,400`) and latest-month NRR at **98.7%**. To reach best-in-class SaaS benchmarks (>110% NRR), retention must be prioritized alongside acquisition.

### 2. Segment Analysis: SMB Expansion vs. Mid-Market Churn
* **SMB Upsell Engine:** The **SMB segment** generated the strongest absolute expansion (**€1.68M** / `€1,675,200`), outpacing both Mid-market (**€1.20M** / `€1,204,800`) and Enterprise (**€433K** / `€433,200`). Standardized "land and expand" tiering is highly effective for smaller accounts.
* **Mid-Market Vulnerability:** Churn is most severely concentrated in the **Mid-market tier** (**€1.91M** / `-€1,906,200` lost ARR), followed by SMB (**€1.41M** / `-€1,410,000`) and Enterprise (**€1.01M** / `-€1,009,200`). Customer Success interventions, health-scoring triggers, and structured onboarding are urgently required in the Mid-market segment.

### 3. Professional Services (PS) Profitability
* **European Dominance:** **Europe** leads Professional Services revenue generation across all categories (**€25.49M** total; **€6.67M** in Consulting alone), followed by **North America** (**€18.28M**).
* **LATAM Optimization:** **Latin America** underperforms all territories (**€7.39M** total, averaging €1.03M–€1.90M across project types). **Consulting** (**€16.57M**) and **Training** (**€15.73M**) lead overall PS revenue, while **Implementation** (**€13.34M**) and **Upgrade** (**€13.88M**) trail, indicating an opportunity to optimize mix toward higher-value advisory engagements.

### 4. Trailing Data Lag Investigation
* Recorded subscription changes drop sharply in the trailing two months of the dataset (**November 2025:** 18 events; **December 2025:** 6 events vs. ~35–50/month prior average).
* **Analytical Finding:** Validated against active subscription contracts, this pattern reflects a source-system extraction/recording lag rather than an organic business collapse. It is transparently surfaced and annotated on dashboards rather than artificially filtered out.

---

## 🏗️ Data Architecture & Kimball Dual-Fact Star Schema

The data pipeline implements a **Kimball Dual-Fact SaaS Star Schema** in Python (`code/prepare_data.ipynb`), separating point-in-time balance snapshots from discrete transaction movements and conformed dimensions—eliminating snowflake joins and the static `Status` dimension trap:

```
                       ┌─────────────────────────────────────────┐
                       │               Dim_Customer              │
                       │ ─────────────────────────────────────── │
                       │ Customer_Key (PK)                       │
                       │ Customer_Name, Region, Country, Industry│
                       │ Segment, Segment_Sort (1=SMB..3=Ent)    │
                       │ Go_Live_Date, First_Subscription_Date   │
                       │ Cohort_Month, Cohort_Year               │
                       └───────────┬─────────────────┬───────────┘
                                   │ 1               │ 1
                                   │                 │
                                   │ *               │ *
┌──────────────────┐  1          * │                 │ *          1 ┌──────────────────┐
│  DimDate (DAX)   ├───────────────┼─────────────────┼──────────────┤   Dim_Product    │
│ ──────────────── │               │                 │              │ ──────────────── │
│ Date (PK)        │               │                 │              │ Product_Key (PK) │
│ Year, Quarter    │               │                 │              │ Product_Family   │
│ Month Name       │               │                 │              │ Product_Category │
│ Year Month       │               │                 │              │ Revenue_Stream   │
└────────┬─────────┘               │                 │              └────────┬─────────┘
         │ 1                       │                 │                       │ 1
         ├─────────────────────────┼─────────────────┼───────────────────────┤
         │                         │                 │                       │
         │ *                       │ *               │ *                     │ *
┌────────┴─────────────────────────┴─────────┐     ┌─┴───────────────────────┴────────┐
│         Fact_MRR_Movements (Delta)         │     │     Fact_MRR_Monthly_Snapshot    │
│ ────────────────────────────────────────── │     │ ──────────────────────────────── │
│ Movement_Key (PK)                          │     │ Snapshot_Date (FK -> DimDate)    │
│ Date (FK -> DimDate)                       │     │ YearMonth                        │
│ Customer_Key (FK -> Dim_Customer)          │     │ Subscription_ID                  │
│ Product_Key (FK -> Dim_Product)            │     │ Customer_Key (FK -> Dim_Customer)│
│ Subscription_ID                            │     │ Product_Key (FK -> Dim_Product)  │
│ Change_Type, Reason, Billing_Frequency     │     │ Billing_Frequency                │
│ MRR_Amount_EUR, ARR_Amount_EUR             │     │ Beginning_MRR .. Ending_ARR      │
└────────────────────────────────────┬───────┘     │ Is_Active_Subscription (Bool)    │
                                   │ 1             └──────────────────────────────────┘
                                   │ *
                    ┌──────────────┴──────────────────────────┐
                    │               Fact_Projects             │
                    │ ─────────────────────────────────────── │
                    │ Project_Key (PK)                        │
                    │ Customer_Key (FK -> Dim_Customer)       │
                    │ Project_Type, Status                    │
                    │ Start_Date (FK -> DimDate, Active)      │
                    │ End_Date (FK -> DimDate, Inactive)      │
                    │ Total_Revenue_EUR, Total_Hours          │
                    └─────────────────────────────────────────┘
```

### Key DAX Measures
* **Total ARR (Semi-Additive Snapshot):** Anchored to `MAX(Fact_MRR_Monthly_Snapshot[Snapshot_Date])` so Month, Quarter, Year, and overall KPI cards never double-count balances across months.
* **ARR Waterfall (`New ARR`, `Expansion ARR`, `Contraction ARR`, `Churn ARR`, `Net New ARR`):** Aggregated directly from `Fact_MRR_Movements[ARR_Amount_EUR]`.
* **Active Customers:** Evaluated directly from `Fact_MRR_Monthly_Snapshot` where `Is_Active_Subscription = TRUE()` at `MAX(Snapshot_Date)` (reconciling exactly to **265** active paying customers in `2025-12`).
* **Net Revenue Retention (NRR) & Gross Revenue Retention (GRR):** Compares retained + expanded ARR against prior-period `Starting ARR` (`DATEADD(DimDate[Date], -1, MONTH)`).
* **Recognized Services Revenue:** Uses `USERELATIONSHIP('DimDate'[Date], 'Fact_Projects'[End_Date])` to recognize project revenue upon completion while tracking delivery hours on `Start_Date`.

---

## 🧹 Data Engineering & Cleansing Rigor (Python)

All preprocessing and dimensional modeling is encapsulated in [`code/prepare_data.ipynb`](code/prepare_data.ipynb):

1. **Identifier Coercion & Shared Helpers:**
   * `clean_customer_id()` strips whitespace, leading `"C"` prefixes, and decimals before coercing to integer across `customers`, `subscriptions`, and `projects`.
2. **Format-Aware Mixed Date Parsing (`parse_mixed_dates()`):**
   * Explicitly separates ISO (`YYYY-MM-DD`) strings from slash-delimited (`DD/MM/YYYY`, with `MM/DD/YYYY` fallback) strings, preventing pandas `dayfirst=True` from inverting ISO dates (`YYYY-DD-MM`) and eliminating all 27 subscription and 146 project date inversions.
3. **Duplicate Customer Entity Resolution:**
   * Detected **30 duplicate ID pairs (60 rows)** after normalizing `Customer_ID` (27 exact name matches, 3 legal-suffix variations). Merged deterministically via populated `Region` first and longest name as tiebreaker.
   * Flagged **17 shared display names (35 rows)** belonging to distinct legal entities across countries.
4. **Semantic Alignment & Edge-Case Audits:**
   * Merged `Cancellation` into `Churn` (`87` clean Churn events) after verifying identical reason distributions and MRR-to-zero behavior.
   * Isolated **5 orphan change events** (`SUB-UNKNOWN-*`, `€2,250.00` MRR) from `changes_clean` while documenting their impact.
   * Audited **4 subscriptions** (`SUB-00309`, `SUB-00366`, `SUB-00147`, `SUB-00362`) marked `Active` in the source contracts table that contracted to `<= €0` MRR, proving why `Is_Active_Subscription = (Ending_MRR > 0)` in the periodic snapshot is required over static status flags.
5. **Reconciliations & Automated Gates:**
   * Verified **0.00% variance** between `subscriptions.Initial_MRR_EUR` and `New` events (`€1,813,250.00` across all 498 contracts, matching both MRR and `Start_Date`).
   * Verified **0.00% variance** between `Fact_MRR_Movements` net ARR and `Fact_MRR_Monthly_Snapshot` cutoff ARR (`€19,595,400.00`) plus month-over-month roll-forward continuity across all `9,985` snapshot rows.

---

## 📁 Repository Structure

```
saas-revenue-analytics/
├── assets/                                      # Apex Commerce brand logos & icons (PNG/SVG)
│   ├── apex_commerce_logo_transparent.png
│   ├── apex_commerce_logo.png
│   ├── apex_commerce_logo.svg
│   ├── apex_commerce_icon.png
│   └── apex_commerce_icon.svg
├── data/                                        # Raw source tables (CSV)
│   ├── customers.csv
│   ├── subscriptions.csv
│   ├── subscription_changes.csv
│   └── projects.csv
├── output/                                      # Model-ready Star Schema CSVs (loaded into Power BI)
│   ├── Dim_Customer.csv                         # 300 rows x 11 cols (with Cohorts & Segment_Sort)
│   ├── Dim_Product.csv                          # 4 rows x 4 cols
│   ├── Fact_MRR_Movements.csv                   # 1,263 rows x 10 cols
│   ├── Fact_MRR_Monthly_Snapshot.csv            # 9,985 rows x 14 cols
│   └── Fact_Projects.csv                        # 1,200 rows x 8 cols
├── code/                                        # Python ETL & Star Schema pipeline
│   ├── prepare_data.ipynb                       # Profiling, cleaning, validation & Star Schema build
│   └── requirements.txt                         # Python dependencies
├── documentation/                               # Technical & business documentation
│   ├── README.md                                # Reproduction & environment guide
│   ├── DATA_DICTIONARY.md                       # Raw & Star Schema definitions
│   ├── assumptions_and_data_quality.md          # Data quality log & evidence
│   └── transformation_summary.md                # End-to-end transformation steps
├── powerbi/                                     # Power BI Project (PBIP) & report
│   ├── Apex_Commerce_SaaS_Analytics.pbip        # Power BI Project entry point
│   ├── Apex_Commerce_SaaS_Analytics.SemanticModel/
│   ├── Apex_Commerce_SaaS_Analytics.Report/
│   └── Apex_Commerce_SaaS_Analytics.pbix
├── executive_summary/                           # Strategic business takeaways
│   └── executive_summary.md                     # Executive memo
└── presentation/                                # Stakeholder walkthrough deck
    └── Apex_Commerce_Executive_Presentation.html
```

---

## 🚀 How to Run & Reproduce

### 1. Python ETL & Star Schema Pipeline
```bash
git clone https://github.com/Mahmoud-Elmahdy/saas-revenue-analytics.git
cd saas-revenue-analytics

pip install -r code/requirements.txt

# Open code/prepare_data.ipynb and run Restart & Run All
```

### 2. Power BI Dashboard Setup
1. Open [`powerbi/Apex_Commerce_SaaS_Analytics.pbip`](powerbi/Apex_Commerce_SaaS_Analytics.pbip) in Power BI Desktop.
2. In the Home ribbon, click **Transform Data** > **Edit Parameters**.
3. Update **`OutputFolderPath`** to point to your local absolute path of the `output/` folder (e.g. `C:\Projects\saas-revenue-analytics\output\`). *Include the trailing backslash `\`.*
4. Click **Close & Apply**, then **Refresh**.

### 3. Portfolio Presentation
Open [`presentation/Apex_Commerce_Executive_Presentation.html`](presentation/Apex_Commerce_Executive_Presentation.html) in any modern web browser to view the interactive portfolio case study deck (keyboard navigation, light/dark themes, interactive SVG charts, and print-to-PDF support).

---

## 👤 Author
**Mahmoud Elmahdy**  
* Data Analyst / BI Developer*  
* [LinkedIn](https://www.linkedin.com/in/mahmoud-elmahdy/) • [Portfolio](https://mahmoud-elmahdy.vercel.app/)

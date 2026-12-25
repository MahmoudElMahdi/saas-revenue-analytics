# Transformation Summary

Technical step-by-step summary of the pipeline from raw CSVs to the Kimball Dual-Fact Star Schema and Power BI semantic model. For judgment calls and evidence, see `assumptions_and_data_quality.md`.

## Pipeline Standard Flow

Every source table in `code/prepare_data.ipynb` follows:
**Load → Profile → Standardize/Clean → Deduplicate → Validate → Export**, followed by **Cross-Table Validation** and **Star Schema Construction**.

Shared helpers defined in Section 1.1:
- `profile_dataframe()`: non-null counts, unique counts, duplicates, nulls, and dtypes (with graceful fallback if `matplotlib` is not installed).
- `clean_customer_id()`: strips whitespace and `"C"` prefixes and coerces to integer.
- `parse_mixed_dates()`: parses ISO `YYYY-MM-DD` separately from `DD/MM/YYYY` (with `MM/DD/YYYY` fallback) so `dayfirst=True` never inverts ISO dates.

---

## Part A — Python Data Preparation & Star Schema Build (`code/prepare_data.ipynb`)

### 1. Source Cleansing & Standardization (In-Memory DataFrames)
- **Customers (330 → 300 rows):** Normalized `Customer_ID`, title-cased uppercase names, parsed `Go_Live_Date`, merged 30 duplicate ID pairs deterministically, flagged 17 shared names across distinct IDs, imputed `Region` (country mode) and `Industry` (`"Unknown"`), and enforced ordered `Segment` (`SMB` → `Mid-market` → `Enterprise`).
- **Subscriptions (510 → 498 rows):** Normalized `Customer_ID`, title-cased `Status`/`Billing_Frequency`/`Product_Family`, parsed `Start_Date`/`End_Date`, dropped 12 exact-duplicate pairs, and passed strict status-to-date and `End_Date >= Start_Date` gates.
- **Subscription Changes (1,293 → 1,263 rows):** Standardized strings, merged `Cancellation` into `Churn`, parsed `Change_Date`, dropped 25 exact-duplicate pairs, excluded and quantified 5 `SUB-UNKNOWN-*` orphan rows (`€2,250.00` MRR), and verified all quality gates.
- **Projects (1,215 → 1,200 rows):** Normalized `Customer_ID`, collapsed 12 status casing variants into 4 clean statuses, parsed `Start_Date`/`End_Date` (`0` nulls, `0` inversions), imputed 49 missing `Region` values from customers, and dropped 15 exact-duplicate pairs.

### 2. Cross-Table Validation & Contract Audit (Section 5)
- Verified 100% referential integrity across all foreign keys.
- Reconciled `subscriptions.Initial_MRR_EUR` vs. `New` movements: exact **€1,813,250.00** match (`€0.00` variance) and 100% subscription-level match on both `Initial_MRR_EUR` and `Start_Date` across all 498 contracts.
- Audited and surfaced **4 subscriptions** labeled `'Active'` with `<= €0` net MRR (`SUB-00309`, `SUB-00366`, `SUB-00147`, `SUB-00362`).

### 3. Kimball Dual-Fact Star Schema Build (Section 6)
- **`Dim_Customer.csv` (300 × 11):** Enriched customer master with `Customer_Key`, `First_Subscription_Date`, `Cohort_Month`, `Cohort_Year`, and physical `Segment_Sort` (`1`/`2`/`3`).
- **`Dim_Product.csv` (4 × 4):** Conformed commercial product catalog (`Product_Key`, `Product_Family`, `Product_Category`, `Revenue_Stream`).
- **`Fact_MRR_Movements.csv` (1,263 × 10):** Pure transaction delta fact table (`Movement_Key`, `Date`, `Customer_Key`, `Product_Key`, `Subscription_ID`, `Change_Type`, `Reason`, `Billing_Frequency`, `MRR_Amount_EUR`, `ARR_Amount_EUR`), validated with strict sign-convention assertions.
- **`Fact_MRR_Monthly_Snapshot.csv` (9,985 × 14):** Periodic month-end balance snapshot (`2023-01` – `2025-12`) computing `Beginning_MRR`, monthly component columns, `Ending_MRR`, `Ending_ARR`, and `Is_Active_Subscription` (`Ending_MRR > 0`), preserving `SUB-00161`'s reactivation and reconciling month-over-month continuity across all 9,985 rows.
- **`Fact_Projects.csv` (1,200 × 8):** Clean project fact stripping redundant `Region` so geography filters uniformly from `Dim_Customer`.
- **5 Automated Star Schema Gates:** Passed PK uniqueness, 100% FK referential integrity, `€19,595,400.00` ARR reconciliation (`€0.00` variance), **265** active customer count reconciliation, and 100% snapshot roll-forward continuity.

---

## Part B — Power BI Semantic Model (`Apex_Commerce_SaaS_Analytics.pbip`)

**Load method:** Power Query (`M`) uses the `OutputFolderPath` parameter strictly to connect, promote headers, and set column types on the 5 Star Schema CSVs—zero transformations or business logic in Power Query.

### Relationships (Pure 1:* Single-Direction Star Schema)
- `Dim_Customer[Customer_Key]` (1) → (*) `Fact_MRR_Movements`, `Fact_MRR_Monthly_Snapshot`, `Fact_Projects` (Active).
- `Dim_Product[Product_Key]` (1) → (*) `Fact_MRR_Movements`, `Fact_MRR_Monthly_Snapshot` (Active).
- `DimDate[Date]` (1) → (*) `Fact_MRR_Movements[Date]` (Active), `Fact_MRR_Monthly_Snapshot[Snapshot_Date]` (Active), `Fact_Projects[Start_Date]` (Active), `Fact_Projects[End_Date]` (Inactive, invoked via `USERELATIONSHIP`).

### Key Measure Groups
- **`RR_Measures`:** Movement measures (`New ARR`, `Expansion ARR`, `Contraction ARR`, `Churn ARR`, `Net New ARR`, `MRR Change`, `ARR Change`) read from `Fact_MRR_Movements`; balance measures (`Total ARR`, `Starting ARR`) read semi-additively from `Fact_MRR_Monthly_Snapshot` anchored to `MAX(Snapshot_Date)`; plus `GRR`, `NRR`, `ARPU`, and `Latest`/`MoM`/`YoY` variants.
- **`Customers_Measures`:** `Active Customers` counts distinct `Customer_Key` in `Fact_MRR_Monthly_Snapshot` where `Is_Active_Subscription = TRUE()` at `MAX(Snapshot_Date)`; `Total Customers` counts `Dim_Customer` with `First_Subscription_Date <= MAX(DimDate[Date])`.
- **`Project_Measures`:** `Total Hours`, `Total Services Revenue`, `Revenue per Hour`, `Total Projects`, `AVG Rev`, and `Recognized Services Revenue` (`USERELATIONSHIP` on `Fact_Projects[End_Date]`).

### Report Pages
1. **Executive** — KPI cards, `Major Revenue Drivers` matrix (switchable via `Segmentation`), Churn/Contraction by segment, Churn Reason stacked breakdown, and MRR/ARR trend.
2. **Rev Metrics** — ARR/GRR/Churn KPI cards, ARR-components waterfall, monthly component trends, Net New ARR trend, and GRR/NRR trends.
3. **Customers** — Active/Total Customer KPI cards, growth curve, breakdowns by Segment/Region/Industry (switchable via `Active-Total-Customers`), and Top 10 Customers by NRR.
4. **Projects** — Recognized Revenue/Hours/Revenue-per-Hour/AVG Rev cards, project trends, status donut, and Revenue + Rev/Hr combo chart (switchable via `ProjectType & Region`).
5. **Revenue Breakdown (Drillthrough)** — Detailed monthly ARR bridge table by `Segment`.

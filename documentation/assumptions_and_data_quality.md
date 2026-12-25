# Assumptions and Data Quality

This document records every judgment call made while preparing the data,
the exact evidence behind it, and what remains open — organized by
source table and dimensional model layer. Figures below are taken directly
from the final `code/prepare_data.ipynb` execution.

---

## Format-Aware Date Parsing (`parse_mixed_dates()`)

Mixed-format date strings appeared across all four source tables (`YYYY-MM-DD` ISO strings alongside `DD/MM/YYYY` and, in `customers.csv`, `MM/DD/YYYY` slash strings).

* **Pitfall avoided:** Using `pd.to_datetime(..., format='mixed', dayfirst=True)` in pandas causes `YYYY-MM-DD` ISO strings with `day <= 12` (such as `2025-11-01` or `2025-12-01`) to be misparsed as `YYYY-DD-MM` (`2025-01-11`, `2025-01-12`). In our earlier audit, this caused 27 inverted subscription end dates, 146 inverted project end dates, 93 `Start_Date` vs. `Change_Date` mismatches, and an artificial January 2025 event spike (`223` events vs. `42` actual).
* **Resolution:** Implemented `parse_mixed_dates()`, which explicitly parses `YYYY-MM-DD` strings with `format='%Y-%m-%d'` and slash strings with `format='%d/%m/%Y'` (falling back to `format='%m/%d/%Y'` only when day > 12 in `customers.csv`). After applying this fix, **0** inverted dates and **0** `Start_Date != Change_Date` mismatches remain across all tables.

---

## customers.csv (330 raw rows → 300 clean rows → `Dim_Customer`)

**Identifier formatting.** `Customer_ID` appeared with leading/trailing whitespace, a leading `"C"` prefix, and floating-point artifacts (e.g. `100067.0`). Fixed via shared `clean_customer_id()`.

**Duplicate records — verified, not assumed.** Normalizing `Customer_ID` revealed **30 duplicate ID pairs (60 rows)** that were not visible in raw formatting:
- **27 of 30 pairs** had identical names.
- **3 of 30 pairs** differed only by legal-entity suffix (`Vertex Industrial BV` vs. `Vertex Industrial B.V.`; `Apex Manufacturing` vs. `Apex Manufacturing LLC`; `Atlas Components` vs. `Atlas Components S.A.`), with matching `Country` and `Region`.
- **Merge rule:** Retained the row with a populated `Region` first, then the longest `Customer_Name` as tiebreaker.

**Flagged shared names across distinct IDs:** 17 customer names appear across 35 rows with genuinely different `Customer_ID` values and countries (e.g., `"Atlas Wholesale S.A."` in Singapore and Canada). Kept separate as distinct customer entities.

**Missing values & enrichment:**
- `Region` (32 rows missing): imputed using mode by `Country`.
- `Industry` (5 rows missing): imputed as `"Unknown"`.
- `Dim_Customer` enrichment: added `First_Subscription_Date`, `Cohort_Month`, `Cohort_Year`, and physical `Segment_Sort` (`SMB` = `1`, `Mid-market` = `2`, `Enterprise` = `3`) so Power BI sorts `Segment` cleanly without a DAX calculated-column circular dependency.

---

## subscriptions.csv (510 raw rows → 498 clean rows)

**Categorical labels.** Standardized `Status` (`Active`: 411, `Churned`: 55, `Cancelled`: 32), `Billing_Frequency` (`Monthly`: 256, `Annual`: 242), and `Product_Family` (`Add-On`: 136, `Apex Commerce Cloud`: 135, `Support Plus`: 115, `Integration`: 112) to Title Case.

**Duplicate rows (12 pairs / 24 rows).** Verified 100% identical across every column before dropping.

**Date & status integrity gates (all passed with 0 violations):**
- Zero `End_Date < Start_Date`.
- Zero `Active` subscriptions with a non-null `End_Date`.
- Zero `Churned`/`Cancelled` subscriptions with a null `End_Date`.

---

## subscription_changes.csv (1,293 raw rows → 1,263 clean rows → `Fact_MRR_Movements` & `Fact_MRR_Monthly_Snapshot`)

**Change_Type standardization & Churn/Cancellation merge.** Merged `Cancellation` (32 rows) into `Churn` (57 rows → **89 pre-dedup / 87 clean Churn rows**) after confirming both share identical `Reason` values and zero out subscription MRR identically. Canonical `Change_Type` values: `New` (498), `Expansion` (460), `Contraction` (218), `Churn` (87).

**Duplicate rows (25 pairs / 50 rows).** Verified 100% identical across all columns (`50 = 50`) before dropping.

**Orphan records (5 rows).** Excluded 5 `SUB-UNKNOWN-*` rows (`Reason = "Source-System Mismatch"`, totaling **€2,250.00 MRR**) from `changes_clean` while keeping `orphan_changes` in memory for auditability.

**Granular MRR & Date Reconciliation (0.00% variance):**
- Portfolio `Initial_MRR_EUR` vs. `New` movements: **€1,813,250.00** on both sides (`€0.00` variance).
- Row-by-row contract audit: all **498 subscriptions** match both their initial `New` MRR amount and `Start_Date` (`0` discrepancies).

**Contract Lifecycle vs. Static Status Edge Cases:**
- **4 `'Active'` contracts at `<= €0` MRR:** Three subscriptions (`SUB-00309`, `SUB-00366`, `SUB-00147`) contracted down to **€0.00**, and one (`SUB-00362`) contracted to **-€100.00** (`2025-03`) despite still carrying `Status = "Active"` in `subscriptions.csv`.
- **Zero-to-positive reactivation (`SUB-00161`):** Contracted to `€0.00` in `2024-09` (`500 -> -400 -> -100`) and expanded `+€250` in `2025-03`.
- **Resolution:** Built `Fact_MRR_Monthly_Snapshot` continuously from each contract's inception through `2025-12`, computing `Is_Active_Subscription = (Ending_MRR > 0)` dynamically. This reconciles cutoff active customers at **265** and active subscriptions at **407** (vs. 411 labeled `Active` in the contract master).

**Trailing recording lag (November–December 2025).** Event volume drops from ~35–50/month through October 2025 (`33` events) to **18** in November 2025 and **6** in December 2025. Kept visible and annotated on dashboards as an extraction cutoff lag rather than silently filtered out.

---

## projects.csv (1,215 raw rows → 1,200 clean rows → `Fact_Projects`)

**Status standardization & Region imputation.** Collapsed 12 casing variants into `{Completed: 997, In Progress: 110, On Hold: 52, Cancelled: 41}`. Imputed 49 missing `Region` values via `Customer_ID` lookup, then stripped `Region` from `Fact_Projects` so `Dim_Customer[Region]` acts as the single conformed geography dimension.

**Duplicate rows (15 pairs / 30 rows).** Verified 100% identical across all columns before dropping.

**Dates & Revenue recognition.** Zero nulls (`0 NaT`) in `End_Date`; `In Progress` projects carry scheduled completion dates into `2026-01` – `2026-05`, and **0** projects have `End_Date < Start_Date`. `Start_Date` anchors delivery effort (`Total Hours`, `Total Projects`) while `End_Date` anchors `Recognized Services Revenue` via `USERELATIONSHIP`.

---

## Cross-table & Star Schema Reconciliation

| Table | Raw / Input | Output Rows | Dropped / Notes |
|---|---|---|---|
| `customers` → `Dim_Customer` | 330 | 300 | 30 duplicate ID pairs merged |
| `subscriptions` | 510 | 498 | 12 exact-duplicate pairs dropped (feeds movements & snapshot) |
| `subscription_changes` → `Fact_MRR_Movements` | 1,293 | 1,263 | 25 exact-duplicate pairs + 5 orphan rows excluded |
| `Fact_MRR_Monthly_Snapshot` | — | 9,985 | Subscription-month EOM snapshots (`2023-01` – `2025-12`) |
| `projects` → `Fact_Projects` | 1,215 | 1,200 | 15 exact-duplicate pairs dropped; redundant `Region` removed |
| `Dim_Product` | — | 4 | Conformed product catalog (`Product_Key` 1–4) |

- **ARR Reconciliation:** Net ARR from `Fact_MRR_Movements` (**€19,595,400.00**) equals `2025-12` `Ending_ARR` from `Fact_MRR_Monthly_Snapshot` (**€19,595,400.00**) with **€0.00 variance**.

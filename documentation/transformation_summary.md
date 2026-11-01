# Transformation Summary

Technical, step-by-step summary of the pipeline from raw source files to
the Power BI model, organized by table. For the reasoning and evidence
behind each decision, see `assumptions_and_data_quality.md`.

## Pipeline standard flow

Every table follows the same order, as stated at the top of the
notebook: **Load → Profile → Standardize/Clean → Deduplicate → Validate
→ Export.** Profiling always happens first, before any cleaning, so
issues are found rather than assumed. A shared `profile_dataframe()`
helper (non-null counts, unique counts, duplicate counts, missing
values, dtypes) is reused across all four tables for consistency.

---

## Part A — Python data preparation, by table

### 1. customers.csv → customers_clean (330 → 300 rows)

1. Load and profile: found inconsistent `Customer_ID` prefixes/decimals/
   whitespace, missing `Region` (32) and `Industry` (5), mixed
   `Go_Live_Date` formats.
2. Clean `Customer_ID`: strip whitespace, strip leading `"C"`, coerce to
   numeric.
3. Normalize string columns (`Customer_Name`, `Region`, `Country`,
   `Industry`, `Segment`): strip whitespace, replace text-null sentinels
   (`'nan'`, `'None'`, `'<NA>'`, `''`) with real nulls, title-case
   fully-uppercase names while preserving acronyms like LLC/S.A./Inc.
4. Parse `Go_Live_Date` (`format='mixed'`, `dayfirst=True`).
5. Deduplicate: verify each of the 30 duplicate-ID pairs by name (plus
   Country/Region for 3 edge cases), then merge keeping the most
   complete record (populated `Region` first, longest name as
   tiebreaker) via `groupby('Customer_ID').first()`.
6. Separately check for duplicate `Customer_Name` across *different*
   IDs — 17 groups found and flagged as an open issue (not merged; see
   assumptions doc).
7. Impute missing `Region` (mode by `Country`) and `Industry`
   (`"Unknown"`).
8. Convert `Customer_ID` to integer; `Region`/`Country`/`Industry` to
   categorical; `Segment` to an ordered categorical
   (SMB → Mid-market → Enterprise).
9. Quality gates: no duplicate/null `Customer_ID`; no null
   `Region`/`Industry`/`Go_Live_Date`. All passed.
10. Export → `output/customers_clean.csv`.

### 2. subscriptions.csv → subscriptions_clean (510 → 498 rows)

1. Load and profile: same `Customer_ID` formatting issues as customers;
   `End_Date` nulls expected for active subscriptions.
2. Clean `Customer_ID` (same method as customers.csv).
3. Standardize `Status`, `Billing_Frequency`, `Product_Family` to Title
   Case.
4. Parse `Start_Date`/`End_Date` (`format='mixed'`, `dayfirst=True`).
5. Deduplicate: verified 24 duplicate rows (12 pairs) were 100%
   identical across all columns before dropping.
6. Confirm final categorical distributions: `Status` (Active 411,
   Churned 55, Cancelled 32), `Billing_Frequency` (Monthly 256, Annual
   242), `Product_Family` (Add-On 136, Apex Commerce Cloud 135, Support
   Plus 115, Integration 112).
7. Quality gates: no duplicate/null `Subscription_ID`; no null
   `Customer_ID`/`Start_Date`; referential integrity against
   `customers_clean`; no negative `Initial_MRR_EUR`; `Status`/
   `Billing_Frequency` restricted to expected values. All passed.
8. Export → `output/subscriptions_clean.csv`.

### 3. subscription_changes.csv → subscription_changes_clean (1,293 → 1,263 rows)

1. Load and profile: casing/whitespace issues in `Change_Type`
   (383 rows affected) and `Reason`; mixed `Change_Date` formats;
   duplicate `Change_ID` values present.
2. Standardize `Change_Type`/`Reason`/`Change_ID`/`Subscription_ID`
   strings (strip, null-sentinel replacement, title case).
3. Investigate `Churn` vs. `Cancellation`: compared `Reason` sets per
   `Change_Type` (identical for both), traced sample subscriptions
   through their event history, confirmed both zero out MRR the same
   way. Merged `Cancellation` into `Churn`.
4. Parse `Change_Date` (`format='mixed'`, `dayfirst=True`).
5. Deduplicate: verified 50 duplicate rows (25 pairs) were 100%
   identical across all columns (`duplicated(subset=['Change_ID'])`
   count matched `duplicated()` full-row count exactly) before
   dropping.
6. Validate referential integrity: found 5 rows referencing
   non-existent `Subscription_ID` values (`SUB-UNKNOWN-*` pattern).
   Flagged as `orphan_changes`, quantified impact (€2,250.00 total
   MRR), and excluded from `changes_clean` while preserving the
   original `changes` DataFrame for audit purposes.
7. Quality gates (run on `changes_clean`, the orphan-filtered version):
   no duplicate/null `Change_ID`; no null `Subscription_ID`/
   `Change_Date`; no remaining orphan `Subscription_ID` values;
   `Change_Type` restricted to {New, Expansion, Contraction, Churn}; no
   null `MRR_Change_EUR`. All passed.
8. MRR reconciliation: compared total `Initial_MRR_EUR`
   (`subscriptions_clean`) against total `New`-type `MRR_Change_EUR`
   (`changes_clean`) — exact match at €1,813,250.00 both sides, zero
   variance.
9. Export `changes_clean` → `output/subscription_changes_clean.csv`.

### 4. projects.csv → projects_clean (1,215 → 1,200 rows)

1. Load and profile: same `Customer_ID` formatting issues; missing
   `Region`; 12 casing variants across `Status`; mixed date formats.
2. Clean `Customer_ID` (same method as customers.csv).
3. Standardize `Project_Type`, `Region`, `Status` to Title Case
   (collapses 12 `Status` casing variants into 4 clean values).
4. Parse `Start_Date`/`End_Date` (`format='mixed'`, `dayfirst=True`);
   `End_Date` retains `NaT` for projects still `"In Progress"`.
5. Impute missing `Region` (49 rows) from the customer's own region via
   `Customer_ID` lookup against `customers_clean`.
6. Deduplicate: verified 30 duplicate rows (15 pairs) were 100%
   identical across all columns before dropping.
7. Quality gates: no duplicate/null `Project_ID`; no null `Customer_ID`;
   referential integrity against `customers_clean`; `Status` restricted
   to {Completed, In Progress, On Hold, Cancelled}; no null
   `Start_Date`; no negative `Revenue_EUR`/`Hours`. All passed.
8. Export → `output/projects_clean.csv`.

### 5. Cross-table validation

- Referential integrity re-verified across all four cleaned tables
  together (not just per-table) — all passed, no orphan foreign keys
  remain anywhere in the model.
- Row-count reconciliation: source vs. clean row counts printed
  side-by-side for all four tables, with every dropped row attributable
  to either exact-duplicate removal or orphan-record removal (see
  assumptions doc for the full table).
- MRR reconciliation (detailed above under subscription_changes.csv).

---

## Part B — Power BI model

**Load method:** Power Query is used only to connect to and load the
four already-cleaned files from `output/` — no type changes, filtering,
merges, calculated columns, or business logic are applied in Power
Query, per the case's mandatory technical approach. All transformation
logic lives in Part A above.

### customers_clean
Loaded as-is. Feeds Industry/Region/Segment breakdowns via its
relationship to `subscriptions_clean`.

### subscriptions_clean
Loaded as-is. Bridges `customers_clean` to
`subscription_changes_clean`. Its `Start_Date`/`End_Date` relationships
to `DimDate` are inactive — not currently needed for time intelligence,
but available if needed later.

### subscription_changes_clean
The primary recurring-revenue fact table. **Active** relationship:
`DimDate[Date]` → `subscription_changes_clean[Change_Date]` — the
anchor for all recurring-revenue time intelligence.

Key measures: `Total ARR` (cumulative running total from inception),
`Current MRR` (`[Total ARR] / 12`), `New ARR`, `Expansion ARR`,
`Contraction ARR`, `Churn ARR`, `Net New ARR` (sum of the four),
`Starting ARR` (prior-period ARR via `DATEADD`), `GRR`, `NRR`, and
`Latest GRR`/`Latest NRR` snapshot variants that resolve to the most
recent month with non-blank data, wrapped in `COALESCE(..., 0)` so a
legitimately-zero month (e.g. no churn events that month) displays as 0
rather than a blank card.

`Total Customers`/`Active Customers` are evaluated via an explicit
date-range filter against `MAX('DimDate'[Date])` in context, rather
than relying on an active relationship — since the
`subscriptions_clean`-to-`DimDate` relationships are inactive, this
approach avoids needing them.

### projects_clean
The Professional Services fact table. Two relationships to `DimDate`
exist by design:
- `DimDate[Date]` → `projects_clean[Start_Date]` — **active** (anchor
  for `Total Hours`/`Total Projects` — delivery activity)
- `DimDate[Date]` → `projects_clean[End_Date]` — **inactive**, invoked
  via `USERELATIONSHIP` specifically inside `Total Services Revenue`
  (anchor for recognized revenue)

`Revenue per Hour` divides an `End_Date`-anchored numerator by a
`Start_Date`-anchored denominator — fine at aggregate/category level
(Region, Project Type), but intentionally not plotted as a single
monthly trend line, to avoid mixing two different date anchors in one
time series.

### DimDate
A DAX calendar table (`CALENDARAUTO()`-based) spanning the full date
range referenced anywhere in the model, with Year, Month Name, Month
Number, Year-Month, and Quarter columns for time intelligence and
correct chronological sorting.

### Known limitation carried into the model
November–December 2025 show a data-recording lag in
`subscription_changes_clean` (see assumptions doc) that was
intentionally left visible on the dashboards rather than filtered out
of the model, with an on-page annotation explaining the likely cause.

---

## Report pages

1. **Executive Summary** — headline KPI cards, a Major Revenue Drivers
   table (switchable between Industry/Region/Segment via a field
   parameter), Churn/Contraction by segment, a Sankey of churn reasons
   by segment, and a written Recommended Actions panel.
2. **SaaS Metrics** — MRR/ARR cards, an ARR-components waterfall
   (New/Expansion/Contraction/Churn), a monthly ARR-components trend
   line, a Net New ARR trend, and a GRR/NRR trend line.
3. **Customers** — customer count cards, growth trend, and breakdowns
   by Segment, Region, and Industry, plus a Top 10 Customers by NRR bar chart.
4. **Professional Services** — Revenue/Hours/Revenue-per-Hour/Project
   Count cards, a monthly project-volume trend, status breakdown, and a
   Revenue/Revenue-per-Hour breakdown switchable between Project Type
   and Region.

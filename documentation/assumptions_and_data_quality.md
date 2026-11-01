# Assumptions and Data Quality

This document records every judgment call made while preparing the data,
the exact evidence behind it, and what remains open — organized by
source table. Figures below are taken directly from the final
`prepare_data.ipynb` run (and, where noted, independently re-verified
against the raw source files) — see `transformation_summary.md` for the
step-by-step pipeline these came from.

---

## customers.csv (330 raw rows → 300 clean rows)

**Identifier formatting.** `Customer_ID` appeared with leading/trailing
whitespace, a leading `"C"` prefix, and floating-point-string artifacts
(e.g. `100067.0`). Fixed by stripping whitespace, stripping a leading
`"C"`, then coercing to integer.

**Duplicate records — verified, not assumed.** Normalizing `Customer_ID`
revealed **30 duplicate ID pairs (60 rows)** that were not visible in
the raw formatting. *(Note: the notebook's own inline comment at this
step says "15 duplicated pairs" — that figure is incorrect; the actual
count, confirmed by re-running the same logic against the raw file
independently, is 30 pairs / 60 rows. Worth correcting in the notebook
in production.)*

Before merging, every pair's `Customer_Name` was compared:
- **27 of 30 pairs** had identical names — merged with no further
  checks.
- **3 of 30 pairs** differed only by legal-entity suffix: `"Vertex
  Industrial BV"` vs. `"Vertex Industrial B.V."` (ID 100080); `"Apex
  Manufacturing"` vs. `"Apex Manufacturing LLC"` (ID 100140); `"Atlas
  Components"` vs. `"Atlas Components S.A."` (ID 100147). `Country` and
  `Region` were additionally checked and matched for these three,
  supporting that they are the same customer recorded inconsistently
  across source systems, not a genuine ID collision.

**Merge rule:** for each duplicate group, kept the row with a populated
`Region` first, then the row with the longer `Customer_Name` as a
tiebreaker (`groupby('Customer_ID').first()` after sorting).

**flagged but not resolved in the notebook:** after
deduplicating by `Customer_ID`, a *separate* check
(`customers.duplicated(subset=['Customer_Name'])`) found **17 customer
names shared across genuinely different `Customer_ID` values (35
rows total)** — e.g. `"Atlas Wholesale S.A."` appears as both ID 100254
(Singapore) and ID 100142 (Canada); `"Metro Manufacturing B.V."`
appears under three different IDs across three different countries.

**Missing values:**
- `Region` (32 rows missing): imputed using the most common `Region`
  for the customer's `Country` (mode by country).
- `Industry` (5 rows missing, unresolvable from any other record):
  filled as `"Unknown"`.

**Data types:** `Region`, `Country`, `Industry` converted to
categorical dtype. `Segment` converted to an **ordered** categorical
(`SMB` → `Mid-market` → `Enterprise`) so segment comparisons sort
correctly everywhere downstream.

---

## subscriptions.csv (510 raw rows → 498 clean rows)

**Identifier formatting.** Same `Customer_ID` cleaning approach as
`customers.csv`, reused for consistency.

**Categorical labels.** `Status`, `Billing_Frequency`, `Product_Family`
had inconsistent casing/whitespace. Standardized to Title Case.
Resulting distributions (post-clean): `Status` — Active 411, Churned
55, Cancelled 32; `Billing_Frequency` — Monthly 256, Annual 242;
`Product_Family` — Add-On 136, Apex Commerce Cloud 135, Support Plus
115, Integration 112.

**Date parsing.** `Start_Date` / `End_Date` parsed with `format='mixed'`
and `dayfirst=True` (European convention assumption — see the open note
under subscription_changes.csv below). `Start_Date` parsed with zero
nulls introduced. `End_Date` nulls are retained as `NaT` — these
represent still-active subscriptions and are expected, not a data
error.

**Duplicate rows (12 pairs / 24 rows).** Verified **100% identical
across every column**, not just the ID, before dropping — confirmed
programmatically by comparing `duplicated(subset=['Subscription_ID'])`
against `duplicated()` (no subset) and finding the same count both
ways.

**Referential integrity.** Every `Customer_ID` confirmed to exist in
the cleaned customers table — no orphans.

**Quality gates enforced before export:** no duplicate/null
`Subscription_ID`; no null `Customer_ID`; no null `Start_Date`; no
negative `Initial_MRR_EUR`; `Status` restricted to
{Active, Cancelled, Churned}; `Billing_Frequency` restricted to
{Annual, Monthly}.

---

## subscription_changes.csv (1,293 raw rows → 1,263 clean rows)

**Change_Type standardization.** 383 rows had leading/trailing
whitespace; casing was inconsistent (`new`/`NEW`/`New`,
`Expansion`/`expansion`, etc.). Standardized to Title Case, yielding:
New 506, Expansion 474, Contraction 224, Churn 57, Cancellation 32
(1,293 total, pre-merge).

**Merging "Churn" and "Cancellation" into one category.** Investigated
before deciding, not assumed:
- Grouped `Reason` by `Change_Type` and found **`Churn` and
  `Cancellation` share the exact same four reasons** (Moved Platform,
  Non-Renewal, Customer Cancellation, Unknown) — no reason is unique to
  either label.
- Manually traced sample subscriptions with a `Cancellation` event
  (e.g. `SUB-00014`, `SUB-00045`, `SUB-00050`) and confirmed the event
  reduces that subscription's MRR to zero, identically to how `Churn`
  events behave.

**Decision:** merged `Cancellation` into `Churn`. Reasoning recorded in
the notebook: *"'Cancellation' and 'Churn' represent the exact same
financial event (MRR drops to zero for identical reasons). We merge
them to avoid underreporting Churn in Power BI."* Post-merge, `Churn` =
89 rows (57 + 32). The four canonical categories used throughout the
analysis and Power BI model are: **New, Expansion, Contraction, Churn**.

**Date parsing.** `Change_Date` parsed the same way as the other two
tables (`format='mixed'`, `dayfirst=True`).

**Duplicate rows (25 pairs / 50 rows).** Verified 100% identical across
all columns before dropping (`duplicated(keep=False)` count matched
`duplicated(subset=['Change_ID'])` count exactly: 50 = 50).

**Orphan records (5 rows).** Rows referencing `Subscription_ID` values
with a literal `SUB-UNKNOWN-*` pattern that don't exist in the cleaned
subscriptions table (`CHG-ORPHAN-1` through `-5`, all with `Reason =
"Source-System Mismatch"`). These were excluded from `changes_clean`
and their impact quantified separately: **5 orphan events totaling
€2,250.00 in MRR**, rather than silently dropped without a trace.

**MRR reconciliation — result: perfect match, no discrepancy found.**
Compared total `Initial_MRR_EUR` from `subscriptions.csv` against the
total of all `New` `MRR_Change_EUR` events in `changes_clean`:

| Source | Total |
|---|---|
| `subscriptions.Initial_MRR_EUR` (sum) | €1,813,250.00 |
| `changes_clean`, `Change_Type = "New"` (sum) | €1,813,250.00 |
| **Variance** | **€0.00 — exact match** |

This confirms the two tables agree at the portfolio level for new
contract value, despite the Churn/Cancellation labeling inconsistency
found above — the labeling issue was cosmetic (data entry), not a sign
of a deeper reconciliation problem between the two source tables.

**⚠️ Open issue, not caught by this notebook — found later during Power
BI dashboard review.** `Change_Date` event counts are consistent
through **October 2025** (33 events, in line with the ~35–50/month
trailing average), then drop sharply in **November 2025 (18 events)**
and **December 2025 (6 events)**. This tapering pattern, isolated to
the final two months, is consistent with a data-recording lag near the
extraction cutoff rather than a genuine business slowdown. It was not
flagged by any automated check in this notebook (there is no
month-over-month volume-consistency assertion) — it only surfaced when
trend charts were built in Power BI and the last two data points looked
anomalous. **Decision:** rather than filtering these months out of the
model, they were left visible on the dashboards with an explicit
on-page annotation, since silently excluding them would hide a genuine
data-quality signal Finance should be aware of. Anyone reading ARR/MRR
trend charts for Nov–Dec 2025 should treat those two months as
unreliable. *(Worth adding an automated check for this pattern to the
notebook for future data refreshes.)*

**Day-first date assumption (applies to all three date-bearing
tables).** All mixed-format dates in `subscriptions.csv`,
`subscription_changes.csv`, and `projects.csv` were parsed assuming a
**day-first (European) convention**. This is an assumption, not a
certainty — if the true source convention is month-first (US), dates
where day ≤ 12 could be silently mis-parsed. Should be confirmed with
the data owner if day-level precision ever matters for a specific
analysis.

---

## projects.csv (1,215 raw rows → 1,200 clean rows)

**Identifier formatting.** Same `Customer_ID` cleaning approach as
`customers.csv`, reused for consistency.

**Status standardization.** **12 casing variants across 4 underlying
statuses** were found (`Completed`/`completed`/`COMPLETED`, `In
Progress`/`IN PROGRESS`/`in progress`, `On Hold`/`on hold`/`ON HOLD`,
`Cancelled`/`cancelled`/`CANCELLED`). Standardized to Title Case,
collapsing all 12 variants into the 4 clean values.

**Missing Region (49 rows).** Imputed from the customer's own `Region`
in the cleaned customers table, via `Customer_ID` lookup.

**Duplicate rows (15 pairs / 30 rows).** Verified 100% identical across
all columns before dropping.

**Validation checks enforced before export:** every `Customer_ID`
exists in the cleaned customers table (no orphans); `Status` restricted
to {Completed, In Progress, On Hold, Cancelled}; no null `Start_Date`;
no negative `Revenue_EUR` or `Hours`.

**Revenue recognition date (implemented in Power BI, decided here).**
Two dates exist per project: `Start_Date` (work began) and `End_Date`
(work completed, `NaT` for projects still in progress). These were
deliberately given different roles downstream: revenue is anchored to
`End_Date` (when value is realized — using `Start_Date` would show a
multi-month project's entire revenue in the month it began), while
`Hours` and `Project Count` remain anchored to `Start_Date` (delivery
activity/workload, a different and equally valid question). Side
effect: projects still `Status = "In Progress"` have no `End_Date` yet,
so their revenue isn't recognized until completion — this structurally
understates recognized revenue in the most recent month(s), which is
called out wherever "Latest Recognized Revenue" is shown in the model.
See `transformation_summary.md` for the `USERELATIONSHIP` implementation.

---

## Cross-table validation (all four tables)

**Referential integrity — all passed:** every `Customer_ID` in
`subscriptions_clean` and `projects_clean` exists in `customers_clean`;
every `Subscription_ID` in `changes_clean` exists in
`subscriptions_clean`.

**Row count reconciliation:**

| Table | Raw Rows | Clean Rows | Dropped | Reason |
|---|---|---|---|---|
| customers | 330 | 300 | 30 | duplicate `Customer_ID` (30 pairs, post-normalization) |
| subscriptions | 510 | 498 | 12 | exact-duplicate rows (12 pairs) |
| subscription_changes | 1,293 | 1,263 | 30 | 25 exact-duplicate pairs + 5 orphan `Subscription_ID` rows |
| projects | 1,215 | 1,200 | 15 | exact-duplicate rows (15 pairs) |

Every dropped row is accounted for by one of the two reasons above —
nothing was dropped without a documented cause.

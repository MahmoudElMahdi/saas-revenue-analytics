# Apex Commerce — B2B SaaS Financial & Subscription Analytics

## Folder structure

```
assets/                     Apex Commerce brand logos & icons (PNG/SVG)
code/                       prepare_data.ipynb, requirements.txt
output/                     Star Schema CSVs (Dim_Customer, Dim_Product, Fact_MRR_Movements,
                            Fact_MRR_Monthly_Snapshot, Fact_Projects)
powerbi/                    Apex_Commerce_SaaS_Analytics.pbip (.SemanticModel + .Report) & .pbix
documentation/              this file, DATA_DICTIONARY.md, assumptions_and_data_quality.md,
                            transformation_summary.md
executive_summary/          executive_summary.md (1-page summary of findings and recommendations)
presentation/               Apex_Commerce_Executive_Presentation.html (slide deck for walkthrough)
```

## How to reproduce the output datasets

1. Create a Python environment and install dependencies:
   ```
   pip install -r code/requirements.txt
   ```
2. Ensure the four raw source files (`customers.csv`, `subscriptions.csv`,
   `subscription_changes.csv`, `projects.csv`) exist in `data/` (referenced
   via relative paths `../data/` from `code/` — no local absolute paths are
   hard-coded).
3. Run `code/prepare_data.ipynb` top to bottom (Restart & Run All). This
   will:
   - Profile each source file and print data-quality findings
   - Standardize identifiers (`clean_customer_id()`), mixed dates (`parse_mixed_dates()`), and categorical labels
   - Resolve/flag duplicate and inconsistent customer records
   - Validate relationships, contract reconciliations, and lifecycle edge cases
   - Build and validate the **Kimball Dual-Fact SaaS Star Schema** (`Dim_Customer`, `Dim_Product`, `Fact_MRR_Movements`, `Fact_MRR_Monthly_Snapshot`, `Fact_Projects`)
   - Export all 5 Star Schema CSVs to `output/`
4. To keep the Power BI project portable without hardcoded local paths, a Power Query folder parameter (`OutputFolderPath`) is configured in the model. When opening on a new machine:
   1. Open `powerbi/Apex_Commerce_SaaS_Analytics.pbip` in Power BI Desktop.
   2. Click **Transform Data** > **Manage Parameters** > **Edit Parameters**.
   3. Update **`OutputFolderPath`** to the absolute path of your local `output/` directory (include the trailing backslash `\`).
   4. Click **Close & Apply** and **Refresh**.

## Power BI model overview

- **Conformed Dimensions:** `Dim_Customer` (with `Cohort_Month`, `Cohort_Year`, `Segment_Sort`), `Dim_Product`, and `DimDate` (a DAX `CALENDARAUTO()` table spanning the full model date range).
- **Fact Tables:**
  - `Fact_MRR_Movements`: Transaction delta fact for the ARR Waterfall (`New`, `Expansion`, `Contraction`, `Churn`).
  - `Fact_MRR_Monthly_Snapshot`: Periodic monthly snapshot fact (`Snapshot_Date` EOM, `Beginning_MRR` → `Ending_MRR`/`Ending_ARR`, `Is_Active_Subscription`) powering semi-additive ARR balances, active customer counts, and retention metrics.
  - `Fact_Projects`: Accumulating Professional Services fact (`Start_Date` active for delivery hours/project count; `End_Date` inactive via `USERELATIONSHIP` for recognized billing).
- **Report pages:** `Executive`, `Rev Metrics`, `Customers`, `Projects`, and drillthrough `Revenue Breakdown`.

## Known open issue (documented, not silently hidden)

Recorded activity in `Fact_MRR_Movements` drops sharply in the final two months of the dataset (`2025-11`: 18 events; `2025-12`: 6 events). This is visible on the dashboards rather than filtered out. See `assumptions_and_data_quality.md` for the full explanation and reasoning.

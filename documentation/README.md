# Apex Commerce — B2B SaaS Financial & Subscription Analytics

## Folder structure

```
code/                       prepare_data.ipynb, requirements.txt
output/                     cleaned, model-ready CSV files (loaded as-is into Power BI)
powerbi/                    Apex_Commerce_SaaS_Analytics.pbix
documentation/              this file, assumptions_and_data_quality.md, transformation_summary.md
executive_summary.docx      1-page summary of findings and recommendations
presentation.pptx           slide deck for the walkthrough
```

## How to reproduce the output datasets

1. Create a Python environment and install dependencies:
   ```
   pip install -r code/requirements.txt
   ```
2. Place the four raw source files (`customers.csv`, `subscriptions.csv`,
   `subscription_changes.csv`, `projects.csv`) in the same folder referenced
   at the top of the notebook (a relative path — no local absolute paths are
   hard-coded).
3. Run `code/prepare_data.ipynb` top to bottom (Restart & Run All). This
   will:
   - Profile each source file and print data-quality findings
   - Standardize identifiers, dates, and categorical labels
   - Resolve/flag duplicate and inconsistent customer records
   - Validate relationships between all four tables
   - Run row-count and MRR reconciliation checks (see
     `assumptions_and_data_quality.md` for what these check and why)
   - Write the four cleaned files to `output/`
4. To adhere to best practices and ensure the `.pbix` file is portable for other reviewers without hardcoded local paths,
   a Power Query folder parameter (`OutputFolderPath`) has been built into the model. When opening the file on a new machine:
    1. Open `powerbi/Apex_Commerce_SaaS_Analytics.pbix` in Power BI Desktop.
    2. Click **Transform Data** to open the Power Query Editor.
    3. In the Home ribbon, click **Manage Parameters** > **Edit Parameters**.
    4. Update the **`OutputFolderPath`** value to the absolute path of your local `output/` directory (e.g., `C:\Users\YourName\...\saas-revenue-analytics\project\output\`).
      - *Note: Ensure you include the trailing backslash `\`.*
    5. Click **Close & Apply**.

## Power BI model overview

- **Fact tables:** `subscription_changes_clean` (recurring-revenue events),
  `projects_clean` (Professional Services)
- **Dimension tables:** `customers_clean`, `subscriptions_clean`, `DimDate`
  (a DAX calendar table spanning the full date range in the model)
- **Key relationships:** `DimDate` is actively related to
  `subscription_changes_clean[Change_Date]` and `projects_clean[Start_Date]`.
  The relationship to `projects_clean[End_Date]` is inactive by default and
  is invoked with `USERELATIONSHIP` specifically inside the Professional
  Services revenue measure — see `transformation_summary.md` for why.
- **Report pages:** Executive Summary, SaaS Metrics (Rev Metrics),
  Customers, Professional Services.

## Known open issue (documented, not silently hidden)

Recorded activity in `subscription_changes_clean` drops sharply in the
final two months of the dataset (November–December 2025). This is visible
on the dashboards rather than filtered out. See
`assumptions_and_data_quality.md` for the full explanation and the
reasoning behind that choice.

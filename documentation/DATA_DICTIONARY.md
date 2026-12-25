# Data dictionary

All source files are synthetic and intentionally imperfect. Monetary amounts are in EUR.

---

## Part 1 — Raw Source Tables (`data/`)

### customers.csv
- `Customer_ID`: source-system customer identifier; formatting is not guaranteed to be consistent.
- `Customer_Name`: customer display name.
- `Region`, `Country`, `Industry`, `Segment`: customer attributes.
- `Go_Live_Date`: first production date.

### subscriptions.csv
- `Subscription_ID`: subscription identifier.
- `Customer_ID`: customer reference.
- `Product_Family`: subscription product category.
- `Start_Date` / `End_Date`: contractual period. Empty `End_Date` indicates an active subscription.
- `Initial_MRR_EUR`: MRR when the subscription started.
- `Billing_Frequency`: commercial billing frequency (`Monthly` / `Annual`).
- `Status`: source-system status (`Active` / `Churned` / `Cancelled`).

### subscription_changes.csv
- `Change_ID`: change-event identifier.
- `Subscription_ID`: subscription reference.
- `Change_Date`: effective date of the event.
- `Change_Type`: type of recurring-revenue movement (`New`, `Expansion`, `Contraction`, `Churn`, `Cancellation`).
- `MRR_Change_EUR`: signed monthly recurring revenue movement.
- `Reason`: business reason recorded by the source system.

### projects.csv
- `Project_ID`: project identifier.
- `Customer_ID`: customer reference.
- `Project_Type`: type of services work.
- `Region`: project-reported region.
- `Start_Date` / `End_Date`: project period.
- `Revenue_EUR`: project revenue.
- `Hours`: recorded delivery hours.
- `Status`: source-system project status.

---

## Part 2 — Star Schema Output Tables (`output/`)

### Dim_Customer.csv (300 rows × 11 columns)
- `Customer_Key` (PK, `int64`): standardized integer customer identifier.
- `Customer_Name`, `Region`, `Country`, `Industry`: conformed customer attributes.
- `Go_Live_Date`: parsed production go-live date.
- `Segment`: market tier (`SMB`, `Mid-market`, `Enterprise`).
- `Segment_Sort`: physical integer sort key (`1` = SMB, `2` = Mid-market, `3` = Enterprise) preventing DAX circular dependencies.
- `First_Subscription_Date`: earliest subscription `Start_Date` per customer.
- `Cohort_Month` / `Cohort_Year`: customer acquisition cohort attributes derived from `First_Subscription_Date`.

### Dim_Product.csv (4 rows × 4 columns)
- `Product_Key` (PK, `int64`): surrogate product key (`1`–`4`).
- `Product_Family`: source product family (`Apex Commerce Cloud`, `Add-On`, `Support Plus`, `Integration`).
- `Product_Category`: grouped classification (`Core Platform`, `Platform Extension`, `Premium Support`, `ERP Connectivity`).
- `Revenue_Stream`: commercial classification (`Subscription`, `Recurring Service`).

### Fact_MRR_Movements.csv (1,263 rows × 10 columns)
- `Movement_Key` (PK, `string`): deduplicated `Change_ID`.
- `Date` (FK → `DimDate[Date]`): standardized movement effective date.
- `Customer_Key` (FK → `Dim_Customer[Customer_Key]`): denormalized customer key.
- `Product_Key` (FK → `Dim_Product[Product_Key]`): denormalized product key.
- `Subscription_ID`: source subscription identifier.
- `Change_Type`: canonical movement category (`New`, `Expansion`, `Contraction`, `Churn`).
- `Reason`: standardized movement business reason.
- `Billing_Frequency`: `Monthly` or `Annual`.
- `MRR_Amount_EUR`: signed monthly recurring revenue movement.
- `ARR_Amount_EUR`: annualized revenue movement (`MRR_Amount_EUR * 12`).

### Fact_MRR_Monthly_Snapshot.csv (9,985 rows × 14 columns)
- `Snapshot_Date` (FK → `DimDate[Date]`): calendar month-end date (`EOM`).
- `YearMonth`: `YYYY-MM` period key (compound grain with `Subscription_ID`).
- `Subscription_ID`: subscription identifier.
- `Customer_Key` (FK → `Dim_Customer[Customer_Key]`): customer reference.
- `Product_Key` (FK → `Dim_Product[Product_Key]`): product reference.
- `Billing_Frequency`: `Monthly` or `Annual`.
- `Beginning_MRR`: prior month-end `Ending_MRR` (`0` at start month).
- `New_MRR`, `Expansion_MRR`, `Contraction_MRR`, `Churn_MRR`: signed monthly movement totals for the subscription-month.
- `Ending_MRR`: `Beginning_MRR + New_MRR + Expansion_MRR + Contraction_MRR + Churn_MRR`.
- `Ending_ARR`: `Ending_MRR * 12`.
- `Is_Active_Subscription` (`boolean`): point-in-time active flag (`Ending_MRR > 0`).

### Fact_Projects.csv (1,200 rows × 8 columns)
- `Project_Key` (PK, `string`): deduplicated `Project_ID`.
- `Customer_Key` (FK → `Dim_Customer[Customer_Key]`): customer reference (replaces redundant `Region` column on projects).
- `Project_Type`: `Consulting`, `Training`, `Upgrade`, `Integration`, or `Implementation`.
- `Status`: `Completed`, `In Progress`, `On Hold`, or `Cancelled`.
- `Start_Date` (FK → `DimDate[Date]`, Active): delivery start date.
- `End_Date` (FK → `DimDate[Date]`, Inactive): completion/recognition date.
- `Total_Revenue_EUR`: project revenue in EUR.
- `Total_Hours`: recorded delivery hours.

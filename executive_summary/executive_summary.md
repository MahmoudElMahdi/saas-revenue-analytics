# Apex Commerce - Finance Executive Summary

## Context & Objective
Finance and Customer Success teams require a "single source of truth" for recurring-revenue growth, customer expansion, and Professional Services efficiency. Due to data-quality issues and varying source calculations, reporting has historically been disjointed. This analysis provides a reconciled view of SaaS metrics and project performance utilizing a Python-based ETL pipeline, a Kimball Dual-Fact Star Schema, and a Power BI semantic model.

## 1. What are the main drivers of ARR development?
ARR growth is primarily driven by strong **New ARR acquisition**, adding **€21.76M** (`€21,759,000`), supplemented by healthy **Expansion ARR of €3.31M** (`€3,313,200`). However, these gains are offset by significant **Churn (€4.33M / `-€4,325,400`)** and **Contraction (€1.15M / `-€1,151,400`)**, resulting in **€19.60M** (`€19,595,400`) ending ARR across **265** active customers.

While top-line ARR compounds positively month-over-month through October 2025 (with a documented extraction lag in Nov–Dec 2025), underlying leakage restricts latest-month Net Revenue Retention (NRR) to **98.7%** (`98.66%`). Reducing gross churn while sustaining acquisition velocity is essential to exceed 110% NRR.

## 2. Which customer segments appear to have the strongest expansion potential?
The **SMB** segment drives the strongest absolute expansion at **€1.68M** (`€1,675,200`), followed by **Mid-market** at **€1.20M** (`€1,204,800`). In comparison, **Enterprise** expansion is significantly lower (**€433K** / `€433,200`), indicating that standardized "land and expand" upsell motions are visibly succeeding in the SMB and Mid-market tiers.

## 3. Where are churn and contraction risks concentrated?
Churn is most severely concentrated in the **Mid-market** tier (**€1.91M** / `-€1,906,200` in Churn ARR), accounting for 44% of total churn leakage. The **SMB** segment also exhibits elevated churn (**€1.41M** / `-€1,410,000`) and the largest contraction (**€643K** / `-€643,200`), while **Enterprise** churn totals **€1.01M** (`-€1,009,200`).

The combination of high Expansion *and* high Churn/Contraction in Mid-market and SMB points to a "leaky bucket" dynamic—customers scale up quickly or churn out completely, requiring tighter post-sale onboarding and renewal monitoring.

## 4. Which regions or project types show the strongest and weakest Professional Services performance?
- **Strongest Region:** **Europe** dominates Professional Services revenue generation at **€25.49M** total (**€6.67M** in Consulting alone), followed by **North America** (**€18.28M**).
- **Weakest Region:** **Latin America** produces the lowest PS revenue overall (**€7.39M** total; €1.03M–€1.90M across project types), trailing the **Middle East** (**€8.68M**).
- **Project Types:** **Consulting** generates the highest revenue overall (**€16.57M**), followed by **Training** (**€15.73M**) and **Integration** (**€14.37M**). **Implementation** (**€13.34M**) and **Upgrade** (**€13.88M**) yield comparatively lower total revenue across territories. Overall PS efficiency averages **€151.83/hr** across 486,714 hours (**€155.08/hr** in the latest active start month `2025-12`).

## 5. What are the three most important actions management should take?

1. **Implement Targeted Retention Programs in the Mid-Market:**
   The Mid-market tier is bleeding €1.91M in churn. Customer Success must investigate root causes (onboarding gaps, time-to-value delays) and deploy proactive health-scoring alerts well ahead of renewal dates.

2. **Capitalize on SMB Expansion Playbooks:**
   Since SMBs show strong expansion velocity (€1.68M Expansion ARR), Sales should productize successful SMB upsell paths into standardized add-on bundles and replicate those motion playbooks upmarket into Enterprise (€433K expansion).

3. **Restructure Professional Services in LATAM & Optimize Project Mix:**
   LATAM trails all regions at €7.39M total PS revenue. Management should assess whether this stems from pipeline coverage or delivery capacity, while prioritizing high-yielding **Consulting** and **Training** engagements over lower-yielding Implementations/Upgrades.

---
*Methodology Note: The Power BI semantic model (`powerbi/Apex_Commerce_SaaS_Analytics.pbip`) loads the 5 Python-built Star Schema CSVs dynamically using the `OutputFolderPath` Power Query parameter with zero transformation logic in Power Query.*

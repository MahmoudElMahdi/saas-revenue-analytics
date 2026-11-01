# Apex Commerce - Finance Executive Summary

## Context & Objective
Finance and Customer Success teams require a "single source of truth" for recurring-revenue growth, customer expansion, and Professional Services efficiency. Due to data-quality issues and varying source calculations, reporting has historically been disjointed. This analysis provides a reconciled view of SaaS metrics and project performance utilizing Python-based data modeling and a scalable Power BI semantic model.

## 1. What are the main drivers of ARR development?
ARR growth is primarily driven by strong **New ARR acquisition**, adding **€21.75M**, supplemented by healthy **Expansion ARR of €3.31M**. However, these gains are consistently offset by significant **Churn (€4.32M)** and **Contraction (€1.15M)**. 

While the top-line ARR continues to compound positively month-over-month, the underlying leakage (churn + contraction) restricts Net Revenue Retention (NRR) from achieving best-in-class levels. Reducing gross churn while continuing the strong acquisition engine is essential.

## 2. Which customer segments appear to have the strongest expansion potential?
The **SMB** segment drives the strongest absolute expansion at **€1.67M**, closely followed by **Mid-market** at **€1.20M**. In comparison, Enterprise expansion is much lower (€433K), indicating that upselling and cross-selling motions are highly effective at the lower and middle tiers of the market. Focused "land and expand" strategies are visibly succeeding in the SMB cohort.

## 3. Where are churn and contraction risks concentrated?
Churn is severely concentrated in the **Mid-market** tier (**€1.90M** in Churn ARR), accounting for a substantial portion of revenue leakage. The **SMB** segment also presents high churn risk (**€1.41M**). 

The combination of high Expansion *and* high Churn in the Mid-market and SMB segments points to a "leaky bucket" dynamic—customers are volatile, either scaling up rapidly or canceling entirely. Enterprise customers represent the lowest churn risk (€1.0M), pointing to much stickier relationships.

## 4. Which regions or project types show the strongest and weakest Professional Services performance?
- **Strongest Region:** **Europe** dominates Professional Services revenue generation across all project types (Generating over €6.6M in Consulting alone). North America is consistently strong but remains the second-best performer.
- **Weakest Region:** **Latin America** consistently produces the lowest PS revenue overall (approx. €1.0M - €1.9M across types) and trails behind the Middle East in multiple categories.
- **Project Types:** **Consulting** generates the highest revenue universally across Europe, North America, and LATAM. Conversely, **Integration** and **Upgrade** projects tend to yield comparatively lower revenue in most territories.

## 5. What are the three most important actions management should take?

1. **Implement Targeted Retention Programs in the Mid-Market:**
   The Mid-market tier is bleeding €1.90M in churn. Customer Success must urgently investigate root causes (e.g., onboarding gaps, ROI realization delays) and deploy health-scoring algorithms to predict and prevent Mid-market churn before renewal dates.

2. **Capitalize on SMB Expansion Playbooks:**
   Since SMBs show a tremendous propensity to expand (€1.67M Expansion ARR), Sales should productize the most successful SMB upsell journeys. Create standardized tiered pricing or add-on packages to systemize this growth, and consider replicating this motion upmarket.

3. **Restructure Professional Services in LATAM & Optimize Mix:**
   LATAM's PS revenue trails all regions significantly. Management must evaluate whether this is due to lack of market penetration or systemic delivery inefficiencies. Additionally, redirect resources toward **Consulting** projects, which universally generate the highest revenue, optimizing the margin mix away from lower-yielding Integrations where possible.

---
*Methodology Note: The underlying Power BI report is dynamically structured to load cleaned CSVs. To ensure portability for reviewers, hardcoded paths have been avoided—please utilize the `OutputFolderPath` Power Query Parameter during local execution.*

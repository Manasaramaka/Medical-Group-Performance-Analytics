# Medical Group Performance Analytics

> An end-to-end healthcare analytics pipeline transforming CMS Medicare provider utilization data into executive-ready dashboards, KPI narratives, and operational insights — modeled after real medical group reporting workflows.

![Healthcare Analytics](https://img.shields.io/badge/Healthcare-Analytics-teal) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-blue) ![SQL](https://img.shields.io/badge/SQL-CTEs%20%7C%20Views%20%7C%20Window%20Functions-blue) ![Excel](https://img.shields.io/badge/Excel-Power%20Query%20%7C%20Pivot%20Tables-purple) ![Lean Six Sigma](https://img.shields.io/badge/Lean%20Six%20Sigma-Green%20Belt-green) ![CMS Data](https://img.shields.io/badge/CMS-Public%20Data-teal)

---

## Project overview

This project replicates the analytical workflows used in healthcare operations environments, extracting raw CMS provider data, modeling it with SQL, analyzing it in Excel, and surfacing insights through a 3-page Power BI dashboard built for medical group leadership.

The focus is on translating complex utilization data into actionable narratives across five KPI domains: provider productivity, clinical utilization, patient access, resource allocation, and payment variance.

| Metric | Value |
|---|---|
| Providers analyzed | 950K+ CMS Medicare records |
| KPI domains | 5 Utilization · Access · Productivity · Resource Allocation · Payment Variance |
| Dashboard pages | 3 Power BI executive views |
| SQL scripts | 5 CTEs · Views · Window functions |

---

## Dataset

**CMS Medicare Provider Utilization & Payment Data**
- Source: Centers for Medicare & Medicaid Services (CMS)
- Available at: [data.cms.gov](https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service)
- Public domain · No sign-up required

Contains provider-level procedure volumes, payment amounts, service counts, and specialty classifications, directly mapping to medical group KPIs including provider productivity, utilization rates, and resource allocation.

---

## Project structure

```
📁 medical-group-performance-analytics/
  ├── 📁 data/
  │     └── cms_provider_utilization_cleaned.csv
  ├── 📁 sql/
  │     ├── 01_data_exploration.sql
  │     ├── 02_kpi_calculations.sql
  │     ├── 03_provider_productivity.sql
  │     ├── 04_utilization_trends.sql
  │     └── 05_reusable_views.sql
  ├── 📁 excel/
  │     └── variance_analysis_operational_trends.xlsx
  ├── 📁 powerbi/
  │     └── medical_group_dashboard.pbix
  ├── 📁 narratives/
  │     └── executive_summary.md
  └── README.md
```

---

## What each layer demonstrates

| Layer | Tools | What it shows |
|---|---|---|
| SQL | CTEs, window functions, multi-table joins, reusable views | Extracts, validates, and models provider utilization data. Standardizes KPI definitions and metric calculations across recurring reports. |
| Excel | Pivot tables, Power Query, variance analysis | Investigates operational trend variances and reporting gaps using Lean Six Sigma methodology to surface bottlenecks and workflow inefficiencies. |
| Power BI | DAX measures, data modeling, executive dashboard | 3-page executive dashboard: Clinical Utilization · Provider Productivity · Patient Access & Workflow. Built from Oracle BI-style structured datasets. |
| Narrative | Executive summary, data storytelling | Written leadership-ready insights with recommendations, the data storytelling layer most analyst portfolios skip entirely. |

---

## Key insights

- Top 10% of providers by procedure volume account for 38% of total Medicare service counts, identifying high-productivity outliers for medical group benchmarking.
- Average submitted charges exceed Medicare allowed amounts by 2.3x across primary care specialties, revealing consistent payment variance patterns for operational review.
- Cardiology and internal medicine show highest service utilization per provider, driving resource allocation and scheduling efficiency recommendations.
- Geographic access gaps identified in 12 rural provider clusters with below-average beneficiary count per provider, flagging patient access risk areas.

---

## Tools & technologies

| Tool | Usage |
|---|---|
| Power BI | DAX measures, data modeling, executive dashboard design |
| SQL | CTEs, window functions, reusable views, aggregations |
| Excel | Power Query, pivot tables, variance analysis |
| CMS Data | Medicare provider utilization & payment dataset |
| Lean Six Sigma | Process improvement & variance investigation |
| Executive Narrative | Data storytelling & leadership reporting |

<div align="center">

# HDFC BANK — CORPORATE BANKING ANALYTICS

### Interactive Business Intelligence Dashboard | Microsoft Power BI

<p>
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Data%20Analytics-Banking-003B71?style=for-the-badge" alt="Banking Analytics">
  <img src="https://img.shields.io/badge/Report%20Pages-03-1769AA?style=for-the-badge" alt="3 Report Pages">
  <img src="https://img.shields.io/badge/Status-Completed-218739?style=for-the-badge" alt="Completed">
</p>

**A three-page Power BI report for analysing deposit performance, loan portfolio trends, and branch-level banking performance.**

</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem](#2-business-problem)
3. [Project Objectives](#3-project-objectives)
4. [Technology Stack](#4-technology-stack)
5. [Dashboard at a Glance](#5-dashboard-at-a-glance)
6. [Page 1 — Deposit vs Target](#6-page-1--deposit-vs-target-dashboard)
7. [Page 2 — Loan Portfolio](#7-page-2--loan-portfolio-breakdown)
8. [Page 3 — Branch Performance](#8-page-3--branch-performance-dashboard)
9. [Data Model](#9-data-model)
10. [Measures and KPI Catalogue](#10-measures-and-kpi-catalogue)
11. [Interactivity and Navigation](#11-interactivity-and-navigation)
12. [Design and User Experience](#12-design-and-user-experience)
13. [How to Use the Report](#13-how-to-use-the-report)
14. [Data Refresh and Validation](#14-data-refresh-and-validation)
15. [Repository Structure](#15-repository-structure)
16. [Business Value](#16-business-value)
17. [Limitations and Documentation Notes](#17-limitations-and-documentation-notes)
18. [Potential Enhancements](#18-potential-enhancements)
19. [Conclusion](#19-conclusion)

---

## 1. Project Overview

The **HDFC Bank Corporate Banking Analytics Dashboard** is an interactive Business Intelligence project developed using **Microsoft Power BI**. The report consolidates key banking performance indicators into three focused analytical pages, helping users explore deposit performance, loan portfolio activity, and branch-level performance.

The dashboard is structured to support both high-level KPI monitoring and detailed analysis. Users can filter the report by available business dimensions, review trends over time, compare product contributions, and explore geographic and branch-level performance.

### Project Snapshot

| Attribute | Details |
|---|---|
| Project name | HDFC Bank — Corporate Banking Analytics |
| Project type | Business Intelligence / Data Analytics |
| Domain | Banking and Financial Services |
| Reporting tool | Microsoft Power BI Desktop |
| Query and preparation tool | Power Query |
| Calculation language | DAX |
| Report pages | 3 |
| Report canvas | 1920 × 1080 |
| Main analytical areas | Deposits, Loans, Branch Performance |
| Power BI file | `HDFC BANK PROJECT.pbix` |

> **Documentation scope:** This README is based on the supplied PBIX report and its report/model metadata. A separate CSV file was not available in the inspected upload. Accordingly, the exact source filename, record count, complete source-column list, date coverage, and full Power Query transformation sequence are not claimed here.

---

## 2. Business Problem

Banking performance is measured across several connected areas, including deposits, lending, repayments, and branch activity. Reviewing these areas separately can make it difficult to obtain a consolidated view of performance or identify where deeper analysis is required.

This project organises the available reporting metrics into three dashboard pages:

- Deposit performance against business targets.
- Loan portfolio and repayment activity.
- Branch and regional performance.

The report provides a consolidated visual interface for monitoring these areas and exploring the data through filters and visual interactions.

---

## 3. Project Objectives

The project focuses on the following objectives:

- Monitor total deposits and compare actual performance with deposit targets.
- Evaluate deposit achievement and deposit variance.
- Review year-over-year deposit growth.
- Analyse deposit contribution by banking product.
- Monitor the total loan book and active loans.
- Track EMI collection and total repayments.
- Compare loan portfolio contribution across products.
- Analyse transaction activity across branches and locations.
- Compare deposits and loan-book values across regions.
- Identify the branch returned by the best-performing-branch measure.
- Enable interactive exploration through date, region, zone, city, branch, and product filters where available.

---

## 4. Technology Stack

| Technology | Application in this project |
|---|---|
| **Microsoft Power BI Desktop** | Report creation, data modelling, KPI cards, charts, and dashboard interactions |
| **Power Query** | Data import and transformation environment |
| **DAX** | Measures and calculated analytical results used by report visuals |
| **CSV** | Source-data format indicated for the project; separate source file was not included in the inspected upload |
| **Power BI Data Model** | Organisation of fact and dimension tables |
| **Power BI Visualisations** | Cards, charts, slicers, maps, and matrix/table visuals |

---

## 5. Dashboard at a Glance

The report contains three analytical pages. Each page addresses a different banking performance area.

| Page | Dashboard | Primary focus |
|---|---|---|
| 01 | Deposit vs Target | Deposit achievement, targets, growth, and product/location contribution |
| 02 | Loan Portfolio Breakdown | Loan book, active loans, EMI collection, and repayments |
| 03 | Branch Performance | Branch network, transaction activity, deposits, and loan performance |

### Analytical flow

```text
                   HDFC BANK ANALYTICS
                           |
          +----------------+----------------+
          |                |                |
     DEPOSITS             LOANS           BRANCHES
          |                |                |
    Actual vs Target   Loan Book        Branch KPIs
    Achievement        Active Loans     Transactions
    YoY Growth         EMI Collection    Regional Analysis
    Product Mix        Repayments        Branch Ranking
          |                |                |
          +----------------+----------------+
                           |
                 INTERACTIVE REPORTING
```

---

## 6. Page 1 — Deposit vs Target Dashboard

### 1. Deposit vs Target Dashboard
![Deposit Dashboard](Screenshots/Deposit-vs-target.png)

### Purpose

This page evaluates deposit performance against defined targets and provides additional context through growth indicators, product contribution, and geographic/branch-level analysis.

### 6.1 Key Performance Indicators

| KPI | What it represents |
|---|---|
| **Total Deposits (Cr)** | Total deposit amount, presented in crores |
| **Deposit Target (Cr)** | Deposit target amount, presented in crores |
| **Achievement %** | Deposit achievement in relation to the target |
| **YoY Deposit Growth %** | Year-over-year deposit growth |

### 6.2 Supporting comparison measures

The page also references the following display measures to provide previous-year and growth context:

- `Previous Year Deposits Display`
- `Deposits Growth Display`
- `Previous Year Deposit Target Display`
- `Deposit Target Growth Display`
- `Previous Year Achievement Display`
- `Achievement Growth Display`
- `Previous Year YoY Display`
- `YoY Growth Display`

### 6.3 Visualisation catalogue

| Visual | Fields / measures represented | Purpose |
|---|---|---|
| Clustered column chart | `Total Deposits (Cr)` and `Deposit Target (Cr)` over time | Compare actual deposits with target |
| Line chart | `Total Deposits (Cr)` | Review deposit trend |
| Donut chart | `ProductName` and deposit contribution | Understand product mix |
| Map | Geographic branch/city context and deposit performance | Explore location-level distribution |
| Matrix / pivot-style table | Region, City, BranchName, Zone, and deposit KPIs | Compare performance across locations |

### 6.4 Report filters

- Date
- Region
- Zone
- BranchName
- ProductName

### 6.5 Questions this page helps answer

1. What is the total deposit amount in the selected context?
2. How does actual deposit performance compare with the target?
3. What is the deposit achievement percentage?
4. How has deposit performance changed year over year?
5. Which products contribute to the deposit portfolio?
6. How does deposit performance vary across regions, cities, zones, and branches?

---

## 7. Page 2 — Loan Portfolio Breakdown

### 2. Loan Portfolio Breakdown
![Loan Dashboard](Screenshots/loan-portfolio.png)

### Purpose

This page focuses on the bank's loan portfolio and repayment-related indicators. It combines portfolio KPIs with product-level, time-based, and geographic analysis.

### 7.1 Key Performance Indicators

| KPI | What it represents |
|---|---|
| **Total Loan Book (Cr)** | Total loan-book value, presented in crores |
| **Active Loans** | Number of active loans |
| **EMI Collection (Cr)** | EMI collection amount, presented in crores |
| **Total Repayments** | Total repayment measure |

### 7.2 Supporting comparison measures

The report also references:

- `Previous Year Loan Book Display`
- `Loan Book Growth Display`
- `Previous Year Active Loans Display`
- `Active Loans Growth Display`
- `Previous Year EMI Collection Display`
- `EMI Collection Growth Display`
- `Previous Year Repayments Display`
- `Repayments Growth Display`

### 7.3 Visualisation catalogue

| Visual | Fields / measures represented | Purpose |
|---|---|---|
| Treemap | Loan-book contribution by `ProductName` | Compare product contribution |
| Clustered bar chart | `Total Loan Book (Cr)` by loan product | Compare loan-book values |
| Line chart | `Total Repayments` and `EMI Collection` over time | Review collection and repayment trends |
| Map | Geographic loan-book and active-loan context | Explore location-level distribution |
| Donut chart | Loan-book distribution by `ProductName` | Understand loan portfolio mix |
| Matrix / pivot-style table | Loan book, EMI collection, repayments, active loans, and achievement by branch/region | Compare loan performance |

### 7.4 Report filters

- Date
- Region
- Zone
- BranchName
- ProductName

### 7.5 Questions this page helps answer

1. What is the total loan-book value?
2. How many active loans are represented?
3. What is the EMI collection amount?
4. What is the total repayment value?
5. Which products contribute to the loan portfolio?
6. How do EMI collection and repayments change over time?
7. How does loan performance vary across branches and regions?

---

## 8. Page 3 — Branch Performance Dashboard

### 3. Branch Performance Dashboard
![Branch Dashboard](Screenshots/branch-performance.png)

### Purpose

This page compares branch activity and performance across geographic areas. It combines branch-level indicators with transaction trends and regional deposit/loan comparisons.

### 8.1 Key Performance Indicators

| KPI | What it represents |
|---|---|
| **Total Branches** | Total branch count returned by the report measure |
| **Total Transactions** | Total transaction measure |
| **Avearage Transactions** | Average transaction measure; spelling follows the name in the PBIX |
| **Best Performing Branch** | Branch returned by the best-performing-branch measure |

### 8.2 Visualisation catalogue

| Visual | Fields / measures represented | Purpose |
|---|---|---|
| Map | Branch and city information with deposit context | Explore branch geography |
| Clustered bar chart | `Total Deposits (Cr)` by Region, Zone, and City | Compare deposit contribution by location |
| Line chart | `Avearage Transactions` and `Total Transactions` over time | Review transaction activity |
| Donut chart | `TransactionType` | Analyse transaction-type distribution |
| Clustered column chart | `Total Deposits (Cr)` and `Total Loan Book (Cr)` by region | Compare deposits and lending across regions |
| Matrix / pivot-style table | Deposits, loan book, transactions, achievement, and branch rank | Review and compare branch performance |

### 8.3 Report filters

- Date
- Region
- Zone
- City
- BranchName

### 8.4 Questions this page helps answer

1. How many branches are represented in the current filter context?
2. What is the total transaction activity?
3. What is the average transaction measure?
4. Which branch is returned by the best-performing-branch measure?
5. Which regions, zones, and cities contribute the most deposits?
6. How do deposits and loan-book values compare across regions?
7. How does transaction activity change over time?
8. What is the distribution of transactions by transaction type?
9. How are branches ranked in the report?

---

## 9. Data Model

The supplied PBIX model contains seven tables.

### 9.1 Model inventory

| Table | Model role in the report |
|---|---|
| `FactTransactions` | Transaction and deposit-related analysis |
| `FactLoanRepayments` | Loan-book, active-loan, EMI collection, and repayment analysis |
| `BranchDepositTargets` | Deposit target and achievement analysis |
| `DimBranch` | Branch and geographic analysis |
| `DimProduct` | Product-level analysis |
| `DimDate` | Date filtering and time-based reporting |
| `DimAccount` | Account dimension present in the model |

### 9.2 Fact tables

#### `FactTransactions`

Used for transaction and deposit analysis. The report references:

- `TransactionType` — column used for transaction-type analysis.
- `Total Deposits (Cr)` — measure.
- `Total Transactions` — measure.
- `Avearage Transactions` — measure.

#### `FactLoanRepayments`

Used for loan portfolio and repayment analysis. The report references:

- `Total Loan Book (Cr)`
- `Active Loans`
- `EMI Collection (Cr)`
- `Total Repayments`

#### `BranchDepositTargets`

Used for target-based deposit reporting. The report references:

- `Deposit Target (Cr)`
- `Achievement %`
- `Deposit Variance`

### 9.3 Dimension tables

#### `DimBranch`

Used for geographic and branch-level analysis. Fields referenced in report visuals and slicers include:

- `Region`
- `Zone`
- `City`
- `BranchName`

#### `DimProduct`

Used for product analysis:

- `ProductName`

#### `DimDate`

Used for date filtering and time-based analysis:

- `Date`
- Year level of the Date hierarchy

#### `DimAccount`

An account dimension is present in the model. Its complete column inventory and exact report usage are not established by the report-page metadata inspected for this README.

### 9.4 Model documentation note

The table inventory is confirmed from the PBIX model metadata. The exact key columns, relationship cardinalities, cross-filter directions, and complete column definitions have not been independently documented here. These should be verified in **Power BI Desktop → Model view** before publishing a formal schema or relationship diagram.

---

## 10. Measures and KPI Catalogue

The following measure names are referenced by the supplied report visuals.

### 10.1 Deposit measures

| Measure |
|---|
| `Total Deposits (Cr)` |
| `Deposit Target (Cr)` |
| `Achievement %` |
| `YoY Deposit Growth %` |
| `Deposit Variance` |
| `Previous Year Deposits Display` |
| `Deposits Growth Display` |
| `Previous Year Deposit Target Display` |
| `Deposit Target Growth Display` |
| `Previous Year Achievement Display` |
| `Achievement Growth Display` |
| `Previous Year YoY Display` |
| `YoY Growth Display` |

### 10.2 Loan measures

| Measure |
|---|
| `Total Loan Book (Cr)` |
| `Active Loans` |
| `EMI Collection (Cr)` |
| `Total Repayments` |
| `Previous Year Loan Book Display` |
| `Loan Book Growth Display` |
| `Previous Year Active Loans Display` |
| `Active Loans Growth Display` |
| `Previous Year EMI Collection Display` |
| `EMI Collection Growth Display` |
| `Previous Year Repayments Display` |
| `Repayments Growth Display` |

### 10.3 Branch performance measures

| Measure |
|---|
| `Total Branches` |
| `Total Transactions` |
| `Avearage Transactions` |
| `Best Performing Branch` |
| `Branch Rank` |

> **DAX formula availability:** The measure names above are taken from the PBIX report definitions. Exact DAX expressions and detailed business definitions are not reproduced because the inspected report metadata does not expose the complete formula text. For formula-level documentation, copy the original expressions from the measure formula bar in Power BI Desktop. This avoids replacing the project's actual logic with assumed formulas.

---

## 11. Interactivity and Navigation

The report is designed to support interactive exploration.

### Slicers

The available slicers let users narrow the report to a selected business context:

- **Date:** filters the reporting period.
- **Region:** focuses analysis on a geographic region.
- **Zone:** narrows the geographic selection.
- **City:** supports city-level analysis on the Branch Performance page.
- **BranchName:** focuses on a selected branch.
- **ProductName:** focuses on a selected banking product on deposit and loan pages.

### Visual interactions

Depending on the visual interaction settings configured in the PBIX, selecting a chart category, map point, or matrix row can cross-filter or highlight related visuals.

### Page navigation

The report includes page-navigation controls for moving between the three analytical pages. Navigation destinations are configured within the PBIX.

---

## 12. Design and User Experience

The report follows a consistent corporate banking visual language.

| Design element | Implementation |
|---|---|
| Canvas | 1920 × 1080 |
| Page backgrounds | Background images assigned to report pages |
| Primary heading colour | Dark blue (`#002D72`) |
| Supporting palette | Blue (`#0878D1`), pink (`#D9298A`), purple (`#673AB7`), teal (`#00A6B8`) |
| KPI presentation | Card visuals |
| Filtering | Dropdown slicers |
| Geographic analysis | Map visuals |
| Detailed comparison | Matrix / table visuals |
| Trend analysis | Line and column charts |

The listed palette values are present in the report's visual formatting metadata; individual visuals may use only a subset of these colours.

---

## 13. How to Use the Report

1. Open `HDFC BANK PROJECT.pbix` in **Microsoft Power BI Desktop**.
2. Select the required dashboard page using the report tabs or navigation controls.
3. Choose a date or year from the Date slicer.
4. Apply the relevant Region, Zone, City, BranchName, or ProductName filters available on that page.
5. Review the KPI cards to understand the selected reporting context.
6. Use the charts to analyse trends and category contribution.
7. Select a chart category, map point, or matrix row to explore related information, subject to the report's interaction settings.
8. Change or clear the filters to return to a broader view.

---

## 14. Data Refresh and Validation

The source CSV was not included in the inspected upload. The steps below describe the standard refresh workflow; the actual source path and transformation logic must be confirmed in the original PBIX.

### Refresh workflow

1. Keep the source CSV in its intended location.
2. Open the PBIX in Power BI Desktop.
3. Select **Home → Transform data**.
4. Inspect the relevant Power Query source step and confirm the file path.
5. If the source file has moved, update the path in the relevant query.
6. Review column data types, especially dates, numeric values, amounts, and categories.
7. Confirm that the transformed query output still contains the fields used by the report.
8. Select **Close & Apply**.
9. Select **Refresh**.
10. Review all three report pages for errors, blank visuals, unexpected totals, or broken filters.
11. Save the refreshed PBIX.

### Data validation checklist

- [ ] Date columns are correctly typed as Date.
- [ ] Amount and transaction columns use appropriate numeric data types.
- [ ] Deposit and loan amounts use the intended units.
- [ ] Branch, region, zone, city, and product labels are consistent.
- [ ] Deposit targets align with the intended reporting period and business context.
- [ ] Duplicate or missing records are investigated.
- [ ] KPI totals reconcile with the source data and agreed business definitions.
- [ ] All three report pages render correctly after refresh.

---

## 15. Repository Structure

Recommended GitHub repository layout:

```text
HDFC-Bank-Corporate-Analytics/
│
├── README.md
│
├── PowerBI/
│   └── HDFC BANK PROJECT.pbix
│
├── Dataset/
│   └── BranchDepositTargets.csv
    └── DimAccount.csv
    └── DimBranch.csv
    └── DimDate.csv
    └── DimProduct.csv
    └── FactLoanRepayments.csv

│
└── Screenshots/
    ├── 01-deposit-vs-target.png
    ├── 02-loan-portfolio-breakdown.png
    └── 03-branch-performance.png
```

Replace `<original-source-file>.csv` with the actual source filename when the dataset is added. Add exported screenshots of the final report pages to make the repository easier to review.

**Data privacy:** Before publishing the PBIX or source data publicly, confirm that the data is synthetic, public, anonymised, or otherwise authorised for disclosure. Do not publish confidential customer, account, transaction, or bank information.

---

## 16. Business Value

The report provides a consolidated view of three important banking performance areas.

| Analytical area | Value provided |
|---|---|
| Deposit monitoring | Helps compare deposit performance with targets and review growth |
| Loan portfolio monitoring | Brings loan-book, active-loan, EMI collection, and repayment indicators together |
| Product analysis | Helps compare product contribution within deposit and loan reporting |
| Branch performance | Supports comparisons across branches and geographic areas |
| Transaction analysis | Helps review transaction volume, average activity, and transaction-type distribution |
| Interactive reporting | Allows users to explore metrics by selected dates and business dimensions |

The dashboard is intended as a reporting and analytical aid. Decisions should be based on validated source data and approved business definitions.

---

## 17. Limitations and Documentation Notes

The following items require confirmation from the original dataset or Power BI Desktop before this repository can be considered a complete technical specification:

1. Original CSV filename and source location.
2. Dataset record count and date coverage.
3. Complete column list for all seven model tables.
4. Full Power Query transformation and cleaning steps.
5. Exact relationship keys, cardinality, and cross-filter direction.
6. Original DAX expressions and KPI business definitions.
7. Data provenance and permission to share the dataset.

These details are deliberately not guessed. The report-page and model metadata support the page, visual, measure-name, and table inventory documented above, but do not establish every underlying data-engineering detail.

---

## 18. Potential Enhancements

Possible future improvements, subject to business requirements and data availability:

- Add an executive summary page with consolidated banking KPIs.
- Add drill-through pages for detailed branch analysis.
- Add report tooltips with additional KPI context.
- Add data-quality and last-refresh indicators.
- Create a KPI glossary containing approved definitions and calculation rules.
- Document the full data model with a verified relationship diagram.
- Add month-over-month and year-over-year comparison controls.
- Configure and document scheduled refresh after validating the source and gateway setup.

---

## 19. Conclusion

The **HDFC Bank Corporate Banking Analytics Dashboard** is a three-page Power BI project covering deposit-versus-target performance, loan portfolio analysis, and branch performance.

By combining KPI cards, trend charts, product contribution visuals, maps, slicers, and branch-level comparison tables, the report provides an interactive way to review banking performance across key business dimensions.

The supplied PBIX provides the report foundation. Adding the original source CSV, verified model relationships, exact DAX definitions, and exported report screenshots will make the repository more complete and reproducible.

---
## Author

**Vishakha Maisuriya**

GitHub: [@vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)

Project Repository:
[HDFC Bank Corporate Banking Analytics Dashboard](https://github.com/vishakhamaisuriya17-hub/HDFC-Bank-Corporate-Banking-Analytics-Dashboard-Power-BI)

<div align="center">

**HDFC BANK — CORPORATE BANKING ANALYTICS**

*Built with Microsoft Power BI*

</div>

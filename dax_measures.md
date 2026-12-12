# DAX Measures Documentation — Walmart Finance Dashboard

This document inventories the calculations used across `Finance_PowerBi Project.pbix`, extracted directly from the PBIR report definitions (`Report/definition/pages/*/visuals/*/visual.json`).

> **Extraction & Verification Note:** Inside `.pbix` archives, the `DataModel` file is stored in an XPress9-compressed binary format. As a result, exact DAX formula strings for explicit measures cannot be extracted without opening the file in Power BI Desktop or DAX Studio. Below, **explicit DAX measures** (referenced as `Measure` in visual queries) are clearly separated from **implicit Power BI aggregations** and **quick calculations** (`%GT`). No DAX formulas have been guessed or fabricated.

---

## 1. Explicit DAX Measures Verified in the Report

| Category | Measure Name | Host Table | Visual Usage | What It Calculates & Business Purpose | DAX Formula Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Customer Measures** | `Total Customers` | `Customers` | Customer Dashboard (KPI Card, Acquisition Trend Line Chart) | Counts customers across the active filter context to track customer base size and monthly onboarding trends. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |
| **Account Measures** | `Total Accounts` | `Accounts` | Customer Dashboard (KPI Card) | Counts total accounts linked to the selected customer/branch filters to measure product penetration. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |
| **Account Measures** | `Total Savings Account` *(displayed as `Savings Accounts`)* | `Accounts` | Accounts Dashboard (KPI Card) | Counts accounts where `AccountType = "Savings"` to highlight core deposit account volume. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |
| **Transaction Measures** | `Total Transactions` | `Transactions` | Customer Dashboard (KPI Card) | Counts transactions across the active filter context to measure overall transaction activity. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |
| **Transaction Measures** | `Total Completed Transactions` | `Transactions` | Transactions Dashboard (KPI Card) | Counts transactions where `Status = "Completed"` to track successful payment execution. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |
| **Financial Measures** | `Total Debit` | `Transactions` | Customer Dashboard (Bar Chart by `Segment`, Column Chart by `AccountType`) | Sums transaction `Amount` for `TransactionType = "Debit"` to compare outgoing spend across customer tiers and account types. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |
| **Percentage & Time-Based Measures** | `Sum of Amount MoM%` *(displayed as `Amount MoM%`)* | `Accounts` | Main Dashboard (Matrix / Pivot Table) | Calculates Month-over-Month percentage change in transaction amount across `TransactionDate` Year and Month. | **Unverified** *(extract from `DataModel` in Power BI Desktop)* |

---

## 2. Implicit Aggregations & Calculated Columns Used in Visuals

In addition to explicit measures, several KPI cards and charts use Power BI's built-in field aggregations (`Sum`, `Average`, `Count`, `Median`) or `%GT` (Percent of Grand Total) quick calculations:

| Dashboard Page | Display Name / Visual | Source Table & Column | Aggregation / Expression Type |
| :--- | :--- | :--- | :--- |
| **Main Dashboard** | `Sum of OpeningBalance` (KPI Card) | `Accounts[OpeningBalance]` | Implicit `Sum` |
| **Main Dashboard** | `Median of CreditScore` (KPI Card) | `Customers[CreditScore]` | Implicit `Median` |
| **Main Dashboard** | `Sum of Amount` (KPI Card, Line Chart, Matrix) | `Transactions[Amount]` | Implicit `Sum` |
| **Main Dashboard** | `Count of CustomerID` (Bar Chart) | `Customers[CustomerID]` | Implicit `Count (Distinct/Non-Blank)` |
| **Main Dashboard** | `Count of AccountID` (Donut Chart) | `Accounts[AccountID]` | Implicit `Count (Distinct/Non-Blank)` |
| **Main Dashboard** | `Count of TransactionID` (Donut Chart) | `Transactions[TransactionID]` | Implicit `Count (Distinct/Non-Blank)` |
| **Customer Dashboard** | `Opening Balance` (KPI Card) | `Customers[Opening Balance]` | Implicit `Sum` on an added column in `Customers` *(exact column logic unverified)* |
| **Customer Dashboard** | `%GT Count of CustomerID` (Segment & City Charts) | `Customers[CustomerID]` | `% of Grand Total` (`Count / ScopedEval(Count)`) |
| **Customer Dashboard** | `%GT Count of Gender` (Donut Chart) | `Customers[Gender]` | `% of Grand Total` (`Count / ScopedEval(Count)`) |
| **Customer Dashboard** | `%GT Count of AccountType` (Donut Chart) | `Accounts[AccountType]` | `% of Grand Total` (`Count / ScopedEval(Count)`) |
| **Accounts Dashboard** | `Total Accounts` (KPI Card) | `Accounts[AccountID]` | Implicit `Count` |
| **Accounts Dashboard** | `Total Opening Balance` (KPI Card) | `Accounts[OpeningBalance]` | Implicit `Sum` |
| **Accounts Dashboard** | `Average Opening Balance` (KPI Card) | `Accounts[OpeningBalance]` | Implicit `Average` |
| **Transactions Dashboard** | `Total Transactions` (KPI Card) | `Transactions[TransactionID]` | Implicit `Count` |
| **Transactions Dashboard** | `Total Amount` (KPI Card, Line, Bar, Donut Charts) | `Transactions[Amount]` | Implicit `Sum` |
| **Transactions Dashboard** | `Average Amount` (KPI Card) | `Transactions[Amount]` | Implicit `Average` |

---

## 3. How to Export Exact DAX Formulas from the PBIX

To populate the exact DAX formula strings above:
1. Open `Finance_PowerBi Project.pbix` in **Power BI Desktop**.
2. Open **Model view** or **DAX query view**, or connect **DAX Studio** to the open model.
3. Run `SELECT MEASURE_NAME, EXPRESSION FROM $SYSTEM.MDSCHEMA_MEASURES` in DAX Studio (or copy each measure from the formula bar) and paste the formulas into this file.

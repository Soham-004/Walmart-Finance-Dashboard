# Walmart Finance Dashboard — Power BI Analytics Project

A multi-page financial analytics and business intelligence project built in Microsoft Power BI using a synthetic banking dataset (`Walmart Dataset.xlsx`, amounts in INR, covering January 2024 – December 2025).

> **Data Attribution Note:** The source workbook (`Walmart Dataset.xlsx`) is a synthetic Power BI practice dataset created for analytical training (`Finance Practice File - Power BI (Beginner)`). It does **not** represent Walmart's actual internal financial data or an enterprise production system.

---

## Project Overview

This project models customer demographics, bank account portfolios, and transaction activity across four interactive Power BI report pages:

1. **Main Dashboard** — Executive overview of opening balances, credit score distribution, transaction volume, monthly `Amount MoM%` trends, and drill-through navigation cards.
2. **Customer Dashboard** — Customer segmentation, gender and city distribution, acquisition trends, and debit spending behavior across segments and account types.
3. **Accounts Dashboard** — Account type composition, branch-level distribution, account opening trends, and opening balance analysis.
4. **Transactions Dashboard** — Transaction volume, monetary flow, category-level spending, payment mode share, and completion vs. failure tracking.

---

## Project Objectives

- Build a relational star/snowflake-style data model connecting **Customers**, **Accounts**, and **Transactions**.
- Identify and document planted data quality issues in the raw Excel workbook (duplicates, inconsistent casing, trailing whitespace, mixed date formats, currency symbols, and missing values).
- Track key financial, customer, account, and transaction KPIs across four dedicated dashboard views.
- Enable interactive cross-filtering via slicers and seamless page navigation from the Main Dashboard.

---

## Business Problem

Financial institutions and retail banking teams need unified visibility into how customer demographics, account types, and payment channels drive cash flow and transaction reliability. Raw operational exports frequently contain formatting inconsistencies, duplicate records, and unstandardized keys that break relational joins and distort KPIs. This project addresses both the data preparation challenges and the reporting requirements across customer, account, and transaction dimensions.

---

## Tools and Technologies Used

| Tool / Technology | Purpose |
| :--- | :--- |
| **Microsoft Power BI Desktop** (PBIR format, Fluent2 theme) | Data modeling, DAX measures, and 4-page interactive dashboard design |
| **Microsoft Excel** (`Walmart Dataset.xlsx`) | Source workbook containing `Customers`, `Accounts`, `Transactions`, and `README` sheets |
| **Power Query / M** | Data cleaning, type conversion, and key standardization *(exact M scripts unverified from compressed `DataModel`)* |
| **DAX (Data Analysis Expressions)** | Explicit KPI measures and time-intelligence calculations (`Amount MoM%`, `Total Debit`, `Total Completed Transactions`) |

---

## Dataset Overview

The source file `Walmart Dataset.xlsx` contains **4 worksheets**: `README`, `Customers`, `Accounts`, and `Transactions`. All monetary values are in **INR (₹)**.

| Worksheet | Raw Rows | Expected Cleaned Rows | Primary Key | Date Coverage |
| :--- | ---: | ---: | :--- | :--- |
| `Customers` | 53 | 50 | `CustomerID` | `JoinDate`: 2018-06-07 to 2024-04-13 |
| `Accounts` | 80 | 80 | `AccountID` | `OpenDate`: 2018-09-21 to 2025-06-30 |
| `Transactions` | 606 | 595 | `TransactionID` | `TransactionDate`: 2024-01-01 to 2025-12-31 |
| `README` | 53 | *(Documentation only)* | — | — |

---

## Dataset Structure

For complete column-level metadata, data types, and statistical distributions, see [Documentation/Data\_Dictionary.md](https://www.google.com/search?q=Documentation%2FData_Dictionary.md).

- **Customers (`53` raw rows / `50` unique `CustomerID`s):** Customer demographics (`CustomerName`, `Gender`, `City`), `Segment` (`Retail`, `Premium`, `Business`), `JoinDate`, and `CreditScore` (range `593`–`887`, raw median `713`, cleaned median `711.5`).
- **Accounts (`80` rows / `80` unique `AccountID`s):** Account metadata (`CustomerID` foreign key, `AccountType`, `BranchCity`, `OpenDate`, and `OpeningBalance` in INR).
- **Transactions (`606` raw rows / `598` unique `TransactionID`s / `595` with non-null `Amount`):** Financial events (`AccountID` foreign key, `TransactionDate`, `Category`, `TransactionType`, `Amount`, `PaymentMode`, and `Status`).

---

## Data Cleaning and Transformation

### 1. Data Quality Issues Identified in `Walmart Dataset.xlsx`

Direct inspection of the Excel workbook (and cross-verification against its `README` sheet) identified the following raw data issues:

| Table | Column | Issue Identified | Affected Rows |
| :--- | :--- | :--- | ---: |
| `Customers` | All columns | Exact duplicate customer records (`C014`, `C038`, `C045`) | 3 |
| `Customers` | `CustomerName` | Leading/trailing whitespace | 5 |
| `Customers` | `CustomerName` | Inconsistent capitalization (ALL CAPS or lowercase) | 8 |
| `Customers` | `Gender` | Abbreviated values (`M` = 3, `F` = 5) alongside `Male` / `Female` | 8 |
| `Customers` | `City` | Legacy spelling `Bangalore` instead of `Bengaluru` | 4 |
| `Customers` | `City` | Missing (`null`) city values | 3 |
| `Accounts` | `AccountType` | Mixed casing (`savings`, `credit card`, `current`, `CURRENT`, `Credit card`) | 8 |
| `Accounts` | `OpeningBalance` | Missing (`null`) opening balances | 3 |
| `Transactions` | All columns | Exact duplicate `TransactionID` records | 8 |
| `Transactions` | `AccountID` | Leading/trailing spaces (7 rows) or lowercase `a067` (1 row), breaking joins | 8 |
| `Transactions` | `TransactionType` | Mixed variants (`DEBIT`, `debit`, `Dr`, `CREDIT`, `Cr`) | 40 |
| `Transactions` | `Amount` | Stored as text with `₹` symbol and thousands commas | 12 |
| `Transactions` | `Amount` | Negative numeric values (`-1420.11`, `-66400.07`, `-42390.27`, `-431.05`) | 4 |
| `Transactions` | `Amount` | Missing (`null`) amount values | 3 |
| `Transactions` | `TransactionDate` | Stored as `dd-mm-yyyy` text strings instead of Excel dates | 27 |

### 2. Evidence of Cleaning in the Power BI Report

Because the binary `DataModel` in `Finance_PowerBi Project.pbix` uses XPress9 compression, the exact Power Query M steps could not be extracted directly. However, report-level visual definitions confirm:
- **Standardized Categories:** Visual filters on the Customer Dashboard explicitly reference canonical values `AccountType IN ('Credit Card', 'Current', 'Savings')` and `Segment IN ('Business', 'Premium', 'Retail')`.
- **Custom Column on Customers:** The Customer Dashboard's `Opening Balance` card references `Customers[Opening Balance]`, indicating an added column (either via Power Query merge or a DAX calculated column) aggregating account opening balances onto `Customers`.
- **Unverified Transformations:** Exact deduplication, `Amount` sign normalization, and `TransactionDate` locale parsing inside Power Query remain **unverified** without opening the PBIX in Power BI Desktop.

---

## Data Model and Relationships

The `DiagramLayout` inside `Finance_PowerBi Project.pbix` confirms the three-table model containing **Customers**, **Accounts**, and **Transactions**.

```text
Customers (1) ────────< Accounts (*) ────────< Transactions (*)
   [CustomerID]            [CustomerID]           [AccountID]
                           [AccountID]
```

| Relationship | From (Many Side) | To (One Side) | Cardinality | Cross-Filter Direction |
| :--- | :--- | :--- | :--- | :--- |
| Customer to Account | `Accounts[CustomerID]` | `Customers[CustomerID]` | Many-to-One (`*:1`) | Unverified *(typically Single)* |
| Account to Transaction | `Transactions[AccountID]` | `Accounts[AccountID]` | Many-to-One (`*:1`) | Unverified *(typically Single)* |

- **How the tables work together:** Filtering a customer attribute (such as `City`, `Segment`, or `Gender` on the Customer Dashboard) propagates through `Customers[CustomerID]` → `Accounts[CustomerID]` → `Transactions[AccountID]`, enabling segment-level and city-level debit and transaction analysis.
- **Note on Date Tables:** Visuals use Power BI's auto-generated local date hierarchies (`Date Hierarchy`: Year, Quarter, Month, Day) on `Customers[JoinDate]`, `Accounts[OpenDate]`, and `Transactions[TransactionDate]` rather than a dedicated DAX `Calendar` table.

---

## Dashboard Overview

All four report pages in `Finance_PowerBi Project.pbix` are built at `1920 × 1080` resolution.

### 1. Main Dashboard
- **KPI Cards (3):**
  - `Sum of OpeningBalance` (`Accounts[OpeningBalance]`, Sum)
  - `Median of CreditScore` (`Customers[CreditScore]`, Median)
  - `Sum of Amount` (`Transactions[Amount]`, Sum)
- **Visuals:**
  - **Line Chart:** `Sum of Amount` by `TransactionDate` (`Year > Quarter > Month > Day` hierarchy; visual-level drill filter currently set to `Year = 2024`).
  - **Matrix (`pivotTable`):** `TransactionDate Year` > `Month` rows with `Sum of Amount` and `Amount MoM%` (`Accounts[Sum of Amount MoM%]`).
  - **Clustered Bar Chart:** `Count of CustomerID` by `City` (overlaid with a transparent Page Navigation action button to **Customer Dashboard**).
  - **Donut Chart:** `Count of AccountID` by `AccountType` (overlaid with a transparent Page Navigation action button to **Accounts Dashboard**).
  - **Donut Chart:** `Count of TransactionID` by `PaymentMode` and `AccountType` (overlaid with a transparent Page Navigation action button to **Transactions Dashboard**).
- **Slicer (1):** `JoinDate Year` (`Customers[JoinDate]`).

### 2. Customer Dashboard
- **KPI Cards (4):**
  - `Total Customers` (`Customers[Total Customers]` measure)
  - `Total Accounts` (`Accounts[Total Accounts]` measure)
  - `Total Transactions` (`Transactions[Total Transactions]` measure)
  - `Opening Balance` (`Customers[Opening Balance]`, Sum)
- **Visuals (8 charts):**
  - **Column Chart:** `%GT Count of CustomerID` by `Segment`
  - **Donut Chart:** `%GT Count of Gender` by `Gender`
  - **Column Chart:** `%GT Count of CustomerID` by `City`
  - **Donut Chart:** `%GT Count of AccountType` by `AccountType`
  - **Line Chart:** `Sum of Amount` by `Count of TransactionDate` *(note: X-axis aggregates `TransactionDate` as Count in the PBIX definition)*
  - **Bar Chart:** `Total Debit` by `Segment` (filtered to `Business`, `Premium`, `Retail`)
  - **Column Chart:** `Total Debit` by `AccountType` (filtered to `Credit Card`, `Current`, `Savings`)
  - **Line Chart:** `Total Customers` by `JoinDate Month`
- **Slicers (4):** `City`, `Segment`, `Gender`, `OpenDate Year`.

### 3. Accounts Dashboard
- **KPI Cards (4):**
  - `Total Accounts` (`Accounts[AccountID]`, Count)
  - `Total Opening Balance` (`Accounts[OpeningBalance]`, Sum)
  - `Average Opening Balance` (`Accounts[OpeningBalance]`, Average)
  - `Savings Accounts` (`Accounts[Total Savings Account]` measure)
- **Visuals (4 charts):**
  - **Pie Chart:** `Count of AccountType` by `AccountType`
  - **Column Chart:** `Count of AccountID` by `BranchCity`
  - **Line Chart:** `Count of AccountID` by `OpenDate` (`Year > Month` hierarchy)
  - **Clustered Bar Chart:** `Sum of OpeningBalance` by `AccountType`
- **Slicers (3):** `OpenDate Year`, `AccountType`, `BranchCity`.

### 4. Transactions Dashboard
- **KPI Cards (4):**
  - `Total Transactions` (`Transactions[TransactionID]`, Count)
  - `Total Amount` (`Transactions[Amount]`, Sum)
  - `Average Amount` (`Transactions[Amount]`, Average)
  - `Total Completed Transactions` (`Transactions[Total Completed Transactions]` measure)
- **Visuals (4 charts):**
  - **Line Chart:** `Sum of Amount` by `TransactionDate` (`Year > Month` hierarchy)
  - **Clustered Bar Chart:** `Sum of Amount` by `Category`
  - **Donut Chart:** `Sum of Amount` by `PaymentMode`
  - **Column Chart:** `Count of AccountID` by `Status` *(plots `AccountID` count per status)*
- **Slicers (4):** `TransactionDate`, `TransactionType`, `PaymentMode`, `Status`.

---

## KPI Definitions

| KPI Name | Dashboard Page | Underlying Field / Measure | Aggregation / Logic |
| :--- | :--- | :--- | :--- |
| **Total Opening Balance** | Main, Accounts | `Accounts[OpeningBalance]` | Sum of initial account balances (INR) |
| **Median Credit Score** | Main | `Customers[CreditScore]` | Median customer credit score |
| **Total Customers** | Customer | `Customers[Total Customers]` | Explicit measure (customer count) |
| **Total Accounts** | Customer, Accounts | `Accounts[Total Accounts]` / `AccountID` | Explicit measure / count of accounts |
| **Savings Accounts** | Accounts | `Accounts[Total Savings Account]` | Explicit measure (Savings account count) |
| **Average Opening Balance** | Accounts | `Accounts[OpeningBalance]` | Arithmetic mean of opening balances |
| **Total Transactions** | Customer, Transactions | `Transactions[Total Transactions]` / `TransactionID` | Explicit measure / count of transactions |
| **Total Amount** | Main, Transactions | `Transactions[Amount]` | Sum of transaction amounts (INR) |
| **Average Amount** | Transactions | `Transactions[Amount]` | Mean transaction amount (INR) |
| **Total Completed Transactions** | Transactions | `Transactions[Total Completed Transactions]` | Explicit measure (`Status = "Completed"`) |
| **Total Debit** | Customer | `Transactions[Total Debit]` | Explicit measure (`TransactionType = "Debit"`) |
| **Amount MoM%** | Main | `Accounts[Sum of Amount MoM%]` | Month-over-Month % change in transaction amount |

---

## DAX Measures

Seven explicit DAX measures were identified from the PBIR visual queries (`Finance_PowerBi Project.pbix`), alongside implicit aggregations and `%GT` quick calculations. Because `DataModel` is XPress9-compressed, exact DAX syntax could not be extracted directly and is marked as unverified.

See [Documentation/DAX\_Measures.md](https://www.google.com/search?q=Documentation%2FDAX_Measures.md) for the full categorized inventory.

---

## Business Insights and Findings

All figures below are calculated directly from the cleaned `Walmart Dataset.xlsx` records (`50` unique customers, `80` accounts, `595` non-null deduplicated transactions):

### Customer Insights
- **Geographic Concentration:** Out of `50` unique customers, **Kolkata** (`12`, `24.0%`) and **Bengaluru** (`11`, `22.0%`, after merging `Bangalore`) account for nearly half of the customer base, followed by **Chennai**, **Mumbai**, and **Delhi** (`8` each, `16.0%`), with `3` customers (`6.0%`) missing a city.
- **Gender & Segments:** Male customers represent `56.0%` (`28`) and Female customers `44.0%` (`22`). **Retail** is the dominant segment (`29` customers, `58.0%`), followed by **Premium** (`14`, `28.0%`) and **Business** (`7`, `14.0%`).
- **Credit Scores:** Customer credit scores range from `593` to `887` with a cleaned mean of `726.24` and median of `711.50`. Retail customers average `735.03`, Business `731.43`, and Premium `705.43`.
- **Acquisition Peak:** Customer onboarding peaked in **2023** (`13` new customers, `26.0%`) and **2019** (`9`, `18.0%`).

### Account Insights
- **Account Mix:** **Savings** accounts make up exactly half of all accounts (`40` of `80`, `50.0%`), followed by **Credit Card** (`23`, `28.8%`) and **Current** (`17`, `21.3%`).
- **Opening Balance Distribution:** Total opening balance across all `80` accounts is **₹8,106,718.04** (mean **₹101,333.98**; median **₹71,585.87**). Savings accounts hold **₹5,324,655.71** (`65.7%` of total), Current accounts hold **₹2,782,062.33** (`34.3%`, with a higher average balance of **₹163,650.73** vs. **₹133,116.39** for Savings), and Credit Card accounts carry **₹0.00**.
- **Branch Concentration:** **Kolkata** leads both in account count (`26` accounts, `32.5%`) and opening balance (**₹3,187,195.03**, `39.3%`), followed by **Delhi** (`17` accounts, **₹2,034,060.93**). **Mumbai** has the lowest average opening balance (**₹51,128.37** across `12` accounts).

### Transaction Insights
- **Cash Flow (Completed Transactions):** Across `566` completed transactions (`95.1%` completion rate; `29` failed, `4.9%`), **Total Credits** equal **₹3,748,094.69** and **Total Debits** equal **₹4,592,928.64**, resulting in a **Net Cash Flow of -₹844,833.95** (matching the workbook's answer key).
- **All-Status Volume:** Across all `595` cleaned transactions, total volume is **₹8,677,768.82** (`mean = ₹14,584.49`, `median = ₹4,473.85`). Volume grew from **₹4,009,822.59** (`268` transactions) in 2024 to **₹4,667,946.23** (`327` transactions) in 2025 (`+16.4%` YoY).
- **Top Categories by Amount:** **Salary** leads total transaction value at **₹3,790,974.53** (`53` transactions, `43.7%` of total value), followed by **Shopping** (**₹1,226,905.29**, `88` tx), **Travel** (**₹907,297.28**, `37` tx), **Rent** (**₹634,889.29**, `20` tx), and **EMI** (**₹577,209.47**, `23` tx). By frequency, **Groceries** (`111` tx) and **Dining** (`114` tx) are the most common.
- **Payment Mode Split:** **Card** (`240` tx, `40.3%`) and **UPI** (`220` tx, `37.0%`) lead transaction count, but **Net Banking** dominates monetary value at **₹5,078,798.80** (`58.5%` of total amount, averaging **₹39,990.54** per transaction vs. **₹7,474.82** for Card and **₹8,085.28** for UPI).
- **Segment Spending:** Although Retail customers execute the most debits (`271` tx, **₹1,693,801.28**), **Business** customers have the highest average debit size (**₹13,117.39** across `111` tx, **₹1,456,029.90** total), followed closely by **Premium** (**₹11,903.23** across `141` tx, **₹1,678,354.81** total).

---

## Dashboard Screenshots

> **Note:** Embedded report screenshots are not stored inside `.pbix` archives. Capture each page in Power BI Desktop (`File` → `Export` → `Export to PDF` or `Snipping Tool` at `1920 × 1080`) and save them to `Screenshots/` using the filenames below.

### Main Dashboard
*Placeholder — save screenshot as `Screenshots/Main_Dashboard.png`*
`![Main Dashboard](Screenshots/Main_Dashboard.png)`

### Customer Dashboard
*Placeholder — save screenshot as `Screenshots/Customer_Dashboard.png`*
`![Customer Dashboard](Screenshots/Customer_Dashboard.png)`

### Accounts Dashboard
*Placeholder — save screenshot as `Screenshots/Accounts_Dashboard.png`*
`![Accounts Dashboard](Screenshots/Accounts_Dashboard.png)`

### Transactions Dashboard
*Placeholder — save screenshot as `Screenshots/Transactions_Dashboard.png`*
`![Transactions Dashboard](Screenshots/Transactions_Dashboard.png)`

### Data Model View
*Placeholder — save screenshot from Power BI Desktop Model View as `Screenshots/Data_Model.png`*
`![Data Model](Screenshots/Data_Model.png)`

---

## Key Learnings

- **Key Hygiene Before Modeling:** Unstandardized foreign keys (`Transactions[AccountID]` with leading/trailing spaces and lowercase `a067`) silently break `1:*` relationships in Power BI unless trimmed and uppercased in Power Query.
- **Implicit vs. Explicit Measures:** Mixing implicit aggregations (`Sum of Amount`) with explicit measures (`Total Debit`, `Total Completed Transactions`) works for basic cards, but explicit DAX measures ensure consistent filter context and reusability.
- **Visual Axis & Filter Awareness:** Checking visual-level filters (such as the `2024` drill filter on the Main Dashboard line chart or `Count of TransactionDate` on the Customer Dashboard line chart) prevents misinterpreting trend visuals.

---

## Project Folder Structure

```text
Walmart-Finance-Dashboard/
│
├── README.md
│
├── Dashboard/
│   └── Finance_PowerBi Project.pbix
│
├── Dataset/
│   └── Walmart Dataset.xlsx
│
├── Screenshots/
│   ├── Main_Dashboard.png
│   ├── Customer_Dashboard.png
│   ├── Accounts_Dashboard.png
│   ├── Transactions_Dashboard.png
│   └── Data_Model.png
│
└── Documentation/
    ├── DAX_Measures.md
    └── Data_Dictionary.md
```

---

## How to Access and Use the Project

1. Clone or download this repository.
2. Open `Dashboard/Finance_PowerBi Project.pbix` in **Microsoft Power BI Desktop**.
3. If prompted to update the data source path, go to **Transform data → Data source settings** and point the Excel connector to your local `Dataset/Walmart Dataset.xlsx`.
4. Click **Refresh** to reload the dataset, then use the slicers on each page or click the bottom overview cards on the **Main Dashboard** to navigate between pages.

---

## Future Improvements

- **Dedicated DAX Calendar Table:** Replace Power BI's auto-date hierarchies with a unified `Calendar` table (`CALENDAR` + `ADDCOLUMNS`) sorted by `Month Number` for cleaner YTD and YoY time intelligence.
- **Fix Minor Visual Configurations:** Clear the `2024` drill filter on the Main Dashboard line chart so both 2024 and 2025 display by default, switch the Customer Dashboard line chart X-axis from `Count of TransactionDate` to `TransactionDate` hierarchy, and change the Transactions Dashboard Status chart from `Count of AccountID` to `Count of TransactionID`.
- **Add Net Cash Flow & Failed % KPIs:** Surface `Total Credits`, `Total Debits`, `Net Cash Flow`, and `Failed Transaction %` directly on the Transactions Dashboard.

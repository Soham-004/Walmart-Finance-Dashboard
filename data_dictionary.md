# Data Dictionary — Walmart Finance Dashboard

This data dictionary documents the three data tables in `Walmart Dataset.xlsx` (`Customers`, `Accounts`, and `Transactions`). All monetary values are denominated in **Indian Rupees (INR / ₹)**.

> **Source Note:** `Walmart Dataset.xlsx` is a synthetic banking practice workbook (`Finance Practice File - Power BI (Beginner)`). It also includes a `README` worksheet containing data-cleaning notes and trainer answer keys; that sheet is excluded from the Power BI data model.

---

## 1. Customers Table

- **Grain:** One row per customer (`CustomerID`).
- **Raw Row Count:** `53` rows (`3` exact duplicate rows: `C014`, `C038`, `C045`).
- **Cleaned Row Count:** `50` unique customers.
- **Primary Key:** `CustomerID`

| Column Name | Raw Excel Type | Expected / Cleaned Type | Nulls (Raw) | Unique (Raw) | Description & Observed Values |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `CustomerID` | Text (`object`) | Text | 0 | 50 | Unique customer identifier (`C001`–`C050`). |
| `CustomerName` | Text (`object`) | Text | 0 | 50 | Customer full name. Raw data has 5 rows with leading/trailing spaces and 8 rows not in Title Case. |
| `Gender` | Text (`object`) | Text | 0 | 4 | Customer gender. Raw values: `Male` (26), `Female` (19), `F` (5), `M` (3). Cleaned: `Male` (28), `Female` (22). |
| `City` | Text (`object`) | Text | 3 | 6 | Customer residence city. Raw values: `Kolkata` (14), `Chennai` (8), `Mumbai` (8), `Delhi` (8), `Bengaluru` (8), `Bangalore` (4), `null` (3). |
| `Segment` | Text (`object`) | Text | 0 | 3 | Customer banking tier: `Retail` (29 unique), `Premium` (14 unique), `Business` (7 unique). |
| `JoinDate` | DateTime (`datetime64`) | Date | 0 | 49 | Date customer joined (`2018-06-07` to `2024-04-13`). |
| `CreditScore` | Integer (`int64`) | Whole Number | 0 | 48 | Customer credit score. Cleaned range: `593`–`887` (mean `726.24`, median `711.50`). |

---

## 2. Accounts Table

- **Grain:** One row per bank or credit card account (`AccountID`). A single customer may hold multiple accounts.
- **Raw Row Count:** `80` rows (`0` duplicate rows).
- **Cleaned Row Count:** `80` unique accounts across `50` unique customers (`0` orphan `CustomerID`s).
- **Primary Key:** `AccountID`
- **Foreign Key:** `CustomerID` → `Customers[CustomerID]`

| Column Name | Raw Excel Type | Expected / Cleaned Type | Nulls (Raw) | Unique (Raw) | Description & Observed Values |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `AccountID` | Text (`object`) | Text | 0 | 80 | Unique account identifier (`A001`–`A080`). |
| `CustomerID` | Text (`object`) | Text | 0 | 50 | Foreign key linking to `Customers[CustomerID]`. |
| `AccountType` | Text (`object`) | Text | 0 | 8 | Account category. Raw casing variants (`Savings`, `savings`, `Credit Card`, `credit card`, `Credit card`, `Current`, `current`, `CURRENT`). Cleaned: `Savings` (40), `Credit Card` (23), `Current` (17). |
| `BranchCity` | Text (`object`) | Text | 0 | 5 | Branch location: `Kolkata` (26), `Delhi` (17), `Bengaluru` (13), `Chennai` (12), `Mumbai` (12). |
| `OpenDate` | DateTime (`datetime64`) | Date | 0 | 78 | Date account was opened (`2018-09-21` to `2025-06-30`). |
| `OpeningBalance` | Float (`float64`) | Decimal / Currency (INR) | 3 | 55 | Initial balance at account opening. Range: `₹0.00` to `₹368,472.31` (total `₹8,106,718.04`, cleaned mean `₹101,333.98`). Credit Card accounts have `₹0.00`. |

---

## 3. Transactions Table

- **Grain:** One row per financial transaction (`TransactionID`).
- **Raw Row Count:** `606` rows (`8` exact duplicate rows).
- **Cleaned Row Count:** `595` transactions (`598` unique `TransactionID`s minus `3` rows with missing `Amount`).
- **Primary Key:** `TransactionID`
- **Foreign Key:** `AccountID` → `Accounts[AccountID]`

| Column Name | Raw Excel Type | Expected / Cleaned Type | Nulls (Raw) | Unique (Raw) | Description & Observed Values |
| :--- | :--- | :--- | ---: | ---: | :--- |
| `TransactionID` | Text (`object`) | Text | 0 | 598 | Unique transaction identifier (`T0001`–`T0598`). |
| `AccountID` | Text (`object`) | Text | 0 | 88 | Foreign key linking to `Accounts[AccountID]`. Raw data has 7 rows with spaces and 1 row in lowercase (`a067`); after trim + uppercase, all 80 accounts match with 0 orphans. |
| `TransactionDate` | Mixed (`datetime` + `str`) | Date | 0 | 424 | Transaction date (`2024-01-01` to `2025-12-31`). 579 rows are Excel datetimes; 27 rows are `dd-mm-yyyy` strings. |
| `Category` | Text (`object`) | Text | 0 | 13 | 13 categories: `Dining`, `Groceries`, `Shopping`, `Entertainment`, `Salary`, `Utilities`, `Travel`, `EMI`, `Rent`, `Healthcare`, `Refund`, `Investment`, `Interest`. |
| `TransactionType` | Text (`object`) | Text | 0 | 7 | Direction of funds. Raw variants (`Debit`, `DEBIT`, `debit`, `Dr`, `Credit`, `CREDIT`, `Cr`). Cleaned: `Debit` (523), `Credit` (72). |
| `Amount` | Mixed (`float`, `int`, `str`) | Decimal / Currency (INR) | 3 | 594 | Transaction value in INR. Raw data has 12 text rows with `₹`/commas, 4 negative numbers, and 3 nulls. Cleaned range: `₹214.86` to `₹155,946.69`. |
| `PaymentMode` | Text (`object`) | Text | 0 | 4 | Channel used: `Card` (240 cleaned), `UPI` (220), `Net Banking` (127), `System` (8). |
| `Status` | Text (`object`) | Text | 0 | 2 | Execution outcome: `Completed` (566 cleaned, `95.1%`) or `Failed` (29 cleaned, `4.9%`). |

# Finance Performance & Gap Analysis

Turns a raw finance transaction file into a clear business report that shows where the gaps are and what to do about them.

## Table of contents
- [Overview](#overview)
- [Problem statement](#problem-statement)
- [Features](#features)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Outputs](#outputs)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Limitations](#limitations)
- [Future improvements](#future-improvements)
- [Data privacy](#data-privacy)

## Overview
The project covers data validation, cleaning, analysis and reporting. It is intended for leadership and finance teams in small and mid-sized businesses.

## Problem statement
Inconsistent transaction records make it hard to control spending, track payments and judge revenue performance. This project improves the data, measures the gaps and recommends actions.

## Features
- Detection and correction of data quality errors
- Budget against actual comparison
- Year-on-year revenue analysis
- Payment status review
- Process control gaps, problem statement and 90-day action roadmap
- Report in PDF and web page formats

## Dataset
A CSV of transaction records with these main fields:

| Group | Fields |
|---|---|
| Identifiers | `TransactionID`, `InvoiceNo` |
| Dates | `Month`, `Quarter`, `PostingDate`, `DueDate` |
| Classification | `AccountType`, `AccountHead`, `Department`, `CostCentre`, `Region` |
| Amounts | `BudgetAmount`, `ActualAmount`, `Variance`, `VariancePct`, `TaxAmount`, `TotalWithTax` |
| Payment and approval | `VendorName`, `PaymentStatus`, `PaymentMode`, `ApprovedBy` |

## Data cleaning

| Issue | Treatment |
|---|---|
| Amounts about 100 times too large | Restated using tax or scale checks |
| Negative tax values | Sign reversed |
| Truncated department and account names | Standardised using cost centre and name mapping |
| Extra spaces in vendor names | Trimmed |
| Missing values | Derived from related fields where possible |
| Missing dates | Left blank, not estimated |

**Assumption:** restatement uses a tax rate of 18%, the pattern seen in valid records. This may not apply to every account head, such as salaries. Check restated values against source invoices.

## Analysis
- **Budget:** variance by department, region, account head, quarter and approver
- **Revenue:** monthly trend and same-period comparison across years
- **Payments:** paid, pending, overdue and unrecorded values
- **Controls:** missing fields, master data and approval checks

## Outputs
- PDF report with tables and charts
- Single HTML page with section links and light and dark themes

## Project structure
```text
.
├── data/          # input CSV (use sample data in public repositories)
├── src/
│   ├── clean_data.py
│   ├── build_pdf.py
│   └── build_web.py
├── reports/       # generated PDF and HTML
├── requirements.txt
└── README.md
```

## Getting started
Requirements: Python 3.9 or later and the DejaVu fonts.

`requirements.txt`:
```text
pandas
numpy
matplotlib
reportlab
```

Install and run:
```bash
pip install -r requirements.txt
python src/build_pdf.py
python src/build_web.py
```

## Limitations
- Based on a single transaction extract
- Does not measure profitability or cash position
- Restated values are estimates until verified
- Shows where gaps exist, not their root causes
- Report commentary is written for one dataset and needs review for another

## Future improvements
- Automated validation rules at data entry
- Interactive dashboard with filters
- Ageing report for overdue items
- Commentary generated from calculated values

## Data privacy
Do not commit confidential financial data, vendor names or internal reports to a public repository.

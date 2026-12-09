# Internship Task 2 – Analyze Sales and Margins

## Overview
Beginner-friendly Excel analysis of the supplied fictional retail sales dataset.

## Folder contents
- `data/retail-sales-raw.csv` – original supplied input copy
- `data/data-dictionary.csv` – supplied field definitions
- `data/cleaned-sales.csv` – deduplicated and validated working dataset
- `analysis/analysis-workbook.xlsx` – KPI overview, monthly/category/region summaries, detailed breakdowns, data quality and validation tabs
- `validation/validation-results.csv` – three validation cases with expected/observed outcomes and evidence
- `validation/validation-template-original.csv` – original blank validation template
- `reports/findings.md` – methodology, results, findings and limitations
- `requirements.txt` – Python packages used to generate the workbook and validate test cases

## How to reproduce
1. Open `analysis/analysis-workbook.xlsx` in Microsoft Excel.
2. Review `KPI Overview`, `Monthly Summary`, `Category Summary`, `Region Summary` and `Month Category`.
3. Review the `Data Quality` and `Validation Results` tabs.
4. Read `reports/findings.md` for the business findings and assumptions.

## Cleaning rules
- Preserve the original CSV unchanged.
- Remove exact duplicate rows.
- Trim category whitespace and standardize capitalization.
- Exclude invalid dates and missing unit prices from KPI calculations.
- Returned rows remain in the valid transaction population for return-rate calculation but are excluded from sales, cost and profit.

## KPI formulas
- Net sales = quantity × unit_price
- Cost = quantity × unit_cost
- Gross profit = net sales − cost
- Gross margin % = gross profit / net sales
- Return rate = returned valid transactions / all valid transactions

## Important note
The uploaded materials did not include a Task 01 cleaned dataset. The working copy in this project is prepared using the explicit rules above. If your mentor requires the exact Task 01 cleaned rows, replace the working input and rerun the analysis.

## Tools
Microsoft Excel; Python 3; pandas; openpyxl; NumPy.

## Data safety
This is a fictional practice dataset. Do not add passwords, API keys, personal information or confidential records.

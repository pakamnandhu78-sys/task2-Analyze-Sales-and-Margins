# Task 2 – Analyze Sales and Margins

## Project summary
This project analyzes a fictional retail practice dataset supplied for the Data Analyst Internship. The objective is to calculate net sales and gross profit by month and category, with regional summaries and return-rate reporting.

## Data and cleaning
- Original input: `data/retail-sales-raw.csv` (525 rows, 8 fields).
- Removed 25 exact duplicate rows.
- Excluded 10 deduplicated rows with invalid dates.
- Excluded 8 deduplicated rows with missing unit prices.
- Standardized category labels by trimming spaces and applying title case.
- Valid analysis population: 483 transactions.
- Note: A Task 01 cleaned file was not included in the uploaded materials. This project therefore documents and applies its own transparent cleaning rules; confirm with your internship mentor whether their Task 01 cleaned output should replace this working copy.

## KPI definitions
- Net sales = quantity × unit_price for valid non-returned rows.
- Cost = quantity × unit_cost for the same rows.
- Gross profit = net sales − cost.
- Gross margin % = gross profit ÷ net sales; N/A if net sales is zero.
- Return rate = returned valid transactions ÷ all valid transactions.

## Overall results
- Valid transactions used for return rate: 483
- Returned valid transactions: 39
- Return rate: 8.07%
- Net sales: ₹699,180.00
- Cost: ₹454,517.12
- Gross profit: ₹244,662.88
- Gross margin: 34.99%

## Numerical findings
1. 2026-03 had the highest monthly net sales at ₹150,400.00, with gross profit of ₹49,831.21.
2. Home was the highest-sales category at ₹190,450.00, with gross profit of ₹68,606.18.
3. West had the highest regional net sales at ₹195,320.00, with gross profit of ₹67,471.98.

## Validation
See `validation/validation-results.csv` for three recorded cases:
- T01: normal input and reconciliation against the cleaned dataset totals.
- T02: empty input; zero rows and N/A margin without a crash.
- T03: synthetic negative quantity; rejected by the documented constraint.

## Limitations and assumptions
- The data is fictional practice data, not a real client engagement.
- Returned rows are excluded from net sales, cost and gross profit, but included in return-rate calculations.
- Exact duplicate rows are removed. Repeated order IDs by themselves are not removed because the data dictionary identifies order_id as an identifier and does not state that each ID must be unique.
- Invalid dates and missing unit prices are excluded from KPI calculations because they prevent reliable month assignment or net-sales calculation.
- No real customer information or credentials are included.

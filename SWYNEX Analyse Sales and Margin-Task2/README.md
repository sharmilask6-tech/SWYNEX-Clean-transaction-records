# Retail Sales and Profitability Analysis

## Project Objective
Analyze simulated retail sales data and calculate sales, costs, gross profit, gross margin, and return rate.

## Tools Used
- Python
- Pandas
- Jupyter Notebook
- Microsoft Excel

## Input Data
retail-sales-clean.csv (cleaned dataset from Task 01).

## Data Preparation
- Excluded returned transactions from sales and profit calculations.
- Excluded records with missing unit prices.
- Excluded records with missing dates from monthly analysis.
- Standardized category names by removing extra spaces and correcting capitalization.

## Overall KPI Results

| KPI | Result |
|---|---:|
| Net Sales | 716,540.00 |
| COGS | 465,111.83 |
| Gross Profit | 251,428.17 |
| Gross Margin | 35.09% |
| Return Rate | 8.13% |

## Monthly Findings
- February had the highest gross margin (37.13%).
- March had the lowest gross margin (33.13%).
- Monthly analysis covers January to May.

## Category Findings
- Home had the highest net sales (200,830.00).
- Home had the highest gross profit (73,419.81).
- Home had the highest gross margin (36.56%).
- Office had the lowest gross margin (33.68%).

## Validation
Three checks were completed:
1. Category totals reconciliation.
2. Monthly totals reconciliation.
3. Return rate validation.

All three checks passed.

## Assumptions and Limitations
- Dataset is simulated.
- Eight records with missing unit prices were excluded from sales and profit calculations.
- Ten records had missing dates; eight non-returned records were excluded from monthly analysis.
- Monthly results include only transactions with valid dates.
- Currency was not specified in the available dataset information.

## Deliverables
- retail-sales-clean.csv
- retail-analysis.xlsx
- README.md

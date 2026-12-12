# Retail Transaction Data Cleaning

## 1. Project Overview
This project focuses on cleaning simulated retail transaction records for a retail profitability analysis.

The objective is to identify data quality issues, handle them appropriately, and prepare a cleaned dataset for further analysis.

## 2. Dataset Information
- Original dataset: `retail-sales-raw.csv`
- Original records: 501
- Columns: 8
- Cleaned records: 500

## 3. Data Cleaning Performed

### Almost Empty Row
- Identified one almost entirely empty row at index 500.
- Removed the row because it contained insufficient transaction information.

### Duplicate Order IDs
- Checked for duplicate Order IDs.
- No duplicate Order IDs were found.

### Invalid Dates
- Identified 10 invalid dates.
- Converted invalid date values to `NaT`.
- Preserved the transaction records instead of deleting them.

### Missing Unit Prices
- Identified 8 missing unit prices.
- Retained the missing values as `NaN`.
- Did not replace them with estimated or incorrect values.

## 4. Validation Results

| Test | Expected | Observed | Status |
|---|---:|---:|---|
| Duplicate Order IDs | 0 | 0 | PASS |
| Invalid dates | 10 | 10 | PASS |
| Missing unit prices | 8 | 8 | PASS |

## 5. Output Files
1. `retail-sales-clean.csv`
2. `data-quality-log.csv`
3. `validation-evidence.csv`

## 6. Assumptions
- The row at index 500 was excluded because it contained insufficient transaction information.
- Invalid dates were not guessed or replaced.
- Missing unit prices were not estimated.
- Transactions with incomplete information were preserved wherever possible.

## 7. Limitations
- Transactions with invalid dates cannot be used reliably for date-based analysis.
- Transactions with missing unit prices cannot be used for accurate revenue and profit calculations.
- No assumptions were made to fill missing values.

## 8. Tools Used
- Python
- Pandas
- Jupyter Notebook
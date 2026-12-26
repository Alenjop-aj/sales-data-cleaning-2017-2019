# Sales Data Cleaning Challenge (2017-2019)

A Python data-wrangling notebook that consolidates three annual sales transaction CSV files (`2017`, `2018`, and `2019`) into a clean, analysis-ready dataset using `pandas` and `numpy`.

## Outcome Summary

* **Raw input:** `111,206` rows across `9` columns (`Date`, `Voucher`, `Party`, `Product`, `Qty`, `Rate`, `Gross`, `Disc`, `Voucher Amount`)
* **Cleaned output:** `95,561` rows across `7` columns (`Date`, `Voucher`, `Party`, `Product`, `Qty`, `Rate`, `Gross`) with `0` missing values across all retained fields

## Cleaning Pipeline

1. **Concatenation & Initial Audit:** Merged `Sales-Transactions-2017.csv`, `Sales-Transactions-2018.csv`, and `Sales-Transactions-2019.csv` with `ignore_index=True`, then inspected shapes, dtypes, nulls, and `describe(include='all')`.
2. **Whitespace & Summary Row Removal:** Stripped leading/trailing whitespace on object columns and filtered out `Total` summary rows before resetting the index.
3. **Wrapped & Trash Row Repair:** Removed `#NAME?`, blank `Party` rows, and malformed `eq('')` rows; concatenated multiline wrapped `Party` fragments onto the preceding row (`i - 1`); dropped remaining all-null rows.
4. **Type Casting & Column Pruning:** Parsed `Date` (`%d/%m/%Y`), stripped `Sal:` prefixes and commas from numeric fields, cast `Voucher` to `Int64` and `Qty`/`Rate`/`Gross` to `float64`, and dropped sparse `Disc` and `Voucher Amount` columns.
5. **Missing Value Handling:** Dropped rows missing both `Date` and `Voucher`, imputed missing `Qty` as `Gross / Rate`, and removed the remaining incomplete transaction (`Rate`/`Gross` missing) to reach `95,561` clean records.

## Tech Stack

* **Python 3.x** (Jupyter Notebook / IPython kernel)
* **pandas** (`concat`, `to_datetime`, `to_numeric`, string/boolean masking)
* **numpy**

## How to Run

1. Clone the repository and place the source CSVs (`Sales-Transactions-2017.csv`, `Sales-Transactions-2018.csv`, `Sales-Transactions-2019.csv`) in the working directory (or update the paths in the notebook):
   ```bash
   git clone [https://github.com/Alenjop-aj/sales-data-cleaning-2017-2019.git](https://github.com/Alenjop-aj/sales-data-cleaning-2017-2019.git)
   cd sales-data-cleaning-2017-2019

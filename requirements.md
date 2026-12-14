# Sales Analyser Requirements

## Intended user and scope

The person responsible for sales at a small shop wants to summarise a sales file by product. The application is a Python 3.12 command-line program. Each run processes one input file and writes a summary to the specified output path. The summary file is the only persistent output. Returns, taxes, currency conversion and databases are outside the scope. All sales in a file use the same currency. User-facing help, error messages and project documentation are written in English.

## Functional requirements

- **R1. Read sales.** The command is `python -m sales_analyser INPUT OUTPUT`. The `.csv` or `.json` extension of each path determines its format, regardless of case. All four input/output combinations are supported. Files use UTF-8. CSV files use commas and the header `product,quantity,unit_price`. JSON input is an array of objects with those same three keys.
- **R2. Validate each sale.** Each record must contain all three fields. `product` must be a string that is non-empty after trimming whitespace. `quantity` must be a positive integer. `unit_price` must be a finite, non-negative decimal with at most two decimal places. JSON quantities and prices must be numbers. Boolean values are invalid. CSV prices use a period as the decimal separator. Files with no sales are rejected.
- **R3. Group and calculate.** Trim surrounding whitespace from product names and group sales by their case-sensitive product names. For each product, sum the quantities and add up each sale's revenue (`quantity × unit_price`). Preserve exact decimal arithmetic and sort the summary by product name using Python's default string ordering.
- **R4. Export the summary.** Each row or object contains `product`, `total_quantity` and `revenue`. JSON output is an array of objects and writes the total quantity as an integer. Write revenue with two decimal places, as a string in JSON and as a decimal field in CSV. A successful run returns exit code 0.
- **R5. Report errors.** For unsupported formats, unreadable files, malformed files or invalid records, return a non-zero exit code and print the reason to standard error. If the error concerns a particular record, identify its position. Validate the input before writing. An invalid input must neither create a new summary file nor modify an existing one.

## Acceptance examples

| Case | Input or action | Expected result |
|---|---|---|
| A1 (R1, R3, R4) | Run with both `examples/sales.csv` and `examples/sales.json`, exporting each to CSV and JSON | All four runs list Coffee first with 3 units and 10.50 in revenue, followed by Tea with 3 units and 6.00 in revenue. |
| A2 (R2, R5) | Use `examples/sales-invalid.csv` with a new output path and repeat with an existing test output file | The run fails, and the message identifies the record with a negative quantity. The new file is not created and the existing file retains its contents. |
| A3 (R1, R5) | Use an incomplete JSON document or an input path with a `.txt` extension | The run fails and reports the relevant format error. |
| A4 (R2, R5) | Separately test a blank product name, a zero quantity, a JSON boolean for quantity, a negative price, a price with three decimal places, an incorrect CSV header and a file with no sales | Each input is rejected with a non-zero exit code. |
| A5 (R2, R3, R4) | Use two sales of one product, each with a quantity of 1, priced at 0.10 and 0.20 | The summary contains 2 units and revenue of 0.30. |

Run the automated tests from the project root once the application has been implemented:

```bash
python -m unittest discover -s tests -v
```

# Sales Analyser Implementation Plan

## Responsibilities and interfaces

- **Command-line interface.** Accepts the two paths, identifies their formats, coordinates reading, calculation and writing, and turns errors into messages and exit codes.
- **Reading and validation.** Each reader parses its own format. Shared validation applies the same sales rules to both formats. The readers return records containing a product name, an integer quantity and a decimal unit price. Each reader handles differences in how its format represents numeric fields.
- **Calculation.** Takes validated sales records, totals the quantity and revenue for each product, and returns a sorted summary. It can be tested using records supplied directly in memory.
- **Export.** Each writer takes an output path and the same summary structure and writes the selected format. The project uses the Python standard library, including `csv`, `json`, `decimal`, `argparse` and `unittest`.

## SOLID principles and design pattern

- **Single Responsibility Principle (SRP).** Input parsing can change when a file format changes. Validation can change when sales rules change. The calculation changes when the summary needs to measure something different. Keeping the calculation separate means it can be checked without opening a file.
- **Open/Closed Principle (OCP).** A new format would require a reader or writer and an entry in the command-line format registry. Shared validation and calculation can continue to use the same interface.
- **Strategy for format selection.** The command-line interface selects and calls a reader and writer. The two reader functions share an interface that accepts a path and returns validated sales. The two writer functions share an interface that accepts a path and a summary. This keeps the processing steps in one place. With two formats, a simple `if/elif` dispatch would also be reasonable if the readers and writers kept the same interfaces. Plain functions are sufficient for this project.

## Implementation and verification

| Step | Work | Requirements and checks |
|---|---|---|
| 1 | Antigravity reads the documents and identifies open questions. The team approves and records any revisions before implementation. | R1–R5. Check that the input and output rules agree with the examples. |
| 2 | Implement the readers and validation. Preserve the decimal value of JSON prices when parsing them for use with `Decimal`. | R1, R2, R5. Compare the records from both valid files and check A2, A3 and A4. |
| 3 | Implement aggregation and sort the summary. | R3. Check the totals in A1 and decimal arithmetic in A5. |
| 4 | Implement both writers and connect the workflow to the command-line interface. | R1, R4, R5. Check all four format combinations in A1 and confirm that the invalid input in A2 leaves an existing output intact. |
| 5 | Have the agent create the `README`, `Dockerfile` and automated tests. Document the exact commands to build the image and run the application and tests. | R1–R5. Build the image, run the tests and independently compare application output against the acceptance examples in Docker. |
| 6 | Review the code and changes, correct any defects found and repeat the relevant checks. Save evidence and prepare the first release. | R1–R5. Record the results against their acceptance cases and identify who made each change. |

## GitFlow and review

Commit the approved documents before implementation. Implement on `feature/sales-analyser` from `develop`. Review the changes before merging into `develop` and publish the first release on `main` with the `v1.0.0` tag. After that release, write one small new requirement, implement it on a new branch from `develop` and compare the result with the first release.

Keep selected agent instructions and responses, command and test outputs, changes and reviews in `evidence/`. Record any manual changes and explain why they were needed.

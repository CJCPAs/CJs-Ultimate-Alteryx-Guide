# Browse, Text Input, and Directory

[Home](../../../README.md) > [Tools Reference](../README.md) > [Input/Output](./README.md) > Browse, Text Input, Directory

---

Three small tools that support Input Data and Output Data. *Written December 2026. Option labels vary by version, and the examples have not been run in Designer.*

---

## Browse

Shows all the data at one point in the workflow, plus a profile of each field.

**Why you need it:** clicking a tool's output anchor shows only part of a large result. By default the Results window holds about 1 MB per anchor ([Results Window](https://help.alteryx.com/20231/en/designer/workflows/results-window.html)). If you check totals from that partial view, they will be wrong. A Browse tool shows everything.

### Use it to check
- Record count against the source system
- Nulls and blanks in key fields
- Minimum and maximum dates and amounts, for values that cannot be right
- Leading or trailing spaces

### Limits
- Data profiling stops after 300 MB of record data, so a profile of a very large set describes only part of it ([Browse Tool](https://help.alteryx.com/current/en/designer/tools/in-out-tools/browse-tool.html))
- Each Browse writes a temporary file. Remove them, or turn on **Disable All Browse Tools** in the Runtime tab, for production runs
- Browse is for looking. It does not raise an error when something is wrong. For that, use the [Test tool](../Developer/README.md#test)

---

## Text Input

Holds a small table typed or pasted straight into the workflow.

### Good uses
- A short mapping table, such as old category to standard category
- Test records with known right answers, so you can check a formula before using real data
- A single parameter row, such as a period-end date

### Example: test data for a formula
Enter four amounts and the answer you expect from `Round([Amount], 0.01)`:

| Amount | Expected |
|--------|----------|
| 10.004 | 10.00 |
| 10.006 | 10.01 |
| 0 | 0.00 |
| -3.456 | -3.46 |

Add the formula, then a Filter for `[Result] != [Expected]`. The T output should be empty. Set both fields to FixedDecimal with a Select tool first, so that tiny Double differences do not show up as mismatches.

### Cautions
- The data is saved **inside the workflow file** and goes wherever that file goes. Do not paste in client, employee, or payment data
- Importing a file into Text Input is limited to 10,000 cells in recent versions ([Text Input Tool](https://help.alteryx.com/20232/en/designer/tools/in-out-tools/text-input-tool.html)). Use a file for anything large
- Designer may detect column types. Check that IDs such as `00123` stayed as text
- Rates and mappings typed here are easy to forget. Note the source and the date in a comment

---

## Directory

Lists the files in a folder, one record per file, with fields such as `FullPath`, `FileName`, `Size`, and `LastWriteTime` ([Directory Tool](https://help.alteryx.com/20232/en/designer/tools/in-out-tools/directory-tool.html)). It lists files; it does not open them.

### Settings
| Setting | Example |
|---------|---------|
| Directory | `C:\Data\Incoming` |
| File Specification | `Sales_*.csv` |
| Include Subdirectories | Off unless you need it |

### Example: read only the newest file
```
[Directory: Sales_*.csv]──[Sort: LastWriteTime descending]──[Sample: First 1]──[Dynamic Input]
```
`LastWriteTime` changes when someone re-saves a file. If the date is in the file name, sort on that instead.

### Example: check that every expected file arrived
```
[Text Input: 12 expected file names]──L─┐
                                        ├─[Join on FileName]──L──→ missing files
[Directory]───────────────────────────R─┘
```
Join is case-sensitive, so apply `Uppercase()` to both names first. Then use a Test tool that requires the missing list to have 0 records.

### Reading many files
- If all files have the same layout, one [Input Data](01-Input-Data.md) tool with a wildcard path is simpler
- Files whose fields do not match the first one are skipped with only a warning. Compare the number of files listed with the number read

---

## Related Tools

- [Input Data](01-Input-Data.md)
- [Output Data](02-Output-Data.md)
- [Dynamic Input](../Developer/README.md#dynamic-input)

---

[← Output Data](02-Output-Data.md) | [Input/Output Tools](./README.md)

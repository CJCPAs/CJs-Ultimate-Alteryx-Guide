# Developer Tools

[Home](../../../README.md) > [Tools Reference](../README.md) > Developer

---

Tools for control, testing, code, and web requests. The official list is at [Developer](https://help.alteryx.com/designer/current/en/tools/developer.html). *Written December 2026. Option labels vary by version, and the examples have not been run in Designer.*

| Tool | Purpose |
|------|---------|
| [Test](#test) | Raises an error when a condition is not met |
| Message | Writes a message, warning, or error to the Results window. See [Error Handling](../../02-Core-Concepts/05-Error-Handling.md) |
| [Block Until Done](#block-until-done) | Controls the order in which branches run |
| [Dynamic Input](#dynamic-input) | Reads files or queries chosen while the workflow runs |
| [Dynamic Rename](#dynamic-rename) | Renames fields using rules or data |
| [Download](#download) | Calls web addresses and APIs |
| JSON Parse | Reads JSON. See [Parse Tools](../Parse/README.md#json-parse) |
| Python, R | Run code. See [Python and R](../../04-Advanced-Topics/04-Python-R-Integration.md) |
| [Run Command](#run-command) | Runs another program |

> **Security:** Run Command, Python, R, and Download can run programs, change files, or send data out. Read them before you run a workflow from someone else.

---

## Test

Checks a condition on one or more inputs and reports an error if it fails. It does not split, fix, or route records ([Test Tool](https://help.alteryx.com/designer/current/en/tools/developer/test-tool.html)).

| Kind of test | Example |
|--------------|---------|
| Record count is a specific number | The missing-files list has 0 records |
| Record count matches another input | Rows after the join equal rows before |
| Expression is true for all records | `[Amount] > 0` |
| Expression is true for the first record | `Abs([Difference]) < 0.005` on a one-row total |

### Example: a control total
```
[Orders]─┬─[Join to Products]──J──[Summarize: Sum Amount as TotalOut]──S─┐
         └─[Summarize: Sum Amount as TotalIn]──────────────────────────T─┴─[Append Fields]──[Test]
```
Test, first record: `Abs([TotalIn] - [TotalOut]) < 0.005`.

If the product list has P001 twice, three non-cancelled orders double. In the sample data the total goes from 1,969.59 to 2,209.51, a difference of 239.92, and the test fails. Without it, the report would look normal.

**A failed test does not by itself undo or stop files already being written.** Write to a staging location, test, then publish. See [ETL Pipeline Design](../../05-Use-Cases/02-ETL-Pipelines.md).

---

## Block Until Done

Holds the data until every record has arrived, then releases it to output 1, then 2, then 3 ([Block Until Done Tool](https://help.alteryx.com/current/en/designer/tools/developer/block-until-done-tool.html)).

```
[Data]──[Block Until Done]─1─[Output: archive copy]
                          └2─[Output: production file]
```

- It controls only the branches connected to it, not the rest of the workflow
- It uses a lot of memory on large data
- When the order is critical, two separate workflows run one after the other are easier to check

---

## Dynamic Input

Reads a list of files, or changes a query, using values from your data ([Dynamic Input Tool](https://help.alteryx.com/current/en/designer/tools/developer/dynamic-input-tool.html)).

1. Set the **template** to one typical file
2. Choose *Read a List of Data Sources*
3. Choose the field with the path and the action, such as *Change Entire File Path*

- Every file must match the template's fields. Compare the number of files listed with the number read, and check the warnings
- For files with different layouts, use a [batch macro](../../04-Advanced-Topics/01-Macros.md#batch-macros)
- **When it changes SQL text, control what goes in.** A value typed by a user could contain SQL. Use values from a trusted list, and a read-only account

---

## Dynamic Rename

Renames many fields at once ([Dynamic Rename Tool](https://help.alteryx.com/current/en/designer/tools/developer/dynamic-rename-tool.html)): from the first row of data, from a lookup list, by adding or removing a prefix, or with a formula on `[_CurrentField_]`.

**Example:** a formula of `Replace([_CurrentField_], "_", " ")` turns `Unit_Price` into `Unit Price`.

If you take names from the first row, check that the first row is still the header. A new title line in the file would become your field names.

---

## Download

Sends a request to a web address and returns the response in `DownloadData` and the response headers in `DownloadHeaders`.

- **A failed request may not raise an error.** Check the status in `DownloadHeaders`
- Keep keys and tokens out of the workflow file
- Set a timeout. 0 means never give up ([Download Tool](https://help.alteryx.com/20241/en/designer/tools/developer/download-tool.html))

See [API Integration](../../04-Advanced-Topics/02-API-Integration.md).

---

## Run Command

Runs an external program or script as part of the workflow ([Run Command Tool](https://help.alteryx.com/2021.1/RunCommand.htm)).

- Use full paths, and do not put passwords in the arguments, because they can appear in logs
- Check the result with a file or exit code that your script writes. Do not assume it worked
- Do not build the command from text that users type
- It may be blocked on Alteryx Server. Ask the administrator before you design around it

---

[← Reporting Tools](../Reporting/README.md) | [Tools Reference](../README.md) | [Next: Spatial Tools →](../Spatial/README.md)

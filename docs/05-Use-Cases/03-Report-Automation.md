# Report Automation

[Home](../../README.md) > [Use Cases](./README.md) > Report Automation

---

**The problem:** someone spends half a day each month copying data into Excel to make the same sales report. Automate it, and make it easier to trust than the manual version.

*Written December 2026. Uses the [sample data](../../examples/sample-data/). Totals were computed outside Designer, and the workflow has not been run in Designer. Option labels vary by version.*

---

## Step 1: Agree on the Definitions

Write these down and have the report's owner confirm them before you build anything:

| Question | Answer in this example |
|----------|------------------------|
| Which orders count? | All except `Cancelled`. `Processing` orders are included |
| What is the amount? | Quantity × UnitPrice, **before discount** |
| Which date sets the month? | OrderDate |
| Which category? | From products.csv |
| How are zeros shown? | A category with no sales shows 0.00 |

The first answer moves the total. Shipped orders alone are 1,769.71; with Processing (199.88) it is 1,969.59.

---

## Step 2: Build the Numbers

```
[orders.csv]──[Select types]──[Filter: not Cancelled]──[Formula: Amount, Month]──L─┐
                                                                                   ├─[Join on ProductID]─J─[Cross Tab]
[products.csv]──[Select: ProductID, ProductName, Category]───────────────────────R─┘
```

| Tool | Setting |
|------|---------|
| Filter | `[Status] != "Cancelled"`. A null status goes to F, so look at what is there |
| Formula | `Amount` = `[Quantity] * [UnitPrice]`; `Month` = `DateTimeFormat([OrderDate], "%Y_%m")` |
| Select (products) | Drop the product file's `UnitPrice`, so there is no `Right_UnitPrice` to confuse with it |
| Join | On ProductID. **The L output must be empty** |
| Cross Tab | Group by Category, headers from Month, sum of Amount |
| Formula | `Total` = `[2024_01] + [2024_02]`, after replacing nulls with 0 |

The month uses an underscore because Cross Tab replaces other symbols in column names.

### Result
| Category | 2024_01 | 2024_02 | Total |
|----------|---------|---------|-------|
| Electronics | 359.94 | 1,429.83 | 1,789.77 |
| Office | 149.85 | 29.97 | 179.82 |
| **Total** | **509.79** | **1,459.80** | **1,969.59** |

---

## Step 3: Add the Checks

| Check | Expected |
|-------|----------|
| Orders in file = counted + cancelled | 15 = 13 + 2 |
| Amount after the join = amount before it | 1,969.59 = 1,969.59 |
| Report total = sum of the detail | 1,969.59 = 1,969.59 |
| Products not found | 0 |
| Latest order date is in the report period | 2024-02-22 |

Put these on a "Checks" sheet in the workbook, with PASS or FAIL. The reader then sees them too.

```
IIF(Abs([ReportTotal] - [DetailTotal]) < 0.005, "PASS", "FAIL")
```

---

## Step 4: Write the Workbook

Three sheets, using three Output Data tools:

| Sheet | Contents |
|-------|----------|
| Summary | The table above, with period, run time, and exclusions |
| Detail | The 13 orders behind it |
| Checks | The list from Step 3 |

- **Do not have three outputs write the same workbook at the same moment.** You can get a "file in use" error. Chain them with Block Until Done, or build one stream and use *Take File/Table Name From Field*
- **Overwrite File removes every sheet in the workbook.** Use *Overwrite Sheet or Range* for each. See [Output Data](../03-Tools-Reference/Input-Output/02-Output-Data.md)
- **Name the file for the period, not the run date:** `Sales_2024-02.xlsx`. A rerun then replaces the right file
- Save finished periods to a folder the workflow cannot overwrite

For a PDF or a formatted layout, use the [Reporting tools](../03-Tools-Reference/Reporting/README.md).

---

## Step 5: One File per Region

Add the customer's State with a join on CustomerID, then build a file path for each record:
```
"\\server\reports\2024-02\Sales_" + [State] + ".xlsx|||Detail"
```

| State | Orders | Amount |
|-------|--------|--------|
| AZ | 2 | 349.85 |
| CA | 3 | 449.92 |
| NY | 3 | 239.94 |
| PA | 1 | 299.98 |
| TX | 4 | 629.90 |
| **Total** | **13** | **1,969.59** |

- The files together must add up to the total
- A state with no orders gets **no file**, and last month's file may still be there. Use a new folder for each period
- Clean the value before using it in a file name: remove `\ / : * ? " < > |`

---

## Step 6: Run Both Versions

For at least two periods, make the report both ways and explain every difference. Expect to find mistakes in the manual version as well. Do not retire it until the owner has signed off.

Then [schedule it](../04-Advanced-Topics/05-Server-Scheduling.md). Hold off on sending automatically: first write to a folder, have a person check it, and send it from there.

---

## Common Pitfalls

| Pitfall | What happens |
|---------|--------------|
| Month columns named in later tools | March arrives and is left out of `Total` with no error. Compute the total before the Cross Tab and join it on, or use a Summarize |
| A duplicate product in products.csv | Sales double for that product. The Step 3 check catches it |
| Prior months change | Late edits to old orders alter closed periods. Save each period's detail |
| A person edits the output file | The next run erases the edits. Keep comments in a separate input file |
| Definitions live only in the workflow | Put them on the Summary sheet |

---

[← ETL Pipelines](02-ETL-Pipelines.md) | [Next: API Data Extraction →](04-API-Data-Extraction.md)

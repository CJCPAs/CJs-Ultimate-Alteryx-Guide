# Running Total, Transpose, and Cross Tab

[Home](../../../README.md) > [Tools Reference](../README.md) > [Transform](./README.md) > Other Transform Tools

---

*Written December 2026. Option labels vary by version, and the examples have not been run in Designer. Numbers come from the [sample data](../../../examples/sample-data/), leaving out the 2 cancelled orders, with Amount = Quantity × UnitPrice.*

---

## Running Total

Adds a cumulative sum in a new field that starts with `RunTot_` ([Running Total Tool](https://help.alteryx.com/current/en/designer/tools/transform/running-total-tool.html)).

**Example:** sort by CustomerID, OrderDate, OrderID; group by CustomerID; total Amount.

| CustomerID | OrderID | Amount | RunTot_Amount |
|------------|---------|--------|---------------|
| 1001 | 5001 | 59.98 | 59.98 |
| 1001 | 5002 | 149.99 | 209.97 |
| 1001 | 5011 | 29.97 | 239.94 |
| 1002 | 5003 | 49.95 | 49.95 |
| 1002 | 5007 | 299.99 | 349.94 |

- Sort first. The total follows row order, not dates
- Without Group By, the total carries on across customers. Over all 13 orders it ends at 1,969.59
- **Check:** the last running total in each group equals a Summarize for that group
- For anything other than a sum, or for an opening balance, use [Multi-Row Formula](../Preparation/04-Other-Preparation-Tools.md#multi-row-formula)

---

## Transpose

Turns columns into rows. **Key columns** stay on every row. Each **data column** becomes a row with its header in `Name` and its value in `Value` ([Transpose Tool](https://help.alteryx.com/current/en/designer/tools/transform/transpose-tool.html)).

**Before** (key: Category; data: 2024-01, 2024-02)

| Category | 2024-01 | 2024-02 |
|----------|---------|---------|
| Electronics | 359.94 | 1,429.83 |
| Office | 149.85 | 29.97 |

**After**

| Category | Name | Value |
|----------|------|-------|
| Electronics | 2024-01 | 359.94 |
| Electronics | 2024-02 | 1429.83 |
| Office | 2024-01 | 149.85 |
| Office | 2024-02 | 29.97 |

- Rows out = rows in × data columns (2 × 2 = 4)
- Do not include a Total column as a data column, or every amount counts twice
- If you mix text and numeric data columns, check the type of `Value` before doing math on it
- Decide what to do with new columns. The *Dynamic or Unknown Columns* choice determines whether next month's column is included

Rows are easier than columns for filtering, joining, and adding new months. It is usually best to transpose spreadsheets early.

---

## Cross Tab

The opposite: turns rows into columns, with an aggregation.

| Setting | Example |
|---------|---------|
| Group data by these values | Category |
| Change Column Headers | Month |
| Values for New Columns | Amount |
| Method | Sum |

The result is the "Before" table above.

### What catches people out
- **Header names change.** Unless you select **Retain Special Characters in New Column Names** (AMP only), spaces and symbols become underscores, so `2024-01` becomes `2024_01` ([Cross Tab Tool](https://help.alteryx.com/20241/en/designer/tools/transform/cross-tab-tool.html))
- **Columns come from the data.** A month with no sales has no column, and later tools that name it fail. Add a Union with an empty template row that has every column you expect
- **A missing combination gives a null, not 0.** For sums, replace it with 0 only if no records really means zero
- **First or Last hides duplicates.** If two records share the same group and header, only one is kept. Use Sum or Count to find out
- **Check:** all the new columns together should total 1,969.59, the same as before the pivot

---

## Related Tools

- [Summarize](01-Summarize.md)
- [Unique, Sample, and Tile](../Preparation/04-Other-Preparation-Tools.md)
- [Report Automation](../../05-Use-Cases/03-Report-Automation.md), which uses Cross Tab in a full example

---

[← Summarize](01-Summarize.md) | [Transform Tools](./README.md)

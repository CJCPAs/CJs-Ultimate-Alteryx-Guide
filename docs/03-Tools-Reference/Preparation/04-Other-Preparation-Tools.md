# Sort, Sample, Unique, and Other Preparation Tools

[Home](../../../README.md) > [Tools Reference](../README.md) > [Preparation](./README.md) > Other Preparation Tools

---

*Written December 2026. Option labels vary by version, and the examples have not been run in Designer. Numbers come from the [sample data](../../../examples/sample-data/), leaving out the 2 cancelled orders, with Amount = Quantity × UnitPrice.*

- [Sort](#sort)
- [Sample](#sample)
- [Unique](#unique)
- [Data Cleansing](#data-cleansing)
- [Auto Field](#auto-field)
- [Multi-Field Formula](#multi-field-formula)
- [Multi-Row Formula](#multi-row-formula)
- [Record ID](#record-id)
- [Imputation](#imputation)
- [Tile](#tile)

---

## Sort

Orders records by one or more fields, top field first.

- **Numbers stored as text sort as text.** `"10"` comes before `"9"`. Convert the field to a number first. Every CSV column arrives as text
- Sort directly before the tool that depends on order. Do not rely on an earlier sort, because other tools and the AMP Engine can change row order
- Add a unique field (such as OrderID) as the last sort field. Otherwise ties can come out in a different order on each run

See [Sort Tool](https://help.alteryx.com/2021.1/Sort.htm).

---

## Sample

Keeps part of the data.

| Option | Keeps |
|--------|-------|
| First N / Last N | N records from the start or end |
| Skip 1st N | Everything after record N |
| 1 of every N | The first record in each block of N |
| 1 in N chance | Each record at random; the count is only approximate |
| Group By | Applies the rule within each group |

See [Sample Tool](https://help.alteryx.com/current/en/designer/tools/preparation/sample-tool.html).

**Example: largest order per customer.** Sort by CustomerID ascending, then Amount descending, then OrderID ascending. Then Sample First 1, grouped by CustomerID. Customer 1001 has orders of 59.98, 149.99, and 29.97, so order 5002 (149.99) is kept. The result has 8 records, one for each customer with a non-cancelled order.

**For audit or review samples**, use the **Random % Sample** tool with **Deterministic Output** and record the seed, so someone else can draw the same sample ([Random % Sample Tool](https://help.alteryx.com/current/en/designer/tools/preparation/random---sample-tool.html)). First N is not a random sample.

---

## Unique

Splits records by the fields you select. **U** has the first record for each key, and **D** has the rest.

- Unique is case-sensitive: `SMITH` and `Smith` are different keys. Standardize case and trim spaces first
- "First" depends on row order. Alteryx's help page says to sort before Unique, with **Use Dictionary Order** turned off and the Unique fields first in the sort ([Unique Tool](https://help.alteryx.com/current/en/designer/tools/preparation/unique-tool.html))
- With AMP, Unique can keep a *different record* than the original engine did ([Tool Use with AMP](https://help.alteryx.com/current/en/designer/workflows/alteryx-amp-engine/tool-use-with-amp.html)). When it matters which record you keep, number the rows in each group with [Multi-Row Formula](#multi-row-formula) and filter for number 1
- Count and total the D output before you throw it away. Two identical payments may both be real

---

## Data Cleansing

Trims spaces, changes case, removes characters, and replaces nulls across many fields at once.

- **Replacing nulls with 0 hides missing amounts.** Turn it off for amounts unless 0 is the true value
- Removing punctuation from an amount field turns `1,250.00` into `125000` and drops minus signs and parentheses
- It is a macro, so it can be slow on large data. **Data Cleanse Pro** is faster but needs the AMP Engine ([Data Cleanse Pro Tool](https://help.alteryx.com/designer/current/en/tools/preparation/data-cleanse-pro-tool.html))

Options are listed in the [Data Cleaning guide](../../05-Use-Cases/01-Data-Cleaning.md#data-cleansing-tool-reference).

---

## Auto Field

Reads every record and sets each selected field to the smallest type and size that fits. It leaves a column as text when a value starts with a zero ([Auto Field Tool](https://help.alteryx.com/current/en/designer/tools/preparation/auto-field-tool.html)).

- **The result depends on today's data.** If next month's file has a longer value or a letter in a number column, the types change. For scheduled workflows, use Auto Field while building, then fix the types with a [Select](01-Select.md) tool
- An ID column with no leading zeros this month can become a number. Leave ID fields out of the selection
- Run the workflow once so later tools see the new types

---

## Multi-Field Formula

Applies one expression to many fields.

| Variable | Meaning |
|----------|---------|
| `[_CurrentField_]` | The value of the field being processed |
| `[_CurrentFieldName_]` | Its name |
| `[_CurrentFieldType_]` | Its data type |

See [Multi-Field Formula Tool](https://help.alteryx.com/current/en/designer/tools/preparation/multi-field-formula-tool.html).

**Example: clean text amounts in twelve month columns.** Choose text fields, select Jan to Dec, change the output type to FixedDecimal 19.2, and enter:
```
IF IsNull([_CurrentField_]) OR Trim([_CurrentField_]) = "" THEN NULL()
ELSEIF Left(Trim([_CurrentField_]), 1) = "("
THEN 0 - ToNumber(REGEX_Replace([_CurrentField_], "[^0-9.]", ""), 0, 1)
ELSE ToNumber(REGEX_Replace([_CurrentField_], "[^0-9.\-]", ""), 0, 1)
ENDIF
```

| In | Out |
|----|-----|
| `$1,250.00` | 1250.00 |
| `(480.00)` | -480.00 |
| `-35` | -35.00 |
| empty | Null |

This assumes US format. It gives a wrong number for `1.250,00`, and it drops letters, so `12B4` becomes 124. Keep the original columns (select **Copy Output Fields and Add**) and compare before you rely on it.

---

## Multi-Row Formula

Uses values from rows above or below: `[Row-1:Amount]`, `[Row+1:Amount]`. It updates or creates one field per tool.

**Settings that matter** ([Multi-Row Formula Tool](https://help.alteryx.com/current/en/designer/tools/preparation/multi-row-formula-tool.html)):
- **Group By** restarts at each new group. Without it, a customer's first row reads the previous customer's last row
- **Values for Rows That Don't Exist** defaults to *0 or Empty*. Use *Null* when comparing amounts, so that a first row does not look like a change from 0

### Row number within a group
New Int32 field `RowNum`, grouped by CustomerID, *0 or Empty*:
```
[Row-1:RowNum] + 1
```

### Change from the prior month
Set *Null* for missing rows, sort by month first:
```
IF IsNull([Row-1:Amount]) OR [Row-1:Amount] = 0 THEN NULL()
ELSE ([Amount] - [Row-1:Amount]) / [Row-1:Amount]
ENDIF
```

| Month | Amount | Change |
|-------|--------|--------|
| 2024-01 | 509.79 | Null |
| 2024-02 | 1,459.80 | 186.35% |

"Prior row" is only "prior month" if no month is missing. Check for gaps.

### Fill down
Reports often show a customer name only on the first line. This updates `Customer`:
```
IF IsNull([Customer]) OR [Customer] = "" THEN [Row-1:Customer] ELSE [Customer] ENDIF
```

---

## Record ID

Adds a sequential number. Do it right after the input so that any output row can be traced to its source line. Since version 2024.2 it can restart by group ([Record ID Tool](https://help.alteryx.com/current/en/designer/tools/preparation/record-id-tool.html)).

The number is only a position. If the source order changes, the same record gets a different number next time, so do not use it as a permanent key in a database.

---

## Imputation

Replaces nulls (or another value you name) in numeric fields with the average, median, mode, or a value you enter. It can add an `_Indicator` field that flags each replaced value and can write the result to a separate `_ImputedValue` field so the original stays unchanged ([Imputation Tool](https://help.alteryx.com/current/en/designer/tools/preparation/imputation-tool.html)). The help page limits the tool to certain editions from version 2025.1.

**Example: `Amount` in messy_data.csv.** Eight records have an amount, one is blank, and one says `NULL`. First turn those two into real nulls.

| Method | Value used | New total |
|--------|------------|-----------|
| None (leave null) | | 1,277.25 for 8 records |
| Average | 159.66 | 1,596.57 |
| Median | 163.13 | 1,603.51 |

Both filled totals are estimates, about $319 to $326 higher than what the file supports. Imputation suits some statistical work. **Do not use it to fill in accounting records, tax figures, or amounts you report as actual.** Find the missing value instead.

---

## Tile

Assigns each record to a bucket and adds a tile number and a sequence number within the tile ([Tile Tool](https://help.alteryx.com/20231/designer/tile-tool)). Designer shows this tool under Preparation.

| Method | Buckets have |
|--------|--------------|
| Equal Records | About the same number of records |
| Equal Sum | About the same total of a field, in the incoming sort order |
| Smart Tile | Bands based on standard deviations from the average |
| Unique Value | One bucket for each distinct value |
| Manual | Cutoffs you type |

For aging buckets or any fixed policy limits, a [Formula](03-Formula.md) is clearer and easier to review:
```
IF IsNull([DaysPastDue]) THEN "Unknown"
ELSEIF [DaysPastDue] <= 0 THEN "Current"
ELSEIF [DaysPastDue] <= 30 THEN "1-30"
ELSEIF [DaysPastDue] <= 60 THEN "31-60"
ELSEIF [DaysPastDue] <= 90 THEN "61-90"
ELSE "Over 90" ENDIF
```

---

[← Formula](03-Formula.md) | [Preparation Tools](./README.md)

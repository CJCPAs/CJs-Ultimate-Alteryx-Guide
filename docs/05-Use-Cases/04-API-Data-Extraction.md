# API Data Extraction

[Home](../../README.md) > [Use Cases](./README.md) > API Data Extraction

---

**The problem:** pull all of December's invoices from a web service that returns 100 at a time, and prove that none are missing. Read [API Integration](../04-Advanced-Topics/02-API-Integration.md) first for status checks, keys, and retries.

*Written December 2026. The service, addresses, and data are made up. The workflow has not been run in Designer.*

---

## What the API Documentation Says

| Item | Value |
|------|-------|
| Address | `https://api.example.com/v1/invoices` |
| Parameters | `from`, `to`, `page` (starts at 1), `per_page` (at most 100) |
| Sign-in | `Authorization: Bearer <token>` |
| Limit | 60 requests a minute |

```json
{"total": 250, "page": 1,
 "invoices": [
   {"id": "INV-1001", "customer": "C-07", "amount": 120.00, "date": "2026-12-01"},
   {"id": "INV-1002", "customer": "C-12", "amount": 75.50, "date": "2026-12-01"}
 ]}
```

---

## Step 1: First Call, to Learn the Total

Call with `page=1&per_page=1`. Check the status, use [JSON Parse](../03-Tools-Reference/Parse/README.md#json-parse), and keep the row where `JSON_Name` is `total`. Convert it to a number: 250.

---

## Step 2: One Row per Page

```
Pages = Ceil([Total] / 100) = Ceil(250 / 100) = 3
```
[Generate Rows](https://help.alteryx.com/current/en/designer/tools/preparation/generate-rows-tool.html), new Int32 field `Page`:

| Setting | Expression |
|---------|------------|
| Initialization | `1` |
| Condition | `[Page] <= Ceil([Total] / 100)` |
| Loop | `[Page] + 1` |

Build the address:
```
"https://api.example.com/v1/invoices?from=2026-12-01&to=2026-12-31&per_page=100&page=" + ToString([Page])
```

| Page | Records expected |
|------|------------------|
| 1 | 100 |
| 2 | 100 |
| 3 | 50 |
| **Total** | **250** |

**Other styles of paging:**
- **Offset:** use `([Page] - 1) * 100`, which gives 0, 100, 200
- **Next link or cursor:** each reply has the address of the next page, so you cannot list the pages first. Use an [iterative macro](../04-Advanced-Topics/01-Macros.md#iterative-macros) that stops when there is no next link. Set the maximum iterations above what you need, and raise an error if it is reached

---

## Step 3: Download and Check

```
[Pages]──[Download]──[Formula: StatusCode]──[Filter: 200-299]─T─→ Step 4
                                                             └F─→ [Failed pages log]
```
- Pace the calls to stay under 60 a minute
- **The F output must be empty.** Two good pages out of three is not a partial success. It is a wrong total
- Save the raw reply with its page number, so you can parse again without another call

---

## Step 4: Turn JSON into a Table

1. **JSON Parse** on `DownloadData`, keeping `Page`
2. **Filter:** `StartsWith([JSON_Name], "invoices.")`
3. **Text To Columns** on `JSON_Name`, delimiter `.`, 3 columns: `invoices`, `0`, `amount`
4. **Cross Tab:** group by **`Page` and the row number**, headers from the third piece, values from `JSON_ValueString`, method First
5. **Select:** id and customer stay text; amount is FixedDecimal 19.2; date is Date

| Page | Row | id | customer | amount | date |
|------|-----|----|----------|--------|------|
| 1 | 0 | INV-1001 | C-07 | 120.00 | 2026-12-01 |
| 1 | 1 | INV-1002 | C-12 | 75.50 | 2026-12-01 |

**The common mistake:** row numbers restart at 0 on each page. Group by the row number alone, and the three pages collapse into 100 records. With method First there is no error.

---

## Step 5: Prove It Is Complete

| Check | Expected |
|-------|----------|
| Records in the table = `total` from the API | 250 = 250 |
| Distinct invoice IDs = records | 250 |
| Pages downloaded = pages expected | 3 |
| Earliest and latest dates are inside the period | 2026-12-01 to 2026-12-31 |
| Total amount = the same report run in the source system | Look it up on their screen |

The last check is the strongest, because it does not depend on the API.

**If records change while you are reading,** items can move between pages, and you get one twice and miss another. The distinct-ID check catches the first case and the total check the second. Sort by a field that does not change if the API allows it, or rerun when it is quiet. For a closed period this is less likely.

---

## Step 6: Load

Write to a stage table, then publish by invoice ID, as in [ETL Pipeline Design](02-ETL-Pipelines.md). A rerun then replaces records and does not add them again.

---

## Common Pitfalls

| Pitfall | Prevention |
|---------|------------|
| Only the first page is read | Compare with `total` |
| An error page is parsed as data | Check the status before parsing |
| `to` date leaves out the last day | Test with a record dated on the last day |
| Times are in UTC | An invoice made late on December 31 may be dated January 1. Agree on a time zone |
| New fields appear in the JSON | They add columns. Use a Select with fixed fields |
| Token saved in the workflow | Data Connection Manager |

---

[← Report Automation](03-Report-Automation.md) | [Next: Database Operations →](05-Database-Operations.md)

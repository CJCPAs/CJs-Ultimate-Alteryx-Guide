# Database Operations

[Home](../../README.md) > [Use Cases](./README.md) > Database Operations

---

**The problem:** read from and write to a shared database without slow queries, wrong totals, or damage to other people's data. For setting up a connection, see [Data Connections](../02-Core-Concepts/02-Data-Connections.md).

*Written December 2026. The SELECT, UPDATE, and duplicate queries were run in SQLite on the [sample data](../../examples/sample-data/). They have not been run on SQL Server or through Designer.*

---

## Safety First

1. **Use a read-only account** unless you need to write
2. **Build against a test database.** Check the server name before each run
3. **Put outputs in a disabled container** until you are ready
4. **Know which options destroy data:**

| Output option | Effect on the existing table |
|---------------|------------------------------|
| Append Existing | Adds rows. A rerun adds them again |
| Delete Data & Append | **Removes every row**, then adds yours |
| Overwrite Table (Drop) | **Removes the table**, with its indexes and permissions |
| Update; Insert if New | Changes rows that match the primary key and adds the rest |
| Create New Table | Fails if the table exists |

Names and support vary by database ([File Format Options](https://help.alteryx.com/20232/en/designer/file-types-support/file-format-options.html)). Records are written in batches, so a failure can leave some rows in the table and not others.

---

## Reading: Let the Database Do the Work

Pulling 50 million rows to keep 10,000 is slow for you and for everyone else. Filter and total in the query:

```sql
SELECT p.Category,
       COUNT(*)                       AS Orders,
       SUM(o.Quantity * o.UnitPrice)  AS Amount
FROM Orders AS o
JOIN Products AS p ON p.ProductID = o.ProductID
WHERE o.Status <> 'Cancelled'
  AND o.OrderDate >= '2024-01-01'
  AND o.OrderDate <  '2024-03-01'
GROUP BY p.Category;
```

| Category | Orders | Amount |
|----------|--------|--------|
| Electronics | 10 | 1,789.77 |
| Office | 3 | 179.82 |

- **`< '2024-03-01'` is safer than `<= '2024-02-29'`.** If the column holds a time, the second one drops most of February 29
- **`Status <> 'Cancelled'` also drops rows where Status is null.** Add `OR o.Status IS NULL`, in parentheses, if you want them
- `JOIN` drops orders with no matching product. Compare the count with the Orders table alone
- Avoid functions on a column in `WHERE`, such as `YEAR(OrderDate) = 2024`. They can stop the database from using an index

### In-Database tools
These build the SQL for you and leave the data where it is:
```
[Connect In-DB]──[Filter In-DB]──[Summarize In-DB]──[Data Stream Out]──[Browse]
```
Put Data Stream Out as late as possible. Put it first, and every row travels to your computer.

---

## Check Keys Before You Join

A duplicate key in a lookup table multiplies your amounts. Test for it:
```sql
SELECT ProductID, COUNT(*) AS Copies
FROM Products
GROUP BY ProductID
HAVING COUNT(*) > 1;
```
No rows is the answer you want. With one extra copy of P001, the non-cancelled total would rise from 1,969.59 to 2,209.51.

---

## Writing: Stage, Check, Publish

```
[Your data]──[Output: stage table, Delete Data & Append]
                     ↓ check counts and totals
             [Stored procedure: move to the real table in one transaction]
```
[ETL Pipeline Design](02-ETL-Pipelines.md#step-4-publish-safely) has the full procedure.

### When a direct update is reasonable
For a few records that you can list:

1. **Look first.** Run a SELECT with the same WHERE clause:
   ```sql
   SELECT OrderID, Status FROM Orders WHERE Status = 'Processing' AND OrderDate < '2024-02-01';
   ```
   One row: order 5006
2. Save those rows to a file, so that you can put them back
3. Update inside a transaction, check the row count, then commit or roll back (SQL Server):
   ```sql
   BEGIN TRANSACTION;
   UPDATE Orders SET Status = 'Shipped'
   WHERE Status = 'Processing' AND OrderDate < '2024-02-01';
   -- "1 row affected"? Then COMMIT. Anything else: ROLLBACK.
   ```
4. Do this in a database tool, where you can see the count, and not in Pre SQL or Post SQL

**An UPDATE or DELETE without a WHERE clause changes the whole table.**

Changing accounting records directly in the database can bypass approvals and the audit trail. Post a correction through the accounting system.

---

## Matching Types

| Database | Designer | Watch for |
|----------|----------|-----------|
| `DECIMAL(19,2)` | FixedDecimal 19.2 | Double can add tiny differences |
| `VARCHAR(20)` | V_String 20 | Longer text is cut off or fails |
| `NVARCHAR` | V_WString | V_String can lose accents and non-Latin letters |
| `DATE`, `DATETIME2` | Date, DateTime | Date drops the time |
| `CHAR(10)` | String 10 | Trailing spaces can stop a join from matching. Trim first |

---

## Speed

| Symptom | Try |
|---------|-----|
| Slow read | Fewer columns, a tighter WHERE, or an index (ask the administrator) |
| Slow write | The bulk loader for your database, if there is one |
| Slow update | Load a stage table and update once in SQL. Designer sends updates one record at a time |
| Others complain | Run outside busy hours, and ask about a reporting copy |

---

## Checklist

- [ ] Right server and database
- [ ] Keys are unique on the lookup side
- [ ] Counts and totals agree with the source
- [ ] A rerun does not add duplicates
- [ ] Rows removed can be restored
- [ ] No password in the workflow file

---

[← API Data Extraction](04-API-Data-Extraction.md) | [Next: Reconciliation →](06-Reconciliation.md)

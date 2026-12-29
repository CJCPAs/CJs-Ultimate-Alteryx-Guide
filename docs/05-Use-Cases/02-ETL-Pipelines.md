# ETL Pipeline Design

[Home](../../README.md) > [Use Cases](./README.md) > ETL Pipelines

---

**The problem:** each night, load an orders file into a database table. The job must be safe to rerun, must not lose or double records, and must tell someone when the numbers do not add up.

*Written December 2026. Uses [orders.csv](../../examples/sample-data/orders.csv) and [customers.csv](../../examples/sample-data/customers.csv). Totals were computed outside Designer. The workflow has not been run in Designer, and the SQL Server script has not been run on SQL Server; its delete-and-insert logic was checked in SQLite.*

---

## The Design

Three stages, each of which can be checked and rerun by itself:

```
1. EXTRACT        [Input: file]──[Record ID]──[raw copy, never changed]
2. TRANSFORM      [Select types]──[Validate]──┬─good──[Stage table]
                                              └─bad───[Reject table, with a reason]
3. PUBLISH        [Checks pass?]──[Move stage into the real table, in one transaction]
```

The important choice is that **Designer never writes directly to the table people use.** If the load fails halfway, only the stage table is affected.

---

## Step 1: Extract

1. Input Data: `orders.csv`. All columns arrive as text
2. Record ID: field `SourceRow`, so a rejected record can be traced to its line
3. Formula: `LoadID` = `DateTimeFormat(DateTimeNow(), "%Y%m%d%H%M%S")` and `SourceFile` = the file name. Compute `LoadID` once, in a one-row branch, and add it with Append Fields, so every record has the same value
4. Save an unchanged copy with the date in its name

**Control totals at input: 15 records.**

---

## Step 2: Transform

### Set types
| Field | Type | Why |
|-------|------|-----|
| OrderID, CustomerID, ProductID | V_String | IDs are labels, not amounts |
| OrderDate | Date | |
| Quantity | Int32 | |
| UnitPrice, Discount | FixedDecimal 19.2 | Money, no rounding drift |

Then Formula: `Amount` (FixedDecimal 19.2) = `[Quantity] * [UnitPrice]`. This is before discount, because the file does not say whether `Discount` is a percentage or dollars.

### Validate, with a reason
One Formula field, `RejectReason`:
```
IF IsEmpty([OrderID]) THEN "Missing OrderID"
ELSEIF IsNull([OrderDate]) THEN "Bad date"
ELSEIF IsNull([Quantity]) OR [Quantity] <= 0 THEN "Bad quantity"
ELSEIF IsNull([UnitPrice]) OR [UnitPrice] < 0 THEN "Bad price"
ELSEIF [Status] = "Cancelled" THEN "Cancelled"
ELSE "" ENDIF
```
Filter: `[RejectReason] = ""`.

**A trap:** turning bad text into a number with a Select tool or plain `ToNumber()` can give 0, which passes a null test. Check the text first, or use `ToNumber([UnitPrice], 0, 1)` so that bad values become Null. See [Field Types](../02-Core-Concepts/04-Field-Types.md).

### Check the references
Join to customers on CustomerID. Records in the L output have no customer. Send them to the reject table with the reason "Unknown customer". Do not drop them.

### Check for duplicates
Unique on OrderID. Anything in the D output goes to rejects as "Duplicate OrderID".

### Result
| | Records | Amount |
|---|---------|--------|
| Read | 15 | 2,149.57 |
| Staged | 13 | 1,969.59 |
| Rejected: Cancelled | 2 | 179.98 |
| **Staged + rejected − read** | **0** | **0.00** |

The two rejects are orders 5004 (29.99) and 5013 (149.99).

---

## Step 3: Check Before Publishing

Use a [Test tool](../03-Tools-Reference/Developer/README.md#test) for each:

| Check | Sample result |
|-------|---------------|
| Read = staged + rejected, for records and for amount | 15 = 13 + 2 |
| More than 0 records staged | 13 |
| No duplicate OrderID in stage | 0 |
| Rejects under an agreed limit, such as 5% not counting cancellations | 0% |
| Amount within a normal range of the last load | Your own history |

Turning on **Cancel Running Workflow on Error** helps, but do not count on it to stop a write that has already begun. Make publishing a **separate workflow or job** that starts only after the checks pass.

---

## Step 4: Publish Safely

Load the stage table with **Delete Data & Append**. Then move the data with a stored procedure. In a transaction, either everything happens or nothing does. SQL Server example:

```sql
CREATE OR ALTER PROCEDURE dbo.PublishOrders
    @ExpectedRows INT,
    @ExpectedAmount DECIMAL(19,2)
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    -- Stop if the stage table is not what the workflow says it wrote
    -- (a NULL total would slip past the <> tests, so it is rejected first)
    IF @ExpectedRows IS NULL OR @ExpectedAmount IS NULL
       OR (SELECT COUNT(*) FROM stg.Orders) <> @ExpectedRows
       OR (SELECT COALESCE(SUM(Amount), 0) FROM stg.Orders) <> @ExpectedAmount
    BEGIN
        THROW 50001, 'Stage totals do not match the control totals', 1;
    END;

    BEGIN TRANSACTION;

        DELETE t
        FROM dbo.Orders AS t
        WHERE EXISTS (SELECT 1 FROM stg.Orders AS s WHERE s.OrderID = t.OrderID);

        INSERT INTO dbo.Orders (OrderID, CustomerID, OrderDate, ProductID, Quantity, UnitPrice, Amount, LoadID)
        SELECT OrderID, CustomerID, OrderDate, ProductID, Quantity, UnitPrice, Amount, LoadID
        FROM stg.Orders;

    COMMIT TRANSACTION;
END;
```
Call it with the totals from the workflow, for example `EXEC dbo.PublishOrders 13, 1969.59;`. Give `dbo.Orders` a primary key on `OrderID`, so that a duplicate stops the load.

**Why a rerun is safe:** each order is deleted and inserted again. Run it once or five times, and the table still has 13 orders totaling 1,969.59. With a plain Append, two runs would give 26 orders and 3,939.18.

**What this does not handle:** an order that was loaded earlier and has since been cancelled stays in the table, because it is not in the stage table. Either stage cancelled orders too, with their status, or have the procedure delete them. Decide which, and test it.

---

## Loading Only What Is New

For large sources, read only what changed since the last run:

1. Read the last successful high-water mark from a control table, such as `2024-02-10`
2. Read records changed **on or after** that point, less a small overlap (3 days here): `OrderDate >= '2024-02-07'`
3. Publish as above. The overlap is harmless because reloading a record does not double it
4. Update the mark only after publishing succeeds

In the sample, orders from 2024-02-07 on are 5009 to 5015: 7 records, of which 1 is cancelled and 6 load.

- Use a **last modified** date if the source has one. An order date does not change when someone edits an old order
- Records deleted at the source are never noticed. Do a full comparison from time to time

---

## Common Pitfalls

| Pitfall | Result | Prevention |
|---------|--------|------------|
| Append with no key | Duplicates on rerun | Delete-and-insert or upsert, with a primary key |
| Auto Field in production | Types change with the data | Fixed types in Select |
| Inner join only | Unmatched records vanish | Send L to rejects |
| Rejects nobody reads | The same errors for months | Send the count and amount to an owner |
| No raw copy | Cannot explain last month | Keep the original file |

---

[← Data Cleaning](01-Data-Cleaning.md) | [Next: Report Automation →](03-Report-Automation.md)

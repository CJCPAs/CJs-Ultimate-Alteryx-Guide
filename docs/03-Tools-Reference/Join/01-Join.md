# Join Tool

[Home](../../../README.md) > [Tools Reference](../README.md) > [Join](./README.md) > Join

---

## Overview

The Join tool combines two data streams based on matching values in one or more key fields. It does the job of a lookup such as VLOOKUP, but it returns every match, not only the first.

**Category:** Join
**Icon:** Two arrows merging

---

## Inputs and Outputs

### Inputs
- **L (Left)** - Primary data stream
- **R (Right)** - Lookup/secondary data stream

### Outputs
- **J (Join)** - Rows that matched
- **L (Left)** - Left rows with no match
- **R (Right)** - Right rows with no match

```
[Left Input]─L─┐          ┌─J─→ Matched rows
               ├─[Join]───┼─L─→ Left unmatched
[Right Input]─R─┘          └─R─→ Right unmatched
```

---

## Configuration

### Join Fields
Specify which fields to match on:

| Left Field | Right Field |
|------------|-------------|
| CustomerID | CustID |
| OrderDate | Date |

Fields don't need the same name, but must have compatible types.

### Join by Specific Fields or by Record Position
- **Specific fields** - Match on key values. This is the usual choice
- **Record position** - Match row 1 to row 1, row 2 to row 2, and so on. Use it only when you are certain both inputs are in the same order

**There is no "join type" setting.** The J output is always an inner join. To get other join types, connect the outputs you need to a **Union** tool, with J connected first so it sets the column layout:

| Type | Outputs to Union | SQL Equivalent |
|------|------------------|----------------|
| Inner | J only (no Union needed) | INNER JOIN |
| Left Outer | J + L | LEFT JOIN |
| Right Outer | J + R | RIGHT JOIN |
| Full Outer | J + L + R | FULL OUTER JOIN |

Source: [Join Tool](https://help.alteryx.com/20241/en/designer/tools/join/join-tool.html).

### Select Output Fields
Choose which fields to include from each input:
- Check/uncheck fields
- Rename to avoid conflicts
- Set field order

---

## Join Types Explained

### Inner Join
Only rows that match in both inputs:
```
Left:  A, B, C
Right: B, C, D
Result: B, C (only matching)
```

### Left Outer Join (J + L)
All left rows, matching right where available:
```
Left:  A, B, C
Right: B, C, D
Result: A (null), B (matched), C (matched)
```

### Right Outer Join (J + R)
All right rows, matching left where available:
```
Left:  A, B, C
Right: B, C, D
Result: B (matched), C (matched), D (null)
```

### Full Outer Join (J + L + R)
All rows from both, matching where possible:
```
Left:  A, B, C
Right: B, C, D
Result: A (left only), B, C (matched), D (right only)
```

---

## Common Use Cases

### Add Customer Info to Orders
```
Left: Orders (OrderID, CustomerID, Amount)
Right: Customers (CustomerID, CustomerName, Region)
Join on: CustomerID
Result: Orders with customer details
```

### Find Missing Records
```
Left: Expected Records
Right: Actual Records
Join on: ID
Use Left Unmatched output → Missing records
```

### Validate References
```
Left: Transactions with CategoryCode
Right: Valid Categories
Join on: CategoryCode
Left unmatched → Invalid categories
```

---

## Multiple Join Keys

Join on multiple fields for precise matching:

| Left Field | Right Field |
|------------|-------------|
| CustomerID | CustomerID |
| ProductID | ProductID |
| OrderDate | TransactionDate |

All fields must match for a row to join.

---

## Handling Duplicates

### One-to-One
Each key appears once in each input:
```
Left:  ID=1, ID=2
Right: ID=1, ID=2
Result: 2 rows
```

### One-to-Many
Key appears once in left, multiple times in right:
```
Left:  CustomerID=1
Right: CustomerID=1, CustomerID=1, CustomerID=1
Result: 3 rows (left duplicated)
```

### Many-to-Many (Cartesian)
Key appears multiple times in both:
```
Left:  ID=1, ID=1 (2 rows)
Right: ID=1, ID=1, ID=1 (3 rows)
Result: 6 rows (2 × 3)
```

**Warning:** Many-to-many joins multiply rows, and any amounts summed afterward are overstated. Compare the total before and after the join.

---

## Best Practices

### 1. Understand Your Data
Before joining:
- Know if keys are unique
- Check for duplicates
- Understand expected result

### 2. Use the Right Outputs
- J only when you only want matches
- J + L when you need all primary records
- J + L + R for reconciliation

### 3. Handle Unmatched Records
Don't ignore the L and R outputs. Records left there disappear from your result with no error:
- Log for investigation
- Handle with default values
- Route to error handling

### 4. Rename Conflicting Fields
When both inputs have same field names:
```
CustomerName (from Left)
Right_CustomerName (from Right) ← Rename or remove
```

### 5. Filter Before Joining
Reduce data before join for performance:
```
[Large Table]───[Filter]───[Join]  ✓ Good
[Large Table]───[Join]───[Filter]  ✗ Less efficient
```

---

## Common Patterns

### Left Join with Default Values
```
[Orders]─────L─┐         ┌─J─┐
               ├─[Join]──┤   ├─[Union]──[Formula: Fill nulls]──[Output]
[Customers]──R─┘         └─L─┘
```

### Find Missing/Extra Records
```
[Expected]─L─┐         ┌─J─→ (discard)
             ├─[Join]──┼─L─→ [Missing Report]
[Actual]─R───┘         └─R─→ [Extra Report]
```

### Lookup and Append
```
[Data]─────────L─┐
                 ├─[Join]─J──[Output]
[Lookup Table]─R─┘
```
Check that the L output is empty. If it is not, some records had no lookup value.

---

## Troubleshooting

### "No rows in output"
- Check join fields match
- Verify data types are compatible
- Look for leading/trailing spaces
- Check upper and lower case. Join is case-sensitive, so `ABC` and `abc` do not match. Apply `Uppercase(Trim([Key]))` to both sides first

### "Too many rows in output"
- Likely many-to-many join
- Check for duplicate keys
- De-duplicate before joining

### "Null values in joined fields"
- The record came through the L or R output, so the other side is empty
- Add Formula to handle nulls

### "Type mismatch on join"
- Convert types to match
- A text key and a numeric key cannot be joined until the types agree
- Use Formula/Select to convert

### Performance Issues
- Large datasets take time
- Filter before joining
- Consider In-Database joins
- Check for many-to-many

---

## Examples

### Example 1: Simple Lookup
```
Left (Orders):
| OrderID | CustomerID | Amount |
|---------|------------|--------|
| 1       | 100        | 500    |
| 2       | 101        | 300    |

Right (Customers):
| CustomerID | Name    |
|------------|---------|
| 100        | Alice   |
| 101        | Bob     |

Join on CustomerID, use the J output

Result (J output):
| OrderID | CustomerID | Amount | Name  |
|---------|------------|--------|-------|
| 1       | 100        | 500    | Alice |
| 2       | 101        | 300    | Bob   |
```

### Example 2: Left Join with Unmatched
```
Left (Orders):
| OrderID | CustomerID |
|---------|------------|
| 1       | 100        |
| 2       | 999        | ← No customer 999

Right (Customers):
| CustomerID | Name |
|------------|------|
| 100        | Alice|

J output (matched):
| OrderID | CustomerID | Name  |
|---------|------------|-------|
| 1       | 100        | Alice |

L output (left, no match):
| OrderID | CustomerID |
|---------|------------|
| 2       | 999        |

R output: Empty (no unmatched right)

Union of J + L (left outer join):
| OrderID | CustomerID | Name  |
|---------|------------|-------|
| 1       | 100        | Alice |
| 2       | 999        | NULL  |
```

---

## Related Tools

- [Union](02-Union.md) - Stack data vertically
- [Find Replace](03-Other-Join-Tools.md#find-replace) - Simple lookups
- [Join Multiple](03-Other-Join-Tools.md#join-multiple) - Join 3+ sources

---

[← Join Tools](./README.md) | [Next: Union →](02-Union.md)

# Union Tool

[Home](../../../README.md) > [Tools Reference](../README.md) > [Join](./README.md) > Union

---

## Overview

The Union tool stacks multiple data streams vertically - combining rows from different sources into one output.

**Category:** Join
**Icon:** Two rectangles stacking

---

## How It Works

```
Input 1: [A, B, C]     (3 rows)
Input 2: [D, E]        (2 rows)
Input 3: [F, G, H, I]  (4 rows)
         ↓
Output:  [A, B, C, D, E, F, G, H, I]  (9 rows)
```

All inputs are stacked on top of each other.

---

## Configuration Modes

### Auto Config by Name
Match fields by name across inputs:
```
Input 1: ID, Name, Value
Input 2: ID, Name, Amount
Result:  ID, Name, Value, Amount
         (Value null for Input 2, Amount null for Input 1)
```

### Auto Config by Position
Match fields by column order:
```
Input 1: CustomerID, CustomerName
Input 2: CustID, CustName
Result:  Uses first input's names: CustomerID, CustomerName
```

### Manual Configuration
Explicitly map fields from each input to output.

---

## Configuration Options

### When Columns Differ
For matching by name, choose what to output:
- **Output All Fields** - Keep every column; fill gaps with Null
- **Output Common Subset of Fields** - Keep only the columns that all inputs share

Column names come from input #1.

### Set a Specific Output Order
Choose the order in which the inputs are stacked. This can slow the workflow.

### Track the Source of Each Row
The Union tool does not add a source column. Add one with a Formula tool on each input before the Union:
```
SourceInput = "January"
```

See [Union Tool](https://help.alteryx.com/current/en/designer/tools/join/union-tool.html).

---

## Handling Different Structures

### Same Columns
All inputs have identical columns - straightforward stacking.

### Different Columns
Columns unique to one input:
- Other inputs get NULL for that column
- Or choose Output Common Subset of Fields to drop it

### Different Data Types
Same column name, different types:
- The output type may not be the one you want, and values can be lost in conversion
- Use Select before Union to set the same type on every input

---

## Common Use Cases

### Combine Monthly Files
```
[January]────┐
[February]───┼──[Union]──[Output: Full Year]
[March]──────┘
```

### Stack Multiple Sources
```
[CRM Data]───┐
[Web Data]───┼──[Union]──[Unified Customer List]
[Email Data]─┘
```

### Append Error Records
```
[Valid Data]───┐
               ├──[Union]──[All Records]
[Fixed Errors]─┘
```

---

## Best Practices

### 1. Standardize Before Union
Make column names and types consistent:
```
[Input 1]──[Select: Rename columns]──┐
                                     ├──[Union]
[Input 2]──[Select: Rename columns]──┘
```

### 2. Use Source Indicator
Track which input each row came from. Add a source field with a Formula tool before the Union.

### 3. Check Column Alignment
Verify columns match as expected:
- Run and inspect results
- Check for unexpected NULLs

### 4. Order Matters for Position Mode
In position-based matching:
- First input determines column names
- Ensure consistent column order

---

## Common Patterns

### Pattern: Dynamic File Union
Read files from a folder:
```
[Directory]──[Dynamic Input]──[Continue...]
```
Dynamic Input already stacks files that share the same structure, so no Union is needed. Files with a different structure are skipped with a warning; read those with a batch macro set to configure by name.

### Pattern: Add Source Identifier
Before union, add source field:
```
[File A]──[Formula: Source="A"]──┐
                                  ├──[Union]
[File B]──[Formula: Source="B"]──┘
```

### Pattern: Combine Branches
After Filter or other split:
```
[Data]──[Filter]─T──[Process A]──┐
                └F──[Process B]──┴──[Union]──[Output]
```

---

## Troubleshooting

### Missing Data
- Check that column names match exactly
- Verify inputs are connected
- Check for empty inputs

### Unexpected NULLs
- Columns not matching by name
- Switch to Manual mode
- Standardize column names before Union

### Type Conflicts
- Same column name, different types
- Check the output type in the Metadata view
- Use Select to set consistent types

### Row Order
- Turn on **Set a Specific Output Order** if the order of inputs matters
- Use Sort after Union if specific order needed

---

## Union vs. Join

| Union | Join |
|-------|------|
| Stacks rows vertically | Combines columns horizontally |
| Adds more rows | Adds more columns |
| Inputs should have similar columns | Inputs need matching key |
| Like SQL UNION ALL (keeps duplicates) | Like SQL JOIN |

```
Union:          Join:
A               A + 1
B               B + 2
C         vs    C + 3
+
1
2
3
=
A B C 1 2 3    A1 B2 C3
```

---

## Examples

### Example 1: Simple Stack
```
Input 1:
| ID | Name  |
|----|-------|
| 1  | Alice |

Input 2:
| ID | Name |
|----|------|
| 2  | Bob  |

Output:
| ID | Name  |
|----|-------|
| 1  | Alice |
| 2  | Bob   |
```

### Example 2: Different Columns
```
Input 1:
| ID | Name  | Dept |
|----|-------|------|
| 1  | Alice | IT   |

Input 2:
| ID | Name | Region |
|----|------|--------|
| 2  | Bob  | West   |

Output (by Name):
| ID | Name  | Dept | Region |
|----|-------|------|--------|
| 1  | Alice | IT   | NULL   |
| 2  | Bob   | NULL | West   |
```

### Example 3: With Source Indicator
```
Before the Union:
  Input 1 → Formula: Source = 1
  Input 2 → Formula: Source = 2

Output:
| ID | Name  | Source |
|----|-------|--------|
| 1  | Alice | 1      |
| 2  | Bob   | 2      |
```

---

## Related Tools

- [Join](01-Join.md) - Combine on matching keys
- [Append Fields](03-Other-Join-Tools.md#append-fields) - Attach a small table to every row
- Dynamic Input - Read multiple files

---

[← Join](01-Join.md) | [Next: Append Fields →](03-Other-Join-Tools.md#append-fields)

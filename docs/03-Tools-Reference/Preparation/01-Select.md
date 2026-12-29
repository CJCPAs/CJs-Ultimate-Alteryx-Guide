# Select Tool

[Home](../../../README.md) > [Tools Reference](../README.md) > [Preparation](./README.md) > Select

---

## Overview

The Select tool manages your fields (columns). Use it to keep, remove, rename, reorder, and change the data types of fields.

**Category:** Preparation

---

## What It Does

- Choose which fields to include
- Remove unwanted fields
- Rename fields
- Reorder fields
- Change data types
- Set field sizes

---

## Basic Configuration

### Keeping/Removing Fields
1. Connect data to Select tool
2. Check boxes next to fields to keep
3. Uncheck boxes to remove fields
4. Run workflow

### Field List Columns
| Column | Purpose |
|--------|---------|
| **Checkbox** | Include (checked) or exclude (unchecked) |
| **Field** | Original field name |
| **Rename** | New name (leave blank to keep original) |
| **Type** | Data type dropdown |
| **Size** | Field size for strings |
| **Description** | Optional field description |

---

## Common Operations

### Remove Unwanted Columns
Simply uncheck the fields you don't need:
```
[x] CustomerID
[x] CustomerName
[ ] InternalCode    ← Removed
[x] Email
[ ] TempField       ← Removed
```

### Rename Columns
Click in the Rename column and type new name:
```
Field: "Cust_ID" → Rename: "CustomerID"
Field: "Cust_Nm" → Rename: "CustomerName"
```

### Reorder Columns
Drag and drop fields to change order:
1. Click and hold on the move handle (left side)
2. Drag to new position
3. Release

Or use the sort buttons:
- **Sort** - Alphabetical order
- **Move Up/Down** - Adjust position

### Change Data Type
Click the Type dropdown:
```
String → Int32      (for numeric IDs)
String → Date       (for dates already in YYYY-MM-DD format)
Double → FixedDecimal   (for currency)
```

---

## Advanced Features

### Select All / Deselect All
Use the checkbox in the header row:
- Check to select all
- Uncheck to deselect all
- Then adjust individual fields

### Unknown Fields
The last row of the field list is ***Unknown**. It controls columns that were not there when you configured the tool:

| Setting | Behavior |
|---------|----------|
| **Checked** (default) | New columns pass through |
| **Unchecked** | New columns are dropped without an error |

Leave it checked if you want to notice new source columns. Uncheck it when an output must have a fixed layout. See [Select Tool](https://help.alteryx.com/current/en/designer/tools/preparation/select-tool.html).

### Setting Field Descriptions
Add descriptions for documentation:
```
Field: CustomerID
Description: "Primary key from CRM system"
```

---

## Type Conversion in Select

### String to Number
When changing String to numeric type:
- Non-numeric values raise conversion errors and are lost (they come through as 0 or Null), so check the Results window
- Leading zeros in codes such as ZIP codes or account numbers are removed
- Leading/trailing spaces may cause issues
- Consider cleaning first

### String Size
For String fields, set appropriate size:
```
String(2)    - State codes
String(5)    - ZIP codes
V_String     - Names, emails, addresses, descriptions, and other text of varying length
V_WString    - The same, when text may include characters outside Latin-1
```

### Date Formats
Changing String to Date:
- Works for text in YYYY-MM-DD format
- For any other format, use the DateTime tool or `DateTimeParse` in a Formula tool

---

## Best Practices

### 1. Place Early in Workflow
Add Select right after Input Data:
- Remove unneeded columns early
- Reduces memory usage
- Simplifies downstream logic

### 2. Use Meaningful Names
Rename cryptic fields:
```
"Cust_Cd" → "CustomerCode"
"dt_crt" → "CreatedDate"
"amt_01" → "SalesAmount"
```

### 3. Standardize Types
Set consistent types:
- All IDs as Int32 or String (not mixed)
- All dates as Date, or DateTime when you need the time
- All currency as FixedDecimal

### 4. Right-Size Strings
Don't use String(1000) for 10-character data:
- Wastes memory
- Slows processing
- Use Auto Field or check max lengths

### 5. Document Fields
Add descriptions for:
- Business meaning
- Source system
- Transformation notes

---

## Common Patterns

### Pattern: Clean Input Fields
Immediately after Input Data:
```
[Input Data]───[Select]───[Continue...]
                  │
   - Remove temp columns
   - Fix names
   - Set correct types
```

### Pattern: Prepare for Join
Before Join tool:
```
[Table A]───[Select: Keep KeyField, Rename to JoinKey]───┐
                                                         ├─[Join]
[Table B]───[Select: Keep KeyField, Rename to JoinKey]───┘
```

### Pattern: Output Preparation
Before Output Data:
```
[Process]───[Select: Final column order, names]───[Output]
```

---

## Troubleshooting

### Field Name Conflicts
After Join, you might have:
```
CustomerID (from the Left input)
Right_CustomerID (from the Right input)
```
Use Select to rename and remove duplicates.

### Type Conversion Warnings
When changing types:
- Check for unexpected NULL values
- Review the data first
- Consider Formula for complex conversions

### Missing Fields
If expected field doesn't appear:
- Check input source
- Verify upstream processing
- Check that ***Unknown** is checked in earlier Select tools

---

## Examples

### Example 1: Basic Field Selection
```
Input: 20 fields
Keep: CustomerID, Name, Email, Phone
Result: 4 fields
```

### Example 2: Rename and Reorder
```
Before: id, nm, email, phone
After:  CustomerID, CustomerName, Email, Phone
(Standardized names, logical order)
```

### Example 3: Type Cleanup
```
CustomerID: String → Int32 (only if IDs never start with zero)
OrderDate: String → Date (text already in YYYY-MM-DD format)
Amount: Double → FixedDecimal(19.2)
IsActive: "Y"/"N" text → use a Formula ([IsActive] = "Y"), not Select
```

---

## Related Tools

- [Formula](03-Formula.md) - Create new fields
- [Auto Field](04-Other-Preparation-Tools.md#auto-field) - Automatic type optimization
- [Data Cleansing](04-Other-Preparation-Tools.md#data-cleansing) - Clean text values

---

[← Preparation Tools](./README.md) | [Next: Filter →](02-Filter.md)

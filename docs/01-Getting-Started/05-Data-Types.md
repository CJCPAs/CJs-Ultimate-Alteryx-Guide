# Understanding Data Types

[Home](../../README.md) > [Getting Started](./README.md) > Data Types

---

## Why Data Types Matter

Every column in Alteryx has a data type that determines:
- What values can be stored
- How much memory is used
- What operations are allowed
- How data sorts and compares

Using correct data types prevents errors and improves performance.

---

## Alteryx Data Types Overview

### Numeric Types

| Type | Description | Range | Use Case |
|------|-------------|-------|----------|
| **Byte** | Tiny integer | 0 to 255 | Flags, small counters |
| **Int16** | Small integer | -32,768 to 32,767 | Small whole numbers |
| **Int32** | Standard integer | ±2.1 billion | IDs, counts, years |
| **Int64** | Large integer | ±9.2 quintillion | Large IDs, big counts |
| **Fixed Decimal** | Precise decimal | Varies by precision | Currency, exact math |
| **Float** | Floating point (4 bytes) | ±3.4 × 10³⁸ | Measurements |
| **Double** | Double precision (8 bytes) | ±1.8 × 10³⁰⁸ | Scientific data |

### String Types

| Type | Description | Max Length | Use Case |
|------|-------------|------------|----------|
| **String** | Fixed-length text (Latin-1 characters) | 8,192 characters | Short codes of a consistent length |
| **WString** | Fixed-length text (Unicode) | 8,192 characters | Short international text |
| **V_String** | Variable-length text (Latin-1 characters) | Very large | Names, descriptions, long text |
| **V_WString** | Variable-length text (Unicode) | Very large | Names and long text in any language |

Latin-1 covers most Western European letters. Text outside it (for example, Greek, Arabic, or Chinese) needs a WString or V_WString. Source: [Alteryx Data Types](https://help.alteryx.com/current/en/designer/file-types-support/data-types.html).

### Date/Time Types

| Type | Format | Example |
|------|--------|---------|
| **Date** | YYYY-MM-DD | 2024-01-15 |
| **Time** | HH:MM:SS | 14:30:00 |
| **DateTime** | YYYY-MM-DD HH:MM:SS | 2024-01-15 14:30:00 |

### Other Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Bool** | True/False | Flags, binary states |
| **Blob** | Binary data | Images, files |
| **Spatial** | Geographic data | Maps, coordinates |

---

## Type Notation in Alteryx

Some types also have a size:

```
String, size 50           → String with max 50 characters
FixedDecimal, size 19.2   → 19 characters in total, 2 decimal places
Int32, Double             → No size to set
V_WString                 → Variable-length wide string
```

The size `19.2` on a FixedDecimal means:
- 19 = total precision. Alteryx counts the decimal point and any minus sign in this number
- 2 = decimal places

Only FixedDecimal uses this `precision.scale` setting. The default is 19.6, and the maximum precision is 50. This guide writes sizes in parentheses, such as String(50), as shorthand.

---

## Choosing the Right Type

### For Whole Numbers
```
Small values (0-255)        → Byte
Typical integers            → Int32
Very large numbers          → Int64
```

### For Decimal Numbers
```
Currency/financial          → Fixed Decimal (19.4)
General calculations        → Double
Scientific precision        → Double
```

### For Text
```
Fixed-length codes          → String with appropriate size
Text of varying length      → V_String
International text          → V_WString
```

### For Dates
```
Date only                   → Date
Time only                   → Time
Date and time together      → DateTime
```

---

## Common Type Issues

### Issue 1: Truncated Text
**Problem:** Text is cut off
**Cause:** String size too small
**Fix:** Increase size in Select tool

```
"Customer Service Rep" in String(10)
Result: "Customer S" (truncated!)

Fix: Change to String(50)
```

### Issue 2: Number as Text
**Problem:** Numbers sort incorrectly (1, 10, 2 instead of 1, 2, 10)
**Cause:** Numbers stored as String
**Fix:** Convert to numeric type

**Exception:** Keep identifiers such as ZIP codes, account numbers, and invoice numbers as text if they can start with zero. Converting them to a number removes the leading zeros, and converting back does not restore them.

### Issue 3: Decimal Precision Loss
**Problem:** Totals are off by tiny amounts, or two values that look equal do not match
**Cause:** Float or Double used instead of Fixed Decimal
**Fix:** Use Fixed Decimal for financial data

### Issue 4: Date Not Recognized
**Problem:** Dates treated as text, can't sort or calculate
**Cause:** Dates in unexpected format
**Fix:** Use the DateTime tool or the DateTimeParse function

---

## Converting Data Types

### Using the Select Tool
1. Add a Select tool
2. Click the dropdown in the Type column
3. Choose the new type
4. Run the workflow, then check the Results window for conversion errors

### Using the Formula Tool
```
// String to Number
ToNumber([StringField])

// Number to String
ToString([NumericField])

// String to Date
DateTimeParse([DateString], "%Y-%m-%d")

// Date to String
DateTimeFormat([DateField], "%m/%d/%Y")
```

### Using Auto Field Tool
Reads the data and sets each field to a small type and size that fits it:
1. Add Auto Field tool after your input
2. It analyzes data and sets optimal types
3. Useful for reducing memory usage. It reads every record, so it adds processing time, and types can change when the data changes. Set types with Select when a later step needs a fixed type

---

## Type Conversion Reference

### To Number
```
ToNumber("123")          → 123
ToNumber("123.45")       → 123.45
ToNumber("abc")          → 0, with a conversion message
ToNumber("abc", 1, 1)    → Null, message suppressed
ToNumber("123abc")       → 123 (partial)
```

**Watch out:** By default, text that is not a number (and Null) becomes **0**, not Null. That can silently understate a total or an average. The arguments are `ToNumber(x, [bIgnoreErrors], [keepNulls], [decimalSeparator])`; set `keepNulls` to 1 to get Null instead. See [Conversion Functions](https://help.alteryx.com/designer/current/en/functions/conversion-functions.html).

### To String
```
ToString(123)            → "123"
ToString(123.45)         → "123.45"
ToString([Date])         → "2024-01-15"
```

### To Date
```
DateTimeParse("2024-01-15", "%Y-%m-%d")      → 2024-01-15
DateTimeParse("01/15/2024", "%m/%d/%Y")      → 2024-01-15
DateTimeParse("Jan 15, 2024", "%b %d, %Y")   → 2024-01-15
```

### Date Format Codes
| Code | Meaning | Example |
|------|---------|---------|
| %Y | 4-digit year | 2024 |
| %y | 2-digit year | 24 |
| %m | Month (01-12) | 01 |
| %d | Day (01-31) | 15 |
| %H | Hour (00-23) | 14 |
| %M | Minute (00-59) | 30 |
| %S | Second (00-59) | 45 |
| %b | Month abbreviation | Jan |
| %B | Month full name | January |

---

## Data Type Best Practices

### 1. Right-Size Strings
Don't use a fixed-length String(1000) when String(50) will do:
- Wastes memory
- Slows processing
- Use Auto Field to optimize

### 2. Use Appropriate Numeric Types
```
Good: Int32 for CustomerID (or text, if IDs can start with zero)
Bad:  Double for CustomerID (wastes space, risks precision)

Good: Fixed Decimal for Price
Bad:  Float for Price (precision issues)
```

### 3. Standardize Dates Early
Convert text dates to the Date type (or DateTime if you need the time) at input:
- Enables date functions
- Ensures proper sorting
- Prevents comparison issues

### 4. Handle Nulls Intentionally
```
// Keep missing values missing
ToNumber([Field], 0, 1)

// Turn missing values into 0 only if 0 is the right answer
IF IsNull([Field]) THEN 0 ELSE ToNumber([Field]) ENDIF
```

### 5. Document Non-Obvious Types
Add comments when type choices aren't obvious:
```
// Using Int64 because OrderID exceeds Int32 max
```

---

## Viewing Data Types

### In Results Window
1. Run your workflow
2. Click a tool
3. Switch from the data view to **Metadata** to see each field's name, type, and size

### In Select Tool
1. Add a Select tool
2. See all fields listed with their types
3. Types shown in the dropdown

---

## Memory Usage by Type

Approximate figures, to help you compare types:

| Type | Bytes per Value |
|------|-----------------|
| Bool | 1 |
| Byte | 1 |
| Int16 | 2 |
| Int32 | 4 |
| Int64 | 8 |
| Float | 4 |
| Double | 8 |
| Date | 10 |
| DateTime | 19 |
| String(n) | n bytes |
| WString(n) | 2 × n bytes |

**Example:**
1 million rows × String(100) = 100 MB
1 million rows × String(10) = 10 MB

---

## Practice Exercise

Create a workflow that demonstrates type conversion:

1. **Input Data** with this CSV:
```csv
ID,Name,Amount,Date,Active
1,John,100.50,01/15/2024,Y
2,Jane,200.75,02/20/2024,N
3,Bob,50.25,03/10/2024,Y
```

2. **Select Tool** - Convert:
   - ID → Int32
   - Name → V_String
   - Amount → Fixed Decimal(19.2)
   - Date → Keep as String (for now)
   - Active → String(1)

3. **Formula Tool** - Convert Date and Active:
```
// New column: OrderDate
DateTimeParse([Date], "%m/%d/%Y")     // Data type: Date

// New column: IsActive                 // Data type: Bool
[Active] = "Y"
```

4. **Output** and verify types are correct

---

## Key Takeaways

1. **Every field has a type** - understand what type your data is
2. **Types affect behavior** - sorting, calculations, storage
3. **Convert early** - fix types at the start of your workflow
4. **Right-size strings** - don't waste memory on oversized fields
5. **Consider Auto Field** - reduce field sizes on large data
6. **Fixed Decimal for money** - avoid floating-point precision issues

---

## Quick Reference

### Conversion Functions
| Function | Purpose |
|----------|---------|
| `ToNumber()` | Convert to number |
| `ToString()` | Convert to string |
| `DateTimeParse()` | String to date |
| `DateTimeFormat()` | Date to string |
| `ToDate()` | Convert a YYYY-MM-DD string, number, or date-time to a date |

### Common Type Settings
| Data | Recommended Type |
|------|-----------------|
| IDs | Int32 or Int64; text if they can start with zero |
| Currency | Fixed Decimal(19.4) |
| Names | V_String or V_WString |
| Descriptions | V_String |
| Dates | Date (DateTime if you need the time) |
| Yes/No flags | Bool |

---

[← Previous: First Workflow](04-First-Workflow.md) | [Next: Core Concepts →](../02-Core-Concepts/01-Workflow-Design.md)

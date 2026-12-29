# Expressions & Formulas

[Home](../../README.md) > [Core Concepts](./README.md) > Expressions & Formulas

---

## Introduction

The Formula tool is one of the most powerful and frequently used tools in Alteryx. Expressions let you calculate, clean, and reshape values.

---

## Formula Tool Basics

### Adding a Formula
1. Drag **Formula** tool from Preparation
2. Connect to your data stream
3. In Configuration:
   - Select or create output column
   - Write expression
   - Set data type

### Expression Syntax
```
// Reference columns with square brackets
[ColumnName]

// Basic arithmetic
[Price] * [Quantity]

// String concatenation
[FirstName] + " " + [LastName]

// Conditional logic
IF [Amount] > 100 THEN "Large" ELSE "Small" ENDIF
```

---

## Data Types in Formulas

### Numeric Operations
```
// Addition, subtraction, multiplication, division
[A] + [B]
[A] - [B]
[A] * [B]
[A] / [B]

// Modulo (remainder)
Mod([Number], 10)

// Power
Pow([Base], 2)

// Absolute value
Abs([Number])

// Rounding
Round([Number], 0.01)   // 2 decimal places (nearest multiple of 0.01)
Round([Number], 1)      // Nearest whole number
Ceil([Number])          // Round up
Floor([Number])         // Round down
```

**Watch out:** The second argument of `Round` is the **multiple** to round to, not the number of decimal places. `Round(3.456, 2)` returns 4, not 3.46. If you are used to Excel's `ROUND`, check every rounding formula. See [Math Functions](https://help.alteryx.com/current/en/designer/functions/math-functions.html).

### String Operations
```
// Concatenation
[First] + " " + [Last]

// Length
Length([Text])

// Case conversion
Uppercase([Text])
Lowercase([Text])
TitleCase([Text])

// Trimming
Trim([Text])           // Both ends
TrimLeft([Text])       // Left only
TrimRight([Text])      // Right only

// Substring
Substring([Text], 0, 5)  // First 5 characters
Left([Text], 5)          // First 5 characters
Right([Text], 5)         // Last 5 characters

// Find and replace
Replace([Text], "old", "new")
FindString([Text], "search")  // Returns position or -1
```

### Date Operations
```
// Current date/time
DateTimeNow()
DateTimeToday()

// Extract components
DateTimeYear([Date])
DateTimeMonth([Date])
DateTimeDay([Date])

// Date arithmetic
DateTimeAdd([Date], 7, "days")
DateTimeDiff([Date1], [Date2], "days")

// Parsing strings to dates
DateTimeParse([DateString], "%Y-%m-%d")

// Formatting dates to strings
DateTimeFormat([Date], "%m/%d/%Y")
```

---

## Conditional Logic

### IF-THEN-ELSE
```
// Simple condition
IF [Status] = "Active" THEN 1 ELSE 0 ENDIF

// Multiple conditions (nested)
IF [Score] >= 90 THEN "A"
ELSEIF [Score] >= 80 THEN "B"
ELSEIF [Score] >= 70 THEN "C"
ELSEIF [Score] >= 60 THEN "D"
ELSE "F"
ENDIF
```

### Switch
`Switch(value, default, case1, result1, case2, result2, ...)` maps one field to many results. The default comes second:
```
Switch([Code], "Unknown", "A", "Apple", "B", "Banana", "C", "Cherry")
```

The same logic with IF:
```
IF [Code] = "A" THEN "Apple"
ELSEIF [Code] = "B" THEN "Banana"
ELSEIF [Code] = "C" THEN "Cherry"
ELSE "Unknown"
ENDIF
```

For long lists, keep the mapping in a file and join to it instead.

### Null Handling
```
// Check for null
IsNull([Field])

// Replace null
IIF(IsNull([Field]), "Default", [Field])

// Null function
NULL()  // Returns null value
```

---

## Comparison Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Equals | `[Status] = "Active"` |
| `!=` | Not equals | `[Status] != "Inactive"` |
| `>` | Greater than | `[Amount] > 100` |
| `<` | Less than | `[Amount] < 100` |
| `>=` | Greater or equal | `[Amount] >= 100` |
| `<=` | Less or equal | `[Amount] <= 100` |

**Text comparisons ignore upper and lower case.** `"Active" = "ACTIVE"` is true in a formula ([Operators, 2023.1 documentation](https://help.alteryx.com/20231/designer/operators)). The Join tool works differently: it treats them as different values. Test this on your version, or write `Uppercase([Status]) = "ACTIVE"` so that it does not matter. If you need an exact-case match, use `REGEX_Match` with a third argument of 0.

### Logical Operators
```
// AND - both must be true
[Status] = "Active" AND [Amount] > 100

// OR - either can be true
[Status] = "Active" OR [Priority] = "High"

// NOT - inverts condition
NOT [IsDeleted]

// Combined
([Status] = "Active" AND [Amount] > 100) OR [Priority] = "High"
```

---

## String Functions Reference

### Manipulation
| Function | Description | Example |
|----------|-------------|---------|
| `Trim(s, [chars])` | Remove whitespace, or any of the listed characters, from both ends | `Trim("  hello  ")` → `"hello"` |
| `Left(s, n)` | First n chars | `Left("hello", 2)` → `"he"` |
| `Right(s, n)` | Last n chars | `Right("hello", 2)` → `"lo"` |
| `Substring(s, start, len)` | Extract portion | `Substring("hello", 1, 3)` → `"ell"` |
| `Replace(s, old, new)` | Replace text | `Replace("hello", "l", "x")` → `"hexxo"` |
| `PadLeft(s, n, char)` | Pad left side | `PadLeft("5", 3, "0")` → `"005"` |
| `PadRight(s, n, char)` | Pad right side | `PadRight("5", 3, "0")` → `"500"` |

### Information
| Function | Description | Example |
|----------|-------------|---------|
| `Length(s)` | String length | `Length("hello")` → `5` |
| `FindString(s, search)` | Find position | `FindString("hello", "l")` → `2` |
| `Contains(s, search, [CaseInsensitive=1])` | Check contains | `Contains("hello", "ELL")` → `True`; `Contains("hello", "ELL", 0)` → `False` |
| `StartsWith(s, prefix, [CaseInsensitive=1])` | Check start | `StartsWith("hello", "he")` → `True` |
| `EndsWith(s, suffix, [CaseInsensitive=1])` | Check end | `EndsWith("hello", "lo")` → `True` |

`Contains`, `StartsWith`, and `EndsWith` ignore case unless you pass 0 as the third argument. `FindString` is case-sensitive.

### Case Conversion
| Function | Description | Example |
|----------|-------------|---------|
| `Uppercase(s)` | All uppercase | `Uppercase("Hello")` → `"HELLO"` |
| `Lowercase(s)` | All lowercase | `Lowercase("Hello")` → `"hello"` |
| `TitleCase(s)` | Title case | `TitleCase("hello world")` → `"Hello World"` |

---

## Numeric Functions Reference

### Basic Math
| Function | Description | Example |
|----------|-------------|---------|
| `Abs(n)` | Absolute value | `Abs(-5)` → `5` |
| `Round(n, mult)` | Round to the nearest multiple | `Round(3.456, 0.01)` → `3.46` |
| `Ceil(n)` | Round up | `Ceil(3.2)` → `4` |
| `Floor(n)` | Round down | `Floor(3.8)` → `3` |
| `Mod(n, d)` | Remainder | `Mod(10, 3)` → `1` |
| `Pow(base, exp)` | Power | `Pow(2, 3)` → `8` |
| `Sqrt(n)` | Square root | `Sqrt(16)` → `4` |

### Random and Logarithm
| Function | Description |
|----------|-------------|
| `RandInt(max)` | Random integer 0 to max, inclusive |
| `Rand()` | Random decimal 0 to 1 |
| `Log(n)` | Natural logarithm |
| `Log10(n)` | Base-10 logarithm |

---

## Date Functions Reference

### Current Date/Time
| Function | Returns |
|----------|---------|
| `DateTimeNow()` | Current date and time |
| `DateTimeToday()` | Current date (no time) |

### Extract Components
| Function | Returns | Example |
|----------|---------|---------|
| `DateTimeYear(dt)` | Year | `2024` |
| `DateTimeMonth(dt)` | Month (1-12) | `1` |
| `DateTimeDay(dt)` | Day (1-31) | `15` |
| `DateTimeHour(dt)` | Hour (0-23) | `14` |
| `DateTimeMinutes(dt)` | Minute (0-59) | `30` |
| `DateTimeSeconds(dt)` | Second (0-59) | `45` |
| `DateTimeFormat(dt, "%A")` | Day of week name | `Monday` |

`DateTimeMinutes` and `DateTimeSeconds` are plural; the others are singular. See [DateTime Functions](https://help.alteryx.com/current/en/designer/functions/datetime-functions.html).

### Date Arithmetic
```
// Add time
DateTimeAdd([Date], 1, "years")
DateTimeAdd([Date], 2, "months")
DateTimeAdd([Date], 7, "days")
DateTimeAdd([Date], 24, "hours")

// Difference between dates (first date minus second, whole units only)
DateTimeDiff([EndDate], [StartDate], "days")
DateTimeDiff([EndDate], [StartDate], "months")
```

Only complete units count. From January 15 to February 14 is 0 months. Adding months stops at the month end: January 30, 2016 plus 1 month is February 29, 2016.

### Parsing and Formatting
```
// String to date
DateTimeParse("2024-01-15", "%Y-%m-%d")
DateTimeParse("01/15/2024", "%m/%d/%Y")
DateTimeParse("Jan 15, 2024", "%b %d, %Y")

// Date to string
DateTimeFormat([Date], "%Y-%m-%d")      // 2024-01-15
DateTimeFormat([Date], "%m/%d/%Y")      // 01/15/2024
DateTimeFormat([Date], "%B %d, %Y")     // January 15, 2024
```

### Format Codes
| Code | Meaning | Example |
|------|---------|---------|
| `%Y` | 4-digit year | 2024 |
| `%y` | 2-digit year | 24 |
| `%m` | Month (01-12) | 01 |
| `%d` | Day (01-31) | 15 |
| `%H` | Hour 24h (00-23) | 14 |
| `%I` | Hour 12h (01-12) | 02 |
| `%M` | Minute (00-59) | 30 |
| `%S` | Second (00-59) | 45 |
| `%p` | AM/PM | PM |
| `%b` | Month abbrev | Jan |
| `%B` | Month name | January |
| `%a` | Day abbrev | Mon |
| `%A` | Day name | Monday |

---

## Type Conversion Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `ToNumber(s)` | String to number | `ToNumber("123")` → `123` |
| `ToString(n)` | Number to string | `ToString(123)` → `"123"` |
| `ToNumber(s, [bIgnoreErrors], [keepNulls], [decimalSeparator])` | Control errors, nulls, and the decimal mark | `ToNumber("123456,789", 1, 1, ",")` → `123456.789` |
| `ToDate(s)` | YYYY-MM-DD string to date | `ToDate("2024-01-15")` |

**Watch out:** `ToNumber` returns **0** for text that is not a number (and for Null) unless `keepNulls` is 1. For numbers with a thousands separator, remove it first: `ToNumber(Replace([Amount], ",", ""))`. For European-style `1.234,56`: `ToNumber(Replace([Amount], ".", ""), 0, 1, ",")`.

---

## Regular Expressions

### REGEX_Match
Check if the **whole** string matches a pattern:
```
REGEX_Match([Email], ".+@.+\..+")  // Basic email check
REGEX_Match([Phone], "^\d{3}-\d{3}-\d{4}$")  // Phone format
REGEX_Match([Notes], ".*urgent.*")  // Text anywhere in the field
```

The regex functions ignore case by default. Add a final argument of 0 to make them case-sensitive, for example `REGEX_Match([Code], "[A-Z]{3}", 0)`.

### REGEX_Replace
Replace matching patterns:
```
// Remove non-digits
REGEX_Replace([Phone], "[^0-9]", "")

// Replace multiple spaces with single
REGEX_Replace([Text], "\s+", " ")
```

### REGEX_CountMatches
Count pattern occurrences:
```
REGEX_CountMatches([Text], "[aeiou]")  // Count vowels
```

### Common Regex Patterns
| Pattern | Matches |
|---------|---------|
| `\d` | Any digit |
| `\w` | Word character (letter, digit, underscore) |
| `\s` | Whitespace |
| `.` | Any character |
| `+` | One or more |
| `*` | Zero or more |
| `?` | Zero or one |
| `^` | Start of string |
| `$` | End of string |
| `[abc]` | Any of a, b, or c |
| `[^abc]` | Not a, b, or c |

---

## Practical Examples

### Clean Phone Numbers
```
// Remove all non-digits
REGEX_Replace([Phone], "[^0-9]", "")

// Drop a leading US country code (11 digits starting with 1)
IF Length([CleanPhone]) = 11 AND Left([CleanPhone], 1) = "1"
THEN Right([CleanPhone], 10) ELSE [CleanPhone] ENDIF

// Format as (XXX) XXX-XXXX only when there are exactly 10 digits
IF Length([CleanPhone]) = 10
THEN "(" + Left([CleanPhone], 3) + ") " + Substring([CleanPhone], 3, 3) + "-" + Right([CleanPhone], 4)
ELSE [Phone]
ENDIF
```

### Calculate Age
```
DateTimeDiff(DateTimeToday(), [BirthDate], "years")
```

### Fiscal Year
```
// Fiscal year starts in July and is named for the year it ends
IF DateTimeMonth([Date]) >= 7
THEN DateTimeYear([Date]) + 1
ELSE DateTimeYear([Date])
ENDIF
```

### Full Name from Parts
```
Trim([FirstName]) + " " +
IIF(IsNull([MiddleName]), "", Trim([MiddleName]) + " ") +
Trim([LastName])
```

### Grade Classification
```
IF [Score] >= 90 THEN "A"
ELSEIF [Score] >= 80 THEN "B"
ELSEIF [Score] >= 70 THEN "C"
ELSEIF [Score] >= 60 THEN "D"
ELSE "F"
ENDIF
```

### Percent Change
```
IF IsNull([PreviousValue]) OR [PreviousValue] = 0 THEN NULL()
ELSE ([CurrentValue] - [PreviousValue]) / [PreviousValue] * 100
ENDIF
```

### Handle Division by Zero
```
IF [Denominator] = 0 OR IsNull([Denominator])
THEN NULL()
ELSE [Numerator] / [Denominator]
ENDIF
```
Without this check, dividing by zero gives a Null and a warning. Return 0 instead of `NULL()` only if 0 is a true answer for your report; a made-up 0 can distort averages and hide missing data.

---

## Formula Tips

### Multiple Expressions
Add multiple columns in one Formula tool:
1. Click `+` to add new expression
2. Each expression creates/modifies one column

### Expression Order
Expressions execute in order listed. Reference earlier expressions:
```
Expression 1: [TaxRate] = 0.08
Expression 2: [Tax] = [Subtotal] * [TaxRate]  // Can use TaxRate
Expression 3: [Total] = [Subtotal] + [Tax]     // Can use Tax
```

### Performance Tips
- Simple expressions are faster
- Avoid repeated calculations (calculate once, reference result)
- Use appropriate data types

### Debugging
- Test expressions with simple data first
- Break complex expressions into steps
- Use Browse tools to check intermediate results

---

## Common Errors

### "Field not found"
- Check spelling of column name
- Ensure column exists at that point in workflow
- Match the column name exactly as shown in the Results window, including spaces

### "Type mismatch"
- Converting incompatible types
- Use ToString() or ToNumber() explicitly
- Check for null values

### "Syntax error"
- Missing ENDIF or parentheses
- Incorrect function name
- Wrong number of arguments

---

[← Data Connections](02-Data-Connections.md) | [Next: Field Types →](04-Field-Types.md)

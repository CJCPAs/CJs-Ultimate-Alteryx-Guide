# Data Cleaning Techniques

[Home](../../README.md) > [Use Cases](./README.md) > Data Cleaning

---

## The Reality of Data

Real-world data is messy. Before analysis, you need to clean it. This guide covers common data quality issues and how to fix them. Always keep the original file unchanged and write cleaned data to a new file.

---

## Common Data Problems

1. **Inconsistent formatting** - Dates, phones, names
2. **Missing values** - Nulls, blanks, "N/A"
3. **Duplicates** - Same record multiple times
4. **Invalid values** - Out of range, wrong type
5. **Whitespace issues** - Leading/trailing spaces
6. **Case inconsistencies** - "ACTIVE", "Active", "active"

---

## Problem 1: Whitespace

### The Issue
```
"  John Smith  " vs "John Smith"
```
Leading/trailing spaces cause join failures and inconsistencies.

### The Solution
```
// Formula tool
Trim([Name])

// For all whitespace (including multiple internal spaces)
REGEX_Replace(Trim([Name]), "\s+", " ")
```

### Using Data Cleansing Tool
1. Add Data Cleansing tool
2. Select fields to clean
3. Under the unwanted-characters options, select **Leading and Trailing Whitespace**

---

## Problem 2: Case Inconsistencies

### The Issue
```
"ELECTRONICS", "Electronics", "electronics"
```
Same value, different cases.

### The Solution
```
// Standardize to uppercase
Uppercase([Category])

// Or title case
TitleCase([Category])

// Or lowercase
Lowercase([Category])
```

### When to Use Each
| Style | Use Case |
|-------|----------|
| UPPERCASE | Codes, IDs |
| Title Case | Names, titles |
| lowercase | Email addresses |

**Note:** `TitleCase` changes names such as "McDonald" to "Mcdonald" and "USA" to "Usa". Review names before you replace them.

---

## Problem 3: Inconsistent Dates

### The Issue
```
"01/15/2024"
"2024-01-15"
"15-Jan-2024"
"January 15, 2024"
```
Same date, different formats.

### The Solution
Parse all to a Date field:

```
// Parse various formats
IF REGEX_Match([Date], "^\d{2}/\d{2}/\d{4}$")
THEN DateTimeParse([Date], "%m/%d/%Y")
ELSEIF REGEX_Match([Date], "^\d{4}-\d{2}-\d{2}$")
THEN DateTimeParse([Date], "%Y-%m-%d")
ELSEIF REGEX_Match([Date], "^\d{1,2}-[A-Za-z]{3}-\d{4}$")
THEN DateTimeParse([Date], "%d-%b-%Y")
ELSEIF REGEX_Match([Date], "^(May|[A-Za-z]{4,}) \d{1,2}, \d{4}$")
THEN DateTimeParse([Date], "%B %d, %Y")
ELSE NULL()
ENDIF

// Only if a report needs text in a specific format
DateTimeFormat([CleanDate], "%m/%d/%Y")
```

**Check what was not parsed.** Any format not listed becomes Null. Filter for records where the clean date is Null but the original is not empty, and add a rule or fix them by hand.

**Check month-first or day-first.** `03/04/2024` fits both. The rule above assumes US month-first order. Confirm with whoever supplied the file.

---

## Problem 4: Phone Number Cleanup

### The Issue
```
"(555) 123-4567"
"555-123-4567"
"5551234567"
"+1 555 123 4567"
```

### The Solution
```
// Remove all non-digits
[CleanPhone] = REGEX_Replace([Phone], "[^0-9]", "")

// Drop a leading US country code (11 digits starting with 1)
[CleanPhone] = IF Length([CleanPhone]) = 11 AND Left([CleanPhone], 1) = "1"
THEN Right([CleanPhone], 10) ELSE [CleanPhone] ENDIF

// Format only when there are exactly 10 digits
IF Length([CleanPhone]) = 10
THEN "(" + Left([CleanPhone], 3) + ") " + Substring([CleanPhone], 3, 3) + "-" + Right([CleanPhone], 4)
ELSE NULL()
ENDIF
```

Result for all four: "(555) 123-4567"

Without the country-code step, "+1 555 123 4567" would come out as "(155) 512-4567". Keep the original field so you can review any number that comes out Null. These rules are for US and Canadian numbers only.

---

## Problem 5: Handling Missing Values

### The Issue
- NULL
- Empty string ""
- "N/A", "NA", "n/a"
- "-"
- "Unknown"

### Identifying Missing Values
```
IsNull([Field]) OR
[Field] = "" OR
Uppercase(Trim([Field])) IN ("N/A", "NA", "UNKNOWN", "-", "NULL")
```

### Handling Options
```
// Replace with default
IIF(IsNull([Field]) OR [Field] = "", "Unknown", [Field])

// Replace with calculated value (e.g., average)
// An estimate: flag these rows and disclose it. Do not use it for accounting records
IIF(IsNull([Amount]), [AvgAmount], [Amount])

// Keep as NULL (for later filtering)
IF [Field] IN ("N/A", "", "-") THEN NULL() ELSE [Field] ENDIF
```

---

## Problem 6: Removing Duplicates

### Simple Duplicates
Use **Unique** tool:
1. Select the fields that identify a duplicate
2. The **U** output has the first record of each group
3. The **D** output has the rest; review it before you discard anything

### Keeping Specific Duplicate
Sort first, so the record you want comes first in each group:
```
[Sort: CustomerID ascending, LastOrderDate descending]──[Unique on CustomerID]
U output: the most recent record for each customer
```
Turn off **Use Dictionary Order** in the Sort tool for this. With the AMP Engine, Unique can [keep a different record](https://help.alteryx.com/current/en/designer/workflows/alteryx-amp-engine/tool-use-with-amp.html) than the original engine did, so check the result. When it matters which record you keep, use the row-number method below.

**Avoid** using Summarize with First on one field and Max on another. That can combine a name from one record with a date from a different one.

### Complex Deduplication
```
// Sort, then add row number per group
[Input]──[Sort]──[Multi-Row Formula: Row number by group]

// Keep only row 1 per group
[Filter: RowNum = 1]
```

---

## Problem 7: Standardizing Categories

### The Issue
```
"Electronics", "ELECTRONICS", "electronic", "Electr."
```

### The Solution: Lookup Table
Create a lookup table:
| Original | Standardized |
|----------|--------------|
| Electronics | Electronics |
| ELECTRONICS | Electronics |
| electronic | Electronics |
| Electr. | Electronics |

Then use **Find Replace** tool:
```
[Data]──[Find Replace]──[Clean Data]
           ↑
    [Lookup Table]
```
Choose to match the **entire field**. Matching any part of the field can change values you did not intend, because "electronic" is also part of "Electronics".

### The Solution: Formula
```
IF Uppercase(Trim([Category])) IN ("ELECTRONICS", "ELECTRONIC", "ELECTR.")
THEN "Electronics"
ELSE [Category]
ENDIF
```

---

## Problem 8: Splitting Combined Fields

### The Issue
```
"John Smith" → First: "John", Last: "Smith"
"123 Main St, Suite 100" → Address1, Address2
```

### The Solution: Text To Columns
1. Add **Text To Columns** tool
2. Set delimiter (space, comma, etc.)
3. Specify number of columns

Names with more than two parts ("Mary Ann Smith") need a rule for the extra pieces. Check records with an unexpected number of words before you split.

### The Solution: Regex
```
// First name (before first space)
REGEX_Replace([FullName], "^(\S+).*", "$1")

// Last name (after last space)
REGEX_Replace([FullName], ".*\s(\S+)$", "$1")
```
Trim the field first. A single-word name comes back as both the first and the last name.

---

## Problem 9: Combining Fields

### The Issue
```
First: "John", Last: "Smith" → "John Smith"
```

### The Solution
```
// Simple concatenation
[FirstName] + " " + [LastName]

// With null handling
Trim(
    IIF(IsNull([FirstName]), "", [FirstName]) + " " +
    IIF(IsNull([MiddleName]), "", [MiddleName] + " ") +
    IIF(IsNull([LastName]), "", [LastName])
)
```

---

## Problem 10: Validating Data

### Email Validation
```
REGEX_Match([Email], "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$")
```

### Phone Validation
```
// After cleaning to digits only
Length([Phone]) = 10
```

### Range Validation
```
[Age] >= 0 AND [Age] <= 120
[Date] >= "1900-01-01" AND [Date] <= DateTimeToday()
```

These checks show that a value has the right form, not that it is real or correct.

---

## Complete Cleaning Workflow

```
[Raw Data]
     ↓
[Data Cleansing]──────── Trim whitespace, nulls
     ↓
[Formula: Case]──────── Standardize case
     ↓
[Formula: Parse Dates]── Fix date formats
     ↓
[Find Replace]────────── Standardize categories
     ↓
[Filter: Validation]──── Validate values
     │
     ├─T─→ [Valid Data]──[Unique]──[Output]
     │
     └─F─→ [Invalid Data]──[Error Log]
```

---

## Data Cleansing Tool Reference

The Data Cleansing tool provides multiple options:

| Option | Purpose |
|--------|---------|
| Null Data | Remove rows or columns that are entirely null |
| Replace Nulls | With blanks (text) or 0 (numbers). **Do not use 0 where the amount is unknown** |
| Whitespace | Trim ends, reduce duplicates, or remove all |
| Case | Upper, lower, title |
| Punctuation | Remove unwanted characters |
| Tab/Line Breaks | Remove or reduce |

Some options are on by default, so review them all. Newer releases also have a faster **Data Cleanse Pro** tool that needs the AMP Engine. See [Data Cleansing Tool](https://help.alteryx.com/current/designer/data-cleansing-tool) and [Data Cleanse Pro Tool](https://help.alteryx.com/designer/current/en/tools/preparation/data-cleanse-pro-tool.html).

---

## Best Practices

### 1. Profile First
Use Browse with Data Profile to understand your data:
- What values exist?
- How many nulls?
- What formats are present?

### 2. Clean at Source
If possible, fix data at the source system.

### 3. Document Decisions
Record how you handled each issue.

### 4. Validate After Cleaning
Verify cleaning worked:
- Check record counts
- Compare amount totals before and after
- Spot-check samples
- Test edge cases

### 5. Create Reusable Macros
Package cleaning logic into macros for reuse.

---

## Quick Reference

### Common Cleaning Functions
| Task | Function |
|------|----------|
| Trim spaces | `Trim([Field])` |
| Uppercase | `Uppercase([Field])` |
| Remove non-digits | `REGEX_Replace([F], "[^0-9]", "")` |
| Replace null | `IIF(IsNull([F]), "default", [F])` |
| Parse date | `DateTimeParse([F], "%m/%d/%Y")` |

---

[← Use Cases](./README.md) | [Next: ETL Pipelines →](02-ETL-Pipelines.md)

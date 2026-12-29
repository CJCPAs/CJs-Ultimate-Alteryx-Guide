# Formula Function Reference

[Home](../../README.md) > [Resources](./README.md) > Formula Reference

---

Reference guide for commonly used Alteryx formula functions.

*For the complete official function reference, see [Functions: Quick Reference](https://help.alteryx.com/designer/current/en/functions/functions--quick-reference.html). Square brackets in the function patterns below mark optional arguments.*

---

## Conditional Functions

### IF-THEN-ELSE
```
IF condition THEN result1 ELSE result2 ENDIF

IF condition1 THEN result1
ELSEIF condition2 THEN result2
ELSE result3
ENDIF
```

### IIF (Inline If)
```
IIF(condition, true_result, false_result)
```

### Switch
```
Switch(value, default, case1, result1, case2, result2, ...)
```
The default is the **second** argument. Example: `Switch([Code], "Unknown", "A", "Apple", "B", "Banana")`

---

## Logical Functions

| Function | Description | Example |
|----------|-------------|---------|
| `AND` | Logical AND | `[A] > 0 AND [B] > 0` |
| `OR` | Logical OR | `[A] = 1 OR [B] = 1` |
| `NOT` | Logical NOT | `NOT [IsActive]` |
| `True()` | Returns True | `True()` |
| `False()` | Returns False | `False()` |

---

## Math Functions

### Basic
| Function | Description | Example |
|----------|-------------|---------|
| `+` | Addition | `[A] + [B]` |
| `-` | Subtraction | `[A] - [B]` |
| `*` | Multiplication | `[A] * [B]` |
| `/` | Division | `[A] / [B]` |
| `Mod(n, d)` | Remainder of whole numbers (decimals are cut off first) | `Mod(10, 3)` → 1 |
| `Pow(base, exp)` | Power | `Pow(2, 3)` → 8 |

### Rounding
| Function | Description | Example |
|----------|-------------|---------|
| `Abs(n)` | Absolute value | `Abs(-5)` → 5 |
| `Ceil(n, [mult])` | Round up | `Ceil(4.2)` → 5 |
| `Floor(n, [mult])` | Round down | `Floor(4.8)` → 4 |
| `Round(n, mult)` | Round to the nearest multiple of `mult` | `Round(3.456, 0.01)` → 3.46 |

**The second argument of `Round` is a multiple, not a number of decimals.** `Round(3.456, 2)` returns 4, and `Round(15, 10)` returns 20. Use 0.01 for cents and 1 for whole numbers.

### Advanced
| Function | Description | Example |
|----------|-------------|---------|
| `Sqrt(n)` | Square root | `Sqrt(16)` → 4 |
| `Log(n)` | Natural log | `Log(10)` → 2.303 |
| `Log10(n)` | Log base 10 | `Log10(100)` → 2 |
| `Exp(n)` | e^n | `Exp(1)` → 2.718 |
| `Rand()` | Random 0-1 | `Rand()` → 0.534 |
| `RandInt(n)` | Random int 0 to n, inclusive | `RandInt(10)` → 7 |

### Statistical
| Function | Description |
|----------|-------------|
| `Average(n1, n2, ...)` | Average of values |
| `Max(n1, n2, ...)` | Maximum value |
| `Min(n1, n2, ...)` | Minimum value |

---

## String Functions

### Basic
| Function | Description | Example |
|----------|-------------|---------|
| `+` | Concatenate | `"Hello " + "World"` |
| `Length(s)` | String length | `Length("Hello")` → 5 |

### Case
| Function | Description | Example |
|----------|-------------|---------|
| `Uppercase(s)` | To uppercase | `Uppercase("hello")` → "HELLO" |
| `Lowercase(s)` | To lowercase | `Lowercase("HELLO")` → "hello" |
| `TitleCase(s)` | Title case | `TitleCase("john doe")` → "John Doe" |

### Extraction
| Function | Description | Example |
|----------|-------------|---------|
| `Left(s, n)` | First n chars | `Left("Hello", 2)` → "He" |
| `Right(s, n)` | Last n chars | `Right("Hello", 2)` → "lo" |
| `Substring(s, start, len)` | Extract portion | `Substring("Hello", 1, 3)` → "ell" |
| `GetWord(s, n)` | Get nth word | `GetWord("a b c", 1)` → "b" |

### Trimming
| Function | Description | Example |
|----------|-------------|---------|
| `Trim(s, [chars])` | Trim both ends | `Trim("  hi  ")` → "hi" |
| `TrimLeft(s)` | Trim left | `TrimLeft("  hi")` → "hi" |
| `TrimRight(s)` | Trim right | `TrimRight("hi  ")` → "hi" |

The optional `chars` argument is a **set of characters** to strip from the ends, not a phrase.

### Search/Replace
| Function | Description | Example |
|----------|-------------|---------|
| `FindString(s, find)` | Position of find (-1 if not found) | `FindString("Hello", "ll")` → 2 |
| `Replace(s, old, new)` | Replace text | `Replace("Hello", "l", "x")` → "Hexxo" |
| `ReplaceFirst(s, old, new)` | Replace first occurrence | `ReplaceFirst("abcdefb", "b", "_")` → "a_cdefb" |
| `Contains(s, find, [CaseInsensitive=1])` | True if contains | `Contains("Hello", "ell")` → True |
| `StartsWith(s, prefix, [CaseInsensitive=1])` | True if starts with | `StartsWith("Hello", "He")` → True |
| `EndsWith(s, suffix, [CaseInsensitive=1])` | True if ends with | `EndsWith("Hello", "lo")` → True |

`Contains`, `StartsWith`, and `EndsWith` **ignore case by default**. Pass 0 to make them case-sensitive: `Contains("123ABC", "abc", 0)` → False. `FindString` is case-sensitive.

### Padding
| Function | Description | Example |
|----------|-------------|---------|
| `PadLeft(s, n, char)` | Pad left to n chars | `PadLeft("5", 3, "0")` → "005" |
| `PadRight(s, n, char)` | Pad right to n chars | `PadRight("5", 3, "0")` → "500" |

### Splitting
| Function | Description |
|----------|-------------|
| `CountWords(s)` | Count words separated by spaces |
| `GetWord(s, n)` | Get nth word (0-based) |

---

## Date Functions

### Current Date/Time
| Function | Returns |
|----------|---------|
| `DateTimeNow()` | Current date and time |
| `DateTimeToday()` | Current date (no time) |

### Extract Components
| Function | Returns | Range |
|----------|---------|-------|
| `DateTimeYear(dt)` | Year | 4 digits |
| `DateTimeMonth(dt)` | Month | 1-12 |
| `DateTimeDay(dt)` | Day | 1-31 |
| `DateTimeHour(dt)` | Hour | 0-23 |
| `DateTimeMinutes(dt)` | Minute | 0-59 |
| `DateTimeSeconds(dt)` | Second | 0-59 |
| `DateTimeFormat(dt, "%A")` | Day of week | Monday-Sunday |

`DateTimeMinutes` and `DateTimeSeconds` are plural. There is no documented `DateTimeDayOfWeek` function.

### Date Arithmetic
```
DateTimeAdd(dt, n, units)
// units: "years", "months", "days", "hours", "minutes", "seconds"

DateTimeDiff(dt1, dt2, units)
// Returns dt1 minus dt2, in complete units only
```
- Put the later date first to get a positive number
- `DateTimeDiff("2016-02-14", "2016-01-15", "months")` returns 0, because a full month has not passed
- `DateTimeAdd("2016-01-30", 1, "months")` returns February 29, 2016 (it stops at the month end)

### Parsing and Formatting
```
DateTimeParse(string, format)
DateTimeFormat(datetime, format)
```
For `DateTimeParse`, the format describes the **input** text. For `DateTimeFormat`, it describes the **output** you want.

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
| `%B` | Month full | January |
| `%a` | Day abbrev | Mon |
| `%A` | Day full | Monday |

---

## Conversion Functions

| Function | Description | Example |
|----------|-------------|---------|
| `ToNumber(s, [bIgnoreErrors], [keepNulls], [decimalSeparator])` | String to number | `ToNumber("123")` → 123 |
| `ToString(n)` | Number to string | `ToString(123)` → "123" |
| `ToString(n, d)` | With decimals | `ToString(3.14, 2)` → "3.14" |
| `ToDate(s)` | YYYY-MM-DD string to date | `ToDate("2024-01-15")` |

**`ToNumber` returns 0 for text that is not a number, and for Null, unless `keepNulls` is 1.** `ToNumber("abc")` → 0; `ToNumber("abc", 1, 1)` → Null. It stops at the first character that is not part of a number, so `ToNumber("2022 June")` → 2022. See [Conversion Functions](https://help.alteryx.com/designer/current/en/functions/conversion-functions.html).

---

## Null Functions

| Function | Description | Example |
|----------|-------------|---------|
| `IsNull(x)` | True if null | `IsNull([Field])` |
| `IsEmpty(x)` | True if null or empty | `IsEmpty([Field])` |
| `NULL()` | Returns null | `NULL()` |

---

## Regular Expression Functions

| Function | Description |
|----------|-------------|
| `REGEX_Match(s, pattern, [icase=1])` | True if the **whole** string matches the pattern |
| `REGEX_Replace(s, pattern, replace, [icase=1])` | Replace all matches; use `$1`, `$2` for captured groups |
| `REGEX_CountMatches(s, pattern, [icase=1])` | Count matches |

These ignore case by default; pass 0 as the last argument to match case. To find text anywhere in a field with `REGEX_Match`, use `.*` on both sides: `REGEX_Match([Notes], ".*urgent.*")`.

### Common Patterns
| Pattern | Matches |
|---------|---------|
| `\d` | Any digit |
| `\w` | Word character |
| `\s` | Whitespace |
| `.` | Any character |
| `*` | Zero or more |
| `+` | One or more |
| `?` | Zero or one |
| `^` | Start of string |
| `$` | End of string |
| `[abc]` | Any of a, b, c |
| `[^abc]` | Not a, b, c |

---

## Examples

### Safe Division
```
IIF([Denominator] = 0, NULL(), [Numerator] / [Denominator])
```
Return 0 instead only when 0 is a true answer.

### Full Name
```
Trim([First]) + " " + Trim([Last])
```

### Age Calculation
```
DateTimeDiff(DateTimeToday(), [BirthDate], "years")
```

### Phone Formatting
For a field that already holds exactly 10 digits (see [Data Cleaning](../05-Use-Cases/01-Data-Cleaning.md) to prepare it):
```
"(" + Left([Phone], 3) + ") " +
Substring([Phone], 3, 3) + "-" +
Right([Phone], 4)
```

### Email Validation
```
REGEX_Match([Email], "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$")
```

---

[← Keyboard Shortcuts](02-Shortcuts.md) | [Next: External Resources →](04-External-Resources.md)

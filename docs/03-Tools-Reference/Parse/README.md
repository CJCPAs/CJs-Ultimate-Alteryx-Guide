# Parse Tools

[Home](../../../README.md) > [Tools Reference](../README.md) > Parse

---

Tools that pull structured fields out of text. *Written December 2026. Option labels vary by version, and the examples have not been run in Designer.*

| Tool | Use it when |
|------|-------------|
| [Text To Columns](#text-to-columns) | A delimiter separates the pieces |
| [RegEx](#regex) | The pieces follow a pattern |
| [DateTime](#datetime) | You need to turn text into a date, or a date into text |
| [XML Parse](#xml-parse) | The field holds XML |
| [JSON Parse](#json-parse) | The field holds JSON. Designer lists this tool under Developer |

**One rule for all of them:** keep the original field, and count the records that did not parse. A failed parse usually gives a null, not an error.

---

## Text To Columns

Splits one field at a delimiter, into columns or into rows ([Text To Columns Tool](https://help.alteryx.com/current/en/designer/tools/parse/text-to-columns-tool.html)).

### Split to columns
Field `Account` = `100-4010-NY`, delimiter `-`, 3 columns:

| Account1 | Account2 | Account3 |
|----------|----------|----------|
| 100 | 4010 | NY |

The results are text, which is right for account codes. If a value has more pieces than columns, choose what happens: leave the extra in the last column, or drop it with or without a warning. **Leave Extra in Last Column** is safest while you learn the data.

### Split to rows
Field `Products` = `P001, P003, P004` for order 7001 (a made-up order):

| OrderID | Products |
|---------|----------|
| 7001 | P001 |
| 7001 | ` P003` |
| 7001 | ` P004` |

- The pieces keep their leading space. Trim them, or joins will fail
- **Amounts repeat on every row.** If order 7001 has a total of 230.00, splitting makes it 690.00 in a sum. Split a copy that has only the key and the list, or allocate the amount

### Delimiters
- You can enter several characters, and *each one* is a delimiter. `, ` splits on commas and on spaces
- Use `\t` for tab and `\n` for a new line
- For names such as `"Smith, John"`, turn on the option to ignore delimiters in quotes
- If you are splitting a whole CSV file this way, let Input Data read it as CSV instead

---

## RegEx

Matches a pattern. There are four output methods ([RegEx Tool](https://help.alteryx.com/current/en/designer/tools/parse/regex-tool.html)):

| Method | Result |
|--------|--------|
| Replace | Text with matches replaced |
| Tokenize | Each match becomes a column or row |
| Parse | Each group in parentheses becomes a new field |
| Match | A true/false field |

Case Insensitive is on by default.

### Parse example
Text: `INV-2026-00123 | $1,250.00`
```
INV-(\d{4})-(\d+)\s*\|\s*\$([\d,]+\.\d{2})
```

| Year | Number | AmountText |
|------|--------|------------|
| 2026 | 00123 | 1,250.00 |

Then convert the amount: `ToNumber(Replace([AmountText], ",", ""), 0, 1)` gives 1250.

### Tokenize example
Text: `Pays INV-1001, INV-1007 and INV-1012`. Pattern `INV-\d+`, split to rows, gives three rows: `INV-1001`, `INV-1007`, `INV-1012`. This is useful for matching one payment to several invoices.

### Pattern basics
| Pattern | Matches |
|---------|---------|
| `\d` `\d{4}` `\d+` | One digit; exactly four; one or more |
| `\s*` | Any amount of white space, including none |
| `[A-Z]{2}` | Two letters |
| `( )` | A group to capture |
| `\$` `\.` `\\|` | A literal `$`, `.`, or `\|` |
| `^` `$` | Start and end of the text |

Test on real values, including bad ones, before you trust a pattern. For the formula versions, see [Regular expression functions](../../07-Resources/03-Formula-Reference.md#regular-expression-functions).

---

## DateTime

Converts text to a date or a date to text, using a format you choose from a list or type ([DateTime Tool](https://help.alteryx.com/20232/en/designer/tools/parse/datetime-tool.html)).

- **The format describes the text.** `01/15/2024` is `MM/dd/yyyy`
- `mm` and `MM` are different: `MM` is month, `mm` is minutes
- Custom formats can use `dd/MM/yyyy` style or `%d/%m/%Y` style, but not both together
- **Two-digit years** are placed between 66 years before and 33 years after the current year. In 2026 that means 1960 to 2059, so a birth year of `58` becomes 2058. Get four-digit years if you can
- One tool handles one format. For a column with several, use the formula in [Data Cleaning, Problem 3](../../05-Use-Cases/01-Data-Cleaning.md#problem-3-inconsistent-dates)

**Check:** filter for records where the new date is null and the original is not empty.

---

## XML Parse

Turns XML in a field into columns ([XML Parse Tool](https://help.alteryx.com/current/en/designer/tools/parse/xml-parse-tool.html)).

```xml
<Orders>
  <Order><ID>5001</ID><Amount>59.98</Amount></Order>
  <Order><ID>5002</ID><Amount>149.99</Amount></Order>
</Orders>
```
Choose **Specific Child Name**, enter `Order` (the name is case-sensitive), and select **Return Child Values**:

| ID | Amount |
|----|--------|
| 5001 | 59.98 |
| 5002 | 149.99 |

- **Auto Detect Child** looks at only the first record, so it can choose the wrong element for the rest. Name the element
- For nested data, select **Return Outer XML**, then add a second XML Parse on that field
- **Ignore XML Errors and Continue** can lose records quietly. If you use it, compare counts

---

## JSON Parse

Turns JSON in a field into rows of names and values ([JSON Parse Tool](https://help.alteryx.com/20241/en/designer/tools/developer/json-parse-tool.html)).

```json
{"orders":[{"id":5001,"amount":59.98},{"id":5002,"amount":149.99}]}
```

| JSON_Name | JSON_ValueString |
|-----------|------------------|
| orders.0.id | 5001 |
| orders.0.amount | 59.98 |
| orders.1.id | 5002 |
| orders.1.amount | 149.99 |

### Turn the rows back into a table
1. **Text To Columns** on `JSON_Name`, delimiter `.`, 3 columns: gives `orders`, `0`, `id`
2. **Cross Tab**: group by the second piece, headers from the third piece, values from `JSON_ValueString`, method First
3. **Select**: rename and set types

| id | amount |
|----|--------|
| 5001 | 59.98 |
| 5002 | 149.99 |

- If the input has several records (for example, one per API page), **add a Record ID first and group by it too**. Every page starts again at 0, so without it the pages overwrite each other
- A field that is missing from every record produces no column. See [Cross Tab](../Transform/02-Other-Transform-Tools.md#cross-tab)
- Names that contain a `.` break step 1

For a full example with paging, see [API Data Extraction](../../05-Use-Cases/04-API-Data-Extraction.md).

---

[← Join Tools](../Join/README.md) | [Tools Reference](../README.md) | [Next: Transform Tools →](../Transform/README.md)

# Error Handling Basics

[Home](../../README.md) > [Core Concepts](./README.md) > Error Handling

---

## Why Error Handling Matters

Data is messy. Files are missing. Connections fail. Good error handling:
- Prevents workflow crashes
- Provides meaningful feedback
- Enables automated recovery
- Maintains data quality

---

## Types of Errors

### Configuration Errors
Occur before running:
- Missing input files
- Invalid tool settings
- Connection problems

**Solution:** Fix configuration before running

### Runtime Errors
Occur during execution:
- Data type mismatches
- Division by zero
- Memory exhaustion

**Solution:** Build defensive logic

### Data Quality Errors
Invalid or unexpected data:
- Null values where not expected
- Format violations
- Out-of-range values

**Solution:** Validate and clean data

---

## The Message Tool

Output information during workflow execution.

### Message Types
| Type | Purpose | Color |
|------|---------|-------|
| **Message** | Informational | None |
| **Warning** | Potential issue | Yellow |
| **Error** | Critical problem | Red |
| **Field Conversion Error** | Type issues | Shown with other conversion errors |
| **Error - And Stop Passing Records** | Critical problem; no more records leave the tool | Red |

### Configuration
Choose **when** to send the message, then its type and text:

- Before the first record
- Before (or after) rows where an expression is true
- After the last record

```
When:               Before Rows Where Expression is True
Expression:         IsNull([Amount])
Message Type:       Warning
Message Expression: "Missing amount for order " + ToString([OrderID])
```

All records pass through the tool either way, unless you choose the type that stops them. See [Message Tool](https://help.alteryx.com/designer/current/en/tools/developer/message-tool.html).

### Use Cases
```
// Progress information
"Starting data load..."

// Record count (add a RecordCount field first, for example with Summarize)
"Loaded " + ToString([RecordCount]) + " records"
```

---

## The Test Tool

Checks conditions and raises an **error** when one is not met. It does not split or route records: use a **Filter** tool for that. See [Test Tool](https://help.alteryx.com/designer/current/en/tools/developer/test-tool.html).

### How It Works
- Connect one or more data streams
- Add named tests that you expect to be true
- If a test fails, the workflow reports an error with the name you gave the test

### Configuration
```
Test Name:  "All amounts are positive"
Test Type:  Expression is true for all records
Expression: [Amount] > 0
```

*Exact option labels vary by version.*

### Multiple Tests
Add several tests in one tool:
```
Test 1: [Amount] > 0
Test 2: NOT IsNull([Date])
Test 3: Length([Name]) > 0
```

By default, a test error is reported only when the workflow has no other errors.

### Does a Failed Test Stop the Output?
Not by itself. Other branches can still write their files. To prevent bad output, turn on **Cancel Running Workflow on Error** in the workflow's **Runtime** settings (with the AMP Engine this needs [version 2024.2 or later](https://help.alteryx.com/release-notes/en/designer-release-notes/designer-2024-2-release-notes.html)), write to a staging location first, and check the results before you publish them.

### Handling Failed Records
Use a Filter tool to route failed records to:
- Log file for review
- Error handling workflow
- Notification system

---

## Defensive Formula Writing

### Handle NULLs
```
// If either field is null, the result is null (no error is raised)
[Quantity] * [Price]

// Flag the problem so someone can fix it
IF IsNull([Quantity]) OR IsNull([Price])
THEN "Missing input"
ELSE "OK"
ENDIF
```

Replacing a missing price with 0 makes the total look complete when it is not. Do that only when 0 is the right business answer.

### Prevent Division by Zero
```
// Risky - gives a null and a warning when Denominator is 0
[Numerator] / [Denominator]

// Good - safe division
IF [Denominator] = 0 OR IsNull([Denominator])
THEN NULL()
ELSE [Numerator] / [Denominator]
ENDIF
```

### Safe Type Conversion
```
// Risky - non-numeric text and nulls become 0
ToNumber([TextField])

// Better - keeps bad values as null so you can find them
ToNumber([TextField], 0, 1)

// Stricter - also rejects partly numeric text such as "123abc"
IF REGEX_Match([TextField], "^-?[0-9]+\.?[0-9]*$")
THEN ToNumber([TextField])
ELSE NULL()
ENDIF
```

### Safe Date Parsing
```
// Validate before parsing
IF REGEX_Match([DateField], "^\d{4}-\d{2}-\d{2}$")
THEN DateTimeParse([DateField], "%Y-%m-%d")
ELSE NULL()
ENDIF
```

---

## Input Validation Patterns

### Required Fields
```
// Expression for a Filter tool (to route records) or a Test tool (to raise an error)
Test: NOT IsNull([CustomerID]) AND [CustomerID] != ""
Error: "CustomerID is required"
```

### Format Validation
```
// Email format
Test: REGEX_Match([Email], ".+@.+\..+")
Error: "Invalid email format"

// Phone format
Test: REGEX_Match([Phone], "^\d{10}$")
Error: "Phone must be 10 digits"
```

### Range Validation
```
// Numeric range
Test: [Age] >= 0 AND [Age] <= 120
Error: "Age must be between 0 and 120"

// Date range
Test: [OrderDate] >= "2020-01-01" AND [OrderDate] <= DateTimeToday()
Error: "Invalid order date"
```

### Referential Validation
Use Join to check if values exist in reference table:
- J output → Records with a valid reference
- L output → Records whose reference was not found

---

## Handling Missing Files

### Check File Existence
Use Directory tool to list files, then check if expected file exists.

### Dynamic File Paths
Build file paths dynamically:
```
[BasePath] + [FileName] + ".csv"
```

### Default Values
When file might be missing:
1. List the folder with the Directory tool
2. Raise an error with a Test or Message tool if the expected file is not there
3. Use default data only if that is documented and visible in the output

---

## Connection Error Handling

### Database Connections
- Set appropriate timeout values
- Implement retry logic (using iterative macros)
- Have fallback data sources

### API Connections
- Handle HTTP error codes
- Wait longer between each retry (exponential backoff)
- Log failed requests

### Network Issues
- Cache data locally when possible
- Build workflows to handle partial data
- Include checksums for data integrity

---

## Logging Best Practices

### What to Log
- Workflow start/end times
- Record counts at key points
- Errors and warnings
- Input file names
- Parameter values

### Log Format
Create a standardized log format:
```
[Timestamp] | [Workflow] | [Level] | [Message]
2024-01-15 14:30:00 | SalesReport | INFO | Processing started
2024-01-15 14:30:05 | SalesReport | INFO | Loaded 1000 records
2024-01-15 14:30:10 | SalesReport | WARN | 5 null values in Amount
2024-01-15 14:30:15 | SalesReport | INFO | Processing completed
```

### Logging Implementation
1. Create log records with Formula tool
2. Use Union to combine log streams
3. Append to a database table (or an Excel sheet). The Output Data tool [does not append to an existing CSV file](https://community.alteryx.com/discussion/1239216/append-rows-in-a-csv-file); for CSV, write a new dated file for each run

---

## Error Recovery Strategies

### Skip Bad Records
Route invalid records to error output, continue processing valid ones:
```
[Input]───[Filter: valid?]─T──[Process]───[Output]
                         └F──[Error Log]
```
Report how many records, and what total value, were set aside. Silently skipped records are a common cause of wrong totals.

### Default Values
Replace invalid data with defaults, only where the default is agreed and documented:
```
IIF(IsNull([Amount]), 0, [Amount])
```

### Retry Logic
For transient errors (network, API limits):
1. Capture failed records
2. Wait/delay
3. Retry processing
4. After max retries, log failure

### Graceful Degradation
When secondary data unavailable:
1. Check if source exists
2. If not, proceed without it
3. Note limitation in output

---

## Workflow-Level Error Handling

### Events Tab
Configure workflow-level responses:
1. Click an empty area of the canvas
2. In the Configuration window, open the **Events** tab
3. Add an event and choose when it runs, such as **After Run With Errors**

The Events tab is not available for batch, iterative, or location optimizer macros. See [Workflow Configuration](https://help.alteryx.com/designer/current/en/workflows/workflow-configuration.html).

### Email Notifications
Send email on error:
- Configure SMTP settings
- Build error message
- Include relevant details, but not confidential data

### Run Command
Execute external programs on error:
- Call PowerShell scripts
- Trigger monitoring alerts
- Update status dashboards

---

## Debugging Techniques

### Browse Tool
Insert Browse tools to inspect data:
```
[Input]───[Transform]───[Browse]───[Output]
                           ↑
                    Inspect data here
```

### Disable Containers
Isolate problem areas:
1. Put sections in containers
2. Disable a container to stop its tools from running. Tools after it receive no data from it, so disable from the end of a branch backward
3. Disable output tools while you test, so you do not overwrite good files

### Run Part of a Workflow
Right-click a tool and choose **Run Until Selected Tool** (AMP Engine only). Tools after it do not run. See [Build Workflows](https://help.alteryx.com/designer/current/en/workflows/build-workflows.html).

### Cache and Run
Right-click a tool and choose **Cache and Run Workflow**. Later runs start from the cached data, so you can iterate faster. Clear the cache when the source data changes. You can also write to a temporary `.yxdb` file and read from it.

### Workflow XML
For deep debugging, turn on **Display XML in Properties Window** (**Options** > **User Settings** > **Edit User Settings** > **Advanced**)

---

## Error Handling Checklist

### Input Validation
- [ ] Check for required fields
- [ ] Validate data formats
- [ ] Verify value ranges
- [ ] Handle null values

### Processing
- [ ] Protect against division by zero
- [ ] Handle type conversion errors
- [ ] Validate lookup results
- [ ] Check for empty datasets

### Output
- [ ] Verify output file paths
- [ ] Check write permissions
- [ ] Confirm record counts
- [ ] Log completion status

### Recovery
- [ ] Route errors to logs
- [ ] Provide meaningful error messages
- [ ] Consider retry logic
- [ ] Enable notifications

---

## Common Error Patterns

### Pattern: Validate-Process-Report
```
[Input]───[Filter: valid?]─T──[Process]───[Output]
                         └F──[Log Errors]───[Error Report]
```

### Pattern: Isolate Risky Steps in Macros
Alteryx has no try-catch. A batch macro can process one file or request at a time, so you can record which ones succeeded and which did not.

### Pattern: Checkpoint and Recovery
Save progress at checkpoints, resume from last checkpoint on failure.

---

## Quick Reference

### Test Tool Expressions
```
NOT IsNull([Field])           // Required field
[Amount] > 0                  // Positive number
REGEX_Match([Email], ".+@.+") // Email format
[Date] <= DateTimeToday()     // Date not future
Length([Code]) = 5            // Exact length
```

### Safe Formula Patterns
```
// Safe division
IIF([D]=0, NULL(), [N]/[D])

// Null replacement
IIF(IsNull([F]), "default", [F])

// Safe conversion
IIF(REGEX_Match([S],"^\d+$"), ToNumber([S]), NULL())
```

---

[← Field Types](04-Field-Types.md) | [Next: Tools Reference →](../03-Tools-Reference/)

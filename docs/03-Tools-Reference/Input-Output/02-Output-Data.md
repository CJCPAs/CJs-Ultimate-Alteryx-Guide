# Output Data Tool

[Home](../../../README.md) > [Tools Reference](../README.md) > [Input/Output](./README.md) > Output Data

---

## Overview

The Output Data tool writes workflow results to files, databases, or other destinations.

**Category:** In/Out

---

## Supported Destinations

### Files
| Format | Extensions | Notes |
|--------|------------|-------|
| Delimited | .csv, .txt | Configurable delimiter |
| Excel | .xlsx | Multiple sheets supported |
| Alteryx | .yxdb | Efficient native format |
| JSON | .json | Structured output |
| Parquet | .parquet | Columnar, compressed |

For PDF, HTML, Word, or formatted Excel reports, use the Reporting tools with the **Render** tool instead.

### Databases
- SQL Server
- Oracle
- PostgreSQL
- MySQL
- Snowflake
- And more via ODBC

### Cloud
Many cloud services use their own connector tools instead of Output Data:
- Amazon S3
- Azure storage
- Google Cloud Storage
- SharePoint

---

## Basic Configuration

### Writing to File

1. Drag Output Data tool and connect
2. Click dropdown in Configuration
3. Select file type and location
4. Configure options
5. Run workflow

### Configuration Options

#### For Delimited Files

| Option | Description |
|--------|-------------|
| **Delimiter** | Comma, Tab, Pipe, etc. |
| **Line Ending** | CRLF (Windows) or LF (Unix) |
| **Write BOM** | Include Byte Order Mark |
| **Quote Fields** | Always, When Needed, Never |
| **First Row Contains Field Names** | Include headers |
| **Code Page** | Encoding (UTF-8, etc.) |

#### For Excel Files

| Option | Description |
|--------|-------------|
| **Sheet Name** | Name of worksheet |
| **Preserve Formatting on Overwrite** | Keep existing cell formatting when overwriting a sheet or range |
| **Append to Existing Sheet** | Add rows vs replace |

#### Output Options

| Option | Description |
|--------|-------------|
| **Overwrite File (Remove)** | Delete the whole file and write a new one. **In Excel this removes every sheet in the workbook** |
| **Overwrite Sheet or Range** | Replace only that sheet or range (Excel) |
| **Append to Existing Sheet** | Add rows to a sheet that already exists (Excel) |
| **Create New Sheet / Create New Table** | Create it; does not overwrite an existing one |

Labels and choices depend on the file type and version. See [Microsoft Excel - Alteryx Driver](https://help.alteryx.com/20223/designer/microsoft-excel-alteryx-driver). A CSV output is replaced on each run; Output Data [does not append to an existing CSV](https://community.alteryx.com/discussion/1239216/append-rows-in-a-csv-file).

---

## Writing to Different Formats

### CSV File
```
Format: Comma Separated Value (*.csv)
Delimiter: Comma
First Row Contains Field Names: Yes
Code Page: UTF-8
```

### Excel Workbook
```
Format: Microsoft Excel (*.xlsx)
Sheet Name: DataExport
Output Options: Overwrite Sheet or Range
```

### Database Table
```
Connection: [Your Database]
Table: OutputTable
Output Options: Append or Overwrite
```

### Multiple Excel Sheets
Write one sheet per value in a field:
1. Build a field with the full path and sheet name, for example `C:\Output\Report.xlsx|||West`
2. Turn on **Take File/Table Name From Field**
3. Choose to change the entire file path, and select your field

---

## Advanced Options

### Conditional File Names
Typing a field name into the output path does not work. Build the full path with a Formula tool first:
```
"C:\Output\Report_" + DateTimeFormat(DateTimeToday(), "%Y%m%d") + ".csv"
```
Then turn on **Take File/Table Name From Field** in Output Data and select that field.

### Pre-Create SQL
Runs SQL before the output table is created or written:
```sql
DELETE FROM OutputTable WHERE Date = '2024-01-15';
-- or, to clear everything
TRUNCATE TABLE OutputTable;
```
**Warning:** This removes data before the new rows are written. If the write then fails, the old rows are already gone. Test on a non-production table, keep a backup, and consider loading a staging table first.

### Post-Create SQL
Runs SQL after the output is written:
```sql
UPDATE OutputTable SET ProcessedDate = GETDATE() WHERE ProcessedDate IS NULL;
-- or
EXEC UpdateSummaryTable;
```
Without the `WHERE` clause, the update would change every row in the table, including history.

### Output Field Map
For databases, map fields to columns:
- Rename fields for database
- Exclude fields from insert
- Handle special characters

---

## Database Output Options

### Append
Add records to existing table:
- Table must exist
- Field types must match
- Good for incremental loads
- Running the workflow twice adds the rows twice, so plan for reruns

### Overwrite Table (Drop)
Replace entire table:
- Drops and recreates table
- Loses indexes and permissions
- Simple but destructive

### Delete Data & Append
Clear and refill:
- Keeps table structure
- Preserves indexes
- Clears the rows, then inserts. On SQL Server it uses `TRUNCATE TABLE`, which needs ALTER or TRUNCATE permission

### Create New Table
Create a table that does not exist yet:
- Does not overwrite an existing table
- Good for initial deployment
- Define types carefully

### Update; Insert if New (Upsert)
Matches on the primary key, then updates or inserts:
```
Primary key in the database: CustomerID
Update existing, insert new
```
The target table needs a declared primary key, and support depends on the database and driver.

---

## Best Practices

### 1. Use Appropriate Format
- CSV for data exchange
- Excel for business users
- YXDB for Alteryx workflows
- Parquet for big data

### 2. Consider File Size
- Large Excel files slow to open
- Split into multiple files if needed
- Use Parquet for compression

### 3. Handle Existing Files
Decide explicitly:
- Overwrite for regular updates
- Append for logs
- Unique names for archives

### 4. Database Transactions
For critical data:
- Do not assume the whole load succeeds or fails together. Rows can be committed in batches, so a failed run may leave a partial load
- Implement error handling
- Verify row counts

### 5. Test with Subset
During development:
- Output to temp location
- Verify format is correct
- Check with actual consumers

---

## Common Patterns

### Append with Timestamp
Add records with load date:
```
1. Formula: LoadDate = DateTimeNow()
2. Output: Append to table
```

### Archive Old Data
Before overwriting:
```
1. Read existing data
2. Output to archive folder with date
3. Output new data (overwrite)
```
Use Block Until Done, or two separate workflows, so that step 3 cannot start before the archive is complete.

### Multiple Outputs
Same data to different destinations:
```
[Data]─┬─[Output: CSV]
       ├─[Output: Database]
       └─[Output: Excel]
```

### Dynamic File Names
Based on data content:
```
1. Formula: Build [FilePath] for each record from its own values
2. Output with "Take File/Table Name From Field" set to [FilePath]
3. Choose whether to keep the [FilePath] field in the output
```

---

## Troubleshooting

### "Access denied"
- Check write permissions
- Close file if open elsewhere
- Verify folder exists

### "File in use"
- Close file in Excel/other apps
- Check no other process using file
- Try different filename

### "Field type mismatch"
- Compare field types
- Use Select to match expected types
- Check for nulls in non-null columns

### "Connection timeout"
- Check network connectivity
- Increase timeout settings
- Verify database is available

### Large file takes too long
- Use YXDB for Alteryx-to-Alteryx
- Consider Parquet for compression
- Split into multiple files

---

## Examples

### Example 1: Daily Report
```
Path: C:\Reports\Sales_20240115.xlsx
Sheet: DailyData
Output Option: Overwrite Sheet or Range
```

### Example 2: Append to Log
```
Connection: LoggingDB
Table: ProcessLog
Output Option: Append Existing
```

### Example 3: Database Upsert
```
Connection: ProductionDB
Table: CustomerMaster
Mode: Update; Insert if New
Primary key: CustomerID
```

### Example 4: Archive Pattern
```
Archive Path: C:\Archive\Data_[YYYYMMDD].csv
Production Path: C:\Current\Data.csv
```

---

## Related Tools

- [Input Data](01-Input-Data.md) - Read data
- [Browse](03-Other-Input-Output-Tools.md#browse) - View without saving
- [Render](../Reporting/README.md#render) - Create formatted reports

---

[← Input Data](01-Input-Data.md) | [Next: Browse →](03-Other-Input-Output-Tools.md#browse)

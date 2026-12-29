# Performance Optimization

[Home](../../README.md) > [Advanced Topics](./README.md) > Performance

---

## Why Performance Matters

Slow workflows cost time and resources. Optimizing performance:
- Reduces processing time
- Lowers memory usage
- Improves reliability
- Enables larger data processing

---

## Quick Wins

### 1. Filter Early
Remove unneeded rows as soon as possible:
```
Good:
[Input]──[Filter]──[Heavy Processing]

Bad:
[Input]──[Heavy Processing]──[Filter]
```

### 2. Select Early
Remove unneeded columns:
```
Good:
[Input]──[Select: 5 columns]──[Process]

Bad:
[Input: 100 columns]──[Process]──[Select: 5 columns]
```

### 3. Avoid Unnecessary Sorts
Sorting is expensive. Only sort when:
- Required for specific operations
- Needed for output presentation

### 4. Use Browse Sparingly
Each Browse tool writes a temporary file, which uses disk space and time ([Browse Tool](https://help.alteryx.com/current/en/designer/tools/in-out-tools/browse-tool.html)):
- Disable during production runs (**Runtime** tab > **Disable All Browse Tools**)
- Remove from final workflows
- Use only for debugging

---

## Memory Management

### Understanding Memory Usage
Some tools, such as Sort, Join, and Summarize, need to hold a lot of data at once. When memory runs out, Designer writes to temporary files on disk, which is slower.

### Reduce Data Size
| Action | Impact |
|--------|--------|
| Remove columns | Reduces width |
| Filter rows | Reduces height |
| Use smaller data types | Reduces per-cell size |
| Use String only for short, fixed-length codes | Avoids oversized fields |

### Auto Field Tool
Reduces field sizes to fit the data:
```
[Input]──[Auto Field]──[Continue...]
```
It reads every record first, so test whether it saves time overall.

### String Size Optimization
```
Before: String(1000) × 1M rows = 1 GB
After:  String(50) × 1M rows = 50 MB
```

---

## Workflow Design for Performance

### Parallel Processing
The AMP Engine is multithreaded and can work on several parts of the data and workflow at once:
```
       ┌──[Process A]──┐
[Data]─┤               ├──[Join]──[Output]
       └──[Process B]──┘
```

### Avoid Bottlenecks
Some operations are expensive:
- Large sorts
- Complex regex on every row
- Spatial operations

### Container Disabling
Disable containers you don't need during development:
```
[Input]─┬──[Main Process]──[Output]
        └──[Container: Disabled (extra checks)]
```
Tools in a disabled container do not run, and tools after it get no data from it. A disabled container is not a bypass.

---

## Tool-Specific Optimization

### Join Tool
- Filter inputs before joining
- Use same data type on join keys
- Be aware of many-to-many joins

### Summarize Tool
- Pre-filter data
- Limit group-by fields
- Use appropriate aggregations

### Formula Tool
- Keep expressions simple
- Pre-calculate constants
- Avoid deeply nested IIF statements

### Sort Tool
- Only sort when necessary
- Limit sort keys
- Consider if truly needed

### Regex
- Simple patterns faster
- Consider string functions first

---

## In-Database Processing

### When to Use In-DB
- Data lives in database
- Large datasets
- Database has more resources

### In-DB Advantages
- Processing happens in database
- Only results transfer to Alteryx when you use Data Stream Out
- Leverages database indexes

### In-DB Tools
```
[Connect In-DB]──[Filter In-DB]──[Summarize In-DB]──[Data Stream Out]
```

### Push Processing Down
Write optimized SQL:
```sql
SELECT Region, SUM(Amount)
FROM Orders
WHERE OrderDate >= '2024-01-01'
GROUP BY Region
```

---

## Large File Handling

### File Formats
| Format | Speed | Size | Use Case |
|--------|-------|------|----------|
| YXDB | Fast | Small | Alteryx-to-Alteryx |
| Parquet | Fast | Small | Big data |
| CSV | Slow | Large | Exchange |
| Excel | Slowest | Large | End users |

### Use YXDB for Intermediate Files
```
[Heavy Process]──[Output: temp.yxdb]

[Input: temp.yxdb]──[Continue...]
```

### Chunking Large Files
Process in batches:
1. Read portion of file
2. Process
3. Append to output
4. Repeat

---

## Monitoring Performance

### Performance Profiling
Enable profiling to see time per tool:
1. Click an empty area of the canvas
2. In the Configuration window, open the **Runtime** tab
3. Select **Enable Performance Profiling**
4. Run the workflow and read the times in the Results window

Profiling itself can slow the run, so turn it off afterward. See [Workflow Configuration](https://help.alteryx.com/designer/current/en/workflows/workflow-configuration.html).

### Results Window Timing
With profiling on, the Results window lists the time taken by each tool. With the AMP Engine, tools overlap, so read these as a guide to where time goes. See [Performance Profiling with AMP Engine](https://help.alteryx.com/current/en/designer/workflows/alteryx-amp-engine/performance-profiling-with-amp-engine.html).

### Identify Bottlenecks
Look for:
- Tools taking longest time
- Tools processing most records
- Memory warnings

---

## Runtime Settings

### Workflow Settings
Click an empty area of the canvas, then open the **Runtime** tab:

| Setting | Purpose |
|---------|---------|
| Memory Limit | Memory the engine may use. Alteryx advises leaving the default in most cases |
| Temporary Files | Location for temp data |
| Use AMP Engine | Switch the multithreaded engine on or off |
| Disable All Browse Tools | Skip Browse tools |

### Temp File Location
Use SSD for temp files:
```
Options > User Settings > Edit User Settings > Defaults
Set Temporary Directory to SSD path
```

### AMP Engine
AMP is Alteryx's multithreaded engine. It has been the default for new workflows since release 2022.1, and older workflows may still use the original engine. See [AMP Engine](https://help.alteryx.com/current/en/designer/workflows/alteryx-amp-engine.html).

- **Test before you switch an existing workflow.** Compare record counts and totals from both engines
- **Do not rely on row order.** Records can come out in a different order. Add a Sort before Multi-Row Formula, Running Total, Record ID, Sample, Unique, or First/Last in Summarize
- **Check the Memory settings.** AMP uses memory differently; see [AMP Memory Use](https://help.alteryx.com/current/en/designer/workflows/alteryx-amp-engine/amp-memory-use.html)

---

## Common Performance Issues

### "Out of Memory"
Causes:
- Data too large for RAM
- Other programs using memory
- A many-to-many join creating far more rows than expected

Solutions:
- Filter earlier
- Use In-DB processing
- Process in chunks
- Add RAM, or free disk space in the temp location

### Slow Joins
Causes:
- Large datasets
- Many-to-many relationship
- Long text keys

Solutions:
- Filter before joining
- Verify join keys are correct
- Check for duplicate keys

### Slow Sorts
Causes:
- Sorting large datasets
- Multiple sort keys
- Sorting on strings

Solutions:
- Reduce data first
- Minimize sort keys
- Sort once, not multiple times

---

## Performance Checklist

### Before Building
- [ ] Understand data volumes
- [ ] Identify required columns
- [ ] Plan filtering strategy

### During Development
- [ ] Filter early
- [ ] Select only needed columns
- [ ] Use appropriate data types
- [ ] Minimize Browse tools

### Before Production
- [ ] Remove debug tools
- [ ] Disable unused containers
- [ ] Test with full dataset
- [ ] Profile performance

### For Large Data
- [ ] Consider In-DB processing
- [ ] Use YXDB format
- [ ] Check memory settings
- [ ] Implement chunking if needed

---

## Performance Tips Summary

*Typical impact, based on general experience, not measured. Profile your own workflow.*

| Tip | Impact |
|-----|--------|
| Filter early | High |
| Remove columns early | High |
| Use Auto Field | Varies |
| Minimize sorts | Medium |
| Use YXDB format | Medium |
| In-DB for large data | High |
| Remove Browse tools | Medium |
| Simplify formulas | Low-Medium |

---

[← API Integration](02-API-Integration.md) | [Next: Python & R →](04-Python-R-Integration.md)

# Performance Issues

[Home](../../README.md) > [Troubleshooting](./README.md) > Performance Issues

---

What to do when a workflow is slow, stuck, or out of memory. For design advice, see [Performance Optimization](../04-Advanced-Topics/03-Performance.md). *Written December 2026.*

---

## Find the Slow Part First

1. Click an empty area of the canvas, open the **Runtime** tab, and turn on **Enable Performance Profiling**
2. Run the workflow, and find the tools with the largest times in the Results window
3. Look at the **record counts** on the connections. A tool that puts out far more records than it takes in is often the real cause
4. Change one thing at a time, and write down the run time before and after

Turn profiling off when you finish.

---

## By Symptom

### It used to be fast
| Check | How |
|-------|-----|
| Is there more data? | Compare record counts with an older log |
| Is a join multiplying rows? | See below |
| Has the network or database changed? | Run only the input with a Browse |
| Is the disk full? | Check free space on the temp folder's drive |
| Was Designer or a driver upgraded? | Compare dates with IT |

### A join makes far too many rows
Records out of J = for each key, left count × right count, added up. If one blank or default key appears 10,000 times on the left and 2,000 times on the right, that key alone makes 20,000,000 rows.

1. Summarize each side by the key with a Count, and sort descending
2. Filter out blank and null keys, and handle them separately
3. Remove real duplicates, or summarize one side to a row per key

### Reading is slow
- Copy network files to a local drive for the run, if your policy allows
- Convert large Excel or CSV files to `.yxdb` once, and read that
- For databases, filter and pick columns in the query ([Database Operations](../05-Use-Cases/05-Database-Operations.md))

### Writing is slow
- Excel is slow for large data. Send the summary to Excel and the detail to `.yxdb`, `.csv`, or a database
- Use the bulk loader for your database if there is one
- For updates, load a stage table and do one update in SQL

### It seems stuck
1. Look at the counts on the connections. If they are moving, it is working
2. Check whether it is waiting: a download with a timeout of 0 waits forever, and a locked database table also looks frozen
3. For an iterative macro, check that the stopping condition can be met
4. Stop with **Ctrl+R**. If it stopped during a database write, **check for a partial load before you run it again**

### Out of memory or disk
- Drop columns early, especially long text. A spatial object or a long note on each record adds up fast
- Move the temp folder to a drive with more space: **Options > User Settings > Edit User Settings**
- Close other programs, and do not run several large workflows at once
- Alteryx lists 8 GB of RAM as the minimum and 16 GB for high performance ([System Requirements](https://help.alteryx.com/designer/current/en/system-requirements.html), checked December 2026)

---

## Things That Speed Up Building

| Method | Note |
|--------|------|
| Record limit in Input Data | **Remove it before the real run.** Totals from a limited run are wrong |
| **Cache and Run Workflow** | Uses saved results for everything before that tool. The cache is cleared when you close the workflow. It does not notice new source data |
| Disabled containers | Skip parts you are not working on |

Not every tool can be cached. In-Database and Python tools cannot, for example ([Build Workflows](https://help.alteryx.com/designer/current/en/workflows/build-workflows.html)).

---

## After You Make It Faster

Compare record counts and totals with the old version. A fast wrong answer is worse than a slow right one. If you switched a workflow to the AMP Engine, check the results of Unique, Sample, and Running Total in particular, because row order can differ.

---

[← Common Errors](01-Common-Errors.md) | [Next: Connection Problems →](03-Connection-Problems.md)

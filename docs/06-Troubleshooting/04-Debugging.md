# Debugging Techniques

[Home](../../README.md) > [Troubleshooting](./README.md) > Debugging

---

For when the workflow runs without errors but the answer is wrong. *Written December 2026. Numbers come from the [sample data](../../examples/sample-data/), and the workflow has not been run in Designer.*

---

## Follow the Count and the Total

Write down two numbers after each tool: records, and the sum of one amount. The first place where they change without a reason is where the problem is.

### Example: the report shows 2,209.51 and finance says 1,969.59

| After | Records | Amount | As expected? |
|-------|---------|--------|--------------|
| Input orders | 15 | 2,149.57 | Yes |
| Filter: not Cancelled | 13 | 1,969.59 | Yes, 2 removed |
| Join to products (J) | **16** | **2,209.51** | **No.** A lookup should not add records |
| Summarize | 2 | 2,209.51 | Carries the error |

The join added 3 records and 239.92.

1. **Which records?** Summarize J by OrderID with a Count, and filter for more than 1: orders 5001, 5009, and 5014
2. **What do they share?** All are product P001. Their amounts, 59.98 + 119.96 + 59.98, add up to exactly 239.92
3. **Why?** products.csv has P001 twice
4. **Fix the cause.** Correct the product list. A Unique after the join would make the total look right, but it could also remove real records later
5. **Stop it from coming back.** Add a [Test](../03-Tools-Reference/Developer/README.md#test) that the product list has no duplicate IDs

(To try this yourself, add a second P001 line to a copy of products.csv.)

---

## Isolate the Problem

| Method | How |
|--------|-----|
| One record | Pick a wrong record and filter for its ID right after the input. Follow it through every tool |
| Known answer | Replace the input with a [Text Input](../03-Tools-Reference/Input-Output/03-Other-Input-Output-Tools.md#text-input) of 3 to 5 records that you can work out by hand |
| Halves | Check the middle of the workflow. If it is right there, the problem is after it. Repeat |
| Formula in pieces | Give each part of a long formula its own field |
| Last good version | **Options > Advanced Options > Compare Workflows** |

Turn off or disconnect Output tools while you test, so you do not overwrite good files.

---

## Wrong Answers with No Error

| What you see | Likely cause | Check |
|--------------|--------------|-------|
| Total too high | Duplicate keys in a join; a file read twice; a Total row in the data | Count by key; look at the source |
| Total too low | Unmatched records in L or R; text that became 0; skipped files | Totals of L and R; the original text field |
| Records vanish at a Filter | Nulls go to F | Look at F |
| Nothing matches in a Join | Case, spaces, or different types | `Length([Key])` on both sides |
| Values off by a cent | Rounding each line, or rounding only the total | Decide on one, and write it down |
| `[A] = [B]` is false but they look equal | Double values | Use FixedDecimal, or `Abs([A] - [B]) < 0.005` |
| Different result on each run | Row order with AMP, or ties in a sort | Add a unique field to the sort |
| Wrong month | Day and month swapped, or a time zone shift | Find a day above 12 |
| `Round` gives odd results | The second argument is a multiple | `Round(x, 0.01)`, not `Round(x, 2)` |

---

## Compare Two Versions of a Result

```
[Old result]──L─┐         ┌─L── only in old
                ├─[Join]──┼─J──[Filter: any amount differs]──T── changed
[New result]──R─┘  on key └─R── only in new
```
Each list should be empty or explained. The key must be unique on both sides, or the join itself adds records.

---

## Read the Messages

- Read the **first** error. Later ones are often caused by it
- **Do not ignore warnings.** Skipped files, cut-off text, and failed conversions are often only warnings. The conversion message has a limit on how many it lists, so the real number can be higher
- Clicking a message selects the tool it came from

### Turn on log files
Designer writes no engine log by default. Set a folder in **Options > User Settings > Edit User Settings** (**Override System Settings**, then **Logging Directory**). Each run then writes an `Alteryx_Log_#.log` file with about the same content as the Results window ([Output Log File](https://help.alteryx.com/current/en/designer/get-started/user-settings/output-log-file.html)). Logs can include file paths and SQL, so treat them as internal.

---

## Before You Say It Is Fixed

1. You can explain **why** it was wrong, not just that it is right now
2. The totals agree with an independent source
3. You know which earlier reports had the same error, and have told the people who used them
4. A check will catch it if it happens again

---

[← Connection Problems](03-Connection-Problems.md) | [Next: Resources →](../07-Resources/)

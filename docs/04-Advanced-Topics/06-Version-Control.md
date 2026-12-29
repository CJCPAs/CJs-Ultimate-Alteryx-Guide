# Version Control for Workflows

[Home](../../README.md) > [Advanced Topics](./README.md) > Version Control

---

How to know what changed, who changed it, and how to go back. *Written December 2026. Option labels vary by version, and the steps have not been run in Designer.*

---

## Choose a Level

| Level | Good for | Weak point |
|-------|----------|------------|
| Dated copies and a change log | One person | Easy to use the wrong copy |
| Alteryx Server version history | Teams that publish to Server | Covers only what is saved to Server |
| Git | Teams, code reviews, macros shared by several workflows | Learning curve; hard-to-read differences |

Server and Git work well together: Git for development, Server for what is live.

---

## Compare Two Versions

Designer has a visual comparison: **Options > Advanced Options > Compare Workflows**. It marks tools that are changed or missing and connections that differ ([Compare Workflows](https://help.alteryx.com/current/en/designer/workflows/compare-workflows.html)).

Use it before you publish any change. Every difference should be one you meant to make.

---

## Using Git

### What a workflow file is
`.yxmd` (workflow), `.yxmc` (macro), and `.yxwz` (app) files are XML text, so Git can store them and show differences. Moving a tool changes the XML too, so many "changes" are only layout. Use Compare Workflows to see the real ones.

**Do not merge workflow files automatically.** Two people's edits can combine into a file that does not open, or that opens and calculates the wrong thing. Agree that only one person edits a workflow at a time. Smaller workflows and macros make this easier.

### Check for secrets first
A workflow file can hold passwords, server names, Text Input data, and query text. **Once pushed, assume it is public to everyone with access to the repository, forever.** Deleting it later does not remove it from the history.

Search before the first commit, and before each push:
```bash
grep -rniE "password|pwd|token|secret|api[_-]?key|authorization" \
  --include="*.yxmd" --include="*.yxmc" --include="*.yxwz" .
```
In PowerShell:
```powershell
Get-ChildItem -Recurse -Include *.yxmd,*.yxmc,*.yxwz |
  Select-String -Pattern "password|pwd|token|secret|api[_-]?key|authorization"
```
No result does not prove the file is clean. Open it in a text editor and look at the connection strings and Text Input tools. If a secret was pushed, change it at the source right away.

### A `.gitignore` to start with
```
# Data and results
*.yxdb
*.csv
*.xlsx
*.hyper

# Backups and packages (a .yxzp can contain data files)
*.bak
*.yxzp
```
If you want to keep a small made-up test file, add an exception such as `!tests/sample_orders.csv`.

### Folder layout
```
sales-report/
  README.md            what it does, sources, how to run
  CHANGELOG.md         what changed and why
  workflows/SalesReport.yxmd
  macros/CleanAmounts.yxmc
  tests/sample_orders.csv
```
Use relative paths for macros and test files (**Options > Advanced Options > Workflow Dependencies**), so the project works on another computer.

### Everyday steps
```bash
git switch -c fix-cancelled-orders
# edit, run, compare with the old version
git add workflows/SalesReport.yxmd CHANGELOG.md
git commit -m "Exclude cancelled orders from revenue"
git push -u origin fix-cancelled-orders
# open a pull request; someone else reviews; merge
git switch main && git pull
git tag -a v1.3 -m "Used for the January 2027 close"
git push origin v1.3
```
Tag the version used for each important report, so you can rebuild it exactly.

---

## Test a Change by Its Numbers

Run the old and new versions on the same input and compare. Example, using the sample orders:

| Measure | v1.2 | v1.3 | Difference | Explained by |
|---------|------|------|------------|--------------|
| Orders | 15 | 13 | -2 | Orders 5004 and 5013, cancelled |
| Amount | 2,149.57 | 1,969.59 | -179.98 | 29.99 + 149.99 |

If a difference has no explanation, do not publish.

To compare every record, join the two outputs on the key. L and R should hold only the records you expected to change. In J, filter for rows where any amount differs.

---

## Change Log

```
## v1.3 - 2027-01-05
- Changed: cancelled orders are left out of revenue
- Why: agreed with the controller on 2027-01-04
- Effect: sample total 2,149.57 -> 1,969.59
- Tested by: (name)   Approved by: (name)
```
For workflows behind financial statements or tax returns, the "why" and "approved by" lines matter as much as the file. Ask your auditor or compliance team how long to keep them.

---

[← Server & Scheduling](05-Server-Scheduling.md) | [Next: Use Cases →](../05-Use-Cases/)

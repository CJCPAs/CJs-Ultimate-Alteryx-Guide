# Reporting Tools

[Home](../../../README.md) > [Tools Reference](../README.md) > Reporting

---

Tools that build a formatted document instead of a data file. *Written December 2026. Option labels vary by version, and the examples have not been run in Designer.*

## How They Fit Together

Reporting tools create *snippets* (a table, a chart, some text). You arrange the snippets, then the **Render** tool writes the file:

```
[Data]─┬─[Table]──────────────┐
       ├─[Interactive Chart]──┼─[Join or Union]──[Layout]──[Render]──→ PDF, Word, Excel, HTML
       └─[Report Text]────────┘
```

Nothing is saved until Render runs. Output Data cannot write a report snippet as a PDF.

## Tools

| Tool | Purpose |
|------|---------|
| Table | Formatted table, with column formats, totals, and rules for highlighting |
| Interactive Chart | Bar, line, scatter, and pie charts |
| Report Text | Titles and paragraphs, which can include field values |
| Report Header / Report Footer | Header and footer for the whole report |
| Image | Adds a logo or picture |
| Layout | Arranges snippets side by side, stacked, or with section breaks |
| Visual Layout | Newer tool that arranges several inputs with a preview |
| Render | Writes the file |
| Email | Sends email, with attachments if needed |
| Insight | **Deprecated.** Do not start new work with it ([Insight Tool](https://help.alteryx.com/current/en/designer/tools/reporting/insight-tool.html)) |

## Do You Need Them?

| Need | Use |
|------|-----|
| Data for someone to work with in Excel | [Output Data](../Input-Output/02-Output-Data.md) |
| A PDF or formatted document, the same each month | Reporting tools |
| Interactive dashboards | A BI tool, fed by Output Data |

## Render

- **One file per group:** set Output Mode to a specific output file, turn on **Group Data Into Separate Reports**, and choose the field. You can add the group value to the file name ([Render Tool](https://help.alteryx.com/20232/en/designer/tools/reporting/render-tool.html))
- **One Excel workbook with a sheet per group:** in Layout, use *Each Group of Records* with *Vertical with Section Breaks*, and set the section name. Each section becomes a sheet ([Layout Tool](https://help.alteryx.com/current/en/designer/tools/reporting/layout-tool.html))
- **Large tables:** the help page gives a PDF limit of 8,191 pages and suggests at most 500 records per PDF. Put detail in Excel instead

## Email

The older help pages say the tool sends **one email for every record it receives** ([Email Tool, 2024.1](https://help.alteryx.com/20241/en/designer/tools/reporting/email-tool.html)). 500 records means 500 emails.

Before you turn it on:
1. Reduce the data to one record per recipient, and check the count
2. Send everything to your own address first
3. Have someone else confirm that each recipient gets only their own data. A wrong join here is a data breach, not a formatting problem
4. Do not put confidential data in ordinary email. Send a link to a controlled folder
5. Set up the mail server connection with IT. Recent versions support Microsoft sign-in (OAuth) through Data Connection Manager ([Email Tool](https://help.alteryx.com/designer/current/en/tools/reporting/email-tool.html))

The attachment limit is 25 MB per file on the current help page. Your mail server may allow less.

## Checks Before You Send

- The total on the report equals the total in the data that went in
- The period, currency, and run date appear on the page
- Exclusions are stated, such as "excludes 2 cancelled orders, $179.98"
- An empty group shows as "no activity" instead of silently disappearing

A full worked example is in [Report Automation](../../05-Use-Cases/03-Report-Automation.md).

---

[← Transform Tools](../Transform/README.md) | [Tools Reference](../README.md) | [Next: Developer Tools →](../Developer/README.md)

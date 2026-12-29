# Alteryx Server and Scheduling

[Home](../../README.md) > [Advanced Topics](./README.md) > Server & Scheduling

---

*Written December 2026. Options depend on your license and version. Nothing here has been tested on a Server.*

---

## Where a Schedule Can Run

| Option | Runs on | Notes |
|--------|---------|-------|
| **Alteryx Server** | A server your organization runs | An administrator must allow scheduling for you |
| **Designer with Desktop Automation (Scheduler)** | Your own computer | Separate license. The computer must be on |
| **Alteryx One** | Alteryx's cloud | Runs workflow **packages** (`.yxzp`). Your data must be reachable from the cloud |

Sources: [Manage Schedules](https://help.alteryx.com/designer/current/en/workflows/manage-schedules.html), [Workspace Execution](https://help.alteryx.com/aac/en/workspace-execution/view-and-execute-with-workspace-execution.html), [Alteryx One release notes](https://help.alteryx.com/release-notes/en/alteryx-one-release-notes.html) (October 16, 2026, for package scheduling). Alteryx advises against desktop scheduling if you have Server.

---

## Get the Workflow Ready

Most failures on Server happen because the workflow worked only on its author's computer.

- [ ] **No drive letters.** `S:\Finance\` is your mapping. Use the full network path, `\\server\share\Finance\`
- [ ] **The run account has access.** Server runs under a service account or a saved credential, not as you
- [ ] **Drivers and packages are installed** on every worker: ODBC drivers, Python packages, custom macros
- [ ] **Same version or newer.** A workflow saved in a newer Designer may not open on an older Server
- [ ] **Credentials** come from Data Connection Manager or a shared connection, not from the file
- [ ] **Assets are packaged.** Include macros and lookup files when you save to Server
- [ ] **Dates are calculated**, not typed, and can be overridden for a rerun
- [ ] **A rerun does not create duplicates.** See [ETL Pipeline Design](../05-Use-Cases/02-ETL-Pipelines.md)
- [ ] **Cancel Running Workflow on Error** is considered. With the AMP Engine this setting works only from version 2024.2 ([release notes](https://help.alteryx.com/release-notes/en/designer-release-notes/designer-2024-2-release-notes.html))
- [ ] **Browse tools** are off

### A period that calculates itself
First and last day of the prior month:
```
[StartDate] = DateTimeAdd(DateTimeTrim(DateTimeToday(), "month"), -1, "months")
[EndDate]   = DateTimeAdd(DateTimeTrim(DateTimeToday(), "month"), -1, "days")
[NextMonthStart] = DateTimeTrim(DateTimeToday(), "month")
```
Run on 2027-01-05, this gives 2026-12-01, 2026-12-31, and 2027-01-01. Rerun it in February and you get January, so for reruns add a parameter that replaces the calculated dates.

For records with a time, filter with `[Date] >= [StartDate] AND [Date] < [NextMonthStart]`. A test of `<= 2026-12-31` drops most of December 31.

---

## Time Zones

- The Server help says schedules run in the time zone where the server is located ([Schedule Workflows](https://help.alteryx.com/20232/en/designer/workflows/schedule-workflows.html)). The Server API uses UTC unless you say otherwise. Recent versions *show* times in each user's own zone. **Test one schedule and see when it runs**
- **Avoid 1:00 to 3:00 AM.** The same page warns that jobs at 1:30 or 2:30 may run more than once, or late, when the clocks change
- Schedule after the source is really ready, with some margin. Better, check for a "load complete" marker before starting
- `DateTimeToday()` follows the machine that runs the workflow. A job at 11 PM Pacific on a UTC server already has tomorrow's date

---

## Versions and Permissions on Server

- Server keeps a version history. **Schedules use the published version**, while Run and Download for your own workflows use the latest one ([Workflow Version History](https://help.alteryx.com/current/en/server/use-alteryx-server-ui/workflows--server-user-interface/workflow-version-history.html)). After a fix, publish it, or the schedule keeps running the old one
- **Run modes:** *Unrestricted* allows every tool. *Semi-safe* and *Safe* limit file access, and Safe also blocks some tools and events ([Workflow Options](https://help.alteryx.com/current/en/server/use-alteryx-server-ui/workflows--server-user-interface/workflow-options-in-server-ui.html)). Run Command and code tools may need an exemption
- Share through collections. Give people access to what they need, and review the list when they change jobs
- **Separate duties for financial processes.** The person who changes a workflow should not be the only one who approves and publishes it

---

## Knowing When It Fails

1. **Send failures to a team address**, not one person. Use an event set to *After Run With Errors*, or Server notifications
2. **Alert on silence.** If the server is down, nothing is sent. Have a second check, outside the workflow, that looks for today's output
3. **Success does not mean correct.** A run on an empty input can finish green. Test for a minimum record count and for control totals
4. **Log each run:** start, end, period, records in, records out, total in, total out

### Example run log (totals from the sample orders)
| Run | Period | Rows in | Rows out | Rejected | Amount in | Amount out | Status |
|-----|--------|---------|----------|----------|-----------|------------|--------|
| 2027-01-05 06:10 | 2026-12 | 15 | 13 | 2 | 2,149.57 | 1,969.59 | OK: 179.98 rejected |

Rows out + rejected = rows in, and 1,969.59 + 179.98 = 2,149.57. If either one fails, stop and investigate.

---

## Handover Sheet

Keep one page for each scheduled workflow, stored where others can find it:
- What it produces, for whom, and by when
- Sources, outputs, and the account it runs under (never the password)
- Schedule and time zone
- How to rerun a past period
- What to check after a failure, and who to call
- Backup person, who has done a rerun at least once

---

[← Python & R](04-Python-R-Integration.md) | [Next: Version Control →](06-Version-Control.md)

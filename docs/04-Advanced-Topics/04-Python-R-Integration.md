# Python and R Integration

[Home](../../README.md) > [Advanced Topics](./README.md) > Python & R

---

*Written December 2026. The Python code was tested outside Designer with a stand-in for the `ayx` package. It has not been run inside Designer, and the R code has not been run at all.*

---

## Do You Need Code?

Use standard tools when they can do the job. Others can read and check them. Code makes sense for:
- A library that has no matching tool, such as a statistical test
- Logic that would take dozens of tools
- A file format Designer does not read

Every code tool adds a dependency: a Python or R version, packages, and someone who can maintain it.

**Availability:** the current help page limits the Python tool to Alteryx One Professional and Enterprise editions from version 2025.1 ([Python Tool](https://help.alteryx.com/current/Python.htm)). The R tool comes with the separate Predictive Tools download, which must match your Designer version and install type ([Predictive Tools](https://help.alteryx.com/designer/20261/en/get-started/activate-designer/download-and-use-predictive-tools.html)). Alteryx does not support customer code.

---

## Python Tool

A Jupyter notebook inside a tool. **Run the workflow once after connecting an input**, so the notebook has data to read.

| Call | Does |
|------|------|
| `Alteryx.read("#1")` | Reads input 1 as a pandas DataFrame |
| `Alteryx.write(df, 1)` | Sends a DataFrame to output 1. Outputs are 1 to 5 |
| `Alteryx.getIncomingConnectionNames()` | Lists input names |
| `Package.installPackages("name")` | Installs a package from PyPI |

See [Alteryx Python Functions](https://help.alteryx.com/current/en/designer/tools/developer/python-tool/alteryx-python-functions.html).

### Example: flag possible duplicate payments
Input fields: `VendorID`, `Amount`, `PayDate`, `PaymentID`. The rule: same vendor, same amount, within 7 days of the payment before it.

```python
from ayx import Alteryx
import pandas as pd

df = Alteryx.read("#1")

df["PayDate"] = pd.to_datetime(df["PayDate"], errors="coerce")
df["Cents"] = (pd.to_numeric(df["Amount"], errors="coerce") * 100).round()

# Rows with no vendor, or a date or amount that could not be read, are reported, not dropped
bad = df[df[["VendorID", "PayDate", "Cents"]].isna().any(axis=1)].copy()
good = df.drop(bad.index).sort_values(["VendorID", "Cents", "PayDate", "PaymentID"])

grp = good.groupby(["VendorID", "Cents"])
good["PriorPaymentID"] = grp["PaymentID"].shift()
good["DaysSincePrior"] = grp["PayDate"].diff().dt.days
flagged = good[good["DaysSincePrior"].le(7)].copy()

for frame in (flagged, bad):
    frame["PayDate"] = frame["PayDate"].dt.strftime("%Y-%m-%d")

Alteryx.write(flagged.drop(columns="Cents"), 1)
Alteryx.write(bad.drop(columns="Cents"), 2)
```

| PaymentID | VendorID | Amount | PayDate | Flagged? |
|-----------|----------|--------|---------|----------|
| 1 | V10 | 500.00 | 2026-03-02 | No, first one |
| 2 | V10 | 500.00 | 2026-03-06 | **Yes**, 4 days after payment 1 |
| 3 | V10 | 500.00 | 2026-04-06 | No, 31 days after payment 2 |
| 4 | V20 | 500.00 | 2026-03-06 | No, different vendor |
| 5 | V20 | 75.00 | (blank) | Goes to output 2 |

A flag is a reason to look, not proof of a duplicate. Rent and subscriptions repeat for good reasons. This example does not catch the same invoice paid under two vendor numbers.

*You could build this with Sort and Multi-Row Formula. It is here because it is easy to check.*

### Things that go wrong
| Problem | Fix |
|---------|-----|
| "No data" or a connection error in the notebook | Run the workflow first |
| Install fails | On an admin install, open Designer as administrator. IT may block PyPI |
| Text IDs lose leading zeros | Set them as strings before the tool, and check after it |
| Fields have unexpected types afterward | Add a Select tool after the Python tool |
| It worked before the upgrade | Version 2026.1 moved to Python 3.13. Retest, and reinstall packages ([FAQ](https://knowledge.alteryx.com/index/s/article/Python-313-Upgrade-FAQ)) |
| It works on your computer but not on Server | Server has its own shared Python environment, which **is reset by a Server upgrade** ([Server upgrades](https://help.alteryx.com/current/en/server/install/install-or-upgrade-server/python-tool-environment-in-server-upgrades.html)) |

---

## R Tool

| Call | Does |
|------|------|
| `read.Alteryx("#1", mode="data.frame")` | Reads input 1 |
| `write.Alteryx(df, 1)` | Writes to output 1. Outputs are 1 to 5 |
| `AlteryxMessage(...)` | Writes to the Results window |

```r
df <- read.Alteryx("#1", mode = "data.frame")
fit <- lm(Amount ~ Quantity, data = df)
out <- data.frame(term = names(coef(fit)), estimate = as.numeric(coef(fit)))
write.Alteryx(out, 1)
```
Turn results into a data frame before writing them ([R Tool](https://help.alteryx.com/20232/en/designer/tools/developer/r-tool.html)).

---

## Good Practice

- **Keep passwords and keys out of the code.** It is saved in the workflow file
- Write down package names and versions next to the tool, and install the same versions on Server
- Compare record counts and totals before and after the tool
- Never use an empty `except:` that hides an error. Let the workflow fail where people can see it
- Set a random seed if the result depends on random numbers
- Install only packages you know. A misspelled name on PyPI can be malware
- Keep the real logic in a `.py` file under [version control](06-Version-Control.md), where it can be tested

---

[← Performance](03-Performance.md) | [Next: Server & Scheduling →](05-Server-Scheduling.md)

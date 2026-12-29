# Practice Exercises with Answers

[Home](../../README.md) > [Sample Data](./README.md) > Exercises

---

Eight exercises using the files in this folder. Do each one in Designer, then check your numbers here. *Written December 2026. The answers were computed with a Python script, not in Designer.*

**Rules for all of them**
- CSV columns arrive as text. Set types with a Select tool first, with money as FixedDecimal 19.2
- `Amount` = Quantity × UnitPrice, **before discount**
- "Counted orders" means every order except `Cancelled`

---

### 1. Load and total
How many orders are there, and what is the total Amount, with and without cancelled orders?

<details><summary>Answer</summary>

| | Orders | Amount |
|---|--------|--------|
| All | 15 | 2,149.57 |
| Counted | 13 | 1,969.59 |
| Cancelled (5004, 5013) | 2 | 179.98 |

Tools: Input Data, Select, Formula, Filter, Summarize. If the filter returns no records, check for typing errors in the status.
</details>

### 2. Total by customer
Join orders to customers. Who are the top three customers by counted orders?

<details><summary>Answer</summary>

| CustomerID | Name | Orders | Amount |
|------------|------|--------|--------|
| 1002 | Jane Doe | 2 | 349.94 |
| 1005 | Michael Brown | 2 | 349.85 |
| 1009 | James Moore | 1 | 299.99 |

Sarah Davis (1006) is fourth, one cent behind at 299.98. All eight customers together total 1,969.59.
</details>

### 3. Find who is missing
Which customers have no counted orders? Which products were never ordered?

<details><summary>Answer</summary>

Customers **1003** (Robert Johnson) and **1010** (Jennifer Taylor). Their only orders were cancelled. Products **P006 to P010**.

These come from the L or R output of a Join, not J. If you join before removing cancelled orders, every customer matches and you find none.
</details>

### 4. Sales and margin by category
Join to products. What are the amount, cost, and gross margin by category for counted orders, using `Cost` × Quantity?

<details><summary>Answer</summary>

| Category | Orders | Amount | Cost | Margin | Margin % |
|----------|--------|--------|------|--------|----------|
| Electronics | 10 | 1,789.77 | 845.00 | 944.77 | 52.8% |
| Office | 3 | 179.82 | 76.50 | 103.32 | 57.5% |
| **Total** | **13** | **1,969.59** | **921.50** | **1,048.09** | **53.2%** |

The total percentage is 1,048.09 ÷ 1,969.59. Averaging 52.8% and 57.5% gives 55.1%, which is wrong. This margin ignores discounts, so the real one is lower.
</details>

### 5. Pivot by month
Use Cross Tab to show category by month. Do the columns add up?

<details><summary>Answer</summary>

| Category | 2024-01 | 2024-02 |
|----------|---------|---------|
| Electronics | 359.94 | 1,429.83 |
| Office | 149.85 | 29.97 |
| **Total** | **509.79** | **1,459.80** |

509.79 + 1,459.80 = 1,969.59. Your column names may have underscores in place of hyphens.
</details>

### 6. What does the discount mean?
The file does not say. Total the counted orders after discount three ways: percent, dollars per order, and dollars per unit.

<details><summary>Answer</summary>

| Reading of `Discount` | Total after discount |
|-----------------------|----------------------|
| Percent (each order rounded to the cent) | 1,747.11 |
| Dollars off the order | 1,879.59 |
| Dollars off each unit | 1,739.59 |

The spread is 140.00, about 7% of sales. The per-unit reading is also impossible for order 5006: 10.00 off a 9.99 item. **The lesson is to ask the data owner before you report anything.**
</details>

### 7. Clean the messy file
In messy_data.csv, what is the total of the valid amounts? How many records have an unusable date, using the formula in [Data Cleaning, Problem 3](../../docs/05-Use-Cases/01-Data-Cleaning.md#problem-3-inconsistent-dates)?

<details><summary>Answer</summary>

**Amount:** 8 valid records, total **1,277.25**. ID 3 is blank and ID 7 is the text `NULL`. Leave both as nulls and report "2 of 10 missing". The average is 159.66 over 8 records. Treating the missing ones as 0 would give 127.73.

**Dates:** the formula reads 4 (IDs 1, 2, 6, 10). ID 9 is blank. **Five are not blank but are not read:**

| ID | Value | Format to add |
|----|-------|---------------|
| 3 | `Jan 17 2024` | `%b %d %Y` |
| 4 | `01-18-2024` | `%m-%d-%Y` |
| 5 | `2024/01/19` | `%Y/%m/%d` |
| 7 | `01/21/24` | `%m/%d/%y` |
| 8 | `January 22 2024` | `%B %d %Y` |

**Email:** 8 of 10 have a valid form. ID 4 has no domain ending, and ID 7 is blank.
</details>

### 8. Break it, then find it
Copy products.csv, add a second line for P001, and repeat exercise 4. What happens to the total, and which check would have caught it?

<details><summary>Answer</summary>

The total becomes **2,209.51**, up 239.92, and the count becomes 16. Orders 5001, 5009, and 5014 are each counted twice. Comparing the total before and after the join catches it, and so does a Test that ProductID is unique. [Debugging](../../docs/06-Troubleshooting/04-Debugging.md) works through this case.
</details>

---

[← Sample Data](./README.md) | [Start with your first workflow](../../docs/01-Getting-Started/04-First-Workflow.md)

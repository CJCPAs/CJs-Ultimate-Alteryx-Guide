# Append Fields, Find Replace, Join Multiple, and Make Group

[Home](../../../README.md) > [Tools Reference](../README.md) > [Join](./README.md) > Other Join Tools

---

*Written December 2026. Option labels vary by version, and the examples have not been run in Designer.*

---

## Append Fields

Attaches every Source (S) record to every Target (T) record. There is no key.

**Records out = Target records × Source records.** 16 target records and 5 source records give 80.

### Good use: attach one total to every row
Percent of total, using non-cancelled orders in the [sample data](../../../examples/sample-data/):
```
[Orders by Category]──────────────────T─┐
        └──[Summarize: Sum Amount]────S─┴─[Append Fields]──[Formula: Share]
```

| Category | Amount | TotalAmount | Share |
|----------|--------|-------------|-------|
| Electronics | 1,789.77 | 1,969.59 | 90.87% |
| Office | 179.82 | 1,969.59 | 9.13% |

`Share = [Amount] / [TotalAmount]`. The shares should add to 100%.

### Caution
If the Source has two rows when you expected one, every record doubles and so does every total. The tool can warn or stop when the Source has more than 16 records ([Append Fields Tool](https://help.alteryx.com/current/en/designer/tools/join/append-fields-tool.html)), but that will not catch two. Add a [Test](../Developer/README.md#test) that the Source has exactly 1 record.

---

## Find Replace

Looks for a value from a lookup table (R input) inside a text field in your data (F input), then replaces the text or appends fields from the lookup.

### Settings that change the answer
| Setting | Effect |
|---------|--------|
| Beginning of Field | Matches only at the start |
| Any Part of Field | Matches anywhere, **including inside other words** |
| Entire Field | The whole value must match. The safest choice for codes and categories |
| Case Insensitive Find | Turn on to ignore case |
| Match Whole Word Only | Requires spaces around the match |
| Replace Multiple Found Items | Only for Any Part of Field |

See [Find Replace Tool](https://help.alteryx.com/current/en/designer/tools/join/find-replace-tool.html).

### Example: standardize categories in messy_data.csv
| Find | Replace |
|------|---------|
| electronics | Electronics |
| electr. | Electronics |
| office | Office |
| office supplies | Office |

With **Entire Field** and **Case Insensitive Find** on, all 10 records end up as `Electronics` (5) or `Office` (5). Whether "office supplies" really belongs with "Office" is a business decision; write it down.

With **Any Part of Field**, "office supplies" could become "Office supplies", because `office` is found inside it.

### Find Replace or Join?
| | Find Replace | Join |
|---|---|---|
| Unmatched records | Pass through unchanged, with no signal | Come out of L or R, where you can see them |
| Duplicate lookup keys | Does not add rows | Adds rows |
| Match type | Partial or full text | Exact |

For amounts, accounts, and other data where a miss matters, use [Join](01-Join.md) and check the L output.

---

## Join Multiple

Joins three or more inputs in one tool, by key or by record position.

- **By default it keeps unmatched records** (a full outer join), with nulls where an input had no match. Select **Only Output Records that Join from All Inputs** for an inner join ([Join Multiple Tool](https://help.alteryx.com/designer/current/en/tools/join/join-multiple-tool.html))
- There is one output, so you do not get separate lists of unmatched records
- Avoid joining by record position unless every input is sorted the same way and has the same records. With the AMP Engine, row order is not guaranteed

### Example: one row per customer
```
[Customers]──────────────────────────────#1─┐
[Orders]──[Summarize: orders, amount]────#2─┼─[Join Multiple on CustomerID]
[Support tickets]──[Summarize: tickets]──#3─┘
```
**Summarize to one row per key before joining.** If a customer has 3 orders and 4 tickets, joining the detail gives 3 × 4 = 12 rows, and the order amount is counted 4 times.

If you need to explain exceptions, two Join tools in a row are easier to audit than one Join Multiple.

---

## Make Group

Takes pairs of linked values and puts everything connected, directly or through a chain, into one group. It is often used after Fuzzy Match to group suspected duplicates.

### Example (from the Alteryx help page)
Pairs in: X–A, B–X, Z–A, Y–B, M–L.

| Group | Members |
|-------|---------|
| A | A, B, X, Y, Z |
| L | L, M |

Y and Z were never paired with each other, but they connect through B, X, and A. See [Make Group Tool](https://help.alteryx.com/current/en/designer/tools/join/make-group-tool.html).

**Caution:** one wrong pair can merge two unrelated groups. Review the largest groups by hand before you combine or delete any records.

---

## Related Tools

- [Join](01-Join.md)
- [Union](02-Union.md)

---

[← Union](02-Union.md) | [Join Tools](./README.md)

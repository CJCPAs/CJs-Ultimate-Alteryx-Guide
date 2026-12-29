# Join Tools

[Home](../../../README.md) > [Tools Reference](../README.md) > Join

---

Tools for combining data from multiple sources.

## Tools in This Category

| Tool | Purpose |
|------|---------|
| [Join](01-Join.md) | Combine two inputs on matching keys |
| [Union](02-Union.md) | Stack multiple inputs vertically |
| [Append Fields](03-Other-Join-Tools.md#append-fields) | Attach every source row to every target row (Cartesian join) |
| [Find Replace](03-Other-Join-Tools.md#find-replace) | Replace values using lookup table |
| [Join Multiple](03-Other-Join-Tools.md#join-multiple) | Join more than two inputs |
| [Make Group](03-Other-Join-Tools.md#make-group) | Group records that are linked through pairs of related keys |

## Choosing the Right Tool

| I want to... | Use |
|--------------|-----|
| Match rows on a key field | [Join](01-Join.md) |
| Stack datasets with same columns | [Union](02-Union.md) |
| Attach one value or a very small table to every row | [Append Fields](03-Other-Join-Tools.md#append-fields) |
| Replace values using a lookup | [Find Replace](03-Other-Join-Tools.md#find-replace) |
| Join 3+ sources at once | [Join Multiple](03-Other-Join-Tools.md#join-multiple) |

## Join Types Quick Reference

The Join tool has three outputs, and only J is a SQL-style join. Build the others by connecting outputs to a Union tool, with J connected first:

```
INNER JOIN:  J output (only matching rows from both)
LEFT JOIN:   J + L into a Union
RIGHT JOIN:  J + R into a Union
FULL OUTER:  J + L + R into a Union
```

---

[← Tools Reference](../README.md)

# Reconciliation: Bank to Books

[Home](../../README.md) > [Use Cases](./README.md) > Reconciliation

---

**The problem:** match a bank statement to the general ledger, explain every difference, and leave a record that someone else can follow. The same steps work for any two lists that should agree: subledger to ledger, billing system to revenue, payroll to bank.

*Written December 2026. The data is made up. The arithmetic was checked with a script, and the workflow has not been run in Designer. This shows a technique; it is not accounting advice for your books.*

---

## The Data

November 2026. Both sides open at **10,000.00**. Money in is positive, and money out is negative.

**Books**

| BookID | Date | Ref | Amount |
|--------|------|-----|--------|
| B1 | 2026-11-02 | 1041 | -1,250.00 |
| B2 | 2026-11-05 | 1042 | -480.00 |
| B3 | 2026-11-12 | DEP1112 | 5,200.00 |
| B4 | 2026-11-18 | 1043 | -480.00 |
| B5 | 2026-11-27 | 1044 | -915.30 |
| B6 | 2026-11-30 | DEP1130 | 3,100.00 |
| | | **Net** | **5,174.70** |

**Bank**

| BankID | Date | Ref | Amount |
|--------|------|-----|--------|
| K1 | 2026-11-04 | 1041 | -1,250.00 |
| K2 | 2026-11-09 | 1042 | -480.00 |
| K3 | 2026-11-12 | DEP1112 | 5,200.00 |
| K4 | 2026-11-23 | 1043 | -840.00 |
| K5 | 2026-11-30 | FEE1130 | -35.00 |
| | | **Net** | **2,595.00** |

Ending balances: books 15,174.70, bank 12,595.00. Difference: **2,579.70**.

---

## Step 1: Prove That Each File Is Complete

Before matching, check that opening balance + activity = ending balance:
- Books: 10,000.00 + 5,174.70 = 15,174.70, which must equal the ledger
- Bank: 10,000.00 + 2,595.00 = 12,595.00, which must equal the statement

If either fails, you have a missing page, a wrong date range, or a bad import. Matching will not fix that.

---

## Step 2: Prepare Both Sides

- Amounts as **FixedDecimal 19.2**. Double values that look equal may not match in a join
- The same sign on both sides
- `Ref` as text, trimmed and in upper case. Remove leading zeros from both sides or neither
- Unique on `Ref` for each side. Look at anything in the D output before going on

---

## Step 3: Match

```
[Books]──L─┐         ┌─J──[Formula: Diff = Bank - Books]──[Filter: Diff = 0]─T─ matched
           ├─[Join]──┤                                                     └F─ amount differs
[Bank]───R─┘  on Ref ├─L── in books only
                     └─R── in bank only
```

| Result | Items | Amount |
|--------|-------|--------|
| Matched | 1041, 1042, DEP1112 | 3,470.00 on both sides |
| Amount differs | 1043: books -480.00, bank -840.00 | Diff -360.00 |
| In books only | 1044 (-915.30), DEP1130 (3,100.00) | 2,184.70 |
| In bank only | FEE1130 | -35.00 |

Every record is in exactly one group: 3 + 1 + 2 = 6 book records, and 3 + 1 + 1 = 5 bank records.

### Why not match on amount?
Books have two entries for -480.00, and the bank has one. Joined on amount alone, the bank's single -480.00 matches **both**, so check 1043 looks cleared for 480.00 and the 360.00 error is hidden. It moves to an unexplained -840.00 on the bank side.

If there is no reference number, match on amount **and** a date window, and number repeated amounts (1st -480.00, 2nd -480.00) with Multi-Row Formula so that each record is used once. Mark these as "probable" and have a person look at them.

---

## Step 4: Explain the Differences

| Item | Likely explanation | Who corrects |
|------|--------------------|--------------|
| 1044, -915.30 | Outstanding check | No one. It should clear next month |
| DEP1130, 3,100.00 | Deposit in transit | No one. Confirm that it clears in the first days of December |
| FEE1130, -35.00 | Bank fee not recorded | Books |
| 1043, 480 or 840 | Digits swapped. The difference, 360, divides evenly by 9, which is a common sign | Look at the cleared check. If it was written for 840.00, books. If for 480.00, the bank |

The workflow finds the difference. It cannot tell you which side is right. That needs the document.

---

## Step 5: The Reconciliation

Assume that check 1043 was written for 840.00.

| Bank | | Books | |
|------|---|-------|---|
| Ending balance | 12,595.00 | Ending balance | 15,174.70 |
| Add deposit in transit | 3,100.00 | Less bank fee | (35.00) |
| Less outstanding check 1044 | (915.30) | Less check 1043 correction | (360.00) |
| **Adjusted balance** | **14,779.70** | **Adjusted balance** | **14,779.70** |

Unexplained difference: **0.00**. Test it: `Abs([AdjBank] - [AdjBooks]) < 0.005`.

**Never add a balancing entry to force this to zero.** If 12.40 is left over, report 12.40 as unexplained and keep looking. A small net difference can be two large errors that nearly cancel.

---

## Next Month

- **Carry the open items forward.** Union November's outstanding items with December's books before matching. If you do not, check 1044 appears in December as "in bank only"
- **Watch the age.** Flag a deposit in transit after a few business days, and checks after 90 days or whatever your policy says. Old uncashed checks can fall under state unclaimed property law, so ask before you write them off
- **Keep the evidence:** both source files, the workflow version, the output, and who prepared and reviewed it, with dates
- **The preparer and the reviewer should be different people,** and ideally neither one handles the cash

---

## Common Pitfalls

| Pitfall | Effect |
|---------|--------|
| Duplicate keys | One bank item matches two book items, and totals are inflated |
| A tolerance such as ±5.00 on each item | Real errors are accepted. Record each one and add them up |
| Looking only at J | The differences are in L and R |
| Fuzzy matches accepted automatically | Wrong pairs. Have a person review them |
| Comparing only net totals | Offsetting errors stay hidden |

---

[← Database Operations](05-Database-Operations.md) | [Next: Troubleshooting →](../06-Troubleshooting/)

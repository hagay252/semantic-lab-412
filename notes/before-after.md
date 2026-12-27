# Q1 2026 revenue: before and after a semantic layer

## Before - no semantic layer

Question: what was our total revenue in Q1 2026?

### SQL

```sql
SELECT
  d.cur                        AS currency,
  COUNT(*)                     AS orders,
  SUM(d.amt)                   AS revenue_as_recorded,
  ROUND(SUM(d.amt) / 1.17, 2)  AS revenue_excl_17pct_tax
FROM f_doc d
JOIN d_ent e ON e.code = d.ent_code
WHERE d.dt >= '2026-01-01'
  AND d.dt <  '2026-04-01'
  AND d.st = 4        -- assumed: completed
  AND e.tflag = 0     -- exclude test accounts
GROUP BY d.cur
ORDER BY d.cur;
```

### Result

**USD 3,019.19 + EUR 1,146.60** as recorded (5 orders)

| currency | orders | revenue_as_recorded | revenue_excl_17pct_tax |
|---|---|---|---|
| EUR | 1 | 1146.60 | 980.00 |
| USD | 4 | 3019.19 | 2580.50 |

### Assumptions about the columns

None of these are documented in the database.

- `f_doc`: each row is one order, not an invoice, quote or other document.
- `f_doc.dt`: the date that decides which quarter revenue belongs to, with quarter boundaries in UTC.
- `f_doc.st`: `4` means completed; `7` and `9` are not revenue (possibly refunded or cancelled).
- `f_doc.amt`: the order total, used as revenue; it appears to include 17% tax, inferred from most totals being 1.17 times their line items.
- `f_doc.cur`: the currency `amt` is stored in, so USD and EUR cannot be added without an exchange rate.
- `f_doc.ent_code`: the customer who placed the order, matching `d_ent.code`.
- `d_ent.tflag`: `1` marks a test account, inferred from the only such row being named "QA Test Account".

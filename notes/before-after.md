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

## After - with the semantic layer

Same question: what was our total revenue in Q1 2026?

### SQL

```sql
SELECT o.cur AS currency,
       COUNT(DISTINCT o.code) AS orders,
       ROUND(SUM(l.qty * l.pr * (1 - l.disc))::numeric, 2) AS revenue
FROM f_doc o
JOIN f_doc_ln l ON l.doc_code = o.code
JOIN d_ent c ON c.code = o.ent_code
WHERE o.dt >= '2026-01-01'
  AND o.dt < '2026-04-01'
  AND o.st NOT IN (7, 9)
  AND c.tflag = 0
GROUP BY o.cur
ORDER BY o.cur;
```

### Result

**USD 2,618.00 + EUR 750.00** (5 orders)

| currency | orders | revenue |
|---|---|---|
| EUR | 1 | 750.00 |
| USD | 4 | 2618.00 |

## Diff

"Doc line" is the line number in `docs/semantic-layer.md`.

### Changed lines

| Before | After | Why | Doc line |
|---|---|---|---|
| `COUNT(*) AS orders` | `COUNT(DISTINCT o.code) AS orders` | Joining order lines gives one row per product, so `COUNT(*)` would count lines, not orders. | 3 |
| `SUM(d.amt) AS revenue_as_recorded` | removed | `amt` is gross (includes tax) and must not be used as revenue. | 16 (repeated in 24) |
| `ROUND(SUM(d.amt) / 1.17, 2) AS revenue_excl_17pct_tax` | `ROUND(SUM(l.qty * l.pr * (1 - l.disc))::numeric, 2) AS revenue` | Revenue is defined as the sum of the discounted, pre-tax order lines, not as `amt` with tax backed out. | 13 |
| (no such line) | `JOIN f_doc_ln l ON l.doc_code = o.code` | The revenue formula needs the order lines; line 9 gives the join key. | 13 and 9 |
| `AND d.st = 4  -- assumed: completed` | `AND o.st NOT IN (7, 9)` | Only refunded and cancelled orders are excluded; statuses 1, 2 and 3 count too. | 14 (codes in 21, repeated in 25) |

### Lines with the same logic

| Line | Status | Doc line |
|---|---|---|
| `cur AS currency`, `GROUP BY cur`, `ORDER BY cur` | Unchanged; the doc confirms currencies are mixed. | 27 |
| `FROM f_doc` | Unchanged; the doc confirms one row per order. | 2 |
| `JOIN d_ent ... ON code = ent_code` | Unchanged; the doc confirms the join key. | 8 |
| `dt >= '2026-01-01' AND dt < '2026-04-01'` | Unchanged; the doc confirms `dt` is the order time. | 2 |
| `tflag = 0` | Unchanged; an assumption before, documented now. | 15 (repeated in 26) |

The table aliases also changed (`d` to `o`, `e` to `c`). That is cosmetic and no doc line caused it.

### What moved the number

Only the switch from `amt` to order lines changed the result. The status filter changed the logic, but both versions select the same 5 orders this quarter.

| currency | before, as recorded | before, excl. 17% tax | after |
|---|---|---|---|
| EUR | 1146.60 | 980.00 | 750.00 |
| USD | 3019.19 | 2580.50 | 2618.00 |

Removing the tax does not turn the before number into the after number, because `amt` disagrees with the order lines on two orders:

| order | currency | `amt` / 1.17 | order lines | difference |
|---|---|---|---|---|
| D5002 | USD | 430.50 | 468.00 | +37.50 |
| D5003 | EUR | 980.00 | 750.00 | -230.00 |

The doc does not explain these two mismatches, so they are worth checking at the source.

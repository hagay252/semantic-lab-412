## Tables
- **f_doc** = orders. One row per order. Key columns: code (order key), ent_code (-> d_ent.code), dt (order time), st (status), amt (GROSS total, INCLUDES tax), cur (currency).
- **f_doc_ln** = order lines. One row per product in an order. doc_code (-> f_doc.code), sku_code (-> d_sku.code), qty, pr (PRE-tax unit price), disc (discount fraction 0-1).
- **d_ent** = customers. code (business key), nm (name), cc (country), tflag (1 = internal/test, exclude), seg (9=enterprise, 5=mid, 1=self-serve).
- **d_sku** = products. code, nm, cat (category), cst (our cost, NOT sale price).

## Joins
- f_doc.ent_code -> d_ent.code    (join on the business key 'code', NOT on id)
- f_doc_ln.doc_code -> f_doc.code
- f_doc_ln.sku_code -> d_sku.code

## Metrics
- **Revenue** = SUM(f_doc_ln.qty * f_doc_ln.pr * (1 - f_doc_ln.disc))
  over order lines whose order status (f_doc.st) is NOT 7 (refunded) or 9 (cancelled),
  excluding the test account (d_ent.tflag = 1).
  Do NOT use f_doc.amt - it is gross (includes 17% tax).
- **AOV** = Revenue / COUNT(DISTINCT non-refunded, non-cancelled f_doc.code).
- **Active customer** = a d_ent (tflag = 0) with an order in the last 90 days.

## Status codes (f_doc.st)
1 = created, 2 = paid, 3 = shipped, 4 = delivered, 7 = refunded, 9 = cancelled

## Gotchas
- f_doc.amt is GROSS (includes tax). Never use it as revenue - sum the order lines.
- Exclude refunded (st=7) and cancelled (st=9) orders from revenue.
- Exclude the test account (d_ent.tflag = 1) from all metrics.
- cur is mixed: most orders are USD but some are EUR - don't sum across currencies blindly.
- Tables join on `code`, not on `id`.

## Terms
- "Sales", "turnover", "top line" -> Revenue (see Metrics).
- "Customer" -> a row in d_ent with tflag = 0.
- "Order", "basket", "doc" -> a row in f_doc.
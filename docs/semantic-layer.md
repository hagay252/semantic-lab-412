## Tables
- **f_doc** = orders. One row per order. Key columns: code (order key), ent_code (-> d_ent.code), dt (order time), st (status), amt (GROSS total, INCLUDES tax), cur (currency).
- **f_doc_ln** = order lines. One row per product in an order. doc_code (-> f_doc.code), sku_code (-> d_sku.code), qty, pr (PRE-tax unit price), disc (discount fraction 0-1).
- **d_ent** = customers. code (business key), nm (name), cc (country), tflag (1 = internal/test, exclude), seg (9=enterprise, 5=mid, 1=self-serve).
- **d_sku** = products. code, nm, cat (category), cst (our cost, NOT sale price).

## Joins
- f_doc.ent_code -> d_ent.code    (join on the business key 'code', NOT on id)
- f_doc_ln.doc_code -> f_doc.code
- f_doc_ln.sku_code -> d_sku.code
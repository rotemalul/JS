# Learning log

Append-only. Format: `YYYY-MM-DD — what changed — why`.

- 2026-11-17 — Project created. Shufersal ONLINE feed (store 413) verified; Rami Levy / Yochananof / Osher Ad / Victory fetchers written but not verified. Catalog empty — waiting for first receipts.
- 2026-11-17 — Imported 2 receipts (Victory Netivot 05/11 ₪1,261.72; Yochananof Netivot 13/11 ₪1,119.87). Both reconcile to the agora (Victory: smudged Tirosh price read as 19.60 — confirmed by Shufersal list price 19.90; packaging tare lines are part of gross, not discounts).
- 2026-11-17 — Built catalog: 103 products, 9 core (in both receipts). Produce/meat/deli store codes are internal (not barcodes) → flex rules. Note: Victory deli code 55350 = suffix of Tnuva barcode 7290000055350 (עמק 28%) — Victory internal codes may hide real barcodes.
- 2026-11-17 — Code: aggregate repeated lines per receipt, `skip` lines (bags/deposits/donations), receipt-level `extra_discounts`, core requires ≥2 receipts, `need.unit = kg` for weighted products, `need.locked`.
- 2026-11-17 — First comparison vs Shufersal ONLINE: 82/103 products found; core basket ₪248.89 + ₪29.90 delivery (placeholder) vs ~₪218 paid in stores. Flex rules tightened after bad matches (cat-food salmon, "אסאדור" hotdogs, massage brush for "עמק").
- 2026-11-30 — Tried to verify which online supermarkets deliver to Tashur: Rami Levy/Osher Ad/Carrefour return 403 to bots, Shufersal delivery page empty (maintenance), Yochananof 503. Set delivery fees to ₪35.90 (2026 press), Yochananof online = pickup ₪15. Coverage still unconfirmed.
- 2026-11-30 — Connected supermarket-mcp. Delivery to Tashur: Victory Online + Shufersal Online yes, Rami Levy no. Its basket matcher picked organic tomatoes/apples for generic produce and missed Coke Zero six-pack → don't trust its generic-produce matches; pin product_ids or use our own flex rules.
- 2026-11-30 — Enabled Victory Online (prices via supermarket-mcp). Online comparison for Tashur, 56 items both carry: Shufersal ₪1,216.88 vs Victory ₪1,265.01; same items cost ₪1,065.85 in the physical stores. Split saves only ₪27 < second ₪35.90 fee → single order. Report: data/reports/online_compare_2026-11-30_tashur.json.

# UbiquiDB reference data

Use these files without modification. Check UbiquiIR source locations and UbiquiQL results separately. The original expected files contain the records array only.
Use specification 07 for the other result fields.

| Input | Purpose |
|---|---|
| orders.csv | Discover a plan. Compare it with orders.plan.json. |
| orders.expected.json | Check the records from orders.csv. |
| learned.expected.json | Supply the renamed records to learn. |
| repeat.csv | Check a second input with the same header. |
| repeat.expected.json | Check the records from repeat.csv. |
| drift.csv | Check a changed header. |
| bad-row.csv | Check partial extraction with the stored plan. |
| invalid.plan.json | Check an unknown operation. |
| note.txt | Check the byte location of 0007 after a multibyte character. |
| records.json | Check a pointer with a slash and a tilde. |
| table.html | Check static extraction without script execution. |

For records.json, use the pointer /0/a~1b~0c. The value must be 7.
For table.html, check that the first data cell contains 0007.
Generate malformed files, boundary cases, and PDF samples during the tests.

## Backend comparison

Use orders.plan.json with boundaries.csv. Compare status, records, and warnings with boundaries.expected.json.
Check evidence separately. The fourth output record must refer to grid row 9.
Use the same SQLite registry for both runs. See [VT3](../docs/specs/09-verification.md).

## Field note

Apply repair.plan.json to repair.txt with the native backend. Compare the records with repair.expected.json.
Check all four observations in source order. Preserve the leading zeros in the work order.

## Unlabeled prose

Use files under prose/ for [VT6 and VT7](../docs/specs/09-verification.md). The earlier repair.txt tests the separate labeled path.
Only the .txt file is source data. Keep all other files outside the live worker.

| Stem | Meaning | Plan for apply |
|---|---|---|
| service | Separate an estimate from a bill. | service.plan.json |
| retelling | Change the order, names, price, and phrasing. | service.plan.json |
| deliveries | Extract two events and exclude a denied event. | deliveries.plan.json |
| correction | Resolve a revised departure time. | correction.plan.json |
| negation | Exclude a cancelled shipment. | negation.plan.json |
| conflict | Withhold a disputed charge. | conflict.plan.json |

Use each .reply.json as the simulated apply response. Use .infer.json for simulated open discovery where present.
Use .expected.json to check status, records, warnings, and byte references. The explicit plans require every listed field.
Open discovery leaves fields optional. Field names in reference data are examples. Never send them in an infer request.

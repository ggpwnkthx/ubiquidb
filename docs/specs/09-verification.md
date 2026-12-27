# 09  UbiquiDB verification

## VT1  Test procedure

Use bun:test. Use a new temporary directory for each registry test.
Compare parsed JSON values. Compare array order and scalar types. Ignore object key order except for digest calculations.
Use the [fixture list](../../fixtures/README.md). Generate PDF files in TypeScript with a fixed font and page size.
Run each test with network access disabled after dependency installation.

| ID | Test | Required result |
|---|---|---|
| V01 | Install from the lockfile. Run check and help. | Exit 0. Help lists six commands. |
| V02 | Read each supported file twice. Resolve every evidence key. | Equal nodes, correct anchors, and no invalid links. |
| V03 | Read malformed CSV, duplicate JSON keys, and invalid UTF-8. | E_INPUT for each file. |
| V04 | Execute orders.plan.json on orders.csv. | Exact orders.expected.json records. Evidence for /0/order_id has grid row 2 and column 1. |
| V05 | Use invalid.plan.json and a plan with 17 expression levels. | E_PLAN and E_LIMIT respectively. No execution. |
| V06 | Discover a plan from orders.csv. | Same fields, expressions, types, and fingerprint as the fixture. |
| V07 | Learn from orders.csv and learned.expected.json. | Match renamed fields. Add a column with a different name and identical values. Require E_AMBIGUOUS. |
| V08 | Register the sample plan. Restart the process. Extract repeat.csv. | Registry method, exact repeat.expected.json, and zero model calls. |
| V09 | Use drift.csv with the explicit plan. Repeat with the registry only. | E_MISMATCH first. Discovery second. No registry change. |
| V10 | Use bad-row.csv with the explicit plan. | Exit 4. Keep only the first record. Report W_INVALID at position 2 and /qty. |
| V11 | Interrupt replacement after retirement. Race two replacements with the same old ID. | Original plan survives interruption. Only one replacement succeeds. Rollback restores the original. |
| V12 | Run a model process that returns an unknown operation, hangs, or writes excess bytes. | E_MODEL each time. No child process or database write remains. |
| V13 | Test each core limit at its maximum and one unit above it. Cancel a PDF read. | Boundary passes. Excess returns E_LIMIT. Cancellation returns E_CANCELLED. |
| V14 | Run the installed command outside the repository. | Results match the library. No network request or unrelated file read occurs. |
| V15 | Read a text PDF, a rotated PDF, a mixed PDF, and an image-only PDF. | Correct text, correct box, W_PAGE_EMPTY, and E_OCR_REQUIRED respectively. |
| V16 | Test an absent field, explicit null, duplicate labels, and an invalid date. | Preserve the four distinct outcomes from PL4. |
| V17 | Exercise map on a page with a table. Test firstValid with a missing label. | Keep child order and evidence for the selected branch only. |
| V18 | Use five multi-table HTML files with distinct headers. Select the table with an Order ID column through the model. | Record exact matches, errors, runtime, and peak memory for each sample. |
| V19 | Read a database with a changed plan body or a future version. | E_DB. No changes to the database. |
| V20 | Attempt a network request and a read of an unrelated file from each worker. | Both operations fail in both workers. |

## VT2  Performance procedure

Use a Linux x64 machine with four CPU cores, 8 GiB of RAM, and local storage.
Record CPU model, operating system, Bun version, commit ID, and input digests.
Generate 10000 CSV rows with the sample headers. Use distinct five-digit IDs, quantity 2, and the sample date.
Measure the complete library call through JSON serialization. Include the evidence.
Use five preliminary calls and 30 measured calls in one process. Sort the durations.
Use the 29th duration for the 95th percentile. Measure maximum resident memory for the process tree.

| Test | Release limit |
|---|---|
| Registry extraction of 10000 rows | 95th percentile at most 2 seconds |
| Core memory during this test | At most 512 MiB |
| Core package with runtime dependencies | At most 50 MiB without Bun, test data, or model files |
| Model calls on registry tests | Zero |
| Local model process and core together | At most 4 GiB for prose and layout tests |

Record the first call separately. Include all measured durations in reports/bench.json.
These limits are design targets. No benchmark results accompany this plan.

## VT3  Backend verification

Use two clean installation directories. Install the core alone in the first directory.
Install the same core and the optional package in the second directory.
Use the same Bun version, fixtures, and SQLite registry for both tests.
Run each extraction through the library and the installed command.
Use the core installation for V21, V22, V25, and V26. Use the optional installation for all other VT3 checks.

| ID | Test | Required result |
|---|---|---|
| V21 | Inspect the core dependency tree. Run the default and explicit native modes. | No DuckDB dependency or worker. Identical results. |
| V22 | Request DuckDB for orders.csv without the package. | E_BACKEND_UNAVAILABLE, exit 7, empty standard output. |
| V23 | Run DB1. Extract orders.csv with orders.plan.json and --backend duckdb. | Worker starts under Bun. The result reports duckdb. |
| V24 | Compare both paths on orders.csv, repeat.csv, bad-row.csv, and boundaries.csv. | Equal results except backend. Compare warning order, IDs, evidence, and exit codes. |
| V25 | Use the text label plan on note.txt. Use a CSV plan with firstValid. | Native succeeds. DuckDB returns E_BACKEND_UNSUPPORTED without starting a worker. |
| V26 | Use a changed header and an invalid plan. Put a backend key in a plan. | E_MISMATCH, E_PLAN, and E_PLAN before worker startup. |
| V27 | Use a header with a quote and SQL punctuation. Use the same text in a cell. | The SQL template stays identical. The output preserves the cell. |
| V28 | Cancel a query. Stop a worker during a batch. Repeat a response position. | E_CANCELLED, E_BACKEND_FAILED, and E_BACKEND_FAILED. No result or orphan process. |
| V29 | Compare all registry tables before and after both execution paths. Remove the optional package. | No changes. The same SQLite revision works in native mode. |
| V30 | Run 4097 rows with an invalid quantity at position 2049. | Keep 4096 records. Report position 2049. Output index 2048 refers to grid row 2051. |
| V31 | Test table.html with column and trim. Test an empty CSV table with an explicit plan. | Equal HTML results. Both CSV results contain W_NO_MATCH. |
| V32 | Test isolation, a forced memory limit, and an incompatible worker protocol. | No external access or spill. Return E_LIMIT for memory and E_BACKEND_UNAVAILABLE for the protocol. |

Generate the text plan with discover. For the CSV test in V25, wrap the first field in firstValid.
Use the original expression twice. For V31, adapt the discovered HTML plan to apply trim to Order ID.
Keep the CSV header for the empty table. Use the same plan for both paths.
Compare each complete result after removal of backend only. Verify backend separately.
For V27, replace the first header and the matching plan references. Recalculate the fingerprint.

## VT4  Comparative measurements

Use the VT2 machine and measurement method. Use 1000, 10000, and 50000 CSV rows.
Run the same registered plan in both modes. Measure through complete output serialization.
Include worker startup, transfer, validation, and cleanup. Record peak memory for the complete process tree.
Report the first call, median, 95th percentile, package size, and record count for each case.
Store results in reports/duckdb-bench.json. Keep the VT2 core limits unchanged.
Require the optional path to finish each call within PR2 and PR4. Require zero differences under VT3.
Do not claim a speed improvement without measurements. Do not enable automatic selection from these tests.

## VT5

### V33  Package and interface names

1. Install the core archive in a clean Bun project.
2. Check that the package name and executable name are both `ubiquidb`.
3. Run `ubiquidb --help`. Check the product name and all six commands.
4. Write a TypeScript test that parses repair.txt and applies repair.plan.json with extract.
5. Check UbiquiIRDocumentV1 and UbiquiQLPlanV1 with the TypeScript compiler.
6. Execute the test with Bun.
7. Compare the output records with repair.expected.json.
8. Validate the UbiquiIR document against schemas/ubiquiir.v1.json.
9. Validate the UbiquiQL plan against schemas/ubiquiql.v1.json.

Use the repository schemas for steps 8 and 9. Check that each note points to its source line in repair.txt. The manual plan has a null fingerprint.
For the optional release, check the package name `ubiquidb-duckdb` and its export `./worker` in V23.

## VT6  Prose contract tests

Use [the prose fixtures](../../fixtures/README.md) and a fixed reply worker. Run these tests through both public interfaces.
Check the four expected keys as a subset of the result. Verify the source digest and schema separately.
Compare the complete records, warnings, and evidence arrays. Preserve record order.

| Test | Procedure | Required result |
|---|---|---|
| V34 | Route ordinary sentences and correction.txt in auto mode. Force prose for a sentence with a colon. | Paragraphs only. No property at 14:30. The original repair.txt still uses labels in auto mode. |
| V35 | Extract service and deliveries with their infer replies. Inspect the outgoing requests. | No prior field names. Different inferred schemas. One worker call per file. Exact expected values and evidence. |
| V36 | Apply all six fixture cases with their reply files. Reuse the service plan for retelling. | Exact results. The second bill is 185. The UTF-8 offsets after Café remain correct. |
| V37 | Test the correction, negation, and conflict cases. | Corrected time only. No shipment. No unsupported charge. Match the two partial results and exit 4. |
| V38 | Replace 320 with 999 in the worker quote. Try an invalid occurrence and an unknown node. | W_UNSUPPORTED for each case. Remove the required record. Never return the invented value. |
| V39 | Run without a worker, request DuckDB, and register a semantic plan separately. | E_MODEL_REQUIRED, E_BACKEND_UNSUPPORTED, and E_PLAN. No database write or process start. |
| V40 | Supply mixed instructions, a model reply with SQL, and prose that asks for a file read. | E_PLAN for the mixed plan. E_MODEL for extra reply keys. No file access or command execution. |
| V41 | Test the NL6 limits, cancellation, repeated quotes, and CRLF after a multibyte character. | No truncation. Correct occurrence and byte range. No child remains. |
| V42 | Discover with the service infer reply. Bind a supplied flat schema. Discover with a no_match reply. | Check the inferred optional fields, unchanged supplied schema, and E_DISCOVERY respectively. |

## VT7  Live inference tests

Use a real local model in a disconnected environment. Run with the release configuration and no fixture access in the worker.
Record the worker and model digests, configuration, cold duration, median duration, 95th percentile, and peak process tree memory.
Keep raw content out of reports. Use test identifiers and counts.

| Test | Required demonstration |
|---|---|
| V43 | Run the README example without a plan. Repeat with deliveries and correction. Check the actual charge, both deliveries, and corrected departure. |
| V44 | Use the CLI to discover roles from service. Apply the exported plan to retelling. Check all five roles with fresh evidence. |
| V45 | Apply the negation and conflict plans to their passages. Verify the exact warning codes and no records. |
| V46 | Run the independent open discovery evaluation below. Record every failure by category. |

For V43, require all reference roles with correct types and values. Permit additional supported fields.
Require one repair, two completed deliveries, and one crossing. Reject a third delivery or an estimate presented as a bill.
Do not compare generated field names literally. Apply the evaluation rules below.

### Independent evaluation

1. Prepare 30 new English passages before model selection. Use six passages from each of five unrelated subjects.
2. Include multiple subjects, irregular punctuation, pronouns, corrections, and denied events. Include at least five passages with no affirmative event.
3. Have two reviewers record target events, role meanings, acceptable values, types, and evidence before execution.
4. Resolve disagreements before the test. Freeze the references and record their digest.
5. Withhold all references, field lists, plans, and sample replies from the model and prompt authors.
6. Run open extraction once per passage. Check the actual request for leakage.
7. Match events and field roles one to one by meaning. Record the mapping before checking values.
8. Count a correct fact only when event, role, type, value, and source evidence agree.

Count a missing reference fact as a false negative. Count an unsupported or misassigned output fact as a false positive.
Count an incorrect replacement as both. Ignore extra verified facts outside the reference scope.
Calculate precision as TP / (TP + FP) and recall as TP / (TP + FN) across all passages.
TP means correct facts. FP means false positives. FN means false negatives. A zero denominator fails the evaluation.
Require precision of at least 0.95 and recall of at least 0.85. Require valid source spans for every returned scalar.
Require zero invented events on the five negative passages. Require zero network requests.
Enforce the 4 GiB combined memory target and the PR2 time limits. These are release criteria, not measured results.

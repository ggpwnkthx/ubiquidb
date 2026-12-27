# UbiquiDB sprint instructions

Use one sprint for each group of deliverables. The sprint numbers specify order. They do not specify calendar dates.
Each numbered core sprint requires the preceding numbered core sprint. Include S06B between S06 and S07.
S05A and S07A are additional DuckDB sprints. Their completion affects the DuckDB release only. Use the [verification cases](specs/09-verification.md) for completion tests.
Keep earlier tests active. Record the commands, exit codes, and remaining defects in reports/SNN.md.
Use the full sprint ID in each file name. For example, use reports/S05A.md. Do not mark a test as successful if the test did not run.

## S01

### UbiquiDB package and UbiquiIR types

1. Create the package files and commands in RT1 to RT3.
2. Define UbiquiIRDocumentV1 and its schema in UD1.
3. Implement the tree checks and location checks in UD2 and UD3.
4. Add the help and version commands.
5. Test duplicate IDs, cycles, and missing anchors.

Deliver package.json, bun.lock, tsconfig.json, schemas/ubiquiir.v1.json, src/document/, src/cli.ts, and tests/document.test.ts.
Pass V01 and the document checks. Keep the package build operational.

## S02

### UbiquiIR input adapters

1. Implement the input selector in IN1.
2. Implement the five adapters in IN2.
3. Add the PDF process controls from PR3.
4. Implement parse and the document indexes.
5. Generate the four PDF samples in V15.

Deliver src/adapters/, src/limits/, tests/adapters.test.ts, tests/pdf-fixtures.ts, and the parse command.
Pass V02 for input nodes, V03, V15, and the PDF part of V20. Complete M1.

## S03

### UbiquiQL execution

1. Create schemas/ubiquiql.v1.json.
2. Implement PL1 to PL5 with the native backend in src/execution/.
3. Implement the fingerprint function in RG1.
4. Add evidence and record validation.
5. Implement extract with an explicit plan.

Deliver src/plan/, src/registry/fingerprint.ts, src/service/extract.ts, and tests/plan.test.ts.
Pass V02 for extraction, V04, V05, V10, V16, and V17.

## S04

### UbiquiQL plan discovery and examples

1. Implement the sampling rules in DI1.
2. Implement the schema and example rules in DI2.
3. Add the discover and learn commands.
4. Add discovery to extract when no plan exists.
5. Check that a field outside the sample cannot disappear without a diagnostic.

Deliver src/discovery/, tests/discovery.test.ts, and reports/discovery.json with the sample plans.
Pass V06 and V07. Complete M2.

## S05

### SQLite registry for UbiquiQL plans

1. Create the database and migration checks in RG2.
2. Implement approval, replacement, and rollback in RG3.
3. Implement the selection rules in RG4.
4. Add the register and rollback commands.
5. Test database recovery after an interrupted transaction.
6. Apply the state ownership rules in RG5.

Deliver src/registry/, the database creation SQL, tests/registry.test.ts, and a recovery procedure in docs/operations.md.
Pass V08, V09, V11, and V19. Complete M3.

## S05A

### UbiquiQL execution in DuckDB

Start after S05. Read [specification 11](specs/11-duckdb.md).

1. Run the Bun compatibility procedure in DB1.
2. Create the separate package and its lockfile.
3. Check the worker operation tags against DB3.
4. Compile the SQL templates in DB4.
5. Implement the worker protocol and isolation controls.
6. Compare the orders and boundaries samples with the native results.

Deliver packages/duckdb/, reports/duckdb-compat.md, and worker protocol tests.
Require a successful compatibility report and matching sample results before S07A.

## S06

### Local worker and optional layout inference

1. Implement DI3 and the model process controls in PR3.
2. Supply the fixed response process.
3. Supply the example process for a real local model.
4. Check invalid responses and cancellation.
5. Run V18 when local model files are available.

Deliver src/model/, examples/model/, tests/model.test.ts, and reports/model.json.
Pass V12 and V20. Repeat V08 with a model call counter.
Record any missing model files in the report. Continue core work independently.

## S06B

### Open discovery from natural language

Start after S06. Complete this sprint before S07. Use [specification 12](specs/12-prose.md).

1. Implement IN4, UD6, and automatic mode selection.
2. Add the PL6 branch to the schema and compiler.
3. Implement the version 2 worker protocol in TypeScript for Bun.
4. Bind each value to exact UTF-8 source bytes. Keep competing claims separate.
5. Implement the infer, bind, and apply paths and the RG6 registry exclusion.
6. Add the six prose cases to the library and command tests.
7. Freeze the independent evaluation data before model selection.
8. Supply one working local model adapter with reproducible setup instructions.

Deliver src/prose/, src/model/prose.ts, schemas/prose-request.v2.json, schemas/prose-response.v2.json, tests/prose/, and examples/prose/.
Deliver the private evaluation manifest digest and the scoring guide. Keep the reference data outside the package.
Pass V34 to V42. Complete M3B. Continue integration if model files are missing. Keep the release incomplete.

## S07

### UbiquiDB package and protection checks

1. Complete all commands and public exports in IF1 to IF6.
2. Apply PR1 to PR3 to every entry point.
3. Generate the declarations and the distribution files.
4. Install the package in a clean test directory.
5. Implement the DB2 and DB3 selection checks in the core.
6. Run V33 without a model. Run the README commands with the local worker for V44.

Deliver dist/, tests/cli.test.ts, tests/limits.test.ts, and reports/package.md.
Pass V13, V14, V21, V22, V25, V26, and V33. Check the standard streams and exit codes for every command.

## S07A

### DuckDB integration

Start after S05A and S07.

1. Implement the additional commands in RT4.
2. Build the separate package archive.
3. Install both test configurations in VT3.
4. Run bun run verify:duckdb.
5. Check the SQLite contents after cancellation and package removal.

Deliver artifacts/ubiquidb-duckdb.tgz, packages/duckdb/tests/, and reports/duckdb-tests.json.
Pass V21 to V32. Record the exact backend and error code for each run.

## S08

### Release tests

1. Implement the benchmark in VT2.
2. Run bun run verify from a clean installation.
3. Run bun run bench on the reference machine.
4. Compare each measurement with its limit.
5. Run bun run bench:duckdb after S07A.
6. Run bun run verify:prose with network access disabled.
7. Check V43 to V46 and deliver reports/prose.json.
8. Record separate decisions for UbiquiDB, DuckDB, and the optional layout model.

Deliver bench/, reports/bench.json, reports/M4.md, artifacts/ubiquidb.tgz, and its SHA-256 digest.
For DuckDB, deliver reports/duckdb-bench.json and the optional archive digest.
Apply the [M4 release checks](milestones.md). Use [10](specs/10-extensions.md) for S09 to S12.

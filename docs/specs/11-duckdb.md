# 11  Optional DuckDB backend for UbiquiQL

## DB1  Installation and compatibility

UbiquiDB selects eligible UbiquiQL operations. The worker receives projected rows from the UbiquiIR table.
Build a separate package named ubiquidb-duckdb. Use Bun to run its TypeScript worker.
Test @duckdb/node-api on the selected Bun version and Linux x64 before implementation.
The Node.js client documentation does not establish compatibility with Bun.

1. Install the exact binding version in packages/duckdb/.
2. Create an in-memory database in a Bun process.
3. Append two rows with string values.
4. Read the values in a specified order.
5. Check the integer boundaries in PL5.
6. Close the connection and database.
7. Repeat the test with the installed package and network access disabled.

Record the client, engine, Bun, operating system, and CPU versions in reports/duckdb-compat.md.
If the binding fails, test another pinned release. If no release passes, mark the optional package incomplete.
Continue the core work. Do not add a Node.js runtime requirement.

Publish the compiled worker as the package export ./worker. Keep the native binding external to the bundle.
Use the exact tested binding as a dependency of the optional package only.
For local verification, build the package archive at artifacts/ubiquidb-duckdb.tgz.
Install it in a separate copy of the consumer project with this command.

```sh
bun add ./artifacts/ubiquidb-duckdb.tgz
```

Provide all dependency archives in the installation cache for the offline test.
Resolve the fixed export ubiquidb-duckdb/worker relative to the installed core module.
Use the current Bun executable to start the resolved module. Never resolve a module name from plan data.

## DB2  Selection and errors

Use the following order for an extraction request.

1. Check options, input, plan, and fingerprint in the core.
2. Apply normal discovery or registry selection if necessary.
3. Return the native result for a native request. Skip all optional package checks.
4. Check the complete instruction tree against DB3.
5. Resolve the installed package.
6. Check the process restrictions.
7. Start the worker and check the protocol version.
8. Execute the plan and validate the result in the core.

| Condition | Error |
|---|---|
| Valid plan outside DB3 | E_BACKEND_UNSUPPORTED |
| Package absent, binding incompatible, or protocol version unsupported | E_BACKEND_UNAVAILABLE |
| Worker failure, invalid response, or SQL error | E_BACKEND_FAILED |
| Verified memory limit, time limit, or isolation failure | E_LIMIT |
| Cancellation request | E_CANCELLED |
| Invalid value in a source row | Apply PL4. Keep valid records. |

Preserve earlier input and plan errors. Give cancellation and verified limits priority over worker exit errors.
Return exit code 7 only for the three backend errors in IF4. Leave standard output empty for fatal errors.
Do not retry a failed query on the native backend.

## DB3  Eligible plans

Support one regular CSV table or one regular HTML table with unique normalized headers.
Require a rows selection with one matching header. Require flat scalar fields.
Resolve every column to one header in the core. Require string values for the input cells.
Reject the complete plan for DuckDB if any field has an unsupported expression.

| UbiquiQL expression | Implementation |
|---|---|
| rows(K) | Select the input rows in ascending data position. |
| column(K) | Project the source column as VARCHAR. Preserve empty strings. |
| integer(column(K)) | Check the string and integer range in SQL. |
| date(column(K)) | Project the original string. Apply the common date check in TypeScript. |
| trim(column(K)) | Project the original string. Apply the common trim operation in TypeScript. |

Keep nested conversions, map, firstValid, and all other expressions on the native backend.
Do not split a plan across multiple queries by field. Permit one query per batch.
Keep the version 1 scope. Do not introduce joins, aggregation, user SQL, or a second file reader.

## DB4  SQL generation and evidence

Use a new in-memory database for each extraction. Create a temporary table named input_rows.
Use BIGINT for pos. Use VARCHAR for the selected source columns.
Number distinct source columns in source order. Generate c0, c1, and subsequent names from these numbers.
Generate result aliases f0, f1, and subsequent names in plan order.
Never copy a header, field name, value, or expression string into SQL.
Use fixed SQL fragments and checked integer indices only. Use the appender for all cell data.

Use this query for the [orders plan](../../fixtures/orders.plan.json).

```sql
SELECT pos,
       c0 AS f0,
       CASE WHEN regexp_full_match(c1, '[+-]?[0-9]+')
             AND TRY_CAST(c1 AS BIGINT)
                 BETWEEN -9007199254740991 AND 9007199254740991
            THEN TRY_CAST(c1 AS BIGINT)
            ELSE NULL END AS f1,
       c2 AS f2
FROM input_rows
ORDER BY pos
```

Treat SQL NULL in an integer slot as an invalid conversion. Never convert it to a source null.
Transfer a valid integer as a decimal string. Check the safe range before conversion to a JavaScript number.
Keep cell text unchanged for other slots. Apply common field checks, schema validation, and PL4 in the core.
Use pos and the original column index to locate evidence. Assign output pointers only after record validation.
Charge the same number of expression evaluations as the native interpreter.

## DB5  Worker contract

Use newline-delimited UTF-8 JSON over standard input and standard output. Use protocol version 1.
Give the worker only the approved operation tags, source column indices, row positions, and selected strings.
Use this message sequence for one batch. The first column index is zero.

```json
{"type":"start","version":1,"slots":[["column",0],["integer",1],["date",2]]}
{"type":"ready","version":1}
{"type":"batch","id":1,"rows":[[1,"0007","2","2026-01-15"]]}
{"type":"result","id":1,"rows":[[1,"0007","2","2026-01-15"]]}
{"type":"end"}
{"type":"closed"}
```

The worker sends ready, result, and closed. Use trim and date tags for their respective projections. Keep the conversion rules in the core.
Use zero-based indices into the projected batch. Check slot tags and indices before SQL generation.
Use one outstanding batch. Limit each batch to 2048 rows and each message to 32 MiB.
Reduce the row count to meet the byte limit. Return E_LIMIT if a single row exceeds the limit.
Check response size, slot count, position, order, and batch ID. Reject missing, extra, or repeated rows.
Clear input_rows before the next batch. Close the database before closed. Require a successful process exit.

Set threads to 1 and memory_limit to 256 MiB. Set max_temp_directory_size to zero bytes.
Disable external access, automatic extension installation, and automatic extension loading.
Verify the effective settings before ready. Prevent changes during execution.
Allow no persistent database, disk spill, external SQL files, or SQLite attachments.
Use the operating system restrictions in PR4 even when the database settings pass.

## DB6  Semantic exclusions

Reject events, fact, and automatic prose routing with E_BACKEND_UNSUPPORTED on a DuckDB request.
Check this case before discovery in DB2 and before resolving either worker.
Do not pass natural language to SQL. Keep the table tests independent of the model.

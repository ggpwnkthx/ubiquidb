# 07  UbiquiDB public interface

## IF1  Library

Export UbiquiIRDocumentV1 and UbiquiQLPlanV1 as types from `ubiquidb`.
Export these asynchronous functions from the package. Use the same service for the command interface.

```ts
type Backend = "native" | "duckdb"
type Input = string | Uint8Array // local path or bytes
type Options = {
  format?: "text" | "csv" | "json" | "html" | "pdf"
  db?: string
  model?: string
  signal?: AbortSignal
}
type ReadOptions = Options & {mode?: "auto" | "prose"}\nparse(input: Input, options?: ReadOptions): Promise<UbiquiIRDocumentV1>
discover(input: Input, options?: ReadOptions & {schema?: Schema}): Promise<UbiquiQLPlanV1>
learn(input: Input, expected: RecordValue[], options?: Options): Promise<UbiquiQLPlanV1>
extract(input: Input, options?: ReadOptions & {plan?: UbiquiQLPlanV1, backend?: Backend}): Promise<Result>
register(plan: UbiquiQLPlanV1, sample: Input, db: string, replace?: string): Promise<Receipt>
rollback(id: string, sample: Input, db: string, replace: string): Promise<Receipt>
```

Use the types in specifications 02 and 04. RecordValue is one JSON object.
Receipt contains id, fingerprint, and revision. Reject promises with an error that contains code, message, and optional pointer.
Use an options object without default database or model paths. Use the format of a plan for unnamed approval samples.

## IF2  Commands

```text
ubiquidb parse INPUT [--format FORMAT]
ubiquidb discover INPUT [--schema FILE] [--model EXE]
ubiquidb learn INPUT --expected FILE
ubiquidb extract INPUT [--plan FILE | --db FILE] [--model EXE] [--backend native|duckdb]
ubiquidb register PLAN --sample INPUT --db FILE [--replace ID]
ubiquidb rollback ID --sample INPUT --db FILE --replace ID
ubiquidb --help
ubiquidb --version
```

The parse command returns a UbiquiIR document. The discover and learn commands return UbiquiQL plans.
Accept --format on all four input commands. Use a single dash for standard input on these commands.
Reject unknown options and repeated options. Do not accept URLs.
Write one JSON value and a newline to standard output on success. Use plain text for help and version.
Write fatal errors as one JSON object to standard error. Leave standard output empty on fatal errors.

## IF3  Extraction result

| Key | Type and rule |
|---|---|
| version | Integer 1 |
| status | ok or partial |
| backend | Actual execution backend, native or duckdb |
| method | explicit, registry, discovered, or model |
| source | Copy of document.source |
| schema | Record schema |
| records | Array of valid records |
| evidence | Object with record pointers and arrays of {node, anchors} |
| unmapped | Array of source leaf IDs without output evidence |
| warnings | Array of {code, position, pointer} |
| planId | Registry ID or null |

Count input positions from 1. Use position 0 for document warnings. Use an empty pointer for document warnings.
Use W_MISSING, W_INVALID, or W_AMBIGUOUS for field errors. Use a pointer relative to the record.
Set partial for any warning or rejected record. Keep unmapped IDs even when the status is ok.
Return the result on standard output for a partial extraction.

## IF4  Exit codes

| Code | Condition |
|---|---|
| 0 | Success |
| 2 | E_USAGE, E_INPUT, E_DOCUMENT, E_OCR_REQUIRED |
| 3 | E_PLAN, E_DISCOVERY, E_AMBIGUOUS, E_MISMATCH, E_CONFLICT |
| 4 | Partial extraction |
| 5 | E_LIMIT, E_CANCELLED, E_MODEL, E_MODEL_REQUIRED |
| 6 | E_DB, E_IO, E_INTERNAL |
| 7 | E_BACKEND_UNAVAILABLE, E_BACKEND_UNSUPPORTED, E_BACKEND_FAILED |

Use E_USAGE for conflicting options. Use E_IO for a missing input path.
Do not include source values or a stack trace in a diagnostic.

## IF5  Backend selection

Accept backend only on extract. Use native when the option is absent.
Use --db only for the SQLite registry. Reject a plan and a database in the same extraction request.
Reject unknown backend names with E_USAGE. Apply the same checks to library calls.
Keep method as the source of the plan. Return backend as a separate result field.
The backend field is an addition to version 1. Update strict result readers before deployment.

```ts
import { extract } from "ubiquidb"

const result = await extract("fixtures/repeat.csv", {
  db: "plans.db",
  backend: "duckdb"
})
```

Do not select DuckDB from a file size estimate. Do not change backends after an explicit request.
See [DB2](11-duckdb.md) for error precedence.

## IF6  Prose interface

Support mode auto and prose on parse, discover, and extract. Use auto by default.
Accept --mode auto or --mode prose on these three commands. Reject conflicting formats or plans with E_USAGE.
Use --model EXE or the model option to select the local worker. Require it for semantic discovery and execution.
Return E_MODEL_REQUIRED with exit 5 if it is absent. Use E_MODEL for an invalid worker response.
Use method model for open prose extraction and explicit for a supplied semantic plan.
Return backend native, planId null, and version 1. Include W_UNSUPPORTED in the field warning codes.
Use NL5 for no-match and partial results. Write the inferred schema even when the caller supplied no field definitions.

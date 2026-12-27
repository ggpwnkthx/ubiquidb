# UbiquiDB

Build plan 1.2 · TypeScript · Bun · Offline operation

UbiquiDB converts files into records. It keeps a reference to the source of each value.
Each adapter converts input into a UbiquiIR document. A UbiquiQL plan specifies how to extract records from that document.
UbiquiDB can discover a plan from a sample and check it before reuse.

This package contains requirements and test data. The commands below specify the interface for the completed software.

## Start here

1. Read the [terms and writing rules](docs/terms.md).
2. Read the specifications in numerical order.
3. Start [sprint S01](docs/sprints.md#s01).
4. Complete the tests for each sprint.
5. Record the results in the [milestone report](docs/milestones.md).
6. Stop the affected release if a required test fails.

Use the numbered specifications for interface decisions. Use the test files to check those decisions.
If a test contradicts a specification, record the difference before you change the test.

## Project names

| Name | Purpose | Identifier |
|---|---|---|
| UbiquiDB | Local extraction engine, library, and command | `ubiquidb` |
| UbiquiIR | Document format with source locations | `UbiquiIRDocumentV1` |
| UbiquiQL | Extraction language with JSON instructions | `UbiquiQLPlanV1` |
| UbiquiDB DuckDB backend | Optional execution package | `ubiquidb-duckdb` |

Revision 1.2 changes the names in the build plan. Keep version 1 for documents, plans, and the registry.
Use [the naming checks](docs/specs/09-verification.md#vt5) before release.

## Execution

SQLite stores all persistent internal state. The TypeScript interpreter runs every plan by default.
Install the optional DuckDB package to execute table operations in memory.
Both paths use the same plan, schema, and evidence rules. Existing version 1 plans need no migration.

Use [specification 11](docs/specs/11-duckdb.md) with specifications 04 and 07.
Complete S05A and S07A for the DuckDB deliverable. Keep the core installation independent.

## First release

Support UTF-8 text, CSV, JSON, static HTML, and PDF files with a text layer.
Infer fields from labels, tables, and objects. Keep other content in the document tree.
Make the local language model optional. Keep the original file separate from the records.

An operator can supply a schema. An operator can also supply an example result.
The engine can then propose a plan. The operator controls the plans that enter the registry.

| Document | Deliverable |
|---|---|
| [01 Runtime](docs/specs/01-runtime.md) | Bun package and module boundaries |
| [02 UbiquiIR](docs/specs/02-document.md) | Document structure and source locations |
| [03 Input](docs/specs/03-input.md) | Five file readers and format checks |
| [04 UbiquiQL](docs/specs/04-plans.md) | Plan syntax, compiler, and interpreter |
| [05 Discovery](docs/specs/05-discovery.md) | Schema discovery, examples, and local model |
| [06 Registry](docs/specs/06-registry.md) | Plan selection, checks, and recovery |
| [07 Interface](docs/specs/07-interface.md) | TypeScript functions, commands, and errors |
| [08 Protection](docs/specs/08-protection.md) | Limits, isolation, and data control |
| [09 Verification](docs/specs/09-verification.md) | Test cases and performance limits |
| [10 Extensions](docs/specs/10-extensions.md) | Further formats and release conditions |
| [11 DuckDB](docs/specs/11-duckdb.md) | Execution rules, SQL generation, and process controls |

## Example operation

Use the repository root as the current directory. Run these commands after sprint S07.

```sh
bun run ubiquidb discover fixtures/orders.csv > candidate.json
bun run ubiquidb extract fixtures/orders.csv --plan candidate.json
bun run ubiquidb register candidate.json --sample fixtures/orders.csv --db plans.db
bun run ubiquidb extract fixtures/repeat.csv --db plans.db
```

The last command must use the stored plan. The first record must contain order number `0009`.
The result must show the source of that number. No command needs a network connection.

After S07A, install the optional package as specified in DB1. Repeat the extraction with the same SQLite registry.

```sh
bun run ubiquidb extract fixtures/repeat.csv --db plans.db --backend duckdb
```

Check that the result contains the same plan ID, records, and evidence. The backend field must contain duckdb.
Omit --backend to use the TypeScript interpreter. A request for DuckDB must fail if the package is absent.

## TypeScript example

Use this example in a Bun project with the UbiquiDB package and the sample files.

```ts
import { discover, extract, parse } from "ubiquidb"
import type { UbiquiIRDocumentV1, UbiquiQLPlanV1 } from "ubiquidb"

const sample = "fixtures/orders.csv"
const document: UbiquiIRDocumentV1 = await parse(sample)
const plan: UbiquiQLPlanV1 = await discover(sample)
const result = await extract("fixtures/repeat.csv", { plan })
console.log(document.source.format, result.records)
```

## Release sequence

| Milestone | Result |
|---|---|
| M1 | Build UbiquiIR documents and locate the original data. |
| M2 | Discover fields and execute a UbiquiQL plan. |
| M3 | Select a stored plan and detect changes. |
| M4 | Check the core, model, and DuckDB packages separately. |
| M5 and M6 | Add document and media adapters. Repeat the backend tests. |

See the [sprint instructions](docs/sprints.md) and [release checks](docs/milestones.md).
See the [reference list](docs/references.md) for external specifications.

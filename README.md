# UbiquiDB

UbiquiDB is a local data extraction engine for TypeScript and Bun. It turns files into structured records and traces each value back to its source.

**Project status:** This repository contains the specifications and example data. The library and command-line tool are not yet implemented.

## One plan for recurring files

Suppose a supplier sends a new order file every day. You need to preserve leading zeros in order IDs, convert quantities to integers, and check dates.

UbiquiDB lets you define those rules once in a reusable extraction plan. You can inspect the plan before you approve it. When a file arrives with different headers, UbiquiDB detects the change before it applies the stored rules.

The [sample order file](fixtures/repeat.csv) contains one order.

```csv
Order ID,Qty,Date
0009,4,2026-01-17
```

The [order plan](fixtures/orders.plan.json) specifies how to read each field. These are the [expected records](fixtures/repeat.expected.json).

```json
[
  {
    "order_id": "0009",
    "qty": 4,
    "date": "2026-01-17"
  }
]
```

The full result also identifies the source of each value. For example, `order_id` comes from row 2, column 1 of the CSV file.

If a quantity contains `two` instead of an integer, UbiquiDB reports the affected record and field. It keeps the valid records and marks the result as partial. See the [invalid quantity example](fixtures/bad-row.csv).

## How UbiquiDB works

1. **Read the file.** UbiquiDB converts it into a [UbiquiIR document](docs/specs/02-document.md). Each value retains its location in the original file.
2. **Choose the rules.** UbiquiDB can infer a [UbiquiQL plan](docs/specs/04-plans.md) from a sample, a supplied schema, or example records. A plan is a JSON file that you can read and edit.
3. **Check the records.** UbiquiDB applies the plan and checks each record against the schema. It reports invalid values and lists source data that the plan did not use.
4. **Reuse approved plans.** A local [SQLite registry](docs/specs/06-registry.md) stores approved plans and their revisions. UbiquiDB selects a plan when the file structure matches.

The first release targets UTF-8 text, CSV, JSON, static HTML, and PDFs with a text layer. See [input formats](docs/specs/03-input.md) for details.

## Planned TypeScript API

This example uses [the first order file](fixtures/orders.csv) to discover a plan. It applies the plan to a second file with the same columns.

```ts
import { discover, extract, parse } from "ubiquidb"
import type { UbiquiIRDocumentV1, UbiquiQLPlanV1 } from "ubiquidb"

const sample = "fixtures/orders.csv"
const document: UbiquiIRDocumentV1 = await parse(sample)
const plan: UbiquiQLPlanV1 = await discover(sample)
const result = await extract("fixtures/repeat.csv", { plan })

console.log(document.source.format, result.records)
```

## Planned command-line interface

Create a candidate plan and check its output.

```sh
bun run ubiquidb discover fixtures/orders.csv > candidate.json
bun run ubiquidb extract fixtures/orders.csv --plan candidate.json
```

After you review the plan, register it and process the next file.

```sh
bun run ubiquidb register candidate.json --sample fixtures/orders.csv --db plans.db
bun run ubiquidb extract fixtures/repeat.csv --db plans.db
```

See the [interface reference](docs/specs/07-interface.md) for options, result fields, and exit codes.

## Offline execution

The default TypeScript interpreter runs plans in Bun. An optional local language model can help [discover a plan](docs/specs/05-discovery.md) for an unfamiliar layout. Reusing an approved plan requires no model call.

The optional [DuckDB backend](docs/specs/11-duckdb.md) runs eligible table operations in memory. SQLite continues to store the plans. Both backends use the same validation and source references.

## License

[MIT](LICENSE)

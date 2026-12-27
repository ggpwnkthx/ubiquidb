# UbiquiDB

UbiquiDB is a local data extraction engine for TypeScript and Bun. It turns files into structured records and traces each value back to its source.

**Project status:** This repository contains the specifications and example data. The library and command-line tool are not yet implemented.

## From a field note to a maintenance record

A technician sends this [note](fixtures/repair.txt) after a freezer alarm. The dispatcher needs a follow-up date and the original observations for the next shift.

```text
The freezer was warm again when I arrived. The alarm had stopped on its own.

Site: North Market
I found ice around the fan and cleared it. The fan started turning again.

Work order: 00482
The display read -18 °C, but my probe still read -11 °C.

Recheck: 2026-01-18
Leave the ticket open until the morning crew checks both readings.
```

A [UbiquiQL plan](fixtures/repair.plan.json) reads the three labeled values and collects the other lines in order. Here is the [expected record](fixtures/repair.expected.json) in the result’s `records` array.

```json
[
  {
    "ticket": "00482",
    "site": "North Market",
    "recheck": "2026-01-18",
    "notes": [
      { "text": "The freezer was warm again when I arrived. The alarm had stopped on its own." },
      { "text": "I found ice around the fan and cleared it. The fan started turning again." },
      { "text": "The display read -18 °C, but my probe still read -11 °C." },
      { "text": "Leave the ticket open until the morning crew checks both readings." }
    ]
  }
]
```

The dispatcher can use `recheck` to schedule a visit. The next technician can trace each observation to the original text. Both temperatures stay in the record, and the plan makes no assumption about which reading is correct.

The plan uses one rule for the free-form notes. It finds each paragraph and copies its text into a separate entry.

```json
["map", ["find", "paragraph"], { "text": ["text"] }]
```

For this [text reader](docs/specs/03-input.md), each nonempty line without a label is a paragraph. A line such as `Recheck: 2026-01-18` supplies a field. If the technician writes “check again tomorrow” in a sentence, the plan keeps that sentence as a note. It cannot infer the required date.

## How UbiquiDB works

1. **Read the file.** UbiquiDB converts it into a [UbiquiIR document](docs/specs/02-document.md). Each value retains its location in the original file.
2. **Choose the rules.** UbiquiDB can infer a [UbiquiQL plan](docs/specs/04-plans.md) from a sample, a supplied schema, or example records. A plan is a JSON file that you can read and edit.
3. **Check the records.** UbiquiDB applies the plan and checks each record against the schema. It reports invalid values and lists source data that the plan did not use.
4. **Reuse approved plans.** A local [SQLite registry](docs/specs/06-registry.md) stores approved plans and their revisions. UbiquiDB selects a plan when the file structure matches.

The first release targets UTF-8 text, CSV, JSON, static HTML, and PDFs with a text layer. See [input formats](docs/specs/03-input.md) for details.

## Planned TypeScript API

Use the same plan for other field notes with these labels. The observations can change in length and order.

```ts
import { extract, parse } from "ubiquidb"
import type { UbiquiIRDocumentV1, UbiquiQLPlanV1 } from "ubiquidb"

const input = "fixtures/repair.txt"
const plan: UbiquiQLPlanV1 = await Bun.file("fixtures/repair.plan.json").json()
const document: UbiquiIRDocumentV1 = await parse(input)
const result = await extract(input, { plan })

console.log(result.records)
console.log(result.evidence, document.source)
```

## Planned command-line interface

Apply the same plan from the repository root.

```sh
bun run ubiquidb extract fixtures/repair.txt --plan fixtures/repair.plan.json
```

To inspect the source locations and see which lines became paragraphs, run the parser separately.

```sh
bun run ubiquidb parse fixtures/repair.txt
```

See the [interface reference](docs/specs/07-interface.md) for options, result fields, and exit codes.

## Offline execution

The default TypeScript interpreter runs plans in Bun. An optional local language model can help [discover a plan](docs/specs/05-discovery.md) for an unfamiliar layout. Reusing an approved plan requires no model call.

The optional [DuckDB backend](docs/specs/11-duckdb.md) runs eligible table operations in memory. SQLite continues to store the plans. Both backends use the same validation and source references.

## License

[MIT](LICENSE)

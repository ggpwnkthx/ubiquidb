# UbiquiDB

UbiquiDB is a local extraction engine for TypeScript and Bun. It is designed to turn ordinary writing into typed records, even when you do not know the field names in advance.

**Status** — This repository contains specifications and test data. The examples show the planned interface and expected results. The engine is not yet implemented.

## From a paragraph to a record

Suppose a technician sends this [message](fixtures/prose/service.txt).

> At North Market, Maya Chen replaced the fan motor in the freezer. The estimate was $450, but the shop charged only $320.

There are no headings, labels, or table columns. You supply the text and a local model. UbiquiDB identifies the repair, proposes field names and types, and extracts the values.

One valid result for `records` is shown below.

```json
[
  {
    "technician": "Maya Chen",
    "site": "North Market",
    "equipment": "freezer",
    "part": "fan motor",
    "amount_charged": 320
  }
]
```

The distinction between the two prices matters. The shop estimated $450 and charged $320. A rule that takes the first number would give the wrong answer.

The [expected result](fixtures/prose/service.expected.json) includes the source location of every value. The digits `320` start at byte 116 and end just before byte 119. You can inspect the surrounding sentence to check what they mean.

## Try a different subject

> Rina delivered 12 blankets to West Hall. Later, Omar took 8 coats to Pine House. Nobody delivered the 4 tents.

Here the useful fields change. The [expected records](fixtures/prose/deliveries.expected.json) describe two deliveries.

| Courier | Destination | Item | Quantity |
|---|---|---|---:|
| Rina | West Hall | blankets | 12 |
| Omar | Pine House | coats | 8 |

The tents have no delivery record. The last sentence says nobody delivered them. If two statements conflict, UbiquiDB must flag the conflict instead of choosing a value without evidence.

See the [prose fixtures](fixtures/README.md#unlabeled-prose) for corrections, cancellations, and conflicting reports.

## Planned TypeScript API

The first call needs no schema, list of entities, example result, or extraction plan. Set `UBIQUIDB_MODEL` to the path of a compatible local worker.

```ts
import { extract } from "ubiquidb"

const model = Bun.env.UBIQUIDB_MODEL
if (!model) throw new Error("Set UBIQUIDB_MODEL to the local worker path")

const result = await extract("fixtures/prose/service.txt", { model })
console.log(result.schema, result.records, result.evidence, result.warnings)
```

To process similar messages, save the field definitions and use them on [another technician’s report](fixtures/prose/retelling.txt). The model reads the new wording and finds new values.

```sh
bun run ubiquidb discover fixtures/prose/service.txt --model "$UBIQUIDB_MODEL" > repair-plan.json
bun run ubiquidb extract fixtures/prose/retelling.txt --plan repair-plan.json --model "$UBIQUIDB_MODEL"
```

See the [example plan](fixtures/prose/service.plan.json) and the [command reference](docs/specs/07-interface.md).

## How it works

- **[UbiquiIR](docs/specs/02-document.md)** preserves the source text and the location of each passage.
- **[UbiquiQL](docs/specs/04-plans.md)** describes the fields to extract. A prose plan describes each field’s meaning. A table plan can select a column directly.
- **[Local inference](docs/specs/12-prose.md)** proposes fields and identifies supporting text. UbiquiDB checks the source references and types. A matching quote alone cannot prove that the model interpreted it correctly.

The first release targets English prose in UTF-8 text files. The [other readers](docs/specs/03-input.md) cover labeled text, CSV, JSON, static HTML, and PDFs with a text layer.

The TypeScript interpreter can process structured files without a model. SQLite stores approved structural plans. The optional [DuckDB backend](docs/specs/11-duckdb.md) handles eligible tables. Prose extraction runs locally and requires a model for each new passage.

## License

[MIT](LICENSE)

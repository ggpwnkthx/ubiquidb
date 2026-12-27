# UbiquiDB terms and writing rules

Use ASD-STE100 Issue 9 for project instructions. Use the same technical name for the same item.

| Technical name | Meaning |
|---|---|
| Adapter | Module that reads one type of input |
| Anchor | Location of data in a source file |
| Backend | Component that executes the operations in a plan |
| Native backend | TypeScript interpreter that runs in Bun |
| DuckDB backend | Optional process that executes table operations in memory |
| Candidate | Plan that has no approval for automatic use |
| Document | UbiquiIR tree of ordered nodes with additional links |
| Evidence | Source references for an output value |
| Fingerprint | Digest of the structure of a document |
| Fixture | Fixed input or expected result for a test |
| Model | Local language model that can propose a plan |
| Node | One item in a document |
| Operator | Person who controls the software |
| Operation | One instruction in a plan |
| Plan | UbiquiQL instructions for one extraction task |
| Registry | Local database of approved plans |
| Schema | Specification of the fields and types in one record |
| Scope | Node that an operation uses as its starting point |
| Sprint | Group of work items with a completion test |
| UbiquiDB | Local software that extracts records from files |
| UbiquiIR | Intermediate representation of a source document |
| UbiquiQL | Language that specifies how to extract records from UbiquiIR documents |

Use the imperative form for instructions. Give one instruction in each step.
Use a maximum of 20 words for a procedural sentence. Use a maximum of 25 words for a descriptive sentence.
Keep code, literal data, and interface names unchanged.
Use “must” for a requirement. Use “can” for a capability or a possibility.
Check technical names and verbs against the project vocabulary and the STE dictionary before publication.

## Natural language terms

| Term | Meaning |
|---|---|
| Prose | Ordinary writing without a required field layout |
| Role | Description of what a field means in a record |
| Event | One occurrence or subject that a record describes |
| Candidate quote | Exact source text that can support a proposed value |
| Semantic plan | UbiquiQL plan that selects events and reads facts by meaning |
| Open discovery | Inference with no supplied schema, examples, or target fields |

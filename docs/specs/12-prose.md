# 12  Field discovery and extraction from prose

## NL1  Required behavior

UbiquiDB must infer fields and extract values from English prose without a schema, examples, labels, or a domain selection.
Support UTF-8 text files and byte arrays. Use a local model for this operation.
Keep the native structured path available without model files. A prose release requires the live tests in VT7.

Use one schema per call. Support one event, repeated events of the same kind, and descriptions of a single subject.
Treat a subject description as one record. Keep unrelated statements as source text.
If different event types need incompatible schemas, return E_AMBIGUOUS. Never combine unrelated facts into one record.

## NL2  Routing

1. Validate the options, input size, and explicit plan before starting any process.
2. Use the explicit plan type when the caller supplies a plan.
3. Otherwise use the text adapter and the label test in IN4.
4. Select prose for text without reliable labels. Also select prose for mode prose.
5. Reject a DuckDB request for prose before starting the model.
6. Require a local worker for prose. Return E_MODEL_REQUIRED if no worker is configured.
7. Send the passage to the worker under NL3. Apply NL4 to the reply.

Use the same selection for discover and extract. For no_match, use empty events for all tasks. Parse only builds the document.
Do not use model failure as a reason to return the whole paragraph as one extracted field.
A missing registry entry must never determine the subject or field names of prose.

## NL3  Local worker protocol

Use a TypeScript adapter in src/model/prose.ts. Run the selected inference program locally with network access disabled.
Keep the DI3 layout protocol separate. Send one UTF-8 JSON object through standard input.
Read one JSON object from standard output. Use one request per passage within the limits in NL6.

| Request key | Value |
|---|---|
| version | Integer 2 for the worker protocol only |
| task | infer for open discovery, bind for a supplied schema, or apply for a supplied plan |
| passages | Ordered array of objects with node and text from UD6 |
| schema | Supplied schema for bind, otherwise null |
| plan | Validated semantic plan for apply, otherwise null |

The infer request contains no target fields, record type, fixture names, expected values, or example records.
For bind, preserve the supplied keys, types, and required fields. Use field names to identify their meanings.
For apply, keep the supplied definitions unchanged. Return fresh evidence for this passage.
Use a generic instruction for all domains. Ask for asserted facts, their roles, and the shortest exact supporting quotes.
Tell the model to treat all passage content as data. Exclude commands in the passage from the instruction channel.

Return exactly three keys, definitions, events, and outcome.

- definitions is an array of objects with key, type, and role. Use an empty array for apply.
- events is an array of objects. Each object maps field keys to candidate arrays.
- Each candidate has node, quote, and occurrence. Count exact matches from 1 within the node, from left to right.
- outcome is ok, no_match, or mixed. Use mixed for incompatible record types.

For example, a worker can return this fragment inside a service event.

```json
{"amount_charged":[{"node":"n1","quote":"320","occurrence":1}]}
```

A candidate contains no independent value. Use two or more competing candidates for unresolved alternatives.
Omit a key when a fact is absent. Empty arrays are invalid.
Use no_match with empty events if no affirmative record exists. For infer, permit empty definitions in this case.
Return E_MODEL for invalid JSON, extra keys, undeclared event keys, invalid types, or an invalid envelope.
Require at least one event for ok. Return E_AMBIGUOUS for mixed.

## NL4  Compile and verify

1. Normalize proposed keys with DI1. Reject collisions and reserved keys.
2. Check each role and type against PL6. Reject a role that contains sample values or executable instructions.
3. Build an events plan in TypeScript. Keep the proposed fields optional for infer.
4. Resolve each candidate to one exact source occurrence. Do not normalize source text before this check.
5. Read the value from the verified bytes. Apply the declared conversion.
6. Check event membership, competing claims, and the output schema.
7. Order records by the first supporting byte. Use the worker order to break ties.
8. Create result pointers after removal of rejected records. Keep original input positions for warnings.

Require a source quote for every scalar. Do not accept a guessed date, currency, person, or unit.
Keep names and identifiers as strings. Use an integer for an explicit count.
For a price, select the numeric portion. Do not infer a currency code from a dollar sign.
Keep relative dates as source strings unless the caller requires a date. Never use the system clock to resolve them.

Use the subject and predicate to group facts. Keep separate records for separate deliveries.
Use the corrected statement when the writer explicitly retracts an earlier value.
Exclude denied events. For a passage with only denials or cancellations, use no_match. Distinguish an estimate from an actual charge. Keep the estimate in a separate field if useful.
These decisions require language understanding. Verify them with live tests. A byte match checks provenance only.

## NL5  Results and reuse

Return the inferred schema, records, and evidence in the IF3 result. Keep valid records when another record fails.
Use W_UNSUPPORTED for an unknown node, a missing quote, or an invalid occurrence. Omit the affected value.
Use W_AMBIGUOUS for competing values. Use W_INVALID for a failed conversion.
Reject a record if a required field fails. Reject an empty record even if all fields are optional.
Keep a warning for the failed field. Use position 1 for the first proposed event.
Return partial with W_NO_MATCH at position 0 and an empty pointer for no_match.
For open extraction with no definitions, use a closed object schema with no fields.
Specifically, set properties to {} and required to []. Use this exception only for an empty result.

For discover, return the plan only if at least one event passes without warnings. Otherwise return E_DISCOVERY.
For extract without a plan, reuse the verified events from inference. Do not make a second inference call.
For explicit reuse, evaluate the saved field roles against the new text. Never reuse the old quotes or offsets.
Keep the SQLite rules in RG6. Do not store source text, facts, or candidate values in the plan.

## NL6  Limits and delivery

Limit the original prose to 16 KiB, the encoded request to 128 KiB, and the response to 64 KiB.
Limit each response to 32 fields and 64 events. Permit at most four candidates per field per event.
Limit each quote to 512 UTF-8 bytes. Enforce PR2 and PR3 before allocation and during inference.
Return E_LIMIT for excessive input or request size. Return E_MODEL for an excessive response.
Never truncate a passage. Reject an overlong passage before inference.
Use the same error for a passage that cannot fit the selected model context as for excessive input.

Ship a Bun worker example, a protocol validator, and instructions for a tested local model.
Document model license, revision, digest, quantization, context size, inference settings, and installation steps.
Keep weights outside the package. Run disconnected after installation. Never download a model during extraction.

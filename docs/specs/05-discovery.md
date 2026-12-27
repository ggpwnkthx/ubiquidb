# 05  Schema and UbiquiQL plan discovery

## DI1  Deterministic discovery

Use the UbiquiIR document as input. Return a UbiquiQL plan to UbiquiDB.

1. Calculate the fingerprint as specified in [06](06-registry.md).
2. Examine the first 32 records and the last 8 records.
3. Remove repeated sample positions.
4. Select the first applicable rule in the table.
5. Construct a schema and a plan.
6. Execute the plan on the complete input.
7. Return a candidate only if all records pass.

| Source structure | Selection | Field expression |
|---|---|---|
| One regular table | rows with the first header | column with the original header |
| One JSON array of flat objects | items | field with the original key |
| One flat object or unique text labels | root | field with the original label |
| Other structure | No automatic selection | Return E_DISCOVERY with the available node kinds. |

Normalize labels with Unicode NFKC. Trim outer spaces. Replace each run of spaces with one space.
Use lowercase without locale rules. For output keys, replace runs of nonletter and nondigit characters with one underscore.
Remove outer underscores. Reject empty keys, collisions, and reserved keys.
Preserve original names in field expressions. Use source order for fields.

Use required fields when every sample contains the field. Use optional fields for other keys in the sample.
Preserve native JSON types. Permit null with one other type. Reject incompatible combinations.
Keep text as a string unless every sample passes the same conversion.
Convert valid ISO calendar dates with date. Convert canonical integers with integer.
Keep identifiers, codes, postal codes, and numbers with leading zeros as strings.
Treat the final key components id, code, zip, and number as identifiers.
If a later row fails a conversion, retry once with that column as a string.
Reject differences in structure that cause data loss. Do not drop a new field silently.

## DI2  Supplied schema and examples

Use the supplied schema without changes. Match normalized output keys first. Use the supplied property types for conversions. Reject unsupported conversions with E_DISCOVERY.
For learn, require a nonempty array of expected records in source order.
Infer the schema from those records. Require equal input and output record counts.
Test each source column or property with identity, trim, integer, and date in that order.
Keep the first successful conversion for each source. Compare every example value by type and value.
Use a mapping only if one source matches each requested field.
Return E_AMBIGUOUS for multiple sources. Return E_DISCOVERY for no source.
Do not insert example values as constants. Use a separate approval sample for an example plan. The operator selects this sample.

## DI3  Optional model for structured layouts

Use a local executable that the operator selects with --model.
Use an argument array without a shell. Use one UTF-8 JSON request and one JSON response per process.
The request has version 1, format, fingerprint, labels, kinds, samples, targetSchema, and allowedOps.
Use null for an absent targetSchema. Include at most three sample records and 80 characters per value.
Limit the request to 8192 bytes. Remove samples first if the request exceeds this limit.
Never send file paths, environment secrets, or registry contents to the model.

For structural plans, use the model only after E_DISCOVERY. Do not use it after an input, protection, or ambiguity error.
Require one plan in the response. Reject extra text, unknown operations, and changes to a supplied schema.
Check the format and fingerprint. Apply the same compiler and complete input tests as for other plans.
Return E_MODEL on failure. Do not retry. Do not register a model response automatically.

Supply a TypeScript example process for a local inference program in examples/model/.
Document the program version, model file digest, license, and launch arguments.
Keep model weights outside the package. Supply a fixed response process for automated tests.
Test a real local model separately. Record a missing model as an incomplete model test.

## DI4  Plan independence

Use the native backend to check proposed plans and example mappings.
Use the requested backend for final extraction after discovery.
Do not give the model access to a database or a SQL interface.
Reject backend instructions in model output with E_MODEL.

## DI5  Discovery without labels

Route prose to [specification 12](12-prose.md) before DI1 sampling and the DI3 fallback.
Send the complete passage. Do not supply fixed field names or a list of entity types.
Infer the subject, number of records, field roles, types, and evidence in one response.
Use infer for a request without a schema. Use bind for discover with a supplied flat schema.
Reject unsupported supplied types with E_PLAN. Preserve the supplied required list.
Do not apply DI1 sample frequency rules to semantic fields.
Keep learn for structural examples. Return E_DISCOVERY for learn on unlabeled prose.

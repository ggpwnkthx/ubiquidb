# 04  UbiquiQL extraction language

## PL1  Plan format

Define the UbiquiQLPlanV1 type in src/plan/. Use schemas/ubiquiql.v1.json for validation.
UbiquiDB evaluates each UbiquiQL plan against one UbiquiIR document.
Use JSON as the only plan syntax in version 1. See the [complete plan](../../fixtures/orders.plan.json).
Require version, format, fingerprint, schema, select, and fields. Reject other keys.
Use the integer 1 for version. Use a lowercase SHA-256 digest for fingerprint.
Allow a null fingerprint for manual plans and PL6 semantic plans. Never register a null fingerprint.

Use JSON Schema 2020-12 for one record. Require an object schema with properties and required. Set additionalProperties to false.
Permit string, boolean, integer, number, and null as scalar types. Permit a union of one scalar type and null.
Permit one level of arrays of closed objects with scalar properties.
Allow the date format on strings. Reject all other schema features in version 1.
Use one field expression per property. Check that all required names exist.

## PL2  Structural expressions

An expression is a JSON array. Its first item is the operation name.
The remaining items are arguments in the specified order. S means a sequence of nodes.
V means a scalar value. E means an expression. K means a literal string.

| Expression | Result | Rule |
|---|---|---|
| ["root"] | S | Return the document root once. |
| ["find", K] | S | Select descendants of kind K in source order. |
| ["rows", K] | S | Select data rows from the only table with header K. |
| ["items"] | S | Select children of the root JSON array. |
| ["field", K] | V | Read the only matching scalar property in the scope. |
| ["column", K] | V | Read the matching cell in the current row. |
| ["text"] | V | Read the scalar value of the current node. |
| ["trim", E] | V | Remove outer spaces from a string. |
| ["integer", E] | V | Convert a signed base-ten integer. |
| ["date", E] | V | Check a calendar date in YYYY-MM-DD format. |
| ["firstValid", E, E, ...] | V | Return the first valid scalar. |
| ["map", E, fields] | array | Evaluate fields once per selected node. |

Use S for select. Use V or an array for each field. Use S for the first argument of map.
Start select at the root. Set the scope to each selected node for the record expressions.
For field, examine direct properties of an object. At the root, include properties under pages or the single JSON object.
Exclude nested objects. Use exact normalized labels for field, rows, and column.
For rows, search only inside the scope. Do not include table headers.
Do not change the outer scope after map. Do not permit nested map operations.

## PL3  Compiler

1. Check the input size before JSON decoding.
2. Check the plan against schemas/ubiquiql.v1.json.
3. Check each operation name, argument count, scope, and result type.
4. Check the schema against the field names.
5. Check the limits in [08](08-protection.md).
6. Produce an immutable instruction tree.

Return E_PLAN before execution for any invalid instruction. Use E_LIMIT for a resource limit. Include the JSON Pointer of the first error.
Use a fixed table of functions. Never generate TypeScript or JavaScript from plan data. Use only the SQL templates in DB4 for DuckDB.

## PL4  Execution

Keep missing, invalid, ambiguous, and explicit null separate.
Return missing for no matching property. Return ambiguous for more than one match.
Reject fractions, exponents, and unsafe integers in integer. Permit an integer value without conversion.
Reject impossible dates. Do not infer a time zone or a currency.

Evaluate firstValid from left to right. Skip missing and invalid values only.
Stop on ambiguity. Accept null only if the schema permits null.
Keep evidence only for the selected branch. Apply schema validation after evaluation.

Omit a missing optional field. Reject a record with a missing required field or another field error.
Reject the entire parent record if a child record fails.
Keep valid records in source order. Report the input position of each rejected record.
Return W_NO_MATCH for an empty selection. Do not report an empty selection as a successful extraction.

## PL5  Backend contract

Compile one instruction tree before backend selection. Keep the native interpreter as the reference for all operations.
Apply [DB2 to DB5](11-duckdb.md) to a DuckDB request.
Reject backend names, database paths, and SQL instructions inside a plan. Use E_PLAN.
Keep the version 1 expression list unchanged.

For string input, integer accepts only the pattern `^[+-]?[0-9]+$` over the entire string.
Use the inclusive range from -9007199254740991 to 9007199254740991. Convert negative zero to zero.
For date, use four-digit years from 0001 to 9999 and Gregorian leap years. Return the original valid date string.
For trim, use the ECMAScript String.prototype.trim rules.
Order field warnings by input position and then by plan field order.

## PL6  Semantic plans

Add the following paired operations to UbiquiQLPlanV1. Update schemas/ubiquiql.v1.json with a separate closed branch.
Keep existing structural plans valid. See the [service plan](../../fixtures/prose/service.plan.json).

| Expression | Scope | Result |
|---|---|---|
| ["events"] | Root of a text document | Ordered sequence of inferred event scopes |
| ["fact", role] | One event | Scalar from the supported quote for this field |

Require format text and fingerprint null. Use events only as the complete select expression.
Require exactly one fact expression per schema property. Reject every other expression in this branch.
Use a nonempty role description of at most 160 characters. Treat it as data.
Use a closed flat schema with 1 to 32 fields. Permit string, integer, and number. Permit date on a string.
For number, accept a finite base-ten decimal with an optional minus sign and optional fractional digits.
Reject exponent notation and unsafe integral values. Apply PL5 for integer and date.
Use [NL3 to NL5](12-prose.md) for evaluation and partial results. Charge one selection and each evaluated field to PR2.
Compile once per plan. Resolve all facts together in one local call per passage.
Return E_PLAN for a mixed structural and semantic tree. Preserve PL4 for structural plans.

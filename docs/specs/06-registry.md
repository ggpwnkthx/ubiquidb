# 06  UbiquiDB plan registry

## RG1  Fingerprint

Use the UbiquiIR structure to select an approved UbiquiQL plan from SQLite.
Construct the following array. Use JSON.stringify without extra spaces. Hash its UTF-8 bytes with SHA-256.

```text
[1, format, adapter, shape]
```

Use the adapter name with its exact version. Use csv@1 for the first CSV adapter.
For one table, use ["table", normalizedHeaders] as shape. Keep header order.
For multiple tables, use ["tables", headerLists]. Keep all normalized header lists in document order.
For a flat object, use ["object", sortedNormalizedKeys].
For a flat array, use ["items", sortedDistinctKeySets]. Sort key sets by their JSON text.
For text and PDF, use ["labels", orderedNormalizedLabels].
Use UTF-16 code unit order for sorting. Exclude scalar values, row counts, and file paths.
Disable automatic reuse for other shapes. Reject registration for an unsupported shape.

## RG2  Storage

Use bun:sqlite. Set PRAGMA user_version to 1 for the first database.
Use foreign keys and parameterized statements. Keep the following tables.

| Table | Columns and constraints |
|---|---|
| plans | id TEXT primary key, fingerprint TEXT, revision INTEGER, body TEXT, state TEXT, created_utc TEXT |
| checks | plan_id TEXT references plans, sample_digest TEXT, passed INTEGER, rejected INTEGER, checked_utc TEXT |
| events | seq INTEGER primary key, plan_id TEXT references plans, action TEXT, at_utc TEXT |

Require all columns. Use a unique pair of fingerprint and revision.
Use a partial unique index for one active plan per fingerprint.
Use active and retired as states. Use the SHA-256 digest of the compact plan JSON as id. Use JSON.stringify and UTF-8 for this calculation.
Preserve plan key order in storage. Check the digest and compile the plan again on read.
Store no sample text, output records, or model prompts.

## RG3  Approval and replacement

1. Read the candidate and the approval sample.
2. Compare the format and fingerprint.
3. Execute the plan on the sample.
4. Require at least one record and no warnings or rejected records.
5. Start an immediate transaction.
6. Check the current active plan ID.
7. Retire the previous revision only if the operator supplies its ID with --replace.
8. Insert the new revision, check result, and event.
9. Commit the transaction.

Treat a repeated active ID as success. Return E_CONFLICT for an unexpected active ID.
For rollback, repeat the sample checks on the retired plan. Restore its state in one transaction.
Keep the old revision number. Record the rollback event. Cancel the transaction on any write error.

## RG4  Selection

Use an explicit plan before a registry search. Reject a different non-null fingerprint with E_MISMATCH.
Search for an exact active fingerprint only. Check all records on every use.
On a registry miss, start discovery. Never save the new plan during extraction.
On a registry hit with field errors, return a partial result. Keep the current revision unchanged.
Do not run the model on a hit. Return E_DB for damaged data or an unknown database version.

## RG5  State ownership

Use SQLite for plans, revisions, approval checks, events, and database migrations.
Keep the version 1 database schema. Use the same SQLite file for both execution paths.
Use the native interpreter for approval and rollback checks.
Resolve the plan in the core before starting the optional worker.
Keep the backend choice outside the fingerprint, plan body, and ID.
Do not store generated SQL, source rows, or backend settings in SQLite.

Open an existing registry for extraction in read-only mode. Return E_IO for a missing registry.
Create a database only during registration. Close the read transaction before execution.
Never give the DuckDB process a registry path or an open database handle.

## RG6  Prose plans

Apply RG1 to RG5 to structural plans. Never identify a prose format by an empty label list.
Bypass registry lookup and writes for prose, even if the caller supplies a database option.
Use a null fingerprint and a null planId. Reject semantic registration with E_PLAN before any write.
Use discover to export a plan. Use --plan and --model for explicit reuse.
Evaluate the current text on every call. Do not persist model answers or quotes.

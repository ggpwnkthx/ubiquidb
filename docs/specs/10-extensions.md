# 10  UbiquiDB format extensions

Start this work after M4. Keep each adapter in a separate package.
Use the same UbiquiQL interpreter. Route each new anchor type through a versioned UbiquiIR schema.
Keep a reader for version 1. Supply migration tests before any change to the document version.

| Sprint | Deliverable | Completion test |
|---|---|---|
| S09 | XLSX, DOCX, and MIME email readers | Read three files per format. Resolve sheet, paragraph, and attachment locations. Never execute macros. |
| S10 | Local OCR adapter for scans and images | Read ten labeled images. Match at least 90 of 100 labels. Return a box for each match. |
| S11 | Audio transcript and video frame adapters | Locate five spoken phrases and five frame labels within one second of the reference times. |
| S12 | Plan correction and format migration | Apply one correction to ten samples. Preserve all previously valid values. Restore the previous plan. |

For S09, limit archive expansion to 64 MiB and nesting to two levels.
Reject absolute paths and parent directory references in archive entries.
For S10, retain the page image reference and OCR confidence. Mark uncertain text for review.
For S11, use integer milliseconds. Store image coordinates relative to the source frame.
For S12, require explicit approval before a correction changes the active revision.

Release M5 after S09 and S10. Release M6 after S11 and S12.
Repeat the M4 regression tests for each release. Publish separate size and time measurements for each adapter.

## EX1  Backend regression tests

Repeat VT3 with each new adapter release. Keep new formats on the native backend until DB3 explicitly permits them.
Require E_BACKEND_UNSUPPORTED for explicit DuckDB requests on these formats.
Use the same SQLite database before and after the adapter installation. Check all active plan IDs.

## EX2  Prose regression

Keep the English plain text tests in every later release. Run VT7 after adapter changes.
For future OCR and transcript extraction, preserve the original page or time anchor with each quote.
Do not claim prose support for an adapter until its evidence tests pass.

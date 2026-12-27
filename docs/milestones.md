# UbiquiDB milestones and release decisions

Use the same commit for each test and its report.
Write a report for each milestone. Keep the command output with the report.
Correct failed requirements before release. Repeat all affected tests after a correction.

| Milestone | Sprints | Required demonstration | Evidence |
|---|---|---|---|
| M1 | S01 to S02 | Convert five formats to UbiquiIR offline. Locate source data after a second read. | V01 to V03 for input, V15, PDF isolation test |
| M2 | S03 to S04 | Discover a UbiquiQL plan. Reproduce the expected records. Learn different field names. | V02 for output, V04 to V07, V10, V16, V17 |
| M3 | S05 | Restart the process. Reuse the plan. Detect changed headers. Restore a retired UbiquiQL plan from SQLite. | V08, V09, V11, V19 |
| M3B | S06B | Infer fields without labels. Resolve values to source bytes. | V34 to V42 and protocol schemas |
| M4 core | S06 to S08 | Install ubiquidb in a clean directory. Use all six commands offline. | V01 to V17, V19 to V22, V25, V26, V33, core limits in VT2 |
| M4 prose | S06B to S08 | Infer records from unseen English prose with a local model. | M3B, V43 to V46, reports/prose.json |
| M4 DuckDB | S05A, S07A, S08 | Execute one stored UbiquiQL plan with both backends. Remove the optional package. | M4 core, DB1, V21 to V32, VT4 |
| M4 layout model | S06 to S08 | Use a real local model on five new layouts. | M4 core, V18, model limits in VT2 |
| M5 | S09 to S10 | Read office files, email, and scans. | M4 regression results and S09 to S10 tests |
| M6 | S11 to S12 | Locate media content. Apply and reverse a correction. | M5 regression results and S11 to S12 tests |

## UbiquiDB M4 release procedure

Require both M4 core and M4 prose for the first UbiquiDB release.
A deterministic test worker can complete M3B. Only live inference can complete M4 prose.
If the real model or independent evaluation is missing, record an incomplete release.
Keep the model files separate. The installed core can still run structural extraction alone.
The DuckDB and layout model decisions remain independent of the prose evaluation.


1. Check the commit ID against the test reports.
2. Check all required results for the core.
3. Check the package size, time, and memory limits.
4. Compare the installed package output with the fixture records.
5. Check the dependency licenses and the package contents.
6. Record the core release decision.
7. Check the prose report against VT7 before release.
8. Check the DuckDB and layout model reports separately.

For DuckDB, require a successful Bun compatibility report and exact results under VT3.
Require the VT4 measurements and separate package digest. Reject a core package that includes a DuckDB binding.
If the DuckDB check fails, withhold the optional archive. Keep the verified core available.
An incomplete layout test does not prevent a DuckDB release.

For the layout model release, require exact records for at least four of the five layouts.
Require an explicit error or a partial result for any other layout. Reject silent incorrect results.
If V18 is incomplete, withhold the layout example. Mark only the layout fallback as experimental.
Do not include weights, sample databases, absolute paths, or test reports in the software package.

## Report template

```text
Milestone
Commit ID
Bun version
SQLite version and schema revision
DuckDB package and engine versions, if applicable
Operating system and CPU
Test IDs and command lines
Expected results
Actual results and exit codes
Measurement file and digest
Open defects and affected requirements
Decision (pass, fail, incomplete)
Package file and digest, if applicable
```

Use the same template for later releases. Add one row per adapter to the measurement report.

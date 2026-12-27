# 01  UbiquiDB runtime and package

## RT1  Build configuration

Set the core package name to `ubiquidb`. Use `ubiquidb` for the package script and the installed command.
Use TypeScript for all project code, tests, and build scripts. Use Bun for execution, package installation, and tests.
Use ES modules. Set the TypeScript target to ES2022. Set module resolution to bundler.
Enable strict mode, noUncheckedIndexedAccess, exactOptionalPropertyTypes, and noEmit.
Install TypeScript and @types/bun as development dependencies.

Select a stable Bun release at the start of S01. Record its exact version in packageManager and the build report.
Commit bun.lock. Use exact dependency versions. Check the license of each dependency.
Run the release tests on Linux x64. Record other platforms separately.

## RT2  Code locations

| Path | Responsibility |
|---|---|
| src/index.ts | Public functions and types |
| src/cli.ts | Arguments, streams, and exit codes |
| src/document/ | UbiquiIR nodes, anchors, indexes, and validation |
| src/adapters/ | Format detection and file readers |
| src/plan/ | UbiquiQL schema checks, compiler, and common validation |
| src/discovery/ | Field selection and example comparison |
| src/model/ | Optional local process |
| src/registry/ | SQLite tables and transactions for all persistent state |
| src/execution/ | Backend selection and the native interpreter |
| packages/duckdb/ | Separate TypeScript package with the Bun worker and DuckDB binding |
| src/service/ | Operation sequence and result construction |
| src/limits/ | Resource counters and cancellation |
| tests/ | Unit tests and command tests |
| bench/ | Input generators and time measurements |

Keep file access in the service and adapters. Give the interpreter read access to the document only.
Pass the registry and the model to the service as separate dependencies.
The document module must have no dependency on the adapters.

## RT3  Package commands

| Command | Required action |
|---|---|
| bun install --frozen-lockfile | Install the recorded dependencies. |
| bun run check | Run tsc --noEmit with the local compiler. |
| bun test | Run unit tests and command tests. |
| bun run ubiquidb | Start src/cli.ts with the remaining arguments. |
| bun run bench | Write measurements to reports/bench.json. |
| bun run build | Build the library and command for Bun in dist/. |
| bun run verify | Run check, tests, build, and packaged command tests in sequence. |

Export dist/index.js and its declarations. Generate declarations with a separate compiler configuration.
Set the package command ubiquidb to dist/cli.js. Include the Bun interpreter line in that file.
Stop each command sequence at the first failure. Keep the model and test data outside the distribution.

## RT4  Optional package

Keep ubiquidb and ubiquidb-duckdb in separate installation directories.
Give each package its own manifest, exact dependency versions, and bun.lock.
Exclude the optional package from core compilation and dependency installation.
Do not import a DuckDB library in the core. Use the worker interface in [11](11-duckdb.md).

Run these additional commands from the repository root after S07A.

| Command | Action |
|---|---|
| bun run build:duckdb | Build the optional package in packages/duckdb/dist/. |
| bun run verify:duckdb | Run the compatibility test and the two installation tests in VT3. |
| bun run bench:duckdb | Write comparative results to reports/duckdb-bench.json. |

Keep bun run verify operational in a clean core installation. Keep the optional tests in the separate package.

## RT5  Prose extraction

Add src/prose/ for routing, field inference, event validation, and evidence resolution.
Keep the worker protocol in src/model/. Keep model dependencies outside the core installation.
Add bun run verify:prose for the disconnected model tests in VT7. Write reports/prose.json.
Run protocol tests with bun test without model weights.

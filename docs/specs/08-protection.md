# 08  UbiquiDB protection and resource limits

## PR1  Input controls

Treat files, samples, and plan data as untrusted input. Read regular files only.
Reject network addresses, device paths, and symbolic links as input.
Use a bounded read for standard input. Check the size again during each read.
Use maps or objects without prototypes for source keys.
Reject __proto__, constructor, and prototype as output keys.
Disable dynamic code, imports from data, external document references, scripts, and network access.

## PR2  Default limits

| Resource | Maximum |
|---|---:|
| Input bytes | 16 MiB |
| PDF pages | 100 |
| Document depth | 64 |
| UbiquiIR nodes | 500,000 |
| UbiquiQL plan or model response | 64 KiB |
| Expression depth | 16 |
| Operations in a plan | 512 |
| Evaluated operations per call | 5,000,000 |
| Data records | 100,000 |
| Serialized result | 64 MiB |
| Core operation time | 30 s |
| Additional model time | 60 s |

One MiB equals 1,048,576 bytes. Check each counter before an allocation or operation.
Count each expression evaluation in each scope. Stop at the first limit violation.
Return E_LIMIT for a core limit. Return E_MODEL for model time or response limits.
Return E_CANCELLED after a cancellation request. Close handles and remove temporary files.
Do not store an incomplete plan. Do not write part of a JSON result.

## PR3  Process controls

Use a separate process for the PDF reader and the optional model.
Use a restricted local account or an operating system sandbox for these processes.
Give the model read access only to its executable, runtime files, and model files.
Give the PDF reader the input bytes through a pipe.
Remove network access from both processes. Do not rely on a prompt for isolation.
On Linux, test the worker profile with a network namespace and restricted file mounts.
Disable the affected adapter with E_LIMIT if the required isolation fails.
Terminate the process group on cancellation or timeout. Check that no child remains.

Create the registry with owner access only. Keep sample data out of logs.
Do not log file names, absolute paths, model output, or field values.
An approved plan can contain sensitive labels. Give the database the same protection as the source.

## PR4  DuckDB process

Apply PR1 and PR2 to the complete extraction call. Include startup and data transfer in the core time limit.
Apply the process controls in PR3 to the optional worker. Restrict access to the runtime, package, and its binding.
Pass table batches through pipes. Do not pass paths, credentials, or source files.
Limit the worker process tree to 512 MiB. Apply the database limits in [DB5](11-duckdb.md).
Return E_LIMIT if the isolation check fails. Stop the worker before returning any fatal error.

## PR5  Prose controls

Use NL6 for the prose message limits. Apply PR3 to the prose worker.
Treat quoted commands and model output as untrusted text. Never execute a proposed operation outside PL6.
Do not include file paths, filenames, fixture names, database data, or secrets from the environment in the request.
Restrict the worker to the model and runtime files. Do not give it access to the source directory.
Do not log passages, candidate values, inferred names, or quotations.
Report aggregate timing, memory, test IDs, and error codes only.

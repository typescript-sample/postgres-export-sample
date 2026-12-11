# Architecture and Runtime Flow

## Architectural shape

This is a single-process, single-purpose export application. The repository contains one executable entry point and one domain-model directory; it does not contain HTTP routes, controllers, a service API, a message consumer, or a migration layer.

The main responsibilities are separated by file and dependency:

| Concern | Current owner |
|---|---|
| Application orchestration | `src/app.ts` |
| Runtime configuration | `src/config.ts` |
| User export model | `src/user/index.ts` |
| PostgreSQL access | `pg` `Pool`, passed to `pg-exporter` |
| Query/export processing | `pg-exporter` `ExportService`, `select`, and `Statement` |
| CSV formatting and file writing | `export-kit` `CSVFormatter`, `createWriteStream`, and `FileWriter` |
| File logging | `logger-core` `createFileLogger` and log writers from `export-kit` |
| Configuration merge | `config-plus` `merge` |

## Runtime flow

```mermaid
flowchart TD
    A[Execute src/app.ts] --> B[dotenv.config]
    B --> C[Merge config, process.env, and environment overrides]
    C --> D[exportData]
    D --> E[Create timestamped info and error log writers]
    E --> F[Create file logger]
    F --> G[Create PostgreSQL Pool]
    G --> H[Create QueryBuilder]
    H --> I[Create CSVFormatter for User]
    I --> J[Create output write stream and FileWriter]
    J --> K[Log export start]
    K --> L[Write configured CSV header]
    L --> M[ExportService.export]
    M --> N[Log exported row count]
    M --> O[Catch and log export error]
    N --> P[Finally: close pool and log writers]
    O --> P
```

`exportData()` is called at module scope at the end of `src/app.ts`. This means the module is not safe to import as a passive helper: importing it starts the workflow.

## Query construction

`QueryBuilder` is declared in `src/app.ts`:

- Its constructor binds `this.build` to the instance.
- `build(cxt?: any)` returns a resolved `Promise<Statement>`.
- The statement's query is created by `select("export_users", userSchema)`.
- The current method does not read or use `cxt`.

The selection model is imported from `src/user/index.ts`. No application-level `WHERE`, `ORDER BY`, user-supplied filter, or table-selection logic is visible in the current source. Do not invent the internal SQL or the `Statement` contract; inspect the installed `pg-exporter` package before extending query behavior.

## Export construction

`exportData()` creates these objects:

1. A `Pool` from `pg`, configured with `cfg.db`.
2. A `CSVFormatter<User>` using `userSchema` and a comma separator.
3. An output write stream for the configured directory and timestamped filename.
4. A `FileWriter` wrapping that stream.
5. An `ExportService<User>` constructed with the pool, filename, query builder, formatter, writer, user model, `logger.info`, and the numeric argument `10000`.

The application writes `cfg.file.header` before invoking `exporter.export()`. The returned number is logged as the total exported count.

The source shows that `10000` is passed as the final `ExportService` argument, but it does not include the third-party constructor definition. Verify the library contract before describing or changing the exact meaning of that argument.

## Resource and error handling

- The export body is inside `try`/`catch`/`finally`.
- The catch block writes a message through `logger.error` and converts the error with `toString` from `export-kit`.
- The catch block does not rethrow the error in the visible application code.
- The `finally` block awaits `pool.end()` and ends both log writers.
- The source does not explicitly end the CSV `FileWriter`/write stream. Its lifecycle may be managed by `ExportService` or `FileWriter`; inspect those dependency contracts before changing this behavior.

## Configuration boundary

`src/config.ts` provides defaults for service name, logging, CSV output, database connection, and log file naming. It also defines `sit` and `prd` overrides. `src/app.ts` loads dotenv values and passes `config`, `process.env`, the `environments` map, and `process.env.ENV` to `config-plus` `merge`.

The `service` setting is present in the configuration object but is not referenced elsewhere in the supplied `src/app.ts`.

## Extension principles

- Keep orchestration in `src/app.ts` unless the requested change makes a clear case for a separate module.
- Keep database/export field metadata in `src/user/index.ts`.
- Keep runtime settings in `src/config.ts`.
- Keep query-specific rules in `QueryBuilder`; keep CSV serialization in the formatter/model boundary.
- Preserve cleanup for resources that are opened during export.
- Avoid adding application layers that do not solve a real requirement in this small sample.

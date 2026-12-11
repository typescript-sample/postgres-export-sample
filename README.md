# postgres-export-sample
A small TypeScript application that reads rows from PostgreSQL and exports them to a timestamped CSV file.

The current implementation exports the `export_users` table. It uses `pg` for the PostgreSQL connection pool, `pg-exporter` for query/export processing, and `export-kit` for CSV formatting and file writing.

## What the application does

When `src/app.ts` is executed, the application:

1. Loads environment variables with `dotenv`.
2. Builds the runtime configuration with `config-plus`.
3. Creates timestamped info and error log writers.
4. Opens a PostgreSQL connection pool.
5. Builds a query for `export_users` using the user attribute model.
6. Creates a comma-separated `CSVFormatter` and a file writer.
7. Writes the configured CSV header, then runs `ExportService`.
8. Logs the exported row count, or logs an error if export processing fails.
9. Closes the PostgreSQL pool and both log writers in `finally`.

The application calls `exportData()` at the bottom of `src/app.ts`, so importing that module also starts the export. Treat it as an executable entry point, not as a side-effect-free library module.

## Project structure

```text
.
├── src/
│   ├── app.ts            # Runtime orchestration and export entry point
│   ├── config.ts         # Default and environment-specific configuration
│   └── user/
│       └── index.ts      # User interface, Attributes model, date formatter
├── docs/
│   ├── ARCHITECTURE.md   # Runtime flow and component responsibilities
│   ├── DATA_MODEL.md     # Database schema and TypeScript mapping
│   ├── DEVELOPMENT.md    # Extension guidance and coding conventions
│   └── OPERATIONS.md     # Configuration, scripts, and operational caveats
├── AGENTS.md             # Instructions for AI coding agents
└── README.md             # This document
```

## Database schema

The application is designed around this table:

```sql
create table export_users (
    id varchar(45) not null,
    username varchar(45),
    email varchar(45),
    phone varchar(45),
    status varchar(45),
    createdDate timestamptz,
    primary key (id)
);
```

The `userModel` in `src/user/index.ts` describes the export fields and their formatting metadata. There are differences between the DDL and the current TypeScript model: most notably, the database declares `status` as `varchar(45)` while the TypeScript model marks it as a Boolean. `username` is nullable in the DDL but required in the TypeScript interface and attribute metadata. The model's `length` metadata values also differ from the SQL column widths. See [docs/DATA_MODEL.md](docs/DATA_MODEL.md) before changing field types or serialization.

In PostgreSQL, an unquoted identifier such as `createdDate` is folded to lowercase (`createddate`). This matches the explicit `column: "createddate"` mapping and the current CSV header.

## Main components

| File | Responsibility |
|---|---|
| `src/app.ts` | Loads configuration, creates log/database/file resources, constructs the query and CSV formatter, runs the export, and cleans up resources. |
| `src/config.ts` | Declares service/log/file/database defaults and `sit`/`prd` environment overrides. |
| `src/user/index.ts` | Declares the `User` TypeScript interface, the `onecore` `Attributes` model, and the date-to-ISO-string conversion. |
| `webpack.config.js` | Bundles `src/app.ts` for Node.js into `dist/app.js`. |
| `tsconfig.json` | Enables strict TypeScript checking and configures the TypeScript compiler output. |

## Configuration

`src/app.ts` calls `dotenv.config()` and then:

```ts
const cfg = merge(config, process.env, environments, process.env.ENV)
```

The supplied `.env` file contains `ENV=dev` and a `DB_CONNECTIONSTRING` value. The default configuration declares `db.connectionString` as an empty string. The environment variable is intended to provide the database connection string through the project's `config-plus` merge convention. If changing environment-variable names or configuration nesting, verify the behavior of the installed `config-plus` version rather than assuming a mapping convention.

The main output settings are in `src/config.ts`:

- CSV output directory: `./out_dir/`
- CSV filename prefix: `user_`
- CSV header: `id,username,email,phone,status,createddate` followed by a newline
- Info and error log directory: `./log/`
- Environment overrides: `sit` and `prd` set the log level to `INFO` and disable the `log.db` flag

The `.env` file is ignored by Git. Do not commit real database credentials. Use local environment configuration or a secrets-management mechanism for credentials.

## Development commands

The scripts currently declared in `package.json` are:

| Command | Script | Purpose |
|---|---|---|
| `npm run dev` | `nodemon --exec ts-node-dev src/app` | Starts the TypeScript entry point with development reload tooling. |
| `npm start` | Same as `dev` | Alias for the development command. |
| `npm run build` | `webpack --config webpack.config.js` | Bundles the application for Node.js. |
| `npm run prod` | `node dist/app` | Runs the built `dist/app.js` bundle (Node resolves the `.js` extension). |
| `npm run compile` | `rimraf ./build && tsc` | Cleans `./build` and invokes the TypeScript compiler. The compiler output directory is currently `./es6`, not `./build`. |

There are currently no `test`, `lint`, or `prettier-format` scripts declared in `package.json`, although the Husky hook references those names. See [docs/OPERATIONS.md](docs/OPERATIONS.md) for the other build and repository caveats.

## Important implementation notes

- The query builder currently selects from `export_users` without applying filters or custom ordering in the application code.
- The `ExportService` constructor receives `10000` as its final argument. Check the installed `pg-exporter` API before changing or describing the exact semantics of this value.
- The CSV header is configured separately from the attribute model. Keep the header names and order synchronized with the formatter/model.
- The app catches export errors and logs them; it does not rethrow the caught error.
- `src/app.ts` closes the PostgreSQL pool and log writers in `finally`. The lifecycle/closing behavior of the CSV writer is delegated to the export/file-writing libraries in the current source.
- The sample archive does not include tests, migrations, a lockfile, or library source code for its dependencies.

## AI-oriented documentation

For AI-assisted changes, start with [`AGENTS.md`](AGENTS.md), then read the relevant documents under [`docs/`](docs/):

- [ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [DATA_MODEL.md](docs/DATA_MODEL.md)
- [DEVELOPMENT.md](docs/DEVELOPMENT.md)
- [OPERATIONS.md](docs/OPERATIONS.md)

## License

MIT

# postgres-export-sample

**A complete PostgreSQL export application built with the core-ts ecosystem.**

`postgres-export-sample` demonstrates how to build a production-ready export application by composing small, focused libraries. It streams data from PostgreSQL, formats records as CSV, writes the output to disk, and generates progress and application logs.

The sample intentionally contains very little application logic. Most of the work is delegated to reusable infrastructure libraries.

Instead of using a large framework, each library has a single responsibility and can be reused independently.

- [`config-plus`](https://www.npmjs.com/package/config-plus) — Configuration management
- [`logger-core`](https://www.npmjs.com/package/logger-core) — Logging
- [`pg-exporter`](https://www.npmjs.com/package/pg-exporter) — Streams data directly from PostgreSQL to CSV
- [`export-kit`](https://www.npmjs.com/package/export-kit) — File formatting and writing

The application itself contains almost no infrastructure code because those responsibilities are delegated to reusable libraries.

---

# Features

* Environment-based configuration
* PostgreSQL streaming export
* Schema-driven formatting
* Automatic field mapping
* CSV file generation
* Progress logging
* File logging
* Constant memory usage
* Modular architecture

---

# Architecture

```text
                    config-plus
                         │
                         ▼
                    Application
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
   logger-core      pg-exporter      export-kit
        │                │                │
        │         PostgreSQL Stream       │
        │                │                │
        └────────────────┼────────────────┘
                         │
                         ▼
                     CSV File
```

Each library has a single responsibility.

---

# Export Pipeline

```text
   PostgreSQL
        │
        ▼
  QueryBuilder
        │
        ▼        
 Streaming Export
  (pg-exporter)
        │
        ▼
Application Objects
        │
        ▼
   CSVFormatter
   (export-kit)
        │
        ▼
   CSV Records
        │
        ▼
    FileWriter
   (export-kit)
        │
        ▼
user_YYYYMMDD_HHMMSS.csv
```

The application only assembles the pipeline and starts the export.

---

# Ecosystem Integration

This sample demonstrates how several [**core-ts**](https://github.com/core-ts) libraries work together.

| Library                                                    | Purpose                                      |
|------------------------------------------------------------|----------------------------------------------|
| [`onecore`](https://www.npmjs.com/package/onecore)         | Unified Metadata                             |
| [`config-plus`](https://www.npmjs.com/package/config-plus) | Configuration management                     |
| [`logger-core`](https://www.npmjs.com/package/logger-core) | Structured logging                           |
| [`pg-exporter`](https://www.npmjs.com/package/pg-exporter) | Streams data directly from PostgreSQL to CSV |
| [`export-kit`](https://www.npmjs.com/package/export-kit)   | File I/O, CSV and fixed-length formatting    |

Each library focuses on a single responsibility.

That demonstrates the intended layering very well.

---

# Libraries Used

## config-plus

Loads configuration and environment-specific settings.

```ts
const cfg = merge(config, process.env, environments, process.env.ENV)
```

Responsible for:

* configuration
* environment overrides

```text
          Default Configuration
                   │
                   ▼
Environment Configuration (SIT, UAT, PRD)
                   │
                   ▼
   Environment Variables (process.env)
                   │
                   ▼
          Final Configuration
```

---

## logger-core

Provides structured logging.

Responsible for:

* application logs
* error logs
* progress logging

---

## export-kit

Responsible for formatting and writing files.

Used components include:

* `CSVFormatter`
* `FileWriter`
* `LogWriter`
* `createWriteStream`

### Workflow Utilities

This sample also demonstrates why [**export-kit**](https://www.npmjs.com/package/export-kit) contains a small set of workflow utilities.

```ts
const filename = getPrefix("user_", now) + "_" + timeToString(now) + ".csv"
```

Instead of creating project-specific helper functions, these common batch-processing utilities are shared across applications.

---

## pg-exporter

Responsible for exporting data from PostgreSQL.

```ts
const exporter = new ExportService<User>(pool, filename, queryBuilder, formatter, writer, userModel, logger.info, 100);

const total = await exporter.export();
```

Features demonstrated:

* streaming queries
* query builders
* export pipeline
* progress reporting

---

# Query Builder

The SQL statement is isolated from the exporter.

```text
Application
      │
      ▼
QueryBuilder
      │
      ▼
SQL Statement
      │
      ▼
  Exporter
```

This separation makes SQL generation reusable and easy to test.

---

# Metadata-Driven Export

The sample defines a single model describing the exported data.

```text
User Model
      │
      ├────────► Database Mapping
      │
      ├────────► CSV Formatting
      │
      └────────► Column Mapping
```

Instead of duplicating metadata across multiple components, the same model is reused throughout the export pipeline.

---

# Streaming Export

Rows are processed one at a time.

```text
   Row
    │
    ▼
Formatter
    │
    ▼
  Writer
    │
    ▼
 Next Row
```

Memory usage remains nearly constant even when exporting very large tables.

---

# Logging

The sample demonstrates two kinds of logging:

* Application logs
* Error logs

Log files are automatically timestamped using the workflow utilities provided by [**export-kit**](https://www.npmjs.com/package/export-kit).

```ts
import { getPrefix, LogWriter, timeToString } from "export-kit"
import { createFileLogger } from "logger-core"

const now = new Date()

const errorWriter = new LogWriter(getPrefix("error_", now) + "_" + timeToString(now) + ".txt", "./log/")
const logWriter = new LogWriter(getPrefix("log_", now) + "_" + timeToString(now) + ".txt", "./log/")

const logger = createFileLogger(cfg.log, errorWriter.write, logWriter.write)
```

Example:

```text
log_20260809_214552.txt
error_20260809_214552.txt
```

In addition, `pg-exporter` reports export progress at configurable intervals, making long-running batch jobs easier to monitor.

---

# Running the Sample

```bash
npm install
npm start
```

After execution:

```text
out_dir/
  ├── user_20260809_214552.csv
log/
  ├── log_20260809_214552.txt
  └── error_20260809_214552.txt
```

---

# Project Structure

```text
src
├── app.ts
├── config.ts
└── user
    └── index.ts
```

* **app.ts** — Builds the export pipeline and starts the application.
* **config.ts** — Defines application and environment configuration.
* **user/** — Defines the domain model and export metadata.

---

# Design Principles

This sample follows a few simple principles:

* Single responsibility
* Metadata-driven configuration
* Streaming instead of buffering
* Reusable infrastructure libraries
* Thin application layer
* Composition over monolithic frameworks

---

# Typical Use Cases

The same architecture can be adapted for:

* Scheduled exports
* CSV report generation
* Data warehouse exports
* Banking files
* ETL pipelines
* Regulatory reporting
* Data migration
* Enterprise batch processing

---

# What This Sample Demonstrates

Rather than focusing on business logic, this project demonstrates how multiple core-ts libraries work together to build a complete export application.

It shows how to:

* Stream data from PostgreSQL
* Build SQL independently of export logic
* Format records using reusable formatters
* Write output files efficiently
* Log export progress
* Keep application code small and maintainable

This composition-first approach allows each library to evolve independently while keeping the application layer simple and focused.

# License

MIT

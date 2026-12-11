# Instructions for AI Coding Agents

## Purpose

This repository is a small TypeScript application that exports data from PostgreSQL to CSV. Its current use case is exporting the `export_users` table. Keep changes consistent with the existing implementation and avoid turning this focused sample into a large framework or a generic export platform unless the user explicitly requests that direction.

## Read before changing code

1. Read `README.md` for the project purpose and commands.
2. Read `docs/ARCHITECTURE.md` to understand the current runtime flow and component boundaries.
3. Read `docs/DATA_MODEL.md` before changing the `User` interface, `userModel`, SQL columns, CSV fields, or type conversion.
4. Read `docs/DEVELOPMENT.md` before adding or restructuring features.
5. Read `docs/OPERATIONS.md` before changing configuration, build scripts, output paths, or logging.

## Source-of-truth rules

- Treat the user's current task and explicitly supplied database DDL as authoritative for the requested change.
- Treat the checked-in TypeScript source as the source of truth for what the application currently does.
- Treat these Markdown files as explanatory documentation. When a document and source code disagree about current behavior, inspect the source and update the documentation as part of the change.
- Do not silently reconcile differences between the SQL schema and the TypeScript mapping. In particular, the DDL defines `status` as `varchar(45)`, while `User.status` is currently `boolean` and the attribute model declares `type: "boolean"`. The DDL also allows a null `username`, while the TypeScript interface and model currently require it.
- Do not infer undocumented behavior of `config-plus`, `pg-exporter`, `export-kit`, `onecore`, or `logger-core`. Inspect the installed package API or its documentation before relying on details not visible in this repository.

## Existing architecture

- `src/app.ts` is the executable entry point and owns export orchestration.
- `src/config.ts` owns default configuration and environment overrides.
- `src/user/index.ts` owns the user interface and the `onecore` `Attributes` export model.
- The app uses `pg` for the PostgreSQL pool, `pg-exporter` for query/export processing, `export-kit` for CSV/file helpers, `logger-core` for file logging, and `config-plus` for configuration merging.
- `src/app.ts` calls `exportData()` at module scope. Importing it has the side effect of starting an export.

Preserve these responsibilities for small changes. Do not introduce an ORM, web framework, dependency-injection container, or a new architecture layer just to add a field or a straightforward export option.

## Coding conventions

Follow the repository's existing formatting and TypeScript settings:

- TypeScript with `strict: true`.
- Two-space indentation.
- Double-quoted strings.
- No semicolons.
- Trailing commas enabled (`"trailingComma": "all"`).
- Prettier print width is 260 characters.
- Use named imports where the existing code does so.
- Keep source files under `src/`; the current feature grouping is a lowercase `src/user/` directory.
- Prefer the existing `async`/`await` style for asynchronous orchestration.
- Keep resource cleanup in `finally` when adding resources with a lifecycle.
- Keep configuration values in `src/config.ts` rather than scattering output paths or operational constants through business logic.

Do not copy weak typing from existing examples automatically. For example, use a concrete type instead of `any` when the dependency API provides one and the change can be typed safely. Do not invent a type for a third-party API; verify it first.

## Adding or changing an exported field

When a field is added, removed, renamed, or changes type, review all relevant representations together:

1. The PostgreSQL column and its nullability/type in the user-provided DDL.
2. The `User` interface in `src/user/index.ts`.
3. The matching entry in `userModel` (`key`, `required`, `length`, `type`, `column`, and/or `getString`, as applicable).
4. The query selection built from `userModel` in `src/app.ts`.
5. The CSV formatter and the configured header in `src/config.ts`.
6. Any tests or documentation added for the changed behavior.

Keep the CSV header order aligned with the output model. Do not assume that the `Attributes.length` value is identical to the SQL column width; its exact behavior belongs to the `onecore`/export library contract.

## Adding query behavior

`QueryBuilder.build(cxt?: any)` currently ignores its context and returns a `Statement` containing `select("export_users", userSchema)`. Before adding filters, sorting, paging, or a different table:

- Inspect the `Statement` contract and query-building helpers in the installed `pg-exporter` version.
- Preserve parameterization; do not concatenate untrusted values into SQL.
- Keep query-specific behavior in `QueryBuilder`, rather than mixing SQL construction into CSV formatting or file-writing code.
- Add or update tests if the repository's test setup is introduced; do not claim tests exist when they do not.

## Error handling and resource lifecycle

- Preserve the current pattern of logging the start and completion of an export and logging errors through the configured logger.
- Preserve cleanup of the PostgreSQL pool and log writers in `finally`.
- Before changing CSV stream cleanup, verify whether `ExportService` or `FileWriter` ends/closes the stream. The current application source does not show an explicit `writer.end()` call.
- The current catch block logs the error and does not rethrow it. Change process exit/error semantics only when the task requires it.

## Scope and quality checks

- Make the smallest coherent change that satisfies the request.
- Do not modify the database design unless asked.
- Do not add dependencies without a clear need.
- Do not place credentials in source code, examples, or documentation.
- Do not state that a command or test passed unless it was actually run successfully.
- Before finishing, inspect the complete diff and check that model fields, query selection, CSV header, configuration, and docs remain consistent.
- The provided project snapshot has no test files and no `test`, `lint`, or `prettier-format` npm scripts. Do not rely on those commands without first adding/configuring them.

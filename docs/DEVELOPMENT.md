# Development and Feature Extension Guide

## General approach

Keep the implementation small and follow the current separation of concerns:

- `src/app.ts`: compose dependencies and coordinate an export run.
- `src/config.ts`: define environment-dependent settings.
- `src/user/index.ts`: define the exported user shape and its field metadata/conversions.

Do not create a generic export framework or add layers unless a concrete requirement needs them.

## Existing style

The repository's `.prettierrc.json` specifies:

```json
{
  "printWidth": 260,
  "trailingComma": "all",
  "tabWidth": 2,
  "semi": false,
  "singleQuote": false
}
```

The TypeScript compiler uses `strict: true`, ES6 target, Node16 module/module-resolution settings, and `esModuleInterop: true`.

Follow the source style:

- Use double-quoted imports and strings.
- Omit semicolons.
- Indent with two spaces.
- Use named imports for the imported library functions/types where practical.
- Use `async`/`await` for asynchronous control flow.
- Keep filenames and feature directory names lowercase.
- Keep configuration out of hard-coded orchestration where a config entry is appropriate.

## Adding a column to the CSV

For a new database field, make a coordinated change rather than updating only the interface:

1. Confirm the target SQL column, type, nullability, and expected values.
2. Add the field to `User` in `src/user/index.ts` with the correct TypeScript type and optionality.
3. Add the matching `Attributes` entry to `userModel`.
4. Add or adjust `column` / `getString` metadata only when required by the actual database mapping and formatter contract.
5. Confirm `QueryBuilder` selects the field through the updated `userSchema`.
6. Update `cfg.file.header` in `src/config.ts`, preserving the exact output field order.
7. Add tests or a representative export check if test infrastructure is available.
8. Update `docs/DATA_MODEL.md` and `README.md` when the documented schema/output contract changes.

Do not invent conversion rules. Inspect how the installed `onecore`, `pg-exporter`, and `export-kit` versions interpret the metadata.

## Changing query behavior

The current query builder is intentionally small:

```ts
export class QueryBuilder {
  constructor() {
    this.build = this.build.bind(this)
  }
  build(cxt?: any): Promise<Statement> {
    const stmt: Statement = { query: select("export_users", userSchema) }
    return Promise.resolve(stmt)
  }
}
```

It selects from a fixed table and ignores the optional context. When implementing filters or other selection behavior:

- Inspect the installed `pg-exporter` `Statement` type and query-builder helper API first.
- Use supported parameterized-query facilities; never interpolate untrusted input into SQL.
- Keep query logic in `QueryBuilder` and field formatting in the `Attributes`/formatter model.
- Add explicit types for context and filter values where the dependency contract allows it.
- Do not assume that an undocumented helper or statement property exists.

## Adding configuration

1. Add the default value to `src/config.ts`.
2. Add environment-specific overrides to `environments` only when required.
3. Read the configured value through `cfg` in `src/app.ts`.
4. Document the setting in `README.md` and `docs/OPERATIONS.md`.
5. Never put credentials or private endpoints in source or committed examples.

The app currently calls `merge(config, process.env, environments, process.env.ENV)`. Verify the installed `config-plus` behavior before changing environment variable naming or nesting.

## Adding another export target

The current source is hard-coded to one table/model (`export_users` / `userSchema`). For a second export target, first determine whether it is a separate small use case or a genuinely reusable capability. Keep each model's interface, `Attributes`, header, and query selection together. Avoid a broad registry/plugin abstraction for a single additional export unless the user asks for that architecture.

## Error and resource handling

- Follow the existing `try`/`catch`/`finally` structure for the export run.
- Log useful start/completion/error context using the configured logger.
- Close resources in `finally` when they are opened by the application.
- Continue to close the PostgreSQL pool and log writers.
- Before adding explicit CSV stream closure, inspect whether `ExportService` or `FileWriter` already owns that lifecycle.
- Remember that the current catch logs but does not rethrow. Decide deliberately before changing process exit behavior.

## Tests and validation

The supplied project snapshot contains no test files and no test framework configuration. `package.json` does not declare `test`, `lint`, or `prettier-format` scripts, even though the Husky hook references them.

When changing code:

- Run the available command relevant to the change, such as `npm run build` or `npm run compile`, after checking the operational caveats in `docs/OPERATIONS.md`.
- Report the commands actually run and their outcomes.
- Do not claim a test suite passed when no test suite is present.
- For database/export behavior, validate against a disposable database or controlled test fixture when possible; do not use production data for development checks.

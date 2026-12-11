# Database Schema and TypeScript Export Model

## Database table

The supplied database design is:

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

The table contains six columns. Only `id` is declared `NOT NULL`; it is also the primary key. The other five columns are nullable in this DDL.

## Current TypeScript representation

`src/user/index.ts` exports:

- `User`, the application-facing TypeScript interface.
- `userModel`, an `Attributes` object from `onecore`, used by the query selection and CSV formatter.
- `toString`, assigned to the `createdDate` attribute's `getString` callback.

The interface currently is:

```ts
export interface User {
  id: string
  username: string
  email?: string
  phone?: string
  status?: boolean
  createdDate?: string
}
```

The current attribute metadata is:

```ts
export const userModel: Attributes = {
  id: {
    key: true,
    length: 11,
    required: true,
  },
  username: {
    length: 10,
    required: true,
  },
  email: {
    length: 31,
  },
  phone: {
    length: 20,
  },
  status: {
    length: 5,
    type: "boolean",
  },
  createdDate: {
    length: 10,
    type: "date",
    column: "createddate",
    getString: toString,
  },
}
```

`toString(v)` returns `v.toISOString()`.

## Field mapping and differences

| Database column | SQL definition | TypeScript interface | Current `userModel` metadata | Observation |
|---|---|---|---|---|
| `id` | `varchar(45) not null primary key` | `string` (required) | `key: true`, `required: true`, `length: 11` | Required/key intent aligns; metadata length `11` differs from SQL width `45`. |
| `username` | `varchar(45)` (nullable) | `string` (required) | `required: true`, `length: 10` | Nullability/requiredness differ; metadata length `10` differs from SQL width `45`. |
| `email` | `varchar(45)` (nullable) | `string` (optional) | `length: 31` | Optionality aligns; metadata length `31` differs from SQL width `45`. |
| `phone` | `varchar(45)` (nullable) | `string` (optional) | `length: 20` | Optionality aligns; metadata length `20` differs from SQL width `45`. |
| `status` | `varchar(45)` (nullable) | `boolean` (optional) | `length: 5`, `type: "boolean"` | Type representation differs: database text versus TypeScript/attribute Boolean. Metadata length `5` differs from SQL width `45`. |
| `createdDate` / `createddate` | `timestamptz` (nullable) | `string` (optional) | `length: 10`, `type: "date"`, `column: "createddate"`, `getString: toString` | The model uses a date conversion callback and maps the database column to lowercase. Metadata length `10` is not the SQL type width. |

### Important: `status` is not settled by the current source

The DDL says `status varchar(45)`, but the current application says `status?: boolean` and marks the attribute as `type: "boolean"`. This may be intentional if the column stores Boolean-like values, or it may be an outdated mapping. The source does not define the allowed status values.

Do not assume the database stores only `true`/`false`, and do not silently change the field to a string or Boolean when implementing an unrelated feature. For a change that depends on status semantics, ask for or inspect the actual allowed values and decide the database, TypeScript, and CSV representation together.

### Other nullability differences

The database allows `username` to be null, but the TypeScript interface declares it as a required `string` and the attribute model marks it `required: true`. Do not assume all database rows have a username unless that is an application invariant outside the supplied DDL.

### Attribute `length` metadata

The `userModel` lengths (`11`, `10`, `31`, `20`, `5`, and `10`) do not match the SQL definitions. The supplied repository does not include the implementation of `onecore.Attributes` or `CSVFormatter`, so this document does not claim these values enforce database constraints or CSV truncation. Preserve their existing meaning only after checking the installed dependency contract; do not copy them as if they were SQL column widths.

## PostgreSQL column-name behavior

The DDL uses the unquoted identifier `createdDate`. PostgreSQL folds unquoted identifiers to lowercase, so the stored column name is `createddate`. This matches:

- `column: "createddate"` in `userModel`.
- `createddate` in the configured CSV header.

If the database was created using a quoted identifier (`"createdDate"`) instead, that would be a different, case-sensitive column name. The provided DDL does not quote it.

## CSV output contract

`src/config.ts` defines the header as:

```text
id,username,email,phone,status,createddate
```

The formatter is created in `src/app.ts` as `new CSVFormatter<User>(userSchema, ",")`. The model is therefore part of the CSV output contract, and the header is maintained separately as a configuration string.

When changing exported fields, keep these in sync:

1. Database column/query selection.
2. `User` interface.
3. `userModel` metadata and any conversion callback.
4. CSV header names and order.

The `createdDate` callback calls `toISOString()`, which produces an ISO date-time string when passed a JavaScript `Date` value. Verify the actual value type supplied by the PostgreSQL/export library before changing this conversion.

## Change checklist

Before changing the data model:

- Confirm the requested SQL type and nullability.
- Confirm whether TypeScript should represent the value as required/optional and its intended runtime type.
- Verify the expected `onecore.Attributes` semantics for `type`, `length`, `column`, and `getString`.
- Verify how `pg-exporter` and `CSVFormatter` read the model.
- Update the CSV header and preserve column order.
- Add tests for null values and serialization when a test setup is available.

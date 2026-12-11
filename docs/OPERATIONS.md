# Operations, Configuration, and Build Notes

## Runtime configuration

`src/app.ts` loads dotenv values and builds `cfg` with:

```ts
const cfg = merge(config, process.env, environments, process.env.ENV)
```

The checked-in sample configuration has these defaults:

| Setting | Current value | Used for |
|---|---|---|
| `service` | `export-user` | Declared service identifier; it is not referenced elsewhere in the supplied `src/app.ts`. |
| `log.level` | `DEBUG` | Default logging level. |
| `log.map.time` | `@timestamp` | Log field mapping. |
| `log.map.msg` | `message` | Log field mapping. |
| `log.db` | `true` | Logger configuration flag. |
| `file.path` | `./out_dir/` | CSV output directory. |
| `file.prefix` | `user_` | CSV filename prefix. |
| `file.header` | `id,username,email,phone,status,createddate` plus newline | Header written before export. |
| `db.connectionString` | Empty string by default | PostgreSQL connection configuration. |
| `error.directory` | `./log/` | Error log directory. |
| `info.directory` | `./log/` | Info log directory. |

The `sit` and `prd` entries override `log.level` to `INFO` and `log.db` to `false`. No explicit `dev` override exists in `environments`.

The supplied `.env` file sets `ENV=dev` and `DB_CONNECTIONSTRING`. The app expects configuration merging to supply `cfg.db.connectionString`; verify the installed `config-plus` mapping convention if connection configuration is changed or fails to populate. Do not copy the database credential from a local `.env` into documentation or source control.

## Files created by the application

- The CSV file is written under `cfg.file.path` with a name assembled from `getPrefix`, the current timestamp, and `.csv`.
- Info and error log files are written under their respective configured directories. Their names are assembled from the configured prefix, timestamp, and suffix.
- `src/app.ts` does not visibly create directories itself. Confirm whether the installed `export-kit` helpers create missing directories or require them to exist.

The current `.gitignore` does not list `out_dir/`. Add the generated export directory to `.gitignore` before running exports in a working tree where output data must not be committed. The existing ignore file does include `log`.

## npm scripts in the supplied package.json

| Script | Definition | Notes |
|---|---|---|
| `start` | `nodemon --exec ts-node-dev src/app` | Same command as `dev`. |
| `dev` | `nodemon --exec ts-node-dev src/app` | Starts the TypeScript entry point. |
| `build` | `webpack --config webpack.config.js` | Webpack output is `dist/app.js`. |
| `prod` | `node dist/app` | Node resolves the `dist/app.js` file. |
| `compile` | `rimraf ./build && tsc` | `rimraf` is not listed as a direct dependency in the supplied `package.json`; verify availability. |

## Build and repository caveats

The following are findings from the supplied project snapshot, not changes made by this documentation task:

1. **TypeScript output/cleanup mismatch:** `tsconfig.json` sets `outDir` to `./es6`, while `npm run compile` removes `./build` before running `tsc`. The clean target and compiler output target differ.
2. **Husky scripts are missing:** The configured pre-commit hook calls `npm run test`, `npm run prettier-format`, and `npm run lint`, but none of those scripts is declared in the supplied `package.json`.
3. **Webpack plugin dependency:** `webpack.config.js` requires `uglifyjs-webpack-plugin`, but that package is not listed as a direct dependency or dev dependency in the supplied `package.json`. A clean install/build should verify whether it is otherwise available; add a declared compatible dependency or change the config if necessary.
4. **Generated export directory:** `./out_dir/` is the configured data output directory but is not ignored by the supplied `.gitignore`.
5. **No lockfile in the archive:** The supplied project archive does not contain `package-lock.json`, `yarn.lock`, or another dependency lockfile. Reproducible dependency installation is therefore not established by this snapshot.
6. **No test/lint tooling declared:** The archive contains no test files and the package scripts do not define test, lint, or formatting commands.
7. **Bundle analysis:** `webpack.config.js` always adds `BundleAnalyzerPlugin`. Verify the intended behavior in automated or production builds.

Do not assume these issues have been fixed. Recheck the actual repository before making build-system changes, because the uploaded archive may not reflect later local changes.

## Operational safety

- Keep `.env` out of version control; `.gitignore` already excludes it.
- Use a least-privilege database account with read access to the table being exported.
- Treat generated CSV files and logs as potentially sensitive data.
- Avoid committing `out_dir/` files.
- Test exports with a controlled dataset before running against production data.
- Verify database connection settings and output directories before starting the process.

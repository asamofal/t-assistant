# t-assistant

## 0.4.1

### Patch Changes

- e12ff68: Upgrade dependencies, including `glob` to v15 to clear the `glob` and `minimatch` security advisories
  
  - `glob` 13 → 15, which brings `minimatch` 11
  - `chalk` 6.0.1, `commander` 15.1.0
  - the same source files are matched as before

## 0.4.0

### Minor Changes

- 16bc2f7: Stop losing translations on bad input, fix wrong keys, and settle the CLI behavior ahead of 1.0
  
  ### Breaking Changes
  
  - CLI flags now take precedence over the config file. Previously `-c t-assistant.json -o other` silently ignored `-o`.
  - The run fails instead of writing when the `src` pattern matches no files. A typo in `src` used to delete every key from every locale file.
  - The run fails instead of overwriting a locale file that is not valid JSON (e.g. unresolved git conflict markers). Nothing is written until every locale file has been read.
  - Keys are sorted with a fixed `en` collation. Previously the order followed the system locale, so machines with different `LANG` reordered each other's files (e.g. Norwegian collation sorts `aa` as `å`). No change for projects that were already synced under an English locale.
  - Errors, warnings and debug output go to stderr.
  
  ### Fixes
  
  - Escape sequences in keys are resolved: `t('it\'s')` now produces the key `it's`, matching what `t()` receives at runtime.
  - Template literals with interpolation (``t(`Hi ${name}`)``) are skipped instead of producing a `Hi ${name}` key.
  - `--help` shows the real binary name, `t-assistant`.
  
  ### Other Changes
  
  - `--exclude` accepts several patterns.
  - `--debug` prints the options after the config file is applied.
  - The package ships only `dist/`, without type declarations.

## 0.3.0

### Minor Changes

- d9b0086: Report config problems as errors instead of stack traces
  
  - a missing or malformed config file now prints a single error line; use `--debug` for the stack
  - create `outDir` when it does not exist, instead of failing with `ENOENT`
  - warn about unknown options in the config file
  - reject a `keyPrefix` that is not an object of string values
  - name the parse error when a locale file cannot be read, and only warn when the file actually exists

## 0.2.1

### Patch Changes

- 7b464c8: Fix translation keys being silently dropped after a call with a trailing comma
  
  The extraction regex could match past the closing paren of the call it started on, swallowing the next `t()` call and deleting its key from the locale files. Any call wrapped across lines by a formatter (which adds a trailing comma) triggered it.
  
  Template literal keys are now extracted too, and `save` warns before removing keys from a locale file.

## 0.2.0

### Breaking Changes

**The `extract` argument was removed — drop it from your scripts.**

If your command still passes it, the CLI now fails with:

```
error: too many arguments. Expected 0 arguments but got 1: extract.
```

Remove `extract` from the command:

```diff
  "scripts": {
-   "translate": "t-assistant -c t-assistant.json extract",
+   "translate": "t-assistant -c t-assistant.json",
  }
```

`extract` was never implemented — it was silently ignored by Commander 12, and Commander 15 rejects undeclared arguments. Nothing else about the invocation changes.

Node.js >= 22.12.0 is now required.

### Minor Changes

- 95df2fe: Update all dependencies, replace ESLint/Prettier with oxlint/oxfmt, and require Node.js >= 22.12.0
  
  - add `glob` to dependencies (it was imported but only resolved transitively)
  - bump `chalk` to 6, `commander` to 15, `typescript` to 6
  - replace ESLint and Prettier with `oxlint` and `oxfmt`

## 0.1.1

### Patch Changes

- Add support for new lines in the second parameter

## 0.1.0

### Minor Changes

- Add support for the second optional parameter in translation function

## 0.0.8

### Patch Changes

- e1bb1fb: Update README: add badges, add key-features
- 077bdf7: Add package keywords

## 0.0.7

### Patch Changes

- Update README.md. Add config example.

## 0.0.6

### Patch Changes

- Fix overriding existing translation

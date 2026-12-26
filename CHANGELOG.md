# Changelog

This project follows [Semantic Versioning](https://semver.org). Only the main entry is covered: `@logtide/sigma-engine/internals` can change in any release.

## [1.0.0] - 2026-12-26

First public release. It is the engine LogTide runs, taken out of the product.

- `loadRules` reads rules, `match`, `evaluate` and `explain` run them on an event
- `correlate` follows correlation rules and the older `count()`
- `toSql` converts a rule to PostgreSQL or ClickHouse
- `npx @logtide/sigma-engine test` checks rules and their sample events in CI
- works in Node.js 20 or later and in the browser

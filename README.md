# @logtide/sigma-engine

Sigma rule engine for TypeScript, by [LogTide](https://logtide.dev). It tells you which [Sigma](https://sigmahq.io) rules match an event, in Node.js and in the browser.

**[Try a rule in your browser](https://logtide.dev/sigma/)** or read the [guide](https://logtide.dev/docs/sigma-engine/).

```bash
npm install @logtide/sigma-engine
```

```ts
import { loadRules } from '@logtide/sigma-engine';

const rules = loadRules(yaml); // one text or a list

for (const { rule, matchedFields } of rules.match(event)) {
  console.log(rule.title, matchedFields);
}
```

## What it does

- **Explains itself**: `rules.explain(event, ruleId)` shows why a rule matched or stayed silent.
- **Leaves nothing out in silence**: `rules.problems` lists the rules it could not load, and why.
- **Follows events over time**: `rules.correlate({ time: 'timestamp' })` runs correlation rules and the older `count()`.
- **Tests rules in CI**: `npx @logtide/sigma-engine test rules/` runs your rules on sample events.
- **Searches stored events**: `toSql(rule, options)` writes a PostgreSQL or ClickHouse query.

## How it compares

All 3,302 rules of SigmaHQ r2026-07-01, on 6,542 events made from the rules, on one core:

| | Events per second | Start |
|---|---|---|
| [RSigma](https://github.com/timescale/rsigma) 0.31.0 (Rust) | 36,772 | 1.0 s |
| this engine | 11,914 | 1.3 s |
| [sigma-cli](https://github.com/SigmaHQ/sigma-cli) 4.2.0 (Python) | 95 | 31.9 s |

It agrees with RSigma on every match. With sigma-cli there is one difference, in how `windash` reads a dash inside a word, plus 46 in keyword rules: sigma-cli searches the raw line, this engine searches the values.

If you can run a separate program, RSigma is faster and does more. This one is for when you want an `npm install`. To repeat the comparison, see the top of [compare/Dockerfile](compare/Dockerfile).

## Limits

- It does not look at `logsource`: load only the rules that make sense for your events.
- Regular expressions have a time limit. The three rules it refuses have one that may never end.
- Sigma filters and the `expand` modifier are not supported.

This is not the official SigmaHQ engine. Released under the [MIT license](LICENSE).

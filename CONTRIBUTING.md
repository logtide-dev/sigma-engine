# Contributing

The most useful report is a rule that gives the wrong answer: open an issue with the rule, the event and what you expected.

```bash
pnpm install
pnpm build
pnpm test
```

The tests of the SQL conversion also run on real databases when these are set:

```bash
SIGMA_TEST_POSTGRES=postgres://user:password@localhost:5432/postgres
SIGMA_TEST_CLICKHOUSE=http://user:password@localhost:8123
```

A change to how rules match needs a test, and should keep the agreement with the other engines. The commands of the comparison are at the top of `compare/Dockerfile`.

To report a security problem, use [private vulnerability reporting](https://github.com/logtide-dev/logtide-sigma-engine/security/advisories/new) instead of an issue.

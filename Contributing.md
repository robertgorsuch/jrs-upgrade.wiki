# Contributing

## Build

JDK 21 and the Maven wrapper, which downloads Maven 3.10.0 on first use and refuses a download whose SHA-256 differs from the one in `.mvn/wrapper/maven-wrapper.properties`. Always build through `scripts/mvn.sh` (Git Bash, Linux) or `scripts\mvn.cmd` (Windows); they select JDK 21 through `JRSUPGRADE_JDK`.

```
scripts/fast.sh test UpgradePlanTest      # compile (Error Prone, -Werror) and run one test class
scripts/fast.sh fmt                       # google-java-format through Spotless
scripts/mvn.sh verify                     # everything: compile, every unit test, format check, coverage floor
```

## Guard tests

Run these before committing a change that adds a step, a command or a JSON field:

| Test | Checks |
|---|---|
| `IdempotencyCoverageTest` | every `Step` has an idempotency test (re-execution and compensation converge) |
| `HelpExamplesTest` | every leaf command has `--help` examples |
| `JsonOutputSchemaTest` | every leaf command has a JSON schema and a `--json` scenario |
| `ExplainTest` | every runnable command has a section in `docs/operator-guide.md` |

## Conventions

- Java 21: records and sealed interfaces; pattern-matching `switch` with no `default` over sealed types; no `null` from public APIs.
- A one-paragraph Javadoc stating the invariants on every public class.
- Tests named `should_<behaviour>_when_<condition>`.
- Conventional Commits, one logical change per commit.
- `main` is protected: changes go through a pull request, and both `verify` checks (Ubuntu, Windows) must pass.

## Dependency updates

Dependabot opens a pull request per update (Maven dependencies and plugins, the Maven wrapper, GitHub Actions). They are applied together in one batch pull request on current `main`, so `verify` judges them as a set; the individual pull requests are then closed as superseded. The latest batch is [#38](https://github.com/robertgorsuch/jrs-upgrade/pull/38) (November 2026). A Maven wrapper update is applied by hand: only `distributionUrl` and `distributionSha256Sum` change, with the checksum verified against the published one. A new third-party dependency, as opposed to a new version of one, still needs an ADR.

## Security issues

Do not open a public issue. See [SECURITY.md](https://github.com/robertgorsuch/jrs-upgrade/blob/main/SECURITY.md).

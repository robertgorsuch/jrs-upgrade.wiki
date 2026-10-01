# Architecture and Decisions

## Layout

One Maven module, package root `com.jaspersoft.jrsupgrade`:

| Package | Owns |
|---|---|
| `core` | configuration and schema, secrets, `Platform` (all I/O and processes), snapshots, the compatibility matrix and its customization rules, redaction, events, the engine (`Plan`, `Step`, `Runner`, retry, cancel, journal, run lock, recovery), the SQLite state store |
| `jrs` | the REST v2 client and adapter, probes, export and import strategies (REST, vendor CLI), buildomatic wrappers, keystore inspection, the service stop, start and wait steps |
| `ops` | the operations: `upgrade`, `export`, `import`, `customizations` build plans; `init`, `doctor`, `smoke` return reports. `ops.customizations` holds the findings against a target; `ops.merge` the three-way line merge |
| `app` | picocli commands, `--json`, the progress renderer, the guided menu, the support bundle, `Main` |

## Rules every change keeps

- **Mutations happen only inside a `Step`.** Every step is idempotent, and has a compensation or is marked irreversible with a justification.
- **Read-only operations** (`init`, `doctor`, `smoke`, `selfcheck`, `list`) are plain functions returning a report.
- **Any change under `WEB-INF/lib` or `WEB-INF/classes` stops the service first**, on both operating systems.
- **The journal:** SQLite `state.db` is the only run journal (WAL, `synchronous=FULL`, append-only transitions).
- **Processes and I/O:**
  - no shell, and arguments always as lists;
  - all I/O through `Platform`, streaming only.
- **Secrets** are held in `char[]`, never logged, and every output stream is redacted.
- **No new third-party dependency** without an ADR.
- **When something is ambiguous**, take the safer option and write an ADR.

## Decisions

| ADR | Decision |
|---|---|
| [0001](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0001-extraction-baseline.md) | The first state of jrs-upgrade is an extraction of jrsctl's upgrade subsystem, minus hotfixes |
| [0002](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0002-multi-hop-routes-and-transit-hops.md) | Multi-hop upgrades run as one plan, with transit hops that deploy nothing |
| [0003](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0003-customization-findings-against-the-target.md) | Customization findings are computed against the target package from rules kept as data |
| [0004](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0004-retire-the-hotfix-ledger.md) | The hotfix ledger is retired; its tables stay, unread |

ADR numbers above 0004 cited in the code and docs are jrsctl's, kept for their reasoning. [`docs/spec.md`](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/spec.md) carries the sections of jrsctl's specification that govern the kept code.

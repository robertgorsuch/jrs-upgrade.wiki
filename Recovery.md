# Recovery

Every mutating command journals each step to `state.db` before it reports it, so a run interrupted by a crash, Ctrl-C or a power cut can be finished or undone.

## The two commands that change nothing

```
jrs-upgrade runs list            # every run, its terminal state and exit code; no terminal state = pending
jrs-upgrade runs show <id>       # the plan, every step transition, the snapshots, the outcome block
```

## By exit code

| Exit | Meaning | First thing to do |
|---|---|---|
| 0 | success | — |
| 1 | usage error | read the message; `--help` |
| 2 | precheck failed, nothing changed | fix what the message names and run again |
| 3 | failed, rolled back cleanly | read the `cause` and `next` lines, fix, run again |
| 4 | failed, rollback incomplete | restore the listed backups by hand, then `doctor`; keep the run for support |
| 5 | cancelled | nothing; run again when ready |
| 6 | unsupported server, configuration or upgrade path | choose a supported target, mode or route |
| 7 | reserved | no command returns it |
| 8 | a previous run needs recovery | `jrs-upgrade runs recover <id> --resume` or `--rollback` |
| 9 | another jrs-upgrade process holds the run lock | wait for it (`runs list`) |

After an upgrade:
- `jrs-upgrade upgrade rollback <runId> --to-point B` restores the webapp, buildomatic, configuration and keystore.
- For a newdb run, `--restore-database` also rebuilds the old repository database from the point-B export.

The [recovery runbook](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/recovery-runbook.md) (`jrs-upgrade docs recovery-runbook`) covers every situation in detail. That includes a route stop without a package, a transit hop that deployed, failed custom DDL, a damaged `state.db` and a keystore mismatch.

## Asking for help

`jrs-upgrade runs support-bundle <id>` writes a zip with the run, its transitions, a fresh `doctor`, the redacted configuration, the logs and the vendor's own logs. Everything in it is redacted. Review host names and paths before sharing it.

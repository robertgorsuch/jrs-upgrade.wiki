# Upgrade Workflow

## Look, rehearse, run

```
jrs-upgrade upgrade --to 10.1.0 --package <unpacked bin zip> --plan    # the plan; changes nothing
jrs-upgrade upgrade --to 10.1.0 --package <dir> --test                 # the vendor's own validation; changes nothing
jrs-upgrade upgrade --to 10.1.0 --package <dir>                        # the upgrade
```

`--package` is the vendor's WAR file distribution (`js-jrs_<version>_bin.zip`), unpacked. A 10.x commercial target also needs `jaspersoft.jrs.license` in the home of the account running the upgrade.

The plan cannot be edited: it is shown, confirmed and run as one unit, and a change to its inputs invalidates it. Every variation is a flag.

## Phases and rollback points

| Phase | What happens | If it fails |
|---|---|---|
| preflight | `doctor`, the target package, the vendor's preconditions | nothing changed |
| backup | keystore, webapp, configuration; for samedb the full export | **point B**: backups under `snapshots/<runId>/` |
| vendor-upgrade | properties and keystore staged, service stopped, (newdb) full export, the vendor script, post-upgrade tasks, service started | restored to point B |
| reconcile | registered customizations re-applied or reported as conflicts | restored to point B |
| verify | smoke test, upgrade recorded | rollback to point B is offered |

`jrs-upgrade upgrade rollback <runId> --to-point B` restores the files later.

## newdb or samedb

- **newdb** (the default): the vendor script drops the repository database, recreates it with the new schema and imports a full export jrs-upgrade takes with the service stopped. `upgrade rollback --restore-database` rebuilds the old database from that export, so no database backup is asked for.
- **samedb**: the schema is migrated in place, which no export undoes. `--db-backup-confirmed` must state that you hold your own database backup, and a rollback restores files only.

## Multi-hop routes

When the vendor documents a pair only in hops, the plan follows the route through the matrix's releases. It takes the fewest hops, the first hop in `--mode` and every later hop samedb. For 8.2.0 to 10.1.0 the route is `8.2.0 -> 10.0.0 (newdb, transit) -> 10.1.0 (samedb)`. Give one package per hop:

```
jrs-upgrade upgrade --to 10.1.0 --package <10.0.0 dir> --package <10.1.0 dir>
```

How the route runs:
- Every hop but the last is a **transit** hop. Its vendor script runs against the database with `appServerType=skipAppServerCheck` and a scratch Tomcat directory, so nothing is deployed and nothing starts on the intermediate version.
- The service stays stopped from the first hop to the last.
- There is one point B, and a failure in any hop restores it.

See [ADR-0002](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0002-multi-hop-routes-and-transit-hops.md).

## Other options

| Flag | What it does |
|---|---|
| `--war <file>` | Deploys a patched WAR (the vendor's pre-patched build) instead of the package's own webapp. The run records both checksums. |
| `--custom-ddl <dir>` | newdb: re-creates the customer tables and sequences the vendor script drops with the database, before the server starts. The plan names those tables, and their structure is saved to the snapshot set first. Their rows are not carried over ([#17](https://github.com/robertgorsuch/jrs-upgrade/issues/17)). |
| `--restore-vendor-templates` | newdb from before 9.0: puts back the vendor's Ad Hoc templates the old export overwrote, with `js-ant import-minimal-pro`. Never implied by `--yes`. |
| `--tomcat-dir <dir>` | Moves the upgraded webapp into a new Tomcat (10.x needs Tomcat 10.1 or 11). |
| `--export <file>` | newdb: upgrades from an export taken earlier instead of taking one now. |
| `--include-events` | newdb: imports the access, audit and monitoring events the vendor script leaves behind. |
| `--migrate-passwords` | samedb to 10.1+: the vendor's password migration after the run. |

The plan also warns about two things that need no flag:
- vendor jars labelled with a hotfix version the server never reached (it names the version that runs);
- registered customizations the target handles differently (see [[Customization Analysis]]).

Every flag, warning and refusal is in the [operator guide's `upgrade` section](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/operator-guide.md) (`jrs-upgrade upgrade --explain`).

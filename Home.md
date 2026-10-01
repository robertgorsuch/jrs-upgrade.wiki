# jrs-upgrade

**Plan, rehearse, run and roll back a JasperReports Server upgrade.** For JasperReports Server 7.x to 10.x on Apache Tomcat, on Windows and Linux.

jrs-upgrade wraps the vendor's own `js-upgrade-newdb` and `js-upgrade-samedb` procedures in a plan you can read before anything changes:
- a doctor pass;
- a full backup of the webapp, the configuration, the keystore and a repository export (rollback point B);
- the vendor upgrade, with the keystore and master properties staged the way the upgrade guide requires;
- the vendor's post-upgrade tasks;
- a reconcile of the files the site customized;
- a smoke test.

A run interrupted by a crash or Ctrl-C is finished or undone from its journal.

## Start here

| Page | For |
|---|---|
| [[Getting Started]] | Installing the jar, connecting it to a server, the first `doctor` |
| [[Upgrade Workflow]] | Planning, rehearsing, running and rolling back an upgrade; multi-hop routes; patched WARs; customer tables; Ad Hoc templates |
| [[Customization Analysis]] | Recording what the site changed, and what becomes of each change on the target version |
| [[Recovery]] | What to do after a run that did not end the way it should |
| [[Architecture and Decisions]] | How the code is organised and the decisions behind it |
| [[Contributing]] | Building, testing and the rules every change follows |

## The reference documents

The documents in the repository are the authoritative reference; they ship inside the jar, so `jrs-upgrade docs <name>` prints them offline:

- [Operator guide](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/operator-guide.md): every command, flag, exit code and error message (`jrs-upgrade docs operator-guide`, or `jrs-upgrade <command> --explain`).
- [Recovery runbook](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/recovery-runbook.md): what to do after every non-zero exit code.
- [Security notes](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/security.md): the threat model, secrets, hardening.
- [README](https://github.com/robertgorsuch/jrs-upgrade/blob/main/README.md).

This wiki summarises them and links into them. Where the two disagree, the repository wins.

## Where it comes from

jrs-upgrade was split out of jrsctl v2.3.0 ([ADR-0001](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0001-extraction-baseline.md)). It does not apply hotfixes; that is jrs-hotfix's job. The backlog is the [issues](https://github.com/robertgorsuch/jrs-upgrade/issues).

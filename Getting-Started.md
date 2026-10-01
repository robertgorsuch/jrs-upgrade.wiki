# Getting Started

## What you need

- The JasperReports Server host: Windows or Linux on x86-64, with Apache Tomcat. Servers inside containers and on JBoss or WildFly are refused with exit 6; container support is [issue #2](https://github.com/robertgorsuch/jrs-upgrade/issues/2).
- A **Java 21** runtime for jrs-upgrade itself. It need not be the JDK the vendor scripts use; that one is `vendor.javaHome` in the configuration.
- The account that installed the server. Its `$HOME` holds the keystore pair `.jrsks` and `.jrsksp` the vendor scripts need. On Windows, open Command Prompt with **Run as administrator**, because buildomatic's batch wrappers need it.

## Get the jar

jrs-upgrade is one self-contained jar with every library, the documentation and the compatibility matrix inside. There is no installer or bundled runtime yet. Build it from a checkout:

```
scripts/mvn.sh package        # Git Bash or Linux
scripts\mvn.cmd package       # Windows
```

and copy `target/jrs-upgrade.jar` to the server. Wherever the docs say `jrs-upgrade <command>`, type `java -jar jrs-upgrade.jar <command>`, or define an alias that does.

## First steps

```
java -jar jrs-upgrade.jar --version
java -jar jrs-upgrade.jar selfcheck                       # the tool checks itself
java -jar jrs-upgrade.jar init --install-dir <JRS dir>    # detect the installation, write config.yaml
java -jar jrs-upgrade.jar doctor                          # the server, the tools, the configuration
```

`jrs-upgrade` with no arguments, in a terminal, opens a guided menu with seven entries:
1. settings;
2. server health;
3. back up content;
4. restore or copy content;
5. upgrade the server;
6. recent jobs and recovery;
7. documentation.

Each entry prints the ordinary command it runs, so the menu is also a way to learn the command line.

## The jrs-upgrade home

Everything the tool stores lives in one directory: the configuration, the run journal (`state.db`), snapshots and backups, secrets and logs. It is `--home <dir>`, else `JRS_UPGRADE_HOME`, else `%ProgramData%\jrs-upgrade` (Windows) or `/var/lib/jrs-upgrade` (Linux). An upgrade's backups and full export go there, so give it room. `jrs-upgrade home show` says how much is free, and `jrs-upgrade home set <dir>` moves it.

## Secrets

Passwords are never written in `config.yaml`; it holds references:
- `env:NAME`: an environment variable;
- `file:/path`: an owner-only file;
- `enc:NAME`: the encrypted store, managed with `jrs-upgrade secrets set NAME`.

Every output stream passes a redaction filter, so configured secrets never appear in text, `--json`, logs or support bundles.

## Next

[[Upgrade Workflow]] · [[Customization Analysis]] · [Operator guide](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/operator-guide.md)

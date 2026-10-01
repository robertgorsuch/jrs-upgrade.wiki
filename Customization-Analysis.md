# Customization Analysis

## Record what the site changed

```
jrs-upgrade customizations scan --vendor <distribution of the running version> --register
```

The installed webapp is compared with the vendor's untouched copy of the same version, given as the unpacked distribution, its webapp directory or the `.war` (read as a stream, never unpacked). Each file that differs is one of:
- `CHANGED` or `ADDED`: a customization;
- `INSTALLER`: a file the installer fills with site values, never registered;
- `REMOVED`: only in the vendor's copy.

Registered customizations are re-applied by an upgrade where the vendor left the file alone, and reported as a `CONFLICT` with a diff where it did not. `scripts/` is the `jasperserver-ui` webpack overlay: rebuild it from source rather than relying on per-file re-application.

## What becomes of each change on the target

```
jrs-upgrade customizations scan --vendor <running> --target <target distribution> [--merge-dir <dir>]
```

| Finding | What it says |
|---|---|
| **Jars** | Every jar under `WEB-INF/lib` the vendor copy lacks or the site patched gets a verdict: `DROP` (the target ships it, as new or newer), `KEEP` (the target ships nothing like it), `REPLACE` (a named rule, such as the Progress `TI*.jar` drivers 9.0 no longer ships), `REVIEW` (the target ships an older version) or `UNRESOLVED` (no coordinates, never guessed) |
| **Vendor classes** | Every `com.jaspersoft.*` or `net.sf.jasperreports.*` type the site's code extends, implements or uses: `PRESENT` (naming the target jar), `MOVED` (naming its new package) or `MISSING`. For a 10.x target, the jars that need a Jakarta EE recompile |
| **Relocations** | Files and settings that moved, with where they went. For example, `WEB-INF/ehcache.xml` was removed in 10.0, and the cache provider is now `appCacheType` in `default_master.properties` |
| **Constructs** | Constructs inside override Spring XML, `web.xml` and CSRFGuard properties that the target handles differently, with file and line. For example, `annotatedClasses` on the vendor `sessionFactory` must move to the `persistence.xml` mechanism |
| **Merges** | A line-by-line three-way merge of each changed file the target also ships. `--merge-dir` writes `.base`, `.mine`, `.theirs`, `.merged` and `.patch` per file |

The upgrade plan applies the same rules to the registered customizations, and the reconcile step adds the relocation hint to a conflict.

Nothing is loaded or run: jars are read as streams, class files through their constant pool, and XML without fetching any DTD or entity.

## The rules

The jar verdicts, relocations and constructs are data in `src/main/resources/compat/matrix.yaml`, not code. Each rule applies between a `from` and a `to` version range and names its source. Adding a rule for a new release line is a data change ([ADR-0003](https://github.com/robertgorsuch/jrs-upgrade/blob/main/docs/decisions/0003-customization-findings-against-the-target.md)). The bundled rules come from the NGRA 8.2 to 10.1 guide. Checking them against real packages is [#15](https://github.com/robertgorsuch/jrs-upgrade/issues/15), and adding vendor guide pages to their sources is [#16](https://github.com/robertgorsuch/jrs-upgrade/issues/16).

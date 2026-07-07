# Configuration

PowerNukkitX 3.0.0 has a single primary config file, **`pnx.yml`**, backed by the [okaeri-configs](https://github.com/OkaeriPoland/okaeri-configs) library. Its schema is defined in Java as `cn.nukkit.config.ServerSettings` (`src/main/java/cn/nukkit/config/ServerSettings.java`) plus one class per section under `config/category/`. Legacy Nukkit files (`nukkit.yml` + `server.properties`) are still recognized, but only to auto-migrate them into `pnx.yml` on first boot. Plugins get their own separate config mechanism via `utils/Config.java` and `PluginBase.getConfig()`.

This page covers the file layout, how config is loaded at boot and read at runtime, the legacy migration path, the first-run `SetupWizard`, and the generic plugin `Config` utility. See [01-getting-started.md](01-getting-started.md) for build/run basics, [15-plugins.md](15-plugins.md) for the plugin lifecycle, and [21-utilities-and-internals.md](21-utilities-and-internals.md) for other utilities.

## Where files live

Everything is rooted at the **data path**, which is the process working directory. `Nukkit` sets `DATA_PATH = System.getProperty("user.dir") + "/"` and `PLUGIN_PATH = DATA_PATH + "plugins"` (`Nukkit.java:60-62`). So relative to where you launch the server:

| Path | Purpose |
| --- | --- |
| `pnx.yml` | Primary server config (this page). |
| `worlds/` | LevelDB worlds (see [07-levels-and-worlds.md](07-levels-and-worlds.md)). |
| `players/` | Player data (when `save-player-data` is on). |
| `plugins/` | Plugin jars; each plugin gets `plugins/<Name>/`. |
| `nukkit.yml`, `server.properties` | Legacy — migrated then deleted (see below). |
| `backup/` | Where the legacy files are copied before migration. |

## `pnx.yml` structure

`ServerSettings` is an `OkaeriConfig` whose fields are the top-level YAML sections. Each field has a `@CustomKey` that sets the YAML key and a `@Comment` holding a language key (the comment text is translated per the selected language when the file is written). The top-level sections (`ServerSettings.java:15-53`):

| YAML key | Class | Covers |
| --- | --- | --- |
| `settings` | `BaseSettings` | IP/port, MOTD, max players, default level, allow-list, language, autosave, Xbox auth. |
| `player-settings` | `PlayerSettings` | Player data saving, skin-change cooldown, movement checks, spawn radius. |
| `gameplay-settings` | `GameplaySettings` | Gamemode, difficulty, PvP, view distance, nether/end, redstone, experiments. |
| `misc-settings` | `MiscSettings` | Terra generator toggle, spark, metrics, API-check bypass. |
| `level-settings` | `LevelSettings` | Tick rates, level threading, chunk unload delay, entity spawn cap, worker threads. |
| `chunk-settings` | `ChunkSettings` | Chunk send/spawn limits, tick radius, light updates, generation queue. |
| `network-settings` | `NetworkSettings` | Compression, encryption, query, packet limits, rate-limit + botnet sub-sections. |
| `debug-settings` | `DebugSettings` | Log level, per-packet debug list, deprecation verbosity. |
| `performance-settings` | `PerformanceSettings` | Async worker count, base TPS, registry cache, freeze-array tuning. |
| `config` | `ConfigSettings` | `version` — the config schema version used by the updater. |

### Selected `settings` (base) keys

Defaults from `BaseSettings.java`:

| YAML key | Field | Default |
| --- | --- | --- |
| `ip` | `ip` | `0.0.0.0` |
| `port` | `port` | `19132` |
| `max-players` | `maxPlayers` | `20` |
| `default-level-name` | `defaultLevelName` | `world` |
| `allow-list` | `allowList` | `false` (whitelist toggle) |
| `motd` / `sub-motd` | `motd` / `subMotd` | `PowerNukkitX Server` / `powernukkitx.org` |
| `language` | `language` | `eng` |
| `auto-save` / `autosave-delay` | `autoSave` / `autosaveDelay` | `true` / `6000` ticks |
| `xbox-auth` | `xboxAuth` | `true` |

### Selected `gameplay-settings` keys

From `GameplaySettings.java`: `gamemode` (`0`), `difficulty` (`1`), `pvp` (`true`), `view-distance` (`8`), `spawn-protection` (`16`), `hardcore` (`false`), `allow-nether`/`allow-the-end` (`true`), `enable-redstone` (`true`), `enable-mob-ai` (`true`), `server-authoritative-movement` (`"server-auth"` → mapped to mode `1` in `Server.java:422-427`), and an `experiments` list enabling data-driven biomes, gametest, jigsaw structures, etc.

### Nested network sub-sections

`NetworkSettings` embeds two further `OkaeriConfig` objects (`NetworkSettings.java:45-51`):

- `rate-limit` (`RateLimitSettings`) — per-connection inbound packet, command, chat, form, and movement caps (defaults 1500/s inbound, 500/tick, etc.).
- `botnet` (`BotnetSettings`) — connection-flood detection with auto-blocking (disabled by default).

## Loading at boot

The `Server` constructor loads config in a fixed order (`Server.java:324-379`):

1. **`convertLegacyConfiguration()`** runs first, in a loop, migrating any legacy files (see next section).
2. The language is resolved: from the `WizardConfig` (first run), a `--language` argument, an existing `pnx.yml`'s `settings.language`, or `eng` (`Server.java:330-346`).
3. **okaeri builds `ServerSettings`** via `ConfigManager.create(...)` with a `YamlSnakeYamlConfigurer`, bound to `pnx.yml`, with `withRemoveOrphans(true)` (stale keys are dropped), `saveDefaults()` (writes the file with defaults + translated comments if missing), and `load(true)` (`Server.java:349-356`). This is what generates `pnx.yml` when it does not exist.
4. If a wizard config is present, its MOTD/port/gamemode/etc. are written into the settings and saved (`Server.java:358-377`).
5. **`updateConfiguration()`** runs the version updater loop (see [Config version migration](#config-version-migration)).

The log level is applied from `debug-settings.level` right after load (`Server.java:392-397`).

## Reading config at runtime

There is no `Server.getConfig()` in 3.0.0. Instead `Server.getSettings()` returns the live `ServerSettings`, and code reads through fluent accessors (Lombok `@Accessors(fluent = true)` — the getter is the field name, no `get` prefix):

```java
Server server = Server.getInstance();
int viewDistance = server.getSettings().gameplaySettings().viewDistance();
boolean pvp       = server.getSettings().gameplaySettings().pvp();
String motd       = server.getSettings().baseSettings().motd();
```

Setters share the same fluent style and return the object:

```java
server.getSettings().baseSettings().motd("New MOTD");
server.getSettings().save();   // persist back to pnx.yml
```

Real examples in the tick loop and shutdown: `getSettings().levelSettings().baseTickRate()` (`Server.java:1056`), `getSettings().miscSettings().shutdownMessage()` (`Server.java:879`), `getSettings().playerSettings().savePlayerData()` (`Server.java:2020`). `Server.java:885` calls `getSettings().save()` on shutdown.

## Legacy configs (`nukkit.yml` + `server.properties`)

Older Nukkit installs used a YAML `nukkit.yml` (structured settings) and a Java-properties `server.properties` (flat key/value). PowerNukkitX no longer maintains these as live config — they exist only for one-shot migration:

- **Detection.** `Nukkit.main` treats a data path with both files present (and no `pnx.yml`) as a legacy install and skips the setup wizard (`Nukkit.java:167-174`).
- **Migration.** `Server.convertLegacyConfiguration()` copies both files into `backup/`, runs `ConfigUpdater.update("1.0.0", this)`, then deletes the originals (`Server.java:664-690`). The loop repeats until no legacy pair remains.
- **Schemas** for parsing the old files live in `config/legacy/`: `LegacyServerSettings` mirrors the old `nukkit.yml` sections (`config/legacy/LegacyServerSettings.java`), while `LegacyServerProperties` wraps `server.properties` using the generic `Config` utility in `PROPERTIES` mode, with `LegacyServerPropertiesKeys` enumerating the recognized keys (`motd`, `server-port`, `gamemode`, `difficulty`, `pvp`, `level-name`, `xbox-auth`, …).

After migration the server runs purely off `pnx.yml`; the legacy files are gone.

### Config version migration

`ConfigSettings.version` (default `3.0.0`) records the schema version. `ConfigUpdater` holds an ordered list of `Updater`s — `ConfigUpdaterLegacy` (converts legacy files) and `ConfigUpdater_3_0_0` (`config/updater/ConfigUpdater.java:10-13`). On boot, `updateConfiguration()` calls `ConfigUpdater.update(...)` when the stored version is older than the latest updater; each updater runs in sequence, then the new version string is written back and saved (`ConfigUpdater.java:22-32`).

## First-run setup wizard

When none of `pnx.yml`, the legacy pair, or `--skip-setup` are present, `Nukkit.main` launches the interactive **`SetupWizard`** (`Nukkit.java:174-187`, `wizard/SetupWizard.java`). It uses JLine for prompts with auto-completion and runs this flow (`SetupWizard.run`, line 105):

1. **Language selection** — reads `language/language.list` from resources (`code => name` pairs) and prompts for a 3-letter code, validated against `^[a-z]{3}$` (`SetupWizard.java:33,633-653`). A `--language` arg pre-fills it.
2. **License acceptance** — mandatory LGPL v3 prompt; declining calls `System.exit(1)` (`SetupWizard.java:111-118`). `--accept-license` auto-accepts.
3. **Skip prompt**, then (if not skipped) **server config**: MOTD, port (1–65535), gamemode (0–3), max players, operators, whitelist + whitelisted players, and query toggle (`configureServerComplete`, line 299).
4. A summary with local/external IP, then waits for ENTER to start.

The collected answers land in a `WizardConfig` POJO (defaults: port `19132`, MOTD `"PowerNukkitX Server"`, gamemode `0`, max players `20`, query on — `wizard/WizardConfig.java`). `Nukkit` passes it into the `Server` constructor, which copies the fields into the freshly generated `ServerSettings` (`Server.java:358-365`). Command-line `--server-name` / `--port` pre-seed the wizard and mark those prompts as already answered.

With `--skip-setup` but no config, the wizard is still constructed just to show the license prompt (unless `--accept-license`), then a default `WizardConfig` is used (`Nukkit.java:188-210`).

## Plugin config (`utils/Config` + `PluginBase`)

Plugins do **not** use `ServerSettings`. They get the generic `cn.nukkit.utils.Config` (`src/main/java/cn/nukkit/utils/Config.java`), a multi-format key/value store. It supports several types, auto-detected by file extension (`Config.java:36-68`):

| Constant | Value | Extensions |
| --- | --- | --- |
| `Config.PROPERTIES` / `CNF` | `0` | `.properties`, `.conf`, `.config` |
| `Config.JSON` | `1` | `.js`, `.json` |
| `Config.YAML` | `2` | `.yml`, `.yaml` |
| `Config.ENUM` | `5` | `.txt`, `.list`, `.enum` |
| `Config.DETECT` | `-1` | detect from extension |

Values are read with dotted paths and typed getters, e.g. `getString("a.b", def)`, `getInt`, `getBoolean`, `getList`, `getSection` (backed by `ConfigSection`, a `LinkedHashMap`). `set(path, value)` writes, `save()` / `reload()` persist. `PowerNukkitX` itself uses it in `PROPERTIES` mode for legacy `server.properties` (`config/legacy/LegacyServerProperties.java:16`).

`PluginBase` wires this to a per-plugin `config.yml` (`plugin/PluginBase.java`):

- `getConfig()` — lazily calls `reloadConfig()` and returns the `Config` for `plugins/<Name>/config.yml` (`PluginBase.java:154,248-254`).
- `saveDefaultConfig()` — copies the plugin jar's bundled `config.yml` resource to the data folder only if the file does not yet exist (`PluginBase.java:264-268`).
- `saveResource(name, replace)` — extracts any bundled resource into the plugin data folder (`PluginBase.java:225-246`).
- `reloadConfig()` — reloads from disk and seeds defaults from the bundled `config.yml` (`PluginBase.java:271-287`); `saveConfig()` writes back.

Typical plugin `onEnable`:

```java
saveDefaultConfig();                       // extract bundled config.yml on first run
int spawnRate = getConfig().getInt("spawn-rate", 20);
getConfig().set("last-start", System.currentTimeMillis());
saveConfig();
```

## Changing key settings

- **Edit `pnx.yml`** directly (restart to apply) — this is the normal path for MOTD, port, view distance, difficulty, whitelist, etc. Comments are regenerated on save, so hand-added comments are lost.
- **Programmatically** via `Server.getInstance().getSettings().<section>().<field>(value)` then `getSettings().save()`.
- **First-time interactive** via the setup wizard, or bypass it with `--skip-setup` (and optionally `--accept-license`, `--language`, `--server-name`, `--port`).
- Deleting `pnx.yml` regenerates it with defaults on next boot; unrecognized keys are silently removed because `withRemoveOrphans(true)` is set.

## Related

- [01-getting-started.md](01-getting-started.md) — build, run, and command-line arguments
- [07-levels-and-worlds.md](07-levels-and-worlds.md) — worlds directory and level tick settings
- [09-network-and-protocol.md](09-network-and-protocol.md) — compression/encryption and rate-limit settings
- [15-plugins.md](15-plugins.md) — plugin lifecycle and `PluginBase`
- [18-permissions.md](18-permissions.md) — operators and permission config
- [21-utilities-and-internals.md](21-utilities-and-internals.md) — the `Config`/`ConfigSection` utilities and i18n

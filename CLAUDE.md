# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

PowerNukkitX is third-party server software for **Minecraft: Bedrock Edition**, written in Java 21. It is a fork/descendant of Nukkit; the root package is still `cn.nukkit`. The server speaks the Bedrock RakNet/Bedrock protocol, loads LevelDB worlds, and hosts a Java plugin API.

## Documentation

The docs are mid-migration and mostly unreliable — **treat the code in this repo as the source of truth**, especially for the 3.0.0 API (the `Registries` system, `pnx.yml` config, custom content), which predates most published docs.

- `https://docs.powernukkitx.org` — **broken** (redirect loop). Don't rely on it.
- [`PowerNukkitX/docs-`](https://github.com/PowerNukkitX/docs-) — **archived** (read-only) but has the *most complete* content. Its `pages/` folder (MDX) still holds the real plugin-development, custom-block/item, and Maven-setup guides. Read it directly on GitHub.
- [`PowerNukkitX/docs`](https://github.com/PowerNukkitX/docs) — the **active** rewrite (hosted at [docs-pnx.pages.dev](https://docs-pnx.pages.dev/)), but still "under construction": only intro/install/config so far.
- JavaDoc: run `./gradlew javadoc` for the current version. The published [javadoc.io](https://javadoc.io/doc/cn.powernukkitx/powernukkitx/latest/index.html) is an older release and out of date.

## Build & test

Requires **JDK 21** (GraalVM recommended). The build is Gradle (Kotlin DSL) with a `gradlew` wrapper.

```sh
./gradlew buildSkipChores      # first full build (compile + shadowJar, no tests/docs)
./gradlew buildFast            # fast incremental build (compile + jar only, no shadow/tests/docs)
./gradlew shadowJar            # produce distributable build/powernukkitx.jar
./gradlew clean                # clean build dir (also deletes generated pnx.yml, terra/, services/)
```

- `shadowJar` output is `build/powernukkitx.jar` (main class `cn.nukkit.JarStart`). Runtime dependency jars are copied to `build/libs/` by `copyDependencies`.
- The server **cannot be launched with a bare `java -jar`** — `JarStart` checks for the libs on the classpath and refuses. Use the [startup scripts](https://github.com/PowerNukkitX/scripts).

### Tests

```sh
./gradlew test                              # run all tests (JUnit 5)
./gradlew test --tests "cn.nukkit.level.LevelTest"          # single test class
./gradlew test --tests "cn.nukkit.block.BlockStateTest.BlockStateTest_initStates"  # single method
./gradlew build -PskipTests                 # skip tests entirely (property gate)
```

- JUnit 5 (Jupiter) + Mockito. Tests that need a running-server context annotate with `@ExtendWith(GameMockExtension.class)` (`src/test/java/cn/nukkit/GameMockExtension.java`), which mocks `Server.getInstance()`, initializes the registries, and provides injectable params (`TestPlayer`, `Level`, `BlockRegistry`, `TestPluginManager`).
- Coverage runs via JaCoCo and is finalized after `test` (`jacocoTestReport`, XML only).
- Tests fork a fresh JVM every 100 tests and run with `--add-opens` for `java.base`.

## Architecture (big picture)

### Startup flow
`JarStart.main` → `Nukkit.main` (arg parsing, log4j setup, first-run `SetupWizard`) → `new Server(...)`. **`Server`** (`cn.nukkit.Server`) is the god-object singleton (`Server.getInstance()`) that owns the tick loop, levels, players, scheduler, network, plugin manager, command map, and config. Most subsystems reach global state through `Server.getInstance()`.

### Registries — the central content system
`cn.nukkit.registry.Registries` holds static singleton registries for all game content: `BLOCK`, `ITEM`, `ENTITY`, `BLOCKSTATE`, `BLOCKENTITY`, `BIOME`, `RECIPE`, `CREATIVE`, `EFFECT`, `POTION`, `FUEL`, generators/features/populators, etc. Each implements `IRegistry` with `init()` / `register()` / `get()` / `reload()` / `trim()`.

- **Registration order matters.** Registries are initialized in a specific sequence at server boot (and mirrored in `GameMockExtension` for tests): entities → block entities → blocks → enchantments → item runtime IDs → items → creative → biomes → recipes → etc.
- Content classes are registered in bulk inside each registry (e.g. `BlockRegistry` maps identifiers like `minecraft:stone` to `BlockStone` constructors via fast-reflection). To add a vanilla block/item/entity, add the class **and** register it in the matching registry.
- Game data (block palettes, runtime-id mappings, recipes) is loaded from `src/main/resources/gamedata/` and `src/main/resources/mappings/` as NBT/JSON at init time.

### Key packages under `src/main/java/cn/nukkit/`
- `block/` — one class per block (`BlockStone`, `BlockAcaciaDoor`, …); `block/property/` holds `BlockState` and typed block properties (the Bedrock block-state model).
- `item/` — one class per item; `item/customitem/` and `block/customblock/` provide the **custom content API** (`CustomItem`/`CustomBlock` + `*Definition`) for plugins to define new blocks/items.
- `entity/` — entity hierarchy; behavior/AI lives under entity subpackages (vanilla-like mob AI).
- `level/` — worlds. `Level` is a loaded world; `level/format/leveldb/` is the LevelDB world provider; `level/generator/` includes the Terra generator (`level/generator/terra/`); chunk management via `PlayerChunkManager`.
- `network/` — `Network` + `network/protocol/` (Bedrock packets), `network/process/` (packet handlers, session/auth via `ClientChainData`), `network/connection/` (RakNet/Bedrock transport).
- `command/` — command framework; `command/defaults/` are the built-in vanilla commands; `SimpleCommandMap` dispatches.
- `plugin/` — plugin loading. `PluginBase` is the base class for Java plugins; `JavaPluginLoader` loads them; `PluginManager` handles registration and events; `plugin/annotation/` provides annotation-based command/event/task registration (`@EventListener`, `@CommandDefinition`, `@ScheduleTask`, processed by `PluginAnnotationProcessor`).
- `event/` — event system (`HandlerList`, `RegisteredListener`); events are the primary plugin extension point.
- `inventory/`, `blockentity/`, `scheduler/`, `scoreboard/`, `form/`, `dialog/` — corresponding subsystems.
- `nbt/` — NBT tag implementation used throughout for serialization.
- `config/` — server config via okaeri-configs (`ServerSettings`, YAML). Main config file is `pnx.yml`; legacy `nukkit.yml` + `server.properties` are still recognized.
- `lang/` — i18n; language files in `src/main/resources/language/`.
- `api/` — annotation markers (`@UsedByReflection`, `@DoNotModify`, `@Since`, deprecation helpers). Respect these: `@UsedByReflection` fields/methods are referenced reflectively and must not be renamed/removed.

### Concurrency & performance notes
- Lombok is used heavily (`@Slf4j`, `@Getter`, etc.) — annotation processing is required; expect generated getters/setters/loggers.
- fastutil primitive collections and `me.sunlan.fastreflection` (fast reflection) are used in hot paths (registries, block state). Prefer these existing patterns over boxing/standard reflection in performance-sensitive code.
- Netty is configured `unpooled`; IPv4 is forced (`java.net.preferIPv4Stack`); LevelDB uses mmap.

## Conventions (from CONTRIBUTING.md)

- Match the surrounding code style; keep PRs focused and minimal (no unrelated reformatting/whitespace changes).
- Add/update Javadoc for public API you introduce or change.
- No dead code, commented-out blocks, or debug logging in commits.
- Commit messages use conventional prefixes, e.g. `fix: prevent crash when chunk loads before world init`.
- **All changes must be tested by starting the server** before a PR — human testing is required.

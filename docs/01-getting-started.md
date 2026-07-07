# Getting Started

PowerNukkitX is third-party server software for Minecraft: Bedrock Edition, written in Java 21 with the root package `cn.nukkit`. This guide covers what you need to build, run, and test the server from source, plus a map of the codebase so you know where things live.

## Prerequisites

- **JDK 21** is mandatory. The build enforces it via a Gradle toolchain (`build.gradle.kts:94`) and `sourceCompatibility`/`targetCompatibility` are pinned to `VERSION_21` (`build.gradle.kts:29`). GraalVM's JDK 21 distribution is recommended.
- A working Git checkout of the repo. No global Gradle install is needed — use the bundled `gradlew` / `gradlew.bat` wrapper.
- The build allocates up to 4 GB heap for the Gradle daemon (`gradle.properties:8`) and forks a 2 GB JVM for `compileJava` (`build.gradle.kts:166`), so budget a few GB of free RAM.

## Build commands

The build is Gradle with the Kotlin DSL. Custom aggregate tasks are defined in `build.gradle.kts`:

| Command | Task definition | What it produces |
| --- | --- | --- |
| `./gradlew buildFast` | `build.gradle.kts:128` | Fast incremental dev build: `compileJava` + `processResources` + `classes` + `jar`. No shadow jar, no tests, no docs. |
| `./gradlew buildSkipChores` | `build.gradle.kts:134` | Same as `buildFast` plus `shadowJar`. Use for the first full build. |
| `./gradlew shadowJar` | `build.gradle.kts:234` | The distributable fat jar `build/powernukkitx.jar` (main class `cn.nukkit.JarStart`). Also runs `copyDependencies`. |
| `./gradlew buildForGithubAction` | `build.gradle.kts:140` | CI variant of `buildSkipChores` (compile + resources + jar + shadow, no tests). |
| `./gradlew build` | `build.gradle.kts:146` | Standard Gradle build; also depends on `shadowJar`. |
| `./gradlew clean` | `build.gradle.kts:151` | Deletes `build/` **and** the generated `pnx.yml`, `terra/`, and `services/` in the working dir. |
| `./gradlew javadoc` | `build.gradle.kts:286` | Public-API JavaDoc for the current version. |

Notes on the outputs:

- `shadowJar` writes to the build directory root as `powernukkitx.jar` (`build.gradle.kts:264`), not `build/libs/`. The manifest sets `Main-Class` to `cn.nukkit.JarStart` (`build.gradle.kts:239`).
- `copyDependencies` (`build.gradle.kts:271`) copies every runtime dependency jar into `build/libs/`. These loose jars are required at runtime — see below.

## Why you cannot use a bare `java -jar`

`JarStart.main` is the real entry point (`src/main/java/cn/nukkit/JarStart.java:9`). Before delegating to `Nukkit.main`, it probes the classpath for a known dependency class (`joptsimple.OptionSpec`). If that class is missing it prints "Do NOT use java -jar to run PowerNukkitX!" and exits (`JarStart.java:11-18`). The shadow jar deliberately does not bundle everything needed as a standalone launch; the server expects its dependency jars on the classpath (the ones `copyDependencies` places in `build/libs/`).

Use the official startup scripts instead: [`PowerNukkitX/scripts`](https://github.com/PowerNukkitX/scripts) (the local `scripts/` folder in this repo is unrelated helper scripting). Those scripts assemble the correct classpath and launch `cn.nukkit.JarStart`.

## Running tests

Tests are JUnit 5 (Jupiter) with Mockito, configured in `build.gradle.kts:180`.

```sh
./gradlew test                                              # all tests
./gradlew test --tests "cn.nukkit.level.LevelTest"          # one class
./gradlew test --tests "cn.nukkit.block.BlockStateTest.BlockStateTest_initStates"  # one method
./gradlew build -PskipTests                                 # skip tests entirely
```

- `-PskipTests` works because every `Test` task is gated on `!project.hasProperty("skipTests")` (`build.gradle.kts:207`).
- The test JVM runs with `--add-opens java.base/java.lang` and `java.base/java.io`, a 1 GB heap, and forks a fresh JVM every 100 tests (`build.gradle.kts:182`, `:193`).
- JaCoCo coverage (XML only) is generated automatically after `test` via `jacocoTestReport` (`build.gradle.kts:204`, `:211`).
- Tests needing a live-server context annotate with `@ExtendWith(GameMockExtension.class)` (`src/test/java/cn/nukkit/GameMockExtension.java`). The extension mocks `Server.getInstance()`, initializes the registries in the correct boot order, and injects params such as `TestPlayer`, `Level`, and `BlockRegistry`. See [02-architecture-overview.md](02-architecture-overview.md) and [03-registries.md](03-registries.md) for why registry init order matters.

## Project layout

Top-level directories:

| Path | Contents |
| --- | --- |
| `src/main/java/cn/nukkit/` | All server source (see package table below). |
| `src/main/resources/` | Game data, mappings, language files, packaged assets. |
| `src/test/java/` | JUnit 5 tests and `GameMockExtension`. |
| `gradle/` | Wrapper and the version catalog (`libs.versions.toml`). |
| `docs/` | This documentation set. |
| `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` | Build configuration. |

### `cn.nukkit` sub-packages

| Package | Responsibility | Guide |
| --- | --- | --- |
| `registry` | The central content registry system (`Registries` + per-type `IRegistry` implementations). | [03-registries.md](03-registries.md) |
| `block` | One class per block, plus `block/property/` (the Bedrock `BlockState` model) and `block/customblock/`. | [04-blocks.md](04-blocks.md) |
| `item` | One class per item, plus `item/customitem/` for the custom-item API. | [05-items.md](05-items.md) |
| `entity` | Entity hierarchy and mob AI/behavior subpackages. | [06-entities.md](06-entities.md) |
| `level` | Worlds: `Level`, LevelDB provider (`level/format/leveldb/`), generators (`level/generator/`, incl. Terra), chunk management. | [07-levels-and-worlds.md](07-levels-and-worlds.md) |
| `blockentity` | Tile-entity implementations (chests, signs, furnaces, ...). | [08-block-entities.md](08-block-entities.md) |
| `network` | Bedrock protocol: packets (`network/protocol/`), handlers (`network/process/`), RakNet transport (`network/connection/`). | [09-network-and-protocol.md](09-network-and-protocol.md) |
| `command` | Command framework and built-in commands (`command/defaults/`). | [11-commands.md](11-commands.md) |
| `inventory` | Inventory types and windows. | [12-inventory.md](12-inventory.md) |
| `recipe` | Crafting/smelting recipe definitions and matching. | [13-recipes.md](13-recipes.md) |
| `form`, `dialog` | Player UI forms and NPC dialogs. | [14-forms-and-dialogs.md](14-forms-and-dialogs.md) |
| `plugin` | Java plugin loading (`PluginBase`, `JavaPluginLoader`, `PluginManager`, annotation processing). | [15-plugins.md](15-plugins.md) |
| `event` | Event system (`HandlerList`, `RegisteredListener`) — the primary plugin extension point. | [16-events.md](16-events.md) |
| `scheduler` | Task scheduler (`ServerScheduler`, async/sync tasks). | [17-scheduler.md](17-scheduler.md) |
| `permission` | Permissions and ban lists. | [18-permissions.md](18-permissions.md) |
| `config` | Server config via okaeri-configs (`ServerSettings`, YAML → `pnx.yml`). | [19-configuration.md](19-configuration.md) |
| `nbt` | NBT tag implementation used across serialization. | [20-nbt.md](20-nbt.md) |
| `math`, `utils`, `metadata`, `tags` | Vectors/AABB math, general utilities, metadata, block/item tag groups. | [21-utilities-and-internals.md](21-utilities-and-internals.md) |
| `scoreboard`, `positiontracking`, `energy`, `education`, `metrics`, `console`, `ddui`, `resourcepacks`, `wizard` | Scoreboards, position-tracking DB, redstone-like energy, education-edition features, bStats metrics, console/terminal, DDUI, resource-pack serving, and the first-run setup wizard. | [21-utilities-and-internals.md](21-utilities-and-internals.md) |
| `api` | Annotation markers (`@UsedByReflection`, `@DoNotModify`, `@Since`). Respect these — `@UsedByReflection` members are referenced reflectively and must not be renamed. | [21-utilities-and-internals.md](21-utilities-and-internals.md) |
| `lang` | i18n (`BaseLang`) backed by `src/main/resources/language/`. | [21-utilities-and-internals.md](21-utilities-and-internals.md) |

Player lifecycle (join/auth/spawn/quit) spans `network`, `entity`, and `Server`; see [10-player-lifecycle.md](10-player-lifecycle.md).

## Key resource directories

Loaded from `src/main/resources/` at init time (see [03-registries.md](03-registries.md)):

| Directory | Contents |
| --- | --- |
| `gamedata/` | Block palettes, runtime-id data, recipes, creative contents, skin geometry, and legacy conversion data (NBT/JSON). |
| `mappings/` | Identifier ↔ runtime-id and legacy mappings, e.g. `blocks.json`, `biomes.json`, `level_sound_id_map.json`. |
| `language/` | Per-locale translation files (`eng`, `chs`, `deu`, ...) used by `cn.nukkit.lang.BaseLang`. |
| `structures/` | Bundled NBT structure templates. |

## Configuration and first run

- The main config file is `pnx.yml`, written to the server's working directory. Legacy `nukkit.yml` + `server.properties` are still recognized. Config is modeled with okaeri-configs (`ServerSettings`). See [19-configuration.md](19-configuration.md).
- On first launch, `Nukkit.main` checks for `pnx.yml`; if it is absent (and no legacy config exists and `--skip-setup` was not passed), it runs the interactive `SetupWizard` (`src/main/java/cn/nukkit/Nukkit.java:169-187`). The wizard collects language, MOTD, and port, and requires license acceptance.
- Pass `--skip-setup` to bypass the wizard and use defaults; `--accept-license` auto-accepts the license (`Nukkit.java:116-117`). Other useful flags include `--language`, `--server-name`, and `--disable-ansi`.
- Because `clean` deletes the generated `pnx.yml`, the wizard runs again after a clean unless you keep a copy.

## Contributing conventions

From [CONTRIBUTING.md](../CONTRIBUTING.md):

- Match the surrounding code style; keep PRs focused and minimal — no unrelated reformatting or whitespace churn.
- Add/update JavaDoc for any public API you introduce or change.
- No dead code, commented-out blocks, or debug logging in commits.
- Use conventional commit messages, e.g. `fix: prevent crash when chunk loads before world init`.
- **All changes must be tested by starting the server** before opening a PR — human testing is required, and CI/automated tests alone are not sufficient.
- Be transparent about AI-tool usage, and do not post LLM-generated prose in PR descriptions or discussions.

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — startup flow and the `Server` god-object.
- [03-registries.md](03-registries.md) — the content registry system and init order.
- [15-plugins.md](15-plugins.md) — writing and loading plugins.
- [19-configuration.md](19-configuration.md) — `pnx.yml` and `ServerSettings`.

# Utilities and Internals

This is a guided tour of the support packages that underpin everything else but don't warrant a guide of their own: geometry and RNG primitives (`math/`), general-purpose helpers (`utils/`), API markers (`api/`), the metadata store (`metadata/`), i18n (`lang/`), scoreboards (`scoreboard/`), content tags (`tags/`), and a handful of small niche packages. Treat the code as the source of truth — this doc points you at the high-value classes and the `path:line` where the behavior lives.

## `math/` — geometry and RNG primitives

The vector and geometry types are used in nearly every subsystem (blocks, entities, levels, network). They are deliberately **mutable and public-field** for performance in hot paths.

| Type | File | What it is |
|------|------|-----------|
| `Vector3` | `math/Vector3.java` | Mutable `double x,y,z`. The workhorse position/direction type. Public fields plus getters; `getFloorX/Y/Z()`, `getChunkX/Z()` (`>>4`), `getChunkVector()`. Constants `ZERO`, `HALF`, `ONE` (`Vector3.java:14-16`). |
| `Vector3f` / `Vector2f` | `math/Vector3f.java` | `float`-precision variants used where the Bedrock protocol sends floats. |
| `Vector2` | `math/Vector2.java` | 2D `double x,y`. |
| `BlockVector3` | `math/BlockVector3.java` | Integer block coordinates. `setComponentsAdding(pos, face)` computes the neighbor block in a direction (`BlockVector3.java:27-32`). |
| `ChunkVector2` | `math/ChunkVector2.java` | Integer `(chunkX, chunkZ)` pair; the natural key for chunk maps. |
| `BlockFace` | `math/BlockFace.java` | Enum of the six faces `DOWN,UP,NORTH,SOUTH,WEST,EAST` with index, opposite index, horizontal index, `Axis`, `AxisDirection`, and a unit `Vector3` (`BlockFace.java:15-20`). `fromIndex`, `fromHorizontalIndex`, `getOpposite`, `rotateY`, `getUnitVector`. |
| `AxisAlignedBB` | `math/AxisAlignedBB.java` | Interface for bounding boxes; `SimpleAxisAlignedBB` is the impl. `intersectsWith(bb)` (`AxisAlignedBB.java:172`) and ray tests `calculateIntercept(pos1,pos2)` (`AxisAlignedBB.java:249`) drive collision and targeting. |
| `NukkitMath` | `math/NukkitMath.java` | Fast integer floor/ceil (`floorDouble`, `ceilDouble`, `floorFloat`), `round`, `clamp`-style helpers — used to avoid `Math.floor` boxing/branching in tight loops. |
| `MathHelper` | `math/MathHelper.java` | Trig lookup tables (`sin`/`cos`) and `abs`, ported from vanilla for cheap approximate math. |

`BlockFace` is the canonical way to express "which side": `block.getSide(BlockFace.UP)`, redstone wiring, facing state, etc. Prefer it over ad-hoc integer directions.

### Randomness

- `utils/random/NukkitRandom.java` — the seedable world/generation RNG. Backed by Apache Commons RNG (`RandomSource.MT` / Mersenne Twister) with a Gaussian sampler; `setSeed`, `nextInt`, `nextRange`, `fork()` for deterministic sub-streams (`NukkitRandom.java:13-45`). Use this for anything that must reproduce from a world seed.
- `utils/random/RandomSourceProvider.java` — the interface the generators depend on, so alternative RNGs can be injected.
- `Utils.random` (`utils/Utils.java:48`) is a shared `SplittableRandom` for cheap non-deterministic rolls where reproducibility does not matter.

## `utils/` — general-purpose helpers

A large grab-bag. The widely-used ones:

| Class | File | Role |
|-------|------|------|
| `Config` | `utils/Config.java` | Multi-format config reader/writer (`PROPERTIES`, `JSON`, `YAML`, `ENUM` — auto-detected by extension, `Config.java:36-68`). Backed by `ConfigSection` (a dotted-path `LinkedHashMap`). This is what plugins get from `PluginBase.getConfig()`. See [19-configuration.md](19-configuration.md). |
| `ConfigSection` | `utils/ConfigSection.java` | Nested map with `getString("a.b.c")` dotted-path access, type coercion, defaults. |
| `TextFormat` | `utils/TextFormat.java` | The `§`-code color/formatting enum (`BLACK`..`WHITE`, plus Bedrock extras `MINECOIN_GOLD`, material colors, `TextFormat.java:12-90`) with `clean()`, `colorize()`, `toterminal` conversion for console. |
| `Binary` | `utils/Binary.java` | Low-level byte helpers, e.g. `bytesToHexString`. Note: PNX has **no `BinaryStream`** — Bedrock packet (de)serialization uses `HandleByteBuf` in `network/` (see [09-network-and-protocol.md](09-network-and-protocol.md)), not a utils stream. |
| `Utils` | `utils/Utils.java` | Static miscellany: `safeWrite`/`writeFile`/`readFile`, `dataToUUID`, array utilities (`concatArray`, `reverseArray`, `splitArray`), `getExceptionMessage`, thread dumps. |
| `MainLogger` | `utils/MainLogger.java` | The server's `Logger` (log4j-backed) reachable via `Server.getInstance().getLogger()` / `MainLogger.getLogger()`. Most classes instead use Lombok `@Slf4j`. |
| `BlockColor` | `utils/BlockColor.java` | Per-block map colors (with tint support loaded from `gamedata/unknown/tint_map.nbt`, `BlockColor.java:23-30`); drives filled-map rendering. |
| `DyeColor` / `TerracottaColor` / `BossBarColor` | `utils/DyeColor.java` | The 16 dye colors and related palettes; map dye items to block/RGB values. |
| `PNXLibDeflater` / `PNXLibInflater` | `utils/PNXLibDeflater.java` | libdeflate-backed zlib compression for network batch (de)compression; the deflater defaults to the configured `networkSettings().compressionLevel()` (`PNXLibDeflater.java:6-13`). |
| `BlockIterator` / `TickCachedBlockIterator` | `utils/BlockIterator.java` | Ray-walk blocks along a look vector (used for `getTargetBlock`, projectiles). |
| `JSONUtils` | `utils/JSONUtils.java` | Thin Gson wrapper (`from`, `to`) used to load gamedata/lang JSON. |
| `Identifier` | `utils/Identifier.java` | Parses/validates `namespace:path` identifiers. |
| `SemVersion` | `utils/version/SemVersion.java` | Semantic-version parsing for plugin/API compatibility checks. |

Sub-packages: `utils/collection/` (fastutil-flavored specialized collections), `utils/random/` (RNG, above), `utils/version/`, `utils/firework/`, `utils/functional/` (functional interfaces allowing checked exceptions).

## `api/` — annotation markers

These carry **contract information** rather than behavior. They must be respected because tooling and reflection depend on them.

| Marker | File | Meaning |
|--------|------|---------|
| `@UsedByReflection` | `api/UsedByReflection.java` | The element is referenced reflectively (e.g. registry fast-reflection constructing block/item classes). **Do not rename, move, or remove** — the compiler won't catch the break; the server will fail at runtime. |
| `@DoNotModify` | `api/DoNotModify.java` | A returned/passed collection or value is shared and must be treated as read-only; mutating it corrupts server state (`SOURCE` retention, advisory). |
| `@ImmutableCollection` | `api/ImmutableCollection.java` | Stronger form of the above for collections that are logically immutable after creation. |
| `@DeprecationDetails` | `api/DeprecationDetails.java` | Machine-readable deprecation metadata: `since`, `reason`, `replaceWith`, `by` (`CLASS` retention, so it survives without Javadoc). Pair it with the standard `@Deprecated`. |
| `@NonComputationAtomic` | `api/NonComputationAtomic.java` | The element's `computeXXX` operations are **not** atomic — guard externally under concurrency. |
| `@UnintendedClientBehaviour` | `api/UnintendedClientBehaviour.java` | The method relies on a Bedrock client quirk Mojang may patch; treat as fragile. |

There is no `@Since` annotation in the current codebase (older docs reference one that no longer exists); versioning info lives in `@DeprecationDetails.since()` and Javadoc `@since` tags.

## `metadata/` — attach arbitrary data to game objects

A Bukkit-style metadata store lets a plugin stick named, plugin-owned values onto a `Metadatable` subject (block, entity, level, player) without subclassing.

- `Metadatable` (`metadata/Metadatable.java`) — the contract: `setMetadata`, `getMetadata(key)` (returns a `List` — every plugin's value), `getMetadata(key, plugin)`, `hasMetadata`, `removeMetadata`.
- `MetadataValue` (`metadata/MetadataValue.java`) — abstract holder keeping a `WeakReference<Plugin>` owner plus `value()` and `invalidate()`. Concrete forms: `FixedMetadataValue`, `LazyMetadataValue` (computed on first read), `SoftFixedMetaValue`.
- `MetadataStore` (`metadata/MetadataStore.java`) — the engine. Keys are disambiguated per subject; values live in a `Map<String, Map<Plugin, MetadataValue>>` using a `WeakHashMap` per key so metadata is dropped when a plugin unloads (`MetadataStore.java:14-27`). `invalidateAll(plugin)` clears a plugin's values on disable.
- Typed stores subclass it: `BlockMetadataStore`, `EntityMetadataStore`, `LevelMetadataStore`, `PlayerMetadataStore`. Reach them via the server: `Server.getInstance().getEntityMetadata()`, `.getPlayerMetadata()`, `.getLevelMetadata()` (`Server.java:2394-2402`).

Because ownership is a weak reference and stores are per-plugin-keyed, metadata is a safe way to annotate shared objects without leaking across reloads.

## `lang/` — internationalization

Server-wide translation lives in `BaseLang` (`lang/BaseLang.java`). The server holds one instance (`Server.getInstance().getLanguage()`, `Server.java:3053`) for the language configured in `pnx.yml`, with English (`FALLBACK_LANGUAGE = "eng"`) as fallback (`BaseLang.java:61`).

- **Files**: `src/main/resources/language/<code>/lang.json` — a flat `key → template` JSON map, one folder per locale (`eng`, `chs`, `deu`, `fra`, `jpn`, …; see `language/language.list`). Loaded via `getModule().getResourceAsStream(...)` at construction (`BaseLang.java:115-128`).
- **Lookup**: `tr(key, args...)` resolves the template then substitutes `{%0}`, `{%1}`, … placeholders positionally (`BaseLang.java:233-254`). `internalGet` checks the main map, then the fallback map (`BaseLang.java:295-299`). Missing keys return the key itself.
- **`TranslationContainer`** (`lang/TranslationContainer.java`) — a `TextContainer` carrying a key plus a `String[]` of parameters; the idiomatic way to pass a not-yet-translated message around (join/leave messages, command feedback).
- **`LangCode`** (`lang/LangCode.java`) — enum of BCP-ish locale codes (`en_US`, …) with display names; maps a client's requested locale to a supported language folder.
- **Client vs server translation**: `Player.sendTranslation(key, params)` (`Player.java:3315-3342`) normally sends a `TextPacketType.TRANSLATE` with the raw `nukkit.`-prefixed key so the **client** localizes it into its own language. If `baseSettings().forceServerTranslate()` is set (or there are >4 params, a Bedrock limit) it falls back to `RAW` and translates server-side with `getLanguage().tr(...)`.
- **Plugin i18n**: `PluginI18n` / `PluginI18nManager` (`lang/PluginI18nManager.java`) let a plugin ship its own `language/` folder and register it, so plugin keys resolve through the same machinery.

## `scoreboard/` — objectives and displays

An implementation of Bedrock scoreboards. `IScoreboard` (`scoreboard/IScoreboard.java`) is one objective: `objectiveName`, `displayName`, `criteriaName`, an `ObjectiveSortOrder`, a `Map<IScorer, IScoreboardLine>` of lines, and a set of viewers per display slot (`IScoreboard.java:14-60`). `Scoreboard` is the concrete impl.

- **Lines** — `IScoreboardLine` / `ScoreboardLine` bind a scorer to an integer score. Add via `addLine(scorer, score)` or `addLine(text, score)`.
- **Scorers** — `scoreboard/scorer/`: `PlayerScorer`, `EntityScorer`, `FakeScorer` (a plain text row not tied to any entity). All implement `IScorer`.
- **Display slots** — `scoreboard/data/DisplaySlot.java`: `SIDEBAR`, `LIST`, `BELOW_NAME` (`DisplaySlot.java:5-8`). A viewer is registered per slot; `addViewer(viewer, slot)` controls where an objective shows.
- **Management & persistence** — `scoreboard/manager/ScoreboardManager` owns registered objectives; `scoreboard/storage/JSONScoreboardStorage` persists them to disk. Viewers implement `IScoreboardViewer` (`scoreboard/displayer/`).

## `tags/` — block, item, and biome tags

Server-side tag membership (e.g. "is this block a `minecraft:log`?"). Three final holder classes expose tag identifiers as string constants plus lookups:

- `BlockTags` (`tags/BlockTags.java`) — constants like `LOG`, `STONE`, `WOOD`, `RAIL`, plus PNX-only tags (`PNX_WOOL`, `PNX_SHULKERBOX`). Data is loaded once from `gamedata/kaooot/block_tags.json` into two `Object2ObjectOpenHashMap`s — tag→blocks and block→tags (`BlockTags.java:68-95`). Query with `getTagSet(identifier)` and `getBlockSet(tag)`; `registerBlockTag` adds server-only tags at runtime.
- `ItemTags` (`tags/ItemTags.java`) — the same pattern for items (tool/material tags used by recipes and `minecraft:...` item groups).
- `BiomeTags` (`tags/BiomeTags.java`) — biome category tags used by world generation and features.

Tags are the lightweight, data-driven alternative to `instanceof` chains when classifying content.

## Other small packages

| Package | One-liner |
|---------|-----------|
| `positiontracking/` | Backs the "Tracking" info on lodestone-compass / position-tracking DB items; `PositionTrackingService` + `PositionTrackingStorage` persist tracked `NamedPosition`s. |
| `energy/` | A small pluggable energy-system scaffold: `EnergyType`, `EnergyRegistry`, `EnergyHolder` — for custom-content power/fluid-like mechanics. |
| `metrics/` | bStats integration (`NukkitMetrics`, `Metrics`) — anonymous server-count telemetry, toggleable in config. |
| `resourcepacks/` | Server-hosted resource/behavior packs: `ResourcePackManager` loads `AbstractResourcePack` impls (`ZippedResourcePack`, `JarPluginResourcePack`) and serves them to joining clients; custom blocks/items ship their pack here. |
| `console/` | `NukkitConsole` + `NukkitConsoleCompleter` — the JLine-based interactive server console and tab-completion. |
| `education/` | Minecraft: Education Edition content (`Education`, education blocks/packs). Large but niche — ignore unless targeting EE features. |
| `ddui/` | Data-Driven UI: `DataDrivenScreen`, `CustomForm`, `Observable` and an `element/`/`properties/` model for building reactive server-side UIs beyond the classic form system (see [14-forms-and-dialogs.md](14-forms-and-dialogs.md)). |

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — the `Server` god-object that exposes most of these (logger, language, metadata stores).
- [03-registries.md](03-registries.md) — where `@UsedByReflection` matters most; content registration.
- [09-network-and-protocol.md](09-network-and-protocol.md) — `HandleByteBuf` packet I/O and the compression path.
- [19-configuration.md](19-configuration.md) — `Config`/`ConfigSection` and `pnx.yml`.
- [20-nbt.md](20-nbt.md) — the NBT serialization used by `BlockColor`, tags, and lang loaders.
- [14-forms-and-dialogs.md](14-forms-and-dialogs.md) — the UI systems that build on `ddui/`.

# 07 — Levels and Worlds

A **`Level`** is one loaded world (`src/main/java/cn/nukkit/level/Level.java`, ~5,500 lines — the second god-object after `Server`). It owns the blocks, chunks, entities, block entities, players, ticking, time, weather, and game rules for a single dimension. The server holds a collection of levels (`Server.getLevels()`), each identified by an auto-incrementing `levelId` and a folder path.

PowerNukkitX models each **dimension as a separate `Level`** (overworld / nether / end are three levels sharing one world folder), not as sub-dimensions of one world object. The world on disk is a Bedrock LevelDB database read through a `LevelProvider`, and terrain comes from a pluggable `Generator`.

This chapter covers the coordinate types, `Level`'s responsibilities, chunk loading and sending, the LevelDB format, generation, the tick/threading model, and the auxiliary systems (game rules, explosions, ticking areas, anti-xray, vibrations). See [03-registries.md](03-registries.md) for the generation registries, [04-blocks.md](04-blocks.md) for block state, [08-block-entities.md](08-block-entities.md) for tile entities, and [19-configuration.md](19-configuration.md) for the `pnx.yml` level settings referenced throughout.

## Coordinate and position types

Everything positional descends from `Vector3` (`math/Vector3.java`), a mutable `(double x, y, z)`.

| Type | File | Adds |
|------|------|------|
| `Vector3` | `math/Vector3.java` | raw `double` x/y/z, vector math, `floor()`, `add`, `getChunkX/Z` helpers |
| `BlockVector3` | `math/BlockVector3.java` | integer block coordinates |
| `Position` | `level/Position.java:22` | a `Vector3` plus a `Level level` field — "a point in a specific world" |
| `Location` | `level/Location.java:10` | a `Position` plus `yaw`, `pitch`, `headYaw` — an oriented point |
| `ChunkPosition` | `level/ChunkPosition.java:9` | immutable integer `(x,y,z)`, used as a map key |
| `Vector3WithRuntimeId` | `level/Vector3WithRuntimeId.java` | position carrying a cached block runtime id |

`Position extends NamedPosition`; `Location extends Position`. `Entity` (and therefore `Player`) *is* a `Location` — see [06-entities.md](06-entities.md). Use `Position.fromObject(vec, level)` to attach a level to a bare vector (`Position.java:57`).

### Dimensions and world height

`DimensionData` (`level/DimensionData.java:7`) captures the vertical shape of a dimension: `dimensionId`, `minHeight`, `maxHeight`, derived `height`, and `chunkSectionCount`. The three vanilla dimensions are the `DimensionEnum` constants (`level/DimensionEnum.java`):

| Dimension | id | minY | maxY | sections |
|-----------|----|----|----|----------|
| `OVERWORLD` | 0 | -64 | 319 | 24 |
| `NETHER` | 1 | 0 | 127 | 8 |
| `THE_END` | 2 | 0 | 255 | 16 |

`Level` exposes `getMinHeight()`, `getMaxHeight()`, `isYInRange(y)`, and `ensureY(y)` from the level's `DimensionData`. The `DIMENSION_OVERWORLD/NETHER/THE_END` int constants live on `Level` (`Level.java:155`).

## Level responsibilities

### Block get/set

Blocks are read/written through the level, which forwards to the owning chunk:

- `getBlock(Vector3 pos, int layer, boolean load)` (`Level.java:2294`+) — returns a positioned `Block` for the state at that coordinate. Bedrock supports **two block layers** (layer 0 = primary, layer 1 = e.g. waterlogging); most overloads default to layer 0.
- `setBlock(int x, int y, int z, int layer, Block block, boolean direct, boolean update)` (`Level.java:2589`) is the core setter. It:
  1. calls `chunk.getAndSetBlockState(...)`, bailing out if the state is unchanged,
  2. fires `BlockChangeEvent`,
  3. either sends the change immediately (`direct == true`, via `UpdateBlockPacket` with `FLAG_ALL_PRIORITY`) or queues it in `changedBlocks` for batched broadcast at end of tick,
  4. if `update`, recomputes light, fires `BlockUpdateEvent`, calls `block.onUpdate(BLOCK_UPDATE_NORMAL)` and `updateAround(...)`, and schedules neighbouring-entity updates,
  5. schedules a tick for custom blocks that declare `BlockTickSettings`.

Coordinate hashing is done with static helpers: `chunkHash(x,z)` packs two ints into a `long` (`Level.java:489`); `getHashX/getHashZ` unpack it; `blockHash` / `localBlockHash` pack block coordinates.

### Block updates: normal, scheduled, random

Three distinct update mechanisms, all dispatched from the tick loop:

| Kind | Trigger | Constant | Path |
|------|---------|----------|------|
| **Normal** | neighbour changed, `updateAround` | `BLOCK_UPDATE_NORMAL` (1) | `normalUpdateQueue` drained in `doTick` (`Level.java:1165`) |
| **Scheduled** | `scheduleUpdate(block, delay)` | `BLOCK_UPDATE_SCHEDULED` (3) | per-chunk `BlockUpdateScheduler`, ticked in `tickChunks` (`Level.java:1648`) |
| **Random** | random tick within active chunks | `BLOCK_UPDATE_RANDOM` (2) | `tickChunks`, gated by `RANDOM_TICK_SPEED` (`Level.java:1650`) |

`scheduleUpdate(...)` (`Level.java:1815`) adds a `BlockUpdateEntry` to the target chunk's `getBlockUpdateScheduler()`, with special de-dup handling for `BlockRedstoneDiode`. Random ticking is limited to a static allow-list `randomTickBlocks` (crops, leaves, copper, fire, ice, etc. — populated in the static block at `Level.java:171`); query/modify it via `Level.canRandomTick(id)` / `setCanRandomTick(id, bool)`. Other update kinds: `BLOCK_UPDATE_WEAK`, `BLOCK_UPDATE_TOUCH`, `BLOCK_UPDATE_REDSTONE`, `BLOCK_UPDATE_TICK`, `BLOCK_UPDATE_MOVED`.

### Time and weather

`time` is the cumulative day-time counter; `checkTime()` advances it by `tickRate` each tick when `DO_DAYLIGHT_CYCLE` is on and `stopTime` is false (`Level.java:1062`). Client time is resynced every 30 s via `sendTime()`. Named times (`TIME_DAY=0`, `TIME_NOON=6000`, `TIME_SUNSET=12000`, `TIME_NIGHT=14000`, `TIME_MIDNIGHT=18000`, `TIME_SUNRISE=23000`, `TIME_FULL=24000`) are `Level` constants.

Weather state (`raining`, `rainTime`, `thundering`, `thunderTime`) is persisted by the provider and restored in the constructor with randomized timers when unset (`Level.java:441`). `checkWeather()` (`Level.java:1293`) ticks the timers (overworld only), pushes `START_RAINING`/`START_THUNDERSTORM` level-event packets, fires `WeatherChangeEvent`/`ThunderChangeEvent`, and can spawn lightning. Weather cycling is gated by the `DO_WEATHER_CYCLE` game rule.

### Entities and block entities

`Level` keeps concurrent maps of `entities`, `players`, `blockEntities`, and the ticking subsets `updateEntities` / `updateBlockEntities` (`Level.java:294`+, `Int2ObjectNonBlockingMap`/`Long2ObjectNonBlockingMap`). In `doTick`, intelligent entities' `asyncPrepare(...)` runs in parallel on the compute thread pool before the serial `entity.onUpdate(currentTick)` pass (`Level.java:1185`). Cross-level entity moves are detected (`entity.getLevel() != this`) and dropped from this level's update set so only the new level's thread ticks them.

## Chunk management, loading, and sending

### Chunks and sub-chunks

A chunk is 16×16 columns of the full world height, divided into 16-block-tall `ChunkSection`s. `ChunkSection` (`level/format/ChunkSection.java:29`) is a record holding **two block layers** (`BlockPalette[] blockLayer`, `LAYER_COUNT = 2`), a biome `Palette`, and nibble arrays for block/sky light. Blocks are stored as **paletted** arrays: each section keeps a palette of distinct `BlockState`s plus a `BitArray` of palette indices (`level/format/palette/`, `level/format/bitarray/`), so a section of mostly-air costs almost nothing.

`ChunkState` (`level/format/ChunkState.java`) tracks generation progress: `NEW → STARTED → GENERATED → POPULATED → FINISHED`. `canSend()` returns true at `POPULATED` or later (ordinal ≥ 3) — a chunk is only shipped to clients once populated.

### ChunkLoader and loader registration

Anything that keeps chunks loaded implements `ChunkLoader` (`level/ChunkLoader.java`) — players are the main loaders, but ticking areas and plugins can be too. Each loader has a unique id (`generateChunkLoaderId`) and callbacks `onChunkLoaded/Changed/Unloaded`. `Level` tracks them in `loaders`, `loaderCounter`, and per-chunk `chunkLoaders` maps; `registerChunkLoader` / `unregisterChunkLoader` (called from `PlayerChunkManager`) drive load/unload. Chunks with no remaining loaders enter the `unloadQueue`.

### PlayerChunkManager

Each `Player` owns a `PlayerChunkManager` (`level/PlayerChunkManager.java:29`) that decides which chunks to load and send, prioritized by **distance and field-of-view** (chunks the player is looking at go first — `chunkDistanceAndFovComparator`, FOV angle from `levelSettings().fieldOfView()`). Its state:

- `inRadiusChunks` — chunks within the player's view distance this tick,
- `sentChunks` — chunks already delivered,
- `chunkSendQueue` / `chunkLoadingQueue` / `chunkReadyToSend` — priority queues driving the async pipeline.

`tick()` (`PlayerChunkManager.java:124`) recomputes the radius only when the player crosses a chunk boundary, then `loadQueuedChunks(...)` pulls chunks via `Level.getChunkAsync(x,z)` (generating them if not sendable), and `sendChunk()` emits a `NetworkChunkPublisherUpdatePacket` followed by per-chunk `requestChunk(...)`. `handleTeleport()` and `handleViewDistanceChange()` are the other entry points. Out-of-radius chunks are unregistered and their entities despawned (`unloadChunkForPlayer`).

### Chunk ticking

`tickChunks()` (`Level.java:1565`) selects which chunks tick each `doTick`. It walks the registered `loaders`, marks their chunk and a spread of nearby chunks (radius bounded by `chunkSettings().tickRadius()` and `chunksPerTicks`), then for each selected + neighbour-loaded chunk it: schedules entity updates, runs the chunk's `BlockUpdateScheduler` (scheduled ticks), and performs `RANDOM_TICK_SPEED` random ticks per non-empty section using an LCG to pick block positions. `chunksPerTicks < 0` means "tick all"; `clearTickList` controls whether the list is rebuilt each tick.

### Generating and loading chunks on demand

- `generateChunk(x, z, force)` (`Level.java:4635`) — enqueues async generation via `generator.asyncGenerate(chunk, ...)`, bounded by `chunkGenerationQueueSize`.
- `syncGenerateChunk(x, z)` — blocking generation.
- `regenerateChunk` / `syncRegenerateChunk` — wipe and re-generate.
- `getChunkAsync`, `getChunk(x, z, boolean create)`, `getChunkIfLoaded`, `loadChunk`, `unloadChunk`.

## World format and providers

`LevelProvider` (`level/format/LevelProvider.java`) is the storage abstraction, resolved through `LevelProviderManager`. The only production provider is **`LevelDBProvider`** (`level/format/leveldb/LevelDBProvider.java:65`), which reads Bedrock's native LevelDB world format.

- **Storage**: `LevelDBStorage` opens the DB with `Iq80DBFactory` (pure-Java LevelDB) using `ZLIB_RAW` compression and a 64 KB block size (`LevelDBProvider.java:94`). **mmap** is enabled process-wide by `Nukkit.main` setting the `leveldb.mmap=true` system property (`Nukkit.java:102`). Open databases are ref-counted and shared across the dimensions of one world via a static `CACHE`.
- **`level.dat`**: parsed by `LevelDat` (little-endian NBT with an 8-byte magic header); holds spawn, seed, game rules, nether scale, and world-dynamic-properties.
- **Chunk serialization**: `LevelDBChunkSerializer` (`level/format/leveldb/LevelDBChunkSerializer.java:57`, a singleton `INSTANCE`) reads/writes each sub-chunk under its LevelDB key. Each serialized section (version `9`) stores its paletted block layers, biome palette, and light; block entities and entities are stored separately, and pending scheduled/normal ticks are kept in side maps. Unknown block states round-trip through `BlockUnknown` so foreign content is not lost.

Chunks are held in the provider's `chunks` map (`Long2ObjectNonBlockingMap`), keyed by `chunkHash`, with a thread-local last-chunk cache.

## Generation

`Generator` (`level/generator/Generator.java:22`) is the abstract base. A generator is constructed with a `DimensionData` and an options `Map` (the `preset`), and declares its pipeline by overriding `stages(GenerateStage.Builder)`. Generation runs as an ordered chain of `GenerateStage`s, each executed on its own configured `Executor` (`syncGenerate` chains them with `CompletableFuture`; `asyncGenerate` runs fully off-thread — `Generator.java:55`, `:93`).

| Generator | File | Pipeline (stages) |
|-----------|------|-------------------|
| `Flat` | `generator/Flat.java` | `FlatGenerateStage` → (light) → `FinishedStage` |
| `Normal` | `generator/Normal.java` | terrain → biome map → surface data/overwrite → generated → populator → chunk-feature → light → finished |
| `Nether` | `generator/Nether.java` | nether pipeline |
| `TheEnd` | `generator/TheEnd.java` | end pipeline |
| `TerraGenerator` | `generator/terra/TerraGenerator.java` | delegates to the **Terra** data-driven generator (`generator/terra/` — `PNXPlatform`, `PNXAdapter`, handles/delegate) |

`Normal extends PopulatedGenerator implements BiomedGenerator`: it supplies a `BiomePicker` (`OverworldBiomePicker`) and a seeded `ObjectHolder` for shared per-level generation state (`Normal.java:47`). `BiomedGenerator`/`PopulatedGenerator` are the two mixin bases for biome-aware and populator-driven generators.

### Generation registries

Generation content is registered in `Registries` (`registry/Registries.java:14`) and referenced by name inside `stages(...)`:

| Registry | Holds |
|----------|-------|
| `GENERATOR` | generator classes by name (`normal`, `flat`, `nether`, `the_end`, terra, …) — resolved in the `Level` constructor |
| `GENERATE_STAGE` | `GenerateStage` steps (terrain, surface, populator, light, finished) |
| `POPULATOR` | `Populator`s run inside populator stages (ores, trees, lakes, structures) |
| `GENERATE_FEATURE` | `GenerateFeature`s (feature/density-function based placement) |

To add a custom generator, register its class in `GENERATOR`; to inject decoration, register stages/populators/features and reference them in a generator's `stages(...)`. The generator name and `preset` come from the world's `LevelConfig.GeneratorConfig` (`level/format/LevelConfig.java:25`), which also carries `seed`, `dimensionData`, and anti-xray settings.

## Ticking and threading

Each `Level` runs **two `GameLoop`s** (`Level.java:465`), both scheduled on the server's shared `getLevelTickExecutor()`:

- **Base tick** — `doTick` (block/entity/chunk logic). Its cadence is `server.getBaseTps()` (default 20).
- **Sub tick** — `subTick` (`Level.java:4057`), fixed at 20 Hz / 50 ms: services the player chunk-send pipeline (`processChunkRequest`) and periodic garbage collection.

The threading model is controlled by `levelSettings().levelThread()`:

- **`levelThread = true`**: the base tick is scheduled per-level on the level-tick executor (`initLevel`, `Level.java:610`) — **levels tick on their own threads, in parallel**. The sub tick always runs on the executor regardless.
- **`levelThread = false`**: `initLevel` does *not* start the base task; instead `Server`'s main tick loop calls `level.doTick(currentTick)` for every level in sequence (`Server.java:1058`).

Either way, a level is skipped when it has no players and no ticking areas (`Level.java:604`, `:614`). Shutdown (`close()`, `Level.java:664`) stops both loops and synchronizes on their tick locks before tearing down the provider, so no tick races with removal.

**Adaptive tick rate**: when `autoTickRate()` is on, a level whose tick takes ≥ one MSPT raises its `tickRate` (up to `autoTickRateLimit`), effectively ticking less often to keep up; fast levels lower it back toward `baseTickRate` (`Level.java:1101`, mirrored in `Server.java:1078`). `tickRateOptDelay` throttles compute-heavy work further when TPS is low.

## Game rules

`GameRules` (`level/GameRules.java:18`) is an `EnumMap<GameRule, Value<?>>` per level, loaded from the provider (`initLevel` → `provider.getGamerules()`). Each `Value` is typed `BOOLEAN` / `INTEGER` / `FLOAT`. Read with `getBoolean/getInteger/getFloat(GameRule)`, write with the overloaded `setGameRule(...)`. Setting any rule marks the set **stale**; `doTick` detects staleness and broadcasts a `GameRulesChangedPacket`, then calls `refresh()` (`Level.java:1276`).

Defaults are in `GameRules.getDefault()` (`GameRules.java:25`) — e.g. `DO_DAYLIGHT_CYCLE=true`, `RANDOM_TICK_SPEED=3`, `DO_MOB_SPAWNING=true`, `KEEP_INVENTORY=false`, `PVP=true`, `SHOW_COORDINATES=false`, `PLAYERS_SLEEPING_PERCENTAGE=100`. Game rules gate core loops: daylight, weather cycle, mob spawning, random-tick speed, fire tick, etc. `toNetwork()` serializes them to `GameRuleData` for the client.

## Auxiliary systems

### Explosion

`Explosion` (`level/Explosion.java:45`) is a two-phase TNT-style blast:

1. `explodeA()` (`:118`) ray-casts `16³` rays from the source, decrementing blast force by each block's resistance, to compute `affectedBlocks` (and optional `fireIgnitions` when `fireChance > 0`). Water at the source cancels block damage.
2. `explodeB()` (`:208`) applies it: fires `EntityExplodeEvent`/`BlockExplodeEvent`, destroys blocks (respecting drop decay / yield), damages and knocks back nearby entities, drops loot, and emits sound + particle level-events.

`explode()` runs both. Construct with a `Position` center, a `size` (power), and the source (`Entity`/`Block`).

### Ticking areas

`level/tickingarea/` keeps chunks loaded and ticking independent of players. `TickingArea` (`level/tickingarea/TickingArea.java:11`) is a named set of `ChunkPos` bound to a level; `loadAllChunk()` force-loads them. Managed by `Server.getTickingAreaManager()` with a storage backend under `tickingarea/manager` and `tickingarea/storage`. `Level` will keep sub/base ticking even with zero players if `hasTickingAreas()` is true.

### Anti-xray

`AntiXraySystem` (`level/AntiXraySystem.java`) obfuscates hidden ores before sending block data. Enabled per generator via `GeneratorConfig.enableAntiXray()`; mode (`LOW/MEDIUM/HIGH`) sets the fake-ore denominator (16/8/4 — `Level.java:429`). During block-change broadcast (`doTick`), `obfuscateSendBlocks(...)` replaces buried ores with fake blocks; `deObfuscateBlock(...)` reveals real blocks near the player. Configure ore/fake mappings with `addAntiXrayOreBlock` / `addAntiXrayFakeBlock`.

### Vibrations, particles, and sounds

- **Vibrations** (sculk sensor / warden): each level has a `VibrationManager` (`SimpleVibrationManager`, `Level.java:336`). Fire a `VibrationEvent` of some `VibrationType`; `callVibrationEvent(...)` propagates it to listeners.
- **Particles**: `addParticle(Particle, ...)` / `addParticleEffect(...)` broadcast `LevelEventPacket`s to nearby players; particle types live in `level/particle/` (see also `ParticleEffect.java`).
- **Sounds**: the overloaded `addSound(pos, Sound|String, volume, pitch, players...)` (`Level.java:703`) send `PlaySoundPacket`/sound level-events; `Sound.java` enumerates named sounds.

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — where `Level` sits relative to `Server` and the tick loop
- [03-registries.md](03-registries.md) — `GENERATOR`, `GENERATE_STAGE`, `POPULATOR`, `GENERATE_FEATURE`
- [04-blocks.md](04-blocks.md) — `Block`, `BlockState`, block layers and updates
- [06-entities.md](06-entities.md) — entities as `Location`s ticked by the level
- [08-block-entities.md](08-block-entities.md) — tile entities stored in chunks
- [10-player-lifecycle.md](10-player-lifecycle.md) — players as chunk loaders and `PlayerChunkManager`
- [19-configuration.md](19-configuration.md) — `levelSettings` / `chunkSettings` in `pnx.yml`
- [20-nbt.md](20-nbt.md) — the NBT used by `level.dat` and chunk serialization

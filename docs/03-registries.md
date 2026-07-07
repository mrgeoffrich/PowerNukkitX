# Registries

The **registry system** is PowerNukkitX's central content catalog. Every piece of game content — blocks, items, entities, block entities, biomes, recipes, effects, potions, fuels, world generators — is registered into a static singleton registry at server boot, keyed by its Bedrock identifier (e.g. `minecraft:stone`). Nearly all of the engine looks content up through these registries rather than instantiating classes directly, so registering a class is what makes new content "exist" to the server.

All registries live in `cn.nukkit.registry` and are exposed as static fields on `cn.nukkit.registry.Registries` (`src/main/java/cn/nukkit/registry/Registries.java`). There is no instance to construct — you reference them statically, e.g. `Registries.BLOCK.get("minecraft:stone")`.

## The `Registries` singletons

Every field in `Registries` is a `public static final` singleton constructed at class load (`Registries.java:3`). The full set:

| Field | Type | Holds |
| --- | --- | --- |
| `BLOCK` | `BlockRegistry` | identifier → `Block` (via cached fast constructors) |
| `ITEM` | `ItemRegistry` | identifier → `Item` |
| `ITEM_RUNTIMEID` | `ItemRuntimeIdRegistry` | identifier ↔ network runtime id; builds the item palette |
| `BLOCKSTATE` | `BlockStateRegistry` | block-state hash → `BlockState`; vanilla block palette + colours |
| `BLOCKENTITY` | `BlockEntityRegistry` | identifier → `BlockEntity` type |
| `ENTITY` | `EntityRegistry` | identifier / network id → entity type + `entity_identifiers.nbt` |
| `BIOME` | `BiomeRegistry` | biome id/name → `Biome`; biome definition NBT |
| `RECIPE` | `RecipeRegistry` | all crafting/smelting/etc. recipes; encoded `CraftingDataPacket` |
| `CREATIVE` | `CreativeItemRegistry` | creative inventory groups + items |
| `EFFECT` | `EffectRegistry` | id → status `Effect` |
| `POTION` | `PotionRegistry` | id → `Potion` |
| `FUEL` | `FuelRegistry` | furnace fuel item → burn duration |
| `GENERATOR` | `GeneratorRegistry` | name → world `Generator` (flat, normal, nether, …) |
| `GENERATE_STAGE` | `GenerateStageRegistry` | named generation stages |
| `POPULATOR` | `PopulatorRegistry` | chunk populators |
| `GENERATE_FEATURE` | `GenerateFeatureRegistry` | world-gen features |
| `STRUCTURE` | `StructureRegistry` | `structures.nbt` templates |
| `VOXEL_SHAPE` | `VoxelShapeRegistry` | collision/voxel shapes |
| `DISCONNECT_REASON` | `DisconnectReasonRegistry` | disconnect-screen error messages |

Not everything content-related lives on `Registries`. Some subsystems have their own static `init()` hooks that are called alongside the registries at boot — `Enchantment.init()`, `Attribute.init()`, `Profession.init()`, `BlockComposter.init()`, `DispenseBehaviorRegister.init()` (`Server.java:538-543`).

## The `IRegistry` interface

All registries implement `IRegistry<K, V, R>` (`src/main/java/cn/nukkit/registry/IRegistry.java`), where `K` is the key type (usually `String` identifier), `V` the value returned by `get`, and `R` the type accepted by `register` (often a `Class<? extends …>`, so the registry constructs instances on demand):

| Method | Purpose |
| --- | --- |
| `void init()` | Populate the registry. Called once at boot. Guarded by an `AtomicBoolean` so a second call is a no-op (`BlockRegistry.java:107`, `ItemRuntimeIdRegistry.java:80`). |
| `void register(K key, R value)` | Add one entry. Throws `RegisterException` on duplicate keys or invalid values. This is the public API plugins call. |
| `V get(K key)` | Look up / construct a value. Returns `null` for unknown keys (`BlockRegistry.java:1469`). |
| `void trim()` | Shrink internal fastutil maps to size and finalise derived data (e.g. `ItemRuntimeIdRegistry.trim()` also regenerates the item palette — `ItemRuntimeIdRegistry.java:167`). |
| `void reload()` | Reset the loaded flag, clear the maps, and re-run `init()` (`BlockRegistry.java:1452`). |

The interface also holds a shared `fastMemberLoaderCache` (`IRegistry.java:10`) — a per-plugin `FastMemberLoader` cache used when building fast constructors for plugin-supplied classes.

## Bulk registration via fast-reflection

A registry's `init()` typically calls a private `register0(key, Class)` hundreds of times. `BlockRegistry.init()` maps every vanilla block identifier to its class:

```java
register0(AIR,   BlockAir.class);
register0(STONE, BlockStone.class);
register0(ACACIA_DOOR, BlockAcaciaDoor.class);
// … ~1200 more (BlockRegistry.java:109-1309)
```

`register0` is just a logging wrapper around the public `register` (`BlockRegistry.java:1363`). `register` does the real work (`BlockRegistry.java:1323`):

1. Reflectively reads the class's mandatory `public static final BlockProperties PROPERTIES` field and verifies the class overrides `getProperties()` — registration fails loudly otherwise.
2. Builds a `FastConstructor` from the `Block(BlockState)` constructor and stores it in `CACHE_CONSTRUCTORS` keyed by identifier. `FastConstructor` (from `me.sunlan.fastreflection`) generates bytecode so later instantiation avoids reflection overhead in the hot path.
3. Registers each of the block's states into `Registries.BLOCKSTATE` (`BlockRegistry.java:1351`).

`get(identifier)` then invokes that cached constructor to produce a fresh instance (`BlockRegistry.java:1470-1476`); overloads set position/level inline. This "register a class, construct on demand" pattern is why `Registries.BLOCK.get("minecraft:stone")` returns a new `BlockStone` every call.

Other registries populate from data files rather than a hardcoded list. `ItemRuntimeIdRegistry.init()` streams `gamedata/kaooot/item_palette.json` and calls `register1(...)` per entry (`ItemRuntimeIdRegistry.java:83-95`), then `trim()` builds the binary item palette sent to clients.

## Where game data loads from

Registries hydrate from bundled resources under `src/main/resources/`:

| Resource | Loaded by |
| --- | --- |
| `gamedata/kaooot/block_palette.nbt` | `BlockStateRegistry` (`:30`) |
| `gamedata/kaooot/item_palette.json` | `ItemRuntimeIdRegistry` (`:83`) |
| `gamedata/kaooot/item_components.nbt` | `ItemRegistry` (`:637`) |
| `gamedata/kaooot/entity_identifiers.nbt` | `EntityRegistry` (`:570`) |
| `gamedata/kaooot/creative_items.json` | `CreativeItemRegistry` (`:67`) |
| `gamedata/kaooot/biomes.json`, `biome_definitions.nbt` | `BiomeRegistry` (`:56`, `:73`) |
| `gamedata/kaooot/recipes.json`, `gamedata/unknown/furnace_xp.json` | `RecipeRegistry` (`:538`, `:521`) |
| `gamedata/unknown/structures.nbt` | `StructureRegistry` (`:27`) |
| `mappings/blocks.json`, `mappings/biomes.json`, `mappings/level_sound_id_map.json` | `registry.mappings` loaders |

These are the source of truth for the Bedrock protocol version the server targets — changing the target version means regenerating the `gamedata`/`mappings` files.

## Registration order and why it matters

Registries have data dependencies, so init order is not arbitrary. The authoritative sequence is in the `Server` constructor (`src/main/java/cn/nukkit/Server.java:487-544`). It runs most registries in parallel on `computeThreadPool` via `CompletableFuture`, but wires explicit dependency edges:

- `BLOCKSTATE` and `STRUCTURE` depend on `BLOCK` (`Server.java:512-517`) — block states can't be registered before their blocks.
- `CREATIVE` waits on both `ITEM` and `BLOCKSTATE` (`Server.java:518-523`) — creative entries reference finished items/blocks.
- `RECIPE` waits on `CREATIVE` (`Server.java:524-528`) — recipes reference registered items.
- Independent registries (`POTION`, `ENTITY`, `BLOCKENTITY`, `ITEM_RUNTIMEID`, `BIOME`, `FUEL`, generators, `EFFECT`, `VOXEL_SHAPE`, `DISCONNECT_REASON`) launch concurrently and are joined together (`Server.java:530-532`).

After the join, sequential hooks run: `Profession.init()`, `Enchantment.init()`, `Attribute.init()`, `BlockComposter.init()`, `DispenseBehaviorRegister.init()` (`Server.java:538-543`).

The logical dependency order — which the (currently commented-out) test fixture `GameMockExtension` mirrors as a flat sequence (`src/test/java/cn/nukkit/GameMockExtension.java:94-113`) — is:

```
entities → block entities → blocks → enchantments → item runtime ids
→ potions → items → creative → biomes → fuel → generate-stage
→ generators → recipes → effects → attributes → …
```

If you write your own bootstrap or test harness that touches content, follow this order: instantiating a `Block` before `BlockRegistry.init()` has run, or a recipe before `ITEM`, will fail or produce empty results.

## RegistryCache — skipping cold-start parsing

Parsing the JSON/NBT game data and rebuilding palettes on every boot is expensive, so `RegistryCache` (`src/main/java/cn/nukkit/registry/RegistryCache.java`) serialises the parsed state of the heaviest registries to a binary file:

- Cached sections: `ITEM_RUNTIMEID` (maps + palette), `BLOCKSTATE` colour map, `CREATIVE` groups/items, `RECIPE` encoded `CraftingDataPacket`, `BIOME` name map + definition NBT (`RegistryCache.java:33-40`).
- The file begins with magic bytes `PNXC`, a schema version, and the target **Minecraft version string**. A version mismatch invalidates the cache and forces a full rebuild (`RegistryCache.java:84-89`).
- On boot, if `performanceSettings().registryCacheEnabled()` is set, `Server` calls `RegistryCache.tryLoad(...)` and, when a valid cache exists, restores from it instead of running `init()` for those registries (`Server.java:481-528`). After a cold start it writes the cache back (`Server.java:534-536`).
- Writes are atomic (temp file + rename, PID-suffixed) so multiple server processes starting at once cannot corrupt it (`RegistryCache.java:189-204`).

The cache path is configurable via `performanceSettings().registryCachePath()` — see [19-configuration.md](19-configuration.md).

## Exceptions

- `RegisterException` (`src/main/java/cn/nukkit/registry/RegisterException.java`) — thrown by `register(...)` for duplicate identifiers, abstract classes, missing `PROPERTIES` fields, etc. Extends `FormativeException` (supports format-string messages).
- `PacketInstantiationException` — thrown when the packet registry fails to construct a packet instance.

## The `mappings` subpackage

`cn.nukkit.registry.mappings` is a separate, lower-level facility for **cross-edition and version-specific mappings** (Java Edition ↔ Bedrock, and per-Bedrock-version block data). Its entry point is `MappingRegistries` (`src/main/java/cn/nukkit/registry/mappings/MappingRegistries.java`):

| Field | Holds |
| --- | --- |
| `MappingRegistries.BIOME` | Java biome id ↔ Bedrock biome identifier (`mappings/biomes.json`) |
| `MappingRegistries.LEVEL_SOUND_EVENT` | numeric level-sound-event id ↔ Bedrock string id (`mappings/level_sound_id_map.json`) |
| `MappingRegistries.BLOCKS` | versioned `BlockMappings` per Bedrock protocol version (`mappings/blocks.json`) |

These use their own generic registry types (`SimpleMappingRegistry`, `BiMappedRegistry`, `VersionedMappingRegistry`, …) and `RegistryLoader` implementations under `mappings/loader/` and `mappings/populator/`. Note this subpackage has its own `IRegistry` interface distinct from the top-level one. Most content authors never touch `mappings` directly — it backs protocol translation, not content registration.

## Adding custom content from a plugin

Plugins register custom content through the same registries, but via dedicated `registerCustom…` methods that take the owning `Plugin` (so classes are loaded through the plugin's classloader and can be unregistered/reloaded):

```java
// In your plugin's onEnable / onLoad
Registries.BLOCK.registerCustomBlock(this, MyCustomBlock.class);
```

`BlockRegistry.registerCustomBlock` (`BlockRegistry.java:1384`) validates the class the same way as vanilla blocks, builds a `FastConstructor` using a per-plugin `FastMemberLoader`, then wires the block into the runtime-id registry and (if flagged) the creative registry automatically. A custom block class must implement `CustomBlock` and expose a `CustomBlockDefinition`; a custom item must implement `CustomItem`.

For the full custom-content workflow (definitions, textures, resource packs, geometry), see:

- [04-blocks.md](04-blocks.md) — custom blocks (`CustomBlock` / `CustomBlockDefinition`)
- [05-items.md](05-items.md) — custom items (`CustomItem` / `CustomItemDefinition`)

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — where registries sit in the boot flow
- [04-blocks.md](04-blocks.md) · [05-items.md](05-items.md) · [06-entities.md](06-entities.md) · [08-block-entities.md](08-block-entities.md) — content registered through these registries
- [13-recipes.md](13-recipes.md) — the `RECIPE` registry
- [09-network-and-protocol.md](09-network-and-protocol.md) — item palette and mappings on the wire
- [19-configuration.md](19-configuration.md) — registry-cache settings

# Block Entities

A **block entity** (a.k.a. tile entity) stores the extra per-position state that a plain `Block` cannot hold. A block's identity is a fixed set of enumerated block-state properties (facing, waterlogged, powered, …); anything richer — a chest's item stacks, a sign's text, a furnace's smelting progress, a spawner's mob type — lives in an attached `BlockEntity` keyed to the exact `(x, y, z)` position. Blocks are lightweight and shared conceptually across the palette; block entities are heap objects, one per occupied position, holding an NBT `CompoundTag` and optionally ticking each server tick.

Base class: `cn.nukkit.blockentity.BlockEntity` (`src/main/java/cn/nukkit/blockentity/BlockEntity.java`). See [04-blocks.md](04-blocks.md) for blocks/block states, [12-inventory.md](12-inventory.md) for the inventory system, [20-nbt.md](20-nbt.md) for the NBT tags used throughout, and [03-registries.md](03-registries.md) for the registry pattern.

## `BlockEntity` vs `Block`

| | `Block` | `BlockEntity` |
| --- | --- | --- |
| Identity | `minecraft:` identifier + enumerated block state | Runtime object attached to one world position |
| State size | Fixed, small (state properties only) | Arbitrary NBT (`CompoundTag`), inventories, counters |
| Multiplicity | Palette-shared | One instance per occupied position |
| Ticking | Via scheduled block updates / random tick | Optional `onUpdate()` each tick when scheduled |
| Persistence | Encoded in the chunk sub-chunk palette | Serialized as NBT in the chunk's block-entity list |

A `BlockEntity` extends `Position` (`BlockEntity.java:24`), so it carries its own `x/y/z` and `Level`. It also implements `BlockEntityID`, the interface of string identifier constants (`Chest`, `Furnace`, `MobSpawner`, …; `blockentity/BlockEntityID.java`).

## Class hierarchy

```
BlockEntity                         (abstract; NBT + lifecycle)
├── BlockEntitySpawnable            (sends BlockActorDataPacket to clients)
│   ├── BlockEntitySign, BlockEntitySkull, BlockEntityBanner, …
│   ├── BlockEntityFurnace          (also RecipeInventoryHolder, BlockEntityInventoryHolder)
│   │   ├── BlockEntityBlastFurnace
│   │   └── BlockEntitySmoker
│   └── BlockEntitySpawnableContainer   (abstract; inventory-backed, implements BlockEntityInventoryHolder)
│       ├── BlockEntityChest → BlockEntityEnderChest, BlockEntityShulkerBox, BlockEntityBarrel
│       ├── BlockEntityHopper, BlockEntityDispenser, BlockEntityDropper
│       └── BlockEntityBrewingStand, …
└── (non-spawnable) BlockEntityComparator, BlockEntityMovingBlock, …
```

- **`BlockEntitySpawnable`** (`blockentity/BlockEntitySpawnable.java`) block entities push their client-visible NBT to players via a `BlockActorDataPacket`. `initBlockEntity()` calls `spawnToAll()` (`BlockEntitySpawnable.java:20-23`), and the network view is built by `getSpawnCompound()` (`:26-32`) — a *subset* of the full NBT, so signs/chests only send what the client needs. See [09-network-and-protocol.md](09-network-and-protocol.md).
- **`BlockEntitySpawnableContainer`** (`blockentity/BlockEntitySpawnableContainer.java`) adds an item inventory serialized under the `Items` list tag.

### Important block entities

| Identifier (`BlockEntityID`) | Class | Notable state |
| --- | --- | --- |
| `Chest` | `BlockEntityChest` | `Items`, pairing (`pairx`/`pairz`) → double chest |
| `Furnace` / `BlastFurnace` / `Smoker` | `BlockEntityFurnace` (+ subclasses) | `BurnTime`, `CookTime`, `MaxTime`, `StoredXpInt`, `Items` |
| `Sign` / `HangingSign` | `BlockEntitySign` | Front/back text, color, glow, waxed |
| `MobSpawner` | `BlockEntityMobSpawner` | Entity type, spawn delay/range |
| `Hopper` / `Dispenser` / `Dropper` | `BlockEntityHopper`, … | `Items`, transfer cooldown |
| `BrewingStand` | `BlockEntityBrewingStand` | `Items`, brew time, fuel |
| `Beacon` | `BlockEntityBeacon` | Primary/secondary effect, levels |
| `EnderChest` / `ShulkerBox` / `Barrel` | container subclasses | `Items` |
| `Skull` / `Banner` / `FlowerPot` | spawnable | decorative NBT |
| `Comparator` / `DaylightDetector` | non-spawnable | redstone signal state |
| `Crafter` / `ChiseledBookshelf` / `DecoratedPot` | spawnable containers | `Items` / sherds |

The complete registration list (55+ types) is in `registry/BlockEntityRegistry.java:16-73`.

## Lifecycle

### Construction and NBT load

Every `BlockEntity` constructor takes `(IChunk chunk, CompoundTag nbt)` (`BlockEntity.java:97`). The base constructor:

1. Validates the chunk, sets `server`, `chunk`, `nbt`, and `Level` (`:98-105`).
2. Reads `id`, `x`, `y`, `z`, `isMovable` from the NBT (`:109-120`).
3. Calls `initBlockEntity()` (`:122`), the subclass initialization hook. The base implementation delegates to `loadNBT()` (`:132-134`).
4. Registers itself with the chunk and level: `chunk.addBlockEntity(this)` and `level.addBlockEntity(this)` (`:128-129`).

Subclasses override `loadNBT()` to hydrate fields from the NBT — e.g. `BlockEntityFurnace.loadNBT()` builds its `SmeltingInventory`, reads `Items`, and parses `BurnTime`/`CookTime`/`MaxTime` (`BlockEntityFurnace.java:57-107`). Overrides of `initBlockEntity()` can schedule ticking; the furnace re-schedules an update if it was mid-burn (`:50-55`).

A fresh NBT for a new position is built by the static helper `getDefaultCompound(pos, id)` (`BlockEntity.java:232-238`), which seeds `id`, `x`, `y`, `z`.

### Save

`saveNBT()` writes the canonical NBT back. The base writes `id`, `x`, `y`, `z`, `isMovable` (`BlockEntity.java:139-145`); subclasses call `super.saveNBT()` then add their own — the furnace re-serializes the `Items` list and burn/cook counters (`BlockEntityFurnace.java:165-176`). `getSaveId()` maps the class back to its identifier via the registry (`BlockEntity.java:147-149`). Saving happens per-chunk at auto-save time: the level iterates a chunk's block entities, calls `saveNBT()`, and snapshots the NBT into `serializationSnapshot` (`level/Level.java:4371-4375`).

`getCleanedNBT()` (`:155-163`) produces persistence NBT with the positional `id/x/y/z` stripped (returns `null` if empty).

### Ticking (`onUpdate`)

Block entities do **not** all tick. Only those that call `scheduleUpdate()` are ticked. `scheduleUpdate()` enqueues the entity into the level's update set (`BlockEntity.java:178-184` → `Level.scheduleBlockEntityUpdate`, `Level.java:4146-4152`). Each server tick the level drains that set, keeping only entities whose `onUpdate()` returns `true` (`Level.java:1219`):

```java
this.updateBlockEntities.removeIf(be -> !(!be.closed && be.isValid() && be.onUpdate()));
```

Returning `false` from `onUpdate()` removes the entity from the tick set until it re-schedules — this is how a furnace stops ticking once its fuel is exhausted (`BlockEntityFurnace.onUpdate`, `BlockEntityFurnace.java:286-375`, returns the `ret` flag). The base `onUpdate()` merely closes the entity if it is no longer valid (`BlockEntity.java:171-176`).

### Validity, dirtiness, removal

- `isBlockEntityValid()` (abstract, `BlockEntity.java:169`) confirms the underlying block still matches — `BlockEntityChest` checks `getBlock() instanceof BlockChest` (`BlockEntityChest.java:52-55`); the furnace accepts either the idle or lit block id (`BlockEntityFurnace.java:178-182`). When it returns `false`, the entity is auto-closed.
- `setDirty()` (`BlockEntity.java:202-215`) marks the chunk changed and schedules a comparator-output refresh (relevant for containers feeding comparators).
- `close()` (`:186-197`) sets `closed`, unregisters from chunk and level, and nulls the level. Container subclasses override it to also eject inventory viewers — the chest closes its double-chest window and viewers (`BlockEntityChest.java:32-50`); the furnace removes all viewers (`BlockEntityFurnace.java:146-153`).
- `onBreak(isSilkTouch)` (`:199-200`) runs when the block is destroyed; containers drop their contents and clear the inventory (`BlockEntitySpawnableContainer.java:44-49`).

### Chunk / position attachment

A block entity is owned by exactly one chunk and indexed by its generated `id` in the level's `blockEntities` map (`Level.java:4139-4144`). When a chunk is replaced, existing block entities are re-parented from the old chunk to the new one (`Level.java:3845-3851`). Removal clears both the level map and the tick set (`Level.java:4154-4158`).

## `BlockEntityRegistry`

`registry/BlockEntityRegistry.java` is the `IRegistry` implementation that maps identifier strings → `Class<? extends BlockEntity>`. All vanilla types are registered in `init()` (`:16-73`) into a Guava `BiMap` (`knownBlockEntities`), so lookups go both ways: `get(id)` → class, `getSaveId(class)` → id (`:90-92`).

`get(key)` (`:76-88`) is tolerant of input format:
1. Direct lookup on the exact key.
2. Legacy aliases — `lit_furnace`→`Furnace`, `trapped_chest`→`Chest`, etc. (`:121-129`).
3. Namespace-stripped, PascalCase-normalized key (`normalizeKey`, `:131-146`), so `minecraft:mob_spawner` resolves to `MobSpawner`.

Instantiation is centralized in the static factory `BlockEntity.createBlockEntity(type, chunk, nbt, args…)` (`BlockEntity.java:44-95`): it fetches the class from `Registries.BLOCKENTITY`, then reflectively invokes the constructor whose parameter count matches `(chunk, nbt) + args` (`:51-71`). Any constructor exception is collected and logged; an unknown type logs at debug and returns `null`.

## Linking a Block to its BlockEntity

A block class opts into having a block entity by implementing `BlockEntityHolder<E>` (`block/BlockEntityHolder.java`). The interface requires just three things:

```java
Class<? extends E> getBlockEntityClass();   // e.g. BlockEntityChest.class
String getBlockEntityType();                // e.g. BlockEntity.CHEST
IChunk getChunk();
```

`BlockChest` is the canonical example (`block/BlockChest.java:30`, `:49-56`). The interface then provides:

- `getBlockEntity()` — fetch the existing entity at this position, cast to `E` (`BlockEntityHolder.java:20-39`).
- `createBlockEntity(initialData, args…)` — build one via `BlockEntity.createBlockEntity`, seeding `id/x/y/z` (`:45-74`).
- `getOrCreateBlockEntity()` (`:77-83`).
- The static `setBlockAndCreateEntity(holder, …)` (`:106-136`) — place the block *and* create its entity atomically, rolling back the block if creation throws.

In practice `Block.place()` calls that helper. `BlockChest.place()` builds an initial NBT with an empty `Items` list plus any custom name/block data, then `BlockEntityHolder.setBlockAndCreateEntity(this, false, true, nbt)` (`BlockChest.java:123-142`).

## Container block entities and the inventory system

Inventory-backed block entities implement `BlockEntityInventoryHolder` (`blockentity/BlockEntityInventoryHolder.java`), a semantic interface combining `BlockEntityNameable` and the inventory system's `InventoryHolder` (see [12-inventory.md](12-inventory.md)). It defaults the inventory title to the block entity's name (`:9-15`).

- **`BlockEntitySpawnableContainer`** holds a `ContainerInventory` and serializes it under the `Items` list tag. `loadNBT()` rebuilds the inventory and repopulates slots via `setItemInternal` (`BlockEntitySpawnableContainer.java:20-33`); `saveNBT()` writes every slot back with `Slot` indices (`:52-58`). Subclasses supply the concrete inventory via the abstract `requireContainerInventory()` (`:107`) — `BlockEntityChest` returns a `ChestInventory` (`BlockEntityChest.java:26-29`), and lazily builds a `DoubleChestInventory` when paired (`:74-106`).
- **`BlockEntityFurnace`** uses a `SmeltingInventory` (3 slots: smelting, fuel, result) and additionally implements `RecipeInventoryHolder`, exposing `getIngredientView()`/`getProductView()` as slices for the recipe system (`BlockEntityFurnace.java:435-443`; see [13-recipes.md](13-recipes.md)). Its `onUpdate()` matches a `SmeltingRecipe`, consumes fuel, advances `cookTime`, fires `FurnaceBurnEvent`/`FurnaceSmeltEvent`, and pushes progress bars to viewers with `ContainerSetDataPacket` (`:286-375`).

When a player opens a container block, its `getInventory()` is shown as a window; the block entity is the `InventoryHolder`, so item moves route back through the same object that persists to NBT.

## Adding a custom block entity

1. **Write the class** in `cn.nukkit.blockentity` (or your plugin package), extending the closest base:
   - decorative / client-visible → `BlockEntitySpawnable` (override `getSpawnCompound()`),
   - item storage → `BlockEntitySpawnableContainer` (implement `requireContainerInventory()`),
   - otherwise → `BlockEntity` directly.
   Provide the `(IChunk, CompoundTag)` constructor, and override `loadNBT()`/`saveNBT()` for your fields and `isBlockEntityValid()` to match your block. Schedule ticking with `scheduleUpdate()` only if you override `onUpdate()`.

2. **Register the identifier.** `BlockEntityRegistry` exposes a public `register(String key, Class<? extends BlockEntity>)` (`BlockEntityRegistry.java:106-111`) guarded against duplicates. From a plugin, call `Registries.BLOCKENTITY.register("MyThing", BlockEntityMyThing.class)` at load time. Vanilla types are added in `init()`.

3. **Link it from a block.** Have your block class (custom or vanilla, see [04-blocks.md](04-blocks.md)) implement `BlockEntityHolder<BlockEntityMyThing>`, returning your class from `getBlockEntityClass()` and your identifier from `getBlockEntityType()`. Create the entity in `place()` via `BlockEntityHolder.setBlockAndCreateEntity(this, …)`.

The custom-block/item API in `block/customblock/` and `item/customitem/` (see [04-blocks.md](04-blocks.md) and [05-items.md](05-items.md)) can be combined with a custom block entity when a plugin block needs per-position state.

## Related

- [04-blocks.md](04-blocks.md) — blocks, block states, and the custom-block API
- [12-inventory.md](12-inventory.md) — inventories and `InventoryHolder`
- [13-recipes.md](13-recipes.md) — smelting recipes used by furnaces
- [20-nbt.md](20-nbt.md) — the `CompoundTag`/`ListTag` NBT model
- [03-registries.md](03-registries.md) — the `IRegistry` pattern and `Registries`
- [09-network-and-protocol.md](09-network-and-protocol.md) — `BlockActorDataPacket` and client sync
- [07-levels-and-worlds.md](07-levels-and-worlds.md) — chunks, ticking, and persistence

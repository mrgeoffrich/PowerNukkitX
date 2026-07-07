# Blocks

Every block type in PowerNukkitX is a Java class. The block system has three layers:

1. **`Block`** — the behavior class (one subclass per block type, `BlockStone`, `BlockAcaciaDoor`, …). An instance also carries a world position (`Block extends Position`).
2. **`BlockState`** — the immutable, canonical identity of a block *variant* (identifier + property values). This is what maps to a Bedrock network/runtime id.
3. **`BlockProperties`** — the schema: which typed properties a block identifier has, and the full set of valid `BlockState`s it can take.

A `Block` instance holds exactly one `BlockState` (`Block.blockstate`, `Block.java:54`) plus a position and layer. Content lives in `src/main/java/cn/nukkit/block/` (~1,200 block classes) with the state model under `block/property/`.

See [Registries](03-registries.md) for how blocks are registered and [Block Entities](08-block-entities.md) for tile-entity–backed blocks (chests, signs, furnaces).

## One class per block

Each vanilla block is a concrete subclass of `Block` (usually via an intermediate like `BlockSolid`, `BlockFlowable`, `BlockWoodenDoor`). The minimal contract is a static `PROPERTIES` field and a `getProperties()` override. `BlockStone` (`BlockStone.java:10`) is the canonical shape:

```java
public class BlockStone extends BlockSolid {
    public static final BlockProperties PROPERTIES = new BlockProperties(STONE);   // no extra properties

    @Override @NotNull
    public BlockProperties getProperties() { return PROPERTIES; }

    public BlockStone()                    { this(PROPERTIES.getDefaultState()); }
    public BlockStone(BlockState state)    { super(state); }

    @Override public double getHardness()  { return 1.5; }
    @Override public int getToolType()     { return ItemTool.TYPE_PICKAXE; }
    @Override public int getToolTier()     { return ItemTool.TIER_WOODEN; }
    @Override public Item[] getDrops(Item item) { return new Item[]{ Block.get(COBBLESTONE).toItem() }; }
}
```

Conventions:

- **Class name** = `Block` + PascalCase of the identifier path (`minecraft:acacia_door` → `BlockAcaciaDoor`).
- **Identifier constants** live in the `BlockID` interface (`String ACACIA_DOOR = "minecraft:acacia_door"`, `BlockID.java:9`); `Block implements BlockID`, so subclasses reference `STONE`, `COBBLESTONE`, etc. unqualified.
- **Two constructors**: a no-arg one that defaults to `PROPERTIES.getDefaultState()`, and a `BlockState`-taking one that the registry uses when reconstructing a placed block.
- `getProperties()` **must** be overridden and return the class's own `PROPERTIES` — the registry enforces this for custom blocks (`BlockRegistry.java:1399`).

Fetch a block instance with the static factories on `Block` (`Block.java:66`–`177`): `Block.get(id)`, `Block.get(id, pos)`, `Block.get(BlockState)`, `Block.getWithState(id, state)`. Unknown ids fall back to `BlockAir`.

## The BlockState model

### Block properties

A **property** is a typed, named axis of variation (Bedrock block states). All property types implement the sealed `BlockPropertyType<DATATYPE>` (`block/property/type/BlockPropertyType.java:14`). There are exactly three:

| Type | Class | Values | `of(...)` factory |
|------|-------|--------|-------------------|
| Boolean | `BooleanPropertyType` | `true`/`false`, 1 bit | `of(name, defaultData)` |
| Int | `IntPropertyType` | `[min, max]`, `computeRequiredBits(min,max)` bits | `of(name, min, max, defaultData)` |
| Enum | `EnumPropertyType<T>` | `T.values()`, bits from ordinal count | `of(name, enumClass, defaultData)` |

Each type knows its `getBitSize()`, `getDefaultValue()`, and `getValidValues()`, and produces a `BlockPropertyValue` (a bound name+value pair) via `createValue` / `tryCreateValue`. The ~700 vanilla property singletons are pre-declared in `CommonBlockProperties` (`block/property/CommonBlockProperties.java`), e.g.:

```java
BooleanPropertyType OPEN_BIT      = BooleanPropertyType.of("open_bit", false);
IntPropertyType     GROWTH        = IntPropertyType.of("growth", 0, 7, 0);
IntPropertyType     AGE_16        = IntPropertyType.of("age", 0, 15, 0);
EnumPropertyType<MinecraftCardinalDirection> MINECRAFT_CARDINAL_DIRECTION = ...;
```

`BlockAcaciaDoor` (`BlockAcaciaDoor.java:7`) composes four of them:

```java
public static final BlockProperties PROPERTIES = new BlockProperties(ACACIA_DOOR,
    CommonBlockProperties.MINECRAFT_CARDINAL_DIRECTION,
    CommonBlockProperties.OPEN_BIT,
    CommonBlockProperties.UPPER_BLOCK_BIT,
    CommonBlockProperties.DOOR_HINGE_BIT);
```

Enum property values are declared under `block/property/enums/` (e.g. `PillarAxis`, `MinecraftCardinalDirection`, `Color`).

### BlockProperties: the state schema

`BlockProperties` (`block/property/BlockProperties.java:27`) is constructed with an identifier plus zero or more `BlockPropertyType`s. In its constructor it:

1. Sums each property's `getBitSize()` into a total `bitSize` — capped at **16 bits** (`BlockProperties.java:49`; throws if exceeded).
2. Enumerates the **cartesian product** of all property valid-values (`initStates()`, `BlockProperties.java:62`), building one `BlockStateImpl` per combination.
3. Indexes them by a 16-bit `specialValue` (the packed property indices) and resolves the `defaultState` from the default value of each property.

So `BlockProperties` = the complete, precomputed set of states for one block id. Useful accessors: `getDefaultState()`, `getBlockState(short specialValue)`, `getBlockState(property, value)`, `containBlockState(...)`, `getPropertyTypeSet()`.

### BlockState identity and hashing

`BlockState` (`block/BlockState.java:18`) is an `@Unmodifiable` interface (impl `BlockStateImpl`). Key facts:

- **Identity is the `blockStateHash()`** — a 32-bit hash of `identifier` + serialized property values (`HashUtils.computeBlockStateHash`). Two states are equal iff their hashes match; states are interned so equal states are `==` (see `Block.equals`, `Block.java:1578`, comparing `b1.blockstate == b2.blockstate`).
- **`specialValue()`** is the compact per-identifier index packing property indices into `bitSize` bits (`BlockState.computeSpecialValue`, `BlockState.java:23`). This is what's stored in chunk sub-storage palettes.
- Mutating a property returns a **new** state: `setPropertyValue(properties, property, value)` looks up the target state in the properties schema rather than editing in place.

`Block` delegates to its state: `getRuntimeId()` returns `blockstate.blockStateHash()` (`Block.java:814`), `setPropertyValue` swaps `this.blockstate` for the resolved state (`Block.java:794`), and `isDefaultState()` compares against `getProperties().getDefaultState()`.

### From Block to runtime id (the palette)

`BlockStateRegistry` (`registry/BlockStateRegistry.java:25`) is an `Int2ObjectOpenHashMap<BlockState>` keyed by `blockStateHash()`. At init it reads the vanilla block palette from `gamedata/kaooot/block_palette.nbt` (`BlockStateRegistry.java:30`), and for each palette entry looks up the matching `BlockState` (registered by `Registries.BLOCKSTATE`) to validate the hash↔name mapping and cache the block's map color into `Block.VANILLA_BLOCK_COLOR_MAP`.

The chain is therefore: `Block` → `BlockState` (`blockstate` field) → `blockStateHash()` (runtime id) → palette entry. Chunk storage keeps the `specialValue` per block id; the network layer sends the runtime hash. Custom blocks get their state hashes registered via `Registries.BLOCKSTATE::registerInternal` during registration (`BlockRegistry.java:1429`).

## Block lifecycle and overridable hooks

`Block` is a large behavior surface. The methods below are the ones most block classes override (all on `Block.java`):

| Method | Purpose | Default |
|--------|---------|---------|
| `place(item, block, target, face, fx, fy, fz, player)` | Perform placement; must set the block in the world. | `setBlock(this, this, true, true)` |
| `onBreak(item)` | Handle breaking; replace with air. | sets layer to `AIR` |
| `onActivate(item, player, face, fx, fy, fz)` | Right-click interaction (only if `canBeActivated()`). | `false` |
| `onUpdate(type)` | Block update tick — dispatch on `Level.BLOCK_UPDATE_*`. | custom-block scheduled ticking |
| `onNeighborChange(side)` | A neighboring block changed. | no-op |
| `onEntityCollide(entity)` | Entity is inside the block (needs `hasEntityCollision()`). | no-op |
| `onEntityStepOn/StepOff(entity)` | Step sensor (needs `hasEntityStepSensor()`). | no-op |
| `onProjectileHit(...)` | A projectile struck the block. | `false` |
| `getDrops(item)` | Items dropped when broken. | `[toItem()]` if harvestable |
| `getDropExp()` | XP dropped. | `0` |
| `toItem()` | Item form of the block. | `ItemBlock` of default state |
| `canBeReplaced()` | May be overwritten by placement (grass, water). | `false` |
| `canBePlaced()` / `canBeActivated()` | Placement / interaction gating. | `true` / `false` |
| `canBePushed()` / `canBePulled()` / `breaksWhenMoved()` | Piston behavior. | `true` / `true` / `false` |
| `getHardness()` | Base mining time factor. | `10` |
| `getResistance()` | Explosion resistance. | `1` |
| `getToolType()` / `getToolTier()` | Correct tool class / tier for drops. | `TYPE_NONE` / `0` |
| `canHarvestWithHand()` | Whether hand-mining yields drops. | `true` |
| `getLightLevel()` | Emitted light 0–15. | `0` |
| `getLightFilter()` | Light absorbed 0–15. | 15 if solid & opaque |
| `isTransparent()` / `isSolid()` / `canPassThrough()` | Collision & rendering flags. | `false` / `true` / `false` |
| `getBoundingBox()` / `getCollisionBoundingBox()` | Shape for physics/selection. | full cube (`this`) |
| `getColor()` | Map color (from palette or custom def). | palette color |
| `isPowerSource()` / `getWeakPower(face)` / `getStrongPower(side)` | Redstone. | `false` / `0` / `0` |
| `tickRate()` | Scheduled-update delay hint. | `10` |
| `getProperties()` | **Abstract** — the block's state schema. | — |

**Mining time** is computed centrally in `calculateBreakTime(item, player)` (`Block.java:960`) from `getHardness()`, tool correctness (`canHarvest`, `correctTool0`), efficiency/haste/mining-fatigue effects, Aqua Affinity, and in-water/in-air penalties — subclasses normally only tune `getHardness`, `getToolType`, `getToolTier`, and `getDrops`.

## Ticking: random and scheduled

`Block.onUpdate(int type)` is the single dispatch point. The `type` is one of the `Level` constants (`Level.java:140`):

| Constant | Meaning |
|----------|---------|
| `BLOCK_UPDATE_NORMAL` (1) | Neighbor/placement-driven update. |
| `BLOCK_UPDATE_RANDOM` (2) | Random tick (only for ids where `Level.canRandomTick(id)`). |
| `BLOCK_UPDATE_SCHEDULED` (3) | Fired after `Level.scheduleUpdate(block, delay)`. |
| `BLOCK_UPDATE_WEAK` (4) / `_REDSTONE` (6) | Redstone propagation. |
| `BLOCK_UPDATE_TOUCH` (5) | Player interaction touch. |
| `BLOCK_UPDATE_MOVED` | Piston movement. |

`BlockCrops` (`BlockCrops.java:91`) shows the two common paths — self-destruct on a bad neighbor via `BLOCK_UPDATE_NORMAL`, and grow on `BLOCK_UPDATE_RANDOM`:

```java
@Override
public int onUpdate(int type) {
    if (type == Level.BLOCK_UPDATE_NORMAL) {
        if (!this.down().getId().equals(FARMLAND)) { this.getLevel().useBreakOn(this); return type; }
    } else if (type == Level.BLOCK_UPDATE_RANDOM) {
        if (ThreadLocalRandom.current().nextInt(2) == 1 && getLevel().getFullLight(this) >= getMinimumLightLevel()) {
            // clone, bump GROWTH, fire BlockGrowEvent, setBlock(...)
        }
    }
    return 0;
}
```

Ticking connects to the world through `Level`:

- **Random ticks** fire on `canRandomTick()` blocks in loaded chunks each tick (subset chosen per sub-chunk).
- **Scheduled ticks** are queued with `Level.scheduleUpdate(block, delay)` (`Level.java:1795`) and fire once after `delay` ticks as `BLOCK_UPDATE_SCHEDULED`; a block that wants to keep ticking re-schedules itself and returns `BLOCK_UPDATE_SCHEDULED` (see the base `Block.onUpdate`, `Block.java:252`).
- **Neighbor updates** are triggered by `Level.updateAround(...)` (`Level.java:1753`) when a block changes, invoking each neighbor's `onUpdate(BLOCK_UPDATE_NORMAL)`.
- Returning `0` from `onUpdate` stops further ticking; per-world ticking can be disabled by id via `chunkSettings().disableBlockTicking()` (`Block.isTickingDisabled`, `Block.java:1779`).

## Custom blocks (plugin API)

A plugin block is a normal `Block` subclass that additionally implements `CustomBlock` (`block/customblock/CustomBlock.java:18`). The interface adds server-side property getters (`getHardness`, `getResistance`, `getFrictionFactor`, `getLightLevel`, `getLightFilter`), `getId()`, and — the important one — `getDefinition()` returning a `CustomBlockDefinition`.

`CustomBlockDefinition` (`block/customblock/CustomBlockDefinition.java:50`) is a `record(identifier, nbt, tickSettings, isStepSensor)` built through a fluent `Builder`. The builder assembles the Bedrock behavior-pack component NBT that is sent to the client **and** now also drives server-side behavior (bounding box, resistance, light, ticking). Get one with `CustomBlockDefinition.builder(this)`.

### Defining a block

```java
public class MyBlock extends BlockSolid implements CustomBlock {
    public static final BlockProperties PROPERTIES = new BlockProperties("myplugin:my_block");

    @Override @NotNull public BlockProperties getProperties() { return PROPERTIES; }
    public MyBlock()                 { this(PROPERTIES.getDefaultState()); }
    public MyBlock(BlockState state) { super(state); }

    @Override public String getId()          { return "myplugin:my_block"; }
    @Override public double getHardness()    { return 3.0; }
    @Override public double getResistance()  { return 6.0; }
    @Override public double getFrictionFactor() { return 0.6; }
    @Override public int getLightLevel()     { return 0; }
    @Override public int getLightFilter()    { return 15; }

    @Override
    public CustomBlockDefinition getDefinition() {
        return CustomBlockDefinition.builder(this)
            .name("My Block")
            .texture("my_block")                       // maps to a terrain texture key
            .destructibleByMining(3.0f)                // seconds; false = unbreakable
            .destructibleByExplosion(true)
            .friction(0.6f)
            .lightEmission(0)
            .lightDampening(15)
            .creativeCategory(CreativeCategory.CONSTRUCTION)
            .creativeGroup("itemGroup.name.concrete")
            .geometry("geometry.full_block")           // or geometry(Geometry) for bones/culling
            .build();
    }
}
```

### Builder surface (selected)

| Method | Component / effect |
|--------|-------------------|
| `name(String)` | `minecraft:display_name` |
| `texture(String)` / `materials(Materials)` | `minecraft:material_instances` (single or per-face) |
| `destructibleByMining(float\|boolean)` | `minecraft:destructible_by_mining` (mining seconds; drives `canBeMinedWith`) |
| `destructibleByExplosion(int\|boolean)` | `minecraft:destructible_by_explosion` (feeds `getResistance`) |
| `friction(float)` | `minecraft:friction` |
| `lightEmission(int)` / `lightDampening(int)` | `minecraft:light_emission` / `minecraft:light_dampening` |
| `geometry(String\|Geometry)` | `minecraft:geometry` (default `minecraft:geometry.full_block`) |
| `collisionBox(origin, size)` / `selectionBox(...)` | `minecraft:collision_box` / `minecraft:selection_box` |
| `transformation(...)` / `rotation(Vector3f)` | `minecraft:transformation` |
| `permutation(s)(...)` | conditional/partial rendering permutations |
| `creativeCategory(...)` / `creativeGroup(...)` | creative-inventory placement (`menu_category`) |
| `blockTick(min, max, looping)` | server-side scheduled ticking (`BlockTickSettings`) |
| `isPlayerInteractable(bool)` | enables `canBeActivated()` / `onActivate` |
| `isStepSensor(bool)` | enables `onEntityStepOn/StepOff` |
| `blockTags(String...)` | attaches block tags |
| `customBuild(Consumer<CompoundTag>)` | raw NBT escape hatch before finalizing |

The builder auto-generates the `properties` NBT from the block's `BlockProperties` (`getPropertiesNBT()`, `CustomBlockDefinition.java:564`), translating each `BooleanPropertyType` / `IntPropertyType` / `EnumPropertyType` into the client enum list. It also allocates an internal client runtime id starting at 10000 (`CustomBlockDefinition.java:52`).

**Server-side hooks reading the definition.** Base `Block` methods pull from the active definition when the block implements `CustomBlock` (via `getCustomDefinition()`, `Block.java:1772`): `getResistance` reads `destructible_by_explosion`, `getFrictionFactor` reads `friction`, `getLightLevel`/`getLightFilter` read the light components, `getBoundingBox` reads `collision_box`, and the base `onUpdate` implements looping scheduled ticks from `tickSettings()` (`Block.java:252`).

### Registering

Register in your plugin's `onLoad`/`onEnable` through `Registries.BLOCK`:

```java
Registries.BLOCK.registerCustomBlock(this, MyBlock.class);
```

`registerCustomBlock` (`BlockRegistry.java:1384`) enforces the contract: the class must be non-abstract, declare `public static final BlockProperties PROPERTIES`, and override `getProperties()`. It then constructs the block via fast-reflection, stores the `CustomBlockDefinition`, registers a custom item runtime id, adds a creative-inventory entry if applicable, and registers every generated `BlockState` into `Registries.BLOCKSTATE`. Definitions are looked up later by id through `BlockRegistry.getCustomBlockDefinitionByIdStatic(...)`. See [Registries](03-registries.md) and [Items](05-items.md) (custom items follow the same pattern).

## Related

- [Registries](03-registries.md) — `BLOCK`, `BLOCKSTATE`, and registration order.
- [Block Entities](08-block-entities.md) — blocks backed by tile entities (`BlockEntityHolder`).
- [Items](05-items.md) — `ItemBlock`, `toItem()`, and the custom-item API.
- [Levels & Worlds](07-levels-and-worlds.md) — chunk storage, palettes, and the tick loop that drives block updates.
- [Events](16-events.md) — `BlockGrowEvent`, `BlockPlaceEvent`, `BlockBreakEvent`, etc.

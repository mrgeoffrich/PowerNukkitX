# 06 — Entities

Entities are every non-block, non-item actor in a world: mobs, players, projectiles, dropped items, falling blocks, vehicles, XP orbs, and weather effects. All of them descend from the abstract `Entity` class (`src/main/java/cn/nukkit/entity/Entity.java:121`). Concrete entity classes live in `src/main/java/cn/nukkit/entity/` and its subpackages; the mob-AI system lives under `entity/ai/`.

This chapter maps the class hierarchy, entity data and NBT, the tick/lifecycle, the behavior-based AI system, `EntityRegistry`, and attributes/effects. For NBT details see [20-nbt.md](20-nbt.md); for effects see [21-utilities-and-internals.md](21-utilities-and-internals.md); the special player entity is covered in [10-player-lifecycle.md](10-player-lifecycle.md).

## Class hierarchy

`Entity extends Location implements Metadatable, EntityID` — so every entity *is* a position (`x/y/z/yaw/pitch/level`) and carries the `EntityID` string-constant table (`ZOMBIE`, `CREEPER`, …).

```
Entity  (abstract; extends Location)
├── EntityLiving  (implements EntityDamageable)   — health, damage, effects, breath
│   └── EntityCreature  (implements EntityNameable, EntityAgeable)
│       └── EntityPhysical  (implements EntityAsyncPrepare)  — physics/collision, async tick
│           └── EntityIntelligent  (implements LogicalUtils, EntityControlUtils)  — holds a BehaviorGroup (AI)
│               ├── mob/EntityMob  (implements EntityInventoryHolder, EntityCanAttack)  → EntityZombie, EntityCreeper, EntitySkeleton, ...
│               │   └── mob/EntityBoss  → EntityWither, EntityEnderDragon
│               └── passive/EntityAnimal  → EntityCow, EntitySheep, EntityWolf, ...
├── EntityHumanType → EntityHuman → Player   (the human/player branch)
├── projectile/EntityProjectile  → EntityArrow, EntitySnowball, EntityEgg, ...
├── item/EntityItem, item/EntityArmorStand, item/EntityVehicle (boats/minecarts), item/EntityFallingBlock, ...
└── weather/EntityWeather → EntityLightningBolt
```

| Class | File | Adds |
|-------|------|------|
| `Entity` | `entity/Entity.java:121` | position, motion, bounding box, metadata, NBT, spawn/despawn, base tick, `attack`, effects, attributes |
| `EntityLiving` | `entity/EntityLiving.java:65` | health max, `EntityDamageEvent` handling for living, knockback, drowning/air, `EntityDeathEvent` |
| `EntityCreature` | `entity/EntityCreature.java:13` | nameable + ageable creature base |
| `EntityPhysical` | `entity/EntityPhysical.java:35` | full physics (gravity/drag/step height), async prepare (`EntityAsyncPrepare`) |
| `EntityIntelligent` | `entity/EntityIntelligent.java:28` | `IBehaviorGroup behaviorGroup` — the AI hook (`requireBehaviorGroup()`) |
| `EntityMob` | `entity/mob/EntityMob.java:34` | hostile-mob base, inventory holder, `EntityCanAttack` |
| `EntityAnimal` | `entity/passive/EntityAnimal.java:17` | passive-animal base |
| `EntityProjectile` | `entity/projectile/EntityProjectile.java:40` | thrown/shot projectile physics + hit detection |

Many cross-cutting concerns are opt-in **marker interfaces** in `entity/` rather than superclass levels: `EntityWalkable`, `EntitySwimmable`, `EntityFlyable`, `EntityAgeable`, `EntityRideable`, `EntityShearable`, `EntityOwnable`, `EntitySmite`, `EntityCanSit`, `EntityHealable`, `EntityExplosive`, etc. `Entity.attack(...)` branches on these (e.g. `EntitySwimmable.canDrown()`, `EntityFlyable.hasFallingDamage()` at `Entity.java:1391`).

## Identity: runtime id, network id, identifier

Three distinct identities:

- **Identifier** — the Bedrock string like `minecraft:zombie`, returned by the abstract `getIdentifier()` (`Entity.java:440`). Each concrete class overrides it (e.g. `EntityZombie.getIdentifier()` returns `ZOMBIE`).
- **Network id (rid)** — the numeric Bedrock actor type, resolved via `getNetworkId()` → `Registries.ENTITY.getEntityNetworkId(getIdentifier())` (`Entity.java:1499`).
- **Runtime id** — `long id` (`Entity.java:223`), assigned per server run from the global `entityCount` counter; changes across restarts. This is the id used in packets to address a live actor.

`entityUniqueId` (a `UUID`, `Entity.java:219`) is the persistent identity saved to NBT (`uuid`).

## Entity data (metadata / data flags / properties)

Entities expose several parallel data channels, all synced to clients:

| Channel | Storage | Purpose |
|---------|---------|---------|
| Actor data map | `ActorDataMap actorDataMap` (`Entity.java:123`) | Bedrock `ActorDataType` values (air supply, scale, name, bounding-box size, …) via `getDataProperty/setDataProperty`. |
| Actor flags | `ActorFlags` (Cloudburst enum) | boolean state bits — `setDataFlag(ActorFlags.TAMED, true)`, `SADDLED`, `CHESTED`, etc. (`EntityLiving.java:136`). |
| Entity properties | `intProperties`, `floatProperties` maps (`Entity.java:239`) + `EntityProperty` definitions | custom `int`/`float`/`bool`/`enum` properties declared per type (`initEntityProperties`, called from the constructor at `Entity.java:282`). |
| Attributes | `Map<Integer, Attribute> attributes` (`Entity.java:241`) | ranged numeric stats — see [Attributes](#attributes). |

`Metadatable` (the plugin-facing key/value metadata API) is a separate system layered on top via `setMetadata/getMetadata`.

Position and motion are plain fields: `motionX/Y/Z` (`Entity.java:171`), `lastX/lastY/lastZ`, and the derived `Location` fields. The collision box is `AxisAlignedBB boundingBox` (`Entity.java:189`), recomputed from `getWidth()`/`getHeight()` (each concrete entity overrides these — e.g. `EntityZombie` returns width `0.6`, height `1.9`). `offsetBoundingBox` and the `onGround`/`isCollided*` flags are updated during movement.

## NBT: saving and loading

- **Construction** goes through `Entity(IChunk chunk, CompoundTag nbt)` (`Entity.java:281`), which calls `init(chunk, nbt)` → `initEntity()`. Subclasses override `initEntity()` to read their fields from `this.nbt` (e.g. `EntityLiving.initEntity()` reads `Health`, `Tamed`, `Chested`, baby/grow state at `EntityLiving.java:118`).
- **Default NBT** for a fresh spawn is built by `getDefaultNBT(pos, motion, yaw, pitch)` (`Entity.java:392`) — writes `Pos`, `Motion`, `Rotation` lists.
- **Saving** is `saveNBT()` (`Entity.java:1099`): writes `identifier`, `CustomName*`, `uuid`, `Pos`/`Motion`/`Rotation`, `FallDistance`, `Fire`, `Air`, `OnGround`, `Invulnerable`, `Scale`, plus `ActiveEffects` and `Attributes` lists. `EntityIntelligent.saveNBT()` additionally persists AI memory via `getBehaviorGroup().save(this)` (`EntityIntelligent.java:108`).
- `saveWithChunk` (`Entity.java:238`) controls whether an entity is serialized with its chunk; transient entities (e.g. some projectiles) set it false.

## Creating entities

Static factories on `Entity` funnel into the registry:

```java
Entity.createEntity("minecraft:zombie", position);          // by identifier + Position
Entity.createEntity(networkId, position);                    // by numeric network id
Entity.createEntity(identifier, chunk, nbt, args...);        // full control
```

All of these delegate to `Registries.ENTITY.provideEntity(id, chunk, nbt, args)` (`Entity.java:346`, `EntityRegistry.java:305`). The entity is not visible until added to the world and spawned (`level.addEntity` + `spawnToAll()`).

## Lifecycle

| Phase | Method | Notes |
|-------|--------|-------|
| Construct | `Entity(chunk, nbt)` → `init` → `initEntity()` | reads NBT, sets health/attributes, builds bounding box; `EntityIntelligent.initEntity()` builds the behavior group (`EntityIntelligent.java:49`). |
| Spawn to viewers | `spawnTo(Player)` / `spawnToAll()` | sends `AddEntityPacket`/`AddItemEntityPacket`; tracks viewers in `hasSpawned` (`Entity.java:1238`, `:5684`). |
| Tick (sync) | `onUpdate(int currentTick)` | called each server tick; runs `entityBaseTick(tickDiff)` then `updateMovement()` unless immobile (`Entity.java:1938`). Returns `false` when closed. |
| Tick (async/AI) | `asyncPrepare(int currentTick)` | for `EntityPhysical`+; `EntityIntelligent` runs the whole AI pipeline here (`EntityIntelligent.java:84`). |
| Damage | `attack(EntityDamageEvent)` / `attack(float)` | applies modifiers, fires the event, mutates health (`Entity.java:1372`). |
| Death | `kill()` → `EntityDeathEvent` (in `EntityLiving`) | drops loot, then `close()`. |
| Despawn / remove | `close()` → `close(true)` | fires `EntityDespawnEvent`, `despawnFromAll()`, removes from chunk + level (`Entity.java:5702`). |

`onUpdate` is the synchronous heartbeat; `entityBaseTick` handles fire ticks, effect ticking, air/drowning, portal ticks, and lifetime (`ticksLived`, `deadTicks`). Effects are ticked from the effect map (`effects`, `Entity.java:128`).

### Damage path

`attack(EntityDamageEvent source)` (`Entity.java:1372`) is the single choke point:

1. Applies critical-hit and absorption `DamageModifier`s.
2. Short-circuits immunities (fire resistance, non-drowning aquatic, non-falling flyers).
3. Fires the event through the plugin manager — `if (source.isCancelled()) return false` (`Entity.java:1400`).
4. Runs weapon enchantment `doAttack` hooks (fire aspect, etc.).
5. Applies knockback/absorption, sets `lastDamageCause`, subtracts `getFinalDamage()` from health, and (for players) handles the Totem of Undying.

`EntityDamageEvent` subclasses carry the source: `EntityDamageByEntityEvent`, `EntityDamageByChildEntityEvent`, `EntityDamageBlockedEvent` (all in `event/entity/`). `EntityIntelligent.attack()` also records the hit into AI memory (`BE_ATTACKED_EVENT`, `LAST_BE_ATTACKED_TIME`) so behaviors can react (`EntityIntelligent.java:114`). See [16-events.md](16-events.md).

## Mob AI: the behavior system

The AI lives in `entity/ai/`. Only `EntityIntelligent` and below have it. An entity gets AI by overriding `requireBehaviorGroup()` to return a populated `BehaviorGroup`; the default is `EmptyBehaviorGroup` (`EntityIntelligent.java:70`).

### Pipeline (per async tick)

`EntityIntelligent.asyncPrepare` (`EntityIntelligent.java:84`) drives the group in a fixed order (skipped entirely if `enableMobAi()` is off or the entity is immobile):

```
collectSensorData        → sensors write facts into memory
evaluateCoreBehaviors    → start/keep "core" behaviors (never preempted)
evaluateBehaviors        → pick the highest-priority passing normal behavior(s)
tickRunningCoreBehaviors → execute() running core behaviors
tickRunningBehaviors     → execute() running behaviors; stop when execute() returns false
updateRoute              → submit/refresh pathfinding, advance move direction
applyController          → controllers translate intent into motion/rotation
```

`isActive` (`EntityIntelligent.java:36`) is set from whether the entity sits in a high-light chunk; inactive entities have their route/behavior cycles slowed (`calcActiveDelay`, `BehaviorGroup.java:440`).

### The pieces

| Concept | Interface / class | Role |
|---------|-------------------|------|
| Behavior | `ai/behavior/Behavior.java` (`IBehavior`) | pairs one **executor** + one **evaluator**, with `priority`, `weight`, `period`, `reevaluate`. |
| Behavior group | `ai/behaviorgroup/BehaviorGroup.java` (`IBehaviorGroup`) | owns behaviors, core behaviors, sensors, controllers, route finder, and the memory storage; runs the pipeline. |
| Evaluator | `ai/evaluator/IBehaviorEvaluator` | returns `true` when a behavior may run — e.g. `EntityCheckEvaluator`, `MemoryCheckNotEmptyEvaluator`, `DistanceEvaluator`, `ProbabilityEvaluator`, `RandomSoundEvaluator`, `AllMatchEvaluator`/`AnyMatchEvaluator`/`NotMatchEvaluator` composites. |
| Executor | `ai/executor/IBehaviorExecutor` | performs the action across ticks; `execute()` returning `false` ends it. E.g. `MeleeAttackExecutor`, `MoveToTargetExecutor`, `FlatRandomRoamExecutor`, `JumpExecutor`, `PlaySoundExecutor`. Species-specific executors live in subpackages (`executor/panda/`, `executor/enderdragon/`, …). |
| Sensor | `ai/sensor/ISensor` | scans the world on a period and writes to memory — `NearestPlayerSensor`, `NearestTargetEntitySensor`, `BlockSensor`, `NearestItemSensor`, etc. |
| Memory | `ai/memory/` — `MemoryType`, `IMemoryStorage`/`MemoryStorage`, `CoreMemoryTypes` | typed blackboard shared by sensors, evaluators, executors. Persistent memories are (de)serialized via codecs in `ai/memory/codec/`. |
| Controller | `ai/controller/IController` | converts memory targets into physics — `WalkController`, `LookController`, `SpaceMoveController`, `LiftController`, `DiveController`, `HoppingController`, `FluctuateController`. |
| Route finder | `ai/route/finder/` | A* pathfinders: `SimpleFlatAStarRouteFinder` (ground), `SimpleSpaceAStarRouteFinder` (3D/flying), `ConditionalAStarRouteFinder`. |
| Pos evaluator | `ai/route/posevaluator/` | tells the route finder which blocks are walkable — `WalkingPosEvaluator`, `FlyingPosEvaluator`, `SwimmingPosEvaluator`, `DoorCapableWalkingPosEvaluator`. |
| Route manager | `ai/route/RouteFindingManager` | schedules pathfinding tasks off-thread; `BehaviorGroup.updateRoute` submits and consumes them (`BehaviorGroup.java:278`). |

### Behavior selection

`evaluateBehaviors` (`BehaviorGroup.java:220`) evaluates every idle behavior whose `period` has elapsed, keeps only the **highest-priority** ones that passed, and then compares that priority against the currently running behavior: higher preempts (interrupt all + start new), equal is added alongside, lower is ignored. Core behaviors (`evaluateCoreBehaviors`, `:196`) run in parallel and are never preempted. If `reevaluate` is set, a running behavior is re-checked each tick and interrupted the moment its evaluator fails (`tickRunningBehaviors`, `:136`).

### Wiring example (zombie)

`EntityZombie.requireBehaviorGroup()` (`entity/mob/EntityZombie.java:64`) is a representative build:

```java
return new BehaviorGroup(
    this.tickSpread,
    Set.of(  // core behaviors — turtle-egg trampling
        new Behavior(new NearestBlockIncementExecutor(), e -> ... instanceof BlockTurtleEgg, 1, 1)
    ),
    Set.of(  // normal behaviors, priority-ordered high→low
        new Behavior(new PlaySoundExecutor(Sound.MOB_ZOMBIE_SAY, ...), new RandomSoundEvaluator(), 7, 1),
        new Behavior(new JumpExecutor(), all(...), 6, 1, 10),
        new Behavior(new MoveToTargetExecutor(NEAREST_BLOCK, 0.3f, true), new MemoryCheckNotEmptyEvaluator(NEAREST_BLOCK), 5, 1),
        new Behavior(new MeleeAttackExecutor(ATTACK_TARGET, 0.3f, 40, true, 30), new EntityCheckEvaluator(ATTACK_TARGET), 4, 1),
        new Behavior(new MeleeAttackExecutor(NEAREST_PLAYER, ...), new EntityCheckEvaluator(NEAREST_PLAYER), 3, 1),
        new Behavior(new FlatRandomRoamExecutor(0.3f, 12, 100, ...), none(), 1, 1)  // idle wander, lowest priority
    ),
    Set.of(  // sensors feeding memory
        new NearestPlayerSensor(40, 0, 0),
        new NearestTargetEntitySensor<>(0, 16, 20, List.of(NEAREST_SUITABLE_ATTACK_TARGET), this::attackTarget),
        new BlockSensor(BlockTurtleEgg.class, NEAREST_BLOCK, 11, 15, 10)
    ),
    Set.of(new WalkController(), new LookController(true, true)),  // controllers
    new SimpleFlatAStarRouteFinder(new WalkingPosEvaluator(), this),  // pathfinder
    this
);
```

Read it top-down: sensors populate memory (nearest player, attack target, nearby turtle egg); evaluators gate each behavior on that memory; the highest-priority passing behavior's executor runs; the walk controller + A* route finder move the body toward the memory's move target. Attacking is just the `MeleeAttackExecutor` behaviors outranking the idle `FlatRandomRoamExecutor`.

## EntityRegistry

`Registries.ENTITY` (`registry/EntityRegistry.java:49`) is the content registry for entity types. `init()` (`:63`) bulk-registers every vanilla type with an `EntityDefinition(id, bid, rid, hasSpawnEgg, isSummonable)` and its class:

```java
registerInternal(new EntityDefinition(ZOMBIE, "", 32, true, true), EntityZombie.class);
```

Key mechanics:

- **Fast construction** — each class must have a `(IChunk, CompoundTag)` constructor; the registry wraps it in a `FastConstructor` (fast reflection) stored in `FAST_NEW` (`EntityRegistry.java:390`). `provideEntity` invokes it, or falls back to reflective constructors when extra `args` are passed (`:305`).
- **Id maps** — `ID2RID`/`RID2ID` map identifier ↔ network id; `getEntityNetworkId`, `getEntityIdentifier`, `getEntityClass` (`:253`–`:267`).
- **Entity properties** — if the class exposes a static `PROPERTIES` field, each `EntityProperty` is registered for that id (`registerInternal`, `:526`).
- **Spawn rules** — natural-spawn logic is registered separately via `registerSpawner(SpawnRule)` (`:547`), from `level/entity/spawners/`.
- **Network table** — `rebuildTag()` (`:569`) loads `gamedata/kaooot/entity_identifiers.nbt` and appends custom-entity definitions; this table is sent to clients so they know every actor type.

### Custom & override entities

- `registerCustomEntity(Plugin, Class)` (`:433`) registers a plugin class implementing `CustomEntity`. It resolves a `CustomEntityDefinition` (static `DEF` field or `definition()`/`getDefinition()` method, `:481`), assigns a runtime id from `RUNTIME_ID` starting at 10000 (`:551`), and auto-registers a `<id>_spawn_egg` item when `hasSpawnEgg()`. See the custom-content flow alongside [04-blocks.md](04-blocks.md)/[05-items.md](05-items.md).
- `registerOverrideEntity(Plugin, entityId, Class)` (`:410`) swaps a vanilla type's implementation class, provided the replacement extends the original.

## Attributes

`Attribute` (`entity/Attribute.java`) models ranged numeric stats synced to the client. Constants (`Attribute.java:31`+) include `ABSORPTION`, `KNOCKBACK_RESISTANCE`, `HEALTH`/`MAX_HEALTH`, `MOVEMENT_SPEED`, `FOLLOW_RANGE`, `ATTACK_DAMAGE`, `UNDER_WATER_MOVEMENT_SPEED`, `LAVA_MOVEMENT_SPEED`, plus player-only `SATURATION`, `EXHAUSTION`, `MAX_HUNGER`/`FOOD`, `EXPERIENCE_LEVEL`, `LUCK`. Each has min/default/max defined via `addAttribute(...)` (`:80`+).

Living entities store their per-instance attributes in `Entity.attributes` and persist them under the `Attributes` NBT list (`Entity.java:1159`). Concrete mobs commonly declare stats through the component pattern instead — `EntityZombie` overrides `getComponentHealth()` → `HealthComponent.value(20)` and `getComponentMovement()` → `MovementComponent.value(0.23f)` (`EntityZombie.java:118`), which seed the health and movement-speed attributes. Base movement constants (`DEFAULT_SPEED = 0.1f`, flying/underwater/lava variants) are in `Entity.java:150`.

## Effects

Potion/status effects are held in `effects` (`Map<EffectType, Effect>`, `Entity.java:128`) and ticked during `entityBaseTick`. Effect types live in `entity/effect/` (`Effect`, `EffectType`, and per-effect classes like `EffectRegeneration`, `EffectFireResistance`, `EffectAbsorption`). Add/remove via `addEffect(Effect)` / `removeEffect(...)` / `removeAllEffects()`; they serialize under `ActiveEffects` (`Entity.java:1142`). The Totem-of-Undying path in `attack` (`Entity.java:1437`) is a concrete example of programmatically applying effects. See [21-utilities-and-internals.md](21-utilities-and-internals.md) for the effect catalog.

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — where entities sit in the server tick loop
- [03-registries.md](03-registries.md) — the `Registries` system `EntityRegistry` is part of
- [07-levels-and-worlds.md](07-levels-and-worlds.md) — chunk entity storage, spawning, `addEntity`
- [10-player-lifecycle.md](10-player-lifecycle.md) — `Player`, the special human entity
- [12-inventory.md](12-inventory.md) — entity inventories (`EntityInventoryHolder`)
- [16-events.md](16-events.md) — `EntityDamageEvent`, `EntityDeathEvent`, spawn/despawn events
- [20-nbt.md](20-nbt.md) — the `CompoundTag` format used for entity save data

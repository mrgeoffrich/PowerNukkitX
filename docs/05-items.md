# Items

Items are the stackable objects a player carries: tools, food, armor, and the "in-hand" form of blocks. Every item is an instance of a subclass of `cn.nukkit.item.Item` (`item/Item.java:81`). PowerNukkitX follows a **one-class-per-item** pattern for vanilla content, plus a fully data-driven **custom item API** for plugins. This guide covers item identity, the overridable behaviors, enchantments, item NBT, and how to define and register a custom item.

See [03-registries.md](03-registries.md) for the registry system these fit into, [04-blocks.md](04-blocks.md) for the block side of the item↔block relationship, [12-inventory.md](12-inventory.md) for slots and containers, [13-recipes.md](13-recipes.md) for crafting and the creative inventory, and [20-nbt.md](20-nbt.md) for the tag types used throughout.

## The `Item` base class and the one-class-per-item pattern

`Item` is `abstract` and implements `Cloneable` and `ItemID` (the giant interface of `minecraft:...` string constants). Each vanilla item is a small subclass that calls `super(ID)` and overrides the handful of methods that describe its behavior. A diamond sword is representative (`item/ItemDiamondSword.java`):

```java
public class ItemDiamondSword extends ItemTool {
    public ItemDiamondSword() { super(DIAMOND_SWORD); }
    @Override public int getMaxDurability() { return ItemTool.DURABILITY_DIAMOND; }
    @Override public boolean isSword()       { return true; }
    @Override public int getTier()           { return ItemTool.TIER_DIAMOND; }
    @Override public int getAttackDamage()   { return 7; }
}
```

Food is just as small (`item/ItemApple.java` extends `ItemFood`, overriding `getNutrition()` and `getSaturation()`). `ItemFood` itself flips `isEdible()` to `true` and wires the eating tick loop (`item/ItemFood.java:26,31`).

Common intermediate base classes:

| Base class | Purpose |
| --- | --- |
| `Item` | Root; everything ultimately extends this. |
| `ItemTool` (`item/ItemTool.java`) | Tools/weapons; defines `TIER_*`, `TYPE_*`, and `DURABILITY_*` constants. |
| `ItemFood` (`item/ItemFood.java`) | Edibles; enables the consume animation and food restore. |
| `ItemArmor` | Wearables; drives `EnchantmentType` armor checks. |
| `ItemBlock` (`item/ItemBlock.java`) | The item form of a placeable block (see below). |

### Naming conventions and identifier mapping

Classes are named `Item<Thing>` (`ItemGoldenSword`, `ItemNetheritePickaxe`). Each is bound to its Bedrock identifier in `ItemRegistry.init()` by a bulk list of `register(ID, Class)` calls (`registry/ItemRegistry.java:59-67`, e.g. `register(APPLE, ItemApple.class)`). Registration stores a fast-reflection constructor (`FastConstructor`) keyed by identifier in `CACHE_CONSTRUCTORS` (`ItemRegistry.java:774-785`); `Registries.ITEM.get(id, …)` looks up that constructor and invokes it (`ItemRegistry.java:662-708`). To add a vanilla item you write the class **and** add its `register(...)` line — see [03-registries.md](03-registries.md).

If an id has no item constructor, `Item.get` falls back to the block palette: it resolves the block's default state and calls `state.toItem()`, producing an `ItemBlock` (`item/Item.java:215-228`). A bare id without a namespace is prefixed with `minecraft:` automatically (`Item.java:208`).

## Item identity: id, meta, count, NBT

An item stack is fully described by four things (`item/Item.java:86-95`):

| Field | Type | Meaning |
| --- | --- | --- |
| `id` / `identifier` | `String` / `Identifier` | The namespaced id, e.g. `minecraft:diamond_sword`. |
| `meta` | `int` | Damage/aux value (a.k.a. "data value"). Durability for tools, variant for others. |
| `count` | `int` | Stack size. |
| `tags` | `byte[]` | Serialized NBT (see [NBT on items](#nbt-on-items)). |

Construct stacks with the static factories rather than the constructors directly:

```java
Item.get("minecraft:diamond_sword");        // count 1, meta 0
Item.get(ItemID.APPLE, 0, 16);               // 16 apples
Item.get(id, meta, count, nbtBytes);         // with NBT
```

`meta` is masked to 16 bits by `setDamageRaw` (`Item.java:1480-1484`). `hasMeta`/`disableMeta()` lets a recipe ingredient match any data value (a "wildcard", `Item.java:1489-1491`). Equality is exact by default: `equals` compares id, meta (via `equalItemBlock` for block items), and NBT (`Item.java:1627-1641`); `equalsExact` additionally checks `count` (`Item.java:1607`).

### Durability and max stack

`getMaxDurability()` returns `-1` for items with no durability; tool subclasses override it with an `ItemTool.DURABILITY_*` constant (`ItemTool.java:32-47`). Durability is tracked *in `meta`* (the damage bar), and on tools/wearables writing damage also fires an `ItemWearEvent` and mirrors the value into the `Damage` NBT tag (`Item.java:2623-2634`, `2360-2371`). `getMaxStackSize()` defaults to 64, or the block's max for block items, or a `minecraft:max_stack_size` component for custom items (`Item.java:1904-1910`).

### Runtime ids (`ItemRuntimeIdRegistry`)

The network protocol identifies items by a numeric **runtime id**, not the string id. `ItemRuntimeIdRegistry` (`registry/ItemRuntimeIdRegistry.java`) maps string id → runtime id, loaded from `gamedata/kaooot/item_palette.json` at init (`ItemRuntimeIdRegistry.java:83-95`). `Item.getRuntimeId()` resolves the item id first, then falls back to the block id, then to an "unknown item block" if neither is found (`Item.java:1435-1447`). The registry also builds the **item palette** buffer sent to clients (`generatePalette`, `ItemRuntimeIdRegistry.java:52-76`) and holds the `ITEMDATA` set describing each item's version and whether it is component-based. Custom items get runtime ids allocated from a high range and registered via `registerCustomRuntimeItem` (`ItemRuntimeIdRegistry.java:189-197`).

### The item↔block relationship (`ItemBlock`)

Blocks and items are distinct systems that bridge through `ItemBlock` (`item/Item.java` protected constructor `Item(Block, …)` at `Item.java:159-171`). `ItemBlock` wraps a `Block`, takes its name, and — importantly — makes `setDamage` a no-op so its `meta` doesn't collide with the block's state (`ItemBlock.java:22-25`). Key bridge methods on `Item`:

- `isBlock()` — true when the item carries a `Block` (`Item.java:1453-1455`).
- `getBlock()` — a clone of the backing block, or air (`Item.java:1396-1403`).
- `canBePlaced()` — delegates to the block (`Item.java:1392-1394`).
- `Block.toItem()` — the reverse direction, producing the item form of a block state.

## Key overridable behaviors

`Item` returns inert defaults for these; subclasses override the ones they need. The player-interaction pipeline calls them in a defined order:

| Method | When it fires | Default |
| --- | --- | --- |
| `canBeActivated()` | Gate for right-click-on-block interactions | `false` (`Item.java:185`) |
| `onClickAir(player, dirVec)` | Right-click holding the item, not aimed at a block. Return `false` to stop `onUse`. | food/wearable hooks (`Item.java:1510-1515`) |
| `onUse(player, ticksUsed)` | After a successful `onClickAir`, once the use duration elapses | food consume (`Item.java:1524-1527`) |
| `afterUse(player)` | After `onUse` returns true — applies item cooldown | `Item.java:1532-1539` |
| `onRelease(player, ticksUsed)` | Player releases a long-hold (bow/crossbow) | `false` (`Item.java:1548`) |
| `onActivate(level, player, block, target, face, fx, fy, fz)` | Right-click *on a block* (e.g. flint & steel, hoe) | `false` (`Item.java:1574-1576`) |
| `useOn(Block)` / `useOn(Entity)` | Item used to break a block / hit an entity — applies tool wear | tool wear (`Item.java:1493-1501`) |

Tool wear is centralized: `toolUseOnBlock` / `toolUseOnEntity` decide how much durability to subtract based on whether the tool matches the block's tool type, honoring Unbreaking (`isDurable`), unbreakable flags, and the `noDamageOnBreak`/`noDamageOnAttack` overrides (`Item.java:2598-2657`).

### Tool tiers and types

`ItemTool` defines the vanilla tier ladder (`TIER_WOODEN`…`TIER_NETHERITE`) and tool types (`TYPE_SWORD`, `TYPE_PICKAXE`, `TYPE_AXE`, `TYPE_SHOVEL`, `TYPE_HOE`, `TYPE_SHEARS`, …) plus per-tier durability constants (`ItemTool.java:11-47`). An item declares its role through boolean predicates — `isSword()`, `isPickaxe()`, `isAxe()`, `isShovel()`, `isHoe()`, `isShears()`, `isBow()`, etc. — which vanilla classes override and custom items answer from their definition (`Item.java:2390-2528`). `isTool()` is true when any of the digging/sword/shears predicates is (`Item.java:2390-2396`). `getAttackDamage()` and `getTier()` supply combat and mining data.

## Enchantments

Enchantments live in `item/enchantment/`. `Enchantment` is `abstract` (`item/enchantment/Enchantment.java:72`); each vanilla enchantment is a subclass (`EnchantmentDamageAll`, `EnchantmentDurability`, …). All are instantiated into a fixed-index array in `Enchantment.init()` and cross-registered by `Identifier` (`Enchantment.java:164-289`). Every enchantment has:

- A numeric `id` and a `NAME_*` string, exposed as `ID_*`/`NAME_*` constants (`Enchantment.java:78-161`, e.g. `ID_DURABILITY = 17` / `"unbreaking"`).
- An `EnchantmentType` describing what it can apply to — `SWORD`, `DIGGER`, `ARMOR_HEAD`, `BOW`, `TRIDENT`, `BREAKABLE`, etc. `EnchantmentType.canEnchantItem(item)` answers applicability by querying the item's predicates (`item/enchantment/EnchantmentType.java:35-69`).
- A rarity, max level, and compatibility rules (`canEnchant`, `isCompatibleWith`).

Look up enchantments statically with `Enchantment.getEnchantment(int)` or `getEnchantment(String/Identifier)` (`Enchantment.java:399-426`); these return a **clone** so mutating the level is safe.

### How enchantments attach to an item

Enchantments are stored **in the item's NBT**, not as fields. Vanilla enchantments go in the `ench` list (short `id` + short `lvl`); custom (namespaced) enchantments go in a parallel `custom_ench` list (string `id` + short `lvl`) (`Item.java:469-543`). The `Item` API wraps this:

```java
Item sword = Item.get(ItemID.DIAMOND_SWORD);
sword.addEnchantment(Enchantment.getEnchantment(Enchantment.ID_DAMAGE_ALL).setLevel(5));
int lvl = sword.getEnchantmentLevel(Enchantment.ID_DAMAGE_ALL);  // 5
boolean has = sword.hasEnchantment(Enchantment.ID_DURABILITY);
```

`addEnchantment` also rewrites the `display.Name` lore for custom enchantments (`Item.java:532-552`). Related helpers: `getEnchantments()`, `canAddEnchantment()`, `removeEnchantment(...)`, `removeAllEnchantments()`, and `getEnchantmentLevel` (`Item.java:341-683`). `applyEnchantments()` gates whether an item accepts enchantments at all (`Item.java:313`).

Custom enchantments are registered through `Enchantment.register(Enchantment...)`, which rejects the reserved `minecraft` namespace and auto-generates enchanted-book item variants via runtime bytecode (`Enchantment.java:280-351`).

## NBT on items

Item metadata beyond id/meta/count is a Bedrock `CompoundTag`, stored serialized as the `tags` byte array and lazily parsed/cached into `cachedNBT` (`Item.java:1238-1280`). Serialization uses little-endian network NBT (`writeCompoundTag`/`parseCompoundTag`, `Item.java:1288-1315`). Use `getNbt()` / `getOrCreateNbt()` / `setNbt()` to work with it; `hasNbt()` reports whether any non-empty tag exists.

Standard tag layout that `Item` reads and writes:

| Tag path | Written by | Meaning |
| --- | --- | --- |
| `display.Name` | `setCustomName` (`Item.java:750-770`) | Custom item name. |
| `display.Lore` | `setLore` (`Item.java:830-851`) | Lore lines (a `ListTag<StringTag>`). |
| `ench` / `custom_ench` | `addEnchantment` | Vanilla / custom enchantments. |
| `Damage` | tool/wearable wear | Durability mirror. |
| `RepairCost` | `setRepairCost` (`Item.java:698-710`) | Anvil prior-work penalty. |
| `CanPlaceOn` / `CanDestroy` | `setCanPlaceOn`/`setCanDestroy` (`Item.java:1726-1790`) | Adventure-mode block whitelists. |
| `BlockEntityTag` | `setCustomBlockData` (`Item.java:270-284`) | Block-entity data carried on a block item. |
| `minecraft:item_lock`, `minecraft:keep_on_death` | `setItemLockMode`, `setKeepOnDeath` (`Item.java:1803-1844`) | Inventory-lock and keep-on-death flags. |
| `dynamic_properties` root | `setDynamicProperty(...)` (`Item.java:892-954`) | Scripting-style typed key/value store (double/int/bool/string/vec3), grouped by UUID and bounds-checked. |

`getCustomName()`, `getLore()`, `hasCustomName()`, `getName()`/`getDisplayName()` read these back; `getName()` falls back to an id-derived title-case string when no custom name is set (`Item.java:115-128,1382-1390`). NBT is deep-copied on `clone()` (`Item.java:1694-1708`), and `toNetwork`/`fromNetwork` convert to/from the protocol `ItemData` form (`Item.java:2695-2764`).

## The custom item API

Plugins define new items without a resource of Java-per-behavior by combining two pieces in `item/customitem/`:

1. A class that **extends `Item`** and **implements `CustomItem`** (`item/customitem/CustomItem.java`). The interface has one method, `getDefinition()`.
2. A `CustomItemDefinition` built with a fluent `SimpleBuilder`, which assembles the Bedrock component NBT sent to the client (`item/customitem/CustomItemDefinition.java:37-107`).

Most item behavior (durability, food, damage, armor, tool type) is **auto-computed** on the base `Item` class by reading components out of the definition — e.g. `getMaxStackSize`, `isEdible`, `getAttackDamage`, `isSword` all check `getCustomDefinition()` / `getCustomItemComponent(...)` when the instance is a `CustomItem` (`Item.java:2663-2693`). So the builder is usually all you need; override `Item` methods only for logic the components can't express.

### Example

```java
public class ItemMagicWand extends Item implements CustomItem {
    public ItemMagicWand() { super("myplugin:magic_wand"); }

    @Override
    public CustomItemDefinition getDefinition() {
        return CustomItemDefinition.simpleBuilder(this)
                .name("Magic Wand")
                .texture("magic_wand")                 // maps to a resource-pack texture
                .creativeCategory(CreativeCategory.EQUIPMENT)
                .creativeGroup(CreativeGroup.SWORD)
                .maxStackSize(1)
                .durability(256)
                .damage(6)
                .enchantable(ItemEnchantSlot.SWORD, 10)
                .glint(true)
                .build();
    }

    // Optional: behavior the components can't describe
    @Override
    public boolean onClickAir(Player player, Vector3 dir) {
        player.getLevel().addSound(player, Sound.MOB_EVOCATION_ILLAGER_CAST_SPELL);
        return true;
    }
}
```

Register it from your plugin's `onEnable` (see [15-plugins.md](15-plugins.md)):

```java
Registries.ITEM.registerCustomItem(this, ItemMagicWand.class);
```

`registerCustomItem` verifies the class implements `CustomItem`, builds a fast constructor, stores the `CustomItemDefinition` keyed by identifier, allocates and registers a runtime id, and — if the definition marks it creative — adds it to the creative inventory (`registry/ItemRegistry.java:797-829`).

### Builder components (selection)

`SimpleBuilder` exposes one method per Bedrock item component. All produce entries under the definition's `components` / `item_properties` NBT (`CustomItemDefinition.java:73-957`):

| Builder method | Component effect |
| --- | --- |
| `name` / `texture` (`icon`) | Display name and icon texture (`CustomItemDefinition.java:235,303`). |
| `creativeCategory` / `creativeGroup` | Creative menu placement (`:251,265,281`). |
| `maxStackSize`, `stackedByData`, `shouldDespawn` | Stacking and despawn (`:450,408,399`). |
| `damage`, `durability(max[,minChance,maxChance])` | Attack power and `minecraft:durability` (`:459,470,482`). |
| `enchantable(slot, value)` | `minecraft:enchantable` slot + anvil value (`:503,520`). |
| `food(canAlwaysEat[, nutrition, saturation, convertsTo])` | `minecraft:food` (+ default `use_modifiers`) (`:757,788`). |
| `wearable(slot[, protection, hidesLocation])` | Armor slot; forces stack size 1 (`:601,686`). |
| `digger(DiggerEntry...)`, `useEfficiency` | `minecraft:digger` destroy speeds (`:557,583`). |
| `repairable(...)` | `minecraft:repairable` items/amounts (`:711`). |
| `shooter(...)`, `throwable(...)` | Bow/crossbow and throwable behavior (`:817,875`). |
| `fuel(seconds)` | `minecraft:fuel` furnace burn time (`:915`). |
| `useAnimation`, `useModifiers`, `cooldown` | Use animation, movement/duration, cooldown category (`:929,940,953`). |
| `blockPlacer(blockId, useOn...)` | Item places a block / renders as 3D block (`:322`). |
| `tag(...)`, `glint(bool)`, `allowOffHand(bool)` | Item tags, foil/glint, off-hand slot (`:423,349,368`). |
| `customBuild(Consumer<CompoundTag>)` | Escape hatch to edit the raw definition NBT (`:970`). |

There is also a JSON-component path (`Item.readItemJsonComponents` / `ItemJsonComponents`, `Item.java:231-244,1852-1885`) for the `can_place_on`, `can_destroy`, `item_lock`, and `keep_on_death` behavior components read from behavior-pack JSON.

## Creative inventory

Whether a custom item appears in the creative menu, and in which tab/group, is decided at registration from its `creative_category` / `creative_group` properties: `registerCustomItem` calls `Registries.CREATIVE.shouldBeRegisteredItem(nbt)` and `resolveGroupIndexFromItemDefinition(...)` before `addCreativeItem` (`ItemRegistry.java:818-823`). The creative contents, groups, and the recipe system are covered in [13-recipes.md](13-recipes.md).

## Related

- [03-registries.md](03-registries.md) — `Registries.ITEM`, `ITEM_RUNTIMEID`, registration order.
- [04-blocks.md](04-blocks.md) — blocks, block states, and `Block.toItem()`.
- [12-inventory.md](12-inventory.md) — inventories and slots that hold items.
- [13-recipes.md](13-recipes.md) — crafting, fuel, and the creative inventory.
- [20-nbt.md](20-nbt.md) — the `CompoundTag`/`ListTag` types used for item NBT.
- [15-plugins.md](15-plugins.md) — registering custom content from a plugin.

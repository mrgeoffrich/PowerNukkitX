# 13 - Recipes, Crafting & Creative Content

Everything a player can craft, smelt, brew, or pull from the creative inventory is
driven by three registries: `Registries.RECIPE` (`RecipeRegistry`),
`Registries.FUEL` (`FuelRegistry`), and `Registries.CREATIVE` (`CreativeItemRegistry`),
plus the helper `CreativeGroupsRegistry`. Recipe data is loaded from JSON in
`src/main/resources/gamedata/` at boot, indexed for fast lookup, and baked into a
single cached `CraftingDataPacket` that is sent to every player on spawn.

The recipe classes live in `cn.nukkit.recipe`. Every recipe implements the
`Recipe` interface (`recipe/Recipe.java:12`), and most extend `BaseRecipe`
(`recipe/BaseRecipe.java:12`), which holds the recipe id, the result list, and the
ingredient list (`List<ItemDescriptor>`).

## The `Recipe` interface

```java
public interface Recipe {
    String getRecipeId();
    List<Item> getResults();
    List<ItemDescriptor> getIngredients();
    boolean match(Input input);
    RecipeType getType();
}
```

- `getIngredients()` returns `ItemDescriptor`s, not raw `Item`s — see
  [Ingredient descriptors](#ingredient-descriptors) below.
- `match(Input)` is the shaped/shapeless matcher used for grid crafting. Furnace,
  smithing, stonecutter, and multi recipes return a constant (`true`/`false`) because
  they are matched by ingredient set, not grid layout.
- `fastCheck(Item...)` (`recipe/Recipe.java:21`) is the default set-based matcher:
  it requires the ingredient count to equal the item count, then greedily pairs each
  ingredient descriptor against an unused input. This is what the furnace/stonecutter/
  brewing `find*` lookups use.

## Recipe types

`RecipeType` (`recipe/RecipeType.java`) enumerates every recipe kind and its Bedrock
`networkType` id. Classes marked *custom* are PNX extensions with no vanilla network
type.

| Class | `RecipeType` | Crafting block | Grid / shape | Notes |
|-------|--------------|----------------|--------------|-------|
| `ShapedRecipe` | `SHAPED` | `crafting_table` | 1-3 rows x 1-3 cols, position-sensitive | Optional mirror (horizontal symmetry) |
| `ShapelessRecipe` | `SHAPELESS` | `crafting_table` | up to 9 ingredients, any position | |
| `UserDataShapelessRecipe` | `USER_DATA_SHAPELESS_RECIPE` | shulker box | shapeless, preserves NBT | Recolor/dye keeping user data |
| `FurnaceRecipe` | `FURNACE` | `furnace` | 1 input -> 1 output | Extends `SmeltingRecipe` |
| `BlastFurnaceRecipe` | `BLAST_FURNACE` | `blast_furnace` | 1 input -> 1 output | Ores/metals |
| `SmokerRecipe` | `SMOKER` | `smoker` | 1 input -> 1 output | Food |
| `CampfireRecipe` | `CAMPFIRE` | `campfire` | 1 input -> 1 output | |
| `SoulCampfireRecipe` | `SOUL_CAMPFIRE` | `soul_campfire` | 1 input -> 1 output | Merged into campfire lookups |
| `StonecutterRecipe` | `STONECUTTER` | `stonecutter` | 1 input -> 1 output | Sent as a shapeless network recipe |
| `CartographyRecipe` | `CARTOGRAPHY` | `cartography_table` | variable inputs | Map cloning / renaming |
| `SmithingTransformRecipe` | `SMITHING_TRANSFORM` | `smithing_table` | template + base + addition | Netherite upgrades |
| `SmithingTrimRecipe` | `SMITHING_TRIM` | `smithing_table` | template + base + addition | Armor trims |
| `BrewingRecipe` | `BREWING` (custom) | brewing stand | input + reagent -> output | Sent as `PotionMixDataEntry` |
| `ContainerRecipe` | `CONTAINER` (custom) | brewing stand | input + reagent -> output | Sent as container mix |
| `MultiRecipe` | `MULTI` | none (client-side) | n/a | Fireworks, banners, map cloning, etc. |
| `ModProcessRecipe` | `MOD_PROCESS` (custom) | mod-defined | ingredient set | For mods/plugins |
| `RepairRecipe` | `REPAIR` | n/a | n/a | |

`SmeltingRecipe` (`recipe/SmeltingRecipe.java:12`) is the abstract base for the five
furnace-family recipes; each subclass differs only in its `RecipeType` and its
`getRecipeIdTag()` (`"furnace"`, `"blast_furnace"`, `"smoker"`, `"campfire"`,
`"soul_campfire"`). Two special recipes are hardcoded in
`RecipeRegistry.registerSpecial()` (`registry/RecipeRegistry.java:896`):
`DecoratedPotRecipe` and `SmithingArmorTrimCorrectedRecipe`.

## Ingredient descriptors

An ingredient is an `ItemDescriptor` (`recipe/descriptor/ItemDescriptor.java`), not a
fixed item, so a recipe can accept a tag or an item with "any" metadata. Types are
listed in `ItemDescriptorType`:

| Descriptor | Matches |
|------------|---------|
| `DefaultDescriptor` | a specific item (id + meta + count); meta may be disabled to match any damage |
| `ItemTagDescriptor` | any item carrying a Bedrock item tag, e.g. `minecraft:planks` (`descriptor/ItemTagDescriptor.java:30`) |
| `ComplexAliasDescriptor` | vanilla complex aliases |
| `MolangDescriptor` / `DeferredDescriptor` / `InvalidDescriptor` | Molang predicates, deferred, and empty-slot placeholders |

Each descriptor implements `match(Item)` and `toNetwork()` (an
`ItemDescriptorWithCount`). `ShapedRecipe.getIngredient(x, y)` returns
`InvalidDescriptor.INSTANCE` for empty cells.

## `RecipeRegistry`: loading, indexing, matching

### Loading

`init()` (`registry/RecipeRegistry.java:398`) calls `loadRecipes()`, which reads:

- `gamedata/kaooot/recipes.json` — all crafting/furnace/smithing/stonecutter/
  cartography recipes plus `potionMixes` and `containerMixes`
  (`registry/RecipeRegistry.java:538`). The `block` field selects the recipe type;
  a missing `block` with `type == 4` is a `MultiRecipe`.
- `gamedata/unknown/furnace_xp.json` — per-input smelting XP, keyed `id:meta`
  (`registry/RecipeRegistry.java:520`), stored in `recipeXpMap` and read back via
  `getRecipeXp(recipe)`.

Furnace-family recipes whose input or output is an `ItemTagDescriptor` are expanded:
`registerFurnaceRecipe` (`registry/RecipeRegistry.java:861`) enumerates every item in
the tag set and registers one concrete recipe per item. Six extra `CartographyRecipe`
entries (net ids 10002-10007) are registered so maps can be renamed without crafting
(`registry/RecipeRegistry.java:841`).

### Indexing

`register(key, recipe)` (`registry/RecipeRegistry.java:435`) stores each recipe in
three structures:

- `allRecipeMaps` — `recipeId -> Recipe`; duplicate ids throw `RegisterException`.
- `recipeMaps` — `EnumMap<RecipeType, Int2ObjectArrayMap<Set<Recipe>>>`, i.e. bucketed
  first by type and then **by ingredient count**. This is why `find*` lookups can
  jump straight to the bucket matching `items.length`.
- `networkIdRecipeMap` — `netId -> Recipe` for crafting/smithing/multi recipes, used
  to resolve a recipe when the client reports the net id it used.

Crafting recipes with no assigned UUID get a deterministic one derived from the
result item (`Utils.dataToUUID`, `registry/RecipeRegistry.java:438`). Recipe ids for
recipes constructed without an explicit id are synthesized by
`computeRecipeId(results, inputs, type)` (`registry/RecipeRegistry.java:353`), which
builds a string like `brown_shulker_box_1_0_from_..._shapeless`.

### Matching

Lookups are typed helpers, e.g. `findShapelessRecipe(Item...)`,
`findFurnaceRecipe(Item...)`, `findStonecutterRecipe(Item...)`,
`getRecipeByNetworkId(int)`. Grid crafting matching:

- **Shaped** (`recipe/ShapedRecipe.java:159`): the input matrix is first shrunk with
  `tryShrinkMatrix` (trims all-air border rows/columns), then dimensions must equal
  the recipe's `row`/`col`, and each cell's descriptor must `match` the item in that
  exact position. If `mirror` is set on a 3x3, a horizontally mirrored copy is also
  tried.
- **Shapeless** (`recipe/ShapelessRecipe.java:52`): flattens the input, then requires
  every non-null input item to match at least one ingredient descriptor (order
  irrelevant).

`CraftingRecipe.getPriority()` (`recipe/CraftingRecipe.java:31`) breaks ties — lower
value wins when multiple recipes produce the same output.

Block entities drive the smelting/brewing side: `BlockEntityFurnace` calls
`server.getRecipeRegistry().findFurnaceRecipe(raw)` and awards
`getRecipeXp(smelt)` on completion (`blockentity/BlockEntityFurnace.java:278,327`).

## `FuelRegistry`: what burns and for how long

`FuelRegistry` (`registry/FuelRegistry.java`) is a flat `id#meta -> burnTime` map,
populated entirely in code in `init()`. Burn time is measured in ticks. Representative
entries:

| Fuel | Ticks |
|------|-------|
| Lava bucket | 20000 |
| Coal block | 16000 |
| Dried kelp block | 4000 |
| Blaze rod | 2400 |
| Coal / charcoal | 1600 |
| Boats / chest boats | 1200 |
| Planks, logs, fences, stairs, slabs, crafting/smithing tables | 300 |
| Wooden tools, signs, doors, banners | 200-300 |
| Sticks, saplings, wool, carpet, buttons, bowls | 50-100 |

`getFuelDuration(item)` returns the burn time (0 if not a fuel), and `isFuel(item)`
tests membership; both fall back to the block id for block-items
(`registry/FuelRegistry.java:312`). `Item.getFuelTime()` wraps these — it first honors
a custom item's `minecraft:fuel` component, then defers to `Registries.FUEL`
(`item/Item.java:1916`). Plugins add fuels with `Registries.FUEL.register(item, ticks)`.

## Creative inventory

### `CreativeItemRegistry`

`CreativeItemRegistry` (`registry/CreativeItemRegistry.java`) loads
`gamedata/kaooot/creative_items.json` in `init()`. It builds two things:

- **Groups** — `groups[]` become `CraftingCatalogGroup` entries (category + name +
  icon), stored in `GROUPS`. The last group index per category is cached in
  `LAST_CONSTRUCTION_INDEX`, `LAST_EQUIPMENTS_INDEX`, `LAST_ITEMS_INDEX`,
  `LAST_NATURE_INDEX` (`registry/CreativeItemRegistry.java:86`).
- **Items** — `items[]` become `CreativeItemData(networkItem, index, groupIndex)` in
  the ordered `ITEM_DATA` set, and the `Item` itself is stored in `MAP` by index.
  Block-items carry `block_state_b64` NBT resolved against `Registries.BLOCKSTATE`;
  pure items are cached in `INTERNAL_DIFF_ITEM`.

Category placement for custom content is resolved from the item/block's
`menu_category` (blocks) or `item_properties.creative_category`/`creative_group`
(items) NBT — see `resolveGroupIndexFromBlockDefinition` /
`resolveGroupIndexFromItemDefinition`. Runtime mutation helpers:
`addCreativeItem(item[, groupIndex])`, `removeCreativeItem(item)`,
`isCreativeItem(item)`, `getCreativeItems()`.

### `CreativeGroupsRegistry`

`CreativeGroupsRegistry` (`registry/CreativeGroupsRegistry.java`) lets plugins inject
**new** creative groups. `load(def)` stages a custom group; `register()` then splices
each custom group into its category *before* that category's wildcard/"all" group,
rebuilds the master group list, and remaps every `CreativeItemData.groupIndex` so
vanilla and custom items stay in the right tabs.

## Sending crafting data to the client

`rebuildPacket()` (`registry/RecipeRegistry.java:479`) constructs a single
`CraftingDataPacket`: crafting/stonecutter/smithing/multi recipes are added via each
recipe's `toNetwork()` from `networkIdRecipeMap`; furnace-family recipes from the
per-type sets; brewing recipes as `potionMixes`; container recipes as
`containerMixes`; and `setClearRecipes(true)` tells the client to reset first. The
result is cached in the static `PACKET` field and returned by `getCraftingPacket()`.

Each recipe knows how to serialize itself, e.g. `ShapedRecipe.toNetwork()`
(`recipe/ShapedRecipe.java:306`) emits a Cloudburst `ShapedRecipe` with width/height,
descriptor list, results, UUID, `"crafting_table"` tag, priority, net id, mirror flag,
and unlocking requirement. Stonecutter and smelting recipes serialize as *shapeless*
network recipes (`recipe/StonecutterRecipe.java:55`, `recipe/SmeltingRecipe.java:29`).

Delivery to players:

- **Recipes** — `Player.doFirstSpawn()` sends the cached packet directly:
  `sendPacketImmediately(Registries.RECIPE.getCraftingPacket())`
  (`Player.java:703`).
- **Creative contents** — `Player.syncCreativeContent()` builds a
  `CreativeContentPacket`, filling `getGroups()` from
  `Registries.CREATIVE.getCreativeGroups()` and `getContents()` from
  `getCreativeItemData()`, then sends it (`Player.java:6110`).

The packet is cached once at boot (or restored from `RegistryCache`); after
registering recipes at runtime you must call `Registries.RECIPE.rebuildPacket()` and
re-send it for clients to see the change.

## Registering a custom recipe from a plugin

```java
// A shapeless recipe: 1 diamond -> 9 diamond nuggets (example item)
Item result = Item.get("minecraft:gold_nugget", 0, 9);
ShapelessRecipe recipe = new ShapelessRecipe(
        result,
        /* netId */ 900001,
        List.of(Item.get("minecraft:diamond"))
);
Registries.RECIPE.register(recipe);

// A shaped recipe
ShapedRecipe shaped = new ShapedRecipe(
        Item.get("minecraft:stick", 0, 4),   // primary result
        900002,                               // netId
        new String[]{ "X", "X" },             // shape: two rows, one column
        Map.of('X', Item.get("minecraft:oak_planks")),
        List.of()                             // extra results
);
Registries.RECIPE.register(shaped);

// After registering, refresh the cached packet and re-send to online players
Registries.RECIPE.rebuildPacket();
Server.getInstance().getOnlinePlayers().values()
        .forEach(p -> p.sendPacketImmediately(Registries.RECIPE.getCraftingPacket()));
```

Notes:

- `register(Recipe)` (`registry/RecipeRegistry.java:462`) wraps the checked overload;
  duplicate recipe ids throw. Passing `null` as the recipe id makes the registry
  synthesize a deterministic id via `computeRecipeId`.
- Pick a `netId` that does not collide with vanilla ids; PNX's own additions use the
  10000+ range and furnace recipes auto-increment from
  `FURNACE_RECIPE_NET_ID_COUNTER` (`registry/RecipeRegistry.java:66`).
- Furnace fuels are separate: `Registries.FUEL.register(item, ticks)`.
- Do the registration during plugin `onEnable`, before or after boot, then rebuild the
  packet as shown.

## Related

- [03-registries.md](03-registries.md) — the `Registries` system and registration order.
- [05-items.md](05-items.md) — `Item`, item components, and custom items.
- [08-block-entities.md](08-block-entities.md) — furnaces, smokers, and brewing stands.
- [09-network-and-protocol.md](09-network-and-protocol.md) — Bedrock packets and sending.
- [12-inventory.md](12-inventory.md) — inventories and crafting grids.

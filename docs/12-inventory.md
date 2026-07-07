# Inventory

An **inventory** is a slotted item container: the player's own 40-slot inventory, a chest, a furnace's fuel/input/output, a crafting grid, an anvil, the cursor slot, and so on. Everything in this system funnels through the `Inventory` interface (`src/main/java/cn/nukkit/inventory/Inventory.java`), and almost every concrete container extends `BaseInventory` (`src/main/java/cn/nukkit/inventory/BaseInventory.java`).

On modern Bedrock, the client never mutates server state directly. It sends an **`ItemStackRequest`** describing what it wants to do (take, place, swap, craft, drop…), the server validates each action against real inventory state, applies it, and replies with an **`ItemStackResponse`** confirming or rejecting it. That request/response pipeline (`inventory/request/`) is the heart of this document.

## The `Inventory` interface

`Inventory` defines the full container contract (`Inventory.java:24`). Key members:

| Method | Purpose |
| --- | --- |
| `getSize()` | Slot count (fixed at construction). |
| `getItem(int)` / `getUnclonedItem(int)` | Read a slot. `getItem` returns a **clone**; `getUnclonedItem` returns the live object for hot paths — do not mutate it (`Inventory.java:48`, `:60`). |
| `setItem(int, Item, boolean send)` | Write a slot; `send` controls whether a sync packet goes to viewers (`Inventory.java:80`). |
| `addItem` / `removeItem(Item…)` | Stack-aware bulk add/remove; returns the leftover that didn't fit/wasn't found. |
| `getContents()` / `setContents(Map)` | Whole-inventory snapshot as `slot → Item`. |
| `getViewers()` | The `Set<Player>` currently looking at this inventory. |
| `getHolder()` | The `InventoryHolder` that owns it (block entity, entity, player…). |
| `onOpen/open/onClose/close(Player)` | Open/close lifecycle (see below). |
| `sendContents` / `sendSlot` | Push `InventoryContentPacket` / `InventorySlotPacket` to clients. |
| `addListener` / `removeListener` | Server-side change hooks. |
| `networkSlotMap()` / `slotTypeMap()` | Native-slot ↔ network-slot mapping and per-slot `ContainerEnumName` (`Inventory.java:282`, `:290`). |

`Item.AIR` represents an empty slot; `MAX_STACK` is 64 (`Inventory.java:25`).

## `BaseInventory`

`BaseInventory` is the abstract backing implementation (`BaseInventory.java:34`). It stores items in a `HashMap<Integer, Item> slots` guarded by `synchronized (this.slots)`, plus the `viewers` set, `holder`, `size`, `maxStackSize`, listener list, and the two slot-mapping structures.

Notable behaviour:

- **`setItem`** clones the incoming item, and when the holder is an `Entity` it fires an `EntityInventoryChangeEvent` (cancellable — cancellation re-sends the slot and aborts) before storing; a `BlockEntity` holder is marked dirty (`BaseInventory.java:138-186`).
- **`clear`** mirrors that path for removals (`BaseInventory.java:394`).
- **`onSlotChange`** is the single funnel after any write: it resolves `AliasItem`/`INBT` items, optionally sends the slot to viewers, marks a block-entity holder dirty, refreshes lodestone-compass tracking, and notifies every registered `InventoryListener` (`BaseInventory.java:496`).
- **`sendSlot`** translates the native index to a network slot via `toNetworkSlot`, wraps it in a `FullContainerName` with the player's window id, and only sends to players for whom `getWindowId(this) != -1` (`BaseInventory.java:624`).

## Concrete inventory types

Most containers extend `BaseInventory` directly or via `ContainerInventory` (which adds the `ContainerOpenPacket` open flow and vibration events — `ContainerInventory.java:15`). Marker interfaces refine behaviour: `SoleInventory` (one private view per player, suppresses source-sync — `SoleInventory.java`), `CraftTypeInventory`, `InputInventory` (exposes a crafting `Input`), `BlockEntityInventoryNameable` (custom name from the block entity).

| Inventory | Base | Slots / role |
| --- | --- | --- |
| `HumanInventory` | `BaseInventory` | Player: 0-8 hotbar, 9-35 main, 36-39 armor (`HumanInventory.java:44`, `:51`). |
| `HumanOffHandInventory` | `BaseInventory` | Single off-hand slot. |
| `HumanEnderChestInventory` | `BaseInventory` | Per-player ender chest. |
| `PlayerCursorInventory` | `BaseInventory` | The item "on the cursor" during UI drags. |
| `CreativeOutputInventory` | `implements Inventory` | 1-slot crafting/creative result buffer (`CREATED_OUTPUT_CONTAINER`). |
| `ChestInventory` / `DoubleChestInventory` | `ContainerInventory` | 27 / 54 slots. |
| `BarrelInventory`, `ShulkerBoxInventory`, `HopperInventory`, `DispenserInventory`, `DropperInventory` | `ContainerInventory` / `EjectableInventory` | Generic storage / droppers. |
| `SmeltingInventory` → `FurnaceTypeInventory`, `BlastFurnaceInventory`, `SmokerInventory` | `ContainerInventory` | Fuel/input/result; result slot drops XP on take (`TransferItemActionProcessor.java:155`). |
| `BrewingInventory`, `BeaconInventory`, `CampfireInventory` | `ContainerInventory` / `BaseInventory` | Station-specific. |
| `CraftingGridInventory`, `CraftingTableInventory`, `CrafterInventory` | `BaseInventory` / `ContainerInventory` | Crafting inputs (`InputInventory`). |
| `AnvilInventory`, `EnchantInventory`, `GrindstoneInventory`, `SmithingInventory`, `LoomInventory`, `StonecutterInventory`, `CartographyTableInventory` | mixed | Utility-block UIs; most are `SoleInventory` + `CraftTypeInventory`. |
| `TradeInventory` | `BaseInventory` | Villager trade UI. |
| `EntityArmorInventory`, `EntityEquipmentInventory`, `HorseInventory`, `MinecartChestInventory`, `ChestBoatInventory` | mixed | Entity-owned containers. |
| `BundleInventory` | `BaseInventory` | Item-backed bundle (dynamic container). |
| `FakeInventory` | `BaseInventory` | Plugin-driven virtual UI (`inventory/fake/`). |

`ContainerInventory.calculateRedstone(inv)` computes the comparator signal from fill level (`ContainerInventory.java:63`).

## Holders

`InventoryHolder` is the owner contract: `getInventory()` plus a position/level (`InventoryHolder.java:6`). Two helper interfaces wire it up:

- **`BlockInventoryHolder`** — block entities (chest, furnace…) implement this; `getInventory()` delegates to a `blockInventorySupplier()` (`BlockInventoryHolder.java:7`).
- **`EntityInventoryHolder`** / `EntityEquipmentInventory` — entities (horses, minecarts, mobs) expose containers this way; `BaseInventory.setItem`/`clear` special-case an `Entity` holder to fire `EntityInventoryChangeEvent`.

The player's own inventories (`HumanInventory`, off-hand, ender chest, cursor, crafting grid, creative output) are held by the `Player` object itself and registered as **windows** at spawn.

## Windows and window ids

A player addresses each open inventory by a byte **window id**. `Player` keeps a `BiMap<Inventory, Byte> windows` plus a `permanentWindows` set (`Player.java:353`, `:356`). At spawn, five permanent windows are registered with fixed `ContainerId`s (`Player.java:1620-1640`):

| Window | `ContainerId` |
| --- | --- |
| Main inventory | `INVENTORY` |
| Creative/crafting output | `CRAFTING_ADD_INGREDIENT` |
| Off-hand | `OFFHAND` |
| Crafting grid | `NONE` |
| Cursor | `UI` |

Temporary windows (chests, furnaces, station UIs) get an incrementing id in 1-100 via `addWindow` (`Player.java:4827`). `addWindow` refuses if a non-permanent window is already open (`getTopWindow().isPresent()`), calls `inventory.open(this)`, and on failure rolls back. `getTopWindow()` returns the first non-permanent window — i.e. "the container the player currently has open" (`Player.java:4886`). `getWindowId(inv)` / `getWindowById(id)` convert both ways (`Player.java:4803`, `:4817`); `removeWindow` closes and unregisters non-permanent windows only (`Player.java:4900`).

## Open / close and viewers

`BaseInventory.open` fires a cancellable `InventoryOpenEvent`, then `onOpen` adds the player to `viewers` (`BaseInventory.java:467`, `:486`). `ContainerInventory.onOpen` additionally requires the `OPEN_CONTAINERS` adventure permission, sends a `ContainerOpenPacket` with the window id and holder position, and pushes contents (`ContainerInventory.java:26`). `close` fires `InventoryCloseEvent` and `onClose` removes the viewer (`BaseInventory.java:479`, `:491`). Slot/content sync always targets `getViewers()`, so every open viewer stays in step.

## The ItemStackRequest transaction system

There is **no legacy `InventoryTransaction` package** in this codebase — PowerNukkitX 3.0 uses the Bedrock item-stack-request protocol exclusively. The flow:

```
ItemStackRequestPacket ─▶ ItemStackRequestHandler
   └─ per request: ItemStackRequestContext
        └─ per action: PROCESSORS.get(type).handle(action, player, context)
             └─ ActionResponse (ok + container slot infos, or error)
   └─ aggregate ─▶ ItemStackResponsePacket
```

### Handler and dispatch

`ItemStackRequestHandler` (`src/main/java/cn/nukkit/network/process/handler/ItemStackRequestHandler.java`) owns a static `EnumMap<ItemStackRequestActionType, ItemStackRequestActionProcessor>` populated once (`ItemStackRequestHandler.java:47-64`). It rejects requests from unspawned/dead players and caps a packet at 128 requests (`:71`, `:76`).

For each request it builds one `ItemStackRequestContext` (holds the raw request, the current action index, and a scratch key/value map — `ItemStackRequestContext.java:12`) and iterates the action array **in order**. For each action (`ItemStackRequestHandler.java:94-142`):

1. Set `currentActionIndex` (later actions can look back/forward, e.g. crafting counts its trailing `Consume` actions).
2. Resolve the affected inventories and fire `ItemStackRequestActionEvent`; a nested `TransferItemEventCaller` also raises `PlayerTransferItemEvent` for transfer/swap/drop actions (`:107`, `:228`). A `FakeInventory` top window gets first crack via `fakeInventory.handle(event)`.
3. Pick the response: the event's own response if set, `context.error()` if cancelled, else `processor.handle(...)`.
4. On error, emit an `ItemStackNetResult.ERROR` response and **break** — the remaining actions in that request are abandoned.
5. Merge each returned `ItemStackResponseContainerInfo` into a per-container map.

After the loop it resyncs affected inventories to *other* viewers (`InventoryObserverSync.syncOtherViewers`), dedups slot infos, and sends one `ItemStackResponsePacket` (`:144-162`).

### Processors

Each `ItemStackRequestActionProcessor<T>` declares its `getType()` and a `handle(action, player, context)` returning an `ActionResponse` (or `null` when success is finalized by a later action) (`ItemStackRequestActionProcessor.java:9`). Registered processors:

| Action type | Processor | Role |
| --- | --- | --- |
| `TAKE`, `PLACE` | `Take`/`PlaceActionProcessor` → `TransferItemActionProcessor` | Move N items between two containers. |
| `SWAP` | `SwapActionProcessor` | Exchange two slots. |
| `DROP` | `DropActionProcessor` | Drop from a slot into the world. |
| `DESTROY`, `CONSUME` | `Destroy`/`ConsumeActionProcessor` | Remove items (creative delete / recipe ingredient consumption). |
| `CREATE` | `CreateActionProcessor` | Emit a multi-output recipe result into `CREATED_OUTPUT`. |
| `CRAFT_RECIPE` | `CraftRecipeActionProcessor` | Validate + resolve a crafting/enchant/trade/smithing recipe. |
| `CRAFT_RECIPE_AUTO` | `CraftRecipeAutoProcessor` | Shift-click / recipe-book auto-craft. |
| `CRAFT_CREATIVE` | `CraftCreativeActionProcessor` | Creative "pick" — sets a context flag so the following transfer bypasses source checks. |
| `CRAFT_RECIPE_OPTIONAL` | `CraftRecipeOptionalProcessor` | Anvil rename / optional recipes. |
| `CRAFT_REPAIR_AND_DISENCHANT` | `CraftGrindstoneActionProcessor` | Grindstone. |
| `CRAFT_LOOM` | `CraftLoomActionProcessor` | Loom patterns. |
| `BEACON_PAYMENT` | `BeaconPaymentActionProcessor` | Beacon effect selection. |
| `MINE_BLOCK` | `MineBlockActionProcessor` | Durability/slot bookkeeping when mining. |

### Container resolution and net-stack-ids

Processors never touch raw window ids — they map the packet's `FullContainerName` (a `ContainerEnumName` plus optional dynamic id) to a real `Inventory` through `NetworkMapping.getInventory(player, slotType, dynamicId)` (`NetworkMapping.java:21`). That switch handles the player's inventory/armor/offhand/cursor, the current top window for the many station container types, the crafting input (fake/table/grid), horse equipment, the creative output, and `DYNAMIC_CONTAINER` bundles (resolved by bundle id). The packet's network slot is then converted with `inventory.fromNetworkSlot(slot)`.

**Stack network ids (net-stack-ids)** are the anti-desync mechanism. Every non-air item carries a `netId`; the client echoes the id it *thinks* occupies a slot. `validateStackNetworkId(expected, clientSNID)` returns true (mismatch → reject) only when `clientSNID > 0 && expected != clientSNID` — a negative/zero client id means "trust the server" (`ItemStackRequestActionProcessor.java:15`). `TransferItemActionProcessor` checks this for both source and destination before moving anything (`TransferItemActionProcessor.java:47`, `:89`). New/moved stacks get a fresh id via `autoAssignStackNetworkId()`.

### Transfer flow in detail

`TransferItemActionProcessor.handle` is representative (`TransferItemActionProcessor.java:24`):

1. Resolve source/destination inventories and slots from the two `FullContainerName`s.
2. Reject moving air, a stack-id mismatch, or more than the source holds (`:42-56`).
3. If a preceding `CraftCreative` set the context flag and the source is the creative output, clone with a new net id, write the destination directly, and return a destination-only response (`:58-82`).
4. Otherwise reject if the destination slot holds a *different* item or would overflow `getMaxStackSize()` (`:84-96`).
5. Apply the move: full-stack transfer clears the source; partial transfer decrements it (`:105-152`). Failed writes roll back and return `context.error()`.
6. Build `ItemStackResponseSlotInfo`s (net slot, count, new net id, custom name, damage) for the changed containers and return `context.success(...)`. `SoleInventory` destinations and non-equipment sources suppress client re-send to avoid drag glitches (`:100-103`).

### Craft / enchant / trade flow

`CraftRecipeActionProcessor.handle` (`CraftRecipeActionProcessor.java:74`) branches on the `recipeNetworkId` range:

- **Enchant** (`>= ENCH_RECIPEID`): look up the option, clone the input, apply enchantments, fire cancellable `EnchantItemEvent`, deduct XP, and write the result into the creative output (`:76-108`).
- **Trade** (`>= TRADE_RECIPEID`): validate villager buy items via `checkTrade`, honor reputation discounts, produce the sell item, and award trade XP (`:109-165`).
- **Normal recipe**: fetch it from `Registries.RECIPE.getRecipeByNetworkId`, fire cancellable `CraftItemEvent`, `recipe.match(input)`, verify ingredient counts and that the number of trailing `Consume` actions equals `input.canConsumerItemCount()`, then place the single output into `CreativeOutputInventory` (multi-output outputs come from `CreateActionProcessor` — `:167-236`). Smithing falls through to `handleSmithingTrim` / `handleSmithingUpgrade`.

The client then sends `Consume` actions for each ingredient (validated in `ConsumeActionProcessor` — `ConsumeActionProcessor.java:27`) and a `Take` to pull the result out of `CREATED_OUTPUT`. This split — validate in `CraftRecipe`, deduct in `Consume`, deliver via `Take` — is why a single visible "craft" is several actions in one request. See [13-recipes.md](13-recipes.md) for recipe definitions and network ids.

## Creative inventory

The **creative item catalog** (`Registries.CREATIVE`) is a separate registry, not an `Inventory` — it feeds the creative menu the client renders. When a player picks a creative item, the client sends `CRAFT_CREATIVE` + a `TAKE`/`PLACE`; `CraftCreativeActionProcessor` marks the context and `TransferItemActionProcessor` copies the item straight into the target slot with a fresh net id (no source deduction). The per-player 1-slot buffer for this is `CreativeOutputInventory` (`CREATED_OUTPUT_CONTAINER`). Catalog contents and recipe wiring are covered in [13-recipes.md](13-recipes.md) and [03-registries.md](03-registries.md).

## Working with inventories from plugins

- Get a block's container: `((BlockEntityChest) blockEntity).getInventory()` (via `BlockInventoryHolder`); the player's: `player.getInventory()`, `player.getOffhandInventory()`, `player.getEnderChestInventory()`, `player.getCursorInventory()`.
- Open a custom container UI: `player.addWindow(inventory)` (returns the window id, or `-1` if one is already open).
- Bulk item ops: `addItem` / `removeItem` / `contains` / `all` / `firstEmpty` handle stacking for you (`BaseInventory.java:295`, `:357`).
- React to changes: register an `InventoryListener` (`onInventoryChanged(inv, oldItem, slot)`), or listen for `InventoryOpenEvent` / `InventoryCloseEvent` / `EntityInventoryChangeEvent` / `CraftItemEvent` / `ItemStackRequestActionEvent` / `PlayerTransferItemEvent`.
- For fully virtual UIs, use `inventory/fake/FakeInventory` and its builder.

## Related

- [05-items.md](05-items.md) — the `Item` model, net ids, NBT.
- [08-block-entities.md](08-block-entities.md) — how chests/furnaces store and expose inventories.
- [09-network-and-protocol.md](09-network-and-protocol.md) — packet handling and the `PacketHandler` registry.
- [10-player-lifecycle.md](10-player-lifecycle.md) — where player windows are registered at spawn.
- [13-recipes.md](13-recipes.md) — recipes, recipe network ids, and the creative catalog.
- [16-events.md](16-events.md) — inventory-related events.

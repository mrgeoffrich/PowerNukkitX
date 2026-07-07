# 16 — Events

The event system is the primary plugin extension point. Almost everything the server does — a block breaking, a player joining, an entity taking damage, a chunk loading — is announced by constructing an `Event` subclass and dispatching it to registered listeners. Plugins react by writing `@EventHandler` methods in a `Listener` class and registering them; many events are also **cancellable**, so a handler can veto the action.

All event infrastructure lives in `src/main/java/cn/nukkit/event/`, with the registration/dispatch machinery split across `src/main/java/cn/nukkit/plugin/`. This chapter covers the base classes, priority and cancellation semantics, registration and dispatch, the category packages, and how to write your own events.

## Core types

| Type | File | Role |
|------|------|------|
| `Event` | `event/Event.java:24` | Abstract base for every event. Holds `eventName` and the private `isCancelled` flag. |
| `Cancellable` | `event/Cancellable.java:6` | Marker interface. Only events implementing it may be cancelled. |
| `EventPriority` | `event/EventPriority.java:6` | Enum: `LOWEST, LOW, NORMAL, HIGH, HIGHEST, MONITOR`. |
| `HandlerList` | `event/HandlerList.java:16` | Per-event registry of listeners, bucketed by priority. |
| `Listener` | `event/Listener.java:45` | Empty marker interface; any class holding handlers implements it. |
| `EventHandler` | `event/EventHandler.java:28` | Method annotation marking a handler; carries `priority` and `ignoreCancelled`. |
| `RegisteredListener` | `plugin/RegisteredListener.java:12` | A single bound (listener, method, priority, plugin, ignoreCancelled) tuple. |
| `EventExecutor` | `plugin/EventExecutor.java:10` | Strategy that invokes one handler method on a listener instance. |

### Event

`Event` is abstract (`event/Event.java:24`). Cancellation state lives on the base class, but the guard methods throw unless the concrete event also implements `Cancellable`:

```java
public boolean isCancelled() {
    if (!(this instanceof Cancellable)) throw new EventException("Event is not Cancellable");
    return isCancelled;
}
```

`getEventName()` returns the overridable `eventName` field, defaulting to the class name (`Event.java:29`). Concrete events typically expose their own accessors (`getPlayer()`, `getBlock()`, `getDamage()`) and, for cancellable ones, meaningful setters that a handler mutates before the caller reads the result back.

### Cancellable

`Cancellable` (`event/Cancellable.java:6`) declares `isCancelled()`, `setCancelled()`, and `setCancelled(boolean)`. The implementations are inherited from `Event` — a cancellable event class only needs to add `implements Cancellable` (see `BlockBreakEvent` at `event/block/BlockBreakEvent.java:13`). After dispatch, the code that fired the event checks `event.isCancelled()` and aborts the action if `true`. Cancellation does **not** stop dispatch: later handlers still run (unless they opt out via `ignoreCancelled`), which is what lets a `HIGHEST` handler un-cancel what a `LOW` handler cancelled.

### EventPriority

Six levels (`event/EventPriority.java`). Handlers run **from `LOWEST` to `MONITOR`**, so higher-priority handlers execute later and get the final say over the outcome:

| Priority | Slot | Intended use |
|----------|------|--------------|
| `LOWEST` | 0 | Runs first; least authoritative — lets others override. |
| `LOW` | 1 | Low importance. |
| `NORMAL` | 2 | Default when `priority` is omitted. |
| `HIGH` | 3 | High importance. |
| `HIGHEST` | 4 | Critical; should have the final decision. |
| `MONITOR` | 5 | Runs last, **read-only**. Observe the final outcome; do not mutate or cancel. |

The `MONITOR` contract is a convention, not enforced by code — but violating it (mutating at `MONITOR`) breaks the mental model every other plugin relies on.

## The `@EventHandler` annotation

A handler is a public/private method annotated `@EventHandler` taking exactly one parameter that is an `Event` subclass (`event/EventHandler.java:28`):

```java
public class ExampleListener implements Listener {
    @EventHandler(priority = EventPriority.NORMAL, ignoreCancelled = true)
    public void onBreak(BlockBreakEvent event) {
        if (event.getBlock().getId().equals(BlockID.STONE)) {
            event.setCancelled(true);
        }
    }
}
```

- **`priority`** — defaults to `EventPriority.NORMAL` (`EventHandler.java:50`). Determines dispatch order.
- **`ignoreCancelled`** — defaults to `false` (`EventHandler.java:63`). When `true`, and the event is already cancelled by an earlier handler, this handler is **skipped**. The skip check happens per-handler at dispatch time in `RegisteredListener.callEvent` (`plugin/RegisteredListener.java:46`):

```java
if (event instanceof Cancellable) {
    if (event.isCancelled() && isIgnoringCancelled()) return;
}
```

`ignoreCancelled = true` on a non-cancellable event is harmless (the `instanceof` guard makes it a no-op).

## Registration

There are three ways a listener gets registered.

**1. `PluginManager.registerEvents(Listener, Plugin)`** — the common path (`plugin/PluginManager.java:612`). It reflects over every method of the listener class, finds those annotated `@EventHandler`, validates the single-`Event`-parameter signature (`PluginManager.java:637`), builds an `EventExecutor`, and calls `registerEvent(...)`. Typically called from a plugin's `onEnable`:

```java
getServer().getPluginManager().registerEvents(new ExampleListener(), this);
```

Registration is rejected if the plugin is not enabled (`PluginManager.java:613`). Bridge/synthetic methods are skipped, and extending a `@Deprecated` event logs a warning under `deprecatedVerbose`.

**2. `PluginManager.registerEvent(eventClass, listener, priority, executor, plugin, ignoreCancelled)`** — the low-level form (`PluginManager.java:667`) if you want to supply the executor yourself. It resolves the event's `HandlerList` and calls `HandlerList.register(new RegisteredListener(...))`.

**3. `@EventListener` class annotation** — `plugin/annotation/EventListener.java`. Marking a `Listener` class with `@EventListener` makes the compile-time `PluginAnnotationProcessor` generate the `registerEvents` call automatically when the owning plugin enables, so you never write the boilerplate. The class must implement `Listener`, be concrete, and have a no-arg constructor. See [15-plugins.md](15-plugins.md).

### How the executor is built

`registerEvents` compiles a fast executor via `MethodEventExecutor.compile(...)` (`PluginManager.java:654`), which generates ASM bytecode to invoke the handler directly instead of reflectively. If compilation fails it falls back to a reflective `MethodEventExecutor` (`plugin/MethodEventExecutor.java`). `RegisteredListener.callEvent` has a further escape hatch: if the compiled bytecode throws `IllegalAccessError`/`NoSuchMethodError`, it rebuilds a reflective executor and retries (`RegisteredListener.java:53`).

## Dispatch

An event is fired by constructing it and passing it to `PluginManager.callEvent(Event)` (`plugin/PluginManager.java:593`). Throughout the server this is reached via `Server.getInstance().getPluginManager().callEvent(event)` (e.g. `Server.java:1653`):

```java
public void callEvent(Event event) {
    for (RegisteredListener registration : getEventListeners(event.getClass()).getRegisteredListeners()) {
        if (!registration.getPlugin().isEnabled()) continue;
        try {
            registration.callEvent(event);
        } catch (Exception e) {
            log.error(... "eventError" ...);   // a broken handler never crashes the caller
        }
    }
}
```

`getEventListeners(type)` locates the event's `HandlerList` by reflectively invoking the **static `getHandlers()`** method on the event class (`PluginManager.java:680`). If the event class itself has no `getHandlers()`, `getRegistrationClass` walks up the superclass chain until it finds one (`PluginManager.java:694`) — this is why sub-events without their own `HandlerList` (e.g. subclasses of `EntityDamageEvent`) still dispatch through the parent's list.

### Priority ordering & baking

`HandlerList` keeps handlers in an `EnumMap<EventPriority, ArrayList<RegisteredListener>>` — one bucket per priority (`HandlerList.java:20`). `getRegisteredListeners()` returns a **baked** flat array, built by concatenating buckets in `EnumPriority` declaration order (`LOWEST` → `MONITOR`) in `bake()` (`HandlerList.java:116`). The baked array is cached in a `volatile` field and invalidated (`handlers = null`) whenever a listener is (un)registered, so dispatch is a lock-free array walk in the common case. `HandlerList.bakeAll()` pre-bakes every list at startup.

After dispatch, the firing code inspects the (possibly mutated) event — reading `event.isCancelled()`, `event.getDamage()`, `event.getJoinMessage()`, etc. — and acts accordingly.

## Event categories

Events are grouped into packages under `event/` by subject. Each package has an abstract base (e.g. `BlockEvent` at `event/block/BlockEvent.java:9` exposing `getBlock()`; `PlayerEvent`, `EntityEvent`) that concrete events extend.

| Package | Count* | Base | Representative events |
|---------|-------|------|-----------------------|
| `event/player/` | ~60 | `PlayerEvent` | `PlayerJoinEvent`, `PlayerQuitEvent`, `PlayerLoginEvent`, `PlayerInteractEvent`, `PlayerMoveEvent`, `PlayerChatEvent`, `PlayerBedEnterEvent` |
| `event/block/` | ~40 | `BlockEvent` | `BlockBreakEvent`, `BlockPlaceEvent`, `BlockBurnEvent`, `BlockChangeEvent`, `BellRingEvent`, `BlockRedstoneEvent` |
| `event/entity/` | ~39 | `EntityEvent` | `EntityDamageEvent`, `EntityDamageByEntityEvent`, `EntityDeathEvent`, `CreatureSpawnEvent`, `EntityExplodeEvent`, `EntityCombustEvent` |
| `event/inventory/` | ~19 | `InventoryEvent` | `InventoryOpenEvent`, `InventoryCloseEvent`, `CraftItemEvent`, `EnchantItemEvent`, `FurnaceSmeltEvent`, `BrewEvent` |
| `event/level/` | ~16 | `LevelEvent` / `ChunkEvent` | `LevelLoadEvent`, `LevelInitEvent`, `ChunkLoadEvent`, `ChunkUnloadEvent`, `ChunkPopulateEvent` |
| `event/server/` | ~12 | `ServerEvent` | `ServerStartedEvent`, `ServerStopEvent`, `PacketReceiveEvent`, `PacketSendEvent`, `QueryRegenerateEvent`, `RemoteServerCommandEvent` |
| `event/vehicle/` | ~10 | `VehicleEvent` | `VehicleCreateEvent`, `VehicleDamageEvent`, `EntityEnterVehicleEvent`, `EntityExitVehicleEvent` |
| `event/plugin/` | 4 | `PluginEvent` | `PluginEnableEvent`, `PluginDisableEvent`, `PluginReloadEvent` |
| `event/scoreboard/` | 3 | `ScoreboardEvent` | `ScoreboardLineChangeEvent`, `ScoreboardObjectiveChangeEvent` |
| `event/potion/` | 3 | `PotionEvent` | `PotionApplyEvent`, `PotionCollideEvent` |
| `event/network/` | 2 | `NetworkEvent` | `NetworkRegisterEvent` |
| `event/item/` | 2 | `ItemEvent` | `ItemWearEvent` |
| `event/command/` | 1 | — | `CommandBlockExecuteEvent` |
| `event/redstone/` | 1 | — | `RedstoneUpdateEvent` |
| `event/weather/` | 1 | — | `LightningStrikeEvent` |

\* Approximate class counts as of this writing; treat the package contents as authoritative.

Note that some events physically live in a package that differs from their conceptual family (e.g. `EntityFreezeEvent` sits under `event/player/`). Search by class name rather than assuming the folder.

### Example: reading mutable state back

`EntityDamageEvent` (`event/entity/EntityDamageEvent.java:16`) is cancellable and carries per-modifier damage. Handlers call `setDamage(float)` / `setDamage(float, DamageModifier)` (`EntityDamageEvent.java:85`); after dispatch the entity code reads `getFinalDamage()` (`EntityDamageEvent.java:97`) — the sum of all modifiers — to apply the result. `PlayerJoinEvent` (`event/player/PlayerJoinEvent.java`) is not cancellable but lets a handler rewrite the broadcast message via `setJoinMessage(...)`.

## Writing a custom event

Every event class **must declare a static `HandlerList` and a static `getHandlers()`** returning it — dispatch reflection depends on it (`PluginManager.java:682`). The canonical shape (mirroring `BlockBreakEvent`):

```java
public class ShopPurchaseEvent extends Event implements Cancellable {
    private static final HandlerList handlers = new HandlerList();
    public static HandlerList getHandlers() { return handlers; }   // REQUIRED, static

    private final Player player;
    private int price;

    public ShopPurchaseEvent(Player player, int price) {
        this.player = player;
        this.price = price;
    }
    public Player getPlayer() { return player; }
    public int getPrice() { return price; }
    public void setPrice(int price) { this.price = price; }   // handlers may adjust
}
```

Fire it and honor cancellation:

```java
ShopPurchaseEvent event = new ShopPurchaseEvent(player, 100);
Server.getInstance().getPluginManager().callEvent(event);
if (event.isCancelled()) return;
charge(player, event.getPrice());   // read back the possibly-modified price
```

Drop `implements Cancellable` for a purely informational event. If you have a family of related events, give the abstract parent the `HandlerList` and let subclasses inherit it (the superclass walk in `getRegistrationClass` handles this).

## Async events

PowerNukkitX has **no separate `AsyncEvent` base class or asynchronous dispatch path** — `callEvent` is fully synchronous and runs on whatever thread fires it. In practice that is the main server thread, and the vast majority of events (block, player interaction, entity, inventory) are only ever fired from the tick loop. Handlers therefore run inside the tick and must not block.

The only common exception is that a handful of network/login events can be reached from network worker threads. If you need to touch world state (blocks, entities, inventories) from such a handler, hop back onto the main thread with the scheduler (`Server.getScheduler().scheduleTask(...)`); see [17-scheduler.md](17-scheduler.md). The `HandlerList` registration methods are `synchronized` (`HandlerList.java:71`) so (un)registering listeners is thread-safe, but the handler bodies themselves are not automatically synchronized against the tick.

## Gotchas

- **Static `getHandlers()` is mandatory.** Missing it, or making it non-static, throws at first dispatch — `getEventListeners` explicitly reports "getHandlers method … was not static!" (`PluginManager.java:686`) or "Static getHandlers method required!" (`PluginManager.java:704`).
- **One shared `HandlerList` per event class.** It must be a `static final` field; a per-instance list would silently register nobody. All instances of an event share the one list.
- **Cancellation doesn't halt dispatch.** Every remaining handler still runs unless it declares `ignoreCancelled = true`. A later, higher-priority handler can un-cancel by calling `setCancelled(false)`.
- **`isCancelled()`/`setCancelled()` throw on non-`Cancellable` events** (`Event.java:34`). Only call them on events that implement `Cancellable`.
- **Don't mutate at `MONITOR`.** That priority is for observation only; other plugins assume nobody changes the outcome after `HIGHEST`.
- **Handler order across plugins is priority-only.** Within the same priority, order is registration order and effectively unspecified — never rely on another plugin's handler having run first at equal priority.
- **Handlers run on (usually) the main thread.** Blocking I/O, sleeps, or heavy work in a handler stalls the entire server tick. Offload to the scheduler's async pool.
- **A throwing handler is isolated.** `callEvent` catches and logs exceptions per handler (`PluginManager.java:603`), so one bad handler won't abort the event or crash the caller — but it also won't cancel the action, which can leave inconsistent state if your handler failed midway.
- **Handlers of disabled plugins are skipped** at dispatch (`PluginManager.java:597`), and `HandlerList.unregisterAll(plugin)` clears them on disable — but registering while disabled throws (`PluginManager.java:613`).

## Related

- [15-plugins.md](15-plugins.md) — plugin lifecycle, `registerEvents`, and the `@EventListener` / annotation processor
- [10-player-lifecycle.md](10-player-lifecycle.md) — login/join/quit flow and the player events fired along it
- [11-commands.md](11-commands.md) — the command framework (a separate extension point from events)
- [17-scheduler.md](17-scheduler.md) — moving work off the tick thread from within a handler
- [06-entities.md](06-entities.md) — `EntityDamageEvent`, `EntityDeathEvent`, spawn events
- [02-architecture-overview.md](02-architecture-overview.md) — where event dispatch sits in the tick loop

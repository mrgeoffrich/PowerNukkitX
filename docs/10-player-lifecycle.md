# Player Lifecycle

This guide follows a player from the first RakNet datagram through login, resource
packs, spawn, the per-tick update loop, and finally disconnect and cleanup. The
central class is **`Player`** (`Player.java`) — at ~6,200 lines the largest type in the
repo. It extends `EntityHuman` (so a player *is* an entity with an inventory, health,
attributes and NBT) and layers on network session ownership, the login state machine,
permissions, forms, and the food system.

Everything here is grounded in `cn.nukkit.Player`, `cn.nukkit.network.process.*`, and
the events in `cn.nukkit.event.player`. For the transport layer feeding these packets,
see [09-network-and-protocol.md](09-network-and-protocol.md).

## The `Player` type and its relatives

`Player.java:197`:

```java
public class Player extends EntityHuman
        implements CommandSender, ChunkLoader, IPlayer, IScoreboardViewer
```

| Type | Role |
|------|------|
| `Player` | The live, online player. God-object for one connected client. |
| `EntityHuman` (superclass) | Human entity: inventory, skin, attributes, NBT persistence (`saveNBT`/`init`). |
| `IPlayer` (`IPlayer.java:18`) | Interface for *online or offline* players — name, UUID, ban/whitelist, first/last-played, `hasPlayedBefore`. |
| `OfflinePlayer` (`OfflinePlayer.java`) | `IPlayer` backed only by stored NBT, for players not currently connected. |
| `CommandSender` | Lets a player run commands (see [11-commands.md](11-commands.md)). |
| `ChunkLoader` | The player is a chunk loader; drives chunk sending (see [07-levels-and-worlds.md](07-levels-and-worlds.md)). |
| `PlayerHandle` (`PlayerHandle.java:35`) | A `final` accessor object exposing `Player`'s *protected* internals (breaking-block state, windows, movement) to the network/session code without making them public. Created in `doPlayerCreation`. |
| `Player.PlayerInfo` | Immutable record of login identity: `identityClaims`, `ClientChainData`, skin, `xboxAuthed`. Built by `LoginHandler`. |
| `AdventureSettings` (`AdventureSettings.java:30`) | Per-player abilities/permissions bitset (fly, build, op, etc.). |
| `PlayerFood` (`PlayerFood.java:21`) | Food level, saturation, exhaustion, starvation/regeneration. |

## Connection → spawn: the session state machine

A player object does **not** exist for most of the handshake. Until spawn is imminent,
the connection is a `PlayerSessionHolder` (`network/process/PlayerSessionHolder.java`)
driving a `SessionState` enum (`network/process/SessionState.java`). Each inbound
handler asserts the expected state and disconnects with `UNEXPECTED_PACKET` otherwise.

| `SessionState` | Set by | Meaning |
|----------------|--------|---------|
| `INITIAL` | holder ctor | Nothing received yet. |
| `REQUESTED_NETWORK_SETTINGS` | `RequestNetworkSettingsHandler` | Protocol version checked; compression negotiated. |
| `LOGIN` | (after network settings) | Awaiting `LoginPacket`. |
| `ENCRYPTION` | `LoginHandler.enableEncryption` | Awaiting client handshake (only if encryption on). |
| `RESOURCE_PACK` | `LoginHandler` | Resource-pack negotiation. |
| `BEFORE_SPAWN` | `PlayerSessionHolder.sendBeforeSpawn` | StartGame/registries sent; `Player` now exists. |
| `CHUNKS` | `ResourcePackClientResponseHandler` | Awaiting chunk-radius request and chunk streaming. |

Ordered flow (handler → state → packets/events):

1. **`RequestNetworkSettingsPacket`** → `RequestNetworkSettingsHandler`: rejects protocol
   mismatch (`LOGIN_FAILED_CLIENT_OLD`/`SERVER_OLD`), IP-ban check, replies
   `NetworkSettingsPacket` and enables SNAPPY/ZLIB compression. State → `REQUESTED_NETWORK_SETTINGS`.
2. **`LoginPacket`** → `LoginHandler` (`network/process/handler/LoginHandler.java:41`):
   validates the JWT chain, checks Xbox auth, fires **`PlayerPreLoginEvent`**
   (`LoginHandler.java:83` — carries `identityClaims`; cancel disconnects), enforces
   max-players / whitelist / name-ban, validates the client JWT + skin, builds
   `Player.PlayerInfo`. If `enabledNetworkEncryption`, sends `ServerToClientHandshakePacket`
   and goes to `ENCRYPTION`; otherwise sends `PlayStatus.LOGIN_SUCCESS`, goes to
   `RESOURCE_PACK`, and sends `ResourcePacksInfoPacket`.
3. **(encryption)** `ClientToServerHandshakePacket` → `ClientToServerHandshakeHandler`:
   completes key exchange, then enters the resource-pack phase.
4. **`ResourcePackClientResponsePacket`** → `ResourcePackClientResponseHandler`
   (`ResourcePackClientResponseHandler.java:26`): a small state machine on the response —
   `DOWNLOADING` streams `ResourcePackDataInfoPacket`, `DOWNLOADING_FINISHED` sends the
   `ResourcePackStackPacket`, and `RESOURCE_PACK_STACK_FINISHED` calls
   `holder.sendBeforeSpawn(server)` and moves to `CHUNKS`.
5. **`sendBeforeSpawn`** (`PlayerSessionHolder.java:181`) is where the `Player` object is
   born and configured:
   - `doPlayerCreation()` (`:369`) fires **`PlayerCreationEvent`** (lets a plugin swap the
     `Player` subclass), reflectively constructs `Player(session, PlayerInfo)`, builds the
     `PlayerHandle`, then calls `Server.onPlayerLogin(...)` and `playerHandle.processLogin()`.
   - `Server.onPlayerLogin` (`Server.java:1651`) fires **`PlayerLoginEvent`** — the last
     cancel-to-reject-login hook; cancelling closes the player and removes it from the maps.
   - `processLogin()` (`Player.java:1255`) loads the player NBT (see persistence below),
     resolves gamemode/level/spawn, builds `AdventureSettings` and `PlayerFood`, calls
     `super.init(...)`, and logs `nukkit.player.logIn`.
   - Back in `sendBeforeSpawn`, the server streams StartGame (`sendStartGame`), the item
     registry, block/biome/actor definitions, trim data, camera presets, abilities and
     inventory, then `addOnlinePlayer`, `onPlayerCompleteLoginSequence`, and clears the
     pre-spawn `immobile` hack. State → `CHUNKS`.
6. **`RequestChunkRadiusPacket`** → `RequestChunkRadiusHandler`: clamps the requested
   radius to `[2, viewDistance]` and calls `player.setViewDistance` — this kicks off
   chunk streaming via `PlayerChunkManager`.
7. **First spawn**: `checkNetwork()` (`Player.java:3072`) ticks the chunk manager; once
   `chunkLoadCount >= spawnThreshold` it calls **`doFirstSpawn()`** (`Player.java:700`),
   which sets `spawned = true`, sends the crafting recipes, inventory, time, weather,
   food, scoreboard, spawn position, `PlayStatus.PLAYER_SPAWN`, the full player list, and
   teleports the player to a safe spawn.
8. **`SetLocalPlayerAsInitializedPacket`** → `SetLocalPlayerAsInitializedHandler` calls
   `player.onPlayerLocallyInitialized()` (`Player.java:1418`), which fires
   **`PlayerJoinEvent`** (broadcasts the join message), forces a gamemode update, and
   `spawnToAll()`. This is the "player is fully in the world" moment.

### Login/spawn events at a glance

| Event | Fired at | Cancellable | Notes |
|-------|----------|-------------|-------|
| `PlayerPreLoginEvent` | `LoginHandler.java:83` | yes (kick msg) | Earliest hook; only identity claims exist, no `Player` yet. |
| `PlayerCreationEvent` | `PlayerSessionHolder.java:391` | no | Swap the `Player` class before construction. |
| `PlayerLoginEvent` | `Server.java:1652` | yes | Last chance to reject; `Player` exists but not spawned. |
| `PlayerJoinEvent` | `Player.java:1426` | no | Client initialized; owns the join broadcast. |
| `PlayerRespawnEvent` | `Player.java:1494` | no | On respawn after death; resolves spawn point. |
| `PlayerKickEvent` | `Player.java:3190` | yes | Fired inside `kick(...)`. |
| `PlayerQuitEvent` | `Player.java:3672` | no | Fired inside `close(...)`; controls quit message and auto-save. |

There is **no** `PlayerAsyncPreLoginEvent`, `PlayerLocallyInitializedEvent`, or
`PlayerSpawnEvent` in this codebase — the equivalents are `PlayerPreLoginEvent`,
`PlayerJoinEvent` (from `onPlayerLocallyInitialized`), and the `doFirstSpawn` method
respectively. `PlayerDuplicatedLoginEvent` exists as a class but is not currently fired;
the duplicate-login path in `processLogin` (`Player.java:1263-1274`) instead saves the
old player's NBT and closes it with `disconnectionScreen.loggedinOtherLocation`,
inheriting its NBT for the new session.

## Player data persistence

Player NBT is **not** stored as per-player `.dat` files. It lives in a single LevelDB
database opened at `<dataPath>/players/` (`Server.java:572`, ZLIB_RAW), keyed by the
16-byte UUID (`mostSigBits` + `leastSigBits`), value = GZIP-compressed network NBT.

| Operation | Method | Notes |
|-----------|--------|-------|
| Load by UUID | `Server.getOfflinePlayerData(UUID, create)` → `getOfflinePlayerDataInternal` (`Server.java:1984`) | Falls back to Bedrock migration; if `create`, builds a fresh default NBT (spawn pos, empty inventory, `firstPlayed`/`lastPlayed`). |
| Existence check | `Server.hasOfflinePlayerData(name/uuid)` | |
| Save | `Server.saveOfflinePlayerData(uuid, tag, async)` (`Server.java:2066`) | Gated by `playerSettings().savePlayerData()`; async saves run as a scheduler task whose `onCancel` guarantees a flush on shutdown. |

`Player.processLogin` (`Player.java:1270-1291`) resolves the NBT source: an already-online
duplicate → save+inherit; else on-disk-by-name, else create-by-UUID. It reads
`playerGameType`, `Pos`/`Level`, `EXP`/`expLevel`, `Achievements`, `foodLevel`,
`foodSaturationLevel`, `enchSeed`, `TimeSinceRest`, `fogIdentifiers`, and the
`Abilities`/`PlayerPermission`/`CommandPermission` compound. `Player.save(async)`
(`Player.java:3806`) writes them back; `saveNBT()` (`Player.java:3769`) persists spawn
point, cursor item, and `adventureSettings.saveNBT()`.

## Per-tick processing: `onUpdate`

`onUpdate(currentTick)` (`Player.java:2834`) runs each server tick for a logged-in
player (it early-returns while `!loggedIn`). The main branch (`if (this.spawned)`):

| Step | Code | Purpose |
|------|------|---------|
| Drain inbound packets | `drainInboundPackets()` (`:1107`) | Gameplay packets are queued on the netty thread and replayed here, serialized with the tick. |
| Handle deferred close | `pendingClose` → `close(...)` | Disconnects requested off-thread run on the tick thread. |
| Apply movement | `while (!clientMovements.isEmpty()) handleMovement(...)` (`:929`) | Consumes queued client positions (from `PlayerAuthInputPacket`); fires `PlayerMoveEvent`. |
| Nearby entities | `checkNearEntities()` | Item pickup, contact damage, etc. |
| Item-in-use | `itemInHand.whileUsing(this)` | Bows, food, etc. |
| Base tick | `entityBaseTick(tickDiff)` | Inherited air/fire/effect ticking. |
| Air/ground | `inAirTicks`, elytra durability, fall reset | Flight and gliding bookkeeping. |
| Food | `getFoodData().tick(tickDiff)` (`:2940`) | Hunger/regeneration (below). |
| Rest timer | `timeSinceRest++` | Phantom spawning. |

Every 40 ticks it re-syncs food (`:2990`) and every tick sends a network-stack-latency
ping. Chunk streaming is driven separately by `checkNetwork()` /
`PlayerChunkManager.tick()` on the compute thread pool, not inline in `onUpdate`.

### Movement

Client movement arrives via `PlayerAuthInputPacket` (server-authoritative movement,
`ServerAuthMovementMode.SERVER_AUTHORITATIVE_V3`, set in `sendStartGame`). Positions are
queued (`offerMovementTask`, `Player.java:1136`, applies distance/rotation thresholds)
and applied in `handleMovement` during the tick, which validates the move, updates
position, and fires `PlayerMoveEvent`/`PlayerInvalidMoveEvent`.

## Food and exhaustion — `PlayerFood`

`PlayerFood` (`PlayerFood.java:21`) holds `food` (0–20), `saturation`, and `exhaustion`.
It is created in `processLogin` from the `foodLevel`/`foodSaturationLevel` NBT.

| Concept | Behaviour |
|---------|-----------|
| `isEnabled()` (`:321`) | Disabled for creative/spectator/flying players. |
| `exhaust(amount)` (`:233`) | Sprinting, jumping, attacking etc. add exhaustion; every 4.0 exhaustion removes 1 saturation, then 1 food. |
| `setFood(food, sat)` (`:89`) | Fires **`PlayerFoodLevelChangeEvent`** (cancellable, `PlayerFood.java:94`); resends food on cancel; disables sprint below 6. |
| `tick(tickDiff)` (`:280`) | On an 80-tick timer: food ≥ 18 + natural regen → heal 1 (+6 exhaustion); food ≤ 0 → starvation damage bounded by difficulty (won't kill on easy/normal). |
| `sendFood()` (`:168`) | Pushes the food attribute to the client. |

## Permissions, op, and gamemode

- **Op status**: `isOp()`/`setOp()` (`Player.java:1954`) delegate to the server op list by
  name; `setOp` adds/removes from `ops.txt`. Permissions themselves flow through
  `PermissibleBase` (`this.perm`) — see [18-permissions.md](18-permissions.md). On login,
  `processLogin` subscribes ops/users to the broadcast permission channels.
- **Gamemode**: `setGamemode(gamemode, serverSide, newSettings, forceUpdate)`
  (`Player.java:2616`) fires **`PlayerGameModeChangeEvent`** (`:2638`), updates
  `AdventureSettings` (fly/noclip/immutable-world defaults per mode), and sends the
  gamemode packet. Stored as `playerGameType & 0x03` in NBT.

### Abilities — `AdventureSettings`

`AdventureSettings` maps a `Type` enum (`AdventureSettings.java:280`) to booleans, some
of which mirror protocol `AbilitiesIndex` values (fly, build, mine, open-containers,
attack, operator, teleport…). Key methods:

| Method | Purpose |
|--------|---------|
| `init(nbt)` (`:76`) | Reads the saved `Abilities` compound, or derives defaults from gamemode/op. |
| `set/get(Type or AbilitiesIndex, ...)` | Read/write a single flag. |
| `onOpChange(op)` (`:164`) | Grants/revokes the eight `CONTROLLABLE_ABILITIES` and operator command level. |
| `update()` (`:149`) | `sendAbilities` (`UpdateAbilitiesPacket`) + `updateAdventureSettings` (`UpdateAdventureSettingsPacket`) to all players. |
| `saveNBT()` (`:225`) | Persists abilities + player/command permission levels. |

## Inventory, containers, forms, and dialogs

- **Inventories**: a `Player` owns `HumanInventory`, offhand, ender chest, cursor, and
  creative-output inventories, plus a window map (`windows`) tracking open containers by
  id. `addWindow`/`removeWindow`/`getWindowId` (`Player.java:4803`) manage container UIs.
  Full detail in [12-inventory.md](12-inventory.md).
- **Forms**: `sendForm(form, id)` (`Player.java:4624`) sends a `ModalFormRequestPacket`
  and tracks it in `formWindows` (capped at 10, else kick). Responses arrive via
  `ModalFormResponseHandler` and fire `PlayerFormRespondedEvent`.
- **Dialogs (NPC)**: `showDialogWindow(dialog, book)` (`Player.java:4685`) drives the NPC
  dialog UI; responses fire `PlayerDialogRespondedEvent`. See
  [14-forms-and-dialogs.md](14-forms-and-dialogs.md).

## Quit and disconnect

All teardown funnels through `close(...)` (`Player.java:3604`–`3735`). A CAS on the
`connected` flag makes it idempotent. Order of operations:

1. Log `nukkit.player.logOut`; reset inventory and close permanent windows.
2. `scoreboardManager.beforePlayerQuit`; dismount any ridden entity.
3. `unloadAllUsedChunk()` (`:3737`) — unregister as a chunk loader, despawn entities.
4. Fire **`PlayerQuitEvent`** (`:3672`) — controls quit message and `getAutoSave()`.
5. `removeAllWindows(false)`, then `save()` if the event's auto-save is on.
6. `super.close()` (entity teardown), clear `windows`/`hiddenPlayers`.
7. `server.removeOnlinePlayer(this)` (broadcasts `PlayerListPacket` REMOVE) and
   `server.removePlayer(this)`.
8. Unsubscribe from broadcast permission channels; broadcast the quit message.
9. Clear `perm`, inventories, spawn/ride/chunk references; null out state.
10. If still connected, `session.disconnect(reason, false)`.

Off-thread disconnects (netty connection loss) don't call `close` directly: they call
`requestClose(reason)` (`Player.java:1128`), setting `pendingClose` so the actual
teardown runs on the player's tick thread inside `onUpdate` (`Player.java:2876`),
serialized with the level tick. `kick(...)` (`Player.java:3137`+) fires
`PlayerKickEvent` and then calls `close` with the kick reason.

## Related

- [09-network-and-protocol.md](09-network-and-protocol.md) — the transport and packet
  dispatch feeding the login state machine.
- [06-entities.md](06-entities.md) — `EntityHuman`/`Entity` base behaviour a player inherits.
- [07-levels-and-worlds.md](07-levels-and-worlds.md) — chunk loading and `PlayerChunkManager`.
- [12-inventory.md](12-inventory.md) — player inventories and container windows.
- [14-forms-and-dialogs.md](14-forms-and-dialogs.md) — forms and NPC dialogs.
- [16-events.md](16-events.md) — the event system used throughout the lifecycle.
- [18-permissions.md](18-permissions.md) — op status and the permission model.

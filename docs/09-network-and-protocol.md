# Network and Protocol

This guide traces how PowerNukkitX speaks the Minecraft: Bedrock protocol — from raw
UDP datagrams arriving on a socket, through RakNet reliability and Bedrock
compression/encryption, to decoded packets dispatched to per-packet handlers on the
main tick thread. Unlike classic Nukkit, PNX does **not** ship its own packet codec:
it embeds the [CloudburstMC](https://github.com/CloudburstMC) `network-cloudburst`
RakNet transport and `protocol-cloudburst` Bedrock codec. There is no `DataPacket`
class in this repo — packets are Cloudburst `BedrockPacket` types, and encode/decode
lives in the `org.cloudburstmc.protocol.bedrock.codec.*` versioned codecs.

Everything here is grounded in `cn.nukkit.network` and its subpackages.

## The transport stack at a glance

| Layer | Owner | Responsibility |
|-------|-------|----------------|
| UDP socket + RakNet | Netty `RakServerChannel` (Cloudburst) | Datagram framing, RakNet reliability/ordering, MTU, ACKs, offline ping |
| Bedrock session | `BedrockServerSession` (Cloudburst) | Compression, encryption, per-session batching, codec |
| Server glue | `Network` (`network/Network.java`) | Bootstraps the channel, tracks sessions, pong/MOTD, IP blocks, botnet tick |
| Packet routing | `NetworkPacketHandler` (`network/process/`) | Per-packet dispatch, rate-limit gate, receive/handle events |
| Handlers | `network/process/handler/*` | One `PacketHandler<T>` per inbound packet type |
| Session state | `PlayerSessionHolder` (`network/process/`) | Login state machine, player creation, spawn sequence |

## `Network` and `NetworkInterface`

`Network` (`network/Network.java:62`) implements `NetworkInterface`
(`network/NetworkInterface.java:22`) — the abstraction the rest of the server talks to
for anything network-related. `Server` owns a single `Network`. It is *not* a plugin
registration point for multiple transports (there is one RakNet channel); the
interface exists to keep `Server` decoupled and to expose a stable API surface
(session lookup, IP blocking, pong, statistics, botnet detector).

Key `NetworkInterface` members:

| Member | Purpose |
|--------|---------|
| `getSession(InetSocketAddress)` | Look up the live `BedrockServerSession` by address (`Network.java:287`) |
| `replaceSessionAddress(old, new, session)` | Re-key a session — used for proxies (Waterdog) where the visible address changes (`Network.java:301`) |
| `blockAddress(addr[, timeoutMs])` / `unblockAddress` | Timed or permanent IP blocks, checked in `isAddressBlocked` (`Network.java:258`) |
| `getPong()` / `updatePong(BedrockPong)` | The offline server-list advertisement (MOTD, player counts, protocol) |
| `getBotnetDetector()` | Optional flood detector (see below) |
| `getState()` / `setState(NetworkState)` | `STARTING` → `STARTED` → `STOPPING` (`network/process/NetworkState.java`); while starting/stopping new sessions are refused and an empty advertisement is served |

### Bootstrapping the channel

The `Network` constructor (`Network.java:80`) builds a Netty `ServerBootstrap` with
`RakChannelFactory.server(...)`, picking an Epoll / KQueue / NIO datagram channel
based on platform availability (`Network.java:98-107`). It then applies RakNet options
and installs a `BedrockServerInitializer`:

```java
.channelFactory(RakChannelFactory.server(oclass))
.option(RAK_ADVERTISEMENT, getAdvertisement())                 // offline pong bytes
.option(RAK_SUPPORTED_PROTOCOLS, new int[]{codec.getRaknetProtocolVersion()})
.option(RAK_PACKET_LIMIT, net.packetLimit())                   // per-tick datagram cap
.option(RAK_SERVER_COOKIE_MODE, parseCookieMode(net.cookieMode()))
.childOption(RAK_AUTO_FLUSH, net.autoFlush())
.childOption(RAK_FLUSH_INTERVAL, net.flushInterval())
.childOption(RAK_MAX_QUEUED_BYTES, net.maxQueuedBytes())
```

`initSession` (`Network.java:146`) fires when a client completes the RakNet
connection. It rejects blocked IPs, sets the codec (`NetworkConstants.CODEC`), and
installs a fresh `NetworkPacketHandler` wrapping a new `PlayerSessionHolder`. The
session is stored in the `sessionMap` keyed by socket address.

`postInitChannel` (`Network.java:137`) additionally adds the UDP **query** codec and
handler to the pipeline when `enableQuery` is set.

### Protocol version pinning

`NetworkConstants` (`network/NetworkConstants.java`) pins the exact Bedrock codec the
server speaks:

```java
public final BedrockCodec CODEC = Bedrock_v1001.CODEC;   // one protocol version
```

`Bedrock_v1001` is a Cloudburst codec bundling every packet's serializer for that
protocol. Both `RequestNetworkSettingsHandler` and `LoginHandler` compare the client's
`clientNetworkVersion` against `CODEC.getProtocolVersion()` and disconnect with
`OUTDATED_SERVER` / `OUTDATED_CLIENT` on mismatch — PNX serves exactly one protocol
version at a time.

## Packets

A "packet" here is a Cloudburst `BedrockPacket` (e.g. `LoginPacket`, `MovePlayerPacket`,
`StartGamePacket`). Each has a numeric packet ID and a serializer registered inside the
versioned `BedrockCodec`. When a session receives a batch, the codec:

1. reads the packet ID (varint) from the buffer,
2. looks up the serializer for that ID,
3. instantiates the packet and calls its `deserialize` (buffer reads).

If the codec cannot construct a packet for an ID (no registered serializer), Cloudburst
raises a `PacketInstantiationException` — this is the library's counterpart to the old
Nukkit "unknown packet" path. Because the codec is version-pinned, an ID the server's
codec does not know is either a protocol mismatch or a malformed/hostile packet.

Outbound encode is the mirror: the packet's `serialize` writes fields to a `ByteBuf`,
the codec prefixes the ID, and the session batches + (optionally) compresses/encrypts.

### Representative packets

| Packet | Direction | Handler / sender | Role |
|--------|-----------|------------------|------|
| `RequestNetworkSettingsPacket` | C→S | `RequestNetworkSettingsHandler` | First packet; negotiates compression |
| `NetworkSettingsPacket` | S→C | `RequestNetworkSettingsHandler` | Announces compression algorithm + threshold |
| `LoginPacket` | C→S | `LoginHandler` | Carries the identity chain + client JWT |
| `ServerToClientHandshakePacket` | S→C | `LoginHandler.enableEncryption` | Starts encryption handshake |
| `ClientToServerHandshakePacket` | C→S | `ClientToServerHandshakeHandler` | Client confirms encryption |
| `ResourcePacksInfoPacket` | S→C | `PlayerSessionHolder.sendResourcePacksInfo` | Advertises resource packs |
| `StartGamePacket` | S→C | `PlayerSessionHolder.sendStartGame` | World/gamemode/level settings, block palette hashes |
| `PlayerAuthInputPacket` | C→S | `PlayerAuthInputHandler` | Server-authoritative movement input (per tick) |
| `MovePlayerPacket` | C↔S | `MovePlayerHandler` | Position/rotation updates |
| `CommandRequestPacket` | C→S | `CommandRequestHandler` | Player runs a command |
| `TextPacket` | C↔S | `TextHandler` | Chat / messages |
| `DisconnectPacket` | S→C | `PlayerSessionHolder.disconnect` | Kick with reason + messages |

## Packet processing

### Dispatch: `NetworkPacketHandler`

Every session's inbound packets flow through `NetworkPacketHandler.handlePacket`
(`network/process/NetworkPacketHandler.java:24`), a Cloudburst `BedrockPacketHandler`:

1. **Rate-limit gate** — `session.checkRateLimits()`; a flooding session is dropped or
   disconnected before any work (see security below).
2. **Handler lookup** — `PacketHandlerRegistry.getPacketHandler(packet.getClass())`.
3. **Thread routing** — if a handler exists, the player is spawned, and the handler is
   **not** flagged `runsOnNetworkThread()`, the packet is enqueued to the player and
   handled on the **main tick thread** (`session.getPlayerHandle().handlePacket(...)`).
   Otherwise it runs inline on the Netty I/O thread (used for the pre-spawn login
   sequence and latency-sensitive packets like tick-sync/ping).
4. **Events** — `PacketReceiveEvent` then `PacketHandleEvent` are fired (only if they
   have listeners); either can cancel handling.
5. **Handle** — `packetHandler.handle(packet, holder, server)`.

The main-thread path exists because handlers mutate world/entity/inventory state that
is otherwise only touched by the tick. `Player.handlePacket` offers the packet to an
`inboundPackets` queue (`Player.java:1101`); `Player.drainInboundPackets`
(`Player.java:1107`, called from `onUpdate`) replays them in arrival order through
`NetworkPacketHandler.processInbound`, serialized with the tick.

### Handler contract

`PacketHandler<T extends BedrockPacket>` (`network/process/PacketHandler.java`) is a
single-method interface:

```java
void handle(T packet, PlayerSessionHolder holder, Server server);
default boolean runsOnNetworkThread() { return false; }   // true = never deferred
```

Handlers are registered once in the static block of `PacketHandlerRegistry`
(`network/process/PacketHandlerRegistry.java:18`), which maps `Class<? extends
BedrockPacket>` → handler instance in a fastutil `Object2ObjectOpenHashMap`. To handle
a new packet type, add a handler class under `network/process/handler/` and register it
there. Packets with no registered handler fall through to Cloudburst's default.

### Login and session state machine

`PlayerSessionHolder` (`network/process/PlayerSessionHolder.java:56`) carries the
per-session `SessionState` (`network/process/SessionState.java`):

```
INITIAL → REQUESTED_NETWORK_SETTINGS → LOGIN → [ENCRYPTION] → RESOURCE_PACK → BEFORE_SPAWN → CHUNKS
```

The handshake, step by step:

| Step | Handler | What happens |
|------|---------|--------------|
| 1. Network settings | `RequestNetworkSettingsHandler` (`:24`) | Validates protocol version and IP ban; replies with `NetworkSettingsPacket` choosing SNAPPY or ZLIB and `compressionThreshold = 1`; `session.setCompression(...)`; state → `LOGIN` |
| 2. Login | `LoginHandler` (`:41`) | Validates the identity chain via `EncryptionUtils.validateToken`, checks xbox-auth requirement, fires `PlayerPreLoginEvent`, enforces max-players / whitelist / name-ban; validates the client JWT and skin (`ClientChainData.from`, `ClientSkinData.readSkin`); builds `Player.PlayerInfo` |
| 3a. Encryption on | `LoginHandler.enableEncryption` (`:179`) | Derives an ECDH shared secret, sends `ServerToClientHandshakePacket` with a handshake JWT, calls `session.enableEncryption(key)`; state → `ENCRYPTION` |
| 3b. Encryption off | `LoginHandler` (`:130`) | Sends `PlayStatus.LOGIN_SUCCESS`; state → `RESOURCE_PACK`; sends resource-pack info |
| 4. Client handshake | `ClientToServerHandshakeHandler` | Client confirms encryption; `LOGIN_SUCCESS`; state → `RESOURCE_PACK`; sends resource-pack info |
| 5. Resource packs | `ResourcePackClientResponseHandler` | Drives pack download/accept, then triggers the spawn sequence |
| 6. Before spawn | `PlayerSessionHolder.sendBeforeSpawn` (`:181`) | Creates the `Player` (via `PlayerCreationEvent` + reflected constructor), sends `StartGamePacket`, item registry, biome/actor identifiers, trim data, camera presets, syncs inventory/attributes |

### `ClientChainData` — identity and device

`ClientChainData` (`network/process/auth/ClientChainData.java`) is an immutable
(`@Value`) parse of the client's JWT claims: `deviceOS`, `deviceModel`, `deviceId`,
`gameVersion`, `languageCode`, input modes, GUI scale, `selfSignedId`, `serverAddress`,
Waterdog proxy data, edu-mode flag, and more. `ClientChainData.from(JwtClaims)`
(`:50`) defensively validates every claim's presence and type, returning `null` on any
mismatch — a malformed chain fails login rather than throwing. The signed identity
(display name, XUID, identity public key) comes separately from Cloudburst's
`ChainValidationResult.IdentityClaims` produced by `EncryptionUtils.validateToken`.

### Encryption and compression, briefly

- **Compression** is negotiated in step 1. `NetworkSettingsPacket` announces ZLIB or
  SNAPPY (`snappy` config flag) with `compressionThreshold = 1`, and the session
  compresses subsequent batches above that threshold.
- **Encryption** (optional, `networkEncryption` config, `Server.enabledNetworkEncryption`)
  uses ECDH: the server generates a key pair and random token, derives a shared secret
  with the client's identity public key, and sends it inside the handshake JWT. Both
  sides then AES-encrypt the batch stream. When disabled, login skips straight to
  resource packs.

## Outbound packets and batching

There is no explicit `BatchPacket` class in PNX — batching is handled inside the
Cloudburst `BedrockServerSession`. Two send paths:

| Method | Behaviour |
|--------|-----------|
| `Player.sendPacket(packet)` (`Player.java:2472`) | Fires `PacketSendEvent` (cancellable), then `session.sendPacket(...)` — **queues** the packet on the session |
| `session.sendPacketImmediately(packet)` | Bypasses the queue; used for login-sequence packets that must go out at once (`PlayerSessionHolder`) |

Queued packets are coalesced into a single compressed (and encrypted) RakNet batch and
flushed by the session's **auto-flush** pacer rather than one-per-call. This is exactly
the RakNet packet-pacing that the recent work made configurable
(`feat: configurable RakNet packet pacing and connection-cookie mode`, PR #2675):

| Setting (`NetworkSettings.java`) | RakNet option | Default | Meaning |
|----------------------------------|---------------|---------|---------|
| `autoFlush` | `RAK_AUTO_FLUSH` (childOption) | `true` | Auto-flush queued data on the pacing interval |
| `flushInterval` | `RAK_FLUSH_INTERVAL` (childOption) | `10` | Milliseconds between flushes |
| `maxQueuedBytes` | `RAK_MAX_QUEUED_BYTES` (childOption) | `67108864` | Backpressure cap on unsent bytes per session |
| `packetLimit` | `RAK_PACKET_LIMIT` (option) | `8000` | Max inbound datagrams before RakNet throttles |
| `cookieMode` | `RAK_SERVER_COOKIE_MODE` (option) | `"ACTIVE"` | Connection-cookie anti-spoofing mode |

`Network.parseCookieMode` (`Network.java:175`) maps the string config to
`RakServerCookieMode` (`ACTIVE`, `OFFLOADED`, `OFFLOADED_PSK`, `OFF`), falling back to
`ACTIVE` with a warning on invalid input. The connection cookie forces a round-trip
before RakNet allocates session state, defeating source-spoofed connection floods.

## Server-list query (`network/query`)

When `enableQuery` is set, `Network.postInitChannel` adds a `QueryPacketCodec` and
`QueryPacketHandler` to the pipeline. This implements the GameSpy/UT3-style UDP query
protocol used by server-list tools:

- `QueryPacketHandler` (`network/query/handler/QueryPacketHandler.java`) answers a
  `HandshakePacket` with a per-sender token, then validates that token on the following
  `StatisticsPacket` before replying.
- The token is a SHA-512 digest of the sender address salted with a random 16-byte
  server token (`getToken`, `:71`), truncated to 4 bytes — cheap replay/spoof
  protection.
- The payload (short or full) comes from `Server.getQueryInformation()` via
  `QueryRegenerateEvent`; `QueryUtil` provides the null-terminated string/array
  read-write helpers and the fixed padding constants.

## Rate limiting and flood protection (`network/security`)

Two independent mechanisms guard the inbound path.

### Per-session packet rate limits

`PlayerSessionHolder.checkRateLimits` (`:96`), called for **every** inbound packet
before dispatch, enforces global caps from `RateLimitSettings`
(`config/category/network/RateLimitSettings.java`):

| Cap | Default | Action on exceed |
|-----|---------|------------------|
| `maxInboundPacketsPerSecond` | `1500` | Disconnect the session (flooding) |
| `maxPacketsPerTick` | `500` | Drop the excess packet (throttled warn log) |

Finer-grained, per-category limiters live in `PacketRateLimiter`
(`network/security/PacketRateLimiter.java`) — one instance per `PlayerHandle`, built on
Guava non-blocking `RateLimiter.tryAcquire()`:

| Limiter | Setting | Default/s | Checked by |
|---------|---------|-----------|------------|
| command | `maxCommandsPerSecondPerPlayer` | 10 | `CommandRequestHandler` |
| chat | `maxChatPerSecondPerPlayer` | 2 | `TextHandler` |
| form response | `maxFormResponsesPerSecondPerPlayer` | 20 | `ModalFormResponseHandler` |
| movement | `maxMovementPacketsPerSecondPerPlayer` | 40 | `MovePlayerHandler`, `MoveActorAbsoluteHandler` |

A denied packet is dropped, never queued — so a chat/command flood cannot stall the
tick thread.

### Botnet detection

`BotnetDetector` (`network/security/BotnetDetector.java`) is a coordinated-flood
detector (optional, gated by `BotnetSettings.detectionEnabled`). Its ingestion API —
`registerSession` / `recordPacket` / `unregisterSession` — is designed to be fed from
the Netty I/O thread, while `tick()` runs once per server tick from `Network.process`
(`Network.java:326`), which is driven by `Server`'s `network.processInterfaces()`
(`Server.java:1161`). `tick()` correlates five independent signals across all currently
flooding sessions:

| Signal | Fires when |
|--------|-----------|
| VOLUME | ≥ `minFloodingSessions` sessions exceed the per-second packet threshold |
| TIMING | All flood onsets started within 2 s of each other |
| PACKET_TYPE | ≥ 70 % of flooding sessions share the same dominant packet type |
| SUBNET | ≥ 50 % share the same /24 (IPv4) or /48 (IPv6) prefix |
| FRESH_SESSIONS | ≥ 70 % connected within the last 30 s |

Per-session packet-type dominance is tracked in O(1) with a Boyer-Moore majority vote
(`recordPacket`, `:128`). When the accumulated score meets `minScore`, `tick()` emits a
`BotnetReport` and `Network.process` fires a `ServerBotnetAttackEvent`; if auto-block is
enabled, the offending addresses are `blockAddress`-ed for the configured duration.

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — the tick loop that
  drains inbound packets and calls `network.processInterfaces()`
- [10-player-lifecycle.md](10-player-lifecycle.md) — what happens after the login
  handshake completes and the player spawns
- [16-events.md](16-events.md) — `PacketReceiveEvent`, `PacketHandleEvent`,
  `PacketSendEvent`, `PlayerPreLoginEvent`, `ServerBotnetAttackEvent`
- [19-configuration.md](19-configuration.md) — the `network` section of `pnx.yml`
  (`NetworkSettings`, rate-limit, botnet, cookie mode)
- [03-registries.md](03-registries.md) — the item/block/biome registries whose network
  payloads are sent during the spawn sequence

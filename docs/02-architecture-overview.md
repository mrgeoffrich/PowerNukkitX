# Architecture Overview

This guide traces how PowerNukkitX boots, what the central `Server` singleton owns,
how the main tick loop drives the game at 20 TPS, and how work is spread across
threads. Everything here is grounded in the launcher (`Nukkit`, `JarStart`) and
`cn.nukkit.Server` — the god-object that almost every other subsystem reaches
through `Server.getInstance()`.

## Startup flow

Startup is a short chain from the JVM entry point to the `Server` constructor, which
does *all* of the heavy lifting (config, registries, plugins, worlds, network) and
then never returns until shutdown.

| Step | Code | What happens |
|------|------|--------------|
| 1. JVM entry | `JarStart.main` (`JarStart.java:9`) | Confirms the runtime dependency jars are on the classpath by loading `joptsimple.OptionSpec`. If missing, prints "Do NOT use `java -jar`" and exits. Sets `usingJavaJar = true`, then calls `Nukkit.main`. |
| 2. Launcher | `Nukkit.main` (`Nukkit.java:71`) | Sets JVM/system properties, parses CLI args, runs the first-run wizard, then constructs `Server`. |
| 3. Server boot | `new Server(...)` (`Server.java:288`) | The constructor is the whole server lifecycle: it initializes everything and calls `start()` at the end (`Server.java:661`). |

### `JarStart` — the classpath guard

The server **cannot** be launched with a bare `java -jar` (`JarStart.java:11-18`).
`main` is the manifest main class; it verifies libraries exist, records whether the
process was launched via `java -jar`, and delegates to `Nukkit.main`.

### `Nukkit.main` — args, logging, wizard

`Nukkit.main` (`Nukkit.java:71`) is where global JVM state is configured before the
`Server` exists:

- **System properties** (`Nukkit.java:94-102`): forces IPv4 (`java.net.preferIPv4Stack`,
  since Nukkit is not IPv6-compatible), sets Netty to `unpooled` allocation, and forces
  memory-mapped LevelDB (`leveldb.mmap`). Netty logging is routed through Log4j2
  (`Nukkit.java:105`).
- **Sentry / bug reporting** (`Nukkit.java:74-92`): reads `disable-auto-bug-report` from
  `server.properties` to decide whether to disable crash reporting.
- **Argument parsing** via jopt-simple (`Nukkit.java:108-165`): recognizes
  `--help`, `--disable-ansi`, `--enable-title`, `-v`/`--verbosity`, `--language`,
  `--skip-setup`, `--accept-license`, `--chrome-debug`, `--js-debug`, `--server-name`,
  and `--port`. Unrecognized options are allowed. `--verbosity` maps to a Log4j `Level`
  via `Nukkit.setLogLevel` (`Nukkit.java:288`).
- **First-run `SetupWizard`** (`Nukkit.java:174-210`): if no `pnx.yml` exists, no legacy
  config pair (`nukkit.yml` + `server.properties`) exists, and `--skip-setup` was not
  passed, it runs the interactive `SetupWizard` (`cn.nukkit.wizard.SetupWizard`) to
  produce a `WizardConfig` (language, MOTD, port, gamemode, whitelist, operators). With
  `--skip-setup` it still forces license acceptance unless `--accept-license` is set.
- **Construct the server** (`Nukkit.java:216`):
  `new Server(PATH, DATA_PATH, PLUGIN_PATH, language, wizardConfig)`. This call blocks
  for the entire server lifetime.
- **Shutdown** (`Nukkit.java:224-240`): once the constructor returns, it interrupts every
  live `InterruptibleThread`, shuts down Log4j, and force-exits with
  `Runtime.getRuntime().halt(0)`.

### Inside the `Server` constructor

The constructor (`Server.java:288-662`) runs in dependency order. Highlights, in sequence:

1. **Singleton guard + primary thread** (`Server.java:290-294`): asserts no existing
   instance, records `currentThread` (used by `isPrimaryThread()`), and assigns
   `instance = this`.
2. **Directory + console setup** (`Server.java:298-322`): creates `worlds/`, `players/`,
   `structures/`, `plugins/`; starts the `ConsoleThread` (`Server.java:321`).
3. **Config load** (`Server.java:324-379`): converts legacy config, then loads `pnx.yml`
   into `ServerSettings` via okaeri-configs. See [Configuration](19-configuration.md).
4. **Thread pools** (`Server.java:382-388`): builds `computeThreadPool` (a `ForkJoinPool`
   sized to CPU count) and `levelTickExecutor` (a `ScheduledThreadPoolExecutor` of
   "Level Worker" threads).
5. **Registry init** (`Server.java:487-544`): loads all content registries concurrently
   on `computeThreadPool` using `CompletableFuture`s with an explicit dependency graph
   (blocks → block states → creative → recipes, etc.), then `join()`s. See
   [Registries](03-registries.md).
6. **Managers** (`Server.java:566-598`): scoreboard, function, ticking-area, resource-pack,
   command map, plugin manager, position-tracking service; loads plugins.
7. **Registry trim** (`Server.java:599-617`): compacts registries after plugins registered
   custom content.
8. **Worlds + network** (`Server.java:619-645`): enables `STARTUP` plugins, loads levels,
   fires `NetworkRegisterEvent` to obtain the `NetworkInterface`, enables `POSTWORLD`
   plugins.
9. **Watchdog + shutdown hook** (`Server.java:656-660`): starts the `Watchdog` (60 s stall
   detector) and registers a JVM shutdown hook.
10. **`this.start()`** (`Server.java:661`): enters the tick loop (see below).

## The `Server` singleton

`Server` (`Server.java:173`) is a singleton: the constructor sets a private static
`instance`, and `Server.getInstance()` (`Server.java:1353`) returns it. It is the
central access point for global state — subsystems, plugins, commands, and entities
almost always call `Server.getInstance()` (or a cached `getServer()`) to reach the
managers below.

### What it owns

| Subsystem | Field / type | Accessor | Covered in |
|-----------|--------------|----------|------------|
| Config | `settings` : `ServerSettings` (`Server.java:273`) | `getSettings()` (`:3065`) | [Configuration](19-configuration.md) |
| Scheduler | `scheduler` : `ServerScheduler` (`Server.java:187`) | `getScheduler()` (`:3111`) | [Scheduler](17-scheduler.md) |
| Plugins | `pluginManager` : `PluginManager` (`Server.java:186`) | `getPluginManager()` (`:1635`) | [Plugins](15-plugins.md), [Events](16-events.md) |
| Commands | `commandMap` : `SimpleCommandMap` (`Server.java:206`) | `getCommandMap()` (`:1544`) | [Commands](11-commands.md) |
| Network | `network` : `NetworkInterface` (`Server.java:221`) | `getNetwork()` (`:1594`) | [Network & Protocol](09-network-and-protocol.md) |
| Levels | `levels` : `Map<Integer, Level>` + `levelArray` (`Server.java:247-269`) | `getLevels()` | [Levels & Worlds](07-levels-and-worlds.md) |
| Players | `players` : `Map<InetSocketAddress, Player>`, `playerList` : `Map<UUID, Player>` (`Server.java:234-235`) | `getOnlinePlayers()` (`:2266`) | [Player Lifecycle](10-player-lifecycle.md) |
| Compute pool | `computeThreadPool` : `ForkJoinPool` (`Server.java:204`) | `getComputeThreadPool()` (`:3115`) | this doc |
| Level workers | `levelTickExecutor` : `ScheduledExecutorService` (`Server.java:205`) | `getLevelTickExecutor()` (`:3061`) | this doc |
| Console | `console` / `consoleThread` (`Server.java:198-199`) | — | this doc |
| Metadata | `entityMetadata`, `playerMetadata`, `levelMetadata` (`Server.java:218-220`) | | [Utilities & Internals](21-utilities-and-internals.md) |
| Services | `serviceManager` : `NKServiceManager` (`Server.java:270`) | `getServiceManager()` | [Plugins](15-plugins.md) |
| Scoreboard / functions / ticking areas | `scoreboardManager`, `functionManager`, `tickingAreaManager` (`Server.java:209-211`) | getters | — |
| Bans / ops / whitelist | `banByName`, `banByIP`, `operators`, `whitelist` (`Server.java:178-181`) | getters | [Permissions](18-permissions.md) |
| Language | `baseLang` : `BaseLang` (`Server.java:226`) | `getLanguage()` | — |

### Tick-loop bookkeeping fields

| Field | Meaning |
|-------|---------|
| `tickCounter` (`Server.java:191`) | Monotonic tick count; incremented once per `tick()`. |
| `nextTick` (`Server.java:192`) | Wall-clock target (ms) for the next tick; drives pacing. |
| `tickAverage[]` (`Server.java:193`) | Rolling 20-sample TPS history; feeds `getTicksPerSecondAverage()`. |
| `useAverage[]` (`Server.java:194`) | Rolling 20-sample tick-utilization history (fraction of budget used). |
| `isRunning` : `AtomicBoolean` (`Server.java:182`) | The tick-loop condition; cleared on shutdown. |

## The main tick loop

`start()` (`Server.java:990`) blocks addresses, fires `ServerStartedEvent`, marks the
network `STARTED`, then calls `tickProcessor()` (`Server.java:1016`) — the blocking loop
that runs until shutdown. When it returns, `start()` calls `forceShutdown()`.

### Tick rate: 20 TPS (configurable)

The target rate is **base TPS**, defaulting to 20. `getBaseTps()` (`Server.java:1133`)
reads `performanceSettings().baseTps()` clamped to `[1, 1000]`; `getBaseMSPT()`
(`Server.java:1137`) is `1000 / baseTps` — 50 ms per tick at 20 TPS. This millisecond
budget is the pacing unit throughout the loop.

### The loop body

```
tickProcessor()                     // Server.java:1016
  schedule a one-shot System.gc() after 60 ticks
  nextTick = now
  while (isRunning):
    tick()                          // Server.java:1141 — do one tick
    sleep until nextTick if ahead of schedule   // :1030-1039
```

Each `tick()` (`Server.java:1141`) does the following, in order:

| Order | Action | Code |
|-------|--------|------|
| 1 | Sleep if running early (uses half-MSPT `sleepThreshold`); bail out if still too early | `Server.java:1144-1158` |
| 2 | `++tickCounter` | `Server.java:1160` |
| 3 | **Network**: `network.processInterfaces()` — read/flush packets for all interfaces | `Server.java:1161` |
| 4 | **Scheduler**: `scheduler.mainThreadHeartbeat(tickCounter)` — run due sync tasks | `Server.java:1163` |
| 5 | **Levels/players**: `checkTickUpdates(tickCounter)` | `Server.java:1165` |
| 6 | Every 16 ticks (`& 0b1111`): title update, reset per-window max counters; every 512 ticks (`& 0b111111111`): fire `QueryRegenerateEvent` | `Server.java:1167-1179` |
| 7 | **Auto-save**: every `autoSaveTicks` (default 6000 = 5 min), snapshot block-entity/entity NBT then `CompletableFuture.runAsync(this::doAutoSave)` | `Server.java:1181-1198` |
| 8 | Spend leftover tick budget compressing freezable arrays | `Server.java:1206-1209` |
| 9 | Compute this tick's TPS/use, push into the rolling averages | `Server.java:1211-1227` |
| 10 | Advance `nextTick += baseMSPT` (or resync if more than 1 s behind) | `Server.java:1229-1233` |

### Where levels and players actually tick

`checkTickUpdates` (`Server.java:1049`) branches on the `levelThread` setting:

- **Level threading OFF** (default single-threaded model): the main thread ticks every
  level inline via `level.doTick(currentTick)` (`Server.java:1059-1107`), honoring each
  level's `tickRate` and auto-tick-rate scaling (a slow level is ticked less often to
  protect the main-thread budget). If `alwaysTickPlayers` is set, players are also updated
  here (`Server.java:1050-1054`).
- **Level threading ON**: the main loop does **not** tick levels. Instead, each `Level`
  schedules its own `baseTickGameLoop` on the shared `levelTickExecutor`
  (`Level.java:610-620`), so worlds tick in parallel on "Level Worker" threads. A level
  with no players and no ticking areas skips its tick (`Level.java:614`).

Either way, a `Level` runs two game loops (`Level.java:465-474`): the base loop at
`server.getBaseTps()` and a `subTickGameLoop` fixed at 20 Hz. See
[Levels & Worlds](07-levels-and-worlds.md).

## Threading model

PowerNukkitX is primarily single-threaded at the game-logic level (the "primary thread"),
with dedicated pools for I/O, generation, and optional per-level parallelism.

| Thread / pool | Created at | Role |
|---------------|-----------|------|
| **Primary (main) thread** | The thread that runs `new Server(...)`, saved as `currentThread` (`Server.java:292`) | Runs `tickProcessor()` / `tick()`: scheduler heartbeat, packet processing, and (in single-threaded mode) all level and player logic. Game state should be touched only here. |
| **Console thread** | `ConsoleThread` (`Server.java:321`, class at `:3580`) | Reads console input; implements `InterruptibleThread`. |
| **Compute pool** | `computeThreadPool` : `ForkJoinPool` (`Server.java:382`) | Terrain generation, compression, registry init, and other CPU-bound work. Workers are `ComputeThread` (`Server.java:3591`). |
| **Level worker pool** | `levelTickExecutor` (`Server.java:388`) | When `levelThread` is enabled, runs each level's base game loop in parallel (`Level.java:612`). Also used for per-level scheduled sub-tasks. |
| **Async task pool** | `ServerScheduler` async workers (`AsyncWorker`, sized by `ServerScheduler.WORKERS`, `Server.java:419`) | Runs plugin async tasks off the main thread. `AsyncWorker extends Thread implements InterruptibleThread`. See [Scheduler](17-scheduler.md). |
| **Network threads** | Netty event-loop threads owned by the `NetworkInterface` (`Server.java:639-645`) | RakNet/Bedrock socket I/O. Inbound packets are drained into the main thread during step 3 of `tick()` via `network.processInterfaces()`. |
| **Watchdog** | `Watchdog` (`Server.java:657`) | Monitors the main thread for stalls (60 s) and dumps threads. |

### `InterruptibleThread`

`InterruptibleThread` (`InterruptibleThread.java:13`) is a pure marker interface (no
methods). On shutdown, `Nukkit.main` iterates every live thread and interrupts only those
implementing it (`Nukkit.java:226-234`), giving long-lived worker threads (`ConsoleThread`,
`AsyncWorker`, …) a clean interruption path before the JVM halts.

### Determining the current thread

`isPrimaryThread()` (`Server.java:3103`) compares `Thread.currentThread()` against the
saved `currentThread`; `getPrimaryThread()` (`Server.java:3107`) exposes it. Code that must
mutate world state checks this (e.g. `Server.java:1475`) and reschedules onto the main
thread via the scheduler when off it. This is the standard guard for thread-safety in the
codebase.

## Component diagram

```
                         JVM entry
                             |
                   JarStart.main (classpath guard)
                             |
                   Nukkit.main (args, log4j, SetupWizard)
                             |
                     new Server(...)  <-- constructor = full boot
                             |
        +--------------------+-------------------------+
        |                    |                         |
   ConsoleThread       computeThreadPool         levelTickExecutor
   (input)             (gen/compress/init)       (parallel level ticks)
                             |
                  ====== Server singleton ======
                     Server.getInstance()
        +---------+---------+---------+---------+---------+
        |         |         |         |         |         |
   ServerSettings | PluginManager | SimpleCommandMap |  Metadata stores
             ServerScheduler   NetworkInterface   Levels[] / Players
                             |
                     tickProcessor()  (primary thread, 20 TPS)
                             |
         tick(): network -> scheduler -> levels/players -> autosave
                             |
          Netty network threads  <--->  AsyncWorker pool (plugins)
```

Every arrow into "Server singleton" is also an arrow out: subsystems both are owned by
`Server` and reach sibling subsystems back through `Server.getInstance()`.

## Related

- [Getting Started](01-getting-started.md) — building and launching the server
- [Registries](03-registries.md) — the content-registration step in the constructor
- [Levels & Worlds](07-levels-and-worlds.md) — `Level` game loops and level threading
- [Network & Protocol](09-network-and-protocol.md) — `NetworkInterface`, packet processing
- [Scheduler](17-scheduler.md) — sync heartbeat and the async worker pool
- [Configuration](19-configuration.md) — `pnx.yml` / `ServerSettings` loaded at boot
- [Player Lifecycle](10-player-lifecycle.md) — how players are tracked and ticked

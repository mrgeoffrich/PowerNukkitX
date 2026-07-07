# Commands

The command framework lets players, the console, command blocks, and plugins run named actions. Everything lives under `cn.nukkit.command`. The core pieces are the abstract `Command` (metadata + execution), the `CommandSender` interface (who is running it), the `SimpleCommandMap` registry/dispatcher, and the argument-parsing trees (`ParamTree` / `RouteTree`) that also feed client-side autocompletion via `AvailableCommandsPacket`.

## From a chat message to execution

A Bedrock client sends a `CommandRequestPacket` (the "/…" a player typed, minus the slash). The path is:

1. `CommandRequestHandler.handle` (`command handler at network/process/handler/CommandRequestHandler.java:17`) rate-limits command spam, checks the player is spawned/alive, then fires `PlayerCommandPreprocessEvent` (`network/process/handler/CommandRequestHandler.java:31`). Plugins can cancel or rewrite the command here (see `16-events.md`).
2. If not cancelled, it calls `Server.executeCommand(player, message)` (`network/process/handler/CommandRequestHandler.java:36`).
3. `Server.executeCommand` (`Server.java:1472`) bounces the call onto the main thread if needed (`Server.java:1476`), strips a leading `/` (`Server.java:1487`), and delegates to `commandMap.executeCommand(sender, cmd)` (`Server.java:1489`).
4. `SimpleCommandMap.executeCommand` (`command/SimpleCommandMap.java:404`) tokenizes the line, looks up the command, checks permission, and dispatches.

`SimpleCommandMap.parseArguments` (`command/SimpleCommandMap.java:356`) is the tokenizer: it splits on spaces but keeps `"quoted strings"` together (stripping the quotes) and treats `{ ... }` JSON/NBT blocks (e.g. `/summon` component data) as a single argument. The first token is the command label; the rest become the `String[] args`.

Dispatch in `executeCommand` (`command/SimpleCommandMap.java:423`) chooses one of three execution styles:

| Style | Condition | Entry point |
| --- | --- | --- |
| Route tree | `target.hasCommandTree()` | `RouteTree.dispatch(sender, args)` (`command/SimpleCommandMap.java:426`) |
| Param tree | `target.hasParamTree()` | `paramTree.matchAndParse(...)` then `execute(sender, label, result, log)` (`command/SimpleCommandMap.java:429-433`) |
| Legacy | neither | `target.execute(sender, label, args)` returning `boolean` (`command/SimpleCommandMap.java:448`) |

Any exception is caught, logged, and reported to the sender as `%commands.generic.exception` (`command/SimpleCommandMap.java:450`). The return value is `>=1` on success, `0` on failure, `-1` for unknown command / empty line.

## The `Command` base class

`Command` (`command/Command.java:56`) is abstract and holds all metadata: `name` (forced lowercase — uppercase crashes the client, `command/Command.java:117`), `label`/`aliases`, `description`, `usageMessage`, `permission`, and a `commandParameters` map of overload-key → `CommandParameter[]`.

Three ways to implement behavior:

- **Legacy** — override `execute(CommandSender, String label, String[] args)` returning `boolean` (`command/Command.java:244`). Simplest; you parse `args` yourself.
- **Param tree** — call `enableParamTree()` in the constructor after populating `commandParameters`, then override `execute(CommandSender, String, Map.Entry<String, ParamList>, CommandLogger)` returning an `int` (`command/Command.java:262`). The framework matches args against the declared overloads and hands you typed, parsed results.
- **Route tree** — call `enableCommandTree()` and override `buildCommandTree(RouteTree)` (`command/Command.java:594`); the default `execute(...)` delegates to `commandRouteTree.dispatch` (`command/Command.java:245`). Used by complex commands like `/execute`.

Key helpers: `testPermission` / `testPermissionSilent` (`command/Command.java:299`, `command/Command.java:319`) — permission strings are `;`-separated and pass if the sender holds **any** of them; `getCommandFormatTips` (`command/Command.java:458`) renders `/name <req> [opt]` usage; and the static `broadcastCommandMessage` variants (`command/Command.java:633`) that echo admin output to `broadcast.admin` subscribers.

## CommandSender

`CommandSender` (`command/CommandSender.java:41`) extends `Permissible` and abstracts "who is running the command". Implementations:

| Sender | Class | Notes |
| --- | --- | --- |
| Player | `cn.nukkit.Player` | `isPlayer()` true; provides real location |
| Console | `ConsoleCommandSender` | `getName()` returns `CONSOLE` |
| Command block | via `ICommandBlock` / `ExecutorCommandSender` | output gated by the `commandBlockOutput` gamerule (`command/Command.java:684`) |
| RCON | `RemoteConsoleCommandSender` | remote console |
| NPC | `NPCCommandSender` | dialog/NPC-driven |
| `/execute` proxy | `ExecutorCommandSender` | wraps a real executor with a substituted position |

`getPosition()`/`getLocation()` default to `(0,0,0)` in the default level (`command/CommandSender.java:148`) and are overridden by entity-backed senders. `sendCommandOutput(CommandOutputContainer)` is the structured feedback channel; on `Player` it only sends when the `sendCommandFeedback` gamerule is on (`Player.java:3266`).

## Built-in commands (`command/defaults/`)

Built-ins mostly extend `VanillaCommand` and are registered by `SimpleCommandMap.setDefaultCommands` (`command/SimpleCommandMap.java:105`) under the `nukkit` fallback prefix, at construction of the command map. A representative slice:

| Command | Class | Style | Permission (prefix `nukkit.command.`) |
| --- | --- | --- | --- |
| `/gamemode` (`gm`) | `GamemodeCommand` | param tree | `gamemode.*` |
| `/time` | `TimeCommand` | param tree | `time.add;time.set;time.start;time.stop` |
| `/give` | `GiveCommand` | param tree | `give` |
| `/tp` | `TeleportCommand` | param tree | `teleport` |
| `/execute` | `ExecuteCommand` | route tree | `execute` |
| `/help` | `HelpCommand` | legacy | `help` |
| `/stop` | `StopCommand` | legacy | `stop` |
| `/op`, `/deop` | `OpCommand`, `DeopCommand` | legacy | `op`, `deop` |
| `/summon` | `SummonCommand` | param tree | `summon` |
| `/gamerule` | `GameruleCommand` | param tree | `gamerule` |

`/debug` is only registered when `debugSettings().command()` is set in config (`command/SimpleCommandMap.java:178`). See `19-configuration.md`.

Two worked examples of param-tree commands: `TimeCommand` declares one overload per mode (`add`, `setAmount`, `setTime`, `timeModeQuery`, `timeModeOther`) with enum discriminators and reads results by index via `list.getResult(i)` (`command/defaults/TimeCommand.java:26-45`, `command/defaults/TimeCommand.java:58`). `GamemodeCommand` shows two overloads (`default` numeric, `byString` enum) plus an optional `SELECTION` player argument backed by a `PlayersNode` (`command/defaults/GamemodeCommand.java:33-41`).

## Parameters, overloads and the trees

An overload is a named entry in `commandParameters` mapping to a `CommandParameter[]`. `CommandParameter` (`command/data/CommandParameter.java:52`) is immutable and built with static factories:

- `CommandParameter.newType(name, optional, CommandParamType)` — a primitive/typed argument (`command/data/CommandParameter.java:155`).
- `CommandParameter.newEnum(name, optional, values | CommandEnum)` — a fixed or soft set of allowed strings (`command/data/CommandParameter.java:212`).
- Either factory accepts an `IParamNode` to override how the argument is parsed (`command/data/CommandParameter.java:183`).

`CommandParamType` (from the Cloudburst protocol) is the client-facing type; the values the framework maps to parse nodes include `INT`, `WILDCARD_INT`, `FLOAT`, `VAL` (double), `POSITION`, `POSITION_FLOAT`, `SELECTION` (target selector), `WILDCARD_SELECTION`, `ID`, `RAW_TEXT`, `FILE_PATH`, `COMMAND`, `OPERATOR`, `COMPARE_OPERATOR`, and `MESSAGE` (`command/tree/ParamTree.java:58-71`).

`CommandEnum` (`command/data/CommandEnum.java:57`) is a named list of allowed values. It can be **static** (fixed list) or **soft** (dynamic — supplied by a `Supplier` and updatable at runtime through `UpdateSoftEnumPacket` via `updateSoftEnum()` (`command/data/CommandEnum.java:206`)). Built-in enums include `ENUM_BOOLEAN`, `ENUM_GAMEMODE`, `ENUM_ENCHANTMENT`, `ENUM_EFFECT`, `SCOREBOARD_OBJECTIVES`, `CAMERA_PRESETS` and the dynamic `ENUM_BLOCK`/`ENUM_ITEM`/`ENUM_ENTITY` (`command/data/CommandEnum.java:59-84`).

### ParamTree

`enableParamTree()` builds a `ParamTree` (`command/Command.java:558`). Its constructor (`command/tree/ParamTree.java:48`) turns each `CommandParameter` into an `IParamNode` — an explicit `paramNode`, else a node chosen by `CommandParamType` (the `switch` at `command/tree/ParamTree.java:58`), or a specialized enum node (boolean/item/block/entity) (`command/tree/ParamTree.java:78`). At execution, `matchAndParse` tries each overload, parses tokens into typed values, and returns the winning `Map.Entry<overloadKey, ParamList>`; `ParamList.getResult(index)` yields the typed value for each slot. Nodes live in `command/tree/node/` (`IntNode`, `PlayersNode`, `IntPositionNode`, `EntitiesNode`, `MessageStringNode`, …).

### RouteTree

`enableCommandTree()` builds a `RouteTree` (`command/Command.java:574`) whose nodes (`command/route/node/`) form a branching grammar — used where subcommands chain arbitrarily (e.g. `/execute as … at … run …`). `RouteTree.dispatch` returns a `CommandResult` whose `isSuccess()` drives the exit code.

## Client autocompletion (`AvailableCommandsPacket`)

The client renders command hints and tab-completion from data the server pushes. `Player.syncAvailableCommands` (`Player.java:6016`) iterates the command map, skips commands the player lacks permission for or that are `serverSideOnly` (`Player.java:6028`), and calls `Command.generateCustomCommandData(player)` for each (`Player.java:6032`).

`generateCustomCommandData` (`command/Command.java:181`) returns `null` if the player fails the permission test, otherwise clones the command's `NukkitCommandData`, localizes the description, folds aliases into a `CommandEnum`, and converts each overload's `CommandParameter[]` into a `CommandOverload` (`command/Command.java:210`). The assembled `CommandDataVersions` are serialized to network form (`CommandParameter.toNetwork`, `command/data/CommandParameter.java:326`; `CommandEnum.toNetwork`, `command/data/CommandEnum.java:224`) and sent as `AvailableCommandsPacket` (`Player.java:6017`). Soft enums can be refreshed independently later via `UpdateSoftEnumPacket`.

`command/data/` supporting types: `NukkitCommandData` (per-command network metadata + overload map), `CommandOverload` (one signature = `CommandInput` of parameters), `CommandInput`, `CommandDataVersions` (versioned wrapper the packet consumes), `GenericParameter`, and `NukkitChainedSubCommandData` (chained subcommands like `/execute`).

## Permissions and aliases

A command's `permission` string is checked in `executeCommand` before dispatch (`command/SimpleCommandMap.java:419`) and again per-overload for param-tree commands (`command/SimpleCommandMap.java:431`). Multiple permissions are joined with `;` and any match grants access (`command/Command.java:324`). On denial, `%commands.generic.unknown` is sent (so the command's existence stays hidden) unless a custom `permissionMessage` is set. Vanilla permission nodes follow `nukkit.command.<name>`; see `18-permissions.md` for how nodes and op defaults are resolved.

Aliases are declared in the constructor (`new String[]{"gm"}`) and registered by `SimpleCommandMap.registerAlias` (`command/SimpleCommandMap.java:301`), which stores each label/alias twice: once bare and once prefixed (`fallbackPrefix:label`). A `VanillaCommand` can be overridden by a later registration; a non-vanilla command cannot have its primary label stolen by an alias (`command/SimpleCommandMap.java:309-319`). When a bare label collides, the loser keeps only its `prefix:label` form (`command/SimpleCommandMap.java:238`).

## Registering commands from a plugin

Two mechanisms.

**Manual / `plugin.yml`** — declare a command in the plugin manifest and PowerNukkitX creates a `PluginCommand<T>` (`command/PluginCommand.java:42`) owned by your plugin. Retrieve it with `PluginBase.getCommand(name)` (`plugin/PluginBase.java:179`) or `getPluginCommand(name)` (`plugin/PluginBase.java:192`), set an executor with `setExecutor(CommandExecutor)` (`command/PluginCommand.java:143`), and your plugin's `onCommand(...)` is invoked. `PluginCommand.execute` verifies the plugin is enabled and the sender has permission, then falls back to sending the usage message on failure (`command/PluginCommand.java:110`).

**Annotation `@CommandDefinition`** — annotate a `Command` subclass with `@CommandDefinition(name = "...", aliases = {...}, permission = "...", description = "...", commandMode = ...)` (`plugin/annotation/CommandDefinition.java:44`). The class needs no constructor. A **compile-time** annotation processor (`plugin/annotation/PluginAnnotationProcessor.java`) generates bootstrap code that instantiates the class via the no-arg constructor, applies metadata through setters, enables the requested tree (`commandMode` is `COMMAND_TREE`, `PARAM_TREE`, or `RAW`, `plugin/annotation/PluginAnnotationProcessor.java:292`), and registers it under the plugin name as fallback prefix (`plugin/annotation/PluginAnnotationProcessor.java:297`). `setName` may only be called before registration (`command/Command.java:533`). See `15-plugins.md`.

A third, older style is the reflective annotation set in `command/simple/` (`@Command`, `@Arguments`, `@CommandPermission`, `@CommandParameters`), registered at runtime via `SimpleCommandMap.registerSimpleCommands(Object)` (`command/SimpleCommandMap.java:255`), which wraps annotated methods in `SimpleCommand` instances.

## Console dispatch (`console/`)

`NukkitConsole` (`console/NukkitConsole.java:16`) extends jline's `SimpleTerminalConsole`. A line typed at the terminal reaches `runCommand` (`console/NukkitConsole.java:27`): it fires `ServerCommandEvent` and, unless cancelled, schedules `server.executeCommand(consoleSender, command)` onto the main thread (`console/NukkitConsole.java:34`). Tab-completion in the terminal is provided by `NukkitConsoleCompleter`. When commands aren't yet accepted (early boot), lines are queued (`console/NukkitConsole.java:37`). The console runs as `ConsoleCommandSender`, which passes all permission checks.

## Related

- `09-network-and-protocol.md` — `CommandRequestPacket` / `AvailableCommandsPacket` transport
- `10-player-lifecycle.md` — when `syncAvailableCommands` is sent
- `15-plugins.md` — plugin command registration and `@CommandDefinition`
- `16-events.md` — `PlayerCommandPreprocessEvent`, `ServerCommandEvent`
- `18-permissions.md` — permission nodes, op defaults, and subscription channels
- `19-configuration.md` — the `debug.command` toggle for `/debug`

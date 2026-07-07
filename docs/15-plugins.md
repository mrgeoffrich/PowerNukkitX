# Plugins

Plugins are PowerNukkitX's primary extension point. A plugin is a JAR dropped into the server's `plugins/` folder that carries a **descriptor** (`plugin.yml`) naming a **main class** which extends `PluginBase`. At boot the server discovers each JAR, parses its descriptor, loads the main class in an isolated class loader, and drives it through a fixed lifecycle. From `onEnable` a plugin registers event listeners, commands, scheduled tasks, recipes, custom content, and services — everything else in these docs is reachable from there.

Everything lives in `cn.nukkit.plugin` (`src/main/java/cn/nukkit/plugin/`). The design descends from Nukkit/Bukkit, so the shapes are familiar, but PNX adds a compile-time annotation processor (`plugin/annotation/`) that generates the descriptor and registration boilerplate for you.

## The `Plugin` contract and `PluginBase`

`Plugin` (`Plugin.java`) is the interface every plugin implements; it extends `CommandExecutor`. Authors almost never implement it directly — they extend the abstract `PluginBase` (`PluginBase.java:34`), which provides working implementations of everything except your lifecycle hooks.

`PluginBase` gives you, out of the box:

| Member | What it does |
| --- | --- |
| `getServer()` | The `Server` singleton running this plugin (`PluginBase.java:290`). |
| `getLogger()` | A `PluginLogger` tagged with the plugin's name/prefix (`PluginBase.java:160`). |
| `getConfig()` / `saveConfig()` / `saveDefaultConfig()` / `reloadConfig()` | `config.yml` in the data folder, merged with the jar's default `config.yml` (`PluginBase.java:249-287`). |
| `getDataFolder()` | `plugins/<PluginName>/` — created lazily; your persistent storage (`PluginBase.java:117`). |
| `getResource(name)` / `saveResource(...)` | Read a file bundled in the jar, or copy it into the data folder (`PluginBase.java:206-246`). |
| `getDescription()` | The parsed `PluginDescription` (`PluginBase.java:122`). |
| `getCommand(name)` / `getPluginCommand(name)` | Look up a command this plugin registered (`PluginBase.java:179-198`). |
| `isEnabled()` / `isDisabled()` | Current state (`PluginBase.java:69`, `:112`). |

`PluginBase` is initialized by the loader through the final `init(...)` method (`PluginBase.java:145`), which wires in the loader, class loader, server, description, data folder, and JAR file. You never call `init` — it runs once before `onLoad`.

## Lifecycle

Three hooks, all no-ops in `PluginBase` (override the ones you need):

| Hook | When | Typical work |
| --- | --- | --- |
| `onLoad()` | Right after the plugin is instantiated, before *any* plugin is enabled (`JavaPluginLoader.java:165`). | Prepare data structures, register nothing that needs a running server. |
| `onEnable()` | When the plugin is enabled, in load-order (`PluginBase.java:104`). | Register listeners/commands/tasks, open connections, start services. May run again if re-enabled. |
| `onDisable()` | On shutdown or manual disable (`PluginBase.java:106`). | Save data, cancel tasks, release resources. |
| `beforeStop()` | Synchronously before the server begins shutdown, prior to the disable phase (`Plugin.java:76`, `PluginManager.java:545`). | Early shutdown work; the server waits for it to return. |

Enabling and disabling flip a single boolean through `setEnabled(boolean)` (`PluginBase.java:97`); changing it calls `onEnable`/`onDisable`. `setEnabled` refuses to disable the internal plugin (`PluginBase.java:99`).

### Load order and dependency resolution

`PluginDescription.order` is one of two `PluginLoadOrder` values (`PluginLoadOrder.java`):

- **`STARTUP`** — enabled early, before the default world is created.
- **`POSTWORLD`** — the default; enabled after the first world loads.

The server enables plugins in two passes, filtering by declared order (`Server.java:619`/`:637`, `Server.enablePlugins` at `Server.java:1607`). Enabling `POSTWORLD` plugins also triggers `DefaultPermissions.registerCorePermissions()` (`Server.java:1615`).

*Discovery* order (which plugin is loaded before which) is resolved by dependency graph in `PluginManager.loadPlugins` (`PluginManager.java:164`): a plugin is loaded only once every entry in its `depend` list is already loaded; `softdepend` and `loadbefore` reorder without being required (`PluginManager.java:250-262`, `:272-289`). A missing hard dependency aborts that plugin's load with an error. API compatibility is checked here too: each `api` entry must match `majorVersion.minorVersion.patch`, the major version must equal the server's, and a newer minor version is refused unless `bypassAPICheck` is set (`PluginManager.java:203-246`).

## Plugin descriptor (`plugin.yml`)

`PluginDescription` (`PluginDescription.java`) parses the descriptor. The loader looks for `powernukkitx.yml`, then `nukkit.yml`, then `plugin.yml` inside the JAR, in that order (`JavaPluginLoader.java:114-124`). Fields actually parsed by `loadMap` (`PluginDescription.java:97`):

| Key | Required | Meaning |
| --- | --- | --- |
| `name` | yes | Plugin name; sanitized to `[A-Za-z0-9 _.-]`, spaces become `_` (`:98`). Also the data-folder name. |
| `main` | yes | Fully-qualified main class. Must **not** start with `cn.nukkit.` (`:107`). |
| `version` | yes | Version string; forms the full name `name vversion` (`:174`). |
| `api` | yes | One string or a list of compatible API versions (`:106`). |
| `depend` | no | Hard dependencies — must load first (`:116`). |
| `softdepend` | no | Soft dependencies — load first if present (`:120`). |
| `loadbefore` | no | Plugins that must load *after* this one (`:124`). |
| `load` | no | `STARTUP` or `POSTWORLD` (default `POSTWORLD`) (`:143`). |
| `commands` | no | Map of command name → `{description, usage, aliases, permission, permission-message}` (`:111`, parsed by `PluginManager.parseYamlCommands` at `PluginManager.java:479`). |
| `permissions` | no | Map of permission node → `{description, default, children}` (`:160`, via `Permission.loadPermissions`). |
| `author` / `authors` | no | Single author or list (`:152-158`). |
| `website`, `description`, `prefix` | no | Metadata; `prefix` overrides the log tag (`:127-137`). |
| `features` | no | Declared feature-flag strings (`:164`). |
| `bootstrap` | no | Generated bootstrap class name — set by the annotation processor, not by hand (`:139`, see below). |

Example descriptor (from the `PluginDescription` javadoc, `PluginDescription.java:22`):

```yaml
name: ExamplePlugin
main: com.example.ExamplePlugin
version: "1.0.0"
api: ["1.0.0"]
load: POSTWORLD
author: ExampleAuthor
description: Example plugin
website: https://example.com
permissions:
  example.command:
    description: Allows use of /example
    default: true
commands:
  example:
    description: Example command
    usage: "/example"
    permission: example.command
depend:
  - SomeDependency
```

## Loading: `JavaPluginLoader` and `PluginClassLoader`

`JavaPluginLoader` (`JavaPluginLoader.java`) is the `PluginLoader` for `.jar` files (its filter is `^.+\.jar$`, `:150`). For each JAR:

1. `getPluginDescription` reads the descriptor (`:113`).
2. A dedicated `PluginClassLoader` is created over the JAR URL, parented to the server class loader (`:67`), and stored in `classLoaders` keyed by plugin name (`:68`).
3. The main class is loaded and verified to extend `PluginBase` (`:71-74`); a `PluginException` is thrown otherwise.
4. It's instantiated via its **no-argument constructor** (`:79`) — plugins must have one — then `init(...)` and `onLoad()` run (`:163`).

`PluginClassLoader` (`PluginClassLoader.java`) is a `URLClassLoader` over the single plugin JAR. Class lookup is two-tiered:

- Each loader has a **local** class cache (`PluginClassLoader.java:23`).
- On a miss, `findClass(name, true)` consults the loader's **global** cache across *all* plugins via `JavaPluginLoader.getClassByName` (`:59-72`, `JavaPluginLoader.java:237`). This is how plugins can see each other's classes — a class first loaded by plugin A becomes visible to plugin B. Newly loaded classes are published back into the global cache (`JavaPluginLoader.java:262`).

This means plugin isolation is *soft*: each plugin owns its own loader, but a shared global cache lets one plugin reference another's exported types (useful with `depend`/`softdepend`, but be aware of the coupling).

`enablePlugin` (`JavaPluginLoader.java:174`) sets enabled → runs the generated bootstrap (`:214`) → fires `PluginEnableEvent`. `disablePlugin` (`:189`) cancels the plugin's services (`server.getServiceManager().cancel(plugin)`, `:195`), fires `PluginDisableEvent`, then disables. The internal plugin cannot be disabled (`:191`).

## `PluginManager`

`PluginManager` (`PluginManager.java`) owns the plugin registry, permission table, and event dispatch. Key entry points:

| Method | Purpose |
| --- | --- |
| `loadPlugins(dir)` | Discover, API-check, dependency-order, and load every JAR (`:164`). |
| `enablePlugin(plugin)` | Register the plugin's declared permissions, then delegate to the loader; auto-disables on any throw (`:464`). |
| `disablePlugin` / `disablePlugins` | Disable in reverse load order (`:534`, `:562`). |
| `registerEvents(listener, plugin)` | Reflectively bind every `@EventHandler` method — see [16-events.md](16-events.md). Throws if the plugin isn't enabled yet (`:612`). |
| `callEvent(event)` | Dispatch to registered listeners, skipping disabled plugins (`:593`). |
| `getPlugin(name)` / `getPlugins()` | Registry access (`:59`, `:101`). |
| `getPermission` / `addPermission` / `subscribeToPermission` | Permission table — see [18-permissions.md](18-permissions.md). |

Manual registration from `onEnable` looks like:

```java
@Override
public void onEnable() {
    getServer().getPluginManager().registerEvents(new MyListener(), this);
    getServer().getCommandMap().register("myplugin", new MyCommand());
}
```

Events guide: [16-events.md](16-events.md). Commands guide: [11-commands.md](11-commands.md). Scheduler: [17-scheduler.md](17-scheduler.md).

## Annotation-based registration (`plugin/annotation/`)

PNX ships a compile-time annotation processor, `PluginAnnotationProcessor` (`plugin/annotation/PluginAnnotationProcessor.java`), that removes descriptor and registration boilerplate. You annotate classes; at build time the processor generates both a `powernukkitx.yml` descriptor and a `PNXPluginBootstrap` class whose `init(Plugin)` the loader calls on enable (recorded under the descriptor's `bootstrap` key, `JavaPluginLoader.java:214`). Registrations run *after* enable because `registerEvents`/the scheduler reject a plugin that isn't enabled yet.

| Annotation | Target | Effect | Constraints (compile errors if violated) |
| --- | --- | --- | --- |
| `@PluginMeta` | main class | Emits `powernukkitx.yml`; carries `name`, `version`, `api`, `authors`, `depend`, `softDepend`, `loadBefore`, `order`, `features`, etc. (`PluginMeta.java`). | Exactly one per project; must extend `PluginBase` (`PluginAnnotationProcessor.java:98-107`, `:181`). |
| `@EventListener` | class | Registers `new T()` with the plugin manager (`EventListener.java`). | Must implement `cn.nukkit.event.Listener`; concrete, with a no-arg constructor (`:119`). |
| `@CommandDefinition` | class | Instantiates the `Command`, applies `name`/`aliases`/`permission`/`description`/`usage`/`commandMode`, registers it (`CommandDefinition.java`). | Must extend `cn.nukkit.command.Command`; concrete, no-arg constructor (`:165`). |
| `@ScheduleTask` | class or `public static` method | Schedules via the server scheduler; `period()==0` runs once after `delay()`, else repeats every `period` ticks; `async()` for a worker thread (`ScheduleTask.java`). | Class must be a concrete `Runnable`; method must be `public static` no-arg (`:135`). |

Build wiring (from `package-info.java`): put the server jar on both `compileOnly` and `annotationProcessor` paths, then annotate — no glue code:

```gradle
dependencies {
    compileOnly("org.powernukkitx:server:<version>")
    annotationProcessor("org.powernukkitx:server:<version>")
}
```

With annotations you do **not** write a `plugin.yml`, do **not** call `registerEvents`, and do **not** touch the scheduler in `onEnable`. Manual registration and annotations can be mixed; the annotation route just generates the equivalent calls.

## Services (`plugin/service/`)

The service manager is a priority-ordered provider registry — the way one plugin exposes an implementation for another to consume without a hard class dependency. Reach it via `Server.getServiceManager()` (`Server.java:1639`).

`ServiceManager` (`plugin/service/ServiceManager.java`, impl `NKServiceManager`):

| Method | Purpose |
| --- | --- |
| `register(Class<T> service, T provider, Plugin plugin, ServicePriority priority)` | Register a provider; returns `false` if that provider is already registered. |
| `getProvider(Class<T> service)` | The highest-priority provider, wrapped in `RegisteredServiceProvider<T>`. |
| `getRegistrations(service)` / `getRegistrations(plugin)` | All providers for a service, or all a plugin registered. |
| `cancel(plugin)` / `cancel(service, provider)` | Unregister; a plugin's providers are auto-cancelled on disable (`JavaPluginLoader.java:195`). |
| `isProvidedFor(service)` | Whether any provider exists. |

`ServicePriority` (`ServicePriority.java`) is `LOWEST, LOWER, NORMAL, HIGHER, HIGHEST`; `RegisteredServiceProvider` sorts descending by priority so `getProvider` returns the strongest (`RegisteredServiceProvider.java:71`).

```java
getServer().getServiceManager().register(Economy.class, new MyEconomy(), this, ServicePriority.NORMAL);
Economy eco = getServer().getServiceManager().getProvider(Economy.class).getProvider();
```

## Library loading (`Library` / `LibraryLoader`)

Plugins that need a Maven artifact at runtime can pull it from Maven Central with `LibraryLoader` (`LibraryLoader.java`). `Library` (`Library.java`) is just `groupId`/`artifactId`/`version`.

```java
LibraryLoader.load("com.google.code.gson:gson:2.10.1");
```

`load` downloads the artifact from `repo1.maven.org` into `./libraries/<group/path>/<version>/` (skipping the download if present) and injects it into the current thread's context `URLClassLoader` via reflection (`LibraryLoader.java:51-85`). A failed download or injection throws `LibraryLoadException`. This is an explicit, imperative call a plugin makes (typically in `onLoad`) — it is *not* driven by a descriptor field.

## `InternalPlugin` and `PluginLogger`

`InternalPlugin` (`InternalPlugin.java`) is a singleton (`INSTANCE`) representing the server itself as a plugin named `PowerNukkitX`. The server owns engine-level event listeners, commands, and tasks through it. It's registered first, before user plugins (`PluginManager.loadInternalPlugin`, `PluginManager.java:80`), and can never be disabled (`PluginBase.java:99`, `JavaPluginLoader.java:191`). Use it when engine code needs *a* plugin handle.

`PluginLogger` (`PluginLogger.java`) is each plugin's `getLogger()`. It wraps a Log4j logger named after the main class, tagged with the plugin's `prefix` (or name) on every line (`PluginLogger.java:16-20`), and exposes leveled methods (`info`, `warning`, `error`, `critical`, `debug`, …) plus `Throwable` overloads.

## Hello-world skeleton

A minimal plugin with a listener, grounded in the real API. Descriptor:

```yaml
# plugin.yml (in src/main/resources/)
name: HelloWorld
main: com.example.hello.HelloWorld
version: "1.0.0"
api: ["1.0.0"]
author: You
```

Main class:

```java
package com.example.hello;

import cn.nukkit.plugin.PluginBase;

public class HelloWorld extends PluginBase {
    @Override
    public void onEnable() {
        getLogger().info("HelloWorld enabled!");
        getServer().getPluginManager().registerEvents(new JoinListener(this), this);
    }

    @Override
    public void onDisable() {
        getLogger().info("HelloWorld disabled.");
    }
}
```

Listener:

```java
package com.example.hello;

import cn.nukkit.event.EventHandler;
import cn.nukkit.event.Listener;
import cn.nukkit.event.player.PlayerJoinEvent;

public class JoinListener implements Listener {
    private final HelloWorld plugin;
    public JoinListener(HelloWorld plugin) { this.plugin = plugin; }

    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welcome, " + event.getPlayer().getName() + "!");
    }
}
```

The annotation-driven equivalent drops the `plugin.yml` and the manual `registerEvents`: put `@PluginMeta(name="HelloWorld", version="1.0.0", api={"1.0.0"})` on `HelloWorld` and `@EventListener` on `JoinListener` (giving it a no-arg constructor), and the processor generates both.

## Related

- [16-events.md](16-events.md) — the event system and `@EventHandler`.
- [11-commands.md](11-commands.md) — the command framework and `PluginCommand`.
- [17-scheduler.md](17-scheduler.md) — `ServerScheduler` and tasks.
- [18-permissions.md](18-permissions.md) — permission nodes and defaults.
- [19-configuration.md](19-configuration.md) — `Config` and plugin `config.yml`.
- [02-architecture-overview.md](02-architecture-overview.md) — where the plugin manager sits in `Server`.

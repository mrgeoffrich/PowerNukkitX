# 17 · The Task Scheduler

PowerNukkitX runs one **god-object tick loop** on the main server thread. Anything that must happen "later", "every N ticks", or "off the main thread" goes through the scheduler rather than a raw `Thread`. The scheduler is a singleton owned by `Server`, exposed as `Server.getInstance().getScheduler()` (`cn.nukkit.scheduler.ServerScheduler`), and is driven once per server tick from the main loop.

Everything is measured in **game ticks**: the server targets 20 ticks per second, so **20 ticks = 1 second, 1 tick = 0.05 s**. `delay` and `period` arguments are always tick counts.

## Object model

| Class | Role |
|-------|------|
| `ServerScheduler` (`scheduler/ServerScheduler.java`) | The scheduler itself: `schedule*` factory methods, task-id allocation, the pending/queue/task maps, and the async pool. |
| `TaskHandler` (`scheduler/TaskHandler.java`) | Runtime bookkeeping for one scheduled job: task id, owning plugin, delay, period, `nextRunTick`/`lastRunTick`, cancelled flag. Returned by every `schedule*` call. |
| `Task` (`scheduler/Task.java`) | Abstract `Runnable` with `onRun(int currentTick)` + `onCancel()`. `run()` delegates to `onRun(lastRunTick)`. Use for sync work. |
| `PluginTask<T extends Plugin>` (`scheduler/PluginTask.java`) | A `Task` that remembers its owner plugin via `getOwner()`; scheduling it auto-tags the handler with that plugin so it is cancelled on disable. Prefer this over bare `Task` in plugins. |
| `AsyncTask` (`scheduler/AsyncTask.java`) | Off-thread work unit: `onRun()` on a worker, `onCompletion(Server)` back on the main thread. |
| `AsyncPool` (`scheduler/AsyncPool.java`) | The `ThreadPoolExecutor` that runs async work. |
| `NukkitRunnable` (`scheduler/NukkitRunnable.java`) | Bukkit-style convenience wrapper: `runTask`, `runTaskLater`, `runTaskTimer`, `runTaskTimerAsynchronously`, `cancel()`. |

A `Task` holds a back-reference to its `TaskHandler` (`Task.java:24`), so from inside `onRun` you can call `getHandler()`, `getTaskId()`, or `cancel()`.

## Scheduling API

Every `schedule*` method returns a `TaskHandler`; keep it if you need the task id or want to cancel later. The core overloads accept a `Task`, a plain `Runnable`, or a `Plugin` + `Runnable`:

| Method | delay | period | async | Behaviour |
|--------|:-----:|:------:|:-----:|-----------|
| `scheduleTask(task)` | 0 | 0 | no | Run once, next tick. |
| `scheduleTask(runnable, true)` | 0 | 0 | yes | Run once on a worker thread. |
| `scheduleAsyncTask(AsyncTask)` | 0 | 0 | yes | Run an `AsyncTask` once (with `onCompletion`). |
| `scheduleDelayedTask(task, delay)` | delay | 0 | no | Run once after `delay` ticks. |
| `scheduleRepeatingTask(task, period)` | 0 | period | no | Run every `period` ticks, starting next tick. |
| `scheduleDelayedRepeatingTask(task, delay, period)` | delay | period | no | Run every `period` ticks after an initial `delay`. |

Each of the above has a `Plugin`-owning overload (e.g. `scheduleRepeatingTask(Plugin, Runnable, int)`) and an `asynchronous` boolean overload. Passing the owning plugin is what lets the scheduler cancel the task automatically when the plugin is disabled — see [Cancellation](#cancellation-and-gotchas).

All factory methods funnel into the private `addTask(...)` (`ServerScheduler.java:412`), which:

- Rejects registration if the owning plugin is disabled (`PluginException`, `ServerScheduler.java:413`).
- Rejects negative `delay`/`period` (`ServerScheduler.java:416`).
- Allocates a monotonically increasing id via `AtomicInteger` (`nextTaskId()`, `ServerScheduler.java:499`).
- Computes `nextRunTick = currentTick + delay` (or `currentTick` if not delayed) and offers the handler onto the `pending` queue.

Note `addTask(Task, ...)` auto-detects `PluginTask` and pulls the owner from `getOwner()` (`ServerScheduler.java:409`), so a `PluginTask` is always plugin-scoped even through the non-`Plugin` overloads.

## How it is ticked

The main loop calls `scheduler.mainThreadHeartbeat(this.tickCounter)` once per tick (`Server.java:1163`). `mainThreadHeartbeat` (`ServerScheduler.java:436`):

1. **Drains `pending`** — moves newly-added handlers into `queueMap`, keyed by their target tick (never scheduled in the past: `Math.max(currentTick, nextRunTick)`).
2. **Runs the due bucket(s)** — pulls the `ArrayDeque<TaskHandler>` for the current tick out of `queueMap` and executes each handler via `runTasks` (`ServerScheduler.java:460`).
3. **Collects finished async tasks** — calls `AsyncTask.collectTask()` to fire pending `onCompletion` callbacks on the main thread.

Inside `runTasks`, for each handler:

- If **cancelled**, it is dropped from `taskMap` and skipped.
- If **asynchronous**, its `Runnable` is handed to `asyncPool.execute(...)` (`ServerScheduler.java:468`) — it does **not** run inline.
- Otherwise it runs inline on the main thread; `TaskHandler.run` sets `lastRunTick` and swallows/logs any `RuntimeException` so one bad task can't kill the loop (`TaskHandler.java:87`).
- If **repeating** (`period > 0`), `nextRunTick` is bumped to `currentTick + period` and the handler is re-offered to `pending`; otherwise the handler is removed from `taskMap` and cancelled.

The scheduler tracks `currentTick` internally and, if many ticks have elapsed since the last heartbeat (e.g. after a long freeze), iterates `queueMap` to flush every overdue bucket instead of the normal fast path (`ServerScheduler.java:444`).

> Per-world schedulers: each `Level` also owns its own `ServerScheduler` (`level.getScheduler()`), ticked from the level thread. Use it for work that should follow a specific world's tick. See [07-levels-and-worlds.md](07-levels-and-worlds.md).

## Async tasks

Async work runs on the `AsyncPool` — a `ThreadPoolExecutor` with a fixed core of `ServerScheduler.WORKERS` (default **4**), an unbounded max, a 60 ms keep-alive, a `SynchronousQueue`, and **daemon** threads named `Nukkit Asynchronous Task Handler #N` (`AsyncPool.java:15`). Uncaught throwables are logged in `afterExecute` (`AsyncPool.java:24`).

`AsyncTask` gives you a two-phase lifecycle:

| Phase | Thread | Method |
|-------|--------|--------|
| Work | Async worker | `onRun()` — do the heavy/blocking work; store output with `setResult(...)`. |
| Completion | Main server thread | `onCompletion(Server server)` — safe to touch game state here. |

`AsyncTask.run()` calls `onRun()`, marks the task finished, and adds it to a static `FINISHED_LIST` (`AsyncTask.java:22`). On the next heartbeat, `AsyncTask.collectTask()` polls that queue and invokes each `onCompletion` on the main thread (`AsyncTask.java:80`). This is the correct pattern for "compute off-thread, then apply results on-thread": read a file / hit a database in `onRun`, then place blocks or message players in `onCompletion`.

## The `@ScheduleTask` annotation

Plugins can register scheduled tasks declaratively instead of calling the scheduler in `onEnable`. `@ScheduleTask` (`plugin/annotation/ScheduleTask.java`) is a source-retained annotation processed at compile time by `PluginAnnotationProcessor`.

```java
public @interface ScheduleTask {
    int delay()  default 0;   // ticks before first run (20 ticks = 1 s)
    int period() default 0;   // repeat period in ticks; 0 = run once
    boolean async() default false;
}
```

Place it on either:

- a **class** implementing `Runnable` (e.g. a subclass of `Task`) with an accessible no-arg constructor, or
- a **public static method** taking no parameters.

The processor generates a call in the plugin's enable path: `period > 0` maps to `scheduleDelayedRepeatingTask(plugin, runnable, delay, period, async)`, otherwise `scheduleDelayedTask(plugin, runnable, delay, async)` (`PluginAnnotationProcessor.java:314`). Because the task is scheduled with the owning `plugin`, it is cancelled automatically on disable. See [15-plugins.md](15-plugins.md) for the full annotation-processing story.

## Cancellation and gotchas

**Cancelling.** Use `scheduler.cancelTask(int taskId)`, `handler.cancel()`, or `task.cancel()`. Cancellation is cooperative: `cancel()` fires `Task.onCancel()` and flips the `cancelled` flag; the handler is only pulled from the maps on the next heartbeat (`ServerScheduler.java:383`). `cancelTask(Plugin)` cancels every task owned by that plugin, and `cancelAllTasks()` wipes everything.

**Auto-cancel on plugin disable.** `PluginManager.disablePlugin` calls `scheduler.cancelTask(plugin)` and cancels the plugin's tasks on every level scheduler (`PluginManager.java:575`). This only works for tasks scheduled with a non-null owning plugin — so always pass your plugin (or extend `PluginTask`). Tasks scheduled without an owner leak past disable.

**Thread-safety — the big one.** Async tasks run on pool threads with **no lock** on world state. Do **not** read or mutate blocks, entities, inventories, or players from `AsyncTask.onRun()` or any `asynchronous = true` task — the world model is not thread-safe. Do the unsafe part in `onCompletion` (or by scheduling a follow-up sync task). `ThreadStore` (`AsyncTask.getFromThreadStore`/`saveToThreadStore`) is provided for per-thread scratch state that must not cross threads.

**Exceptions are contained.** A throwing sync task is logged and skipped (`TaskHandler.run`); a throwing async task is logged by `AsyncPool.afterExecute`. Neither stops the server, but neither retries — handle your own error recovery.

## Example: a repeating task

Announce a message every 30 seconds (600 ticks), cancelling itself after a while, from a plugin:

```java
public class AnnounceTask extends PluginTask<MyPlugin> {
    private int runs = 0;

    public AnnounceTask(MyPlugin plugin) {
        super(plugin);
    }

    @Override
    public void onRun(int currentTick) {
        getOwner().getServer().broadcastMessage("Server has been up for a while!");
        if (++runs >= 10) {
            cancel(); // stops the repeat; fires onCancel()
        }
    }
}
```

```java
// in MyPlugin#onEnable — every 600 ticks (30 s), on the main thread:
getServer().getScheduler()
        .scheduleRepeatingTask(new AnnounceTask(this), 600);
```

Or, off-thread compute with a safe main-thread apply:

```java
getServer().getScheduler().scheduleAsyncTask(this, new AsyncTask() {
    @Override public void onRun() {
        setResult(loadStatsFromDisk());        // worker thread — no world access
    }
    @Override public void onCompletion(Server server) {
        applyStats((Stats) getResult());       // main thread — safe to touch game state
    }
});
```

The `NukkitRunnable` wrapper offers the same capabilities in Bukkit style: `new MyRunnable().runTaskTimer(plugin, delay, period)`.

## Related

- [02-architecture-overview.md](02-architecture-overview.md) — the main tick loop and `Server` singleton.
- [07-levels-and-worlds.md](07-levels-and-worlds.md) — per-level schedulers and world threading.
- [15-plugins.md](15-plugins.md) — `@ScheduleTask` and annotation-based registration.
- [16-events.md](16-events.md) — the other main plugin extension point; also main-thread only.

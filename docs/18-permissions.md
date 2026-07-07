# Permissions

PowerNukkitX uses the Bukkit-derived permission model inherited from Nukkit. A **permission** is a dot-namespaced string node (e.g. `nukkit.command.time`) with a *default* that decides who holds it when nobody has set it explicitly. Every command sender — players, the console, command blocks, `/execute` proxies — is a `Permissible` whose *effective permissions* are recomputed from op status, the registered default permissions, and any plugin-added attachments.

The whole system lives in `cn.nukkit.permission` (`src/main/java/cn/nukkit/permission/`) plus the registry side on `PluginManager` (`src/main/java/cn/nukkit/plugin/PluginManager.java`).

> Note: despite what some older docs and this task's scope imply, there is **no** `PermissionDefault` enum in this codebase. Defaults are the four string constants on `Permission` (see below).

## Core types

| Type | File | Role |
|------|------|------|
| `Permission` | `permission/Permission.java` | A named node: name, description, default value, and a `Map<String,Boolean>` of children. |
| `PermissionDefault` (constants) | `permission/Permission.java:17-22` | The four legal defaults: `"op"`, `"notop"`, `"true"`, `"false"`; `DEFAULT_PERMISSION` = `"op"`. |
| `ServerOperator` | `permission/ServerOperator.java` | `isOp()` / `setOp(boolean)` — the op contract. |
| `Permissible` | `permission/Permissible.java` | Extends `ServerOperator`; adds `hasPermission`, `isPermissionSet`, `addAttachment`, `getEffectivePermissions`, `recalculatePermissions`. |
| `PermissibleBase` | `permission/PermissibleBase.java` | The reusable engine that actually computes and caches permissions; command senders delegate to an instance of it. |
| `PermissionAttachment` | `permission/PermissionAttachment.java` | A plugin-owned, mutable set of `node → boolean` overrides bound to one permissible. |
| `PermissionAttachmentInfo` | `permission/PermissionAttachmentInfo.java` | One resolved entry in the effective map: which permissible, which node, source attachment (may be `null` for defaults), and the boolean value. |
| `DefaultPermissions` | `permission/DefaultPermissions.java` | Registers the built-in `nukkit.*` core permission tree at boot. |

### Permission defaults

The `default` controls the value returned when a permissible has *not* had the node set explicitly (`Permission.java:66-72`, resolved in `PermissibleBase.hasPermission`, `PermissibleBase.java:57-72`):

| Default constant | String | Granted to |
|------------------|--------|-----------|
| `DEFAULT_TRUE` | `true` | everyone |
| `DEFAULT_OP` | `op` | operators only (this is `DEFAULT_PERMISSION`, the fallback when no default is given) |
| `DEFAULT_NOT_OP` | `notop` | non-operators only |
| `DEFAULT_FALSE` | `false` | nobody |

`Permission.getByName` (`Permission.java:24-31`) normalizes aliases from config — `op`/`operator`/`admin` → `op`, `!op`/`notop` → `notop`, `true` → `true`, anything else → `false`.

## How a check resolves

`Permissible.hasPermission(String)` is delegated to `PermissibleBase.hasPermission` (`PermissibleBase.java:57-72`):

1. If the node is in the cached effective map (`isPermissionSet`), return that cached boolean directly.
2. Otherwise look the `Permission` up in the `PluginManager` registry and apply its default against the caller's op status.
3. If the node is not registered at all, fall back to `DEFAULT_PERMISSION` (`op`).

So an *unset, unregistered* node is granted only to ops. `Player.hasPermission` (`Player.java:1982-1985`) and `ConsoleCommandSender.hasPermission` (`ConsoleCommandSender.java:93-95`) both forward into a `PermissibleBase`; the console's `isOp()` returns `true` unconditionally, so it passes every `op`/`true` check.

### Op status

`isOp()`/`setOp()` come from `ServerOperator`. For players, op is stored server-side, not on the permissible: `Player.isOp()` reads `server.isOp(name)` (`Player.java:1954-1956`), and `Player.setOp` calls `Server.addOp`/`removeOp` (`Player.java:1958-1969`). `Server.isOp` consults the `operators` config (`Server.java:2762-2764`). Changing op via `Server.addOp`/`removeOp` calls `player.recalculatePermissions()` and re-syncs the client command list (`Server.java:2716-2738`). There is no numeric "op level" — op is a boolean; the four defaults are the only granularity.

## Effective permissions & recalculation

`PermissibleBase.recalculatePermissions()` (`PermissibleBase.java:117-134`) rebuilds the cached `Map<String,PermissionAttachmentInfo>` from scratch:

1. `clearPermissions()` — drop the cache and unsubscribe from all previously-tracked nodes.
2. Pull `PluginManager.getDefaultPermissions(isOp())` — the default nodes appropriate to the caller's op state — and add each (value `true`), then recurse into its children via `calculateChildPermissions`.
3. Apply every `PermissionAttachment`'s overrides on top (attachments win over defaults because they are applied last).

`calculateChildPermissions` (`PermissibleBase.java:147-160`) walks a permission's `children` map; a child mapped to `false` **inverts** the grant of *its* children (the `v ^ invert` at line 152), which is how a denied parent cascades. Every touched node is registered as a subscription so that a later change to that `Permission` re-triggers recalculation.

Recalculation is driven from the registry side too: `Permission.recalculatePermissibles()` (`Permission.java:93-101`) calls `PluginManager.recalculatePermissionDefaults` and then `recalculatePermissions()` on every subscribed permissible. `PluginManager.calculatePermissionDefault` (`PluginManager.java:387-397`) sorts a newly-registered permission into `defaultPerms` (non-op) and/or `defaultPermsOp` (op) by its default, then dirties the affected subscribers.

## Attachments (programmatic grants)

A plugin grants or revokes a node on a specific permissible with a `PermissionAttachment`:

- `Permissible.addAttachment(plugin[, name[, value]])` → `PermissibleBase.addAttachment` (`PermissibleBase.java:89-103`) creates the attachment, optionally sets one node, and recalculates. The plugin **must be enabled** or it throws `PluginException`.
- `PermissionAttachment.setPermission(node, boolean)` / `setPermissions(map)` / `unsetPermission(node)` mutate the override map and each call `permissible.recalculatePermissions()` (`PermissionAttachment.java:68-92`).
- `attachment.remove()` or `Permissible.removeAttachment(attachment)` detaches it and fires an optional `PermissionRemovedExecutor` callback (`PermissibleBase.java:105-115`).

Attachments are held in a `HashSet` per permissible and are the correct way for a permissions/ranks plugin to grant nodes at runtime — not `Permission.setDefault`, which changes the node globally for everyone.

## Declaring permissions

### In `plugin.yml`

`PluginDescription` parses a `permissions:` block via `Permission.loadPermissions` (`PluginDescription.java:161`, `Permission.java:120-194`). Each entry may carry `default`, `description`, and nested `children`:

```yaml
permissions:
  myplugin.*:
    description: Grants all MyPlugin commands
    default: op
    children:
      myplugin.fly: true
      myplugin.home: true
  myplugin.fly:
    description: Allows /fly
    default: false
```

When the plugin is enabled, `PluginManager.enablePlugin` registers every declared permission via `addPermission` (`PluginManager.java:464-469`); on disable they are removed (`PluginManager.java:579`).

### Programmatically

`PluginManager.addPermission(Permission)` (`PluginManager.java:352-361`) registers a node and slots it into the default maps. Build a `Permission` with any constructor (`Permission.java:41-60`) and add it; children/parents can be wired with `Permission.addParent` (`Permission.java:103-118`) or `DefaultPermissions.registerPermission(perm, parent)` (`DefaultPermissions.java:15-22`), which also adds the child link on the parent.

## Command integration

Commands gate execution on a permission string. `Command.testPermissionSilent` (`Command.java:319-332`) splits `getPermission()` on `;` and grants access if the sender holds **any** of the listed nodes; `testPermission` additionally sends the denial message (`Command.java:299-312`). Because `getDataForProtocol`/`syncAvailableCommands` filter on `testPermission`, a client only sees commands it can run — which is why op changes trigger a command resync. See [11-commands.md](11-commands.md) for defining commands and their `permission` field, and [15-plugins.md](15-plugins.md) for the `plugin.yml` `commands:` block.

## Built-in permissions

`DefaultPermissions.registerCorePermissions()` (`DefaultPermissions.java:24-126`), called during boot at `Server.java:1615`, registers the `nukkit.*` tree: `nukkit` (root) → `nukkit.broadcast.*`, `nukkit.command.*`, `nukkit.textcolor`, etc. Most command nodes default to `op`; user-facing ones (`nukkit.command.help`, `.list`, `.me`, `.tell`, `.version`, `.kill.self`, `nukkit.broadcast.user`) default to `true`. `Server.BROADCAST_CHANNEL_USERS` / `BROADCAST_CHANNEL_ADMINISTRATIVE` subscriptions are recomputed whenever a player's permissions change (`Player.java:2012-2027`).

## Example: register and check a permission

```java
public class MyPlugin extends PluginBase {
    @Override
    public void onEnable() {
        // Register a node defaulting to op-only (skip if declared in plugin.yml)
        Server.getInstance().getPluginManager()
              .addPermission(new Permission("myplugin.fly",
                      "Allows toggling flight", Permission.DEFAULT_OP));
    }

    public void onFlyCommand(Player player) {
        if (!player.hasPermission("myplugin.fly")) {
            player.sendMessage("You don't have permission to fly.");
            return;
        }
        // ... enable flight
    }

    /** Temporarily grant the node to one player for this session. */
    public PermissionAttachment grantFly(Player player) {
        PermissionAttachment attachment = player.addAttachment(this);
        attachment.setPermission("myplugin.fly", true); // recalculates immediately
        return attachment; // call attachment.remove() to revoke
    }
}
```

## Related

- [11-commands.md](11-commands.md) — command permission strings and `testPermission`.
- [15-plugins.md](15-plugins.md) — `plugin.yml`, `PluginBase`, and the `PluginManager`.
- [10-player-lifecycle.md](10-player-lifecycle.md) — `Player` as a `Permissible` and op syncing.
- [16-events.md](16-events.md) — reacting to permission-relevant lifecycle events.
- [19-configuration.md](19-configuration.md) — the `operators` and whitelist config files.

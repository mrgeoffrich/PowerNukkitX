# Forms and Dialogs

Server-driven UI is how a plugin pushes a menu, prompt, or NPC conversation to a Bedrock client and reads what the player picked. There are three independent subsystems, each with its own packet and its own response event:

| Subsystem | Package | Sent via | Response packet | Response event |
| --- | --- | --- | --- | --- |
| **Forms** (menu / yes-no / questionnaire) | `cn.nukkit.form` | `ModalFormRequestPacket` | `ModalFormResponsePacket` | `PlayerFormRespondedEvent` |
| **NPC dialogs** (the vanilla NPC "talk" window) | `cn.nukkit.dialog` | `NpcDialoguePacket` | `NpcRequestPacket` | `PlayerDialogRespondedEvent` |
| **Data-driven UI** (custom screen JSON, reactive) | `cn.nukkit.ddui` | `ClientboundDataDrivenUIShowScreenPacket` + `ClientboundDataStorePacket` | (DDUI store update packets) | — |

The form API is the fluent one under `form/window/` (`Form`, `SimpleForm`, `ModalForm`, `CustomForm`) — **not** the old Nukkit `FormWindowSimple`/`FormWindowModal` classes, which no longer exist here. See [10-player-lifecycle.md](10-player-lifecycle.md) for `Player`, [16-events.md](16-events.md) for the event system, and [09-network-and-protocol.md](09-network-and-protocol.md) for packet flow.

## Forms

A form is a JSON blob the client renders as a window. The base class is `cn.nukkit.form.window.Form<T extends Response>` (`src/main/java/cn/nukkit/form/window/Form.java:25`). It holds a `title`, a set of `viewers`, a free-form `meta` map for correlation, and three callbacks: `onClose` (`Consumer<Player>`), `onSubmit` (`BiConsumer<Player, T>`), and `onCancel` (`BiConsumer<Player, ModalFormCancelReason>`). Subclasses implement `windowType()`, `toJson()`, and `respond(...)`.

### The three window types

| Class | `windowType()` | Response type | Purpose |
| --- | --- | --- | --- |
| `SimpleForm` | `"form"` | `SimpleResponse` | Title + content text + a vertical list of clickable buttons |
| `ModalForm` | `"modal"` | `ModalResponse` | Title + content + exactly two buttons (yes/no) |
| `CustomForm` | `"custom_form"` | `CustomResponse` | Title + a stack of input controls, one submit button |

- `SimpleForm` (`src/main/java/cn/nukkit/form/window/SimpleForm.java`): buttons are added with `addButton(text[, image][, callback])`; each `ElementButton` can carry a per-button `Consumer<Player>` callback that fires on click. Non-interactive `header`/`label`/`divider` elements can be interleaved. Elements are stored in insertion order in an `Object2ObjectArrayMap`.
- `ModalForm` (`src/main/java/cn/nukkit/form/window/ModalForm.java`): set button captions with `text(yes, no)` or `yes(text, cb)` / `no(text, cb)`; convenience callbacks `onYes`/`onNo` fire based on the boolean. Serializes to `button1`/`button2`.
- `CustomForm` (`src/main/java/cn/nukkit/form/window/CustomForm.java`): `addInput`, `addDropdown`, `addSlider`, `addStepSlider`, `addToggle`, `addLabel` (plus header/divider). Responses come back positionally by element index.

### Form elements

Elements extend `cn.nukkit.form.element.Element` and serialize themselves via `toJson()`. Simple-form elements implement `ElementSimple`; custom-form controls implement `ElementCustom`; label/header/divider implement both.

| Element | Class | Used in | JSON `type` | Response value |
| --- | --- | --- | --- | --- |
| Button | `element/simple/ElementButton` | Simple | `button` | button index → `SimpleResponse` |
| Button image | `element/simple/ButtonImage` | Simple | (nested `image`) | `PATH` (resource pack) or `URL` |
| Label | `element/ElementLabel` | Simple + Custom | `label` | static text, `hasResponse()==false` |
| Header | `element/ElementHeader` | Simple + Custom | `header` | static text |
| Divider | `element/ElementDivider` | Simple + Custom | `divider` | static text |
| Input | `element/custom/ElementInput` | Custom | `input` | `String` |
| Dropdown | `element/custom/ElementDropdown` | Custom | `dropdown` | `ElementResponse` (index + text) |
| Slider | `element/custom/ElementSlider` | Custom | `slider` | `float` |
| Step slider | `element/custom/ElementStepSlider` | Custom | `step_slider` | `ElementResponse` (index + text) |
| Toggle | `element/custom/ElementToggle` | Custom | `toggle` | `boolean` |

`ElementSlider.toJson()` validates `min < max` and that `default` is in range (`ElementSlider.java:83`); dropdown/step-slider validate that the default index is within the option list.

### Showing a form and window IDs

Prefer `form.send(player)` over calling `Player` directly — `Form.send` registers the player as a viewer and delegates to `Player.sendForm` (`Form.java:116`). `Player.sendForm(Form)` assigns the next window id from a counter and builds a `ModalFormRequestPacket` (`src/main/java/cn/nukkit/Player.java:4612`):

- Each open form is tracked in `player.formWindows` (a `Map<Integer, Form<?>>`, `Player.java:271`). More than 10 concurrently open forms kicks the player (`Player.java:4625`).
- `form.send(player, id)` lets you pick the id explicitly. `form.sendUpdate(player)` re-pushes the JSON to an already-open form by (ab)using `ServerSettingsResponsePacket` (`Player.java:4644`) — not recommended for scrolling content.
- `Player.addServerSettings(Form)` registers a form as a page in the client's *Settings* screen instead of opening it immediately (`Player.java:4716`); those respond via `PlayerSettingsRespondedEvent`, and a `CustomForm`'s answers are written back as the elements' new defaults.

### Response flow

When the client submits or closes, the client sends `ModalFormResponsePacket`, handled by `ModalFormResponseHandler` (`src/main/java/cn/nukkit/network/process/handler/ModalFormResponseHandler.java`):

1. Rate-limited (`tryFormResponse`); abuse raises `PlayerHackDetectedEvent` with `HackType.MODAL_SPAM` (`ModalFormResponseHandler.java:40`). A JSON response over 1024 chars closes the connection.
2. The form is looked up and **removed** from `formWindows` by `formID` (`ModalFormResponseHandler.java:61`).
3. `window.respond(player, formData, cancelReason)` parses the raw JSON, fires the matching per-element/per-button callbacks and the `onSubmit`/`onClose`/`onCancel` consumer, and returns a `Response` (or `null` if closed/cancelled).
4. A `PlayerFormRespondedEvent` (`src/main/java/cn/nukkit/event/player/PlayerFormRespondedEvent.java`) is fired with the `formID`, the `Form`, and the `Response` (nullable — null means the player closed the window).

How each `respond` decodes `formData`:

- `SimpleForm.respond` (`SimpleForm.java:183`): `formData` is the clicked button ordinal; produces `SimpleResponse(buttonId, button)`.
- `ModalForm.respond` (`ModalForm.java:127`): `formData` is `"true"`/`"false"`; produces `ModalResponse(0/1, yes)`.
- `CustomForm.respond` (`CustomForm.java:199`): `formData` is a JSON array, one entry per element in order; each is decoded to its typed value and stored in `CustomResponse` keyed by index.

### Reading a `CustomResponse`

`CustomResponse` (`src/main/java/cn/nukkit/form/response/CustomResponse.java`) exposes typed getters keyed by the element's **insertion index** (labels/headers/dividers still occupy an index):

```java
String  name    = response.getInputResponse(0);
boolean agree   = response.getToggleResponse(1);
float   volume  = response.getSliderResponse(2);
ElementResponse choice = response.getDropdownResponse(3); // choice.elementId(), choice.elementText()
```

## NPC dialogs

An NPC dialog is the vanilla "talk to villager/NPC" window — a portrait, title, body text, and a row of command-style buttons. It is a different protocol path from forms: it is bound to a real entity and driven by `NpcDialoguePacket`/`NpcRequestPacket`, not `ModalForm*`.

`cn.nukkit.dialog.window.FormWindowDialog` (`src/main/java/cn/nukkit/dialog/window/FormWindowDialog.java`) is the dialog. Key differences from a `Form`:

- It **must** bind to an `Entity` (`bindEntity`, non-null — constructor throws otherwise, `FormWindowDialog.java:60`). Showing it sets NPC actor-data on that entity (`ActorDataTypes.HAS_NPC`, `NPC_DATA`, `ACTIONS`, `INTERACT_TEXT`) — see `Player.showDialogWindow` (`Player.java:4685`).
- It carries a `sceneName` used as the identifier for tracking open dialogs, plus a big default `skinData` JSON controlling the portrait.
- Buttons are `ElementDialogButton` (`src/main/java/cn/nukkit/dialog/element/ElementDialogButton.java`), added with `addButton(text)` / `addButton(button)`. Each button has a `Mode` (`BUTTON_MODE`, `ON_EXIT`, `ON_ENTER`), a list of command lines derived from the button text, and an optional `nextDialog` to chain into another dialog.
- Handlers are registered per-dialog with `addHandler(FormDialogHandler)` (a `(Player, FormResponseDialog)` callback; `FormDialogHandler.withoutPlayer(...)` ignores the player).

Show it with `dialog.send(player)` or `player.showDialogWindow(dialog[, book])`. The `book` flag controls whether the `sceneName` is tracked/renewed so the same dialog can be reopened (`Player.java:4685`).

### Dialog response flow

The client replies with `NpcRequestPacket`, handled by `NpcRequestHandler` (`src/main/java/cn/nukkit/network/process/handler/NpcRequestHandler.java`):

1. If the packet has no scene name and the target entity is an `EntityNpc`, its own `getDialog()` is used; otherwise the dialog is looked up by `sceneName` in the player's `dialogWindows` cache.
2. A `FormResponseDialog` is built from the packet (`src/main/java/cn/nukkit/dialog/response/FormResponseDialog.java`): it resolves `clickedButton` from `getActionIndex()` (null if out of range), plus `sceneName`, `requestType` (`NpcRequestPacket.RequestType`), and raw `actions` data.
3. Every registered `FormDialogHandler` runs, then `PlayerDialogRespondedEvent` (`src/main/java/cn/nukkit/event/player/PlayerDialogRespondedEvent.java`) fires.
4. On `EXECUTE_ACTION` with a clicked button, the server sends an `NpcDialoguePacket` with `Action.CLOSE` so the client can dismiss the window, and if the button has a `nextDialog`, it is sent (`NpcRequestHandler.java:63`). Dialogs are only evicted from the cache on `EXECUTE_CLOSING_COMMANDS`.

## Data-driven UI (`ddui`)

`cn.nukkit.ddui` is a newer, experimental system (`@since 06/03/2026`) for Bedrock's **data-driven UI** screens: instead of the fixed form JSON schema, the server ships a screen identifier plus a reactive data store, and can push live updates to individual fields while the screen stays open.

Core pieces:

| Class | Role |
| --- | --- |
| `DataDrivenScreen` (`ddui/DataDrivenScreen.java`) | Abstract base; holds a `LayoutElement`, assigns a per-player `formId`, tracks viewers, and sends `ClientboundDataStorePacket` + `ClientboundDataDrivenUIShowScreenPacket` on `show(player)` |
| `CustomForm` (`ddui/CustomForm.java`) | Concrete screen (`minecraft:custom_form`) with a fluent builder: `title`, `button`, `textField`, `slider`, `toggle`, `dropdown`, `label`, `header`, `spacer`, `closeButton` |
| `Observable<T>` (`ddui/Observable.java`) | Reactive value holder; `setValue` notifies subscribers and dispatches a `DataStoreUpdate` packet to every viewer of the owning screen so a field updates live |
| `element/*Element` + `element/options/*Options` | Widget definitions (`ButtonElement`, `TextFieldElement`, `SliderElement`, `DropdownElement`, `ToggleElement`, `LabelElement`, `HeaderElement`, `SpacerElement`, `CloseButtonElement`) with builder-style option records |
| `properties/*Property` | Typed nodes (`StringProperty`, `LongProperty`, `BooleanProperty`, `ObjectProperty`) forming the DataStore tree that serializes to the client |

Unlike a `Form`, DDUI widgets bind to `Observable`s: mutating an observable server-side re-renders just that field on the client without resending the whole screen. `DataDrivenScreen` keeps a static per-player registry of open screens (`getActiveScreen`, `getScreenByFormId`). This package depends on newer protocol packets and should be treated as advanced/unstable relative to the classic form API.

## Example: show a form and handle the response

```java
// A SimpleForm with per-button callbacks — no event listener needed.
new SimpleForm("Main Menu", "Choose an action")
    .addButton("Teleport to spawn", p -> p.teleport(p.getLevel().getSpawnLocation()))
    .addButton("Heal", p -> p.setHealth(p.getMaxHealth()))
    .onClose(p -> p.sendMessage("Menu closed"))
    .send(player);

// A CustomForm read via the onSubmit callback.
new CustomForm("Settings")
    .addInput("Nickname", "type here")
    .addToggle("Enable PvP", false)
    .addSlider("Render distance", 4, 32, 1, 12)
    .onSubmit((p, response) -> {
        String nick     = response.getInputResponse(0);
        boolean pvp     = response.getToggleResponse(1);
        float distance  = response.getSliderResponse(2);
        p.sendMessage("Saved: " + nick + " pvp=" + pvp + " dist=" + distance);
    })
    .onClose(p -> p.sendMessage("No changes made"))
    .send(player);
```

Alternatively, handle all forms centrally with an event listener (useful when you stored a correlation key via `form.putMeta(...)`):

```java
@EventHandler
public void onFormResponse(PlayerFormRespondedEvent event) {
    if (!(event.getWindow() instanceof CustomForm form)) return;
    if (!"settings".equals(form.getMeta("id"))) return;      // correlation key set via putMeta
    CustomResponse response = (CustomResponse) event.getResponse();
    if (response == null) return;                            // player closed the window
    // ... read response by index ...
}
```

Both approaches receive the same data; the per-form callbacks run *before* `PlayerFormRespondedEvent` is fired (`ModalFormResponseHandler.java:63`).

## Related

- [10-player-lifecycle.md](10-player-lifecycle.md) — `Player`, `sendForm`, `showDialogWindow`, window-id tracking
- [16-events.md](16-events.md) — `PlayerFormRespondedEvent`, `PlayerDialogRespondedEvent`, `@EventHandler`
- [09-network-and-protocol.md](09-network-and-protocol.md) — the request/response packets behind each subsystem
- [06-entities.md](06-entities.md) — `EntityNpc` and entity binding for dialogs
- [15-plugins.md](15-plugins.md) — registering listeners and building plugin features
- [20-nbt.md](20-nbt.md) — actor-data serialization used by NPC dialogs

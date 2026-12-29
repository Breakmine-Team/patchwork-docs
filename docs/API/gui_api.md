# GUIs

Minimum Patchwork: [|octicons-history-24||v1.2.0|]

??? info "Under Development"

    Both Patchwork and its documentation are currently under active development.
    
    As new updates are introduced to Patchwork, these pages will be updated to match. Please expect occasional issues, incomplete sections, or temporary inconsistencies as the software and reference materials evolve alongside each other.

Patchwork gives mods two GUI systems: **custom screens** of your own, and **hooks/patches** that extend any built-in or mod GUI.

## GUI files

Place screen classes in your mod's `gui/` folder:

```js
// gui/GuiMyPanel.js
export default class GuiMyPanel extends GuiScreen {
    static GUI_ID = "my_panel";   // optional; falls back to the class name

    init() {
        super.init();
        const centerX = this.width / 2;
        this.buttonList.push(new GuiButton("Click me", centerX - 50, 40, 100, 20, () => {
            ModAPI.log("Clicked!");
        }));
    }

    drawScreen(stack, mouseX, mouseY, partialTicks) {
        this.drawDefaultBackground(stack);
        this.drawCenteredString(stack, "My Panel", this.width / 2, 20, 0xFFFFFF);
        super.drawScreen(stack, mouseX, mouseY, partialTicks);  // renders the buttons
    }
}
```

The screen ID comes from static `id` / `GUI_ID`, else from the class name (`GuiMyPanel` -> `my_panel`), and is registered under your mod's namespace: `my_mod:my_panel`.

After `setup(minecraft, width, height)` has run (before `init()`), screens have `width` / `height` set and collect interactive widgets in `this.buttonList`. From the `Gui` base class you get `drawCenteredString`, `drawString`, `drawRect`, `drawOutlineRect`, `drawTexture` and `getTexture(id)`; the widget set (`GuiButton`, `GuiTextField`, `GuiTooltip`, `GuiSliderButton`, `GuiSwitchButton`, `GuiStringButton`, `GuiListButton`, `GuiPlayerPreview`) plus `GuiContainer`, `Container`, `Slot`, `InventoryBasic`, `ItemStack`, `BlockRegistry`, `THREE`, `Sound`, `AuthLib` and `ModAPI` are all available as dependencies. `GuiButton` is constructed as `new GuiButton(label, x, y, width, height, callback)` and supports `setTooltip(...)` and `setEnabled(...)`.

## Opening GUIs

```js
ModAPI.openGui("my_mod:my_panel");   // mod GUIs need the FULL namespaced ID
ModAPI.openGui("main_menu");        // built-in screens use their plain id
ModAPI.openScreen(new OtherScreen()); // open a class/instance directly
ModAPI.closeGui();
```

`openGui(id, ...args)` accepts mod-registered or built-in screen IDs (any GUI the game ships with, e.g. `mods`, `options`, `container_creative`) and forwards extra constructor arguments; unknown built-in IDs load lazily and resolve asynchronously.

!!! note
    Only `registerGuiHook` / `patchGui` resolve short IDs against your mod's namespace. `openGui` and `getGui` work on normalized global IDs, so always pass `"<modId>:<gui_id>"` for your own screens.

### `Descriptor registerGui(id, GuiClass, options = {})`
Registers a screen class at runtime under the namespaced ID. Returns the descriptor `{ id, GuiClass, modId, modName }`.

### `bool unregisterGui(id)` / `Descriptor|null getGui(id)`
Removes or looks up a registered screen.

## GUI hooks

`attachGuiHooks` instruments every screen with lifecycle phases. Subscribe with `registerGuiHook(screenId, phase, handler, options)` (alias `onGui`):

```js
ModAPI.onGui("*", "afterDraw", (event) => {
    event.stack;        // canvas 2D context
    event.mouseX; event.mouseY; event.partialTicks;
    event.screen; event.screenId;
});

ModAPI.onGui("main_menu", "beforeMouseClick", (event) => {
    if (event.mouseY < 20) return false; // cancels the click
});
```

Available phases (all get an event object with `screen`, `screenId`, `minecraft` plus phase-specific fields):

| Phase | Fired when | Event fields | Cancelable |
| ----- | ---------- | ------------ | ---------- |
| `init` | after `setup()` | | no |
| `beforeDraw` / `afterDraw` | around `drawScreen` | `stack`, `mouseX`, `mouseY`, `partialTicks` | no |
| `beforeTick` / `afterTick` | around `updateScreen` | | no |
| `beforeMouseClick` / `afterMouseClick` | around `mouseClicked` | `mouseX`, `mouseY`, `button` | **yes** |
| `beforeMouseRelease` / `afterMouseRelease` | around `mouseReleased` | `mouseX`, `mouseY`, `button` | no |
| `beforeMouseDrag` / `afterMouseDrag` | around `mouseDragged` | `mouseX`, `mouseY`, `button` | no |
| `beforeKey` / `afterKey` | around `keyTyped` | `key`, `character` | **yes** |
| `beforeKeyRelease` / `afterKeyRelease` | around `keyReleased` | `key` | no |
| `beforeScroll` / `afterScroll` | around `onScroll` | `mouseX`, `mouseY`, `amount` | **yes** |
| `close` | after `onClose` | | no |

- `screenId` may be a registered/built-in ID, or `"*"` for every screen. Short IDs are resolved against your mod's namespace first.
- Returning `false` from a cancelable phase handler cancels the original call.
- `options.priority` orders handlers (higher runs first).
- Hooks are per-mod and removed automatically when the mod unloads.

## Patching GUIs

`patchGui(screenId, patch)` rewrites a screen class in place — methods, properties and one-line phase shortcuts. All changes are recorded per mod and reverted on unload:

```js
ModAPI.patchGui("mods", {
    onOpen: (event) => ModAPI.log("Mods screen opened"),

    methods: {
        // replace a method entirely
        updateScreen() { /* custom tick */ },

        // or wrap it
        drawScreen: {
            before(args) { /* runs before the original */ },
            around(original, ...args) { return original(); },
            after(result, args) { /* runs after; may return a new result */ }
        }
    },

    properties: {
        someFlag: true
    }
});
```

Rules:

- A specific screen ID is required (`"*"` is not allowed for method patches).
- Phase keys (`beforeDraw`, `afterKey`, `onOpen`, `onClose`, ...) registered as functions become GUI hooks.
- `methods` entries accept a replacement function or `{ before, around, after }` wrapper objects.
- `properties` sets prototype defaults (non-function values only).
- Patching a built-in screen registers it lazily first, so patches survive even if the screen was never opened.

## Lifecycle

Registered GUIs, GUI hooks and GUI patches are all tracked per mod: when a mod is disabled, reloaded or uninstalled, its screens are unregistered, its hooks removed and its patches reverted automatically.

!!! tip
    `gui_textures/*.png` from your mod are exposed as `gui/<modId>/<name>` resources — load them in a screen with `this.getTexture("gui/<modId>/<name>")`.
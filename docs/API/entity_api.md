# Entities

Minimum Patchwork: [|octicons-history-24||v1.2.0|]

??? info "Under Development"

    Both Patchwork and its documentation are currently under active development.
    
    As new updates are introduced to Patchwork, these pages will be updated to match. Please expect occasional issues, incomplete sections, or temporary inconsistencies as the software and reference materials evolve alongside each other.

Patchwork lets mods add fully custom **entities** to the world, with optional custom renderers, spawn support and automatic cleanup.

## Entity files

Place one entity class per `.js` file in your mod's `entities/` folder:

```text
my_mod/
├── entities/
│   ├── EntityRobot.js
│   └── EntityRobotBoss.js
└── entity_renderers/        (or renderers/)
    └── EntityRobotRenderer.js
```

The entity ID comes from the class's static `id` / `ENTITY_ID` if defined, otherwise from the class name: a leading `Entity` prefix and trailing `Entity` / `Renderer` suffixes are stripped and the rest is lowercased with underscores (`EntityRobot` in mod `my_mod` becomes `my_mod:robot`).

```js
// entities/EntityRobot.js
export default class EntityRobot extends EntityLiving {
    static ENTITY_ID = "robot";

    constructor(minecraft, world, entityId, x = 0, y = 0, z = 0) {
        super(minecraft, world, entityId);
        this.width = 0.6;    // bounding box size
        this.height = 1.2;
        this.health = 40;
        this.setPosition(x, y, z);
    }

    onLivingUpdate() {
        super.onLivingUpdate();  // physics / limb updates from EntityLiving
        // your per-tick behaviour here
    }
}
```

Classes receive a rich dependency set, including `Entity`, `EntityLiving`, `WanderingAnimalEntity`, `EntityRenderer`, `CustomEntityRenderer`, `ModelBase`, `ModelRenderer`, `Tessellator`, `BoundingBox`, `ItemStack`, `MathHelper`, `THREE`, `Sound`, `AuthLib`, `ItemSpawnEgg` and `ModAPI`.

!!! warning "Every entity needs a renderer"
    When an entity is added to the world, the render manager instantiates a renderer for it and **throws if none is registered**. Always ship a renderer for every entity you register — extending `CustomEntityRenderer` is the quickest way to get a working, textured box model.

## Renderers

A renderer class in `entity_renderers/` (or `renderers/`) is paired with its entity automatically when the normalized names match — or when the renderer defines a static `entity` / `entityId` string pointing at the entity:

```js
// entity_renderers/EntityRobotRenderer.js
export default class EntityRobotRenderer extends CustomEntityRenderer {
    static entity = "robot"; // pairs with my_mod:robot
}
```

`CustomEntityRenderer` ships a ready-made box model out of the box, so a subclass with an empty body is already visible in the world. Override its model methods (from `ModelBase` / `ModelRenderer`) when you need custom geometry.

Renderers are pushed into the world's entity render manager on registration and removed again when the mod unloads.

## Spawning & lookup

From `ModLoad.js` (or anywhere you have `ModAPI`):

```js
const robot = ModAPI.spawnEntity("robot", x, y, z, {
    yaw: 0,
    pitch: 0,
    health: 20,
    properties: { friendly: true },   // copied onto the instance
    metaData: { Skin: "blue" }        // merged into entity.metaData if present
});
```

`spawnEntity` resolves the ID against your mod's namespace, instantiates the entity (setting position, rotation, health and properties), and adds it to the world. It returns the entity instance, or `null` when the ID is unknown or the world is not loaded.

- `getEntity(id)` — looks up the registered entity **descriptor** (`{ id, EntityClass, RendererClass, modId, options }`); `getEntityClass(id)` returns just the class.

## Registering from code

### `Descriptor registerEntity(id, EntityClass, RendererClass = null, options = {})`
Registers an entity at runtime. `id` may be a local name (namespaced automatically) or already namespaced. Registering an existing ID updates it. Alias of `EntityRegistry.register` with your mod's ID attached.

### `bool unregisterEntity(id)`
Unregisters an entity and removes its renderer from the render manager.

### `bool registerEntityRenderer(entity, renderer)`
Attaches a renderer to an already-registered entity (by ID or class).

## EntityRegistry

The underlying static registry, also usable directly:

| Method | Description |
| ------ | ----------- |
| `register(id, EntityClass, RendererClass, options)` | Register or update an entity. |
| `get(id, modId)` / `getByClass(EntityClass)` | Look up a descriptor. |
| `has(id)` | Membership check. |
| `unregister(id)` / `unregisterMod(modId)` | Remove one entity, or every entity of a mod. |
| `getAll()` | All descriptors. |
| `create(id, minecraft, world, x, y, z, options)` | Instantiate without adding to the world. |

## Lifecycle

Entities and renderers registered by a mod are tracked per mod: disabling, reloading or uninstalling the mod unregisters them and detaches their renderers automatically.

!!! note "Server-side"
    The dedicated server exposes a matching `ModAPI.registerEntity(id, options)` for declaring server-side entity types. Client-side spawn/render behavior lives in the systems described above.
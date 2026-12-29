# Mixins

Minimum Patchwork: [|octicons-history-24||v1.2.0|]

??? info "Under Development"

    Both Patchwork and its documentation are currently under active development.
    
    As new updates are introduced to Patchwork, these pages will be updated to match. Please expect occasional issues, incomplete sections, or temporary inconsistencies as the software and reference materials evolve alongside each other.

**Registry mixins** let a mod extend the behaviour of *existing* block and item classes — adding methods, overriding defaults or tagging instances — without replacing the classes outright like [file patches](patching_api.md) do.

Each mod gets two scoped mixin APIs, also exposed globally as `BlockMixin` and `ItemMixin`:

- `ModAPI.BlockMixin`
- `ModAPI.ItemMixin`

## Mixin files

Files in a mod's `mixins/` folder are evaluated with `BlockMixin`, `ItemMixin`, `BlockRegistry`, `ModAPI`, `THREE`, `Sound` and `AuthLib` in scope and instantiated on load:

```text
my_mod/
└── mixins/
    └── MyBlockMixins.js
```

## API shape

The mixin API wraps the pending mixin queue for the mod; mixins are applied to registered classes when the mod finishes loading (and re-applied after server mod swaps):

```js
// mixins/MyBlockMixins.js
export default class MyBlockMixins {
    constructor() {
        // Exact shape depends on the RegistryMixinManager version in your
        // build; inspect it at runtime:
        ModAPI.log('BlockMixin keys:', Object.keys(BlockMixin));
    }
}
```

Mixins are per-mod: when the mod is disabled or uninstalled, its mixins are released from every class they touched, alongside commands, hooks, keybinds, entities, GUIs and file patches.

!!! note
    This page documents the system's role in the loader; consult `src/js/net/minecraft/mod/RegistryMixin.js` in the game source for the exact current method set — the API is still settling.
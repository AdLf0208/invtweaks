# Inventory HUD Tweaks — carried content

This is a **code-only** mod: the upstream jar ships no blocks, items, models, textures, lang,
recipes, loot tables or worldgen data of its own, so this package carries no `assets/` or `data/`
tree. Since the SDK format the package root is the mod root:

| Path | What |
|---|---|
| `horizon-mod.toml` | the manifest and identity: id, version, api, side, capabilities, licence, `[native]` pin |
| `Cargo.toml` | one crate; its only dependency is `horizon-mod-api` from the fetched SDK |
| `src/lib.rs` | the one `impl Hooks`: `register_commands` and `player_command` (sort, throw, quick-stack, container sort, `/LOCKED`/`/FROZEN`/`/CONTAINER`/`/OTHER` rules), with the game adapters |
| `src/runtime.rs` | the pure rules (item-id assignment, condensing, quick-stack, container sort and range, slot rules, grid-spec parsing and the `/OTHER` fallback order) and their tests |
| `LICENSE`, `LICENSE-NOTICE.md` | the Apache-2.0 licence and upstream credit |
| `tools/e2e.sh` | the in-game harness (`FAMILY=sort|throw|quickstack|sortcontainer|container-override|config-rules|frozen-rules|other-fallback`, each with a control and an inverted `SELFTEST`) |

Everything the mod adds to the game is behaviour; there is no content inventory beyond the code.

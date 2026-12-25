# invtweaks — Inventory HUD Tweaks (port, 0.1.10 tree; 0.1.10 package delivered)

Skills: superpowers/using-superpowers, brainstorming, writing-plans, test-driven-development, systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices, rust-port

- **Class / tier:** `client-ui` / `client` (ledger, source-map row). Approach from
  `horizon/docs/modpacks.md`: the tier's `inventory-read` surface, reached through
  server-side `PlayerRef`/`MenuRef` handles and proven with a ctl-readable value.
- **Pin:** `0a875da91dbb0fdcb7ba8c42c11341aa229af51a` + mixins
  `e59da9094f0c2fdda6c627fe9eff22dec6a906f0`, game 26.3, `api = "0.2"`.
- **Licence:** Apache-2.0, rank 0. Read from the jar's own `META-INF/neoforge.mods.toml`
  (`license="Apache License, Version 2.0"`); cache
  `ports/_shared/licence-cache/invtweaks-1.21.1-1.3.2.jar`, rank-0 row in
  `ports/_shared/licence-precheck-notes.md`. Upstream:
  <https://github.com/JDKDigital/InvTweaksRefoxed>, analysed at
  `e441747c289b46376980f03f3858a5269c1397ad` (clone recorded, then removed after the
  findings below; the jar is kept as evidence).
- **Upstream credit:** LobsterJonn (current maintainer), MutantGumdrop, Yuitakaa,
  StanleyMines, Landmaster (original author), JimeoWan, Kobata (`README.md`,
  `LICENSE-NOTICE.md`, manifest `authors`).
- **Versions:** 0.1.0 (sort), 0.1.1 (throw-all), 0.1.2 (quick-stack), 0.1.3
  (external / under-cursor container sort) and 0.1.4 (condensing equal stacks) are
  **held unpublished** — the upstream registry API returned 404, so no version was
  appended. 0.1.5 added per-world `/LOCKED` slot rules. This slice is an **Update to
  0.1.6** (`/FROZEN` slot rules); 0.1.5 is held and **no registry/PR API call** was
  made in this job.

## Jar inventory (the artefact wins)

`invtweaks-1.21.1-1.4.0.jar` — 102,283 B, 57 entries (cached filename is older).
No blocks, items, recipes, loot tables or models: this is pure client
inventory-management code.

| Family (jar classes) | What it does |
|---|---|
| `Sorting`, `ClientSortOrder`, `SortOrder`, `PacketSortInv`, `PacketSortOrdered` | sort the player inventory / an external container; three order modes (CREATIVE default, NAME, MOD) |
| `QuickStack`, `PacketQuickStack`, `InvTweaksButtonQuickStack` | move matching (or all) stacks between player inventory and an open container |
| `ThrowAll` | Ctrl+Shift+drop a stack to throw every stack of that item in the same inventory |
| `KeyMappings`, `ClientEvents`, `ModEvents` | three keybinds (sort player / external / under cursor), auto-refill, quick-view |
| `InvTweaksButton`, `InvTweaksButtonSort`, `gui/` | sort/quick-stack buttons drawn on inventory GUIs |
| `config/` (`InvTweaksConfig`, `Ruleset`, `Category`, `ContOverride`) | categories, slot rules (`D /LOCKED`, `A1-C9 /OTHER`), per-container overrides |
| `jei/InvTweaksJEI` | JEI plugin |
| `assets/invtweaks/lang/*.json` (6), `textures/gui/button_sprites.png`, `logo.png` | translations + GUI button sprites (no gameplay data) |

The jar's `Sorting.playerSortServer` condenses the player's non-empty main stacks
before ordering them — the gap this slice closes.

## Binding client gate — resolved, not blocked

- **Sort (0.1.0):** `player_inventory_slots` (`host/players.rs:379-387`, server only) and
  `player_set_inventory_slot` (`:1172-1191`) give parsed slot numbers that
  `ctl inventory` also reports. Slot order is the oracle.
- **Throw-all (0.1.1):** measured **gate PASS**, not `blocked(no-drop-stack-hook)`.
  Exact stamped symbols in `ports/_shared/sdk/0a875da/surface.json`
  (transcript: `ports/_shared/evidence/invtweaks/throw-gate.log`):
  - `handle:PlayerRef::drop_stack` — takes the caller's stack as an explicit argument,
    so the held-stack drop context is not needed; `Ok(Some(stack))` returns a refused
    toss to its slot.
  - `handle:PlayerRef::inventory_slots` / `set_inventory_slot`,
    `hook:register_commands` / `player_command` / `run_mod_command` (ctl chat route).
- **Quick-stack (0.1.2):** measured **gate PASS**, not `blocked(no-menu-slot-view)`.
  Full grep transcript: `ports/_shared/evidence/invtweaks/quickstack-gate.log`. The
  exact stamped symbols in `ports/_shared/sdk/0a875da/surface.json` are:
  - **server reads** — `handle:MenuRef::slot` (`fn slot(self, &dyn Host, usize) ->
    Option<Option<ItemStack>>`, side both), `handle:MenuRef::slot_count`,
    `handle:MenuRef::slot_backing` (`MenuSlotBacking::{Player, BlockEntity, Entity,
    CraftGrid, CraftResult, Place, …}`), `handle:MenuRef::slot_holds`,
    `handle:MenuRef::slot_gives`, `handle:PlayerRef::container_menu` (`Option<MenuRef>`,
    side both).
  - **server writes** — `type:ItemPlace.MenuSlot` with `handle:ItemPlace::stack`,
    `handle:ItemPlace::insert`, `handle:ItemPlace::extract`, `handle:ItemPlace::exchange`,
    inside `method:HostTransaction::transaction`. `ItemPlace::MenuSlot::moved_at`
    (`crates/horizon-mod-vocab/src/block/item_place.rs:718-749`) resolves
    `menu.slot_backing` to a vanilla chest's `ITEMS` handler and journals the write;
    the client is sent the changed slot at the next container sync.
  - **reachability** — `hook:run_mod_command` (`source`, side server, contract cancel)
    swaps the acting player's state in, so `PlayerRef::container_menu` resolves the
    player who typed `/invtweaks quickstack` through `ctl chat`.
  The menu's own player-inventory slots are skipped by backing kind, so a stack is
  never moved into the slot it came from. This is the surface 0.1.0's external sort
  lacked; it now exists and is stamped.
- **External sort (0.1.3):** measured **gate PASS** by reuse of the quick-stack
  surface, not `blocked(no-menu-slot-view)`. No new hook or block: the same
  `handle:MenuRef::slot`/`slot_count`/`slot_backing`/`slot_gives` reads and the same
  `type:ItemPlace.MenuSlot` `handle:ItemPlace::{extract,insert}` writes inside one
  transaction (proved by the quick-stack gate transcript above) name the open
  container's own slots. `handle:PlayerRef::container_menu` reaches the acting
  player through `hook:player_command`/`ctl chat`; `MenuSlotBacking::Player` skips
  the menu's player rows, so the sort cannot touch the player's inventory.
- **Condense (0.1.4):** measured **gate PASS**, not `blocked(no-player-slot-capacity)`.
  Full grep transcript: `ports/_shared/evidence/invtweaks/condense-gate.log`. The
  exact stamped symbol in `ports/_shared/sdk/0a875da/surface.json` is
  `method:prelude::ItemsHost::max_stack_size`, signature
  `fn max_stack_size(&self, _: ItemKey) -> Option<u32>`, side both, `required: true`,
  `wasm: true`, hash `4fa3e82057786aa92af8a7b118599d11`, docs "The most of the item
  `item` one slot holds (`Item.getDefaultMaxStackSize`), or `None` for an unknown
  item". `ItemsHost` is implemented for the host types by the generated
  `impl $crate::prelude::ItemsHost for $host` (`generated/mod_api_host_areas.rs:329`),
  and `ItemStack::item()` returns `ItemKey` (`item_stack.rs:177`), so the command
  hook reads `host.max_stack_size(stack.item())` directly — no `&dyn Host` argument
  at this pin (the older notes quoted that stale signature).
- **Config rules (0.1.5):** measured **gate PASS**, not `blocked(no-server-config-file)`.
  Full grep transcript: `ports/_shared/evidence/invtweaks/config-rules-gate.log`. The
  exact stamped symbols in `ports/_shared/sdk/0a875da/surface.json` are:
  - `method:prelude::ConfigServerHost::world_data_files` — signature
    `fn world_data_files(&self) -> &dyn ConfigFiles`, hash `4cf8ab272a2db121f88c6fd7c4111a05`,
    side server, required, wasm; doc: the calling mod's bulk files in the current save's
    `horizon-mod-data/<mod id>/`, copied/backed-up/deleted with the save. Reached through
    `ServerHost`, which both command hooks supply.
  - `trait:ConfigFiles` (side both) with `method:ConfigFiles::read`
    (`fn read(&self, &ConfigPath) -> Result<Vec<u8>, ConfigFileError>`) and
    `method:ConfigFiles::write` (`fn write(&self, &ConfigPath, &[u8]) -> Result<(), ConfigFileError>`),
    both required + wasm; plus `handle:ConfigPath::new(&str) -> Result<ConfigPath, ConfigFileError>`.
  The port reads/writes `rules.txt` through this service from `player_command`; a
  dedicated `/invtweaks rules` command is the parsed read-back oracle.
- **FROZEN/OTHER gate (0.1.6): PASS for `/FROZEN`, not ported for `/OTHER`.** Full
  javap/grep transcript: `ports/_shared/evidence/invtweaks/frozen-rules-gate.log`.
  `Category.class` is an item matcher (ids/tags/classes/isFood), not a rule category;
  `ContOverride.class` is a container's `sortRange`/`isSortDisabled`. `Ruleset.class`
  merges nothing by itself, but `Sorting.lockedPlayerSlots(Player, Ruleset)` copies
  `catToInventorySlots("/LOCKED")` and then `addAll(catToInventorySlots("/FROZEN"))`.
  `Sorting.executeSort` and `QuickStack.playerSlots` consume that merged list, and
  `ThrowAll.execute` iterates `QuickStack.playerSlots` — so `/FROZEN` has a real
  server-observable effect (excluded from sort, quick-stack sources and throw targets).
  `/OTHER` only replaces `Ruleset.fallbackInventoryRules()` (default `A1-D9`) for
  stacks matching no `Category` in `playerSortServer`; this port has no configurable
  `Category` map, so `/OTHER` has no server-observable meaning here.

## Red first, then green

1. **Unit red:** eight quick-stack rules added to `src/runtime.rs` beside stub
   `plan_quick_stack`; `cargo test` → `test result: FAILED. 17 passed; 5 failed;
   0 ignored` — `quick_stack_moves_only_the_matching_player_stack`,
   `quick_stack_respects_the_container_slots_room`, `quick_stack_never_moves_a_hotbar_stack`,
   `quick_stack_fills_the_lowest_matching_container_slot_first` and
   `quick_stack_spills_over_several_player_stacks` all failed with `left: []`.
   Saved verbatim in `ports/_shared/evidence/invtweaks/quickstack-red.log`.
2. **Green:** implementing the container-first, lowest-room-first plan →
   `test result: ok. 22 passed; 0 failed` (`sdk-test.log`, regenerated after the final
   build).
3. **In-game red (fail-capable):** the first real run answered
   `invtweaks: quick-stack refused (bad count); nothing moved` — `ItemStack::set_count(0)`
   is refused when a whole stack moves, so the slot must be cleared instead. Fixed by
   taking `None` for a fully moved source; the diagnosis is
   `ports/_shared/evidence/invtweaks/quickstack-red-in-game.log`. The unmodded control
   leaves player stone 8 / container stone 4 (`e2e-quickstack-control.log`, PASS/EXIT:0),
   and `SELFTEST=quickstack` asserts no move, ending `FAIL`/`EXIT:1`
   (`e2e-quickstack-selftest.log`).
4. **External sort, 0.1.3 (red first, then green):** four container-sort rules added
   to `src/runtime.rs` beside stubs `sorted_container_assignment`,
   `plan_sort_container` and `container_sort_conserves`; `cargo test` →
   `test result: FAILED. 22 passed; 4 failed; 0 ignored` —
   `container_sort_orders_own_slots_by_item_id`,
   `container_sort_packs_into_the_lowest_slots` and
   `container_sort_already_sorted_needs_no_moves` all failed with `left: []`, and
   `container_sort_guard_detects_a_lost_stack` failed with "a reorder keeps the totals".
   Verbatim in `ports/_shared/evidence/invtweaks/sortcontainer-red.log`.
5. **Green:** the item-id assignment over the container's own slots plus the
   clear-all/insert-all transaction and totals guard →
   `test result: ok. 26 passed; 0 failed` (`sortcontainer-green.log`, and
   re-generated `sdk-test.log` after the final build). No glue was written before
   the red run above.
6. **Condense, 0.1.4 (red first, then green):** six condense rules added to
   `src/runtime.rs` beside stubs `condensed_assignment`, `plan_condense` and
   `condense_conserves`; `cargo test` → `test result: FAILED. 26 passed; 6 failed;
   0 ignored` — `condense_merges_partial_stacks_up_to_capacity` failed with
   `left: []` versus `MergedSlot { destination: 9, template: 9, sources: [9, 10],
   count: 48, item: "minecraft:stone" }`, `condense_respects_the_reported_capacity`
   with `left: []`, and the other four failed because the stub returned no plan.
   Verbatim in `ports/_shared/evidence/invtweaks/condense-red.log`.
7. **Green:** the grouping/capacity fill, item-id packing and totals guard →
   `test result: ok. 32 passed; 0 failed` (`condense-green.log`), later 33 after the
   guard fix below. No glue was written before the red run above.
8. **In-game red (real defect found and fixed, this slice):** the first re-run of the
   0.1.4 binary against the pre-existing sort leg answered
   `invtweaks: condense guard refused; nothing moved` and `EXIT:1`
   (`condense-sort-regression-console.log`). Root cause: `condense_conserves`
   totalled **every** slot in `before`, including the locked hotbar stick, while the
   plan covers only main slots 9..=35. Red test first —
   `cargo test --offline condense_guard_ignores_the_locked_hotbar` →
   `test result: FAILED. 0 passed; 1 failed` (`condense-guard-red.log`) — then the
   guard was narrowed to movable main slots, giving `test result: ok. 33 passed;
   0 failed` (`condense-green2.log`, re-generated `sdk-test.log` after the final
   build). The fixed binary then passed the sort default/control/selftest legs again.
 9. **Config rules, 0.1.5 (red first, then green):** six slot-rule rules added to
    `src/runtime.rs` beside stubs `parse_rules`, `format_rules`,
    `sorted_assignment_locked`, `condensed_assignment_locked` and
    `condense_conserves_locked`; `cargo test --offline` →
    `test result: FAILED. 33 passed; 6 failed; 0 ignored` —
    `rules_parse_only_locked_lines`, `rules_format_round_trips`,
    `locked_slot_is_never_a_sort_source_or_destination`,
    `locked_slot_keeps_its_item_while_the_rest_sorts`,
    `locked_slot_is_never_a_condense_source_or_destination` and
    `condense_guard_ignores_locked_but_catches_a_lost_movable` all failed, the locked
    slot appearing as a source/destination (`left: [(9, 10), (10, 9)]`) and the
    parsed rules being empty (`left: {}`). Verbatim in
    `ports/_shared/evidence/invtweaks/config-rules-red.log`.
10. **Green:** real parsing/formatting plus locked-aware assignment in `runtime.rs`
    and the `ConfigFiles` read/write glue in `lib.rs` (`rules.txt` in the save's
    mod-data root, `/invtweaks lock <slot:integer>` to write, `/invtweaks rules` to
    read back) → `test result: ok. 39 passed; 0 failed`
    (`config-rules-green.log`, glue test `config-rules-glue-test.log`, final
    re-generated `sdk-test.log`). The unlocked functions delegate to the locked ones
    with an empty lock set, so all 33 prior tests and 24 prior in-game legs stay green.
11. **In-game red/green:** the first config-rules run failed only on a wrong harness
    grep (the 0-move reply is `sorted 0 stacks (already in order) (1 slot(s) locked)`,
    not `sorted N stacks into slots 9-35 …`); the rule itself was already correct.
    After fixing the assertion and the command-argument kind to the stamped
    `<slot:integer>`, the final game passed all three config-rules legs and the 24
    re-run legs. No product defect was found in game this slice.
 12. **FROZEN rules, 0.1.6 (red first, then green):** six slot-eligibility rules added
     to `src/runtime.rs` beside stub signatures `Rules::immutable`,
     `plan_quick_stack_locked` and `throw_targets_locked` (the stubs ignored the
     exclusion set and parsed no `/FROZEN` line). `cargo test --offline` →
     `test result: FAILED. 40 passed; 5 failed; 0 ignored` —
     `frozen_rules_parse_into_their_own_set` (`left: {}`), `frozen_rules_format_round_trips`
     (`frozen: {}`), `frozen_slot_is_never_a_quick_stack_source`,
     `frozen_slot_is_never_a_throw_target` (`left: [9, 10]`, wanted `[10]`) and
     `frozen_slot_is_excluded_from_sort_and_condense` (`[(9, 10), (10, 9), (11, 11)]`).
     Verbatim in `ports/_shared/evidence/invtweaks/frozen-rules-red.log`.
 13. **Green:** `/FROZEN` parsed and formatted alongside `/LOCKED`, the immutable set
     is their union, and the two new `_locked` planners exclude those slots — plus
     glue in `lib.rs` (sort/condense/quick-stack/throw all load the rules file;
     `/invtweaks freeze <slot:integer>` writes it) → `test result: ok. 45 passed;
     0 failed` (`frozen-green.log`, final re-generated `sdk-test.log`). One new test
     fixture was corrected before implementation (a no-op condense plan has no
     totals; the second movable stack was added) — the guard itself was never changed.
     The old `rules_parse_only_locked_lines` test was renamed
     `rules_parse_ignores_unknown_tags` with `/FROZEN` removed from its input, because
     the artefact proves the old assertion ("frozen is ignored") was wrong.
 14. **In-game red/green:** the frozen-rules leg's real run passed first try:
     `/invtweaks freeze 9` → `froze slot 9`, `/invtweaks rules` → `frozen slots: 9`,
     `/invtweaks quickstack` → `quick-stacked 0 stacks (nothing matched) (1 slot(s)
     frozen)`, parsed player stone 8 / container stone 4 (control keeps both;
     `SELFTEST=frozen-rules` inverts to 0/12 and ends `EXIT:1`). Three earlier legs
     hit a flaky harness rig (eye-height snow blocking every chest face); the rig
     now clears that column and all 30 logs are green. No product defect was found
     in game this slice.

## In-game transcript (parsed values)

Launch: `--offscreen --creative --wait --seed 20261124`, resources from the pinned
Nightly; final game rebuilt by `launcher-game.sh build invtweaks` → tag
`native-0a875da-a2308117088a`, carrying `invtweaks 0.1.5`, with
`Compiling invtweaks (1 of 1)` in `launcher-build.log`. Earlier 0.1.4/0.1.5 build tags
(`native-0a875da-13f00ede6d05`, `-67d415ba2bc6`, `-7c405aba7e63`, `-204033a5b670`)
were gone or superseded before the final build, so the final tag was selected
unambiguously (`launcher-tags.log`).

Quick-stack leg (`ports/_shared/evidence/invtweaks-e2e/e2e-quickstack*.log`): 8 stone
in player main slot 9, 2 apples in slot 10, a vanilla chest beside the player holding
4 stone in its slot 0, opened with `ctl interact` (parsed `ctl menu` slot `300`).

```
ctl chat "/invtweaks quickstack"
  -> chat reply: invtweaks: quick-stacked 1 stacks into the container
ctl menu  -> container slot 300: minecraft:stone count 12 (4 -> 12)
ctl inventory -> player stone count 0, slot 10 = minecraft:apple
PASS / EXIT:0  (control: stone 8 / 4 stays — PASS/EXIT:0;
                 SELFTEST=quickstack: inverted no-move assertion — FAIL/EXIT:1)
```

Sort and throw were re-proved on 0.1.2 (`e2e-sort012-*.log`, `e2e-throw012-*.log`):
the same parsed slot-order / stone-count assertions as 0.1.0/0.1.1, control and
`SELFTEST` legs unchanged.

External sort leg (`ports/_shared/evidence/invtweaks-e2e/e2e-sortcontainer*.log`):
the player's main slots 9..11 hold stone/apple/diamond (scrambled) with a stick in
hotbar 0; a vanilla chest beside the player holds five distinct stacks in its
slots 0..4 in scrambled id order, opened with `ctl interact` (parsed `ctl menu`
slots `300,301,302,303,304`).

```
ctl menu (before) -> stone,apple,diamond,coal,iron_ingot  (total 5)
ctl chat "/invtweaks sortcontainer"
  -> chat reply: invtweaks: sorted 4 container stacks into item-id order
     (diamond at slot 302 was already in place, so only four stacks changed)
ctl menu (after)  -> apple,coal,diamond,iron_ingot,stone   (total 5)
ctl inventory     -> player order stone,apple,diamond and hotbar stick unchanged
PASS / EXIT:0  (control: both orders stay scrambled — PASS/EXIT:0;
                 SELFTEST=sortcontainer: inverted scrambled-order assertion — FAIL/EXIT:1)
```

Condense leg on 0.1.4 (`ports/_shared/evidence/invtweaks-e2e/e2e-condense*.log`):
18 stone in main slot 9 and 30 stone in slot 10 (parsed `ctl inventory` counts), no
open container.

```
ctl inventory (before) -> slot 9 = 18 stone, slot 10 = 30 stone
ctl chat "/invtweaks sort"
  -> chat reply: invtweaks: sorted 1 stacks into slots 9-35
ctl inventory (after)  -> slot 9 = 48 stone, slot 10 = 0 stone, item ''
PASS / EXIT:0  (control on the same Nightly without the package: 18/30 stays — PASS/EXIT:0;
                 SELFTEST=condense: inverted 18/30 assertion — FAIL/EXIT:1)
```

Config-rules leg on 0.1.5 (`ports/_shared/evidence/invtweaks-e2e/e2e-config-rules*.log`):
stone in main slot 9 and an apple in slot 10 (parsed `ctl inventory`). The leg first
proves the base sort (no rules file) moves the apple into slot 9, then re-seeds and
locks slot 9 through the per-world rules file.

```
ctl chat "/invtweaks sort"            -> base reply: invtweaks: sorted 2 stacks into slots 9-35
ctl chat "/invtweaks lock 9"          -> invtweaks: locked slot 9        (per-world rules.txt write)
ctl chat "/invtweaks rules"           -> invtweaks: locked slots: 9      (parsed read-back)
ctl chat "/invtweaks sort"
  -> chat reply: invtweaks: sorted 0 stacks (already in order) (1 slot(s) locked)
ctl inventory (after)                 -> slot 9 = minecraft:stone, slot 10 = minecraft:apple
PASS / EXIT:0  (control without the package: both stay — PASS/EXIT:0;
                 SELFTEST=config-rules: inverted sorted-order assertion (apple in 9) — FAIL/EXIT:1)
```

Frozen-rules leg on 0.1.6 (`ports/_shared/evidence/invtweaks-e2e/e2e-frozen-rules*.log`):
8 stone in main slot 9 and an apple in slot 10, a chest beside the player holding
4 stone in slot 0, opened with `ctl interact` (parsed `ctl menu` slot `300`).

```
ctl chat "/invtweaks freeze 9"          -> invtweaks: froze slot 9    (per-world rules.txt write)
ctl chat "/invtweaks rules"             -> invtweaks: frozen slots: 9 (parsed read-back)
ctl chat "/invtweaks quickstack"
  -> chat reply: invtweaks: quick-stacked 0 stacks (nothing matched) (1 slot(s) frozen)
ctl inventory / ctl menu (after)        -> player stone 8, container stone 4, apple in slot 10
PASS / EXIT:0  (control without the package: 8 / 4 stays - PASS/EXIT:0;
                  SELFTEST=frozen-rules: inverted 0 / 12 assertion - FAIL/EXIT:1)
```

All 27 prior legs were re-run against the final 0.1.6 game and stayed green.
`check-e2e-logs.py invtweaks-e2e --strict`: **30/30 logs**, `missing-exit=0`,
`bad-exit=0` (27 prior legs plus three frozen-rules legs).

## Coverage table

| Jar family | Status |
|---|---|
| Server-side player sort (slots 9–35, item-id order, locked hotbar, totals guard) | **tested** — unit rule + `e2e-sort012-default.log` (parsed slot order + reply) |
| Throw-all (`ThrowAll`, 0.1.1) | **tested** — `PlayerRef::drop_stack` after `set_inventory_slot` clear; count guard; parsed count/slot readback + control + `SELFTEST` |
| Quick-stack (`QuickStack`, `PacketQuickStack`, 0.1.2) | **tested** — `PlayerRef::container_menu` + `MenuRef::slot*` reads, `ItemPlace::MenuSlot::insert` in one transaction, parsed `ctl menu` 4→12 and player 8→0, apple stays, control + `SELFTEST=quickstack` |
| **Condensing equal stacks (`Sorting.playerSortServer`, 0.1.4)** | **tested** — `ItemsHost::max_stack_size` capacity from the command hook, pure merge/capacity rules red first, merged stack keeps its components, movable-only totals guard, parsed `ctl inventory` 18+30 → 48/empty with control + `SELFTEST=condense`; in-game hotbar-guard defect found and fixed |
| Sort order modes | partial — MOD proven; CREATIVE and NAME not ported (NAME needs a client-only `getHoverName`, CREATIVE needs a client-only creative-tab order; neither is readable from the server hook) |
| **Categories / slot rules — `/LOCKED` main slots (config-rules, 0.1.5)** | **tested** — per-world `rules.txt` through stamped `ConfigServerHost::world_data_files` + `ConfigFiles::{read,write}`, `/invtweaks lock <slot:integer>` write and `/invtweaks rules` parsed read-back, locked slot excluded from sources/destinations/condense/guard, parsed `ctl inventory` stone/apple stay in 9/10 with base-sort differential, control + `SELFTEST=config-rules` |
| **Categories / slot rules — `/FROZEN` main slots (frozen-rules, 0.1.6)** | **tested** — jar gate proved `Sorting.lockedPlayerSlots` merges `/FROZEN` into `/LOCKED`; same per-world `rules.txt`, `/invtweaks freeze <slot:integer>` write plus `/invtweaks rules` parsed read-back, frozen slot excluded from sort/condense, quick-stack sources and throw targets through `_locked` planners with the existing totals/condense guards intact, parsed `ctl inventory` stone 8 / `ctl menu` chest 4 with control + `SELFTEST=frozen-rules` |
| **Per-container sort range (`ContOverride.sortRange`, 0.1.7)** | **tested** — a per-world `<low>-<high> /CONTAINER` line in the same `rules.txt`, written by `/invtweaks container <range:word>` and read back by `/invtweaks rules`; `sorted_container_assignment_in_range` never makes an out-of-range slot a source or a destination, so `/invtweaks sortcontainer` reorders only the range and leaves the rest untouched, with the whole-container `container_sort_conserves` guard intact. Parsed `ctl menu`: 300..302 `stone,diamond,apple` → `apple,diamond,stone` while 303 keeps `coal` and 304 keeps `iron_ingot`; unmodded control keeps all five scrambled, `SELFTEST=container-override` asserts the full sorted order and ends `EXIT:1` |
| **`/OTHER` fallback order + `A1-C9` grid syntax (0.1.8, re-cut 0.1.9, in-game proved 2026-12-25)** | **tested** — the artefact (`Ruleset`, `Utils.gridSpecToSlots`, `Sorting.playerSortServer`) shows `/OTHER` normalises to the whole grid and only reorders the fallback destinations, so the 0.1.6 "no server-observable effect" note is corrected. Ported as the ordered sort/condense destination list with the upstream grid parser (`A1-D9`, `C`, `5`, `A5`, `D9-A1`, `r`/`v`/`rv`), also accepted on `/LOCKED`/`/FROZEN` lines; hotbar slots stay excluded. Hosted run **51680941316** on `AdLf0208/moreoverlays` (`GH_SLICE_REPO` override; `test/github-actions-invtweaks`) proved `FAMILY=other-fallback`: `/invtweaks other D9-A1` → `invtweaks: /OTHER set to D9-A1 (27 main-inventory destinations)`, `/invtweaks rules` → `other: D9-A1`, `/invtweaks sort` → `sorted 2 stacks into slots 9-35 (/OTHER order)`, parsed `ctl inventory` `35=minecraft:apple`, `34=minecraft:stone`, `9`/`10` empty; unmodded control kept 9/10; `SELFTEST=other-fallback` asserted default order (apple in 9) and ended `EXIT:1`. 1 frame read-open (`9de4a105…`, verdict recorded, PNG deleted), `SHOT_GATE=PASS`. Gate: `other-gate.log`; ee172b7 top-up gate record `ports/_shared/evidence/invtweaks-topup-2026-12-24/topup-gate.log` |
| **`/OTHER` vertical grid order + condense destination (other-grid, 0.1.10)** | **tested** — hosted run **51710234148** (`FAMILY=all` matrix, same final package): `/invtweaks other D9-A1v` → `/OTHER set to D9-A1v (27 main-inventory destinations)`, `/invtweaks rules` → `other: D9-A1v`, `/invtweaks sort` → `sorted 2 stacks into slots 9-35 (/OTHER order)`, parsed `ctl inventory` `35=minecraft:apple`, `26=minecraft:stone`, `9`/`10` empty (the vertical column-first order, not 34); then `D9-A1` with 18+30 stone → `slot35 48`, `slot9 0`, `slot10 0` (the `/OTHER` condense destination); unmodded control kept 9/10; `SELFTEST=1` inverted default-order assertion ended `EXIT:1` with the compacted marker; 1 frame `default-other-grid.png` read-open and deleted |
| External / under-cursor sort (`PacketSortInv`, 0.1.3) | **tested** — `MenuRef::slot*` reads + `ItemPlace::MenuSlot::{extract,insert}` clear-all/insert-all in one transaction, item-id assignment into the lowest container slots, totals guard; parsed `ctl menu` scrambled → `apple,coal,diamond,iron_ingot,stone` with `ctl inventory` unchanged, control + `SELFTEST=sortcontainer` |
| Auto-refill / quick-view (`ClientEvents`) | not ported — client-only state |
| Three keybinds (`KeyMappings`) | not ported — no stamped client→server keybind action; command route used |
| GUI buttons / textures / JEI | not ported — render-only and integration, no parsed ctl oracle |

## Verification

- `cargo test --offline`: **45 passed / 0 failed** (`sdk-test.log`, regenerated after
  the final build; frozen red `frozen-rules-red.log`, pure green `frozen-green.log`,
  glue lint `frozen-glue-clippy.log`; prior config-rules red `config-rules-red.log`,
  green `config-rules-green.log`, glue green `config-rules-glue-test.log`; prior
  condense red `condense-red.log`, green `condense-green.log`, in-game guard red
  `condense-guard-red.log`, post-fix green `condense-green2.log`)
- `cargo clippy --all-targets --offline -- -D warnings`: 0 warnings (`sdk-clippy.log`)
- `cargo fmt`: clean (`sdk-fmt.log`, `FMT_EXIT:0`; the local tree is rustfmt'd because
  a forwarded `cargo fmt` formats the remote copy only)
- `cargo horizon-mod build` → `invtweaks.hmod` **29,601 B**, sha256
  **`9eb1b64b5b931efe8f2ed42f76494d5e5ee2330b58d1b8f1a16dbb063ad693bc`**
  (delivered at the port root, copied from `target/horizon-mod/`)
- `cargo horizon-mod check`: `invtweaks 0.1.6 (native-mod, format native-1/0a875da…/e59da909…,
  for 26.3)`, **"Made for 0a875da"**, exit 0 (`sdk-check.log`). This slice adds no new
  API item — the config file surface was already in the pinned SDK.
- `cargo horizon-mod fits invtweaks.hmod --build 0a875da91dbb0fdcb7ba8c42c11341aa229af51a`:
  `0a875da  made for` (`sdk-fits.log`, EXIT:0)
- `cargo horizon-mod fits invtweaks.hmod --build 0b14f8acfd97fa2c750e42795249dcc981178ca4`:
  `0b14f8a  fits` (`sdk-fits-other.log`, EXIT:0)
  Both used the full 40-hex shas and the package's pinned `.horizon/sdk` (the release
  API answered 404 during this wave).
- e2e: **30/30 logs**, `check-e2e-logs.py invtweaks-e2e --strict` green
  (`logs=30 ok=30 missing-exit=0 bad-exit=0`)
- `verify-sdk-package.py invtweaks`: **1/1**, `package matches the tree`, R9 clean,
  skills gate PASS (`verify-package.log`)
- launcher game build: `Compiling invtweaks (1 of 1)`; the final tag
  `native-0a875da-be1f5f3ddd96` was selected and exported, and the exported
  `native-mods.json` names `invtweaks 0.1.6` (`launcher-build.log`, `launcher-tags.log`)
- Every cargo step (test/lint/fmt/check/build/fits) was forwarded to `AdLf-PC` through
  `build-slot.sh` with no `BUILD_LOCAL=1`; `E2E_TMP` was the launcher's
  `~/.cache/horizon-e2e/scratch`, never bare `/tmp`. (The *launcher* build itself is
  local — it was leased at `--step e2e` without `BUILD_LOCAL=1` — because the far
  box's launcher lacks `libxkbcommon-x11`.)

## Deviations from upstream

1. Commands (`/invtweaks sort`, `/invtweaks throw <item:id>`, `/invtweaks quickstack`,
   `/invtweaks sortcontainer`) instead of keybinds/buttons (no stamped client→server
   keybind action); the server rules are the same.
2. `MOD` item-id order instead of the default `CREATIVE` (creative-tab order is
   client-only and unavailable to the server-side hook). The same order is used for
   the external container sort.
3. Condensing uses the item's reported `ItemsHost::max_stack_size` and keeps the
   template stack's components; the merged count is written through
   `PlayerRef::set_inventory_slot`, whereas upstream writes the NBT directly. Counts
   above the reported maximum spill into the next slot instead of overflowing one.
4. Throw-all throws whole stacks from the player's eyes via `drop_stack`, the closest
   stamped server surface; upstream's Ctrl+Shift+drop context is client-only.
5. Quick-stack moves only into container slots that already hold the same item, with
   the hotbar locked; upstream's button can also fill empty slots and uses a GUI
   context. The menu's own player slots are skipped by backing kind.
6. External sort packs occupied container slots into the lowest slot numbers and
   clears all sources before writing destinations in one transaction; upstream's
   `PacketSortInv` sorts a GUI-selected region. The parsed result is the whole
   container's item-id order, and the under-cursor region selection is out of scope.
7. Upstream's category rules and container overrides were not configurable through
   0.1.4. From 0.1.5 the `/LOCKED` main-slot category is configurable through a
   per-world `rules.txt` written by `/invtweaks lock <slot:integer>`, and from 0.1.6
   `/FROZEN` through `/invtweaks freeze <slot:integer>`; `/invtweaks rules` reads both
   back. Upstream keeps `config/invtweaks.cfg` and supports the `A1-C9` grid syntax,
   `/OTHER` and per-container overrides. This port uses plain slot numbers (or `a-b`
   ranges) and only these two tags; javap of the artefact proves `/FROZEN` is merged
   into `/LOCKED` by `Sorting.lockedPlayerSlots` (so it is ported faithfully), while
   `/OTHER` has no server-observable effect without a configurable `Category` map.
8. The rules file lives in the save's `horizon-mod-data/invtweaks/` (travels with the
   world) rather than the shared `config/` folder; writes go through
   `ConfigFiles::write` instead of an editable TOML spec.

## Slice — per-container sort range (2026-12-09, SDK 11cd443)

Re-cut to the campaign pin and one behaviour family added: upstream's
`ContOverride.sortRange`, read as a per-world `<low>-<high> /CONTAINER` line.

- **Skills:** superpowers/using-superpowers, brainstorming, writing-plans,
  test-driven-development, systematic-debugging, verification-before-completion;
  BeautifulRust/rust-best-practices, rust-port
- **Manifest diff** (`repin-port.sh invtweaks --bump patch --apply`):
  `version 0.1.6 -> 0.1.7`, `[native] horizon 0a875da… -> 11cd4438f…`, mixins
  `e59da909…` unchanged; `.horizon/sdk/` re-staged, the two retired 404 caches removed;
  `Cargo.toml` `version` aligned.
- **Gates:** `cargo test` `50 passed; 0 failed` · `clippy --all-targets -D warnings`
  0 warnings · `fmt --check` clean · `check` **"Made for 11cd443"** · `fits --build
  11cd4438f…` **`11cd443  fits`** · `check-e2e-logs.py invtweaks --strict`
  `logs=5 ok=5 missing-exit=0 bad-exit=0` · `check-skills.py --notes --strict` PASS.
- **Package:** `invtweaks.hmod` **31,016 B**, sha256
  **`1616769ba6ead0f1e98dcc3a66a5a3351aa436fc1a99180fb492f34eb2ab7861`**.
- **Red first:** five rules (parse, format round-trip, narrowed sort, out-of-range
  never a destination, guard) beside a stub planner →
  `test result: FAILED. 46 passed; 4 failed`. Green → `50 passed; 0 failed`.
- **In-game:** chest slots 0..4 (`ctl menu` ids 300..304) seeded
  `stone,diamond,apple,coal,iron_ingot`; `/invtweaks container 300-302` →
  `container sort range 0-2`, `/invtweaks rules` → `container range: 0-2`,
  `/invtweaks sortcontainer` → `sorted 2 container stacks into item-id order
  (override 0-2)`; parsed `ctl menu` 300..302 = `apple,diamond,stone`, 303 =
  `coal`, 304 = `iron_ingot` → `PASS:` / `EXIT:0`. Control (no package) keeps all
  five scrambled, `PASS`/`EXIT:0`. `SELFTEST=container-override` asserts the full
  sorted order → `FAIL:` / `EXIT:1`.
- **The range is in the container's own slot numbering** (menu indices from 0);
  `ctl menu` merely displays those slots at ids ≥300. Recorded because the first
  leg sent `300-302` and correctly matched nothing.
- **Two defects found in game and fixed** (both invisible to unit tests, `check`
  and `fits`): the command spec `<range:string>` is not a stamped argument kind
  (game logged `unknown kind 'string'`; `word` is right), and the sort transaction
  cleared every occupied container slot while re-inserting only in-range
  destinations, which the `container_sort_conserves` guard caught before the
  out-of-range stacks were lost — the clear set is now the assignment's own slots.
  Evidence: `ports/_shared/evidence/invtweaks/repin-11cd443/REPORT.md`.
- **Counterfactual defect fixed (2026-12-09, re-run as `*-r2.log`):** the
  `FAMILY=container-override` `SELFTEST` block asserted `box_order == $SORTED`, the
  order of the **whole five-slot chest**, while the positive assertion this block
  actually makes is about the narrow range `box_order_range` (slots 300-302, with
  303/304 required to stay put). On a correct build the whole chest *is* `SORTED`,
  so the "inverted" assertion held and the leg could never fail — the forbidden
  assertion that cannot fail, which is why the first selftest log read `FAIL:
  SELFTEST did not fail: container order was …SORTED`. It now asserts
  `[ "$(box_item 303)" = "minecraft:apple" ]` — the out-of-range slot 303 moving
  into the range's sorted order, which only a sort that ignores the override would
  do, so it contradicts the positive leg directly. Re-run verdicts:
  `e2e-container-override-default-r2.log` → `PASS:` + `EXIT:0`;
  `e2e-container-override-selftest-r2.log` → `FAIL: SELFTEST did not fail: slot 303
  was minecraft:coal, and the range did not reach it` + `EXIT:1`. The first log pair
  is left untouched as the record of the defect.

## Slice — /OTHER fallback order + grid syntax, re-cut at 7ec3f5b (2026-12-17)

Skills: superpowers/using-superpowers, writing-plans, test-driven-development,
systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices,
rust-port

- **Pin/cut:** `repin-port.sh invtweaks --bump patch --apply` → version `0.1.7` → `0.1.8`,
  `[native] horizon 11cd4438f…` → `7ec3f5b46…`, mixins `e59da909…` unchanged; `.horizon/sdk/`
  re-staged from `ports/_shared/sdk/7ec3f5b/` (+ `horizon-simd` in the api crate list),
  `sdk/build = 7ec3f5b46c2cd06bff377e8080bffef3e7edff19`; `Cargo.toml` version aligned.
- **Merge state (quoted 2026-12-17):** GitLab `horizon-rust/horizon-mods` `main` has no
  `mods/invtweaks.toml` → `404 File Not Found` (first publication); open MR **!1950**
  `Add invtweaks 0.1.6` (`submit/invtweaks-0.1.6`) → `state opened`, `merged_at None`,
  `sha 9a3260106859726066cf6dd983c65df9f684106f`, `detailed_merge_status unchecked`.
  The port tree's 0.1.7 and this slice's **0.1.8 are unused** by any entry.
- **Gates:** `licence-gate.py invtweaks` exit 0 (`Apache-2.0  status=pending -> dispatchable`);
  `dispatch-gate.py invtweaks` exit 0 (`licence -> Apache-2.0: ok`; `registry -> not on main:
  a first publication`); `precheck-mod.py invtweaks` exit 0 (jar licence Apache-2.0 rank 0).
- **Route:** `gh-slice.sh route invtweaks --kind full` → `ROUTE_BACKEND=github`,
  `ROUTE_RATIONALE=github primary (pipeline order: 1 GitHub Actions, 2 Cloudflare Builds,
  3 CircleCI; GH core 85%)`. **Prepare:** `gh-slice.sh prepare invtweaks --dry-run` → exit 1,
  `ERROR: no author repo resolves for invtweaks (registry source + AdLf0208 lookup failed);
  record 'Tier G skipped (no-repo)'`; `gh repo view AdLf0208/invtweaks` → `GraphQL: Could not
  resolve to a Repository` and none of the 170 AdLf0208 repos matches. **`Tier G skipped
  (no-repo)`**, the hosted e2e leg is `blocked(no author repo)`; no repo was created.
- **/OTHER gate (re-derived from the artefact):** `Ruleset.<init>` sets
  `compiledFallbackRules = gridSpecToSlots(spec, true)` for `/OTHER`, and
  `Utils.gridSpecToSlots(spec, true)` normalises every valid spec to the whole 36-slot grid
  (only direction/order survives); `Sorting.playerSortServer` (bytecode 376..516) fills the
  leftover stacks by iterating `catToInventorySlots("/OTHER")` + `fallbackInventoryRules()`,
  skipping locked slots and empty-slot checks. So `/OTHER` **is** server-observable as the
  destination order - the 0.1.6 note's "no server-observable effect" is corrected. Transcript:
  `ports/_shared/evidence/invtweaks/other-gate.log`.
- **Red first:** eleven grid/`/OTHER` rules added to `src/runtime.rs` beside stub signatures
  (`parse_grid_spec` returning `None`, `Rules::other_order` returning `None`, the ordered
  planners delegating to the default ones) → `test result: FAILED. 51 passed; 10 failed`
  (`ports/_shared/evidence/invtweaks/other-rules-red.log`).
- **Green:** `grid_spec`/`movable_destinations`/ordered planners implemented and the glue added
  (`/invtweaks other <spec:word>`, `/invtweaks rules` read-back, sort/condense taking the order)
  → `test result: ok. 61 passed; 0 failed` (`other-rules-green.log`, final `sdk-test.log`).
  The default (no `/OTHER`) destination order is unchanged, so every earlier rule stays green.
- **Ladder (local, pin 7ec3f5b):** `fmt --check` exit 0; `test --offline` 61 passed; `clippy
  --all-targets --offline -- -D warnings` 0 warnings; `horizon-mod check` → `Made for 7ec3f5b`,
  `Nightly compatibility: portable`; `horizon-mod fits --build 7ec3f5b` → `7ec3f5b  made for`;
  `horizon-mod build` twice → **byte-identical**, `invtweaks.hmod` **35,598 B**, sha256
  **`006eea8c1e7bc3316438ecf05b58c05bb7090443bf20e16ecb564d0d41b20291`**, deployed to the port
  root; `verify-sdk-package.py invtweaks` → **1/1 verified**.
- **In-game:** the `FAMILY=other-fallback` harness legs (default: `/invtweaks other D9-A1` then
  `/invtweaks sort` puts apple in slot 35 and stone in 34 while 9/10 empty; control: unmodded
  keeps 9/10; `SELFTEST=other-fallback`: asserts the default order, apple in 9, and must end
  `EXIT:1`) are written and `bash -n` clean but **unrun**: no author repo → no hosted game, and
  the local pipeline was removed 2026-12-15. The family is therefore unit-proven only.

Visual: headless (no author repo for a hosted pipeline and no local game-build path after the 2026-12-15 scripts-ghonly removal, so offscreen screenshots are unavailable), no frames, no visual claim
CI: backend=github (ROUTE_DECISION backend=github kind=full; route probe only, no hosted run dispatched: no author repo resolves); single backend: no other backend tried

## Slice — /OTHER in-game top-up: blocked(no-author-repo) (2026-12-19)

Skills: superpowers/using-superpowers, writing-plans, test-driven-development,
systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices

- **Goal re-check:** prove the `FAMILY=other-fallback` legs in game. Gate evidence:
  `ports/_shared/evidence/invtweaks-topup-2026-12-19/topup-gate.log`.
- **Gates:** `licence-gate.py invtweaks` exit 0 (`Apache-2.0 status=pending -> dispatchable`);
  `dispatch-gate.py invtweaks` exit 0 (`registry -> not on main: a first publication`).
- **Registry/PR state (quoted):** GitLab `horizon-rust/horizon-mods` main has no
  `mods/invtweaks.toml` (404); open MR **!1950** `Add invtweaks 0.1.6`
  (`submit/invtweaks-0.1.6`, state opened, merged_at None). GitHub mirror main head
  `44d9c49e…`, no open `submit/invtweaks-*` PR. Port 0.1.7/0.1.8 are unused by any entry.
- **Author repo:** `gh repo view AdLf0208/invtweaks` → `GraphQL: Could not resolve to a
  Repository`; none of the 171 `AdLf0208` repos matches `inv`; `gh-slice.sh prepare
  invtweaks --dry-run` → exit 1, `ERROR: no author repo resolves for invtweaks (registry
  source + AdLf0208 lookup failed); record 'Tier G skipped (no-repo)'`. No repo was
  created and no hosted run was dispatched.
- **Verdict:** `blocked(no-author-repo)` for the in-game leg. The unit rules stay green
  (`sdk-test.log`, 61 passed) and the harness family stays `bash -n` clean; the legs are
  still **unrun**. Evidence-only result: no product bytes changed, package stays
  **0.1.8**, `invtweaks.hmod` **35,598 B**, sha256
  `006eea8c1e7bc3316438ecf05b58c05bb7090443bf20e16ecb564d0d41b20291` (unchanged).
- **Re-checked, not re-decided:** the jar census (102,283 B, 57 entries, 32 classes) and
  the `/OTHER` destination-order semantics recorded in `other-gate.log` are unchanged.

Visual: headless (no author repo for a hosted pipeline and no local game-build path after the 2026-12-15 scripts-ghonly removal, so offscreen screenshots are unavailable), no frames, no visual claim
CI: backend=github (ROUTE_DECISION backend=github kind=full; route probe only, no hosted run dispatched: no author repo resolves); single backend: no other backend tried

## Slice — /OTHER in-game top-up: blocked(no-author-repo) at c666da0 (2026-12-23)

Skills: superpowers/using-superpowers, writing-plans, test-driven-development, systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices

- **Goal:** prove the `FAMILY=other-fallback` legs in game per
  `var/migration/brief-slice-invtweaks-next.md`: `/invtweaks other D9-A1`, rules read-back
  `other: D9-A1`, `/invtweaks sort` -> parsed `35=minecraft:apple`, `34=minecraft:stone`,
  slots 9/10 empty, the unmodded control keeps 9/10, and `SELFTEST=other-fallback`
  asserts the default order (apple in 9) and ends `EXIT:1`. Gate record:
  `ports/_shared/evidence/invtweaks-topup-2026-12-23/topup-gate.log`.
- **Pin:** c666da0 + mixins 4b21053b, launcher 0.2.114, game 26.3. The port is **not
  re-cut**: it stays 0.1.8 naming `7ec3f5b`, because this slice has no hosted build
  path; a re-cut without a rebuild would leave the delivered `.hmod` inconsistent with
  the tree (verify-sdk-package red). The next buildable slice re-cuts first.
- **Pin symbols re-derived at c666da0** (`ports/_shared/sdk/c666da0/surface.json`):
  `hook:register_commands`, `Hook::player_command`, `handle:PlayerRef::inventory_slots` /
  `set_inventory_slot`, `handle:PlayerRef::container_menu`, `handle:MenuRef::slot*`,
  `method:prelude::ConfigServerHost::world_data_files`, `method:ConfigFiles::{read,write}` are
  all present -> the `/OTHER` family is not pin-blocked.
- **Gates:** `licence-gate.py invtweaks` exit 0 (`Apache-2.0 status=pending -> dispatchable`);
  `dispatch-gate.py invtweaks` exit 0 (`registry -> not on main: a first publication`);
  `precheck-mod.py invtweaks` exit 0 (jar licence Apache-2.0 rank 0).
- **Registry/PR state:** GitHub `horizon-rust/horizon-mods` main has no `mods/invtweaks.toml`
  (`gh api ... -> 404`); the GitLab MR read could not be repeated today (connection reset,
  HTTP 0), so the last recorded state stands: open MR !1950 `Add invtweaks 0.1.6`
  (2026-12-17). Versions 0.1.7/0.1.8 remain unused by any entry -> no bump.
- **Author repo:** `AdLf0208/invtweaks` does not exist (`git ls-remote` -> "Repository not
  found"; `gh repo list AdLf0208` has no invtweaks repo); `gh-slice.sh prepare invtweaks
  --dry-run` -> exit 1, `no author repo resolves for invtweaks ... record 'Tier G skipped
  (no-repo)'`. No repo was created and no hosted run was dispatched; the local fallback is
  not licensed (no `LOCAL-FALLBACK-LICENSED:` block; slot scripts are exit-77 stubs).
- **Harness fix (written, unrun):** `tools/e2e.sh` now defines `SHOT_DIR` (default
  `ports/_shared/evidence/invtweaks/shots`) and captures one frame per green default leg from
  its EXIT trap (`ctl screenshot "$SHOT_DIR/default-$FAMILY.png"`, sha256 + size printed; a
  failed capture makes the leg `EXIT:1`; SELFTEST/control excluded). `bash -n` exit 0. It was
  not run: no game.
- **Verdict:** `blocked(no-author-repo)` for the in-game leg; no product bytes changed; the
  package stays 0.1.8, `invtweaks.hmod` 35,598 B, sha256
  `006eea8c1e7bc3316438ecf05b58c05bb7090443bf20e16ecb564d0d41b20291`.

Visual: headless (blocked(no-author-repo): no author repo resolves for invtweaks, so no hosted pipeline could be prepared and no in-game leg ran), no frames, no visual claim
CI: backend=github (ROUTE_BACKEND=github from availability-aware least-utilization; no hosted run dispatched: no author repo resolves for invtweaks); single backend: no other backend tried

## Next slice

**Prove the `/OTHER` family in game once an author repo exists** — the coverage row is now
`blocked(no author repo)` for the in-game leg, with its unit rules green and its harness family
written. Exact gap line (this section's in-game bullet): the `FAMILY=other-fallback` legs are
unrun. It fits the `client`/`inventory-read` tier (no new game surface: the same command, menu and
inventory reads). The in-game assertion to run on the first hosted pipeline: seed stone in slot 9
and apple in 10, `ctl chat "/invtweaks other D9-A1"`, `ctl chat "/invtweaks rules"` reads
`other: D9-A1`, `ctl chat "/invtweaks sort"`, then parsed `ctl inventory` must show
`35=minecraft:apple`, `34=minecraft:stone`, `9` and `10` empty; the unmodded control keeps 9/10;
`SELFTEST=other-fallback` asserts the default order (apple in 9) and must end `EXIT:1`.
After that, the remaining unproven rows are the sort-order modes' `CREATIVE`/`NAME` half
(client-only data) and the client-only auto-refill/quick-view/keybind/GUI families.

## Slice — /OTHER in-game top-up at ee172b7: blocked(no-author-repo) (2026-12-24)

Skills: superpowers/using-superpowers, writing-plans, test-driven-development, systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices

- **Goal:** prove the `FAMILY=other-fallback` legs in game at the ee172b7 campaign pin:
  `/invtweaks other D9-A1`, rules read-back `other: D9-A1`, `/invtweaks sort` → parsed
  `35=minecraft:apple`, `34=minecraft:stone`, slots 9/10 empty, unmodded control keeps 9/10,
  and `SELFTEST=other-fallback` asserts the default order (apple in 9) and must end `EXIT:1`.
  Gate record: `ports/_shared/evidence/invtweaks-topup-2026-12-24/topup-gate.log`.
- **Pin:** Horizon `ee172b7b26ebc080a62d0914363e5e3c4de68c84` + mixins
  `4b21053b491513f3991272cca1898e39889de06c`, launcher 0.2.123, game 26.4.1.
  Re-cut applied first: `ports/tools/repin-port.sh invtweaks --bump patch --apply` →
  `horizon-mod.toml` 0.1.8 → **0.1.9**, `[native]` game 26.3 → 26.4.1, horizon
  7ec3f5b → ee172b7, mixins e59da909 → 4b21053b; `.horizon/sdk/` restaged with
  `.horizon/sdk/build = ee172b7b26ebc080a62d0914363e5e3c4de68c84`; `Cargo.toml`
  version aligned to 0.1.9; README build pin updated.
- **Pin symbols re-derived at ee172b7** (`ports/invtweaks/.horizon/sdk/surface.json`):
  `hook:register_commands`, `hook:player_command`, `handle:PlayerRef::inventory_slots`,
  `handle:PlayerRef::set_inventory_slot`, `handle:PlayerRef::container_menu`,
  `handle:MenuRef::slot`, `method:prelude::ConfigServerHost::world_data_files`,
  `method:ConfigFiles::read`, `method:ConfigFiles::write` are all present → not pin-blocked.
- **Gates:** `licence-gate.py invtweaks` exit 0 (`Apache-2.0 status=pending -> dispatchable`);
  `dispatch-gate.py invtweaks` exit 0 (`registry -> not on main: a first publication`);
  `precheck-mod.py invtweaks` exit 0 (jar licence Apache-2.0 rank 0).
- **Registry/PR state (read-only):** GitHub `horizon-rust/horizon-mods` main has no
  `mods/invtweaks.toml` (HTTP 404); `gh pr list --state open --search invtweaks` returned
  `[]`. Last recorded GitLab state stands: open MR !1950 `Add invtweaks 0.1.6`
  (2026-12-17). Versions 0.1.7/0.1.8/0.1.9 are unused by any entry.
- **Author repo:** `gh repo view AdLf0208/invtweaks` → GraphQL "Could not resolve to a
  Repository"; `git ls-remote https://github.com/AdLf0208/invtweaks HEAD` → "Repository
  not found"; `gh repo list AdLf0208 --limit 500` (171 repos) has no `inv`/`tweak`
  match beyond `cc_tweaked` and `wither_skeleton_tweaks`; `gh-slice.sh prepare invtweaks
  --dry-run` exit 1 with `no author repo resolves for invtweaks ... record 'Tier G skipped
  (no-repo)' — this helper creates NO repos`. `gh-slice.sh route invtweaks --kind full
  --dry-run` printed `ROUTE_BACKEND=github` / `GH queued: no eligible provider`; no hosted
  run was dispatched. No repo was created and no local fallback is licensed.
- **Harness changes (unrun):** `tools/e2e.sh` now defaults `FAMILY=other-fallback`;
  when the hosted workflow supplies `CONTROL_GAME`, the default leg runs the unmodded
  control first in the same transcript (`INVTWEAKS_CONTROL_CHILD=1 CONTROL=1` with a
  separate control socket, no screenshot) before the positive leg; the `other-fallback`
  SELFTEST block accepts `SELFTEST=other-fallback` (and generic `SELFTEST=1` for the push
  default) and its failure message carries both workflow markers (`(selftest: must fail)`
  and `(selftest, must fail)`); the EXIT-trap screenshot capture remains. `bash -n` exit 0.
- **Not rebuilt:** delivered package remains 0.1.8, 35,598 B, sha256
  `006eea8c1e7bc3316438ecf05b58c05bb7090443bf20e16ecb564d0d41b20291`;
  `verify-sdk-package.py invtweaks` is 0/1 because the re-cut 0.1.9 manifest no longer
  matches the 0.1.8 package (`horizon-mod.toml differs: rebuild from the final tree`).
  A hosted run is required to rebuild/deploy 0.1.9 at ee172b7.
- **Verdict:** `blocked(no-author-repo)` for the in-game leg; no screenshots could be
  captured. Gate state: `check-slice.py invtweaks --strict --shots` exit 0;
  `check-e2e-logs.py invtweaks --strict --shots` exit 1 (pre-existing `NO-SHOTS` debt on
  the old green container-override logs); `check-skills.py --notes --strict`, `--vision`,
  `--ci` exit 0; `verify-sdk-package.py` exit 1 (re-cut package mismatch above).

Visual: headless (blocked(no-author-repo): no author repo resolves for invtweaks, so no hosted pipeline could be prepared and no in-game leg ran), no frames, no visual claim
CI: backend=github (ROUTE_BACKEND=github from availability-aware dry-run; no hosted run dispatched: no author repo resolves for invtweaks); single backend: no other backend tried

## Next slice

**Prove `/OTHER` in game once the orchestrator creates `AdLf0208/invtweaks`** — the coverage
row stays `blocked(no author repo)` with its unit rules green, the 0.1.9 ee172b7 re-cut in
the tree, and the hosted harness prepared. Exact gap: no hosted pipeline can be prepared
without the author repo; the local fallback is not licensed. It fits the `client-ui`/`client`
inventory-read tier (no new surface: the same command, inventory and rules reads). The
in-game assertion on the first hosted run: seed stone in main slot 9 and apple in slot 10,
`ctl chat "/invtweaks other D9-A1"`, `ctl chat "/invtweaks rules"` reads `other: D9-A1`,
`ctl chat "/invtweaks sort"`, then parsed `ctl inventory` must show `35=minecraft:apple`,
`34=minecraft:stone`, slots 9 and 10 empty; the unmodded control keeps 9/10 (run first in
the same default transcript); `SELFTEST=other-fallback` asserts the default order (apple
in 9) and must end `EXIT:1`; the trap capture yields `default-other-fallback.png` for
read-open, sha256+verdict record, and local deletion. After that, the remaining unproven
rows are the sort-order modes' `CREATIVE`/`NAME` half (client-only data) and the
client-only auto-refill/quick-view/keybind/GUI families.

## Slice — /OTHER in-game proof at ee172b7 (2026-12-25)

Skills: superpowers/using-superpowers, writing-plans, test-driven-development, systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices

- **Pin/cut:** already re-cut at `ee172b7b26ebc080a62d0914363e5e3c4de68c84` + mixins
  `4b21053b491513f3991272cca1898e39889de06c`, launcher 0.2.123, game 26.4.1,
  version **0.1.9** (no double bump; main has no `mods/invtweaks.toml`, open GitHub PRs
  `[]`, so 0.1.9 is unused by any entry). Manifest `[native]` and `.horizon/sdk/build`
  verified against the pin before dispatch.
- **Host repo:** `AdLf0208/invtweaks` does not exist; used the campaign's explicit
  `GH_SLICE_REPO` override (`AdLf0208/moreoverlays`, root free of `assets/`/`data/`,
  branch `test/github-actions-invtweaks`), per the `bigreactors` precedent. The earlier
  `AdLf0208/extreme_reactors` attempt failed `cargo horizon-mod build` because its main
  carries foreign `assets/bigreactors/…` files; that branch was deleted.
- **TDD red → green:** red tree stubbed `Rules::other_order` and `movable_destinations`
  → hosted red **51667980556** (`fmt` EXIT:0; `test result: FAILED. 56 passed; 5 failed`;
  failing: `other_order_controls_the_condense_destinations`,
  `other_order_controls_the_sort_destinations`,
  `other_order_is_the_grid_order_without_the_hotbar`,
  `other_order_never_moves_the_hotbar_or_locked_slots`,
  `other_rules_parse_and_format_round_trip`; `EXIT:101`; e2e skipped by `needs: ladder`).
  Green tree restored verbatim (`runtime.rs` sha256
  `f0ecc610d52a05d26979c0f9a04725c93e1ebeecdd0e6822793a734939fa61ba`) → hosted green
  **51680941316** (conclusion `success`; `fmt` EXIT:0, 0 clippy warnings,
  `test result: ok. 61 passed; 0 failed`, two `cargo horizon-mod build` byte-identical,
  `check` EXIT:0 `invtweaks 0.1.9 (native-mod, format native-1/ee172b7…/4b21053b…, for
  26.4.1)`, `fits --build ee172b7…` `ee172b7  made for` EXIT:0).
- **Harness defects found and fixed in game:** (1) the control-child recursion `bash "$0"`
  failed after `cd "$SCRATCH"` on the hosted runner (`EXIT:127` in run 51670903394) — now
  resolves `E2E_SELF_PATH=$(readlink -f "$0")` before `cd`; (2) `SELFTEST=1` (workflow
  default) requires literal `(selftest, must fail)` — both parenthesised markers are now
  in the harness's `other-fallback` inversion, and dispatch sets
  `GHSLICE_SELFTEST_NAME=other-fallback`.
- **Package-tree drift fixed:** the first green run 51675034045 passed every ladder and
  in-game leg (`SHOT_GATE=PASS`, 1 frame) but packed the host repo's `LICENSE` (34,892 B
  final vs 31,716 B there); `verify-sdk-package.py` caught `differs: LICENSE`. The test
  branch's `LICENSE` was replaced with `ports/invtweaks/LICENSE` (commit `508207b3`) and
  the final green run **51680941316** rebuilt the package with `package matches the tree`
  and `verify-sdk-package.py invtweaks` 1/1.
- **In-game proof (run 51680941316, default + control + inverted SELFTEST):**
  `/invtweaks other D9-A1` → `invtweaks: /OTHER set to D9-A1 (27 main-inventory
  destinations)`; `/invtweaks rules` → `other: D9-A1`; `/invtweaks sort` → `sorted 2
  stacks into slots 9-35 (/OTHER order)`; parsed `ctl inventory` `35=minecraft:apple`,
  `34=minecraft:stone`, `9` and `10` empty → `PASS:` / `EXIT:0`. Unmodded control kept
  stone in 9 and apple in 10 → `PASS:` / `EXIT:0`. `SELFTEST=other-fallback` inverted
  default-order assertion (apple in 9) → `FAIL:` / `EXIT:1`.
- **Package:** `invtweaks.hmod` **34,892 B**, sha256
  **`e67be185c2459ef307dba0832ed7ad3982d09ab6ee360258aea9b8e45144d754`**, deployed from
  the hosted `hmod-package-51680941316` artifact (`BUILD_CMP=identical`).
- **Visual evidence:** `default-other-fallback.png` read-open in the same default leg;
  snowy Overworld spawn, empty hotbar (locked) and chat overlay naming `/OTHER set to
  D9-A1`, `other: D9-A1`, `sorted 2 stacks into slots 9-35 (/OTHER order)`; no
  contradiction with the parsed slot values. Verdict recorded in
  `ports/_shared/evidence/invtweaks/shots-51680941316/visual-verdict.txt`, `SHOT_GATE=PASS
  frames=1`, PNGs deleted (0 PNGs under `ports/_shared/evidence/invtweaks`).

Visual: screenshots read-open 1 frame(s), sha256 84b489d8b04168cc5a2891a33993c25ba536b6ce6d5a52831238ccb4e7415566, verdict recorded, PNGs deleted
CI: backend=github (ROUTE_DECISION backend=github kind=full runner_label=ubuntu-24.04; queue-backlog-bypassed admission on the final run with running 13/20 queued 21/20; no other backend tried); single backend: no other backend tried
- **Published:** first publication via `var/autopilot/publish.py invtweaks 0.1.9` →
  author repo `AdLf0208/invtweaks`, tag `invtweaks-0.1.9`, registry PR **#3993**
  (`Add invtweaks 0.1.9`); asset `invtweaks.hmod` 34,892 B, sha256
  `e67be185c2459ef307dba0832ed7ad3982d09ab6ee360258aea9b8e45144d754`.
- **Cloudflare release validation:** `ports/tools/cf-slice.sh validate-release invtweaks 0.1.9`
  → `ROUTE_DECISION backend=cloudflare kind=release_validation_result mod=invtweaks version=0.1.9 build=1eb75003-3acc-4329-9d6d-eac387aeda77 trigger=push_event outcome=success version_id=824d9690-b57f-4657-969c-29362ea44465 sha256=e67be185c2459ef307dba0832ed7ad3982d09ab6ee360258aea9b8e45144d754 size=34892`,
  `BUILD_UUID=1eb75003-3acc-4329-9d6d-eac387aeda77`,
  `VERSION_ID=824d9690-b57f-4657-969c-29362ea44465`,
  `LIVE_VALIDATION=PASS mod=invtweaks version=0.1.9 sha256=e67be185c2459ef307dba0832ed7ad3982d09ab6ee360258aea9b8e45144d754 size_bytes=34892`
  `EXIT:0`

CF: LIVE_VALIDATION=PASS mod=invtweaks version=0.1.9 sha256=e67be185c2459ef307dba0832ed7ad3982d09ab6ee360258aea9b8e45144d754 size_bytes=34892

## Next slice

**Prove the compacted `(selftest: must fail)` marker on all remaining e2e families and extend
coverage to the next unproven server-observable rule** — the `/OTHER` coverage row is now
`tested` with run 51680941316, while the remaining unproven rows are the sort-order modes'
`CREATIVE`/`NAME` half (client-only creative-tab / hover-name data, unavailable to the
server hook) and the client-only auto-refill/quick-view/keybind/GUI families. On the first
hosted run of e.g. `FAMILY=sort` with `SELFTEST_NAME=1`, assert that the inverted scrambled
order assertion fails `EXIT:1` with the literal `(selftest, must fail)` marker; no new
product code is needed unless a client→server keybind surface is stamped at a future pin.


## Slice — compacted selftest markers on all 10 families + `/OTHER` vertical grid and condense destination at ee172b7 (2026-12-25)

Skills: superpowers/using-superpowers, writing-plans, test-driven-development, systematic-debugging, verification-before-completion; BeautifulRust/rust-best-practices

- **Pin/cut:** Horizon `ee172b7b26ebc080a62d0914363e5e3c4de68c84` + mixins `4b21053b491513f3991272cca1898e39889de06c`, launcher 0.2.123, game 26.4.1; version **0.1.10** (0.1.9 was published and merged in PR #3993 at 2026-12-24T23:56:32Z, so 0.1.10 is the next unused version; the manifest `[native]` and `.horizon/sdk/build` stay at the pin, no re-cut of the pin was needed). 0.1.10 is not an evidence-only copy: the 0.1.9 archive was packed from the temporary `moreoverlays` override repo and omitted `LICENSE-NOTICE.md`, while the author repo now carries it, so the 0.1.10 package packs `LICENSE-NOTICE.md` too — a real package change (35,772 B instead of 34,892 B).
- **Gates:** `python3 var/autopilot/licence-gate.py invtweaks` exit 0 (Apache-2.0, rank 0); `dispatch-gate.py invtweaks` exit 0 (on main under us → Update); `precheck-mod.py invtweaks` exit 0. Registry `main` has `mods/invtweaks.toml` version 0.1.9 (`owners = ["AdLf0208"]`); open invtweaks PRs `[]`; 0.1.10 unused.
- **Host repo:** `AdLf0208/invtweaks` now exists (created by the 0.1.9 publication); branch `test/github-actions-invtweaks` carries the slice bytes; the adapted workflow adds a `family` dispatch input and uploads the `e2e-transcript-*.log` child logs.
- **Harness change (no Rust product code change; 61 tests unchanged):** `tools/e2e.sh` now defines `SELFTEST_MARKER='(selftest: must fail); (selftest, must fail)'` and a `selftest_fail` helper used by every family inversion, and every family accepts `SELFTEST=1` (the workflow's generic default) or `SELFTEST=<family>`. New `FAMILY=other-grid` leg proves the vertical `/OTHER` grid order (`D9-A1v`: apple in slot 35, stone in slot 26, 9/10 empty) and the `/OTHER` condense destination (`D9-A1`: 18+30 stone → slot 35 = 48), with an unmodded control and a default-order inverted SELFTEST. New `FAMILY=all` matrix mode runs all ten families as child legs (own log, socket and scratch home per child) and aggregates their exit statuses.
- **TDD red first (hosted 51685520579):** `FAMILY=sort`, `SELFTEST_NAME=1` on the old harness: default PASS/EXIT:0, control PASS/EXIT:0, inverted leg `FAIL: SELFTEST did not fail: the order was minecraft:apple,...` but WITHOUT the compacted `(selftest, must fail)` marker → the workflow SELFTEST step rejected it, e2e job `failure`; that red run is the fail-capable proof that the marker check is real.
- **Single-family greens (0.1.9 tree, before the 0.1.10 bump):** **51687669430** (`FAMILY=sort`), **51691616007** (`FAMILY=other-grid`), **51695294529** (`FAMILY=quickstack`) — each `conclusion=success`, `JOBS ladder=success e2e=success`, default + control `PASS:`/`EXIT:0`, inverted SELFTEST `FAIL:`/`EXIT:1` with `((selftest: must fail); (selftest, must fail))`, `SHOT_GATE=PASS frames=1`; each frame read-open and deleted, verdicts in `shots-<runid>/visual-verdict.txt`.
- **Final matrix green (0.1.10, branch `959176486bdf43bbe675df73ee9af36a29a8b001`, `FAMILY=all`, `SELFTEST_NAME=1`):** hosted run **51710234148**, `conclusion=success`, `JOBS ladder=success e2e=success`:
  - ladder: `fmt` EXIT:0, clippy 0 warnings EXIT:0, `test result: ok. 61 passed; 0 failed` (plus the 0-test bin/doc target), package build x2 `BUILD_CMP=identical`, `cargo horizon-mod check` → `invtweaks 0.1.10 (native-mod, format native-1/ee172b7b26ebc080a62d0914363e5e3c4de68c84/4b21053b491513f3991272cca1898e39889de06c, for 26.4.1)` `CHECK_EXIT=0`, `fits --build ee172b7…` → `ee172b7  made for` `FITS_EXIT=0`.
  - default leg: all 10 families `PASS:`/`EXIT:0` with the unmodded control first (10 control `PASS:` lines): quickstack, sortcontainer, container-override, other-fallback, other-grid, throw, condense, frozen-rules, config-rules, sort.
  - inverted SELFTEST leg (`SELFTEST_NAME=1`): all 10 children `EXIT:1` with `FAIL: SELFTEST did not fail: ... ((selftest: must fail); (selftest, must fail))` — sort's `the order was ...`, quickstack's `player stone was 0`, throw's `stone slots were ''`, sortcontainer's `container order was ...`, container-override's `slot 303 was minecraft:coal, and the range did not reach it`, condense's `slot 9 was 48`, frozen-rules' `player stone was 8`, config-rules' `slot 9 was minecraft:stone`, other-fallback's `slot 9 was ''`, other-grid's `slot 9 was ''`; matrix parent printed `MATRIX SELFTEST: all families failed on their inverted assertion with the compacted marker` and exited 1, accepted by the workflow.
  - `SHOT_GATE=PASS run=51710234148 mod=invtweaks frames=10`.
  - other-grid in-game assertions (parsed `ctl`): `/invtweaks other D9-A1v` → `invtweaks: /OTHER set to D9-A1v (27 main-inventory destinations)`; `/invtweaks rules` → `invtweaks: other: D9-A1v`; `/invtweaks sort` → `invtweaks: sorted 2 stacks into slots 9-35 (/OTHER order)`; `ctl inventory` shows `slot 35 = minecraft:apple`, `slot 26 = minecraft:stone`, slots 9/10 empty; then `/invtweaks other D9-A1` with 18+30 stone → `invtweaks: sorted 1 stacks into slots 9-35 (/OTHER order)`, `slot 35 = 48 stone`, `slot 9 = 0`, `slot 10 = 0`; unmodded control kept 9/10 (stone/apple).
- **Package:** `invtweaks.hmod` **35,772 B**, sha256 **`2bb784b2f931ef686edfa4c057b8b9d0aea82dee86305c80c419969ddc6bbe85`**, deployed from hosted `hmod-package-51710234148`; `verify-sdk-package.py invtweaks` **1/1** (package matches the tree, 61 tests, 0 clippy warnings, check/fits logs, skills gate PASS).
- **Visual evidence:** 10 frames read-open individually from `shots-51710234148/` (condense, config-rules, container-override, frozen-rules, other-fallback, other-grid, quickstack, sortcontainer, sort, throw) against each family's parsed assertions; verdict with all sha256 hashes in `ports/_shared/evidence/invtweaks/shots-51710234148/visual-verdict.txt`; PNGs deleted (0 PNGs under `ports/_shared/evidence/invtweaks`).
- **Coverage:** `/OTHER` vertical grid + condense destination now `tested` (new coverage row); compacted selftest marker proven on all ten e2e families; remaining unproven rows are client-only only: CREATIVE/NAME sort order (client-only creative-tab / hover-name data), auto-refill, quick-view, keybinds and GUI buttons/textures/JEI.

Visual: screenshots read-open 10 frame(s), sha256 d123e01ad76aa5c3f24a2212c703a1401a8f58bccc8aa6a62c0a3158995cde71, 572b2ce4057524035af7c562ccf8b4349bd52b1d7e47cbdd15a41214f02d38db, a7250611cbf39a19ba3887378d01cbdec7fdf3626240a71398c040bc00c99806, fa9c5621be43d91aae05eb8360ff0c3d58ae476249c89b3cd526b1192ecc3e15, eef5748b9d8df9738d8770147c388d3212bd2a99ad89d8a8d8e86d728445f57e, 68051fdb427a231696b92b7f6b411a4b740983d9b1f418af26ee7836990fc2cb, 79366a20c8208bb148dfc3a67d2c9167a2d7cf6044487e45878cf05ceb9b3e06, c97fa155958725323b8372a6f4803680939084fa45618b68b352c158b7b1d937, a3e45746438353d743c9a3938460d1c9c20f6096790baa94e8f42eb2815abf41, 573d8b233cab5d7892c33b2acd1893a99d2b67363aa1d069a7ae7808cbf0b9c1, verdict recorded, PNGs deleted
CI: backend=github (ROUTE_DECISION backend=github kind=full runner_label=ubuntu-24.04; hosted run 51710234148 on AdLf0208/invtweaks test/github-actions-invtweaks; single backend: no other backend tried)

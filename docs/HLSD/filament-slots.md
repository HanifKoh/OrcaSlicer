# Filament slots and per-N array sizing

## Why it exists

A print carries settings that come one per *something*: one value per extruder
(`nozzle_diameter`, `retraction_length`), one per filament (`filament_diameter`,
`filament_colour`), one per extruder-variant slot (`machine_max_*`), one per
filament slot of the project (`filament_map`, `filament_is_mixed`). Every consumer
indexes those arrays by an extruder or filament id, and a value read past the end of
an array is a crash somewhere far from the code that left it short: multi-material
segmentation sized its state from `filament_colour` while the painting carried ids up
to `filament_diameter.size()`, the wipe tower and the brim read `filament_colour` by
the id the grouping handed them, the CLI's flush-volume rebuild read the project's
colours at the project's length after it had loaded more filaments.

The counts used to be derived in four places from four arrays, and the arrays were
sized in as many places by hand. This design gives each count one owner and each
array one sizing path, so a short array cannot reach a consumer, and a new per-N
option is sized everywhere once it is classified.

## The two layers

The slicer sees a flat `DynamicPrintConfig`; the GUI and the CLI assemble it from a
printer, a process and one filament preset per slot plus the project's own per-slot
arrays. The two layers size arrays at different times and from different counts, so
each has its own rule.

| Layer | Count owner | Sizing path | When it runs |
|---|---|---|---|
| Config (libslic3r) | `axis_counts()` reads extruders from `nozzle_diameter`, filaments from `filament_diameter`, variants from the variant lists | `DynamicPrintConfig::enforce_cardinality()` | `Preset::normalize` at load (plain per-filament options), `Print::apply` for the slice, the CLI after its filament merge |
| Bundle (`PresetBundle`) | `num_filament_slots()` is the length of `filament_presets` | `set_num_filaments`, `insert_filament_slot`, `set_num_physical_filaments`, `update_num_filaments` | Whenever a slot is added, inserted or removed |

The bundle produces `filament_diameter` with one entry per slot when it assembles the
full config, so the config layer's filament count is the bundle's slot count by
construction. The config layer still enforces at `Print::apply`, because projects and
presets written by other tools, and the CLI's own merge, reach it without the bundle.

## Config layer: one declared cardinality per option

`PrintConfigCardinality` classifies every vector option into one `ConfigCardinality`:
`PerExtruder`, `PerFilament`, the three variant classes and their dual form, `Scalar`
(owner-sized or fixed-shape vectors the sizer leaves alone) and `Custom` (vectors that
are not per-N: matrices, geometry, bookkeeping lists). The classification is built from
the option sets the other subsystems already own (`printer_extruder_options`,
`Preset::filament_options()`, the variant sets), plus two lists of the bundle's own:
the per-filament project keys that are not filament-preset fields and the explicit
`Custom` list.

`enforce_cardinality()` resizes every per-N option to `expected_size(cardinality,
counts)`: a short array is extended by repeating its first value (the option's default
when it is empty), a long one is cut to the count. `Scalar` and `Custom` options are
never touched.

Classification is complete by construction: the `[Cardinality]` test walks every
vector option in `print_config_def` and fails on one that is neither per-N nor listed
as `Custom`. Porting a feature that adds a per-filament or per-extruder vector option
therefore means adding it to the right set once; it is then sized at load, at apply
and in the CLI without any further code.

## Bundle layer: the slot list and its arrays

A project has `num_filament_slots()` filament slots. `filament_presets` names the
preset of each slot, and every array named in `PresetBundle::filament_slot_keys()`
holds exactly one value per slot:

- `filament_colour`, `filament_colour_type`, `filament_multi_colour`
- `filament_map`, `filament_nozzle_map`, `filament_volume_map`
- `filament_is_mixed`, `filament_mixed_components`, `filament_mixed_sublayer_ratios`,
  `filament_mixed_gradient`, `filament_mixed_gradient_range`,
  `filament_mixed_gradient_curve`, `filament_mixed_gradient_per_part`

plus the AMS colour list `ams_multi_color_filment`, which is not a config option.
Every config key in the list is `PerFilament` in the cardinality classification, and a
test holds the two lists to that.
Physical filaments come first; mixed-colour slots, which are virtual and have no
nozzle of their own, sit at the tail. `num_physical_filaments()` is the slot count
minus the mixed flags. `filament_slot_mismatches()` lists the arrays whose length is
not the slot count, and `filament_slots_consistent()` is true when it is empty.

Four operations change the slot count. Growth goes through one private resize,
`resize_filament_slot_arrays`, that walks `filament_slot_keys()` and seeds every new
entry; removal walks the same list and erases one entry from each array.

The writers that replace the whole slot list end with the same resize, so the arrays
hold one value per slot:

- The project loader pads the seven mixed-colour arrays of an older project
  (`filament_is_mixed` and the six `filament_mixed_*`) with
  `resize_mixed_filament_metadata`, then sizes the other arrays to the file's
  filament count: a file writes each array at its own length.
- A selection restored from the app config (`load_selections`, `update_selections`)
  is sized to its preset list: the colour packs come back at the length they were
  saved with, and the nozzle maps are not saved and start on their defaults.
- The AMS sync sets the mixed tail aside, sizes the arrays to the synced physical
  slots, and puts the tail back behind them; a mixed slot keeps its volume and nozzle
  maps and its mix settings. The sync records each mixed slot's move as a slot
  relocation, and each physical slot it removed as -1, so objects painted with a mix
  follow it to its new slot and nothing that named a removed slot lands on the mix.

A writer that sets one slot's value (the sidebar's colour picker, a combo's AMS colour,
the global nozzle maps) writes into the slots the arrays hold and never resizes them.

- `set_num_filaments(n, colour)` grows or shrinks at the raw tail. It is the right
  call for a mixed slot (which belongs at the tail) and for plain growth or shrink
  without a mixed tail. It refuses a shrink while there are mixed slots, because the
  cut would take the mixes instead of filaments.
- `insert_filament_slot(pos, colour)` adds one physical slot at `pos`, copying the
  preset of the slot before it, and returns the old-to-new index of every slot it
  pushed up. The sidebar inserts ahead of the mixed tail with it and re-points the
  model from the answer with `remap_model_filament_slots`.
- `set_num_physical_filaments(n)` brings the physical filaments to `n` and keeps the
  mixed tail last: growth inserts each slot ahead of the tail, up to the 64 slots a
  project holds (`MAXIMUM_EXTRUDER_NUMBER`), and a shrink removes the last physical slots
  the way a delete removes one. The mixed slots move with the count, and the moves are
  recorded for the owner of the model.
- `update_num_filaments(idx)` removes one slot and remaps the mixed components that
  referenced the slots behind it.

A slot added without a colour takes the next colour of the fixed palette, which lives
in the bundle (`next_filament_colour()`) so the GUI, the project load and the tests
draw from one sequence. Which slots are new is decided by the colour array's length,
not by the preset list: a bundle that has not been given its selections yet runs the
preset list ahead of the arrays, and its default colours must survive.

### Normalising the slots

A writer that leaves a slot array out of step with the slot count is a bug, and the
array is read past its end by the sidebar, the AMS dialogs, the flush dialog and the
colour pickers, which index the bundle's arrays by slot before any slice sizes them.
`normalize_filament_slots()` is the net under the writers above: it puts the arrays
back in step and logs the ones it repaired. The bundle's entry points that rewrite the
slot arrays call it before they return: `load_selections`,
`update_selections`, the project load (`load_config_file_config`), `sync_ams_list`,
`reload_local_bundle` and `restore_selection`. `set_num_physical_filaments`,
`set_num_filaments`, `insert_filament_slot` and `update_num_filaments` call it before
they insert or remove slots, because the insertion keeps each array's values up to the
colours' length, the removal erases one value by position, and both count the mixed
flags. On a consistent bundle it costs one length comparison per array.
A bundle without selections has no slots and is left alone.

The repair keeps every value an array has. An array does not say which slot a missing
value belonged to, so the repair takes it to be a physical slot's, the slot a writer
adds:

- In every array and the AMS list the missing value goes ahead of the mixed tail (the
  trailing run of mixed flags), and the tail stays last. All arrays take the same
  position, so a slot's colour, maps and colour pack stay together. If the value was a
  mixed slot's instead, the values of the slots behind it shift by one; only the writer
  can put that right, so the repair counts as a writer bug either way.
- It is seeded as a new slot's: the next palette colour, colour type 1, extruder 1,
  nozzle map 0, standard flow, the slot's colour as its colour pack, empty mixed
  metadata and an empty AMS colour list.
- An extra value is cut at the end, where every reader already stops.

Each distinct mismatch (array, length, slot count) is logged once as an error, with the
values a long array lost. `filament_slot_repairs()` counts the calls that had something
to repair and `last_filament_slot_repair()` lists what the last one found, so a test can
hold a writer to leaving the slots in step.

### Slot count and nozzle count

A project filament slot represents a material selection. The number of slots is
independent of the printer's nozzle count: a printer may run fewer materials
than it has nozzles when a tool is unused, or more materials than it has nozzles
when several materials feed the same path.

The sidebar lets the user add and remove slots. An FFF project retains at least
one slot. Changing the printer's extruder count does not add or remove slots,
and saved filament selections are restored at their saved length.
Mixed-filament slots are virtual slots in the same list.

The filament list and its per-slot settings, such as colours and filament maps,
must remain aligned as slots are added or removed. Purge volumes have a
filament-by-filament matrix for each nozzle, so their layout depends on both
the slot count and the nozzle count.

`set_num_physical_filaments(n)` and an AMS sync that changes the physical count keep
the mixed tail last, so the mixed slots move with the count, and the model's
references must follow. The bundle has no model, so it records the moves
(`take_pending_slot_relocations()`, old to new index, -1 for a slot it removed), and
the owner of the model applies them with `Plater::apply_filament_slot_moves`, which
also moves the plates' filament maps and the process preset's feature filaments.
`remap_model_filament_slots` follows every reference a model makes to a slot: the
`extruder` and the feature and support filament options of materials, objects, parts
and height ranges, the painted facets and the plates' tool changes. For a removed
slot, objects and parts on it go to the first filament, its paint is cleared, the
feature and support filament options and a height range's `extruder` naming it are
erased, so they fall back to the default, and its tool changes are dropped, as a
delete without a replacement does. Paint holds slots 1 to 32 only, so the paint of a
slot moved past 32 is cleared, whichever writer moved it. `Plater::load_files` hands a
parsed project's plate tool changes to the plater only after the published-3MF
relocations have re-pointed them.

`Plater::apply_filament_slot_moves` is the GUI's side of a change the bundle made on its
own, for both callers: it takes the recorded moves, removes the plates' map entries of
the physical slots that went, gives each new physical slot a plate map entry at its own
position (`PartPlate::on_filament_added(slot)`, through `insert_plate_filament_slot`), so
a mixed slot keeps the per-plate filament, nozzle and volume map it had, and re-points
the model and the process preset's feature filaments. The geometry import then sizes the
sidebar through `Plater::sync_filament_slots_from_bundle`; the AMS sync does its own.

A geometry-only import (a 3MF without settings, or one whose settings are skipped, and a
Prusa project) names the filaments of its source by extruder id, and those are physical:
no mixed definition comes with it. `Plater::load_files` grows the project's physical
filaments to the highest id the imported objects use with `set_num_physical_filaments`,
so an id that named one of the project's mixed slots names a filament of its own
afterwards, and the objects already in the project follow the mixes they use.

## The flush matrix

`flush_volumes_matrix` is `Custom`: one block of `filaments²` cells per nozzle, so no
single count sizes it. `resize_flush_volumes_matrix` (PrintConfig.cpp) brings it to a
filament and nozzle count while keeping the cells of the pairs and nozzles the old
layout shares with the new one; a new cell is the sum of the pair's per-filament flush
volumes. `update_multi_material_filament_presets()` and the CLI both use it, so a project's authored pairs
survive whichever way it is opened, except where the CLI rebuilds the matrix from the colours (below).

## CLI

The CLI builds its config from the project and the loaded presets itself, without a
bundle. After its filament merge it calls `enforce_cardinality()`, so the flush-volume
code, the filament grouping and every other consumer that runs before `Print::apply`
see arrays of the loaded filament count, and it resizes a project's flush matrix with
the shared helper. The filament count comes from `filament_diameter`, which a loaded
filament preset may leave out, so a short or missing diameter list first grows to the
filament count, the missing values following the first filament (the default when none
has one). The mixed-slot arrays are padded with their defaults first, so a mix in the
first slot is not replicated, and their loaded length still feeds the "mixed slot
without a filament" check. A second `enforce_cardinality()` runs after the defaults
merge, because an option no preset or project defined arrives there as a single value
and the exported project must hold every array at its full length whichever way it was
assembled. Before the first pass a palette shorter than the filaments is padded with
white, a short `filament_multi_colour` from each slot's own colour and a short
`filament_colour_type` with a single colour, as the bundle seeds a new slot, so the
cardinality does not copy the first filament's values onto the others. A palette that
was short also has the flush matrix rebuilt from the padded colours, as do
`--filament-colour`, the colours of a coloured OBJ, a missing matrix and a changed
extruder count or nozzle volume type; otherwise the project's matrix is resized,
keeping its pairs.

A project with mixed slots given more `--load-filaments` than it has slots takes the
extra filaments as physical ones, ahead of the mixed tail, as the GUI adds a filament.
The CLI assembles the config in load order first, with the extra filaments at the end,
and then moves the mixed slots behind them with `reorder_filament_slots`: every
per-filament list moves with its slot (the variant-expanded ones by
`filament_self_index`, the preset columns, the flush matrix and vector), and the mixed
components, the feature filament ids and a plate's print sequences follow the filaments
they name. A list it cannot lay out is left in place and logged. The `filament_dev_*`
lists hold a run of their own length per filament, so the CLI lays them out again from
the filament configs in the new order. The command line options, the plates' own maps
and print sequences and the model (`remap_model_filament_slots`) move the same way. The
extra filaments therefore print with the tool numbers of the slots ahead of the mixes.

## Tool addressing

On a non-Bambu printer without `single_extruder_multi_material`, a filament
slot is addressed as the physical tool of the same number:
`GCodeWriter::toolchange()` writes `T<slot>`, and `ToolOrdering` maps filament
`i` to extruder `i`. A used slot past the configured tool count can therefore
name a tool the machine does not have.

On a multi-tool printer of this kind, deleting or merging a physical slot before
another physical slot asks for confirmation: later slot numbers, and therefore
their tool numbers, will shift. Cancel leaves the slots unchanged.

`Print::validate()` adds a non-blocking warning for that case. It uses
`Print::extruders()`, so the wipe-tower filament is included, and adds plate
tool changes that match `ToolOrdering`'s mode, sequence and index conditions.
A change stored above the final printed layer is not filtered at validation
time and can still warn.
Mixed slots are expanded to their physical components first, so a virtual slot
does not warn on its own. The GUI shows the warning through the existing
validation notification, and the command-line slicer logs it; both continue
slicing.

Single-extruder multi-material (MMU) printers and Bambu Lab printers are exempt.

On a Bambu Lab printer, G-code addresses a filament and a nozzle with
`M1020 S<filament> H<nozzle>`. Filament grouping assigns filaments to available
nozzles and falls back to the master tool when no better nozzle match exists. A
single-extruder multi-material printer feeds every filament through its shared
nozzle.

Published 3MF material import has its own capacity and placeholder rules; slot
count independence does not change those rules.

## Tests

- `[Cardinality]` (`tests/libslic3r/test_printconfigcardinality.cpp`): the
  classification is complete, `enforce_cardinality` extends and cuts to the declared
  length, `Preset::normalize` sizes the plain per-filament options, the shipped profile
  corpus satisfies the invariant.
- `[FilamentSlots]` (`tests/libslic3r/test_filament_slots.cpp`): every slot array
  follows the preset list through growth, shrink, insert and delete; an insert ahead of
  the mixed tail reports the move; new slots draw from the
  palette; a bundle without selections keeps its default colour; the flush matrix
  resize keeps the pairs and nozzles the old layout had; the normaliser reports each
  array out of step, seeds what is missing, keeps the mixed tail last and counts its
  repairs; the selection load, the project load, the AMS sync, a delete, the physical count call
  and a refused shrink leave it nothing to
  repair, and a sync with a mix behind a High Flow slot keeps every slot's values on
  that slot; the physical count grows and shrinks with the mixed tail last and the model
  following, and puts a value missing from an array ahead of the tail first; an imported
  object naming a mixed slot gets a filament of its own; a shrink across the mixed tail
  is refused; a plate's maps take an inserted slot at its position; moving or removing a
  slot re-points every reference the model makes to it; the CLI's reorder moves every
  per-filament value and renumbers the references and a plate's print sequences.
- `[MismatchSweep]` (`tests/fff_print/test_cardinality.cpp`,
  `tests/libslic3r/test_filament_slots.cpp`): a three-filament, two-extruder config has
  one array at a time given the wrong length, or one map entry an out-of-range value.
  `Print::apply` must size every per-N option to its declared length, and the count
  sources, the `Custom` options with a shape of their own (`flush_multiplier_fast` under
  the Fast prime-volume mode too) and the slot arrays must slice or be refused cleanly;
  the bundle's slot writers must bring a mis-sized slot array back to the slot count.
  The cases that crash are listed in the test and left out. A case a plain build reads
  out of bounds without crashing runs only in the hidden `[MismatchSweepFull]`, which
  slices every case, and the Sanitizer Nightly workflow runs it under AddressSanitizer,
  which reports those reads.
- `[FilamentMixer]` and `[Published]` (`tests/libslic3r/test_preset_bundle_loading.cpp`):
  the mixed-slot and published-3MF flows on top of the same operations.
- `[FilamentSlots]` in the same file: a loaded project, a restored selection and an AMS
  sync hold one value per slot in every array, and an AMS sync that changes the slot
  count with a mix present leaves the normaliser nothing to repair.
- `cli_short_palette` (`tests/cli/test_cli_short_palette.sh`): a two-filament project
  carrying one colour and a three-filament matrix slices on the CLI and exports one
  colour per filament with the matrix rebuilt from them; a one-filament project given two
  filaments slices with two and a matrix rebuilt from both colours; a short colour pack
  and colour type list take the slot's own colour and a single colour.
- `cli_mixed_overload` (`tests/cli/test_cli_mixed_overload.sh`): a project of two
  filaments and a mix, naming the mix by the cube's extruder, object and part feature
  filaments, a height range and the plate's first-layer order, given a fourth filament
  exports the extra filament in the third slot and the mix in the fourth with every
  reference on it, and the per-filament lists of the same layout loaded directly.

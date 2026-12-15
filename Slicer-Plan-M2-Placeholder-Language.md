# M2 plan: placeholder language and custom G-code

> Status: done (#21 closed via #102 / PR #117). Source of truth for the M2 test-first plan.

## Goal

A native placeholder evaluator and custom-G-code expander that turns the
PrusaSlicer 2.9.7 templates into the same text PrusaSlicer emits, with the
same variables at every expansion point.

## Tasks

1. **Placeholder template language (#22).** Hand-written lexer/parser for the
   2.9.7 grammar (text blocks, `{...}` macros, `[legacy]`, expressions,
   ternary, `if/elsif/else/endif`, `repeat`, `local`/`global`, initializer
   lists, `one_of`, `interpolate_table`, regex literals, string escapes) and
   an evaluator matching `PlaceholderParser.cpp`: coercion, suppression of
   untaken branches, scopes and outputs, legacy serialization, nil rules and
   `Parsing error at line N:` messages. Tests: the 154 cases of
   `tests/libslic3r/test_placeholder_parser.cpp`; 149 pass, 5 stay ignored
   until `OptionDef::ratio_over` and `Flow::extrusion_width` land.
2. **Custom G-code sections (#23).** One expander per point, named and fed as
   `GCode.cpp` does: `start_gcode`, `end_gcode`, `start_filament_gcode`,
   `end_filament_gcode`, `before_layer_gcode`, `layer_gcode`,
   `toolchange_gcode`, `color_change_gcode`. The caller supplies the dynamic
   variables (`first_layer_print_min`/`max`/`size`/`convex_hull`,
   `print_bed_*`, extruder/tool counters, filament accounting, `position`,
   `zhop`, `e_position`, `e_retracted`, `e_restart_extra`, and the per-point
   `layer_num`, `layer_z`, `max_layer_z`, `filament_extruder_id`,
   `previous_extruder`, `next_extruder`, `toolchange_z`,
   `color_change_extruder`). Tests: per-point override sets, the seven
   matrix placeholder expressions and the five language fixtures, plus a
   recorded oracle of the expanded template text for the nine gate cases.

## Gate

The full `start_gcode` and `end_gcode` templates of every `smoke` and
`placeholder` case, expanded by the library with the variables the reference
used, equal the golden sections with `M73` lines removed (`cargo test`,
`crates/slicer-conformance/tests/custom_gcode_goldens.rs`, #102); the
upstream placeholder tests pass.

The section-level CLI check (`starstar-conformance check --sections start_gcode,end_gcode --filter '^(placeholder|smoke)/'`)
moved to the M7 gate (2026-12-14), because full-section output requires the
`starstar-slicer` binary, layers, `M73`, and default arrange.

## Corpus notes

`matrix.toml` hardcodes the seven placeholder expressions; the design table's
`corpus/placeholder/*.txt` files are language fixtures, not gate cases.
`strings.txt`, `rounding.txt`, `repeat.txt`, `vector.txt` and `is_nil.txt`
use syntax the 2.9.7 parser does not accept and must not become extensions.

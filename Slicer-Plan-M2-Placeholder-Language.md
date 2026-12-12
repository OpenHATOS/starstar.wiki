# M2 plan: placeholder language and custom G-code

> Status: in progress. Source of truth for the M2 test-first plan.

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

## Gate status

The milestone gate remains:

```text
starstar-conformance check --candidate <binary> \
  --sections start_gcode,end_gcode \
  --filter '^(placeholder|smoke)/'
```

It compares the whole section, not the expanded template. The `placeholder`
cases splice `M73` lines from the time estimator into the start and end
templates, and the end section also contains `M73 P100`/`M73 Q100` and the
`; objects_info = {...}` line from default arrange. The smoke cases depend on
arrange for the polygon coordinates. The gate therefore cannot pass before:

- #39 provides the `starstar-slicer` binary the harness runs as candidate,
- #36 provides the file skeleton and the `objects_info` line,
- #33 and M3 provide real first-layer extents and layer Z,
- #40/M5 places `M73` on the same lines,
- M7 default arrange produces the smoke polygons.

#23 is the library half. Do not close #21 or the M2 milestone off the
library oracle; close them only when the command above exits 0.

## Corpus notes

`matrix.toml` hardcodes the seven placeholder expressions; the design table's
`corpus/placeholder/*.txt` files are language fixtures, not gate cases.
`strings.txt`, `rounding.txt`, `repeat.txt`, `vector.txt` and `is_nil.txt`
use syntax the 2.9.7 parser does not accept and must not become extensions.

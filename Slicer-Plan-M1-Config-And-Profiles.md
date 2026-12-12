# M1 plan: config and profiles

> Status: done. Source of truth for the M1 test-first plan.
>
> Gate evidence: every corpus flat file matches the reference `--save` byte
> for byte, the trailing `prusaslicer_config` block matches the reference
> golden, and the Flatpak compatibility gate covers every corpus printer
> (including MK4S HF0.4 and MINI IS).

## Goal

A native `starstar-slicer-config` that reads the Prusa Research vendor bundle,
resolves presets, evaluates compatibility conditions, and produces the same
flat configuration and trailing G-code config block as PrusaSlicer 2.9.7.

## Tasks

1. **Option schema (#16).** Dump `print_config_def` from 2.9.7 and commit it
   as `crates/slicer-config/data/schema.json`. Test: 547 options, key sorted,
   defaults and enum metadata present. The dump program is
   `crates/slicer-config/tools/schema_dump.cpp`.
2. **Values and INI serialization (#17).** Parse and write every option type
   exactly as `Config.cpp`: C++ `ostream` float formatting, numeric prefixes,
   `nil`, vectors, quoted string vectors, points, enums. Test: 83 recorded
   oracle cases in `tests/data/config_values.json`.
3. **Vendor bundle and inheritance (#18).** Parse vendor/user INI files,
   resolve `inherits` chains, multiple parents and abstract `*...*` sections;
   detect cycles. Test: every selectable preset in the shipped bundle resolves
   and MK4/MK4S values come from their parents.
4. **Compatibility conditions (#19).** Evaluate comparisons, regex (`=~`/`!~`),
   `and`/`or`/`not`, indexing and parentheses. Test: every vendor condition
   evaluates; compatible print lists equal the reference query for every
   corpus printer.
5. **Flat config and config block (#20).** Compose defaults plus print,
   filament and printer categories, apply normalization, settings ids and
   cumulative compatibility fields; emit the `prusaslicer_config` block.
   Tests: every `--save` flat file matches byte for byte; the config block
   matches a reference golden; preset and flat entry modes produce the same
   block.

## Corpus notes

The datadir must list `HF0.4` for MK4S, otherwise the reference silently
falls back to another visible printer for `--save`. Flat configs are
regenerated with `starstar-conformance expand` after datadir changes.

## Gate

```
cargo test -p starstar-slicer-config
cargo test -p starstar-slicer-conformance --test flat_config --test config_block
```

Both pass: all flat `--save` files and the config block match the reference.

## Exit criteria

`--save` output identical for every config-sweep case; the `config` section
identical in config-sweep (presets) and flat-sweep (flat INI).

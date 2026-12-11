# Interim Slicing and Thumbnails Implementation Plan

> Status: done (2026-12-11). Commits on `main` through 8a5b7a9; thumbnails backfilled into the MK4S and MINI cube files.

> Source of truth: this wiki page (by decision, the interim plan lives only in the wiki). Part of the [[Slicer]] project; do this milestone **before** [[Slicer-Plan-M0-Conformance-Harness]].

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (decided for this project) to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give starstar working slicing now, through a `starstar slice` CLI command that runs the local PrusaSlicer, and fix blank printer previews by rendering thumbnails into `.bgcode`/`.gcode` files in the CLI and in the API.

**Architecture:** A new library crate `starstar-printfile` (`crates/printfile`) holds model loading (moved out of `crates/gui`), a CPU thumbnail renderer, image encoders and thumbnail insertion for binary and ASCII G-code. The CLI gains `starstar slice`, which runs PrusaSlicer as a subprocess with a copied datadir, then inserts thumbnails. The API inserts thumbnails into uploaded slices that have none, and offers an endpoint (with a CLI command and an MCP tool) that backfills thumbnails into slices already in the library. The native slicer later replaces the subprocess (M9); the crate's G-code block code is reused there.

**Tech Stack:** Rust 2024 workspace; `image` 0.25 (png, qoi, jpeg), `flate2`, `crc32fast` (new) or `flate2::Crc`, `glam`, `stl_io`, `oxideav-step`/`oxideav-ifc` (moved from gui), `base64`, `clap`; PrusaSlicer 2.9.7 CLI (Flatpak or native).

**Spec:** this page's [Decisions](#decisions) section, plus [[Research-PrusaSlicer-Rust-Crate-2026-11-27]] (bgcode layout, thumbnails, profiles) and [[Slicer-Research-Native-Characterization]] (Flatpak and profile gotchas).

## Decisions

Made with the user on 2026-12-11:

1. **Slicing runs only in the CLI**, using the PrusaSlicer installed on the user's machine. The API and MCP do not slice until the native slicer (M9).
2. **Thumbnails run in the CLI and the API.** The API adds thumbnails to slices uploaded without them, and can backfill slices already in the library.
3. The PrusaSlicer reference for the native slicer stays 2.9.7 with Flatpak updates masked. `starstar slice` works with any 2.9.x and prints the version it used.

## Global Constraints

- `AGENTS.md`: work on `main`, commit after each task, do not push unless the user asks. Stage only your own files. Commits end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` (or your model's line).
- Keep `skills/starstar/` (`SKILL.md`, `references/commands.md`, `references/mcp.md`) up to date in the same task that adds a command, flag, endpoint or MCP tool.
- Verification before each commit: `cargo fmt --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace`; `npm --prefix web run typecheck && npm --prefix web test` when `web/` changes.
- PrusaSlicer discovery order: `--prusaslicer <path>` flag, then `STARSTAR_PRUSASLICER`, then `prusa-slicer` on `PATH`, then Flatpak `com.prusa3d.PrusaSlicer` (`flatpak run --filesystem=<work> --filesystem=<model dir> --command=prusa-slicer com.prusa3d.PrusaSlicer`).
- Work directories go under `$XDG_CACHE_HOME/starstar/slice/` (default `~/.cache/starstar/slice/`), **never `/tmp`**: the Flatpak has a private `/tmp`. Remove the work directory when the command ends, including on error.
- Printer aliases: `mk4` = `Original Prusa MK4 Input Shaper 0.4 nozzle`, `mk4s` = `Original Prusa MK4S HF0.4 nozzle`, `mini` = `Original Prusa MINI & MINI+ Input Shaper`. Any other value is passed as a preset name unchanged.
- Thumbnail sizes and formats come from the `thumbnails` config key in the file or the resolved config (MK4: `16x16/QOI, 313x173/QOI, 480x240/QOI, 380x285/PNG`). An empty or missing key means no thumbnails.
- Thumbnail look: orthographic view from azimuth 45° (front-right), elevation 35°; model fitted to the image with a 5% margin; Lambert shading with ambient 0.3 and the light at the camera; color = first `filament_colour` from the config, else `#ED6B21`; transparent background (JPG composites onto white).
- Binary G-code: thumbnail blocks (type 5, params `u16 format` (0 PNG, 1 JPG, 2 QOI), `u16 width`, `u16 height`, compression 0, CRC32 when the file header's checksum type is 1) go directly after the printer metadata block (type 3). Existing thumbnail blocks are removed first. All other blocks are copied byte for byte.
- ASCII G-code thumbnails use PrusaSlicer's comment format: `; thumbnail begin WxH LEN` (PNG), `; thumbnail_QOI begin ...`, `; thumbnail_JPG begin ...`, base64 in lines of at most 78 characters each prefixed `; `, then `; thumbnail end` (or `_QOI`/`_JPG`), each block surrounded by `;` lines, inserted after the blank line that follows line 1. `LEN` is the base64 length.
- The API never changes a file silently: an inserted thumbnail is recorded in the file's `note` as `thumbnails added by starstar`, and the upload response says so.

## Review Focus

1. **Model and slice disagree** (the setup revision's source is not the model that was sliced, e.g. a STEP where the slice came from a later STL): the backfill uses the source file of the slice's own model revision only, prefers STL over STEP, and skips with a reason when there is none. Test in Task 6.
2. **Corrupt or truncated `.bgcode` upload:** thumbnail insertion fails, the upload still succeeds unchanged, and `parsed` stays as the parser decides. Test in Task 6.
3. **PrusaSlicer reports success but writes nothing** (Flatpak `/tmp`, sandbox paths): `starstar slice` exits 1 naming the expected output path. Test in Task 4.
4. **User presets with the same name as a system preset, or names with `&`, `+`, `@`:** arguments are passed without a shell, never split, and the copied datadir includes `print/`, `filament/`, `printer/`. Test in Task 4.
5. **Huge models** (2M-triangle STEP): rendering stays bounded in time and memory (the renderer is O(triangles + pixels); the STEP limits from `crates/gui` stay). Test in Task 2 with a 200k-triangle generated mesh under 2 s in release.

---

## File structure

```
crates/printfile/
  Cargo.toml
  src/lib.rs           exports
  src/model.rs         moved from crates/gui/src/mesh.rs (load STL/STEP -> Mesh)
  src/step_repair.rs   moved from crates/gui/src/step_repair.rs
  src/render.rs        CPU rasterizer
  src/thumbnail.rs     ThumbnailSpec parsing, render + encode
  src/bgcode.rs        block reader/writer, config key lookup, insert_thumbnails
  src/ascii.rs         config key lookup and insert_thumbnails for .gcode
crates/cli/src/commands/slice.rs     `starstar slice`, `starstar slice profiles`
crates/cli/src/prusaslicer.rs        discovery, datadir copy, invocation
crates/api/src/library/thumbnails.rs upload hook and backfill
```

Modify: `Cargo.toml` (member, workspace deps), `crates/gui/Cargo.toml` and `src/lib.rs`/`viewport.rs` (use `starstar-printfile`), `crates/cli/src/args.rs`, `crates/cli/src/commands/mod.rs`, `crates/cli/src/commands/part.rs`, `crates/api/src/library/parts/files.rs`, `crates/api/src/routes/parts.rs`, `crates/api/src/mcp/tools/parts.rs`, `skills/starstar/**`, `README.md`.

---

### Task 1: Extract model loading into `starstar-printfile`

**Files:** Create `crates/printfile/{Cargo.toml,src/lib.rs}`; move `crates/gui/src/mesh.rs` → `crates/printfile/src/model.rs` and `step_repair.rs` with `git mv`; modify `crates/gui` to depend on the new crate.

**Interfaces:**
- Produces: `pub enum Format { Stl, Step }` with `Format::from_path(&Path) -> Result<Format, ModelError>`; `pub enum ModelError`; `pub struct Vertex { pub position: [f32;3], pub normal: [f32;3], pub color: [f32;3] }` (keeps `bytemuck::Pod`); `pub struct Mesh { pub vertices: Vec<Vertex>, pub skipped_faces: Vec<String> }`; `pub fn load(file: File, format: Format) -> Result<Mesh, ModelError>`; `pub fn load_path(path: &Path) -> Result<Mesh, ModelError>`. Visibility changes from `pub(crate)` to `pub`; behavior unchanged.

- [x] **Step 1:** `git mv` the two files, add `load_path`, make items `pub`, add the crate to the workspace; point `crates/gui` at it.
- [x] **Step 2:** Run `cargo test -p starstar-printfile -p starstar-gui`. Expected: the moved tests pass in the new crate and gui still builds and passes.
- [x] **Step 3:** Add test `load_path_reads_cube_stl` (`prints/cube-12mm/cube-12mm.stl` → non-empty `vertices`, multiple of 3). Run: PASS.
- [x] **Step 4: Commit** `refactor: move model loading into starstar-printfile`.

### Task 2: Thumbnail specs, renderer and encoders

**Files:** Create `src/render.rs`, `src/thumbnail.rs`.

**Interfaces:**
- Produces: `pub enum ImageFormat { Png, Jpg, Qoi }`; `pub struct ThumbnailSpec { pub width: u16, pub height: u16, pub format: ImageFormat }`; `pub fn parse_specs(value: &str) -> Result<Vec<ThumbnailSpec>, SpecError>` (comma-separated `WxH/FMT`, case-insensitive format, whitespace ignored, empty string → empty vec); `pub fn render(mesh: &Mesh, width: u16, height: u16, color: [u8;3]) -> image::RgbaImage`; `pub struct Thumbnail { pub spec: ThumbnailSpec, pub data: Vec<u8> }`; `pub fn make_thumbnails(mesh: &Mesh, specs: &[ThumbnailSpec], color: [u8;3]) -> Result<Vec<Thumbnail>, EncodeError>`; `pub fn parse_color(value: &str) -> Option<[u8;3]>` (`#RRGGBB`, first entry of a `;`-separated list).

- [x] **Step 1: Write failing tests:** `parses_mk4_specs` (the MK4 string → 4 specs in order with formats `Qoi,Qoi,Qoi,Png`); `rejects_bad_spec` (`16x/QOI` → `Err`); `empty_spec_is_empty`; `cube_thumbnail_has_object_in_center_and_clear_corners` (cube STL, 313×173: center pixel alpha 255, all four corner pixels alpha 0); `render_is_deterministic` (two renders, equal bytes); `encodes_each_format` (PNG starts `\x89PNG`, QOI starts `qoif`, JPG starts `\xFF\xD8`; decoded dimensions match the spec); `parse_color_reads_first_entry` (`"#FF8000;#000000"` → `[255,128,0]`); `large_mesh_renders_quickly` (`#[ignore]` in debug; 200k generated triangles at 480×240 under 2 s with `--release`).
- [x] **Step 2:** Run `cargo test -p starstar-printfile thumbnail render` — FAIL.
- [x] **Step 3: Implement.** Rasterizer: transform vertices with the fixed camera from Global Constraints, fit the projected bounding box with a 5% margin, scanline/edge-function fill with an `f32` z-buffer, flat Lambert shading per triangle.
- [x] **Step 4:** Run — PASS.
- [x] **Step 5: Commit** `feat(printfile): render and encode G-code thumbnails`.

### Task 3: Thumbnail insertion for binary and ASCII G-code

**Files:** Create `src/bgcode.rs`, `src/ascii.rs`.

**Interfaces:**
- Produces: `pub fn config_value(file: &[u8], key: &str) -> Option<String>` in each module (bgcode: search printer and slicer metadata blocks, decompressing deflate; lines `key=value` or `key = value`; ascii: the `; key = value` lines in the trailing config block); `pub fn insert_thumbnails(file: &[u8], thumbs: &[Thumbnail]) -> Result<Vec<u8>, InsertError>` in each module; `pub fn has_thumbnails(file: &[u8]) -> bool` in each module; `pub enum PrintFileKind { Bgcode, Gcode }` with `pub fn detect(file: &[u8]) -> Option<PrintFileKind>` (`GCDE` magic → Bgcode; starts with `;` → Gcode) in `lib.rs`.

- [x] **Step 1: Write failing tests** against `prints/cube-12mm/*.bgcode` and a small hand-written ASCII fixture `crates/printfile/tests/fixtures/cube-head-tail.gcode` (header, two layers, a config block containing `; thumbnails = 16x16/QOI, 380x285/PNG`):
  - `reads_thumbnails_key_from_bgcode` (MK4S file → the MK4 spec string or that printer's value);
  - `mk4s_has_no_thumbnails_then_has_them` (`has_thumbnails` false; insert 4 → true; `crates/api` parser's `parse_file` on the result returns a PNG preview — call it through a dev-dependency on `starstar-api` or copy its check into the test);
  - `insert_keeps_gcode_blocks_identical` (every block of type 1 is byte-identical before and after);
  - `insert_replaces_existing_thumbnails` (MK4 file: 4 blocks before, still 4 after insert of 4, new data);
  - `crc_valid_after_insert` (every block's CRC32 checks);
  - `truncated_bgcode_is_error` (cut the file at 1000 bytes → `Err`);
  - ASCII: `ascii_insert_after_header_blank_line`, `ascii_lines_at_most_80_chars`, `ascii_replaces_existing_blocks`.
- [x] **Step 2:** Run — FAIL.
- [x] **Step 3: Implement.**
- [x] **Step 4:** Run — PASS.
- [x] **Step 5: Commit** `feat(printfile): insert thumbnails into bgcode and gcode`.

### Task 4: `starstar slice` in the CLI

**Files:** Create `crates/cli/src/prusaslicer.rs`, `crates/cli/src/commands/slice.rs`; modify `args.rs`, `commands/mod.rs`, `error.rs`; update `skills/starstar/SKILL.md` and `references/commands.md`.

**Interfaces:**
- Consumes: `starstar_printfile::{load_path, parse_specs, make_thumbnails, parse_color, detect, bgcode, ascii}`; the existing part upload code path in `commands/part.rs` (factor `PartCommand::Upload` handling into `pub(crate) fn upload_file(ctx: &Ctx, part: &str, local: &Path, opts: UploadOpts) -> Result<(), CliError>` and call it).
- Produces:
  - CLI: `starstar slice <MODEL> --printer <alias|preset> [--print <preset>] [--filament <preset>] [--set KEY=VALUE]... [-o <OUT>] [--ascii] [--no-thumbnails] [--prusaslicer <PATH>] [--datadir <DIR>] [--upload <PART> --setup <NAME> [--setup-rev N] [--profile P] [--replace]]`. Default output: `<model dir>/<model stem>.bgcode` (`.gcode` with `--ascii`); refuses to overwrite without `--force`.
  - `starstar slice profiles --printer <alias|preset> [--json]`: compatible print profiles and, per print profile, filament names.
  - `pub struct PrusaSlicer { program: Vec<OsString>, flatpak: bool, version: String }`; `PrusaSlicer::discover(flag: Option<&Path>) -> Result<Self, CliError>`; `fn run(&self, args: &[OsString], readable: &[&Path]) -> Result<std::process::Output, CliError>`.
  - `pub fn copy_datadir(src: &Path, dest: &Path) -> io::Result<()>`: copies `PrusaSlicer.ini`, `vendor/`, `print/`, `filament/`, `printer/`. Default source: `~/.var/app/com.prusa3d.PrusaSlicer/config/PrusaSlicer`, then `~/.config/PrusaSlicer`. Missing → `CliError::Usage("PrusaSlicer profiles not found: run PrusaSlicer's Configuration Wizard once, or pass --datadir")`.
  - Default presets: when `--print` or `--filament` is missing, run `--save <work>/probe.ini` with the first compatible print and filament from `--query-print-filament-profiles`, read `default_print_profile` / `default_filament_profile`, and use those.
  - `--set` pairs are written to `<work>/overrides.ini` (newlines as `\n`) and passed as a second `--load` after the preset flags.
  - Exit codes: PrusaSlicer non-zero → 1 with its stderr; missing output → 1 with `PrusaSlicer reported success but <path> does not exist`; bad `--set` → 2.
  - After slicing, unless `--no-thumbnails` or the model is 3MF: read `thumbnails` and `filament_colour` from the output, render from the model, insert, write the file. Print one summary line: printer, print, filament, PrusaSlicer version, estimated time, filament grams, thumbnails added.

- [x] **Step 1: Write failing unit tests** (no PrusaSlicer needed): `alias_resolution` (`mk4`, `mk4s`, `mini`, passthrough); `set_pairs_written_as_ini` (`start_gcode=a\nb` with a real newline → escaped); `bad_set_is_usage_error` (`--set novalue` → exit 2); `copy_datadir_copies_presets` (tempdir tree with `vendor/x.ini`, `print/p.ini`, `cache/big` → only the first two copied); `discover_prefers_flag_then_env` (fake executables in a tempdir PATH); `missing_output_is_error` (fake `prusa-slicer` script that prints "Slicing result exported" and exits 0 → exit 1 with the path).
- [x] **Step 2: Write failing `#[ignore = "needs PrusaSlicer"]` tests:** `slices_cube_for_mk4_with_thumbnails` (`prints/cube-12mm/cube-12mm.stl --printer mk4` → `.bgcode` with 4 thumbnail blocks and `printer_model` `MK4IS`); `slices_ascii_for_mini` (`--printer mini --ascii` → ASCII file containing `; thumbnail_QOI begin` or `; thumbnail begin` per the MINI's `thumbnails` value); `profiles_lists_speed_profile` (`slice profiles --printer mk4` contains `0.20mm SPEED @MK4IS 0.4`).
- [x] **Step 3:** Run — FAIL. **Step 4: Implement.** **Step 5:** Run unit and ignored tests — PASS.
- [x] **Step 6:** Update `skills/starstar/SKILL.md` and `references/commands.md` (command, flags, aliases, exit codes, the `/tmp` note). **Commit** `feat(cli): slice models with the local PrusaSlicer`.

### Task 5: `--upload` from `starstar slice`

**Files:** Modify `commands/slice.rs`, `commands/part.rs`; skill docs.

- [x] **Step 1: Write failing test** in `crates/cli/tests/cli_part.rs` style with the fake API: `slice_upload_calls_part_upload` — with a fake `prusa-slicer` that writes a fixture `.bgcode`, `starstar slice m.stl --printer mk4 --upload widget --setup default` sends one upload to `/api/parts/{id}/files` with role `slice` and the setup name, and the uploaded bytes contain thumbnail blocks.
- [x] **Step 2:** FAIL. **Step 3:** Implement with `upload_file`. **Step 4:** PASS.
- [x] **Step 5:** Update skill docs. **Commit** `feat(cli): upload a fresh slice to a part`.

### Task 6: Thumbnails in the API: upload hook and backfill

**Files:** Create `crates/api/src/library/thumbnails.rs`; modify `library/parts/files.rs`, `library/blobs.rs` (if the hook belongs before hashing), `routes/parts.rs`, `mcp/tools/parts.rs`, `crates/cli/src/args.rs` + `commands/part.rs`; skill docs (`commands.md`, `mcp.md`).

**Interfaces:**
- Produces:
  - `pub async fn thumbnails_for_slice(store: &..., slice_bytes: &[u8], model_revision_id: Option<i64>) -> Result<Option<Vec<u8>>, ThumbnailSkip>`; `pub enum ThumbnailSkip { AlreadyHas, NoModelRevision, NoSourceModel, NoSpec, Unsupported(String), Failed(String) }` with `Display` used as the reason text.
  - Upload hook: for role `slice` uploads into a setup revision, if the file has no thumbnails, insert them before hashing and storing; set `note` to `thumbnails added by starstar` and add `"thumbnails_added": true` to the upload response (extend the shared response type in `starstar-shared`). On any `ThumbnailSkip` other than `AlreadyHas`, store the original bytes and return `"thumbnails_skipped": "<reason>"`. Rendering runs in `spawn_blocking`.
  - `POST /api/files/{id}/thumbnails` (Operator): for an existing slice without thumbnails, store a replacement slice with thumbnails in the same setup revision through the existing replace path (`superseded_by` on the old file); `200` with the new `PartFile`; `409` with the reason for any skip.
  - CLI: `starstar part thumbnails <FILE_ID>` and `starstar part thumbnails --part <PART> --all` (every current slice without a preview; prints one line per file: added or skipped with reason).
  - MCP: tool `part_add_thumbnails { file_id }`, Operator, not read-only, idempotent hint false.
- [x] **Step 1: Write failing tests** in `crates/api/tests/parts_files.rs` style: `upload_adds_thumbnails_when_model_has_stl` (part with model revision holding `cube-12mm.stl`, setup revision, upload `cube-12mm.MK4S.bgcode` → stored file has thumbnail blocks, `has_preview` true, note set, response `thumbnails_added`); `upload_keeps_bytes_without_source_model` (no source → bytes unchanged, `thumbnails_skipped` = `no source model`); `upload_keeps_corrupt_bgcode` (truncated file → stored unchanged, upload 201); `backfill_creates_replacement` (old file gets `superseded_by`, new file has preview); `backfill_conflict_when_already_has` (MK4 cube file → 409); `backfill_requires_operator` (viewer → 403); `backfill_prefers_stl_over_step` (revision with both: STL used, asserted through a render-call counter or by checking the skipped STEP path); MCP: `part_add_thumbnails_listed_for_operator_not_viewer`. CLI: `part_thumbnails_all_reports_each_file` with the fake API.
- [x] **Step 2:** FAIL. **Step 3: Implement.** **Step 4:** PASS.
- [x] **Step 5:** Update `skills/starstar/references/commands.md` and `references/mcp.md`; **Commit** `feat: add thumbnails to library slices`.

### Task 7: Docs, backfill of the repo's own files, and the wiki

- [x] **Step 1:** Add `crates/printfile/examples/add-thumbnails.rs` (`cargo run -p starstar-printfile --example add-thumbnails -- <model> <print file>`), run it on `prints/cube-12mm/cube-12mm.MK4S.bgcode` and `.MINI.bgcode` with `cube-12mm.stl`, and commit the updated files; update `prints/cube-12mm/README.md` (remove the "MK4S and MINI files still have no thumbnails" note).
- [x] **Step 2:** Update `README.md` (slicing section: needs PrusaSlicer installed and its Configuration Wizard run once) and `docs/README.md` (link the slicer handoff).
- [x] **Step 3:** Run the full verification suite; then `starstar slice prints/cube-12mm/cube-12mm.stl --printer mk4 -o target/cube.bgcode` by hand and confirm the summary line and 4 thumbnails.
- [x] **Step 4:** Commit `docs: describe slicing and thumbnails`. Close the interim issues and milestone on GitHub; tick this page's boxes on the wiki.

## Exit criteria

- `starstar slice <stl> --printer mk4|mk4s|mini` produces a printable file with thumbnails, using the local PrusaSlicer.
- Uploading a slice without thumbnails into a setup whose model revision has an STL or STEP stores it with thumbnails; existing slices can be backfilled from the CLI and MCP.
- The MK4S and MINI cube files in `prints/` show previews.
- Skill docs describe every new command, flag, endpoint and tool.

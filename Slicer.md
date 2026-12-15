# starstar slicer

A pure-Rust FFF slicer (library `starstar-slicer` and a CLI) that replaces the PrusaSlicer CLI. **It is done when**, for every case in the acceptance corpus, it makes the same G-code as PrusaSlicer 2.9.7 from the same model and the same profiles (only the line-1 timestamp is masked).

Tracking epic: [#1](https://github.com/OpenHATOS/starstar/issues/1). Issues carry the `slicer` label; tracking issues also carry `meta`.

## Documents

| Page | What |
|---|---|
| [[Slicer-Research-Native-Characterization]] | Determinism experiments, source size, bit-exactness hazards |
| [[Slicer-Design]] | Definition of done, scope, crates, porting rules, corpus, milestones, risks |
| [[Slicer-Plan-Interim-Slice-And-Thumbnails]] | Interim milestone I0 (do first): `starstar slice` with the local PrusaSlicer, thumbnails in CLI and API. Lives only in the wiki |
| [[Slicer-Plan-M0-Conformance-Harness]] | Detailed test-first plan for milestone 0 |
| [[Slicer-Plan-M1-Config-And-Profiles]] | Detailed test-first plan for milestone 1 |
| [[Slicer-Plan-M2-Placeholder-Language]] | Detailed test-first plan for milestone 2 |
| [[Research-PrusaSlicer-Rust-Crate-2026-11-27]] | Earlier research (wrap the PrusaSlicer CLI); superseded for the engine, still valid for profiles, bgcode and thumbnails |

## Milestones

Each milestone's detailed plan is written when the milestone before it is done.

| # | Milestone | Meta-issue | GitHub milestone | Work issues | Status |
|---|---|---|---|---|---|
| I0 | Interim slicing and thumbnails (first) | [#70](https://github.com/OpenHATOS/starstar/issues/70) | [milestone](https://github.com/OpenHATOS/starstar/milestone/12) | 7 | done |
| M0 | Conformance harness | [#2](https://github.com/OpenHATOS/starstar/issues/2) | [milestone](https://github.com/OpenHATOS/starstar/milestone/1) | 8 | done |
| M0b | Kernel oracle and numerics | [#11](https://github.com/OpenHATOS/starstar/issues/11) | [milestone](https://github.com/OpenHATOS/starstar/milestone/2) | 3 | done |
| M1 | Config and profiles | [#15](https://github.com/OpenHATOS/starstar/issues/15) | [milestone](https://github.com/OpenHATOS/starstar/milestone/3) | 5 | done |
| M2 | Placeholder language and custom G-code | [#21](https://github.com/OpenHATOS/starstar/issues/21) | [milestone](https://github.com/OpenHATOS/starstar/milestone/4) | 3 | done |
| M3 | Geometry kernel and mesh | [#24](https://github.com/OpenHATOS/starstar/issues/24) | [milestone](https://github.com/OpenHATOS/starstar/milestone/5) | 11 | in progress |
| M4 | First vertical slice | [#32](https://github.com/OpenHATOS/starstar/issues/32) | [milestone](https://github.com/OpenHATOS/starstar/milestone/6) | 10 | |
| M5 | Time estimates and progress | [#40](https://github.com/OpenHATOS/starstar/issues/40) | [milestone](https://github.com/OpenHATOS/starstar/milestone/7) | 2 | |
| M6 | Full FFF feature set | [#43](https://github.com/OpenHATOS/starstar/issues/43) | [milestone](https://github.com/OpenHATOS/starstar/milestone/8) | 11 | |
| M7 | Placement, multiple objects and 3MF | [#54](https://github.com/OpenHATOS/starstar/issues/54) | [milestone](https://github.com/OpenHATOS/starstar/milestone/9) | 4 | |
| M8 | Supports | [#58](https://github.com/OpenHATOS/starstar/issues/58) | [milestone](https://github.com/OpenHATOS/starstar/milestone/10) | 3 | |
| M9 | Binary G-code and integration | [#61](https://github.com/OpenHATOS/starstar/issues/61) | [milestone](https://github.com/OpenHATOS/starstar/milestone/11) | 7 | |

Decisions made on 2026-12-11 are in the [[Slicer-Design#decisions-log|design's decisions log]]. Dev agents start from `docs/slicer-handoff.md` in the repository.

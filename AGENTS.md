# AGENTS.md — legacy CasioMini3D V3 benchmark prototype

This branch is a separate, historical CasioMini3D renderer/benchmark prototype for Casio fx-CG calculators. Its active application is under `V3/`; it is not the current `fxOGL` library or the current `fxGLMark` repository layout. Do not transplant current-main paths, APIs, build targets, or benchmark claims into this branch without checking the exact tree.

## Branch-specific development rules

- Read the branch's `README.md`, `V3/CMakeLists.txt`, the selected source under `V3/src/`, and any relevant design/third-party notices before editing. The README currently contains merge-conflict markers in its repository-layout section; treat that section as unresolved documentation until it has been deliberately reconciled, and do not silently choose one side.
- The target is a Casio fx-CG calculator using fxSDK/Gint. The README documents `cd V3 && fxsdk build-cg`, Gint 2.11+, C++20, and output `3D.g3a`. Verify the actual branch configuration and tool versions before relying on these commands.
- Keep calculator-target code distinct from desktop/host tooling. Respect the SH-4A target's limited CPU/RAM and lack of a hardware floating-point unit; inspect `V3/src/fixed.hpp` and existing integer/fixed-point conventions before adding math or rasterization paths.
- Preserve deterministic workload definitions, run order, output semantics, and raw measurement records. A host build or host benchmark is not a calculator performance result; record calculator model, OS/firmware, exact application commit, workload, settings, warm/cold state, and raw CSV for device measurements.
- The current README describes only clear, triangle-throughput, and textured-geometry workloads and explicitly does not claim a general 3D mesh pipeline, full OpenGL, depth testing, perspective-correct texture mapping, or compatibility with desktop glmark2. Do not expand those claims without implementation and target evidence.
- Keep `ModelRenderer/`, `V3/`, and earlier prototype directories distinct. Before reusing an older renderer or migrating code, compare the exact source and data formats rather than assuming the generations are interchangeable.
- Preserve third-party attribution and notices when adapting renderer or benchmark code. Check the actual upstream source and license before importing or replacing it.
- Inspect the CI configuration actually present on this branch before adding automation. Extend an existing relevant build/test workflow where possible; do not duplicate a target build or assume current-main CI applies to this older prototype.

## Historical-branch handling

- Treat this branch as a separate prototype line until a deliberate migration plan says otherwise. Do not merge it wholesale into current `fxOGL` or `fxGLMark`.
- Keep this file synchronized with verified branch-specific build targets, workload coverage, calculator limitations, and test results. Remove obsolete guidance when the branch evolves rather than accumulating contradictory notes.

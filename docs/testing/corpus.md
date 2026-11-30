# M1 test corpus

The scenes, fixed seeds, comparison rules and reference measurements against which the M1 exit
criteria are checked, and the reference workstation profile that the performance targets of the
[architecture overview](../architecture/overview.md) are measured on. The M1 exit criteria are in
the [roadmap](../roadmap.md#m1-reference-renderer-phase-4).

## Scope and suite rules

- The corpus carries the measurements the M1 exit criteria name: image regression against reference
  hashes, the thread, tile-size and resume determinism matrix, furnace tests, OpenPBR conformance,
  render package portability, importer fuzzing and the performance targets. The reference device is
  the CPU integrator (RB-PATH-018).
- Scene files live in `arc-corpus-render`, the render domain's repository of the suite's
  [`arc-corpus-<domain>`](https://github.com/ACKaraca/arc-suite/blob/main/docs/architecture/interoperability.md#validation-and-corpora)
  corpus repositories, created with the first M1 importer. Every file carries the ledger row the
  suite policy requires, and admission follows the
  [clean-room corpus admission rules](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/clean-room-policy.md#corpus-admission):
  project-authored or rights-held content only, never content shipped with another product.
- This repository pins a corpus commit. A local run without the corpus skips the corpus tests with a
  clear message; continuous integration requires the corpus to be present.
- Later milestone sets (interactive, animation, interior, caustic, GPU parity, connector and
  interchange) join the same repository as they are defined. This document fixes only the M1 set.

## Scene sources and naming

Scene files are stored under `m1/` in the corpus repository:

```text
m1/
  <scene-id>/
    stage.usda        the OpenUSD stage (RB-IO-001)
    scene.renderb     the render document with the render setups
    looks.mtlx        the MaterialX looks, when the scene uses them (RB-IO-008)
    textures/         image textures
    volumes/          OpenVDB grids (RB-IO-011)
    lights/           photometric profiles (RB-IO-013)
  furnace/            the furnace template and the lobe-combination table
  openpbr/            the pinned OpenPBR reference scenes
  references/         the reference hash and tolerance tables
  fuzz/               the fuzz seed sets
```

- A scene identifier is `m1-<area>-<slug>`: the capability area token of the primary area exercised
  (see the [capability areas](../product/capabilities/README.md#areas)) and one to three lowercase
  words, for example `m1-geom-subdivision`.
- Every scene ships an OpenUSD stage as its geometry and scene source; looks are assigned from
  MaterialX documents; the cameras, outputs, settings and setups live in the scene's
  [render document](../glossary.md#render-document). One scene, `m1-scene-stage`, also ships an
  [Arc Scene](../glossary.md#arc-scene) package twin of its stage so both source paths render
  (RB-IO-003).
- Each scene has one primary reference setup; named variants (adaptive, denoised, debug) are further
  setups of the same scene with reference rows of their own.

## M1 scene list

Seventeen scenes cover the M1 scope; the Exercises column names the capability identifiers a scene
is the reference case for, and every render exercises the sampling pattern (RB-PATH-013) and the
seed rule below. The scene list is closed: a capability that needs a new reference case amends this
table in the same change as the capability.

| Scene | Contents | Exercises |
|---|---|---|
| `m1-scene-stage` | An OpenUSD stage with a deep hierarchy, prim kinds, primvars, motion samples, ray-visibility flags, a holdout, a camera background and a render region; collections defined by selector expressions; assets through the resolver, with one deliberately missing file used by validation and the dependency listing instead of reference renders; the render document carries two setups, and the scene ships its Arc Scene package twin. | RB-SCENE-001, 002, 004, 006 to 012, 014, 016 to 018, 020, 021, 023 to 025; RB-IO-001, RB-IO-003 |
| `m1-cam-projections` | One environment and one still life, rendered by three setups: perspective with depth of field and physical exposure, orthographic, and spherical panorama. | RB-CAM-001 to 003, 010, 015 |
| `m1-cam-motion` | A moving camera and moving objects across the shutter, with time settings and motion samples from the stage. | RB-CAM-016, 018; RB-SCENE-010, 011; RB-PATH-016 |
| `m1-geom-meshes` | Polygon meshes with mixed face sizes, non-manifold edges, authored normals and tangents, several named UV sets including a UDIM range, degenerate and self-intersecting primitives and far-from-origin coordinates. | RB-GEOM-001 to 003, 026 to 028; RB-PATH-017 |
| `m1-geom-subdivision` | Subdivision surfaces with creases, adaptive tessellation and a displaced ground. | RB-GEOM-006, 007, 009; RB-NODE-015 |
| `m1-geom-instancing` | Point instancers over prototypes with per-instance primvar variation and wide instance counts. | RB-GEOM-019 to 021; RB-NODE-013 |
| `m1-geom-curves-points` | Curve sets with width and color attributes, and a point set. | RB-GEOM-011, 012, 014 |
| `m1-vol-media` | Sparse OpenVDB grids, a mesh-bounded medium, an atmosphere, volume shading and grid remapping. | RB-VOL-001, 004 to 006, 008, 010; RB-IO-011 |
| `m1-light-types` | A neutral still life lit in turns by point and sphere, spot, distant, rectangle, disk, mesh and environment lights, photometric profiles and physical sun and sky, with light units, color temperature and exposure control. | RB-LIGHT-001 to 005, 007 to 010, 013 to 015; RB-IO-013 |
| `m1-light-many` | A hall with hundreds of emitters, light linking, light groups and light state varied between two setups. | RB-LIGHT-017, 019 to 021, 028; RB-PATH-006; RB-OUT-006 |
| `m1-surf-materials` | A still life of OpenPBR materials: base, specular, transmission, subsurface, coat, fuzz, emission, opacity cutouts, layering, architectural glazing and a shadow catcher, plus simple and interchange surface models for comparison, with loss reports. | RB-SURF-001 to 007, 009, 010, 012, 014, 015, 017, 019; RB-IO-008, RB-IO-010, RB-IO-015 |
| `m1-node-network` | A board of shading networks: the standard node library, groups, exposed parameters, math, color, ramp, switch, geometric state, attribute reader, object and instance info, bump, normal map, projection and output write nodes, plus custom node definitions authored in MaterialX. | RB-NODE-001 to 013, 015, 016, 019, 021; RB-EXT-005 |
| `m1-tex-images` | Image textures in the supported formats, a UDIM tile set, footprint filtering across magnification and minification, real-world mapping and a texture cache budget. | RB-TEX-001, 002, 004, 005, 007 to 009; RB-IO-012 |
| `m1-tex-procedural` | Noise, cellular and geometric patterns driving color, roughness and bump. | RB-TEX-013 to 015 |
| `m1-path-glass` | Glass and stacked transparent surfaces with stochastic opacity, depth limits and clamping under a large environment. | RB-PATH-001 to 003, 005, 007 |
| `m1-out-multilayer` | The output scene: beauty, light path expressions, light groups, built-in channels, Cryptomatte, pixel filters, transparent background, multipart OpenEXR with metadata and file templates. | RB-OUT-001 to 004, 006 to 009, 012 to 016 |
| `m1-color-managed` | A chart with textures in several color spaces, rendered in the rendering space and written through display and view transforms to the output color spaces. | RB-COLOR-001 to 004, 006, 007 |

Setup variants extend the list without new directories:

- An adaptive setup of `m1-light-many` with a stop condition exercises adaptive sampling
  (RB-NOISE-002, RB-NOISE-003).
- A denoised setup of `m1-surf-materials`, with the auxiliary outputs that guide the denoiser,
  exercises the denoiser and its auxiliaries (RB-NOISE-008, RB-NOISE-012).
- Debug shading modes and ignore toggles run as setups of `m1-surf-materials` (RB-DIAG-009, 010).
- A resource-limited setup of `m1-geom-instancing` renders under a memory cap; exceeding the budget
  fails the task without terminating the process (RB-BATCH-008, RB-DIAG-011).

Every corpus run drives its scene through the CLI `render`, `validate`, `package` and `deps`
commands with JSON-lines progress and exit codes checked (RB-BATCH-001 to 007), through the
official Python client so the command and event surface runs with every measurement (RB-EXT-001 to
003). Validation and the dependency listing are checked on every scene, including the missing-file
case of `m1-scene-stage` (RB-SCENE-019, RB-SCENE-024). Written OpenEXR files pass an independent
reader as a separate process (RB-IO-014). Logging, render statistics and scene statistics are
recorded in a per-run manifest snapshot (RB-DIAG-001 to 003); a crash anywhere in a campaign
produces a crash report and is triaged, never ignored (RB-DIAG-012). Serve mode (RB-BATCH-011) is
exercised by the session test suite, not by the corpus.

## Furnace and OpenPBR reference measurements

- Furnace scenes are generated from the `m1/furnace/` template: a closed interior in a uniform
  white environment, with a [furnace test](../glossary.md#furnace-test) rendered per row of the
  lobe-combination table. The table has one row per combination of the six scattering lobes (base,
  specular, transmission, subsurface, coat, fuzz) at fixed representative parameters, with the
  expected value recorded per row; rows the OpenPBR specification marks as invalid combinations are
  omitted and noted in the table.
- A furnace render at 4096 samples per pixel passes when the mean of the interior pixels in the
  rendering space is within 1 percent of the row's expected value and the sample variance stays
  within the bounds recorded in the table. This is the energy-conservation criterion (RB-SURF-011)
  for every lobe combination.
- OpenPBR conformance renders the pinned reference scenes under `m1/openpbr/`, whose specification
  version the ledger records. Each conformance render is compared with the specification's reference
  image by the suite perceptual difference metric; the per-scene threshold is stored with the
  reference (RB-IO-009).

## Seeds and digests

- Every M1 setup fixes the setup seed at 1 and renders frame 1; the seed and frame are part of the
  setup and never defaulted (RB-PATH-014).
- Reference renders use the sample count recorded with their setup: 256 samples per pixel for the
  regression scenes, 4096 for furnace and statistical comparisons. Progression through passes is
  part of every render (RB-NOISE-001).
- The settings digest is the SHA-256 over the canonical serialization of the resolved setup: keys
  sorted, no timestamps, no absolute paths, including the seed, the frame, the sample count and the
  pinned corpus commit.
- The reference table under `m1/references/` stores one row per scene, setup, platform profile and
  output: settings digest and output hash. Manifests and reference rows are snapshots and are
  reviewed like code.

## Image hashes, tolerances and cross-platform equality

- A platform is an operating system, a CPU architecture and a RenderBuilder build
  ([integrator](../architecture/integrator.md#determinism-and-reproducibility)). Reference rows are
  keyed by platform.
- The corpus hash of a render is the SHA-256 over the rendering-space sample buffers of every
  declared output: outputs in declaration order, pixels in row-major order, channels in declaration
  order, IEEE 754 binary32 little-endian bytes. Display-referred and denoised images are hashed the
  same way when a setup declares them as outputs.
- Within a platform, the determinism matrix and the package portability renders must reproduce the
  reference hashes exactly. This is the M1 exit criterion and does not depend on any open question.
- **Package portability.** A render package built from `m1-surf-materials` and from `m1-vol-media`
  (RB-SCENE-005, RB-BATCH-006) is rendered on a second machine of the same platform: the same
  operating system, CPU architecture and build. The renders must reproduce the reference hashes of
  the packaged setups exactly, taken through the CLI's accepted inputs (RB-BATCH-002).
- **Assumption, open under OQ-14** ([open questions](../product/open-questions.md)): cross-platform
  equality is treated as statistical only. Reference rows are kept per platform, and a
  cross-platform comparison uses the device-parity statistic
  ([integrator](../architecture/integrator.md#cpu-and-gpu-parity)): the difference of means per
  output and pixel against the combined standard error of both renders fails when the fraction of
  pixels outside the confidence interval exceeds the expected rate, and the perceptual difference
  metric of the display-referred images must stay within its threshold.
- **Maintainer note.** OQ-14 is closed by an ADR, not by this document. When it closes, this
  section changes in the same change: if bitwise cross-platform equality is ruled achievable, the
  per-platform tables collapse into one and the statistical comparison is dropped; if it is ruled
  statistical, the assumption becomes permanent. Until then, no exit criterion or test assumes
  that hashes match across platforms.

## Determinism matrix

Every scene of the corpus renders in the following variants, and every variant must reproduce the
reference hashes of its setup (RB-PATH-015):

- **Threads.** 1 thread, 7 threads and all threads of the reference workstation (64 on the profile
  below). Seven is an odd count that does not divide the tile grid, so scheduling and work stealing
  are exercised. Thread count and tile size are invocation overrides (RB-BATCH-003), never setup
  changes.
- **Tile size.** The default size and one size that does not divide the render region.
- **Interrupt and resume.** The process is terminated without warning after one third and after two
  thirds of the passes, resumed from the last checkpoint and completed; the hashes must equal the
  uninterrupted reference.

The full matrix runs in nightly campaigns and once more before a milestone exit; a pull request that
changes rendering rerenders the affected scenes. A matrix run that differs is a defect of the
renderer or the harness and is never retried away (suite
[flaky-test policy](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/testing-strategy.md#flaky-test-policy)).

## Fuzz inputs

- The M1 fuzz targets are the readers of OpenUSD stages, MaterialX documents, OpenVDB grids,
  OpenEXR files, photometric profiles, image textures, Arc Scene packages and
  [render packages](../glossary.md#render-package) (RB-IO-001, RB-IO-003, RB-IO-008, RB-IO-011,
  RB-IO-012, RB-IO-013, RB-TEX-004, RB-SCENE-005).
- The seed set of each format lives under `m1/fuzz/`: the smallest valid file from every scene that
  uses the format, synthetic minimal files (empty and single-prim stages, empty grids and profiles)
  and the recorded crash regressions.
- Scheduling follows the suite
  [fuzzing policy](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/testing-strategy.md#fuzzing):
  nightly with a time budget per target, continuous where infrastructure allows, and every finding
  becomes a regression test in the same change as its fix. An importer passes the M1 criterion
  when a campaign over its seed set reports no crash.

## Reference workstation profile

The performance targets of the
[architecture overview](../architecture/overview.md#performance-targets) are acceptance budgets
measured on this machine class; the class is not a product.

| Attribute | Profile |
|---|---|
| CPU | One socket, 64 hardware threads (32 cores, two threads per core). |
| Memory | 128 GiB. |
| Storage | An NVMe solid-state drive with at least 2 TiB. |
| Display | A 3840-by-2160 desktop display. |
| GPU | Any display adapter; the CPU reference device does not use it. |
| Operating system | A supported 64-bit desktop operating system. |
| Power and cooling | Sustains the all-thread scaling run without thermal throttling. |

A machine of this profile provides the reference platform row of the hash tables, and the
CPU-scaling target (at least 90 percent efficiency from 1 to 64 threads) is measured over the
corpus scenes on it.

## Conformance with the suite testing strategy

This corpus instantiates the suite
[testing strategy](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/testing-strategy.md):

- Image comparison uses the suite perceptual difference metric with per-test thresholds stored with
  the reference image; the bit-for-bit hash comparison is the M1 addition for the CPU reference
  device, and reference updates are snapshots reviewed like code
  ([snapshot and image-comparison testing](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/testing-strategy.md#snapshot-and-image-comparison-testing)).
- Pull-request runs cover the affected scenes on the pinned CPU configuration; nightly campaigns run
  the full matrix, the furnace and OpenPBR sets, the fuzz targets and the performance budgets
  ([the single CI gate](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/testing-strategy.md#the-single-ci-gate)).
- Corpus files, ledger rows and commit pinning follow the suite corpus policy; records are
  deterministic: sorted collections, fixed seeds, no timestamps, no absolute paths.
- Performance budgets are measured on named reference models (these scenes) and the reference
  hardware class (the profile), with the suite regression gate
  ([performance budgets](https://github.com/ACKaraca/arc-suite/blob/main/docs/engineering/testing-strategy.md#performance-budgets)).

# 0008. OpenPBR surface targets a recorded specification version

- Status: Proposed
- Capabilities: RB-SURF-001, RB-IO-008, RB-IO-009

## Context

OpenPBR Surface is an open specification of a physically based surface model. It follows semantic
versioning: patch releases carry implementation fixes, wording and cosmetic changes, while
look-changing changes and new features are reserved for minor and major releases. Its published
releases are 1.0 (2024-06-04), 1.1 (2024-06-28), 1.1.1 (2026-04-17) and 1.1.2 (2026-11-05); 1.1 is
look-changing, because it changes the thin-film index of refraction default, changes the type of
`subsurface_radius_scale` from a vector to a color, and enables a new fuzz formulation in the
reference implementation.

OpenPBR content reaches the renderer as MaterialX. The specification's node appears in the MaterialX
libraries as `open_pbr_surface`, and the node definition declares the specification version it
implements. The definition is absent from MaterialX 1.38.10, declares 1.1 in releases 1.39.0 to
1.39.4, declares 1.1.1 in release 1.39.5 (2026-05-22), and declares 1.1.2 on the branch of the
unreleased 1.39.6 candidate. An OpenUSD stage carries the same material through a MaterialX binding,
so a stored document states its version through that definition.

The specification version therefore fixes parameter names, defaults, ranges and semantics. A
material must not render differently because it was authored with a different library version, so
the version is recorded once and enforced in one place. The open question OQ-02 asks which version
the first milestone targets, and what happens to documents authored against a later one.

## Decision

- The **rendering semantics** target is OpenPBR Surface **1.1.2** (published 2026-11-05). Parameter
  names, defaults, ranges, lobe behavior and the reference scenes of the conformance suite
  (RB-IO-009) come from that release, and the shading program implements it once for every device
  (ADR 0002).
- The **document interchange** target is the node definition version carried by the MaterialX
  release the renderer integrates, which is 1.1.1 as of MaterialX 1.39.5. The two targets agree on
  every stored parameter: the 1.1.2 entries are corrections to the reference implementation, wording
  and cosmetic changes, and two user interface labels.
- A parameter has one name. The specification's name is used unchanged in the render document, the
  material model of Arc Scene, the shading program, saved looks, render packages and CLI JSON; the
  MaterialX node input carries the same name, so import and export are an identity mapping per
  parameter. Only the presentation labels differ, and a label change never rewrites stored data.
- The naming pattern is a layer prefix, then the property, with `_weight` for presence weights,
  `_color` for colors, `_ior` for indices of refraction, `_roughness` for roughnesses and
  `_anisotropy` for anisotropy amounts:

  | Layer | Parameters |
  |---|---|
  | Base | `base_weight`, `base_color`, `base_diffuse_roughness`, `base_metalness` |
  | Specular | `specular_weight`, `specular_color`, `specular_roughness`, `specular_ior`, `specular_roughness_anisotropy` |
  | Transmission | `transmission_weight`, `transmission_color`, `transmission_depth`, `transmission_scatter`, `transmission_scatter_anisotropy`, `transmission_dispersion_scale`, `transmission_dispersion_abbe_number` |
  | Subsurface | `subsurface_weight`, `subsurface_color`, `subsurface_radius`, `subsurface_radius_scale`, `subsurface_scatter_anisotropy` |
  | Fuzz | `fuzz_weight`, `fuzz_color`, `fuzz_roughness` |
  | Coat | `coat_weight`, `coat_color`, `coat_roughness`, `coat_roughness_anisotropy`, `coat_ior`, `coat_darkening` |
  | Thin film | `thin_film_weight`, `thin_film_thickness`, `thin_film_ior` |
  | Emission | `emission_luminance` (nits), `emission_color` |
  | Geometry | `geometry_opacity`, `geometry_thin_walled`, `geometry_normal`, `geometry_coat_normal`, `geometry_tangent`, `geometry_coat_tangent` |

- The types that are not scalars are `base_color`, `specular_color`, `transmission_color`,
  `transmission_scatter`, `subsurface_color`, `subsurface_radius_scale`, `fuzz_color`, `coat_color`
  and `emission_color` as colors, and `geometry_normal`, `geometry_coat_normal`, `geometry_tangent`
  and `geometry_coat_tangent` as vectors; `geometry_thin_walled` is a uniform boolean. Defaults and
  ranges are read from the recorded definition rather than restated here.
- Anisotropy orientation comes from the tangent input, not from a rotation parameter; a rotation
  angle in a source material is converted at the boundary and reported in the loss report
  (RB-IO-015).
- A document declaring 1.1, 1.1.1 or 1.1.2 imports with every parameter mapped by name. A version
  mismatch is never an import failure.

### Transition to another version

- A **patch** release is adopted when the published change log lists only implementation fixes,
  wording, cosmetic changes and labels, and the node definition of a released MaterialX version
  carries it. Adopting one updates the version recorded in this decision and in the capability and
  interoperability documents, in the same pull request that updates the node definition.
- A **minor** release requires, before adoption, a review of every parameter for added, removed,
  renamed, retyped and redefaulted entries, a run of the conformance scenes, and an amendment to
  this decision. A parameter that is renamed or retyped is migrated in the material model with one
  loss report entry per document and never silently.
- A **major** release requires a new decision. Both versions can coexist while the material model
  records the version it stores.

### Documents authored against a later version

- A parameter in the target that keeps its name and type renders with the target semantics.
- A parameter the target does not know is preserved unchanged for round-trip, is not rendered, and
  produces one loss report entry naming the parameter and its node path; the import continues.
- A parameter whose meaning a later release changes is rendered with the target semantics, and the
  version mismatch is listed in the loss report, warned about once per document in an interactive
  session, and treated as a failure in batch renders configured to fail on a non-empty loss report
  (RB-IO-015).
- Writing back keeps unknown parameters unchanged, writes the document interchange target version,
  and reports parameters that had to be downgraded.

## Consequences

- One set of parameter names and one set of semantics serve stored documents, saved looks, render
  packages, the CLI and every device, so a material renders the same regardless of which library
  version authored it.
- The conformance suite pins one specification release and its reference scenes, which makes a
  deviation a defect instead of a matter of interpretation.
- Patch adoption is routine documentation work; only a look-changing release needs a decision, and
  the review it demands is stated in advance.
- While 1.1.2 semantics and a 1.1.1 definition are current, both are written down, so the gap is
  visible instead of accidental, and it closes when MaterialX 1.39.6 is released and adopted.
- Migrations carry a cost per affected document, paid once and reported, never hidden.
- The material model cannot accept a parameter outside the recorded version without widening this
  decision.

## Alternatives considered

- **Target 1.1.1, the version inside the released MaterialX 1.39.5.** It avoids depending on a
  specification patch published days before this decision, but it freezes a reference
  implementation defect in thin-walled subsurface color that the specification already corrects,
  and it would need a second decision within weeks.
- **Target 1.0**, the first release. It predates the look changes and the type corrections of 1.1,
  and no current library implements it, so new content would start from a superseded model.
- **Render each document with the version it declares.** Files would then render differently by
  authoring tool version, which contradicts the determinism guarantee and makes comparisons across
  the corpus meaningless.
- **Track the newest release continuously without recording one.** No conformance reference would
  exist, and a regression could not be attributed to a specification change or to the renderer.

## Reopen when

- OpenPBR publishes a minor or major release, or renames, retypes or redefaults a parameter.
- The MaterialX release integrated by the renderer changes the version in its `open_pbr_surface`
  node definition.
- A document in the corpus fails to round-trip because of the version gap.

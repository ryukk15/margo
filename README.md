<p align="center">
  <img src="assets/logo.svg" alt="MARGO" width="420">
</p>

<p align="center">A browser-based tool for inspecting the geometry of logos.</p>

<p align="center"><strong>In active development. MARGO is not yet available for public use.</strong></p>

---

When a logo feels slightly off, the cause is often an angle, a gap or a corner radius that is hard to see. MARGO measures the artwork and points out what is worth a second look. Design decisions stay with the designer.

![The designer workspace with a numbered finding on the MARGO logo](assets/screenshots/inspect.png)

## What it does

- Opens SVG logos without changing the original artwork.
- Shows construction guides, grids, anchors and Bézier handles.
- Measures angles, corner radii, spacing, alignment and proportions.
- Finds repeated geometry and possible inconsistencies.
- Runs the Geometry Linter: checks that flag geometry worth reviewing, each with an explanation.
- Marks numbered findings directly on the artwork, with Tray, Loupe and Proof layouts for reviewing them.

MARGO treats a measured difference and a design mistake as different things. Uneven spacing, asymmetry and optical adjustments can all be intentional.

![Clear space and alignment guides on the MARGO logo](assets/screenshots/construction.png)

## Status

Version 0.3.0 adds a canvas-first designer workspace. See the [changelog](CHANGELOG.md) for what it includes and the [roadmap](ROADMAP.md) for what comes next.

This repository is a product showcase. It does not contain MARGO's source code, and nothing in it is licensed for use, copying or redistribution. See [LICENSE](LICENSE).

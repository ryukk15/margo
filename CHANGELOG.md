# Changelog

## v0.1.0 (December 2026)

The first development milestone. It covers geometry, measurement and inspection.

### Added

- Open SVG logos in the browser workspace. Files are kept in a local library in the browser.
- Construction view with circles, edge lines, angles, alignment, spacing, sizes, clear space, anchors and handles.
- Measurements in units of the logo itself, so results do not depend on zoom or pan.
- Near-miss detection for values that are almost, but not exactly, equal.
- Inspection results that rank findings by how much evidence supports them.
- Logo analysis for base grid, construction, lockup and clear space.
- Manual edge comparison with an adjustable tolerance.

### Known limitations

- Some SVG features are not supported yet.
- Not every geometric difference can be evaluated automatically.

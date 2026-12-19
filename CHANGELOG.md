# Changelog

## v0.3.0 (December 2026)

Makes what MARGO already does easier to understand. The measurements are unchanged.

### Added

- A canvas-first designer workspace. It runs a default inspection automatically, with no settings to configure.
- Numbered finding markers on the artwork, and a short inspection panel that shows more detail on request.
- Tray, Loupe and Proof layouts for reviewing findings.
- Findings, Grid, Guides, Clear space and Construction toggles.
- Keyboard navigation: the arrow keys step through findings and Escape clears the selection.
- A separate Debug workspace with every inspection setting and the full report.

### Changed

- Both workspaces share the file library, reports and acknowledgements. A finding marked intentional in one is marked in the other.

## v0.2.0 (December 2026)

Adds the Geometry Linter.

### Added

- Geometry Linter with 33 checks across integrity, angles, alignment, curves, corner radii, spacing, stroke thickness, proportions, grid and lockup.
- Inspection profiles that choose which checks run and with which tolerances.
- Findings grouped by what they share, so one underlying issue is not reported many times.
- Stable result ids, so a finding keeps its identity between inspections and can be acknowledged.
- A coverage statement that says what an inspection could and could not evaluate.
- Review view for designers and Debug view with full measurement detail.
- Findings highlighted on the artwork.

### Changed

- Strokes are measured as their painted outlines, not their center lines.
- An inspection whose results are inconclusive is reported as incomplete.

### Known limitations

- Some SVG features are not supported yet.
- Not every geometric difference can be evaluated automatically.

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

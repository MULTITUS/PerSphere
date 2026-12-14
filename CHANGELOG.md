# PerSphere — Change Log

## v4.6 — Faceted Satellites & Spatial Facing

Git commit: `f6f89a4451777e8d89abb1d12b1bae3e3a65ebb6`

- Outer (uncollected) thought satellites default to genuine irregular faceted asteroid geometry.
- Flat-shaded lighting, subdued outlines and reduced halo improve visibility of the 3D facets.
- Collected satellites use a separate, animated matrix-star shape in the inner core.
- New settings: inner satellite shape, 3D facet definition and in-place selection facing strength.
- A selected satellite, node, particle or facet turns to the camera-facing side of the current globe without resetting camera distance, pan or the mobile wallpaper composition.
- Outer/inner shapes remain independently configurable; settings export/import and reset include new fields.
- Defaults: satellite opacity 96%, glow 100%, hue 0°, scale 130%, outer meteor, inner matrix, transfer-to-core.

**Validation:** JavaScript syntax and source integrity checks passed. Real-device and WebGL visual behavior must still be tested on iPhone Safari and desktop.

## v4.5 — Mobile Performance

Git commit: `45e7eee45494d23a79937c21942d941d78e0e742`

- Mobile quality and touch-response controls, FPS diagnostics.
- More comfortable inner camera distance and FOV.
- Earlier mobile v4.4 was observed working in iPhone Safari.

## Deployment

GitHub Pages serves the `main` branch, repository root. App entry: `index.html`.
Site: https://multitus.github.io/PerSphere/

To roll back code, use the earlier commit. Stored settings and thought collections are browser-local and should be exported before changes across domains or browsers.

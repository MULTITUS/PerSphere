# PerSphere — Change Log

## v4.9 — Gold Ink / Quiet Facet Focus (2026-12-15)

**Status:** JavaScript syntax check and targeted static assertions passed. Real desktop GPU/WebGL and iPhone Safari color/contrast are pending visual acceptance.

- **Design correction:** The selected triangle no longer lerps to the bright blue `selectedSurfaceColor`; it retains its own champagne-gold/ivory glass tone with a subtle warm focus tint.
- **Memo correction:** A saved memo no longer forces the triangle to 82% opacity or applies 59% turquoise color tint and 44% turquoise emissive tint. It now preserves its material translucency with a restrained warm-gold ink accent.
- **Memo marker:** Replaces the dark teal circular pencil with a smaller translucent ivory and antique-gold four-point seal, without changing memo coordinates or stored content.
- **Editorial note styling:** Warmer paper and subdued brown ink save action, in line with the established gold globe and magazine visual language.
- **Scope guard:** Does not alter satellite geometry, orbit/drag controls, selection facing, memo storage keys, JSON settings, version panel wiring, or engine behavior.
- Permanent site: https://multitus.github.io/PerSphere/
- Archive: https://multitus.github.io/PerSphere/versions/v4.9/

**Acceptance:** Confirm that a triangle without Memo and a triangle with an existing saved Memo both remain semi-transparent, without a large mint/cyan fill or a dark pencil medallion; then confirm the Memo still edits and saves.

## v4.8 — Render Recovery, Separate Timeline & Editorial Facet Notes (2026-12-15)

**Status:** JavaScript syntax checks, TS identifier diagnostics and CSS-only desktop/mobile layout previews passed. Actual Three.js WebGL rendering, iPhone performance and drag-jitter regression tests remain pending.

- **Critical fix:** v4.7 referred to `matrixCoreEdges` inside the satellite animation loop without including it in the per-satellite record/destructuring. This threw a `ReferenceError` and stopped the renderer on the first frame. v4.8 includes the edge object correctly.
- **Independent archive:** The “◷ 版本” button now opens its own styled version drawer, without opening the “參數調節” control panel. The versions category was removed from parameter settings.
- **Facet Memo redesign:** Selecting a triangular face opens a quiet editorial field-note panel (kicker, serif title, context quotation, open writing area and save action) rather than a system-style settings popup. It uses the existing triangle-based Memo keys, persistent browser storage and JSON export.
- **Motion diagnostics and mitigation:** Long frame deltas are capped at 34 ms of animation simulation to avoid a full 100 ms visual jump after a GPU/CPU stall. The optional FPS overlay now also works on desktop and counts frames longer than 50 ms per 1.6-second measurement window. This is a mitigation and diagnostic instrument, **not evidence that the cause of all perceived jitter is fully solved**.
- Existing facet/no-halo and independently faceted internal satellite changes from v4.7 retained.
- Archived interactive build: https://multitus.github.io/PerSphere/versions/v4.8/
- Permanent live URL: https://multitus.github.io/PerSphere/

### Known failure — v4.7
v4.7 has a reproducible frame-loop `ReferenceError` involving `matrixCoreEdges`. The user experienced a blank 3D scene. Preserve this archive with a conspicuous failure label, and do not treat it as a validated rollback baseline. Earlier user observation of intermittent drag stutter is a separate issue and predates v4.7.

## v4.7 — Version Timeline & Stable Satellite Focus (2026-12-15)

**Status:** JavaScript syntax/static checks passed. Real-device/WebGL smoothness and new inner-core geometry remain to be accepted by the user.

- Added an in-app **◷ 版本** shortcut alongside the parameter panel, and a collapsible version timeline with release Memo, validation labels, and open-version links.
- The version timeline reads `versions/manifest.json` on refresh; future releases can be appended without rewriting the panel. Git commits preserve all code changes; each public release receives a separately playable archived page.
- Removed the bright cyan focus beacon **only for selected triangle facets**. Satellites keep their selection marker.
- Inner matrix-star satellites now use a true shaded low-poly 3D core with visible polygon edges and stronger nested star-frame lines. This is separate from the outer uncollected meteor.
- Satellite selection no longer triggers the entire globe's surrounding-shell blast. In-place facing now uses a controlled ~1.08-second ease curve and can be interrupted by manual dragging.
- Preserved current globe camera/framing, the palette editor, memo features, settings and JSON import/export.
- Latest: https://multitus.github.io/PerSphere/
- Archive: https://multitus.github.io/PerSphere/versions/v4.7/
- Browse release history: https://multitus.github.io/PerSphere/versions/

**Potential tradeoffs / QA notes:**
- Reduced satellite-selection explosion may feel less dramatic than v4.6; compare both.
- The easing curve may need adjustment after real-device testing; no claim of zero jitter until Safari/Chrome validation.
- Archived version pages isolate their storage keys from the live app. Browser-local Memo/collections/settings remain outside GitHub version control.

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

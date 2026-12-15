# PerSphere — Change Log

## v4.13 — Orbital Reading Chamber & Intentional Facet Exploration (2026-12-15)

**Status:** JavaScript `node --check` and 13 targeted source assertions pass. The available Chromium browser blocks local file navigation (`ERR_BLOCKED_BY_ADMINISTRATOR`), so actual WebGL rendering and iPhone Safari gestures remain **unverified**.

### Intentional facet interactions
- Ordinary orbital browsing is now **quiet**: facets do not emit the gold hover outline/brightness until the user explicitly arms triangle exploration.
- First click on a mother-globe facet, node, or core arms **◇ 三角探索**. A dedicated small toggle can also arm/disarm it. After arming, a later click on a facet opens its existing Memo. All prior satellite/node interaction remains available.
- Opt-in is a transient UI interaction mode, not persisted as a new user setting, so each new session starts with the quiet default.

### True 3D Thought Dive — not a separate page
- A sustained satellite hold identifies the actual 3D satellite mesh and calls its world-space position. A smooth camera move approaches and **crosses that location** in the original Three.js scene.
- Upon entry, the original mother globe fades out and a scene-native satellite interior becomes visible: large gold/ivory inner sphere, spatial mesh lines, orbit rings and **four 3D textured typography planes** (a title plus three distinct reflection prompts) with staggered depths and slight floating motion.
- Text is drawn as CanvasTexture onto Three.js meshes, with editorial serif typesetting, left alignment and concise line wraps. Unlike the prior full-screen HTML overlay, these elements share the actual WebGL perspective and respond to subtle camera yaw/pitch while dragging with mouse or finger.
- The only remaining HTML overlay in this mode is a **small navigation/status strip** with accessible Back action. Back/Escape triggers a camera travel back to the original orbital position and perspective.
- Core and satellite hold remain distinct. No change to browser-local Memo/collection/settings keys, satellite models, zoom safety or the original version archive.

### QA / risks
- Release is a **candidate**, not a verified final design. Test: first click arms facet hover; silent browsing when unarmed; second facet click opens its Memo; hold satellite transitions without page swap; camera ends inside 3D sphere with readable floating text; drag produces subtle parallax; Back restores main globe on desktop and iPhone.
- Rendering/perspective and 3D camera entry smoothness require actual device testing. Mobile GPU quality/size may necessitate follow-up tuning.
- The existing static SATELLITE_DEPTH_NOTES are illustrative questions, not AI inference.

Live site: https://multitus.github.io/PerSphere/
Archived replay: https://multitus.github.io/PerSphere/versions/v4.13/

## v4.12 — Thought Dive / Golden Facet Hover (2026-12-15)

**Status:** JavaScript parser check and 12 targeted source assertions passed. Browser testing from the available environment failed at navigation with `ERR_BLOCKED_BY_ADMINISTRATOR`; real desktop and iPhone interaction remain pending.

- **Facet hover:** A single reusable `THREE.LineLoop` now traces the actual deformed face's edges in faint antique-gold while the face brightens, gains modest opacity, and expands a fraction. It follows dynamically morphing triangles. No opaque mint face, no cyan halo.
- **Charge-ring removed:** The former cursor-centred percentage dial is no longer created. On the mother globe, press feedback now comes from the globe's own gradual expansion/contraction.
- **Distinct hold gestures:** Holding a **mother-globe surface** (facet, node, core, or a gap within the projected globe radius) performs the original dive/return. Holding an **outer/inner thought satellite** does **not** dive into the mother globe; its own 1.20-second charge uses gentle extra 3D scale and emission, then immediately opens that specific thought's interior. Outer free particles are excluded from globe-dive activation.
- **Inside the satellite:** Each of the eight existing demonstration thought cards has a static three-layer question sequence, with short paragraphs, deliberate line breaks, left alignment, restrained serif editorial typography, subtly floating spatial cards, and a clearly visible return control (Escape on desktop). This is a **designed exploration prototype**, not live AI inference about specific people or facts.
- **Touch:** Pointer-based hold logic applies to mouse, pen, and touch. Dragging more than 10px, adding a second pointer/pinch, or releasing early cancels; short taps retain satellite selection and facet Memo.
- **Continuity:** v4.11 globe depth logic, 2.75R unselected zoom floor, Gold Ink style, satellite collection, facet Memo localStorage keys, JSON settings and in-app version timeline are retained.
- **Known open QA:** Does the gold outline follow faces smoothly in a real browser? Does holding satellites avoid triggering mother core transition on both mouse and touch? Does the overlay retain a natural feeling of entering a 3D body? Test the actual mobile readability and back-to-globe control.

Live: https://multitus.github.io/PerSphere/
Archived standalone preview: https://multitus.github.io/PerSphere/versions/v4.12/

## v4.11 — Interactive Depth / Responsive Hover & Continuous Portals (2026-12-15)

**Status:** JavaScript syntax check and 18 targeted source assertions passed. Live Three.js/WebGL rendering cannot be verified by the local browser (its navigation is blocked). iPhone Safari/desktop Chrome behavior remains pending.

- **Hover/Touch feedback:** Interactive 3D facets, nodes, particles, thought satellites, and core now respond directly through subdued warming, emissive micro-light, and modest scale increase. No additional cyan hover beacon. On touch devices, the same feedback appears on pointer-down and fades after release.
- **Immediate press-and-hold:** Removes the previous 800ms deep-dive activation delay. Hold begins at pointer-down on the globe or a selectable object, or within the inner-core space, presenting a restrained champagne-gold charge ring with a numeric progress display.
- **Direct transitions:** At 100% charge, the destination depth is updated during the same animation tick. The hold-triggered camera move uses a 0.72s ease-out transition, rather than the previous up-to-1.55s delayed-feeling glide. A camera transition still necessarily takes frames; “instant” means no extra wait after full charge.
- **Reversible press effects:** Entry and return can independently use gradual globe expansion or contraction. Defaults: enter = expand, return = contract; configurable in 視角穿越與蓄力. These values are stored in settings JSON.
- **Gesture coexistence:** Short taps still select objects; a sustained press charges; moving more than 10px, pinch or early release cancels. Touch cancel/lost capture no longer causes accidental selection.
- **Preserved behavior:** 2.75R unselected far minimum, object-aware satellite zoom floors, Gold Ink facets, triangle Memo, version history, local browser data keys, and JSON export/import.
- **Testing note:** Real hover picks and the feel of hold duration, cancellation, core transition and 100% response still need actual desktop and phone testing.

App: https://multitus.github.io/PerSphere/
Replay snapshot: https://multitus.github.io/PerSphere/versions/v4.11/

## v4.10 — Satellite-Safe Zoom & Facet Picking (2026-12-15)

**Status:** 14 targeted source/static checks and JavaScript `node --check` passed. Actual desktop Chrome/iPhone Safari visual and interaction checks still needed: the available automated browser environment returned `ERR_BLOCKED_BY_ADMINISTRATOR` for both local files and localhost.

### Requested camera behavior
- **Unselected thought satellite, far-view:** minimum zoom **2.75R**. No ordinary wheel/pinch/+ button path can approach the core below this far-view floor.
- **Selected outer thought satellite:** do not cross the selected satellite's actual 3D orbital radius; the selected satellite's radial distance from the globe center plus **0.68R** becomes the active minimum. This does not depend on the satellite's fluctuating screen position while the globe turns to face the user.
- **Selected inner thought satellite:** keep a separate near-surface buffer of **0.43R** based on its radius.
- These protections apply across desktop wheel/buttons/sliders, mobile touch/pinch/zoom rail, and imported settings. Users can still enter the inner core deliberately through the explicit inner-core action.
- Zoom wheel sensitivity was reduced to prevent one gesture rushing through too much of the camera distance.

### Facet interaction and depth entry
- Removes the old depth-tier gate that rejected visible inner triangular facets during far-view exploration.
- Removes the normal/winding-based rejection that incorrectly blocked valid transparent double-sided facet clicks; preserves ray distance and front hemisphere filtering.
- Rebuilds each deforming facet's bounding sphere so raycaster intersections follow actual triangle geometry.
- Increases long-press threshold to **800ms** and does not start long-press core entry when pressing on a selectable component, reducing accidental core dives while selecting facets.

### Compatibility and QA
- Preserves Gold Ink, Memo, local browser storage keys, JSON settings backup, existing satellite models, editorial design and in-app version history.
- Existing v4.9 remains available at https://multitus.github.io/PerSphere/versions/v4.9/.
- v4.10 archive: https://multitus.github.io/PerSphere/versions/v4.10/.
- Follow-up acceptance: tap multiple gold facets, select outer satellites at different angles, zoom in to the selected satellite but not beyond it, compare mouse wheel and phone pinch, switch explicitly to the inner core, and check drag jitter.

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

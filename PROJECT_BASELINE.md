# PerSphere — Project Baseline / 專案基準

Updated: 2026-12-15

## Purpose / 產品核心

PerSphere is a spatial studio for exploring multiple perspectives, thoughts and memories. It should encourage reflection, user agency and calm discovery, not addictive scrolling or performance metrics. Preserve a mature, elegant editorial aesthetic; avoid toy-like UI or unnecessarily busy controls.

## Current build and deployment

- Live site: https://multitus.github.io/PerSphere/
- Repository: https://github.com/MULTITUS/PerSphere
- GitHub Pages source: `main`, `/(root)`
- `main` currently contains **v4.13 Orbital Reading Chamber candidate**. JavaScript/static checks passed; actual WebGL, camera flight and mobile gestures still require user acceptance.
- Main code file: `index.html`
- In-app release timeline: **◷ 版本** now opens its own independent version drawer, separate from the parameter-tuning panel; metadata is in `versions/manifest.json`, with release-specific Memo, known-failure flags and acceptance status. Each playable version is archived under `versions/vX.Y/index.html`.
- CHANGELOG: `CHANGELOG.md`

### Recovery checkpoints

| Checkpoint | Branch | Source code commit | Test status |
| --- | --- | --- | --- |
| v4.5 mobile-performance baseline | `milestone/v4.5-mobile-baseline` | `45e7eee45494d23a79937c21942d941d78e0e742` | Static validation passed; separate v4.4 tested running in iPhone Safari. v4.5 itself not yet confirmed on iPhone. |
| v4.6 faceted & selection candidate | `milestone/v4.6-faceted-selection-candidate` | `f6f89a4451777e8d89abb1d12b1bae3e3a65ebb6` | Static checks passed; device/WebGL visual and interactive acceptance pending. |

| v4.7 timeline & stable-focus candidate | `milestone/v4.7-timeline-focus-candidate` | See branch head / CHANGELOG | Static checks passed; new iPhone/WebGL rendering and satellite focus ease pending real-device acceptance. |

| v4.8 render recovery, standalone history & editorial Memo candidate | `milestone/v4.8-renderer-recovery-candidate` | See branch head / CHANGELOG | Proven `matrixCoreEdges` crash fixed statically. Safari/WebGL, native device, jitter and controls still pending live validation. |\n\n| v4.9 Gold Ink / quiet triangular focus candidate | `milestone/v4.9-gold-ink-candidate` | See branch head / CHANGELOG | Syntax and targeted static checks passed; saved-Memo look and real GPU/WebGL rendering still require acceptance. |\n\n| v4.10 satellite-safe zoom / facet picking candidate | `milestone/v4.10-satellite-safe-zoom-candidate` | See branch head / CHANGELOG | 14 source checks and syntax check passed; browser/WebGL verification pending. |\n\n| v4.11 responsive hover + continuous hold portal | `milestone/v4.11-interactive-depth-candidate` | See branch head / CHANGELOG | Source/JS checks passed; hover/touch and deep-dive real-device behavior pending. |

| v4.12 golden-facet hover / satellite Thought Dive prototype | `milestone/v4.12-thought-dive-candidate` | See branch head / CHANGELOG | Static checks passed; actual WebGL, hover and mobile touch acceptance pending. |

| v4.13 satellite 3D chamber / intentional facet browsing | `milestone/v4.13-3d-chamber-candidate` | See branch head / CHANGELOG | JavaScript syntax and 13 static assertions passed. Safari/Chrome visual, camera flight and handset interactions not yet verified. |

**Do not edit milestone branches.** Preserve their original commit refs. For recovery, restore the relevant `index.html` from the checkpoint to `main` through an explicit reviewed change. A commit SHA is the definitive version reference.

## Accepted v4.6 requirements (to validate)

1. **Outer thought satellites:** separate genuinely irregular, faceted 3D asteroid shape, lit faces with clearly visible facets, gentle halo, recognizable geometry. Defaults: 96% opacity, 100% glow, 0° hue, 130% visual scale.
2. **Collected thought satellites:** transfer inward and display **small animated matrix/network-star geometry** in the inner core. Inner appearance is independently adjustable from uncollected outer satellite appearance.
3. **Selection facing:** clicking a satellite, triangle or other selectable globe element should smoothly turn the existing globe in place, bringing the selected element to the globe's viewer-facing side relative to the globe's **current position**. Do not reset zoom, camera distance, FOV, orbit target, sphere translation or wallpaper/editorial framing; do not force the globe to the screen center. Smoothest quaternion/short-arc behavior and a strength control are preferred.
4. Preserve existing mobile magazine typography, gold translucent globe, cyan lines, satellite selection, memo, JSON import/export, backups and responsive interaction.
5. Consider GPU load and clear 3D silhouette on iPhone without discarding visual identity.

## Testing and definition of done

- **Code built:** Source produced, basic JavaScript syntax check passes. This does NOT prove WebGL behavior.
- **Desktop QA:** Visuals and selections tested in actual desktop browser.
- **Mobile QA:** Open HTTPS site in iPhone Safari; check rotation, zoom, satellite selection, in-core geometry, camera composition, performance and FPS, local storage and JSON backup/restore.
- **Accepted/stable:** Only after the user confirms visual and interaction requirements, or a sufficiently reliable interactive test demonstrates all of them.

Do not describe code-only changes as tested or accepted.

## Hands-off publishing experience / 使用者確認的免手動工作流程（2026-12-15）

The user should never be asked to manually download and re-upload new app files merely to try an update. The established experience is:

1. The user requests a change or shares feedback in chat.
2. The assistant modifies PerSphere code through GitHub, checks syntax/static regressions, and commits changes with descriptive messages; never claim Safari/WebGL behavior was tested without proof.
3. On publication, the assistant delivers **the same permanent live URL**: https://multitus.github.io/PerSphere/ . Safari/Chrome can refresh to load the published version, although GitHub Pages deployment and browser cache can cause a delay. Verify the live deploy when possible.
4. The exact source of every code update is automatically retained by **Git commits**. The assistant additionally preserves meaningful UI release snapshots in `versions/vX.Y/index.html` with isolated storage identifiers and updates the browsable `versions/index.html`. Create clear milestone branches/tags at important accepted stages.
5. The assistant supplies both a **latest-version link** and a **version-history link** in release replies, together with changes, verification status and any known issue.
6. The user can revisit an older visual build without disturbing the current website, or request restoration of a prior code commit. Avoid force-push, deleting history, or overwriting milestone refs.
7. Important changes to product design language are recorded in this baseline; do not silently replace an accepted aesthetic. Treat v4.4 as first iPhone Safari observed working, but v4.5/v4.6 are not automatically accepted as device-tested.

**Important limits:** GitHub does not create or deploy code changes from chat on its own: the assistant must execute the change when asked and tools/permissions are available. A Git commit saves code, but browser-local favourites, Memo and settings need independent JSON export/backups. Historical preview pages have isolated storage keys, not synchronised personal data. GitHub Pages is public.

### Known regression and mitigation (2026-12-15)\n\n- v4.7 is a **known-broken** 3D renderer build: `matrixCoreEdges` is referenced without a binding. Keep it for traceability, but do not recommend it as a stable visual baseline.\n- v4.8 restores the missing binding and separates version/settings panels. The selected-triangle Memo editor uses an editorial field-note layout.\n- Intermittent drag stutter was also observed without a selection; do not attribute all of it to selection animation. v4.8 caps the largest simulation delta and exposes an optional FPS / >50ms-frame counter, but the root cause needs a real-browser comparison.\n\n### Visual design correction (2026-12-15)\n\n- The user explicitly rejected the solid mint/teal selected triangle and its heavy dark-pencil Memo icon. Maintain the underlying transparent champagne-gold/ivory facets; distinguish selected or annotated faces through subtle warm light and a small gold-ink memory seal, **never an opaque aqua plate**.\n- v4.9 corrects both the selection tint and the separate saved-memo opacity/color override. Memo data and controls remain intact.\n- If a later effect conflicts with the accepted PerSphere visual language, prefer subtle warm geometry/outline cues over high-saturation opaque overlays.\n\n### Camera and picking constraint (confirmed user direction 2026-12-15)

- In **far-view with no selected satellite**, minimum zoom radius is **2.75R**.
- While a **thought satellite is selected**, the zoom limit must stop ahead of that particular satellite's real 3D radial position, not at an arbitrary screen-center point. Outer satellites have +0.68R buffer; inner satellite view has +0.43R buffer.
- Preserve the existing spatial facing behavior without resetting camera framing. A selected satellite must remain in front of the viewer rather than being passed over by zooming.
- Core entry must be intentional. The long-press trigger is now delayed to 800ms and disabled when pressing an actual interactive object.
- Semi-transparent visible triangles from any shell must be pickable (not blocked by the former depth-tier or face-normal filters). Memo functionality remains attached to the same per-facet storage key.
- v4.10 static validation passed. No claim that the live visual/gesture behavior has been accepted until Chrome/Safari is tested.

### Gesture & visual interaction direction (2026-12-15)

- Hover on desktop: a selectable **3D object itself** grows only slightly and brightens softly. Avoid new neon rings or opaque cyan/green face overlays; preserve v4.9 Gold Ink.
- Mobile: there is no hover. Provide instant feedback on finger contact, with a compact golden progress cue for press-and-hold. Keep taps, one-finger rotation and pinch distinguishable.
- Globe holding: pressing the globe starts a **visible charge at once** with no fixed 800ms wait. Releasing before 100%, starting a drag or beginning pinch cancels. Entering the core should be explicit, not a side effect of ordinary wheel zoom.
- Once hold progress reaches **100%**, begin the camera transition **on that frame** (v4.11 hold-triggered 0.72s ease-out camera travel; no additional wait). Do not describe travel itself as instantaneous.
- Within the core, press-and-hold triggers reverse. Entry and return charge effects are independently configurable to **expand** or **contract**; default entry expand, return contract. Persist them in JSON.
- v4.11 replaces the legacy wait/charge logic. The live scene and Safari responsiveness are **not yet tested** by an interactive browser; accept only after user confirms.

### v4.12 interaction language and content boundary (confirmed 2026-12-15)

- **Facet hover:** Triangles must provide visible, restrained interaction feedback. v4.12 uses a thin antique-gold line tracing an actual deformed facet plus slight brightening / expansion; not an opaque mint surface or luminous blue halo.
- **No cursor percentage circle:** Remove on-cursor charge dial. The globe's own scaling/brightness should communicate sustained holding.
- **Mother globe only:** Hold a real mother-globe facet/node/core or its spatial surface to dive to the mother core, and hold within the core to return. Never initiate mother-core depth travel when the held target is a thought satellite; do not count unrelated free particles as mother-globe surface.
- **Thought satellite interior:** Hold an outer or inner thought satellite to explore **that satellite's perspective**, not to enter the mother core. The first prototype uses 8 authored sets of three brief questions, layered/left-aligned editorial typography, soft spatial floating, and an explicit Back return control. Future content generation is a separate feature; do not imply the current prototype infers real people's hidden motives or logic.
- **Gesture safety:** Hold progress starts with physical contact and cancels on drag, pinch or early release. Desktop hover and mobile touch both get feedback.
- Keep v4.11/v4.10 recovery branches and version timeline intact; preserve local Memo/collection keys.
- v4.12 browser-level interactive QA **not yet validated**.

### Spatial philosophy & interaction refinement (2026-12-15; v4.13)

- A selected thought satellite is a **real spatial world to enter**, not a separate HTML reading page. The user rejected v4.12's full-page switch as immersive-breaking.
- For a satellite long press, read that satellite's **actual world position** in the existing Three.js scene and move the camera through the body with a continuous entry/exit. Inside, the 3D shell surrounds the camera and reflection prompts are rendered as depth-separated, gently floating Three.js text meshes.
- Keep the text brief, left aligned, magazine-like, with line wrapping. Show only minimal HUD chrome (small Back control), not an opaque portal page or system modal. Allow mild parallax/looking around on touch and desktop.
- **Quiet default orbit browsing:** no facet hover flash during casual navigation. First select the mother globe (facet, node or core) or press a small opt-in control to arm **◇ 三角探索**. Only then show subtle gold facet outline and light. Second facet click opens its existing Memo; users can disarm at any time.
- A satellite's long press must never invoke mother-core deep dive. Core dive remains available via mother-globe hold as before.
- Ensure no loss of source history, selected-satellite scale/palette settings, 2.75R unselected zoom limit, saved Memo JSON data or version archive.
- v4.13 uses fixed example reflection questions, **not** live AI inference. Real WebGL/mobile validation required before calling it a final experience.

### Browse & compare versions

- Versions homepage: https://multitus.github.io/PerSphere/versions/
- v4.4 (previously observed working on iPhone Safari via Tiiny): https://multitus.github.io/PerSphere/versions/v4.4/
- v4.5 (static-check candidate): https://multitus.github.io/PerSphere/versions/v4.5/
- v4.6 (static-check candidate): https://multitus.github.io/PerSphere/versions/v4.6/\n- v4.7 (known broken, preserved): https://multitus.github.io/PerSphere/versions/v4.7/\n- v4.8 (recovery candidate): https://multitus.github.io/PerSphere/versions/v4.8/\n- v4.9 (Gold Ink / visual candidate): https://multitus.github.io/PerSphere/versions/v4.9/\n- v4.10 (satellite-safe zoom / facet-picking candidate): https://multitus.github.io/PerSphere/versions/v4.10/
- v4.11 (responsive hover + continuous portals candidate): https://multitus.github.io/PerSphere/versions/v4.11/
- v4.12 (gold facet hover + Thought Dive candidate): https://multitus.github.io/PerSphere/versions/v4.12/
- v4.13 (orbital 3D thought chamber / quiet facets candidate): https://multitus.github.io/PerSphere/versions/v4.13/

## Update and release policy

- Keep `main` as the public Pages branch. Current v4.6 presence on main predates the more cautious release policy.
- For future features or risky fixes: create a feature branch, test, then publish to `main` after approval/acceptance (unless the user explicitly asks to update live immediately).
- Before each meaningful milestone, capture a named checkpoint and its exact commit SHA.
- Log why the change was made, what was tested, observed bugs, and what remains unknown.
- If a change breaks behavior, revert/restore code via commit/branch. Do not guess which earlier HTML was correct.

## Important persistence and privacy notes

- GitHub code history preserves **source code**, not a user's browser-local saved settings, selected satellites, or memo data.
- Export thought/Memo JSON and settings JSON before changing browser, domain, or significantly revising persistence logic.
- GitHub Pages from this public repository is publicly accessible. Never commit personal information, API keys or private memos.
- A program update requires a fresh GitHub commit and Pages deployment; importing JSON can update supported settings but cannot introduce arbitrary new 3D code or fix GPU bugs by itself.

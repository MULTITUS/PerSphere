# PerSphere — Project Baseline / 專案基準

Updated: 2026-12-15

## Purpose / 產品核心

PerSphere is a spatial studio for exploring multiple perspectives, thoughts and memories. It should encourage reflection, user agency and calm discovery, not addictive scrolling or performance metrics. Preserve a mature, elegant editorial aesthetic; avoid toy-like UI or unnecessarily busy controls.

## Current build and deployment

- Live site: https://multitus.github.io/PerSphere/
- Repository: https://github.com/MULTITUS/PerSphere
- GitHub Pages source: `main`, `/(root)`
- `main` currently contains **v4.6 candidate**. This is **not yet confirmed working on iPhone Safari**.
- Main code file: `index.html`
- CHANGELOG: `CHANGELOG.md`

### Recovery checkpoints

| Checkpoint | Branch | Source code commit | Test status |
| --- | --- | --- | --- |
| v4.5 mobile-performance baseline | `milestone/v4.5-mobile-baseline` | `45e7eee45494d23a79937c21942d941d78e0e742` | Static validation passed; separate v4.4 tested running in iPhone Safari. v4.5 itself not yet confirmed on iPhone. |
| v4.6 faceted & selection candidate | `milestone/v4.6-faceted-selection-candidate` | `f6f89a4451777e8d89abb1d12b1bae3e3a65ebb6` | Static checks passed; device/WebGL visual and interactive acceptance pending. |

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

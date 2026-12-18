# AUTORIG-2D | ENGLISH IMPLEMENTATION PROMPT FOR CODEX

Blank edition | Offline 2.5D character rigging, editing and recording

This prompt is self-contained. In a new workspace, create the source tree and tests yourself. The file paths in section 12 are optional examples. No private repository, character data or SDK is required.

Act as a senior graphics engineer and interaction designer. Implement a working, reusable edition of AutoRig-2D. Read this entire prompt before editing. Inspect the available repository, renderer, build process, storage and tests. Reuse compatible source code when available. If the original repository is unavailable, build the equivalent application from this specification. Deliver runnable software, documentation and tests. Do not stop at a mockup or a plan.

## 01. NON-NEGOTIABLE STARTUP AND PRIVACY REQUIREMENTS

- Start in an EMPTY, untitled project. Show an empty stage and a prominent local file picker. Keep the application chrome, navigation and import tools. No character, example art, silhouette, poster, watermark, reference image, texture atlas, sample mesh, thumbnail, expression content, background image, audio or video may ship in the blank edition. No default pose data from the owner's character.
- The empty state must be real. Do not hide embedded artwork with CSS. Remove asset payloads, personalized presets, source paths, cached snapshots and model-specific numeric geometry from the distributable. Never fetch a fallback character. Do not include the owner's current HTML, PSD, drawings, videos, downloads or other private files in the delivery.
- Keep reusable algorithms, general rig profiles, empty expression slots and neutral UI defaults. Use generic parameter definitions. Do not bundle another artist's model, SDK samples, proprietary binaries or model-specific data.
- Every launch of the blank application starts empty, even if the same browser previously saved a project. Do not open the last document automatically. Do not erase previous work. Provide explicit Open Project and user-initiated recovery. Isolate storage by application, project identity, revision and rig profile.
- Disable operations that require a model until a valid import succeeds. No fake layers, broken image icons, null dereferences, rendering loop or microphone access on an empty stage. Allow returning to a new empty project with an unsaved-work guard. Failed or cancelled imports must leave the previous document intact.
- Distinguish the blank application from a standalone character HTML explicitly exported by its user. Only the latter may contain the selected project's artwork and open directly to that character. New Project must never silently replace the original source files.
- If working in the original repository, preserve the existing personalized edition and all user data. Use a separate blank build target, for example AutoRig-2D-Blank.html. Never use a repack step that copies the owner's model from an existing HTML into this target.

## 02. PLATFORM AND ARCHITECTURE

- Primary product: an offline single-file HTML application for current Edge and Chrome. It must work from file:// without a server, cloud service, account or Python runtime. Use JavaScript or TypeScript and WebGL 2, with Canvas 2D fallback. Bundle dependencies locally. Avoid external URLs, fonts, analytics and network uploads.
- Keep the visible interface in Traditional Chinese, using the English descriptions below as functional requirements. Make labels, hints and errors accessible. Support mouse, pen and pointer capture, high-DPI canvases, resizing and smaller screens.
- Use a dark navy and black workspace, cyan and cobalt accents, fine geometric lines, compact legible controls and a large unobstructed stage. Original vector UI icons are fine. Do not use the owner's cover artwork as a theme asset.
- Keep rendering, import, model state, editing, preview, physics, expressions, storage, recording and UI separate. Keep only one authoritative model state. Use a document lifecycle with empty, loading, ready and error handling. Release textures, buffers, object URLs, listeners, capture streams and audio resources on replacement or close.
- Preserve the optional developer workflow in VS Code with Python 3.12, psd-tools, NumPy, SciPy Delaunay, PySide6 and ModernGL 3.3 for desktop preview and offline baking. Require explicit artwork selection there as well. The browser editor is the primary feature-complete surface.
- This is an independent 2.5D rigging application. Do not add Cubism model import, SDK runtime dependencies, .moc3 generation, .cmo3 export or proprietary sample assets. Public documentation may inform general techniques.

## 03. IMPORT AND ONE-CLICK RIGGING

- Put project file actions in a clearly labeled section at the bottom of the workbench. Include new project, local layered PSD import, multi-PNG import, update PSD while retaining rigging, import/export project JSON and export complete standalone model HTML.
- Accept one layered PSD using ag-psd in the browser, or multiple transparent PNG files with matching full-canvas dimensions. Sort numbered PNGs naturally from back to front. Validate dimensions, image decoding, memory limits, texture limits and supported layer count before replacing the document.
- Preserve PSD hierarchy, names, order, parent paths, source bounds, visibility, opacity and transparency. Do not rename, merge, reorder or write back to source layers. Store render-specific derivatives separately. Report unsupported masks, blend effects, adjustment layers and missing parts clearly. Never silently discard excess drawable parts.
- Support up to 60 controllable drawable parts. Extract tight alpha bounds with padding and keep the original canvas offsets. Pack textures into an atlas with bleed protection. Generate thumbnails from the user's imported pixels only.
- Infer semantic roles from English and Chinese aliases, group paths, alpha silhouettes, relative positions and facial landmarks. Generic examples include head_base, head_shadow, nose_shadow, eye_white_L, eyeball_R, hair_front, mouth_line_closed, mouth_line_open_A and arm_L_base_1. L and R always mean the character's anatomical sides. Fall back to position only for ambiguous names. Leave unknown parts intact at their original positions. Missing optional features must degrade gracefully.
- One-click modeling creates a neutral mesh, deformation weights, facial anchors, nine pose targets, layer relationships, masks and secondary motion for supported parts. Start with 20 vertices per part where feasible. The current editable limit is 50 vertices, superseding older limits.
- Provide a local preview of imported art, download of the newly built standalone HTML, and return to the previous document. Avoid executing arbitrary user-supplied HTML or imported scripts.
- Updating artwork requires a compatible canvas and matching group paths and layer names. Match duplicates by occurrence within the same path. Report additions, removals and mismatches before committing. Keep existing numerical edits when bounds match. Remap normalized coordinates when crops change. Preserve draw order, both rig profiles, custom topology, poses, curves, pivots, groups, parameters, visibility, expressions and shortcuts. Preserve existing derived eye-closure artwork when the update has no replacement.

## 04. RIG PROFILES AND HEAD MODELING

- Offer a standard rig and an optional alternate auto-rig. Use generic labels such as One-Click Modeling, Enable Auto-Rig, Restore Original Rig and Parameters. Never expose the names of personal reference characters.
- Before enabling the alternate rig, capture a reversible baseline including unsaved edits, layouts, pose keys, controls, links, manual pose and parameter ranges. Recompute from neutral imported geometry. Keep separate saved profiles and an exact restore operation. Do not compound two sets of angle corrections.
- Standard head ranges are yaw +/-45 degrees, pitch +/-30 degrees and roll +/-20 degrees. Alternate ranges are +/-30, +/-20 and +/-30 degrees respectively. Retain the existing 17-parameter adapter when available, using independent generic metadata. Expose AutoRig.GetParameters(), AutoRig.GetParameterValue(id) and AutoRig.SetParameterValue(id, value). Validate IDs and clamp values to declared ranges. Keep redundant legacy controls out of the UI.
- Use a 3 by 3 pose pad. In screen order the top row is character-right/up, up, character-left/up. Middle is character-right, front, character-left. Bottom is character-right/down, down, character-left/down. Provide sliders, stage dragging, neutral reset and continuous interpolation. Snap to the nearest key pose for mesh editing.
- Derive head proportions from the imported artwork. Use a curved 2.5D face surface with depth, foreshortening, normal-based shading and coordinated feature movement. Anchor the nose-line frame to nose_shadow and the rear jaw region to head_shadow when present. Keep jaw, cheek, neck, ears, front/side/back hair, accessories and shoulders connected at diagonal extremes. Prevent tearing, inverted triangles and exposed gaps. Never claim reconstruction of unseen artwork.
- In the standard profile smoothly compress the eye on the turning side to 50 percent horizontal width at maximum yaw. Character-right turn compresses the character-right eye, and vice versa. Keep sclera, iris, pupils, brows and lids aligned. Clip the iris against the eye white. Use the alternate profile's own projection without stacking the standard compensation.
- Offer toggleable facial reference lines without obsolete shadow outlines. Keep the actual shadow artwork. Do not hardcode coordinates from a private reference.

## 05. WORKBENCH AND LAYER BROWSER

- Organize the sidebar into Edit and Browse workspaces with collapsible sections. A small arrow attached to the outside edge collapses or restores the entire workbench, including in recording mode.
- Place Save Rig and Undo above a prominent large Edit Mode button and a smaller Symmetry Mapping button. Use a bright active style, mesh icon, accessible pressed state and explicit exit label. Keep one-click modeling, nine-point poses, guidelines, placement, mesh editing, transforms and perspectives in Edit.
- Entering Edit Mode automatically expands the shared Layer Editor. Include scrollable thumbnails, layer names, visibility controls, checkboxes, current-layer highlight, saved point counts, pending badges and selected count. Clicking a thumbnail chooses one part for topology editing. Checkboxes select multiple parts for transformations.
- Provide show all, hide all, clear selection, select facial parts, solo checked layers and select all saved layouts. Filter selection to saved custom layouts by default in Edit Mode. An unsaved layer must remain accessible by thumbnail for placement. Allow explicitly including default meshes by disabling the filter.
- Keep expression visibility overrides separate from editing visibility and temporary isolation. An unrelated hidden layer must not suddenly become visible after an edit.
- Support face, half-body, full-body and eye close-up views. Provide smooth cursor-centered wheel zoom, right-drag pan, camera reset and full-body demonstration. Keep hit testing correct under zoom, pan and display scaling.

## 06. POINT PLACEMENT AND SINGLE-LAYER DEFORMATION

- Separate rest-topology editing from pose deformation. Automatic placement offers sparse, standard and dense targets of 12, 26 and 50 points. Provide alpha contour, hair-strand direction and regular-grid layouts with adjustable padding. Cover visible edges, narrow strands and interior regions without unnecessary duplicate points.
- Manual placement supports click to add, drag to reposition without warping the artwork, Alt-click to remove and rectangle selection. Do not impose a maximum enclosing frame. Allow points beyond the original crop. Require 3 to 50 distinct, non-collinear points and reject invalid geometry clearly.
- Preview, undo, cancel and apply topology changes. On apply, triangulate and resample all nine poses, UVs, deformation weights, surface, body and accessory data. Preserve compatible groups and indices. Relax unsafe interpolation or reject the change atomically if it would flip triangles. Only deform after applying placement.
- Select individual points, Ctrl-toggle and box-select multiple points. Drag, uniformly scale and rotate the selection. Provide numeric percentage and angle inputs, a draggable rotation center and reset to center. Support reset of the current layer at the current pose.
- Auto-detect up to three linked regions after placement. Allow manual assignment, saving, active-region selection and return to automatic grouping. Share a layer's groups across all nine poses. Reindex groups after deletion and preserve unaffected memberships. Recompute groups for fresh automatic topology.
- Offer Direct editing plus three linked tools. Grid uses a 4 by 4 deformation cage. Curve starts with eight longitudinal handles and permits manual drawing, insertion at the nearest segment, dragging, Alt-delete, regeneration and equal arc-length resampling from 2 to 50 nodes. Curve editing changes handles without deforming the artwork until the user exits curve editing. Use distance along the actual path to propagate movement. Brush provides an adjustable radius, full inner influence, smooth outer falloff and a visible cursor.
- For single-part tools, explicit point selection has priority over the active linked region, followed by the whole layer. Store the last linked mode per part. Save editable curves, grid handles and rotation centers per part and per key pose in normalized crop coordinates, including values outside the crop.

## 07. MULTI-LAYER MOVE, ROTATE, PERSPECTIVE AND BRUSH

- Required workflow: Edit Mode > choose thumbnail > place points > Apply Placement > Save Rig > check saved parts > choose pose > Perspective Lines > brush across layers > Apply and Save.
- Move whole checked parts without changing their internal shapes. Support pointer drag, keyboard arrows for fine movement, Shift acceleration and saved translations. Rotate checked parts around a shared center with drag and a numeric or slider control. Keep these actions in Layer Editor, outside the head pose pad.
- Opening Perspective Lines within Edit Mode must keep the user in Edit Mode. Automatically fit a shared perspective grid to the bounds and center of the checked parts' control points at the current pose. Update on selection changes. Draw a clear center axis, projected grid and visible control points. No manual frame setup.
- Offer yaw +/-45 degrees, pitch +/-35 degrees, depth 0 to 60 percent and group rotation +/-180 degrees. Show valid and unsafe previews distinctly. Disable commit for invalid geometry.
- Default to the cross-layer brush when opening perspective from Edit Mode. Offer Angle Drag and Brush modes, adjustable 15 to 500 screen-pixel radius, influence highlighting and an explicit Move All Points Together option. In local brush mode move every point inside the radius across all checked layers, regardless of single-layer link restrictions. In whole-group mode translate all checked points equally. Unchecked parts must remain unchanged.
- Evaluate brush weights from the projected positions at stroke start. Use one common safe displacement fraction to avoid separating overlapping parts. Preserve accumulated brush offsets when changing projection angles. Undo up to 40 preview strokes, including after angle changes. Avoid recomputing the entire history during slider drags.
- Preview without overwriting original keys. Protect unapplied strokes from accidental pose changes. Cancel discards preview. Apply and Save commits the checked rows as one undoable batch. Return to the integrated editor with selection intact. Keep right-drag panning available.

## 08. SYMMETRY AND UNDO

- Use a dedicated batch symmetry mode in the same layer browser. Show Cancel Mapping and Apply Symmetry. Disable and gray out layers without a terminal _L or _R suffix. Restore prior selections on exit. Do not recreate the obsolete single source/target form.
- Match each checked source to the unique same-name opposite suffix. Skip missing, ambiguous, duplicate or mutually selected pairs with a report. Require saved source and target data before destructive replacement. Never silently overwrite pending work.
- Reflect normalized horizontal coordinates, preserve vertical coordinates and account for unequal crops. Swap left and right columns in every pose row. Reflect the middle column in place. Mirror UV layout, point correspondence, deformation offsets, linked regions, active group, linked mode, curves, cage handles and rotation centers. Rebuild triangulation, weights and winding where needed. Keep target art, names, hierarchy and stacking intact.
- Undo the complete batch in one operation including topology, pose keys, controls and reset references. Keep placement preview undo, brush stroke undo and committed document history distinct.

## 09. PREVIEW, MOTION AND EXPRESSIONS

- Provide manual posing, idle playback, full-body demo, and three selectable idle modes: subtle breathing and micro-sway, speaking with approximately 60 percent motion, and expressive speaking with larger head movement. Coordinate breathing, blinks, pupil pulse, speech and body sway. Freeze procedural motion during precise mesh edits.
- Implement damped spring-mass squash and stretch with bounded time steps, inertia and delayed recovery for hair, body, clothing, sleeves and tassels. Avoid frame-rate-dependent motion and runaway values after tab suspension.
- Idle pupil motion changes width only, from 0.95 to 1.025 over approximately 2.5 seconds. Keep vertical size stable. Preserve the stronger horizontal rebound of roughly 0.8 to 1.2 on blink reopening. Add a subtle outer eyelash bounce at 0.75 times the pupil rebound speed, around 1.2 percent of interocular distance at peak.
- Provide test blink, independent left/right eye closure, blush and eyebrow angles around +/-20 degrees. Allow XY offsets for eyebrows, eye groups, blush, nose and mouth sets, with both sides, character-left or character-right and reset.
- Switch closed, A, O and E mouth drawings instantly without opacity crossfades. Use matching line, interior and tongue parts. Support manual mouth preview and opt-in local microphone lip sync estimated from volume and spectrum. Handle denied permission gracefully. This is vowel estimation, not transcription.
- Provide a Greeting action when suitable arm artwork exists. Keep the alternate arm hidden by default. Blend the arm pose in and out over approximately 0.26 seconds each way, open A immediately, wave twice with separate cuff and tassel lag, maintain breathing, then restore the previous arm and mouth or live voice control. Do not fabricate unavailable personal artwork.
- Combine parameters, eye actions and mouth preview in Browse. Avoid duplicate or deprecated body rotation, hair Z, combined eye and smile controls. Provide four basic emotion slots and named custom expressions. Save directly, recall, overwrite, rename and delete. Preserve face offsets, parameter values, brows, eyes, mouth and independent layer overrides (automatic, force visible, force hidden). Provide reset to automatic.
- Support binding and clearing custom expression shortcuts. Keep bindings consistent on rename and deletion. Allow performance shortcuts in recording mode without hijacking typing, composition or repeated keys.

## 10. BACKGROUNDS, EFFECTS AND RECORDING

- Provide a neutral default stage, a truly empty background mode and a distinct solid chroma-green mode. Remove decorative background imagery and model background layers in empty mode. Do not promise alpha in unsupported video formats.
- Provide four initially empty, user-managed local image slots for PNG, JPEG and WebP. Support switching, replacement and removal. Keep personal media outside the blank distribution.
- Provide off, snowfall and foreground glitch effects with intensity adjustment. Place glitch fragments near the animated outer silhouette and apply a subtle low-opacity CRT scanline treatment over the character. Do not restore the removed sparkle effect.
- Recording mode replaces editing panels with expressions, backgrounds, effects, idle controls and capture controls. Put Exit Recording Mode at the upper left. Keep sidebar collapse and shortcut recall working. Record the composited stage without UI, editing guides or audio. Provide start, stop, downloadable output and clear unsupported-browser errors. Release recording resources on stop.

## 11. STORAGE, EXPORT AND PERFORMANCE

- Save the full editable rig, selected layer, nine pose keys, layouts, links, tool modes, curves, pivots, controls, active profile, original rollback data, expressions, shortcuts, parameter values, current face state and layer switches. Validate imported schema, finite numbers, part identity, counts, indices and orientation before changing live state. Support older compatible files with safe defaults.
- Project JSON stores editable data and settings without image pixels. Explain that matching artwork is required. Provide explicit matching-art selection when opening JSON from an empty application. Avoid silently restoring a different user's local overrides. Report unavailable storage and offer export.
- Complete model HTML includes the current user's character textures, model, editable state and runtime. Give it an independent revision and preserve rollback when applicable. Make it operable without network access or existing local storage. Tell users that separate background media and recordings are not bundled. Escape embedded JSON safely.
- Target smooth 60 FPS on capable hardware. Batch WebGL draws, use alpha-correct blending and eye clipping, reuse typed buffers, cache masks, thumbnails and geometry, evaluate active poses only, update dirty vertex ranges, coalesce pointer events per animation frame and flush final pointer positions. Avoid full texture uploads, unnecessary allocations, synchronous storage writes and layout thrashing during drags. Do not claim a measured frame rate without measurements.

## 12. SOURCE MAP AND VERIFICATION

When present, inspect these files first:
- autorig/preview.html: browser template, UI, rendering, gestures and persistence.
- importers/layers/rig.js and layers.js: importer, runtime bridge and profiles.
- importers/layers/mesh.js, controls.js, selection.js and deform.js: topology, curves, symmetry, selection and deformation.
- importers/layers/build.cjs and repack.cjs: bundling and HTML generation. Add an asset-free build path that can succeed without any pre-existing character HTML.
- autorig/psd.py, bake.py, physics.py, motion.py and desktop.py: Python pipeline. Keep character-specific calibration isolated from the blank edition.
- tests/layer-rig.cjs and tests/test_rig.py: existing regression suites.

Existing PowerShell commands, where applicable:

```powershell
pnpm install --frozen-lockfile --ignore-scripts
pnpm run build
.\.venv\Scripts\python.exe -B -m unittest tests.test_rig
node tests/layer-rig.cjs "<path-to-authorized-test-PSD>"
```

Add and document a dedicated blank build and smoke test. Use locally generated synthetic transparent shapes as test-only fixtures. Never ship fixtures in the application. Existing tests that assume a preloaded character must be adapted or run separately.

### Acceptance checks

1. Launch offline with fresh storage and again with stale saved data. Confirm zero loaded parts, zero artwork, no character-specific assets in the file, no network requests, no console errors and working import controls.
2. Import synthetic PSD and PNG layers. Exercise missing or mismatched files, duplicate names, unequal crops and invalid JSON. Confirm failures leave the current project untouched.
3. Test all nine head poses, both profiles, rollback, eye compression, blink timing, instantaneous vowels, expression editing, greeting recovery and recording controls.
4. Test automatic and manual placement, 50-point limit, off-crop points, non-deforming placement, box selection, scale, pivot, curve editing, link persistence and mirrored batch undo.
5. Save two custom layouts, check both, open perspective, drag with actual pointer events, test local falloff and whole-group movement, change angles, undo a stroke, cancel, commit, reload explicitly and verify untouched layers.
6. Round-trip JSON with matching artwork, update a PSD, then open the complete exported HTML offline in a clean browser context. Verify editable settings and undo boundaries. Reopen the blank application and confirm it is still empty.
7. Check desktop and narrow layouts, camera zoom, pointer accuracy, WebGL fallback, denied microphone access, recording cleanup and responsive dragging. Document any untested cases.

Deliver the blank HTML, maintainable source changes, build commands, a short usage guide and a test report. Describe assumptions and limitations honestly. Keep the owner's original work untouched. The first screen of the delivered blank application must always be ready for the next user's own artwork.

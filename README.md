# Lab 03 — Floor 6 Interactive Web 3D Digital Twin

- **Course:** `010123219 Digital Twin and AI` (Week 03 • Web 3D Fundamentals with Three.js)
- **Student ID:** `6701012610082`
- **Stack:** Single HTML + Vanilla JS + Three.js (`r172.0` via ES Module Import Map)
- **3D Asset:** `floorplan_6f.glb` (6th Floor Academic Wing `601–619`, exported from Blender 5.3)
- **GitHub Repository:** `<INSERT_GITHUB_REPO_URL>`
- **Live Demo URL:** `<INSERT_LIVE_DEMO_URL>`

---

## Implemented Features (4 Lab 03 Requirements)

1. **Lighting & Renderer (`index.html`)**
   - `THREE.WebGLRenderer` configured with `ACESFilmicToneMapping`, `THREE.SRGBColorSpace`, `THREE.PCFSoftShadowMap` (`2048×2048`), and responsive `resize` updates for both `PerspectiveCamera` and `OrthographicCamera`.
   - Image-Based Lighting (IBL) via `PMREMGenerator` + `RoomEnvironment`, paired with directional sun shadows (`DirectionalLight`), `HemisphereLight`, `GridHelper`, and a `ShadowMaterial` floor plane.

2. **Load, Calibrate & Articulate `.glb`**
   - Imports `./floorplan_6f.glb` via `GLTFLoader` (with a local file-picker fallback if opened directly over `file://`).
   - Measures the raw `THREE.Box3`, scales the longest dimension to **`2.0m`**, centers `(X, Z)` at `(0, 0)`, and seats `min.y = 0` flush on the ground grid.
   - Wraps every interior, core, and restroom cubicle door (`Kinetic_Door_*`, `Kinetic_Core_Door_*`) in a dedicated **`THREE.Group` hinge pivot joint** (`Joint_Kinetic_Door_*`) at its exact hinge edge so doors swing open/closed (`0°–85°`) cleanly around the `Y` axis while exterior louvers remain stationary.

3. **Dual Camera, Lerp Focus & Spatial HUD Overlay**
   - **Perspective / Isometric Toggle:** Seamlessly switches between `PerspectiveCamera` and `OrthographicCamera` while preserving `OrbitControls.target`, viewing angle, and apparent framing scale.
   - **Lerp Camera Focus:** Smoothly transitions to `All`, `East Wing`, `Room 603`, `North Core`, and `South Core` (cancels automatically on manual orbit/zoom).
   - **3D-Projected Spatial UI:** Projects 5 zone anchors (`Room-603`, `East Wing (601–602)`, `North Core`, `South Core`, and `Articulated Doors`) to 2D screen coordinates every frame, updating temperature, HVAC kW load, occupancy flow, and door opening angle live.

4. **`<5px` Drag-Guarded Raycasting**
   - Tracks pointer travel between `pointerdown` and `pointerup` and triggers `THREE.Raycaster` picking only when drag distance is `< 5px`.
   - Clones the clicked mesh material(s) temporarily for teal emissive highlighting (disposing previous clones to prevent GPU leaks) and displays part name, category, and calibrated `Box3` bounds in the **Selected Part** inspector.

---

## Local Run Instructions

> Opening `index.html` over `file://` may block automatic `./floorplan_6f.glb` fetching due to browser CORS (a file-picker button is included as fallback). For full automatic loading, serve the folder over HTTP:

```bash
python -m http.server 8093
# Open http://localhost:8093/
```

---

## AI Code Audit Notes (Bugs Caught & Fixed)

1. **Merged Doors Cannot Pivot Around Individual Hinges**
   - *Bug:* Initially all interior and core doors were merged into single meshes (`Interior_Doors` and `Core_Doors`), so rotating them with `THREE.Group` swung every door around the building origin instead of each doorframe.
   - *Fix:* Updated `build_floorplan_3d.py` to export each door leaf (`Kinetic_Door_*`, `Kinetic_Core_Door_*`) as an individual object whose Blender origin sits on its exact hinge edge with swing-direction suffix (`_P` / `_N`), and wrapped each leaf in a `THREE.Group` joint (`buildDoorJoints`) in Three.js.

2. **Site Plinth Inflating `Box3` Calibration Scale**
   - *Bug:* Including `Site_Base_Plinth` (`118m × 44m`) in the `.glb` export caused `Box3` normalization to shrink the building inside the `2.0m` budget and distort elevation alignment.
   - *Fix:* Excluded `Site_Base_Plinth` during `export_scene.gltf` so `Box3` calibrates purely to the Floor 6 building envelope with `fitBox.min.y` seated at `y = 0`.

3. **Shared Material Mutation & GPU Leak on Raycast Selection**
   - *Bug:* Tinting `mesh.material.emissive` directly highlighted every other mesh sharing the same glTF material instance (e.g., all doors or all walls at once).
   - *Fix:* Cloned the selected mesh's material(s) before applying emissive highlight and restored + disposed temporary material clones whenever selection changes or clears.

4. **OrbitControls Fighting Lerp & Incomplete Isometric Zoom Convergence**
   - *Bug:* Manual mouse dragging fought the `animate()` camera lerp until completion, and `activeLerp` could terminate before `orthoCamera.zoom` finished converging when `pos`/`target` were already close.
   - *Fix:* Cancelled `activeLerp` on `OrbitControls`'s `start` event, matched `Perspective` ↔ `Orthographic` apparent scale using `perspCamera.fov`, and added `doneZoom` to the lerp completion check.

5. **Accidental Raycast Selection After Orbiting & Missing Orthographic Resize**
   - *Bug:* Standard `click` handlers fired at the end of camera orbit drags, and naive `resize` handlers updated only `perspCamera.aspect`.
   - *Fix:* Added `< 5px` Euclidean drag-distance guard (`pointerdown` → `pointerup`) and updated both `perspCamera.aspect` and `orthoCamera` frustum bounds inside `updateSizes()`.

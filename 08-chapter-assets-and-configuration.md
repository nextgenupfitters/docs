# Chapter 08 — Assets & Configuration

> This chapter documents the asset and configuration system that feeds the 3D builder: the
> `public/assets/` directory layout, the JSON config loaders, and the three configuration file
> schemas — vehicle configs, light-model mappings, and build/tier presets — each documented
> field-by-field with real excerpts.

**Audience:** Engineers and technical artists who add vehicles, lights, upfits, or build
presets to the configurator.
**Prerequisites:** [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) (how
the engine consumes these assets at runtime). Familiarity with GLB/glTF and a glTF inspector
(Blender, three.js editor) helps for the authoring runbook.
**In this chapter:**
- The `public/assets/` directory layout — what each folder holds
- The config loaders (`configLoader.ts`) and the runtime config → anchor flow
- Schema 1: vehicle config (`{vehicleId}.json`)
- Schema 2: light models (`light-models.json`)
- Schema 3: build/tier presets (`upfitbuilds.json`)
- Runbook: author a vehicle config from a new GLB

---

## 1. The `public/assets/` directory layout

Everything the builder loads at runtime is a static file under `public/assets/`, served
directly by Next.js at the URL path `/assets/...`. There is no asset pipeline or CDN
indirection — the loaders (`src/lib/three/loaders.ts`, `src/lib/config/configLoader.ts`)
`fetch` these paths verbatim. The folders are:

| Folder | Holds | Loaded by | Notes |
|--------|-------|-----------|-------|
| `cars/` | Vehicle GLB models (`ford-explorer-2025.glb`, `dodge-charger-2025.glb`, …) | `loadGLBModel` via `BuilderManager.loadVehicle` | Filename stem is the `vehicleId`; should match the config file. |
| `lights/` | Light/lightbar GLB models (`NV-LB.glb`, `LINEAR-VISOR.glb`, `TN-PRO.glb`, …) | `loadGLBModel` via `BuilderManager.addLight` | Referenced by `modelPath` in `light-models.json`. |
| `upfits/` | Upfit GLB models (`console.glb`, `front-partition.glb`, `push-bumper.glb`, …) | `loadGLBModel` via `BuilderManager.addUpfit` | Referenced by `modelPath` on the `Upfit` catalog entry. |
| `backgrounds/` | Environment/scene GLB models (`crossroad.glb`, `police_station.glb`, `snowroad.glb`, …) | `loadGLBModel` via `BuilderManager.setBackground` | Referenced by `modelPath` on the `Background` catalog entry. |
| `weather/` | HDRI environment maps for time-of-day (`morning.hdr`, `noon.hdr`, `night.hdr`) | `loadHDRI` via `BuilderManager.setTimeOfDay` | Equirectangular `.hdr`; set as `scene.environment`/`background`. |
| `configs/` | The three JSON config files (this chapter's subject) | `configLoader.ts` + component `fetch` calls | `{vehicleId}.json`, `light-models.json`, `upfitbuilds.json`. |
| `sounds/` | Pattern audio clips (`code3.mp3`, `pursuit.mp3`) | Flash-pattern audio (Chapter 07) | One clip per audible pattern. |
| `thumbnails/` | UI preview images, in `cars/`, `lights/`, `upfits/` sub-folders plus scene/preset PNGs | React UI (catalog cards, selectors) | Referenced by `thumbnail` fields on catalog entries. |

> **Note:** Each folder also contains an `index.html` and a few `.bak`/`old` GLB variants
> (e.g. `console.glb.bak`, `NR-180old.glb`, `morning.bk.hdr`). These are not referenced by any
> loader or config and are inert. Treat them as workspace leftovers; the canonical asset is the
> one named in a config or catalog entry. This is catalogued in Chapter 16.

> **Warning:** The asset folders and the **catalog** (the `Vehicle`/`Light`/`Upfit`/`Background`
> lists in `src/lib/api/mockApi.ts`) are two separate sources of truth that must agree. A GLB on
> disk is invisible to the builder unless a catalog entry points at it, and a catalog entry with a
> bad `modelPath` fails silently at load. The config JSON in `configs/` is a third layer that
> binds anchors and LEDs to those models. All three must line up by `id`.

---

## 2. The config loaders

`src/lib/config/configLoader.ts` is a thin, dependency-free module that `fetch`es and parses
the JSON config files. It is the only typed entry point into the config layer; the build-preset
file (`upfitbuilds.json`) is instead fetched directly by UI components (§5).

| Function | Signature | Fetches | Returns | Source |
|----------|-----------|---------|---------|--------|
| `loadVehicleConfig` | `(vehicleId): Promise<VehicleConfig \| null>` | `/assets/configs/{vehicleId}.json` | Parsed config, or `null` if missing/error | `src/lib/config/configLoader.ts:8` |
| `loadLightModelMappings` | `(): Promise<Map<string, LightModelMapping>>` | `/assets/configs/light-models.json` | `Map` keyed by `lightId` (empty `Map` on error) | `configLoader.ts:26` |
| `getLightModelPath` | `(lightId): Promise<string \| null>` | (via the above) | The light's `modelPath`, or `null` | `configLoader.ts:50` |
| `getLightModelMapping` | `(lightId): Promise<LightModelMapping \| null>` | (via the above) | The full mapping incl. LEDs, or `null` | `configLoader.ts:59` |

All four are defensive: a non-OK response or a thrown error is logged via `console.error` and
returns a benign fallback (`null` or an empty `Map`) rather than rejecting
(`configLoader.ts:11`, `:29`, `:41`). A missing vehicle config is therefore *expected* and
non-fatal — `BuilderManager` falls back to procedural anchors when `loadVehicleConfig` returns
`null` (Chapter 06 §3.3).

`loadLightModelMappings` reshapes the on-disk array into a lookup map keyed by `lightId`
(`configLoader.ts:36`):

```ts
const mappings = new Map<string, LightModelMapping>();
data.lights.forEach((light: LightModelMapping) => {
    mappings.set(light.lightId, light);
});
return mappings;
```
— `src/lib/config/configLoader.ts:34`

> **Warning — re-fetched on every lookup.** `getLightModelMapping` and `getLightModelPath`
> each call `loadLightModelMappings`, which re-`fetch`es and re-parses `light-models.json`
> with **no memoization** (`configLoader.ts:59` → `:26`). Installing a build preset of N lights
> issues N fetches of the same file. It is correct but not optimal; memoizing the map is the
> obvious fix. See Chapter 16.

### 2.1 How a vehicle config drives anchor creation at runtime

A vehicle config is inert JSON until `BuilderManager` turns its mounts into empty `Object3D`
**anchors** parented into the loaded GLB scene graph. Lights and upfits are then added as
*children* of an anchor, so they inherit the anchor's position/rotation/scale and (if the
anchor is re-parented to a named GLB node such as a door) move with that part.

```mermaid
flowchart TB
    A["selectVehicle(vehicle)"] --> B["loadVehicleConfig(vehicle.id)<br/>fetch /assets/configs/{id}.json"]
    B --> C{"config found?"}
    C -->|null| P["procedural fallback:<br/>5 bbox-derived anchors"]
    C -->|VehicleConfig| D["merge lightMounts + upfitMounts"]
    D --> E["for each mount:<br/>new Object3D(anchorId)<br/>set position / rotation / scale"]
    E --> F{"mount.parentObject<br/>named?"}
    F -->|yes| G["findObjectByName(model, parentObject)<br/>→ re-parent anchor to that node"]
    F -->|no| H["parent anchor to model root"]
    G --> I["anchors.set(anchorId, anchor)"]
    H --> I
    P --> I
    I --> J["engine.setAnchors(anchors)"]
    J --> K["addLight / addUpfit:<br/>anchor.add(object)"]
    K --> L["object inherits anchor transform;<br/>cameraView frames it on install"]
```

The merge-and-place loop is `createVehicleAnchors` (`src/lib/builder/BuilderManager.ts:266`):

```ts
const allMounts = {
    ...this.currentVehicleConfig.lightMounts,
    ...(this.currentVehicleConfig.upfitMounts ?? {}),
};
Object.entries(allMounts).forEach(([anchorId, mountConfig]) => {
    const anchor = new THREE.Object3D();
    anchor.name = anchorId;
    anchor.position.set(...mountConfig.position);
    anchor.rotation.set(...mountConfig.rotation);
    anchor.scale.set(...mountConfig.scale);
    // ...re-parent to mountConfig.parentObject if named, else model root...
    parentObject.add(anchor);
    anchors.set(anchorId, anchor);
});
```
— `src/lib/builder/BuilderManager.ts:270`

> **Note:** `lightMounts` and `upfitMounts` share one flat anchor namespace once merged. Two
> mounts with the same key would collide — keep anchor keys unique across both maps.

---

## 3. Schema 1 — Vehicle config (`public/assets/configs/{vehicleId}.json`)

One file per vehicle, named for the `vehicleId` (which equals the GLB filename stem). It
declares the vehicle's identity, bounding dimensions, and every mount point where a light or
upfit may attach. The shape is the TypeScript interface `VehicleConfig`
(`src/types/vehicleConfig.ts:23`).

### 3.1 Top-level fields

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `id` | `string` | Yes | Vehicle identifier; matches the filename stem and the catalog `Vehicle.id`. |
| `name` | `string` | Yes | Human-readable label (e.g. `"2025 Ford Explorer"`). |
| `dimensions` | `{ width, height, length }` (numbers) | Yes | Bounding dimensions in metres. Informational here; the procedural fallback uses the *model's* bounding box, not these. |
| `lightMounts` | `{ [anchorId]: LightMountConfig }` | Yes | Map of anchor id → mount transform for **lights**. |
| `upfitMounts` | `{ [anchorId]: LightMountConfig }` | No | Same shape, for **upfits** (consoles, partitions, bumpers, racks, cases). |

Source: `src/types/vehicleConfig.ts:23`. Top of the real file
(`public/assets/configs/ford-explorer-2025.json:2`):

```json
{
  "id": "ford-explorer-2025",
  "name": "2025 Ford Explorer",
  "dimensions": { "width": 2.0, "height": 1.8, "length": 5.0 },
  "lightMounts": { "...": "..." },
  "upfitMounts": { "...": "..." }
}
```

### 3.2 The mount object (`LightMountConfig`)

Every entry under `lightMounts` and `upfitMounts` is a `LightMountConfig`
(`src/types/vehicleConfig.ts:12`). Despite the name, the same shape serves both lights and
upfits.

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `anchorId` | `string` | Yes | The anchor's logical id. **Note:** this is the *value*, not necessarily the map key — see the warning below. |
| `position` | `[x, y, z]` | Yes | Anchor position in the parent's local space, metres. |
| `rotation` | `[x, y, z]` | Yes | Euler rotation in **radians** (e.g. `-1.56 ≈ -90°`). |
| `scale` | `[x, y, z]` | Yes | Anchor scale; the attached model inherits it. |
| `parentObject` | `string` | No | Exact name of a node in the GLB to re-parent the anchor under (e.g. `"Hinge_Door_Rear"`), so the light moves with that part. If the name is not found, the anchor falls back to the model root and a warning is logged (`BuilderManager.ts:289`). |
| `cameraView` | `{ position:[x,y,z], target:[x,y,z] }` | No | Where to fly the camera when this anchor is installed/focused. `position` is the camera's world position; `target` is the `OrbitControls` look-at point (`vehicleConfig.ts:7`). |
| `requiresDoors` | `boolean` | No | If `true`, the build flow opens the doors before zooming (for interior mounts). |
| `requiresTrunk` | `boolean` | No | If `true`, the build flow opens the trunk/rear before zooming. |

A roof mount with a camera framing (`public/assets/configs/ford-explorer-2025.json:10`):

```json
"ATTACH_ROOF": {
  "anchorId": "ATTACH_ROOF",
  "position": [0.00, 1.60, 0.00],
  "rotation": [-0.01, -1.56, 0.00],
  "scale": [0.62, 0.63, 0.62],
  "cameraView": { "position": [4.0, 2.5, 0.0], "target": [0.0, 1.6, 0.0] }
}
```

A mount parented to a moving door, so the light swings open with it
(`ford-explorer-2025.json:90`):

```json
"ATTACH_GRILLE_LEFT_REAR": {
  "anchorId": "ATTACH_GRILLE",
  "position": [0.28, -0.55, -0.49],
  "rotation": [-1.57, 3.15, 1.57],
  "scale": [0.50, 0.50, 0.48],
  "parentObject": "Hinge_Door_Rear",
  "cameraView": { "position": [3.0, 0.8, -3.5], "target": [0.3, 0.0, -1.8] }
}
```

An interior upfit that needs the doors open first (`ford-explorer-2025.json:257`):

```json
"ATTACH_CONSOLE": {
  "anchorId": "ATTACH_CONSOLE",
  "position": [0.00, 0.74, 0.40],
  "rotation": [0.00, -0.01, 0.00],
  "scale": [0.64, 0.64, 0.64],
  "requiresDoors": true,
  "cameraView": { "position": [1.43, 1.77, -0.24], "target": [-0.08, 0.59, 0.33] }
}
```

> **Warning — `anchorId` vs. map key.** `createVehicleAnchors` names each anchor from the
> **map key** (`anchor.name = anchorId` where `anchorId` is the `Object.entries` key), not from
> the inner `"anchorId"` field (`BuilderManager.ts:274`–`:276`). In the real Ford Explorer file
> several distinct keys share the inner value `"anchorId": "ATTACH_GRILLE"` (e.g.
> `ATTACH_GRILLE_LEFT_BOTTOM`, `ATTACH_GRILLE_LEFT_REAR`, `ATTACH_GRILLE_LEFT_CARGO` at
> `ford-explorer-2025.json:70`, `:90`, `:123`). What the builder actually addresses is the
> **map key**, so keys must be unique; the inner `anchorId` is effectively documentation. Build
> presets reference the **map key** (§5). Keep the two in sync to avoid confusion.

> **Note — radians, not degrees.** `rotation` arrays are passed straight to
> `anchor.rotation.set(...)`, which is radians. `-1.57` is a quarter turn. Authoring in degrees
> and forgetting to convert is the most common transform mistake.

---

## 4. Schema 2 — Light models (`public/assets/configs/light-models.json`)

A single file maps each file-based light's `lightId` to its GLB and its emissive-LED
configuration. `BuilderManager.addLight` consumes it via `getLightModelMapping(light.id)`
during install (Chapter 06 §3.2). The file is one object with a `lights` array; each element is
a `LightModelMapping` (`src/types/vehicleConfig.ts:46`).

### 4.1 `LightModelMapping`

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `lightId` | `string` | Yes | Lookup key; must equal the catalog `Light.id`. Indexed into the `Map` by the loader (`configLoader.ts:37`). |
| `modelPath` | `string` | Yes | URL path to the GLB under `public/`, e.g. `/assets/lights/NV-LB.glb`. |
| `category` | `string` | Yes | Grouping label (`lightbar`, `visor`, `grille`, `corner`, `mirror`, `pillar`, `utility`). Mirrors `LightCategory` in `src/types/builder.ts:38`. |
| `leds` | `LEDConfig[]` | No | The emissive groups that make this model glow and flash. If omitted/empty, the model renders but never animates (see warning). |

### 4.2 `LEDConfig`

Each entry in `leds` (`src/types/vehicleConfig.ts:39`) turns a set of named meshes into an
animatable emissive group:

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `color` | `string` (hex) | Yes | Emissive colour, e.g. `"#FF0000"` (red), `"#0000FF"` (blue), `"#FFBF00"` (amber). |
| `emissiveIntensity` | `number` | Yes | Glow strength; comment notes 0–10, typical 1–3 (`vehicleConfig.ts:41`). Tuned per model so LEDs read against the deliberately dim scene lighting (Chapter 06 §2.1). |
| `emissiveMeshNames` | `string[]` | Yes | Exact mesh names inside the GLB to make glow. **Only listed meshes light up.** |
| `positionOffset` | `[x, y, z]` | No | Optional position nudge; described in the type as a debugging aid (`vehicleConfig.ts:43`). |

A single-group white lightbar (`public/assets/configs/light-models.json:3`):

```json
{
  "lightId": "lightbar-top-led",
  "modelPath": "/assets/lights/NV-LB.glb",
  "category": "lightbar",
  "leds": [
    { "color": "#FFFFFF", "emissiveIntensity": 0.2,
      "emissiveMeshNames": ["Cube105_1"], "positionOffset": [0, 0, 0] }
  ]
}
```

A two-group red/blue light — separate `LEDConfig` entries let a single model carry independent
colour zones the pattern engine can drive against each other (`light-models.json:101`):

```json
{
  "lightId": "nr-180",
  "modelPath": "/assets/lights/NR-180.glb",
  "category": "lightbar",
  "leds": [
    { "color": "#FF0000", "emissiveIntensity": 2.0, "emissiveMeshNames": ["LED_Red", "Lens"] },
    { "color": "#0000FF", "emissiveIntensity": 2.0, "emissiveMeshNames": ["LED_Blue", "Lens"] }
  ]
}
```

> **Note — many `lightId`s can share one GLB.** `left-visor` and `right-visor` both point at
> `/assets/lights/D12.glb` but differ only in `color` (red vs. blue) — one model, two catalog
> entries (`light-models.json:29`, `:41`). Re-skinning a model for a new colour is a config
> change, not a new asset.

> **Warning — no `leds` means no flashing.** `engine.addLight` registers LEDs with the
> animation system only when `enhancedData.leds` is non-empty (`BuilderEngine.ts:325`; Chapter 06
> §2.4). A mapping with an omitted/empty `leds` array renders the model but it will never flash.
> If a mesh name is misspelled it is silently skipped — the lens simply stays dark.

For the surrounding "wire a new light model" procedure (adding the GLB and the catalog entry),
see [Chapter 06 §7.2](06-chapter-3d-builder-engine.md). The deeper treatment of how
`emissiveMeshNames`/zones map onto flash patterns is [Chapter 07](07-chapter-light-system-and-flash-patterns.md).

---

## 5. Schema 3 — Build/tier presets (`public/assets/configs/upfitbuilds.json`)

This file backs the **Build** selector — one-click "starter" configurations grouped by use
case (Admin, Patrol, Undercover) and graded into tiers (Basic, Premium, Elite). Unlike the
other two files it is **not** loaded through `configLoader.ts`; UI components `fetch` it
directly: `BuildSelector` (`src/components/builder/BuildSelector.tsx:45`), the landing
`StartWizard` (`src/app/page.tsx:260`), and `BuilderTopBar` (`src/components/builder/BuilderTopBar.tsx:314`).

There is no exported TypeScript interface for this file; the canonical shape is the local
`Build`/`BuildTier` interfaces declared in `BuildSelector.tsx:8`.

### 5.1 Structure

```
{ builds: [ Build, ... ] }            // builds → tiers → lights[] / upfits[]
```

**`Build`** (`BuildSelector.tsx:14`):

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `id` | `string` | Yes | Build identifier (`admin`, `patrol`, `undercover`). |
| `name` | `string` | Yes | Display name (e.g. `"Patrol Build"`). |
| `description` | `string` | Yes | One-line summary shown in the selector. |
| `tiers` | `BuildTier[]` | Yes | Ordered tiers, increasing in equipment. |

**`BuildTier`** (`BuildSelector.tsx:8`):

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `id` | `string` | Yes | Tier id (`basic`, `premium`, `elite`). |
| `name` | `string` | Yes | Tier display name. |
| `lights` | `{ anchorId, lightId }[]` | Yes | Light placements: each pairs a vehicle **anchor map key** with a catalog `Light.id`. |
| `upfits` | `{ anchorId, upfitId }[]` | Yes | Upfit placements: anchor map key + catalog `Upfit.id`. |

The `basic` tier of the Patrol build (`public/assets/configs/upfitbuilds.json:66`):

```json
{
  "id": "basic",
  "name": "Basic",
  "lights": [
    { "anchorId": "ATTACH_ROOF", "lightId": "lightbar-top-led" },
    { "anchorId": "ATTACH_GRILLE_LEFT", "lightId": "grille-light-led" },
    { "anchorId": "ATTACH_GRILLE_RIGHT", "lightId": "grille-light-led" },
    { "anchorId": "ATTACH_MIRROR_LEFT", "lightId": "mirror-light" },
    { "anchorId": "ATTACH_MIRROR_RIGHT", "lightId": "mirror-light" }
  ],
  "upfits": [ { "anchorId": "ATTACH_ROOF", "upfitId": "cargo-barrier" } ]
}
```

### 5.2 How a preset is applied

`BuildSelector.handleApply` clears the scene, then iterates the chosen tier, resolving each
`lightId`/`upfitId` against the loaded catalogs and installing it on its `anchorId`
(`BuildSelector.tsx:60`):

```ts
manager.clearAllLights();
manager.clearAllUpfits();
for (const item of selectedTier.lights) {
    const light = availableLights.find((l) => l.id === item.lightId);
    if (light) await manager.addLight(light, item.anchorId).catch(() => {});
}
for (const item of selectedTier.upfits) {
    const upfit = availableUpfits.find((u) => u.id === item.upfitId);
    if (upfit) await manager.addUpfit(upfit, item.anchorId).catch(() => {});
}
```
— `src/components/builder/BuildSelector.tsx:64`

> **Warning — three integrity contracts.** A preset entry is silently dropped if (a) its
> `lightId`/`upfitId` is not in the catalog (`find` returns `undefined`, `BuildSelector.tsx:67`),
> or (b) its `anchorId` does not exist on the current vehicle (`addLight` throws and the
> `.catch(() => {})` swallows it). Presets therefore assume a vehicle whose config defines all
> the referenced anchors — they are authored against the Ford Explorer anchor set. Adding a
> vehicle with a different anchor naming scheme will quietly produce partial builds. Logged for
> Chapter 16.

> **Note:** This component-side preset application is distinct from `BuilderManager.applyPreset`,
> which is still a stub (Chapter 06 §3.5). The working build feature lives entirely in the UI
> components and `addLight`/`addUpfit`.

---

## 6. Runbook — Author a vehicle config from a new GLB

> **Runbook:** Turn a freshly exported vehicle GLB into a correctly anchored, camera-aware
> `{vehicleId}.json`. This covers the **config authoring** only; for dropping in the GLB,
> registering the catalog `Vehicle`, and final verification, follow
> [Chapter 06 §7.1](06-chapter-3d-builder-engine.md), and for wiring lights
> [Chapter 06 §7.2](06-chapter-3d-builder-engine.md).

**Prerequisite:** the GLB is in `public/assets/cars/{vehicleId}.glb` and a `Vehicle` catalog
entry exists (Chapter 06 §7.1). Pick `{vehicleId}` once and use it for the GLB, the catalog
`id`, and the config filename.

1. **Create the file.** Add `public/assets/configs/{vehicleId}.json` with the top-level shape
   from §3.1: `id`, `name`, `dimensions`, `lightMounts: {}`, `upfitMounts: {}`. Match `id` to
   the filename stem so `loadVehicleConfig` finds it (`configLoader.ts:8`).

2. **Inventory the GLB node names.** Open the GLB in a glTF inspector (Blender, the three.js
   editor, or `gltf-transform inspect`) and record:
   - the names of any **moving parts** you want lights to follow — doors, hatches, mirror
     housings (the Ford Explorer uses `Hinge_Door_Rear`, `Hinge_Door_Front_Left/Right`,
     `ford-explorer-2025.json:95`, `:148`, `:159`). These become `parentObject` values, so they
     must be **exact**.
   - the animation clip names, if any — name door/trunk clips `OpenDoors` and `OpenBack` so the
     manager's `toggleDoors`/`toggleTrunk` find them (Chapter 06 §3.4).

3. **Add a mount per anchor.** For each place a light or upfit should attach, add an entry to
   `lightMounts` (lights) or `upfitMounts` (upfits). Use a **unique map key** as the anchor name
   (the build presets and the UI address this key — §3.2 warning). Start each mount with a
   neutral transform and tune iteratively:
   ```json
   "ATTACH_ROOF": {
     "anchorId": "ATTACH_ROOF",
     "position": [0, 1.6, 0], "rotation": [0, 0, 0], "scale": [1, 1, 1]
   }
   ```

4. **Derive the transforms.** `position`/`rotation`/`scale` are the anchor's transform in its
   parent's local space; `rotation` is in **radians** (§3.2). The fastest loop is empirical:
   load the vehicle in `/dashboard/builder`, install the intended light on the anchor, and nudge
   the three arrays until it sits right. Scale also shrinks/grows the attached model since it
   inherits the anchor scale (e.g. mirror mounts at `scale: [0.05, 0.05, 0.05]`,
   `ford-explorer-2025.json:147`).

5. **Use `parentObject` for moving parts.** If a light belongs on a door/hatch, set
   `parentObject` to the exact node name from step 2. The anchor re-parents to that node and the
   light moves with it; an unmatched name logs a warning and falls back to the model root
   (`BuilderManager.ts:283`–`:290`). Confirm by toggling doors/trunk in the builder.

6. **Author each `cameraView`.** Give every mount a `cameraView` so installing it frames the
   part. `position` is where the camera flies to; `target` is the look-at — usually set `target`
   at or near the mount's `position` and `position` a few metres out on the relevant side (front
   mounts use positive Z, rear mounts negative Z; left positive X, right negative X — compare
   `ATTACH_GRILLE_LEFT` vs `ATTACH_GRILLE_RIGHT`, `ford-explorer-2025.json:50`, `:60`).

7. **Flag interior mounts.** For anything inside the cabin or cargo area, set
   `requiresDoors: true` and/or `requiresTrunk: true` so the build flow opens the relevant part
   before zooming (e.g. the console and rear partition, `ford-explorer-2025.json:262`, `:295`).

8. **Verify.** Reload the builder; the console should log `Created N anchor points from config`
   (`BuilderManager.ts:296`) rather than the procedural fallback message. Install a light on each
   new anchor and confirm placement, parenting (open the doors), and camera framing. Then, if you
   want the vehicle to support the Build selector, ensure your anchor **keys** match those the
   presets reference (§5), or author vehicle-specific presets in `upfitbuilds.json`.

> **Note:** If `loadVehicleConfig` returns `null` (file missing or invalid JSON), the manager
> silently uses five bounding-box-derived procedural anchors and no `cameraView`/`parentObject`
> support (`BuilderManager.ts:298`). Seeing only `ATTACH_ROOF/ROOF_FRONT/GRILLE/MIRROR_*` is the
> tell-tale sign your config did not load — validate the JSON and the filename.

---

## See also
**Why this exists →** [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) — the user-facing motivation for vehicles, lights, builds, and scenes.

- [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) — how the engine and manager consume these configs at runtime; the "add a vehicle" and "wire a light" runbooks this chapter cross-references.
- [Chapter 07 — Light System & Flash Patterns](07-chapter-light-system-and-flash-patterns.md) — how `leds`/`emissiveMeshNames` become animated emergency patterns.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the un-memoized config fetch, leftover `.bak`/`old` assets, and preset/anchor coupling noted here.

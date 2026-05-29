# Chapter 06 — The 3D Builder Engine

> This chapter is the technical reference for the heart of the platform: the Three.js-powered
> 3D vehicle configurator. It explains how the builder is layered, how a vehicle and its
> lights/upfits are loaded and placed, how assets are cached, and how the React layer wires
> and tears the engine down.

**Audience:** Engineers maintaining or extending the 3D builder.
**Prerequisites:** [Chapter 05 — System Architecture](05-chapter-system-architecture.md);
familiarity with Three.js (scene/camera/renderer, `Object3D`, GLTF). For the *user-facing*
view of the same feature, read [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) first.
**In this chapter:**
- The three-layer architecture and why it is split that way
- `BuilderEngine` — the low-level Three.js core
- `BuilderManager` — the high-level orchestration layer
- The React integration: `BuilderContext` + `BuilderCanvas` lifecycle
- Asset loading & caching (`loaders.ts`, `configLoader.ts`)
- End-to-end data-flow diagrams
- Runbooks: adding a vehicle; wiring a new light model

---

## 1. Architecture at a glance

The builder is deliberately split into **three layers**, each with a single responsibility.
This keeps Three.js plumbing out of React, and business logic out of the render loop.

```mermaid
flowchart TB
    subgraph React["React layer (UI + state)"]
        Canvas["BuilderCanvas.tsx<br/>mounts canvas, owns lifecycle"]
        Ctx["BuilderContext.tsx<br/>catalogs + selections + actions"]
        UI["Builder UI components<br/>(Sidebar, Overlay, Selectors)"]
    end
    subgraph Controller["Controller layer"]
        Mgr["BuilderManager.ts<br/>vehicle / light / upfit lifecycle,<br/>config → anchors, animations"]
    end
    subgraph Engine["Engine layer (Three.js)"]
        Eng["BuilderEngine.ts<br/>scene, camera, renderer,<br/>controls, lights, ground, RAF loop"]
        LAS["LightAnimationSystem.ts<br/>flash-pattern sequencer"]
    end
    Helpers["loaders.ts / configLoader.ts<br/>GLB + HDRI + JSON (cached)"]

    UI --> Ctx
    Canvas --> Ctx
    Ctx -->|calls| Mgr
    Canvas -->|constructs| Eng
    Canvas -->|constructs| Mgr
    Mgr -->|drives| Eng
    Mgr --> Helpers
    Eng --> LAS
```

| Layer | File | Responsibility | What it must *not* do |
|-------|------|----------------|-----------------------|
| Engine | `src/lib/three/BuilderEngine.ts` | Own the WebGL renderer, scene, camera, `OrbitControls`, scene lighting, ground plane, and the `requestAnimationFrame` loop. | Know about vehicles, lights, or business concepts. |
| Controller | `src/lib/builder/BuilderManager.ts` | Load vehicles/lights/upfits, parse config → anchors, run door/trunk animations, restore saved configurations. | Touch React state or the DOM. |
| React | `src/components/builder/BuilderContext.tsx`, `BuilderCanvas.tsx` | Hold catalogs and current selections, expose async actions, mount the canvas, and manage construction/disposal. | Reach into Three.js objects directly. |

> **Note:** The flash-pattern engine (`LightAnimationSystem`) is owned by `BuilderEngine` and
> updated every frame, but its internals — zones, patterns, emissive materials — are
> documented separately in [Chapter 07](07-chapter-light-system-and-flash-patterns.md). This
> chapter treats it as a black box driven by the engine's loop.

---

## 2. `BuilderEngine` — the Three.js core

`BuilderEngine` is constructed with a single `HTMLCanvasElement` and builds the entire scene
graph in its constructor (`src/lib/three/BuilderEngine.ts:47`). It exposes a small imperative
API and keeps all Three.js details private.

### 2.1 Scene setup constants

The constructor wires up camera, renderer, controls, lighting, ground, and the light-animation
system, then registers a resize handler (`src/lib/three/BuilderEngine.ts:47`). The concrete
values below are intentional and worth preserving:

| Subsystem | Setting | Value | Source |
|-----------|---------|-------|--------|
| Camera | type / FOV / near / far | `PerspectiveCamera`, 60°, 0.1, 1000 | `BuilderEngine.ts:82` |
| Camera | default position / look-at | `(5.01, 1.43, 0.02)` → `(0.30, 1.21, -1.09)` | `BuilderEngine.ts:90` |
| Renderer | flags | `antialias`, `preserveDrawingBuffer: true` | `BuilderEngine.ts:100` |
| Renderer | shadows | enabled, `PCFSoftShadowMap` | `BuilderEngine.ts:109` |
| Renderer | tone mapping / color | `CustomToneMapping`, exposure 1.0, `SRGBColorSpace` | `BuilderEngine.ts:111` |
| Controls | damping / distance / polar | damping 0.05, min 2, max 20, maxPolar π/2 | `BuilderEngine.ts:124` |
| Lights | ambient / hemisphere | 0.3 / 0.6 | `BuilderEngine.ts:140` |
| Lights | directional (sun) / fill | 1.0 @ `(5,10,7)`, 4096² shadow map / 0.2 | `BuilderEngine.ts:149` |
| Ground | plane / material | 20×20, `ShadowMaterial` opacity 0.3 | `BuilderEngine.ts:175` |

> **Note — why the lights are dim.** Ambient and hemisphere intensities are deliberately
> reduced (`0.3` and `0.6`, down from `0.8`/`2.0` per the inline comments) so that scene
> lighting does not overpower the **emissive** LED materials the lights use. If you brighten
> the scene, emergency lights will visually wash out. See `BuilderEngine.ts:138`.

`preserveDrawingBuffer: true` is what makes screenshots work — without it,
`renderer.domElement.toDataURL()` would return a blank image (`BuilderEngine.ts:104`,
`BuilderEngine.ts:429`).

### 2.2 The render loop

The loop is a private bound arrow function gated by an `isRunning` flag, driven by
`requestAnimationFrame`:

```ts
private animate = () => {
    if (!this.isRunning) return;
    this.animationId = requestAnimationFrame(this.animate);
    const delta = this.clock.getDelta();
    this.controls.update();
    this.lightAnimationSystem.update(delta);      // flash patterns
    if (this.animationCallback) {
        this.animationCallback(delta);            // e.g. vehicle AnimationMixer
    }
    this.renderer.render(this.scene, this.camera);
};
```
— `src/lib/three/BuilderEngine.ts:206`

Two extension points feed the loop:
- **`lightAnimationSystem.update(delta)`** advances the active flash pattern (Chapter 07).
- **`animationCallback`** is an external hook (`BuilderEngine.ts:231`). `BuilderManager` uses
  it to drive the vehicle's `AnimationMixer` for door/trunk animations (§3.4).

`start()`/`stop()` toggle `isRunning` and start/cancel the RAF loop
(`BuilderEngine.ts:238`, `BuilderEngine.ts:249`).

### 2.3 Camera animation

Light/upfit installs zoom the camera to a configured viewpoint. `animateCameraTo()` performs
an ease-out-cubic interpolation of both the camera position and the `OrbitControls` target
over a default 900 ms, cancelling any in-flight animation first:

```ts
const eased = 1 - Math.pow(1 - t, 3); // ease-out cubic
this.camera.position.lerpVectors(startPos, endPos, eased);
this.controls.target.lerpVectors(startTarget, endTarget, eased);
this.controls.update();
```
— `src/lib/three/BuilderEngine.ts:446`

`resetCamera()` simply animates back to the default pose (`BuilderEngine.ts:436`).

### 2.4 `BuilderEngine` public API

| Method | Signature | Purpose | Source |
|--------|-----------|---------|--------|
| `start` / `stop` | `(): void` | Start / stop the RAF loop | `:238`, `:249` |
| `getScene` / `getCamera` / `getRenderer` / `getControls` | `(): …` | Accessors for the Three.js primitives | `:262`, `:269`, `:276`, `:480` |
| `getCurrentVehicle` / `setCurrentVehicle` | `(model \| null)` | Swap the vehicle model (removes the old one) | `:283`, `:290` |
| `getAnchors` / `setAnchors` | `(Map)` | Store the anchor map for the current vehicle | `:307`, `:314` |
| `addLight` | `(id, obj, enhancedData?, anchorId?)` | Track a light and register its LEDs with the animation system | `:321` |
| `removeLight` / `clearAllLights` | `(id)` / `()` | Detach light(s) and unregister from animation | `:336`, `:351` |
| `addUpfit` / `removeUpfit` / `clearAllUpfits` | `(id, obj)` / … | Track / detach upfits (no animation) | `:379`, `:387`, `:399` |
| `setBackground` | `(obj \| null)` | Swap the environment model | `:412` |
| `setAnimationCallback` | `(fn \| null)` | Register a per-frame callback | `:231` |
| `animateCameraTo` / `resetCamera` | `(pos, target, dur?)` / `()` | Smooth camera moves | `:446`, `:436` |
| `takeScreenshot` | `(): string` | PNG data URL of the current frame | `:429` |
| `getLightAnimationSystem` | `(): LightAnimationSystem` | Access the pattern engine | `:365` |
| `dispose` | `(): void` | Stop loop, remove listeners, dispose controls/renderer, clear scene & maps | `:487` |

> **Warning:** `addLight` registers LEDs with the animation system *only* when
> `enhancedData.leds` is non-empty (`BuilderEngine.ts:325`). A light loaded without an LED
> config will render but will never flash. LED configs come from `light-models.json`
> (see §5 and the runbook in §7.2).

---

## 3. `BuilderManager` — orchestration

`BuilderManager` wraps a single `BuilderEngine` (`src/lib/builder/BuilderManager.ts:55`) and
holds all the *domain* state the engine deliberately knows nothing about: the current vehicle
and its parsed config, the anchor map, installed lights/upfits (as metadata), and the
`AnimationMixer`.

### 3.1 Loading a vehicle

`loadVehicle(vehicle)` is the orchestration entry point (`BuilderManager.ts:62`):

1. **Load config** — `loadVehicleConfig(vehicle.id)` fetches `/assets/configs/{id}.json`
   (`BuilderManager.ts:67`). If absent, the manager falls back to procedural anchors (§3.3).
2. **Load the GLB with animations** — `loadVehicleWithAnimations()` uses a `GLTFLoader` with
   the meshopt decoder, enables shadows on every mesh, and resolves the full `GLTF` so
   animation clips survive (`BuilderManager.ts:105`).
3. **Set the model** on the engine (`BuilderManager.ts:80`).
4. **Set up animations** if any clips exist (§3.4).
5. **Create anchors** from the config (§3.3).
6. **Soften the glass** — `adjustWindowTransparency(0.1)` makes windows 90% transparent so
   interior upfits are visible (`BuilderManager.ts:93`, `:624`).

```mermaid
sequenceDiagram
    participant Ctx as BuilderContext
    participant Mgr as BuilderManager
    participant Cfg as configLoader
    participant Ld as loaders (GLTFLoader)
    participant Eng as BuilderEngine

    Ctx->>Mgr: loadVehicle(vehicle)
    Mgr->>Cfg: loadVehicleConfig(vehicle.id)
    Cfg-->>Mgr: VehicleConfig | null
    Mgr->>Ld: load(vehicle.modelPath)
    Ld-->>Mgr: GLTF (scene + animations)
    Mgr->>Eng: setCurrentVehicle(model)
    Mgr->>Mgr: setupAnimations(model, clips)
    Mgr->>Mgr: createVehicleAnchors(model)
    Mgr->>Eng: setAnchors(anchors)
    Mgr->>Mgr: adjustWindowTransparency(0.1)
```

### 3.2 Installing a light

`addLight(light, anchorId)` returns a unique `instanceId` and is the path used both for
manual installs and for restoring saved configurations (`BuilderManager.ts:328`):

1. Resolve the anchor; throw if it does not exist (`BuilderManager.ts:330`).
2. Mint an `instanceId` of the form `${light.id}_${Date.now()}_${random}`
   (`BuilderManager.ts:335`).
3. Build the 3D object:
   - **Procedural** lights call `ProceduralLightFactory[type](options)` (Chapter 07);
     `mirror_light` is given a `left`/`right` side derived from the anchor id
     (`BuilderManager.ts:341`).
   - **File-based** lights resolve `getLightModelMapping(light.id)`, load the GLB via
     `loadGLBModel`, and apply `enhanceLightModelWithConfig(...)` to turn the configured
     meshes into animatable emissive LEDs (`BuilderManager.ts:354`).
4. Attach the object to the anchor (`anchor.add(lightObject)`, `BuilderManager.ts:376`).
5. Track metadata in `installedLights` and call `engine.addLight(instanceId, obj,
   enhancedData, anchorId)` (`BuilderManager.ts:396`).
6. `focusOnAnchor(anchorId)` zooms the camera to the anchor's `cameraView` if one is defined
   (`BuilderManager.ts:401`, `:725`).

```mermaid
sequenceDiagram
    participant UI as LightSelector
    participant Mgr as BuilderManager
    participant Cfg as configLoader
    participant Ld as loaders
    participant Enh as lightEnhancer
    participant Eng as BuilderEngine

    UI->>Mgr: addLight(light, anchorId)
    alt procedural light
        Mgr->>Mgr: ProceduralLightFactory[type](opts)
    else file-based light
        Mgr->>Cfg: getLightModelMapping(light.id)
        Cfg-->>Mgr: { modelPath, leds[] }
        Mgr->>Ld: loadGLBModel(modelPath)
        Ld-->>Mgr: Object3D
        Mgr->>Enh: enhanceLightModelWithConfig(obj, leds)
        Enh-->>Mgr: enhancedData (LEDs)
    end
    Mgr->>Eng: anchor.add(obj) + addLight(id, obj, enhancedData, anchorId)
    Mgr->>Eng: animateCameraTo(cameraView)  %% via focusOnAnchor
    Mgr-->>UI: instanceId
```

> **Warning — leftover debug code.** `addLight` contains a `console.log` material-inspection
> block and a commented-out `debugger` (`BuilderManager.ts:378`). `addUpfit` carries a
> "placeholder guard" that tracks an upfit *without* loading a model when `modelPath` is empty
> or starts with `PLACEHOLDER` (`BuilderManager.ts:444`). Both are noted in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

### 3.3 Anchors: from config to scene graph

Anchors are empty `Object3D`s positioned/rotated/scaled per the vehicle config; lights and
upfits are added as children of an anchor, so they inherit its transform.
`createVehicleAnchors` merges `lightMounts` and `upfitMounts`, and — if a mount names a
`parentObject` — attaches the anchor to that named node in the GLB (e.g. a door, so the light
moves when the door opens). Otherwise the anchor is added to the model root
(`BuilderManager.ts:266`):

```ts
const anchor = new THREE.Object3D();
anchor.name = anchorId;
anchor.position.set(...mountConfig.position);
anchor.rotation.set(...mountConfig.rotation);
anchor.scale.set(...mountConfig.scale);
// ...optionally re-parent to mountConfig.parentObject...
parentObject.add(anchor);
anchors.set(anchorId, anchor);
```
— `src/lib/builder/BuilderManager.ts:274`

If no config is present, a **procedural fallback** derives five anchors
(`ATTACH_ROOF`, `ATTACH_ROOF_FRONT`, `ATTACH_GRILLE`, `ATTACH_MIRROR_LEFT/RIGHT`) from the
model's bounding box (`BuilderManager.ts:298`). The finished map is handed to the engine via
`setAnchors` (`BuilderManager.ts:322`).

### 3.4 Door & trunk animations

GLB animation clips (named `OpenDoors`, `OpenBack`) are bound to an `AnimationMixer` in
`setupAnimations`, which also registers the mixer's `update` as the engine's per-frame
`animationCallback` (`BuilderManager.ts:138`). `toggleDoors()` / `toggleTrunk()` play the clip
forward to open and in reverse (negative `timeScale`, starting at `clip.duration`) to close,
clamping when finished (`BuilderManager.ts:165`, `:180`, `:195`).

### 3.5 Restoring a saved configuration

`applyConfiguration(config, catalog)` rebuilds an entire scene from a `BuilderConfiguration`
snapshot — the same shape returned by `getCurrentConfiguration()` and stored on an order as
`config_json`. It loads the vehicle, applies body color, time of day (HDRI), background, then
clears and re-installs every light, sets the pattern, and syncs door/trunk state
(`BuilderManager.ts:770`).

> **Note:** `applyPreset()` is currently a stub — it clears lights and logs intent but does
> not yet install preset lights (`BuilderManager.ts:669`). Tracked in Chapter 16.

### 3.6 `BuilderManager` public API (selected)

| Method | Signature | Purpose | Source |
|--------|-----------|---------|--------|
| `loadVehicle` | `async (Vehicle): Promise<void>` | Load GLB + config + anchors + animations | `:62` |
| `addLight` | `async (Light, anchorId): Promise<string>` | Install a light, return `instanceId` | `:328` |
| `removeLight` / `clearAllLights` | `(instanceId)` / `()` | Remove light(s) | `:408`, `:424` |
| `addUpfit` / `removeUpfit` / `clearAllUpfits` | `async (Upfit, anchorId)` / … | Manage upfits | `:433`, `:473`, `:487` |
| `setBackground` | `async (Background): Promise<void>` | Load + place an environment model | `:495` |
| `setTimeOfDay` | `async (tod, hdriPath, scale?, offset?)` | Set HDRI as `scene.environment`/`background` | `:527` |
| `setBodyColor` | `(color)` | Recolor paint materials (skips glass/chrome/trim/etc.) | `:562` |
| `toggleDoors` / `toggleTrunk` | `()` | Play open/close animations | `:165`, `:180` |
| `applyConfiguration` | `async (config, catalog)` | Restore a full saved scene | `:770` |
| `getCurrentConfiguration` | `(): BuilderConfiguration` | Snapshot current state | `:679` |
| `focusOnAnchor` | `(anchorId)` | Animate camera to an anchor's `cameraView` | `:725` |
| `takeScreenshot` / `resetCamera` / `getEngine` | … | Delegates to the engine | `:710`, `:717`, `:753` |

> **Warning:** `setBodyColor` only recolors materials whose name suggests paint/body (or
> `metalness > 0.2`) and explicitly **excludes** keywords like `glass`, `chrome`, `tire`,
> `light`, `grille`, `bumper`, `mirror` (`BuilderManager.ts:583`). If a new vehicle's paint
> mesh is named oddly, it may not recolor — check the exclude list and `metalness`.

---

## 4. React integration & lifecycle

### 4.1 `BuilderCanvas` owns construction and teardown

`BuilderCanvas` is the only place the engine and manager are constructed. A guard ref prevents
React 19's double-invoked effects (Strict Mode) from creating two engines, and the cleanup
function disposes the engine on unmount:

```tsx
if (initializedRef.current || !canvasRef.current) return;
initializedRef.current = true;
const engine = new BuilderEngine(canvasRef.current);
const manager = new BuilderManager(engine);
engine.start();
setManager(manager);            // publish to context
return () => {                  // cleanup on unmount
    engineRef.current?.dispose();
    /* reset refs */
};
```
— `src/components/builder/BuilderCanvas.tsx:17`

The component also renders a "Select a vehicle to begin" overlay while `currentVehicle` is
null but vehicles are available (`BuilderCanvas.tsx:55`).

> **Warning:** `engine.dispose()` (`BuilderEngine.ts:487`) stops the loop, removes the resize
> listener, and disposes the renderer/controls — but it does not deep-dispose every geometry/
> texture. Asset caches in `loaders.ts` are module-level and intentionally persist across
> mounts (§5). Keep this in mind when profiling memory across navigations.

### 4.2 `BuilderContext` holds state and bridges to the manager

`BuilderProvider` loads all catalogs once on mount via `Promise.all` over the mock API and
sets defaults (time of day `noon`, first background, pattern `code3`)
(`src/components/builder/BuilderContext.tsx:111`). It exposes async actions —
`selectVehicle`, `selectBackground`, `selectTimeOfDay`, `setBodyColor`, `selectLightPattern`,
`applyPreset` — each of which calls the manager and then mirrors the result into React state
(e.g. `selectVehicle` at `BuilderContext.tsx:155`).

A second effect **auto-selects the first vehicle** once the manager is ready and nothing is
selected yet (`BuilderContext.tsx:173`). Cross-component change signals use monotonic version
counters (`lightsVersion`/`bumpLightsVersion`, `upfitsVersion`/`bumpUpfitsVersion`) so panels
re-read manager state without prop-drilling (`BuilderContext.tsx:104`). Consumers use the
`useBuilder()` hook, which throws if used outside the provider (`BuilderContext.tsx:291`).

```mermaid
flowchart LR
    Mount["BuilderProvider mounts"] --> Load["Promise.all: fetch catalogs<br/>(mockApi)"]
    Load --> Defaults["set defaults:<br/>noon / bg[0] / code3"]
    CanvasMount["BuilderCanvas mounts"] --> Construct["new Engine + Manager<br/>engine.start()"]
    Construct --> SetMgr["setManager(manager)"]
    SetMgr --> Auto{"manager ready<br/>& no vehicle?"}
    Defaults --> Auto
    Auto -->|yes| Sel["selectVehicle(vehicles[0])"]
    Sel --> Render["scene renders"]
```

---

## 5. Asset loading & caching

`loaders.ts` centralizes GLB, HDRI, and texture loading behind module-level singletons and
caches (`src/lib/three/loaders.ts:13`):

- A shared `GLTFLoader` is configured with **both** a `DRACOLoader` (decoder path `/draco/`)
  and the meshopt decoder, so compressed meshes load everywhere (`loaders.ts:14`).
- `loadGLBModel(url, useCache = true)` returns a **deep clone** of the cached original so each
  install is independent; on a miss it loads, enables shadows on all meshes, then caches a
  clone (`loaders.ts:31`).
- `loadHDRI(url)` applies `EquirectangularReflectionMapping` and caches the texture as-is —
  HDRIs are shared, not cloned (`loaders.ts:80`).
- `clearAssetCache()` and `getCacheStats()` manage the caches (`loaders.ts:141`, `:150`).

`configLoader.ts` loads JSON config over `fetch`:

- `loadVehicleConfig(vehicleId)` → `/assets/configs/{vehicleId}.json` (`configLoader.ts:8`).
- `loadLightModelMappings()` → `/assets/configs/light-models.json`, indexed into a
  `Map<lightId, LightModelMapping>` (`configLoader.ts:26`).
- `getLightModelMapping(lightId)` is the per-light lookup used during install
  (`configLoader.ts:59`).

> **Warning — N fetches.** `getLightModelMapping` calls `loadLightModelMappings`, which
> `fetch`es and re-parses `light-models.json` on **every** call (no memoization)
> (`configLoader.ts:59` → `:26`). It is correct but not optimal; if light installs feel slow, memoize
> the mappings. Noted in Chapter 16.

The relevant config types are defined in `src/types/vehicleConfig.ts`:

| Type | Key fields | Source |
|------|-----------|--------|
| `LightMountConfig` | `anchorId`, `position`, `rotation`, `scale`, `parentObject?`, `cameraView?`, `requiresDoors?`, `requiresTrunk?` | `vehicleConfig.ts:12` |
| `VehicleConfig` | `id`, `name`, `dimensions`, `lightMounts{}`, `upfitMounts?{}` | `vehicleConfig.ts:23` |
| `LEDConfig` | `color`, `emissiveIntensity`, `emissiveMeshNames[]`, `positionOffset?` | `vehicleConfig.ts:39` |
| `LightModelMapping` | `lightId`, `modelPath`, `category`, `leds?[]` | `vehicleConfig.ts:46` |

---

## 6. End-to-end data flow (summary)

Putting the pieces together — from app mount to a flashing light:

1. `BuilderCanvas` constructs `BuilderEngine` + `BuilderManager`, starts the loop, publishes
   the manager to context (`BuilderCanvas.tsx:17`).
2. `BuilderProvider` loads catalogs and auto-selects the first vehicle
   (`BuilderContext.tsx:111`, `:173`).
3. `selectVehicle` → `manager.loadVehicle` → config fetch, GLB load, anchors, mixer
   (`BuilderManager.ts:62`).
4. The user installs a light → `manager.addLight` → GLB load + LED enhancement → attach to
   anchor → `engine.addLight` registers LEDs (`BuilderManager.ts:328`).
5. The engine's loop calls `lightAnimationSystem.update(delta)` each frame, driving the
   selected flash pattern across the registered LEDs (`BuilderEngine.ts:217`; details in
   Chapter 07).

---

## 7. Runbooks

### 7.1 Runbook — Add a new vehicle to the configurator

> **Runbook:** Make a new vehicle selectable, correctly anchored, and camera-aware.

1. **Add the model.** Drop the GLB into `public/assets/cars/` (e.g.
   `chevrolet-tahoe-2024.glb`). Use Draco/meshopt compression to match existing assets — the
   shared loader already decodes both (`loaders.ts:14`).
   - If the model has door/trunk animations, name the clips **`OpenDoors`** and **`OpenBack`**
     so `toggleDoors`/`toggleTrunk` find them (`BuilderManager.ts:169`, `:184`).
2. **Author the config.** Create `public/assets/configs/{vehicleId}.json` matching
   `VehicleConfig` (`vehicleConfig.ts:23`). Define each mount under `lightMounts` /
   `upfitMounts` with `position`, `rotation`, `scale`, and a `cameraView`. Example mount
   (from `public/assets/configs/ford-explorer-2025.json:10`):
   ```json
   "ATTACH_ROOF": {
     "anchorId": "ATTACH_ROOF",
     "position": [0.00, 1.60, 0.00],
     "rotation": [-0.01, -1.56, 0.00],
     "scale": [0.62, 0.63, 0.62],
     "cameraView": { "position": [4.0, 2.5, 0.0], "target": [0.0, 1.6, 0.0] }
   }
   ```
   - To attach a mount to a moving part (e.g. a door), set `parentObject` to that node's exact
     name in the GLB; the manager re-parents the anchor to it (`BuilderManager.ts:283`).
   - For interior mounts, set `requiresDoors`/`requiresTrunk` so the build flow opens them
     before zooming (`vehicleConfig.ts:19`).
3. **Register it in the catalog.** Add a `Vehicle` entry (with `id` matching the config/GLB
   filenames and the correct `modelPath`) to `src/lib/api/mockApi.ts` — this is what
   `BuilderContext` lists (`BuilderContext.tsx:114`).
4. **Verify.** Run `npm run dev`, open `/dashboard/builder`, select the vehicle. Confirm:
   model loads, body color applies to paint (adjust the exclude list / mesh names if not —
   `BuilderManager.ts:583`), anchors place lights correctly, and `cameraView` framing looks
   right. Tune the transform arrays and re-check.

### 7.2 Runbook — Wire a new light model so it renders *and* flashes

> **Runbook:** Add a file-based light with working emissive LEDs.

1. **Add the GLB** to `public/assets/lights/`.
2. **Find the emissive mesh names.** Inspect the GLB (e.g. in Blender or a glTF viewer) and
   note the exact mesh names that represent the glowing lenses.
3. **Add a mapping** to `public/assets/configs/light-models.json` matching
   `LightModelMapping` (`vehicleConfig.ts:46`). Example (from `light-models.json:3`):
   ```json
   {
     "lightId": "lightbar-top-led",
     "modelPath": "/assets/lights/NV-LB.glb",
     "category": "lightbar",
     "leds": [
       { "color": "#FFFFFF", "emissiveIntensity": 0.2, "emissiveMeshNames": ["Cube105_1"] }
     ]
   }
   ```
   - List **every** lens mesh in `emissiveMeshNames`. Meshes not listed will not light up.
   - Multiple `LEDConfig` entries are allowed (e.g. separate red and blue groups).
4. **Add a `Light`** entry to the catalog in `src/lib/api/mockApi.ts` whose `id` equals the
   `lightId` above (file-based lights leave `isProcedural` falsy).
5. **Verify.** Install the light in the builder on an appropriate anchor. Confirm it renders,
   then start a flash pattern (Chapter 07) and confirm the LEDs animate. If it renders but
   never flashes, the LED config is missing/empty — `engine.addLight` only registers LEDs when
   `enhancedData.leds` is non-empty (`BuilderEngine.ts:325`).

---

## See also
**Why this exists →** [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) — the business/user motivation for this engine.

- [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) — the user-facing view of this system.
- [Chapter 07 — Light System & Flash Patterns](07-chapter-light-system-and-flash-patterns.md) — emissive materials, zones, and the pattern engine driven by the loop.
- [Chapter 08 — Assets & Configuration](08-chapter-assets-and-configuration.md) — full config JSON schemas and the asset directory layout.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — the debug code, `applyPreset` stub, and config-fetch issues noted here.

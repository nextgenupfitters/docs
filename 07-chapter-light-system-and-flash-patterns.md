# Chapter 07 — Light System & Flash Patterns

> This chapter documents how emergency lighting is *rendered* (the emissive-material model) and
> *animated* (the zone-based flash-pattern sequencer). It is the internals of the
> `LightAnimationSystem` that [Chapter 06](06-chapter-3d-builder-engine.md) treats as a black box.

**Audience:** Engineers maintaining or extending the lighting and flash-pattern system.
**Prerequisites:** [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) (how lights are
loaded, enhanced, and registered); a working knowledge of Three.js materials (`MeshStandardMaterial`,
the `emissive` channel) and `PointLight`. For the *user-facing* view of pattern preview, read
[Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md).
**In this chapter:**
- The emissive-material model — why LED bulbs emit instead of reflect
- Zone grouping: how an anchor resolves to one or more named zones
- The four patterns (Cruise, Code 3, Pursuit, Scene) and their step/timing structure
- Color decoupling via `patternColors.ts` and the `*` wildcard
- The per-frame update loop and the LED lifecycle (install → simulate → restore)
- Procedural light generation and the LED config source
- Runbook: add a new flash pattern with no engine change

---

## 1. The emissive-material model

Real emergency-light bulbs **emit** light rather than reflect it. The renderer mirrors that: a lens
mesh is given a **black base color** and all of its visible glow comes from the material's
**emissive channel**. This is the single most important idea in this chapter — every color and
intensity operation downstream touches the emissive channel, never the base color.

`enhanceLightModelWithConfig(model, ledConfigs)` walks a loaded GLB, finds each configured lens mesh by
name, and replaces its material with a purpose-built emissive material
(`src/lib/three/lightEnhancer.ts:27`):

```ts
const glowMaterial = new THREE.MeshStandardMaterial({
    color: new THREE.Color(0x000000),  // BLACK base (no reflection)
    emissive: color,
    emissiveIntensity: config.emissiveIntensity * 20, // show configured glow on install
    metalness: 0,
    roughness: 0.4,
    toneMapped: false
});
```
— `src/lib/three/lightEnhancer.ts:61`

Three details are deliberate and load-bearing:

- **Black base color.** A reflective base would pick up scene light and wash out the glow. Black means
  the mesh is invisible until the emissive channel drives it (`lightEnhancer.ts:62`).
- **The `× 20` emissive multiplier.** The per-LED `emissiveIntensity` in `light-models.json` is a small
  number (typically `0.2`–`2.5`); it is multiplied by `20` so the configured glow reads strongly the
  moment the light is installed (`lightEnhancer.ts:64`). The product is stored as
  `defaultEmissiveIntensity` and becomes the baseline that animation scales against (`lightEnhancer.ts:91`).
- **`toneMapped: false`.** The engine uses `CustomToneMapping` (Chapter 06 §2.1); disabling tone mapping
  on the LED keeps its color saturated and bright instead of being rolled off by exposure.

> **Note — why scene lighting is dim.** Chapter 06 notes that ambient and hemisphere intensities are
> reduced (`BuilderEngine.ts:138`). That is *for this system*: a bright scene would overpower the
> emissive LEDs and make flash patterns invisible. The two chapters describe two ends of the same
> trade-off.

### 1.1 PointLights exist but stay dark

Each LED also gets a companion `THREE.PointLight`, created **at zero intensity**
(`lightEnhancer.ts:79`):

```ts
const pointLight = new THREE.PointLight(color, 0, 10.0, 2);
```

The point light is meant to spill illumination onto nearby surfaces, but in practice it over-brightened
the scene, so `defaultLightIntensity` is fixed at `0` (`lightEnhancer.ts:92`). The animation system still
scales it every frame (intensity × multiplier), but `0 × anything = 0`, so it never lights anything.
The visible flash is **emissive-only**.

> **Note:** The point lights are intentionally left wired up (not deleted) so a future engineer can
> re-enable surface spill by giving `defaultLightIntensity` a non-zero value, without re-plumbing the
> animation loop. This is catalogued in [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

### 1.2 The three LED operations

All animation is expressed through three functions in `lightEnhancer.ts`, each operating on an `LEDData`
record (`lightEnhancer.ts:13`):

| Function | What it touches | Source |
|----------|-----------------|--------|
| `updateLEDColor(led, color)` | Sets `material.emissive` only — base color stays black | `lightEnhancer.ts:145` |
| `updateLEDIntensity(led, mult)` | Sets `emissiveIntensity = defaultEmissiveIntensity × mult` and `pointLight.intensity = defaultLightIntensity × mult` (the latter is always 0) | `lightEnhancer.ts:123` |
| `resetLED(led)` | Zeros **both** the emissive color (to `#000000`) **and** `emissiveIntensity` | `lightEnhancer.ts:168` |

> **Warning — color bleed.** `resetLED` deliberately zeros the emissive *color*, not just the intensity.
> If only intensity were zeroed, a residual color would remain on the material and could tint the next
> step. The sequencer calls `resetLED` on every LED before each step for exactly this reason
> (`lightEnhancer.ts:168`, used by `blankAllLights` at `LightAnimationSystem.ts:241`).

---

## 2. Zone grouping

Patterns do not address individual lights or meshes — they address **zones**. A zone is a logical
group such as `lightbar_left` or `corner_right`. The full vocabulary (21 zones) is the `ALL_ZONES`
array (`src/lib/three/LightAnimationSystem.ts:28`), which exists so a "light everything" pattern (Scene)
can reference it without listing every zone inline.

### 2.1 Anchor → zone resolution

When a light is installed, `BuilderEngine.addLight` registers it with the animation system **only if it
carries non-empty LED data** (`src/lib/three/BuilderEngine.ts:325`):

```ts
if (enhancedData && enhancedData.leds && enhancedData.leds.length > 0) {
    this.lightAnimationSystem.registerEnhancedLight(id, anchorId ?? '', enhancedData);
}
```
— `src/lib/three/BuilderEngine.ts:325`

`registerEnhancedLight(instanceId, anchorId, enhancedData)` resolves the anchor to a list of zones and
appends every LED of that light into each zone's bucket (`LightAnimationSystem.ts:83`). Resolution is a
static lookup with a string-based fallback:

```mermaid
flowchart TB
    Install["addLight(instanceId, obj, enhancedData, anchorId)"] --> Guard{"enhancedData.leds<br/>non-empty?"}
    Guard -->|no| NoAnim["render only,<br/>never flashes"]
    Guard -->|yes| Reg["registerEnhancedLight"]
    Reg --> Resolve["resolveZones(anchorId)"]
    Resolve --> Known{"anchorId in<br/>ANCHOR_TO_ZONES?"}
    Known -->|yes| Zones["zone list<br/>(e.g. ATTACH_ROOF →<br/>lightbar_left + lightbar_right)"]
    Known -->|no| Fallback["legacyZoneBase + left/right suffix<br/>from anchorId substring"]
    Zones --> Bucket["lightsByZone[zone].push(...leds)<br/>lightZoneMap[instanceId] = zones"]
    Fallback --> Bucket
```

`resolveZones` first consults the explicit `ANCHOR_TO_ZONES` table (`LightAnimationSystem.ts:45`). If the
anchor is unknown, it falls back to `legacyZoneBase` — deriving a base name from substrings of the anchor
id (`roof`→`lightbar`, `visor`, `grille`, …) and appending `_left`/`_right` if the id contains those words
(`LightAnimationSystem.ts:126`, `:138`). An anchor that matches nothing resolves to an empty list and the
light simply never participates in patterns.

> **Note — dual-side anchors.** A single roof anchor spans both sides of the vehicle, so `ATTACH_ROOF`
> maps to **both** `lightbar_left` and `lightbar_right`, and `ATTACH_ROOF_FRONT` to both visor zones
> (`LightAnimationSystem.ts:46`). A lightbar installed on the roof therefore flashes blue on its left and
> red on its right within a single physical model — per-step color overrides apply per zone, not per
> light.

The system keeps three maps in sync (`LightAnimationSystem.ts:75`):

| Map | Key → value | Purpose |
|-----|-------------|---------|
| `enhancedLights` | `instanceId → EnhancedLightData` | The source of truth for blanking every LED |
| `lightsByZone` | `zone → LEDData[]` | Drives `applyStep` — which LEDs a zone activates |
| `lightZoneMap` | `instanceId → zones[]` | Lets `unregisterEnhancedLight` clean up by zone without re-deriving from mesh names (`LightAnimationSystem.ts:101`) |

### 2.2 Zone ↔ anchor map

The complete `ANCHOR_TO_ZONES` table (`src/lib/three/LightAnimationSystem.ts:45`). Multiple anchors can
feed the same zone (e.g. front and rear corner anchors both feed `corner_left`).

| Zone | Anchor(s) |
|------|-----------|
| `lightbar_left`, `lightbar_right` | `ATTACH_ROOF` (both) |
| `visor_left`, `visor_right` | `ATTACH_ROOF_FRONT` (both); `ATTACH_DASH_LEFT` → left; `ATTACH_DASH_RIGHT` → right |
| `grille_left` | `ATTACH_GRILLE_LEFT`, `ATTACH_GRILLE_LEFT_BOTTOM` |
| `grille_right` | `ATTACH_GRILLE_RIGHT`, `ATTACH_GRILLE_RIGHT_BOTTOM` |
| `rear_tag_left` | `ATTACH_GRILLE_LEFT_REAR` |
| `rear_tag_right` | `ATTACH_GRILLE_RIGHT_REAR` |
| `cargo_left` | `ATTACH_GRILLE_LEFT_CARGO` |
| `cargo_right` | `ATTACH_GRILLE_RIGHT_CARGO` |
| `mirror_left` | `ATTACH_MIRROR_LEFT` |
| `mirror_right` | `ATTACH_MIRROR_RIGHT` |
| `pillar_left` | `ATTACH_PILLAR_LEFT` |
| `pillar_right` | `ATTACH_PILLAR_RIGHT` |
| `runningboard_left` | `ATTACH_LEFT_RUNNINGBOARD` |
| `runningboard_right` | `ATTACH_RIGHT_RUNNINGBOARD` |
| `directional` | `ATTACH_REAR_DIRECTIONAL` |
| `spotlight` | `ATTACH_SPOT_LIGHT` |
| `corner_left` | `ATTACH_CORNER_FRONT_LEFT`, `ATTACH_CORNER_REAR_LEFT`, plus `ATTACH_FRONT_BUMPER` / `ATTACH_REAR_BUMPER` (both corners) |
| `corner_right` | `ATTACH_CORNER_FRONT_RIGHT`, `ATTACH_CORNER_REAR_RIGHT`, plus `ATTACH_FRONT_BUMPER` / `ATTACH_REAR_BUMPER` (both corners) |

---

## 3. Patterns: structure and timing

A pattern is a plain data object — no scripting, no per-light code. This is exactly the
"`MODE → STEPS → LIGHTS → COLORS → DURATION`" shape the original flash-pattern specification
calls for. The types (`LightAnimationSystem.ts:9`):

```ts
interface ZoneTarget  { zone: string; intensity: number }
interface PatternStep { zones: ZoneTarget[]; duration: number /* ms */ }
interface LightPattern { id: string; name: string; steps: PatternStep[]; loop: boolean }
```

Note what a `ZoneTarget` does **not** contain: a color. A step says only *which zones are on and how
bright*; the color is resolved separately (§4). This is the decoupling that lets a new color scheme be
added without editing any step.

The four built-in patterns are returned by `getBuiltInPatterns()` (`LightAnimationSystem.ts:262`).

### 3.1 Per-pattern summary

| Pattern (`id`) | Behaviour | Key colors | Loop / timing |
|----------------|-----------|-----------|---------------|
| **Cruise** (`cruise`) | Low-visibility patrol presence: dim lightbar, rear-tag, mirrors + dim running boards + steady corners. Visor/grille/pillar/cargo/spotlight/directional **off**. Intensities `0.2`–`0.3`. | Left BLUE / right RED; corners AMBER | Loop; single 30 000 ms step (`:268`) |
| **Code 3** (`code3`) | Clean synchronized alternation: all-left on → off → all-right on → off. Running boards track their side. Corners flash amber on every on-step. | Left BLUE / right RED; corners AMBER | Loop; 4 steps: 150 / 40 / 150 / 40 ms (`:297`) |
| **Pursuit** (`pursuit`) | Aggressive 10-step sequence: front clusters alternate → lightbar+rear+pillars+corners → blackout → rear clusters → directional sweep ×2 → full-emergency all-zone flash → blackout. | Left BLUE / right RED; corners + directional AMBER | Loop; 10 steps: 80 / 80 / 70 / 30 / 60 / 60 / 120 / 120 / 50 / 20 ms (`:345`) |
| **Scene** (`scene`) | Steady white area illumination across **all** zones (via `ALL_ZONES`), punctuated by two quick double-blinks. | All zones WHITE (`*` wildcard); corners AMBER | Loop; 5 steps: 1600 / 100 / 100 / 100 / 100 ms (`:445`) |

> **Note — "all off" steps are real steps.** Code 3's `40 ms` gaps and Pursuit's `30`/`20 ms`
> blackouts are steps with `zones: []` (`LightAnimationSystem.ts:319`, `:387`). They still consume time
> on the timeline; `blankAllLights` (run at the start of every step) is what actually darkens the LEDs.

> **Warning — Pursuit steps 7 & 8 are identical.** Both the "left sweep" and "right sweep" steps activate
> `{ zone: 'directional', intensity: 1.0 }` with no segment differentiation
> (`LightAnimationSystem.ts:409`, `:411`). The directional bar reads as a single 240 ms amber burst, not
> the segmented left/right traffic-advisor sweep described in the original flash-pattern
> specification ("Directional Traffic Advisor"). That traffic-advisor
> sub-pattern is not implemented. See [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

> **Warning — Scene zones depend on installed lights.** Scene activates every zone in `ALL_ZONES`, but a
> zone only emits if a light with LED data is registered to it. Zones with no installed light are no-ops
> (`applyStep` returns early when `lightsByZone.get(zone)` is undefined — `LightAnimationSystem.ts:226`).

---

## 4. Color decoupling

Color lives entirely in `src/lib/three/patternColors.ts`, separate from the timing in
`LightAnimationSystem.ts`. `PATTERN_ZONE_COLORS` maps `patternId → zone → hex`
(`patternColors.ts:16`). The convention is the US standard: **left = blue, right = red, amber = traffic
advisor / corners, white = scene / utility**.

The lookup is `getZoneColor(zone)` (`LightAnimationSystem.ts:154`):

```ts
const map = PATTERN_ZONE_COLORS[this.currentPattern.id];
if (!map) return null;
const hex = map[zone] ?? map['*'];   // explicit entry wins, then '*' wildcard
return hex ? new THREE.Color(hex) : null;
```
— `src/lib/three/LightAnimationSystem.ts:154`

Resolution order:

1. **Explicit zone entry** — e.g. `code3.lightbar_left = '#0000FF'`.
2. **`*` wildcard** — applied to any zone not explicitly listed.
3. **No mapping → `null`** — the LED falls back to its own `defaultColor` (the configured color from
   `light-models.json`), so a zone is never accidentally invisible (`applyStep`, `LightAnimationSystem.ts:232`).

The `*` wildcard is what makes Scene compact: `scene` declares `'*': '#FFFFFF'` to turn every zone white,
then overrides only `corner_left` / `corner_right` back to amber, because corner units are physical amber
bulbs that cannot emit white (`patternColors.ts:74`).

```ts
scene: {
    '*':          '#FFFFFF',  // every zone → white
    corner_left:  '#FFBF00',  // explicit override beats the wildcard
    corner_right: '#FFBF00',
}
```
— `src/lib/three/patternColors.ts:74`

---

## 5. The per-frame update loop

The engine's render loop calls `lightAnimationSystem.update(delta)` every frame
(`src/lib/three/BuilderEngine.ts:217`; see Chapter 06 §2.2). The system is a millisecond-accumulating
step machine.

`update(deltaTime)` is a no-op unless a pattern is active. It accumulates `deltaTime * 1000` into
`stepTimer`; when the timer exceeds the current step's `duration`, it advances to the next step (looping or
stopping at the end) and re-applies (`LightAnimationSystem.ts:197`):

```ts
this.stepTimer += deltaTime * 1000;
if (this.stepTimer >= currentStepData.duration) {
    this.currentStep++;
    if (this.currentStep >= this.currentPattern.steps.length) {
        if (this.currentPattern.loop) this.currentStep = 0;
        else { this.stop(); return; }
    }
    this.stepTimer = 0;
    this.applyStep(this.currentPattern.steps[this.currentStep]);
}
```
— `src/lib/three/LightAnimationSystem.ts:197`

`applyStep` is where rendering happens. It **blanks every LED first**, then lights only the step's zones,
resolving each zone's color and intensity (`LightAnimationSystem.ts:221`):

```ts
private applyStep(step: PatternStep): void {
    this.blankAllLights();                       // resetLED on every LED — prevents color bleed
    step.zones.forEach((target) => {
        const leds = this.lightsByZone.get(target.zone);
        if (!leds) return;
        const patternColor = this.getZoneColor(target.zone);
        leds.forEach((led) => {
            updateLEDColor(led, patternColor ?? led.defaultColor);
            updateLEDIntensity(led, target.intensity);
        });
    });
}
```
— `src/lib/three/LightAnimationSystem.ts:221`

```mermaid
sequenceDiagram
    participant Eng as BuilderEngine (RAF loop)
    participant LAS as LightAnimationSystem
    participant Enh as lightEnhancer
    participant Mat as LED material / PointLight

    Eng->>LAS: update(delta)
    alt timer < step.duration
        LAS-->>Eng: (accumulate, no change)
    else timer >= step.duration
        LAS->>LAS: advance currentStep (loop or stop)
        LAS->>LAS: applyStep(step)
        LAS->>Enh: blankAllLights → resetLED(every LED)
        Enh->>Mat: emissive=#000000, emissiveIntensity=0
        loop each zone in step
            LAS->>LAS: getZoneColor(zone) (PATTERN_ZONE_COLORS or '*' or null)
            LAS->>Enh: updateLEDColor(led, color ?? defaultColor)
            Enh->>Mat: material.emissive = color
            LAS->>Enh: updateLEDIntensity(led, target.intensity)
            Enh->>Mat: emissiveIntensity = default × intensity
        end
    end
    Eng->>Eng: renderer.render(scene, camera)
```

### 5.1 Start, stop, and the LED lifecycle

The UI drives simulation through `LightSelector`, which reaches the system via
`manager.getEngine().getLightAnimationSystem()` (`src/components/builder/LightSelector.tsx:68`). Starting
sets the pattern then starts; stopping stops (`LightSelector.tsx:175`):

```ts
if (currentLightPattern) lightAnimationSystem.setPattern(currentLightPattern.id);
lightAnimationSystem.start();
```
— `src/components/builder/LightSelector.tsx:179`

- `setPattern(id)` looks the pattern up in the built-ins and resets the step counter
  (`LightAnimationSystem.ts:162`).
- `start()` sets `isActive` and **applies step 0 immediately** so lights respond without waiting a full
  frame (`LightAnimationSystem.ts:172`).
- `stop()` clears `isActive` and calls `restoreAllLights()`, returning every LED to its configured color
  and `intensity 1.0` — back to its **installed** appearance, not blank (`LightAnimationSystem.ts:183`,
  `:249`).

```mermaid
stateDiagram-v2
    [*] --> Installed: addLight + enhanceLightModelWithConfig
    note right of Installed
        emissive = configured color
        emissiveIntensity = config × 20
        PointLight intensity = 0
    end note
    Installed --> Simulating: start() / setPattern()
    note right of Simulating
        each step: blankAllLights (resetLED)
        then per-zone updateLEDColor + updateLEDIntensity
    end note
    Simulating --> Simulating: update(delta) advances steps (loop)
    Simulating --> Restored: stop() / non-looping pattern ends
    note right of Restored
        restoreAllLights:
        defaultColor + intensity 1.0
        (installed glow, not blank)
    end note
    Restored --> Simulating: start() again
    Restored --> [*]: removeLight / clearAllLights
```

> **Note — saved configurations.** When a saved order is reopened, `BuilderManager.applyConfiguration`
> calls `getLightAnimationSystem().setPattern(config.lightPattern)` to restore the chosen pattern; the
> default is `code3` (`src/lib/builder/BuilderManager.ts:687`, `:830`). Selecting a pattern in the UI
> updates React state via `selectLightPattern` but does **not** start it — start is an explicit user
> action (`src/components/builder/BuilderContext.tsx:228`).

---

## 6. Procedural light generation

Not every light is a GLB. `src/lib/three/proceduralLights.ts` builds simple lights from primitives,
exposed through the `ProceduralLightFactory` map (`proceduralLights.ts:300`):

| Factory key | Builds | Source |
|-------------|--------|--------|
| `lightbar_top` | A housing + N alternating red/blue LED cylinders, each with a `PointLight` | `proceduralLights.ts:26` |
| `lightbar_visor` | A 4-LED visor bar | `proceduralLights.ts:95` |
| `grille_light` | A single grille pod | `proceduralLights.ts:157` |
| `corner_light` | An amber sphere | `proceduralLights.ts:211` |
| `mirror_light` | A 2-LED (red + blue) mirror unit, sided left/right | `proceduralLights.ts:247` |

Materials are cached by key to avoid rebuilding identical materials (`proceduralLights.ts:16`).
`BuilderManager.addLight` calls `ProceduralLightFactory[type](options)` for procedural lights
(Chapter 06 §3.2).

> **Warning — procedural lights do not flash.** Procedural lights are **not** passed through
> `enhanceLightModelWithConfig`, so they carry no `EnhancedLightData` and are never registered with the
> animation system (the `enhancedData.leds` guard at `BuilderEngine.ts:325` skips them). Their LEDs render
> at the static `emissiveIntensity` baked into the factory (e.g. `0.2` for the top lightbar,
> `proceduralLights.ts:71`) and their `PointLight`s sit at intensity `2.0`
> (`proceduralLights.ts:82`) — unlike file-based LEDs, these point lights are *on*. Only **file-based**
> lights with a `light-models.json` mapping participate in flash patterns. This divergence is noted in
> [Chapter 16](16-chapter-roadmap-known-gaps-and-glossary.md).

---

## 7. LED configuration source

The per-light LED definitions live in `public/assets/configs/light-models.json` and are matched by
`lightId`. Each `LEDConfig` carries the configured `color`, the base `emissiveIntensity`, the list of
`emissiveMeshNames` to convert, and an optional `positionOffset`
(see Chapter 06 §5 for the type table and the "wire a new light model" runbook). Example
(`public/assets/configs/light-models.json:66`):

```json
{
  "lightId": "corner-dot-light",
  "modelPath": "/assets/lights/H8.glb",
  "category": "corner",
  "leds": [
    { "color": "#FFBF00", "emissiveIntensity": 2.0, "emissiveMeshNames": ["Glass"] }
  ]
}
```

A single light may declare **multiple** `LEDConfig` entries — e.g. `nr-180` defines a red group and a blue
group over different (and overlapping) meshes (`light-models.json:101`). The configured `color` is the
LED's `defaultColor`: what shows on install and what it restores to on stop. During simulation, the
pattern's color (§4) overrides it.

> **Note — name matching is a substring test.** `enhanceLightModelWithConfig` matches a mesh when
> `child.name.includes(meshName)`, not by exact equality (`lightEnhancer.ts:43`). A `meshName` of `"Lens"`
> matches `Lens`, `Lens_01`, `Lens_Outer`, etc. This is convenient but can over-match; keep mesh names
> specific. Full schema and authoring guidance are in
> [Chapter 08 — Assets & Configuration](08-chapter-assets-and-configuration.md).

---

## 8. Runbook — Add a new flash pattern

> **Runbook:** Add a pattern (e.g. a "Slow Cruise" or a department-specific scheme) with **no change to
> the engine or the update loop**. The data-driven design means you only touch two files.

1. **Define the steps.** In `getBuiltInPatterns()` (`src/lib/three/LightAnimationSystem.ts:262`), add a
   new `LightPattern` to the returned array. Give it a unique `id`, a display `name`, `loop: true|false`,
   and an ordered `steps` array. Each step lists the zones to activate and a `duration` in milliseconds;
   use a step with `zones: []` for an "all off" gap. Reference only zone names from `ALL_ZONES`
   (`LightAnimationSystem.ts:28`) — or `ALL_ZONES.map((zone) => ({ zone, intensity: 1.0 }))` to light
   everything, as Scene does (`:450`).
   ```ts
   {
     id: 'slow-cruise',
     name: 'Slow Cruise',
     loop: true,
     steps: [
       { duration: 600, zones: [
         { zone: 'lightbar_left',  intensity: 0.5 },
         { zone: 'lightbar_right', intensity: 0.5 },
       ] },
       { duration: 600, zones: [] },
     ],
   }
   ```
2. **Add the color mapping.** In `PATTERN_ZONE_COLORS` (`src/lib/three/patternColors.ts:16`), add an entry
   keyed by your pattern `id`. List explicit zone→hex pairs, or use `'*'` for a default with explicit
   overrides. If you omit a zone (and no `'*'`), its LEDs keep their configured `defaultColor`.
   ```ts
   'slow-cruise': {
     lightbar_left:  '#0000FF',
     lightbar_right: '#FF0000',
   }
   ```
3. **Register the pattern in the catalog so the UI can select it.** Add a `LightPattern` metadata entry
   (id, name, description) to the catalog the builder lists — the mock API drives
   `availableLightPatterns` in `BuilderContext` (`src/components/builder/BuilderContext.tsx`; see
   [Chapter 08](08-chapter-assets-and-configuration.md) and [Chapter 06](06-chapter-3d-builder-engine.md)
   for the catalog source). The `id` here **must** equal the `id` in step 1.
4. **No engine change.** Do **not** edit `update`, `applyStep`, `blankAllLights`, or `lightEnhancer.ts`.
   The sequencer reads patterns and colors generically; `setPattern(id)` will find your new pattern via
   `getPatternById` (`LightAnimationSystem.ts:258`).
5. **Verify.** Run `npm run dev`, open `/dashboard/builder`, install at least one file-based light per
   zone your pattern uses (procedural lights will not flash — §6), select the pattern, and press Start.
   Confirm timing, color, and that stopping returns lights to their installed glow.

---

## See also
**Why this exists →** [Chapter 03 — The Configurator Experience](03-chapter-the-configurator-experience.md) — the user-facing motivation for flash-pattern preview.

- [Chapter 06 — The 3D Builder Engine](06-chapter-3d-builder-engine.md) — how lights are loaded, enhanced, registered, and driven by the engine's per-frame loop.
- [Chapter 08 — Assets & Configuration](08-chapter-assets-and-configuration.md) — the full `light-models.json` schema and how to author LED configs.
- [Chapter 16 — Roadmap, Known Gaps & Glossary](16-chapter-roadmap-known-gaps-and-glossary.md) — disabled point lights, procedural lights that never flash, the unimplemented directional sweep, and leftover console logging.

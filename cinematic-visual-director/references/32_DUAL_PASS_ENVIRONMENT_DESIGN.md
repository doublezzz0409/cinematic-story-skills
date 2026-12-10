# 32 — Dual-pass environment design

## Purpose

Create an environment-quality contract independently of the portrait pass. This pass inherits the accepted environment-first static workflow and protects the location, spatial structure, materials, depth, and tonal range.

This is a **design pass**, not a requirement to generate a separate environment plate.

## 1. Load the environment specialist references

Always consult:

- `21_ENVIRONMENT_FIRST_STATIC_DECISION_ENGINE.md`
- `22_ENVIRONMENT_SPATIAL_GEOMETRY.md`
- `23_ENVIRONMENT_FOCUS_AND_DEPTH.md`
- `24_ENVIRONMENT_LIGHTING_AND_DYNAMIC_RANGE.md`
- `25_ENVIRONMENT_DETAIL_FIDELITY_AND_MATERIALS.md`
- `26_ENVIRONMENT_ATMOSPHERE_AND_OPTICAL_INTEGRATION.md`

Use `27_ENVIRONMENT_QA_AND_REPAIR.md` for the environment-side inspection criteria.

## 2. Identify the environment's non-negotiable information

Extract:

- exact or intended location and world identity;
- time, weather, season, and atmosphere;
- primary environmental anchor;
- required architecture, landscape, water, street, interior, or props;
- foreground, middle-ground, and background structure;
- spatial scale and perspective relationships;
- important materials and their optical response;
- environmental sources and meaningful highlights/shadows;
- any explicit prohibition, such as no people or no extra signage.

Separate verified facts from visual interpretation. If an exact real place or canon layout is required, verify it when research is available. Do not present an inspired environment as documentary accuracy.

## 3. Environment design requirements

### Spatial skeleton before detail
Establish ground plane, horizon, major volumes, adjacency, openings, terrain, and scale before adding microtexture. Choose one main environmental anchor and only the supporting anchors needed for recognition.

### Depth and legibility
Define which near, middle, and far elements must remain readable. Choose deep, moderate, or selective depth based on the information, not on a default preference. Keep critical architecture, coastline, window views, or skyline from collapsing into generic blur.

### Lighting and tonal budget
Map real or story-motivated sources. Define direction, quality, falloff, relative strength, reflections, and the intended tonal distribution. Preserve meaningful highlight gradation and shadow structure without flattening the scene.

### Materials and detail scale
Specify structural form first, then material response, then only the microtexture that can resolve. Separate wood, glass, water, stone, metal, fabric, vegetation, and other materials. Suppress synthetic noise, false detail, repeated texture, and destructive sharpening.

### Atmosphere
Use air, mist, haze, rain, spray, or smoke only when motivated. State where it exists and what it does to visibility. Keep primary anchors visible.

## 4. What this pass must decide

Create an Environment Design Brief containing:

1. Location/world identity and confidence.
2. Primary environmental anchor.
3. Spatial skeleton and depth layers.
4. Critical details that must remain readable.
5. Material classes and optical behavior.
6. Source map and tonal priorities.
7. Atmosphere and visibility plan.
8. Environmental failure modes to avoid.

## 5. What this pass must not lock prematurely

Do not finalize the shared camera position, final focal length, final aperture, final focus plane, final crop, or final subject placement before the portrait pass is reconciled. The environment pass may state the required field of view, depth coverage, and minimum spatial legibility, but the integration pass chooses one feasible camera system.

Do not design an empty location if the approved scene requires a person. The environment brief is independent in its quality reasoning, not disconnected from the actual story.

## 6. Completion test

The pass is complete when another visual director can build a credible, inspectable environment from the brief without needing to invent its spatial structure, key anchors, lighting logic, or material behavior.

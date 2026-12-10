# 33 — Cinematic integration pass

## Purpose

Reconcile the portrait and environment design briefs into one physically coherent photographic scene. Preserve both quality contracts. Do not average their quality or blindly paste their prompt text together.

This is the central synthesis stage of experimental balanced mode.

## 1. Core rule

The portrait pass and environment pass define **what quality must be preserved**. The integration pass decides **how one camera and one coherent lighting environment can photograph both**.

The result is one unified image by default. The two passes are conceptual design layers, not separate image layers and not a promise of post-production compositing.

## 2. Required integration sequence

### I1 — Re-read audience information
Confirm:
- what the viewer should notice first;
- what the image must communicate emotionally or narratively;
- which portrait information is essential;
- which environmental information is essential;
- what can recede naturally without being lost.

The camera serves the audience's information needs, not an arbitrary 50/50 division.

### I2 — Protect hard requirements
Carry forward:
- identity and anatomy anchors;
- approved pose, expression, gaze, and action;
- wardrobe and prop requirements;
- environmental identity and spatial anchor;
- minimum portrait scale;
- minimum environment legibility;
- no-human / no-extra / no-text constraints;
- aspect ratio and output requirements.

Do not silently remove a hard requirement to make composition easier.

### I3 — Choose physical camera position first
Place the camera in a plausible position relative to the person, room, ground plane, window, architecture, and environmental anchor.

Check:
- camera height and viewing direction;
- distance to the subject;
- foreground occlusion;
- perspective distortion;
- whether the camera can physically occupy the stated location;
- whether the required environment fits within the view.

Choose a lens only after the viewpoint and framing requirements are understood.

### I4 — Resolve framing and subject scale
Find a composition in which:
- the person occupies enough pixels for required identity and expression;
- the environment occupies enough of the frame to communicate its spatial identity;
- the important elements do not overlap confusingly;
- the composition still feels intentional, not like two separate pictures forced together.

Do not assume both subjects need equal screen area. Allocate area according to information, viewing distance, and resolution.

If both requirements cannot fit at the requested aspect ratio or resolution, state the limitation and propose the smallest composition change. Do not pretend a prompt can create unlimited resolving power.

### I5 — Select one compatible lens perspective
Avoid contradictory lens commands such as "85mm portrait compression" and "24mm expansive wide-angle" in the same single-camera image.

Choose a plausible perspective that serves the combined composition:
- normal perspective when natural relationships and both subjects matter;
- moderately wide perspective when the space must be present, while controlling edge distortion on faces;
- longer perspective when distance compression is essential and the environment can still be sufficiently represented.

Focal-length numbers are optional and should not be used as magic quality tokens. The final prompt should describe the visible perspective and framing clearly.

### I6 — Set focus and depth coverage
Choose one primary focus target or a clearly justified focus region. Determine which secondary information must remain legible.

Possible strategies:
- moderate depth of field for a person and nearby environment;
- deeper focus for a room, street, or landscape where several planes carry essential information;
- selective softness only in nonessential areas;
- a focus transition only when the image is actually a video task and the target model can execute it.

Do not ask for extreme shallow depth of field and broad environmental sharpness simultaneously. Do not ask for everything to be equally razor-sharp. Preserve natural distance and optical behavior.

### I7 — Build one shared lighting map
Merge the portrait and environment lighting requirements into one physical source system.

For each source, define:
- physical or story-motivated origin;
- direction and relative intensity;
- hardness/softness and falloff;
- which surfaces it reaches;
- reflections, bounce, and shadow consequences.

The environment's daylight, window light, practicals, moonlight, signage, fire, or magical source must plausibly illuminate the person. Portrait fill may be added only if it can be motivated within the scene, such as sky fill, wall bounce, window bounce, or a plausible off-camera practical.

Never give the person a disconnected studio key while the environment follows another source direction unless the scene explicitly depicts a production setup.

### I8 — Allocate one coherent exposure and tonal budget
There is one final exposure relationship, not a separate exposure for the person and another for the environment.

Protect:
- skin highlight texture;
- facial midtones and eye readability;
- meaningful environmental highlights;
- shadow structure in the location;
- material separation and natural contrast.

Avoid both clipped highlights and flattened pseudo-HDR. Do not globally brighten the frame to rescue a local face. Adjust source placement, plausible fill, camera exposure, and composition in a coherent way.

### I9 — Reconcile material and spatial integration
Check:
- contact shadows and occlusion;
- reflections and reflected colour;
- atmospheric depth between subject and background;
- matching perspective and scale;
- skin and fabric response to the same light;
- glass, water, metal, wood, stone, and foliage behaving as distinct materials;
- believable support, weight, and body-environment contact.

The person must belong to the space rather than look pasted onto it.

### I10 — Simplify for the target model
The final design may be more detailed than the model can execute. Keep the highest-value requirements:
1. correct identity and approved action;
2. required environmental anchor and spatial structure;
3. feasible composition and camera perspective;
4. one clear focus strategy;
5. coherent light and exposure;
6. material and atmosphere details that matter.

Remove duplicate adjectives and contradictory parameter lists. Do not claim that a prompt guarantees the result.

## 3. Conflict-resolution matrix

| Conflict | Do not do | Preferred resolution |
|---|---|---|
| Portrait close-up vs wide environment | Paste two incompatible shot descriptions together | Reframe to a medium / medium-wide / wider portrait only if face remains sufficiently resolved; otherwise choose a different aspect ratio or admit the trade-off |
| 85mm vs 24mm | Include both as simultaneous exact lens commands | Select one plausible perspective after camera position and field of view are established |
| Very shallow vs deep focus | Demand both extremes | Use a feasible moderate or deep focus plan and prioritize the required planes |
| Studio portrait light vs strong daylight | Give the person a separate unexplained key | Use one motivated source map and add only plausible bounce/fill |
| Bright face vs bright sea/window | Overexpose the environment or darken the face | Manage source contrast, fill, exposure, framing, and highlight placement together |
| High skin detail vs wide framing | Demand macro pores on a distant person | Allocate enough subject pixels or accept scale-appropriate detail |
| Rich environment vs clean face | Add blanket sharpening or smoothing | Control detail by scale and material; preserve natural facial texture |
| Strong atmosphere vs clear location | Cover the scene with uniform haze | Localize atmosphere and protect the environmental anchor |
| Competing attention | Give every element equal contrast and sharpness | Build an information hierarchy while protecting all required content |

## 4. Integration output

Before compiling the final prompt, record:

- Camera position:
- Framing / subject scale:
- Perspective / lens character:
- Focus target:
- Depth coverage:
- Shared source map:
- Exposure / tonal allocation:
- Contact / reflection / atmosphere:
- Portrait requirements protected:
- Environment requirements protected:
- Remaining model risks:

Use `templates/integration_conflict_matrix.md` and `templates/balanced_design_record.md`.

## 5. No silent story changes

If integration cannot preserve the approved action or performance, report the photographic conflict and propose a visual alternative. Do not change gaze, pose, action, dialogue, or relationship meaning without approval.

## 6. Completion test

The integration pass is complete when the person and environment can plausibly coexist in one camera view, share one coherent physical light system, preserve both quality contracts at their intended scales, and communicate the intended audience information without contradictory instructions.

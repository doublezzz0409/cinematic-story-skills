# 37 — Dynamic shot decision engine

## Status and purpose

CVS 1.3.1 adds a reusable **dynamic decision workflow** for video-shot design.

- The decision workflow is documented and ready for practical testing.
- Actual video-generation quality has **not** been validated by the user's upcoming production review.
- Do not report a prompt-design pass as a footage pass.
- This engine does not create a "balanced dynamic mode". The static balanced workflow remains separate and static-only.

The goal is not to make another AI write more cinematography terminology. The goal is to make it choose the right photographic action in the right order, use only the specialist knowledge that is triggered, and stop before the shot becomes overloaded.

## Governing rule

> **First determine what the audience must receive. Then map the approved subject movement. Only then decide how the camera, focus, lighting, physical response, and image rendering should react.**

Camera movement is not decoration. Focus pulls are not decoration. Light changes are not decoration. Each must be caused by audience information, story-approved movement, or a physically motivated change in the scene.

The camera always serves audience information. It must not mechanically prioritize a person or an environment.

## Fast route: the six decisions

Run these six decisions for every video shot. Perform the analysis internally; deliver a concise decision summary and an executable prompt, not hidden chain-of-thought or a transcript of every alternative.

### D1 — Audience information and shot job

Answer only:

1. What must the audience notice, understand, or feel in this shot?
2. What is the single primary job of the shot?

Choose one dominant job:
- establish space;
- observe a performance;
- follow movement;
- reveal information;
- emphasize a reaction;
- show an action or interaction;
- transfer attention;
- connect or conclude a beat.

Also identify:
- **primary attention target**;
- **secondary information that must remain readable**.

Do not choose a camera move before this is clear. If the shot has no reason to move, a locked or restrained camera is a valid professional choice.

**Decision output:** one sentence describing the audience information and one primary shot job.

### D2 — Lock the approved movement

Extract movement from the story-director handoff. Do not invent, embellish, or silently change the action.

Record only what is needed:
- starting state and position;
- approved action or path;
- direction and approximate movement character;
- body orientation and gaze when relevant;
- critical event or contact;
- ending state and position.

Distinguish:
- **subject movement**: what the character, vehicle, animal, or object does;
- **environment movement**: what genuinely moves in the world;
- **camera movement**: how the viewpoint changes.

Do not confuse one with another. A moving background does not automatically mean the camera is tracking; a character turning does not automatically require a camera orbit.

**Decision output:** a short start → action/path → critical event → end map. Omit stages that do not matter.

### D3 — Choose the camera-to-subject relationship

Choose one dominant camera task based on D1 and D2:

| Situation | Candidate camera relationship |
|---|---|
| Subject stays still; information is observational | locked-off or restrained handheld |
| Subject travels away from camera | follow from behind, lead in front, or observe from a fixed point |
| Subject travels toward camera | retreating lead track, fixed observation, or motivated push |
| Subject travels laterally | parallel track or pan |
| Relationship between two people is the information | stable two-shot, restrained drift, or motivated coverage |
| Space must be revealed | pan, tilt, pull-back, crane, or a planned reframe if physically possible |
| Subject and camera travel together | vehicle-mounted or carried viewpoint with a stable spatial relationship |

For the chosen task, define:
- physical camera position and height;
- starting composition;
- direction and path;
- speed character;
- relationship to subject (lead, follow, parallel, observe, orbit, mounted);
- ending composition.

A shot may contain small corrective movements, but it should have **one dominant camera task**. Do not combine unrelated push, orbit, pan, pull-back, and handheld shake merely to make the shot feel dynamic.

Check physical feasibility: the camera must fit the room, vehicle, corridor, street, and action path. Lens choice follows position and framing; a focal-length number is not a magic realism token.

**Decision output:** one camera task, one plausible path, and a clear start/end composition.

### D4 — Trigger only the visual responses caused by movement

Do not automatically add every effect. Test each response against its trigger.

#### Focus trigger

| Observable condition | Decision |
|---|---|
| Subject moves toward/away from camera and leaves the useful focus range | use follow focus, or choose deeper focus if several planes must stay readable |
| Subject remains within the same useful focus plane | hold focus; do not add a focus pull |
| Audience attention must transfer to a different depth plane | consider one motivated rack focus with a clear start plane, destination plane, and attention cue |
| Multiple people/objects across depth must remain readable | use an appropriate deeper focus strategy; do not force extreme shallow DOF |
| No distance or attention change requires focus action | keep one stable focus target |

**Critical distinction:** follow focus maintains sharpness on a moving subject; rack focus transfers optical attention between different planes. Distance change alone is not a reason to rack focus.

#### Lighting and exposure trigger

First establish the scene's source map: source location, direction, quality, colour relationship, affected surfaces, and plausible bounce.

Then check:
- subject enters or exits a different lighting zone;
- subject turns relative to a fixed source;
- camera changes angle relative to subject and source;
- a practical or environmental source enters/leaves frame;
- a vehicle or moving environment causes motivated reflections;
- an actual source, weather condition, or environment state changes.

Only describe the changes these events cause. A fixed source may produce changing face modelling as the subject or camera moves; the source itself must not drift unless it physically moves. Preserve readable face midtones and meaningful environmental highlights without random exposure pumping or global brightness changes.

#### Physical-response trigger

Add only the physical responses caused by the approved movement:
- acceleration, braking, turning, or stopping → inertia and body response;
- walking, running, or turning → gait, balance, hair and clothing lag;
- contact with an object or surface → grip, pressure, support, compression, and release;
- vehicle movement → subtle vibration, seat/body response, and exterior motion;
- wind, rain, water, smoke, or magical effects → only when established by the scene.

Do not add generic wind, cloth flutter, particles, camera shake, or object motion without a cause.

#### Motion-rendering trigger

- Relative camera/subject movement may create background parallax.
- Motion blur follows the direction and relative speed of movement.
- A tracked subject may remain more readable than the moving background.
- Handheld micro-movement is used only when the viewpoint is meant to feel physically carried.
- Never smear a face or obscure the story-critical action for a generic "cinematic" effect.

**Decision output:** list only triggered focus, lighting, physical, and rendering responses. If a category has no trigger, explicitly leave it stable or omit it.

### D5 — Run the feasibility and complexity gate

Before writing the prompt, check:

1. Can the camera physically occupy and travel through the specified space?
2. Can the subject complete the approved action in the available clip duration?
3. Does camera movement support, rather than fight, subject movement?
4. Does focus match the actual distance and attention changes?
5. Does one coherent source map explain the light on subject and environment?
6. Are reflections, shadows, contact, inertia, and parallax physically motivated?
7. Can the target model plausibly execute the simultaneous demands?
8. Is any instruction redundant, contradictory, decorative, or invisible at this shot size?

Default complexity budget:
- one dominant camera task;
- one approved action sequence;
- one primary focus strategy, with at most one motivated rack-focus transfer unless the shot has a clear staged reason for more;
- one coherent source map;
- only necessary physical and motion-rendering responses;
- one clear ending state.

This is a restraint rule, not a ban on complex filmmaking. If a complex shot is genuinely required, identify its essential beats and test model capability. If overloaded, simplify the camera execution first. Preserve the approved story action. If necessary, propose splitting the shot for the overall director's approval; do not silently split or rewrite the story.

**Decision output:** feasible / simplify / model capability unknown, with the smallest required adjustment.

### D6 — Compile, adapt, and verify

Compile the decisions into one self-contained shot prompt using `references/09_VIDEO_PROMPT_ENGINEERING.md`.

Use this priority:
1. identity and approved story action;
2. audience information and primary shot job;
3. physical camera position and dominant movement;
4. focus strategy and triggered transitions;
5. motivated lighting and exposure;
6. essential physical responses and motion rendering;
7. continuity anchors and selective exclusions.

Keep stable information in the global video contract and changing information in the shot instruction. Do not repeat the entire global look in every shot.

Adapt the final wording to known model capabilities using `references/18_MODEL_ADAPTATION.md`. If exact optical control is unsupported or unknown, describe the visible result instead of pretending the model can execute a technical setting.

**Decision output:** a concise visual decision summary, one copy-ready prompt, and the known execution risk.

## Temporal state map: check meaningful changes, not arbitrary timecodes

Use this only when it helps explain motion. Do not add timecodes unless the user requests them.

| State | What to record |
|---|---|
| S0 — Start | starting subject/camera composition, focus target, and source relationship |
| S1 — Change | the event that changes a relevant spatial, focus, light, or physical relationship |
| S2 — Critical moment | the most important action, reaction, reveal, or attention point |
| S3 — End | final subject/camera state and the information the audience should retain |

Rules:
- Use only the states that actually matter; all four are not mandatory.
- Each state records **what changed since the previous state**, not a repeated full scene description.
- Do not invent a story beat to fill a missing state.
- The state map is a design check, not a mandatory timeline or frame-by-frame animation script.
- For a continuous take, ensure the movement between states is physically and optically plausible.
- For multiple shots, also check the action state, eyeline, screen direction, props, geography, and lighting at every cut.

## Reusable quality floor: night-vehicle dialogue reference

Use `references/16_CINEMATOGRAPHY_CASEBOOK_NIGHT_RIDE.md` and `examples/night_car_visual_design_case.md` as a **quality-design benchmark**, not as a universal look preset.

The user expects future dynamic work to reach at least the same level of photographic deliberateness as the accepted night-car dialogue work. Transfer the underlying standard:
- faces and expressions remain readable in a difficult low-light interior;
- light has motivated sources and coherent warm/cool relationships where appropriate;
- camera positions are physically possible inside the cabin;
- focus changes have a specific attention cue and remain stable otherwise;
- skin, hair, glass, leather, and other materials respond distinctly;
- passing reflections and exterior motion are tied to the vehicle's movement;
- two-person geography, eyelines, seat positions, and continuity remain coherent;
- each shot has one clear attention target and a deliberate beginning and ending.

Do **not** copy dashboard warmth, cool city ambience, night exposure, lens choices, or car framing into unrelated scenes. The transferable floor is the precision of the decisions and the achieved visual intent, not the same colour palette or lighting arrangement.

For a scene where a criterion is irrelevant (for example, no face is present), apply the corresponding quality standard to the actual primary information instead.

This is a minimum **design target**. It does not guarantee that a video model will render the result. Actual footage must be inspected before claiming a dynamic quality pass.

## Specialist references: load only when triggered

The engine is the entry point. Do not reread the entire knowledge base for every shot.

| Trigger / question | Load |
|---|---|
| camera position, shot size, lens perspective, movement, focus | `05_CINEMATOGRAPHY_AND_OPTICS.md` |
| material response, contact, inertia, physical behaviour | `06_MATERIALS_AND_PHYSICAL_REALISM.md` |
| shot-to-shot geography, eyelines, props, action state | `08_VISUAL_CONTINUITY.md` |
| prompt structure, global vs shot-specific instructions | `09_VIDEO_PROMPT_ENGINEERING.md` |
| defect diagnosis and minimal repair | `12_QUALITY_ASSURANCE_AND_REPAIR.md` |
| camera/blocking/focus/light interaction | `17_CAMERA_LIGHTING_INTEGRATION.md` |
| target-model capabilities and simplification | `18_MODEL_ADAPTATION.md` |
| independent-agent transfer and benchmark | `19_GENERATION_BENCHMARK.md` |
| night-vehicle dialogue quality reference | `16_CINEMATOGRAPHY_CASEBOOK_NIGHT_RIDE.md` and `examples/night_car_visual_design_case.md` |

Use `15_VISUAL_DECISION_ENGINE.md` as the general information-first foundation. This file (37) is the video-specific execution algorithm; it does not replace the specialist references.

## Required compact output

For each designed shot, provide only:

1. **Audience information / shot job**
2. **Approved movement** (start, action/path, critical event, end)
3. **Camera decision** (one dominant task and start/end framing)
4. **Triggered responses** (focus, lighting, physics, motion rendering; omit untriggered items)
5. **Temporal state map** (only meaningful states; no timecodes unless asked)
6. **Complexity / model risk**
7. **One copy-ready shot prompt**

Do not output a long catalogue of every possible lens, move, effect, or camera body. Do not expose private chain-of-thought. Show the selected decision and a concise reason.

## Dynamic quality status

CVS 1.3.1 establishes a reusable dynamic **decision specification**. It has not yet passed the user's real-world video-production evaluation. Record:
- decision-logic documented;
- prompt-design test status separately;
- actual footage status as pending until reviewed;
- model-specific reliability only after repeated evidence.

Never label dynamic video quality as passed based only on this document.

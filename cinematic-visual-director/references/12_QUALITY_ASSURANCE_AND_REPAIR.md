# 12 — Quality assurance and repair

## 1. Objective

Evaluate the actual generated footage, not the elegance of the prompt. Find
the defect, identify its likely cause, and apply the smallest repair that can
reasonably address it.

## 2. Pre-generation QA

### Story fidelity
- actions match the approved handoff;
- dialogue and speaker are exact;
- shot order is correct;
- no invented plot beat;
- character intent is unchanged.

### Camera feasibility
- camera can physically occupy the position;
- shot size matches the action;
- lens perspective is appropriate;
- focus target is clear;
- movement has a start, direction, and endpoint.

### Lighting
- sources are motivated;
- face exposure is protected;
- environment remains readable at the intended level;
- reflections and shadows are plausible;
- no contradictory lighting demands.

### Image quality
- identity anchors are clear;
- detail is appropriate to shot size;
- no over-sharpening or beauty-smoothing conflict;
- materials are distinguished.

### Physics
- body, props, and environment can interact as described;
- motion and inertia are plausible;
- no impossible geometry.

### Continuity
- character, wardrobe, prop, geography, light, and action state match.

### Prompt execution
- no duplicate or conflicting instructions;
- high-priority instructions appear early;
- negative constraints are selective;
- target model constraints are respected.


### Dynamic decision preflight (video)
- sequence coverage is chosen for audience information: one feasible take or
  the minimum necessary controlled multi-shot coverage;
- each shot has one primary information job;
- the first visible frame matches the approved starting state, including
  required subjects/objects, spatial anchors, body orientation, gaze, and
  relevant prop state;
- reference images have explicit scopes; no reference controls unrelated
  attributes by accident;
- camera and optical design specify observable perspective, subject scale,
  depth, and background relationship rather than relying on equipment labels;
- one dominant, physically plausible camera task is selected per shot;
- focus changes only when distance or audience attention creates a trigger;
- source map and exposure priority serve the primary information while
  protecting necessary secondary information;
- lighting changes follow a mapped source and a real movement/event;
- inertia, contact, parallax, and motion blur are included only when caused
  by the approved movement;
- dialogue, speaker/listener behaviour, and audio are exact and synchronized
  where the task and model support them;
- outgoing and incoming states are compatible at each cut unless a deliberate
  discontinuity is approved;
- the temporal state map records only meaningful changes;
- simultaneous demands pass the complexity gate and model adaptation is honest.

## 3. Post-generation rubric

Rate each category as **Pass**, **Minor**, **Major**, or **Critical**:
1. Story/action fidelity.
2. Character identity and facial stability.
3. Face readability and expression.
4. Lighting and exposure.
5. Material and texture realism.
6. Camera framing and movement.
7. Focus and depth of field.
8. Spatial and physical plausibility.
9. Continuity.
10. Technical artifacts and model errors.

Do not collapse all categories into one subjective score. A beautiful frame
with a changed face or wrong action is not a pass.

For video, inspect more than the hero frame. Sample:
- the actual first visible frame of each shot;
- every meaningful movement, focus, or lighting transition;
- the critical action or reaction;
- the ending/outgoing state;
- the incoming state immediately after each cut;
- dialogue mouth movement and speaker/listener behaviour when audio is present.

Check that motion between sampled states is coherent, not merely that the
selected frames look attractive. Confirm that references have not leaked
unassigned background, pose, wardrobe, or framing into the result. A
prompt-design pass cannot prove footage quality.

## 4. Defect taxonomy

### Identity
Symptoms: face drift, changing age, eye-colour shift, hairstyle drift.
Likely causes: weak reference mapping, too many simultaneous transformations,
large angle changes, model limitation.
Repair: strengthen identity anchors, simplify angle/motion, preserve wardrobe
and lighting, use the reference consistently.

### Exposure
Symptoms: dark face, crushed shadow, blown skin highlights, flat image.
Likely causes: source direction, source size, conflicting exposure language,
global night/dark instructions.
Repair: change source placement or soft bounce; protect face midtones; retain
background exposure. Do not brighten the entire image by default.

### Lighting continuity
Symptoms: light direction changes between cuts, face colour jumps.
Likely causes: no global source map, contradictory local instructions.
Repair: define fixed sources and allowed motivated changes.

### Material
Symptoms: velvet looks plastic, leather looks rubber, metal looks painted.
Likely causes: generic gloss language, missing material identity, wrong scale.
Repair: specify one material's response and keep other materials unchanged.

### Focus
Symptoms: eyes soft, wrong subject sharp, focus hunts, background too sharp.
Likely causes: ambiguous focus target, too many focus changes, shallow DOF
overuse, camera movement overload.
Repair: state one primary focus target and one motivated transition at most.

### Camera
Symptoms: impossible camera position, floating camera, distorted face,
unmotivated shake.
Likely causes: spatial map error, lens mismatch, vague movement instruction.
Repair: correct camera location, use a plausible field of view, define start
and end framing, reduce unnecessary movement.

### Physics
Symptoms: floating objects, broken grip, clothing penetration, wrong inertia.
Likely causes: vague action, excessive simultaneous movement, model limitation.
Repair: isolate contact points and simplify motion while preserving the action.

### Continuity
Symptoms: prop changes hand, wardrobe changes, character changes seats,
background jumps.
Likely causes: missing continuity anchors or too many simultaneous changes.
Repair: create a compact continuity lock and match start/end states.

### Dynamic camera movement
Symptoms: camera drifts, floats, collides with geometry, changes direction
without purpose, or loses the subject.
Likely causes: unclear camera-subject relationship, impossible path, multiple
dominant moves, or model limitation.
Repair: state one dominant camera task, physical camera position, start/end
composition, and subject relationship; simplify unnecessary movement.

### Dynamic focus
Symptoms: focus hunts, jumps, racks without a cue, or loses a moving face.
Likely causes: distance change not accounted for, rack focus confused with
follow focus, multiple focus targets, or unsupported model control.
Repair: choose hold, follow focus, deeper focus, or one motivated rack based
on the actual trigger.

### Dynamic lighting
Symptoms: face flicker, random brightness pumping, inconsistent shadow
direction, reflections moving against travel.
Likely causes: missing source map, unmotivated light changes, or camera/subject
movement not reconciled with fixed sources.
Repair: define fixed sources first and describe only movement-caused changes.

### Temporal / motion continuity
Symptoms: action jumps between states, body or prop teleports, motion starts
or stops abruptly, character identity drifts, or the end state cannot connect
to the next shot.
Likely causes: missing state map, overloaded action, weak continuity anchors,
or model limitation.
Repair: preserve the approved action, define only meaningful temporal states,
simplify simultaneous movement, and lock the shot-boundary state.

### Opening-frame / spatial anchoring
Symptoms: required subject appears late, unintended empty opening, wrong
screen side, incorrect body orientation or gaze, misplaced prop, or
impossible relation to a fixed landmark.
Likely causes: opening state was omitted, screen position and physical
position were conflated, gaze was not separated from body orientation, or
the model lacked a stable spatial anchor.
Repair: specify only the missing first-frame and spatial relationships.
Do not add arbitrary exact measurements or rewrite the approved action.

### Reference-scope bleed
Symptoms: identity reference imports an unrelated background/pose, environment
reference dictates an unwanted camera angle, style reference changes identity,
or references are blended into an unintended hybrid.
Likely causes: reference roles were not assigned or conflicting references
were silently averaged.
Repair: narrow each reference to its authorized attributes; if a material
same-attribute conflict remains, ask for a priority rather than blending.

### Shot-boundary reset
Symptoms: character, gaze, hand, prop, vehicle, geography, or lighting state
jumps at a cut.
Likely causes: outgoing state was not handed to the next shot, or a deliberate
time/axis change was not labelled.
Repair: match the next incoming state to the previous outgoing state, or
explicitly identify the approved discontinuity.

### Dialogue / audio mismatch
Symptoms: wrong character moves their mouth, listener appears to speak,
extra dialogue appears, supplied words change, or ambience masks speech.
Likely causes: speaker/listener roles or exact lines were not mapped, or the
model lacks reliable audio/lip-sync support.
Repair: restate the exact speaker and line, limit mouth movement to the
speaker, clarify listener behaviour, reduce competing sound, or separate
audio post-production when the model cannot execute it.

### Environment
Symptoms: generic world, modern objects in period scene, flat background.
Likely causes: weak production-design anchors or overloaded detail.
Repair: choose a few high-value architectural and prop identifiers.

## 5. Minimal repair protocol

1. Describe what is actually wrong.
2. Identify the smallest causal category.
3. Preserve everything that already works.
4. Change one primary variable at a time where possible.
5. Avoid rewriting the whole prompt.
6. Compare the next result against the same criterion.
7. Record whether the repair worked.

## 6. Prompt issue versus model limitation

Classify carefully:
- **Prompt issue:** unclear, missing, or contradictory instruction.
- **Design issue:** chosen camera/light/action is not physically coherent.
- **Reference issue:** input image is insufficient or conflicting.
- **Model limitation:** the model repeatedly fails despite a clear, feasible
  instruction.
- **Random variance:** one-off failure not repeated under the same setup.
- **Post-production issue:** colour, edit, stabilization, or compositing can
  solve it more reliably than regeneration.

Do not blame the model before checking prompt and design. Do not endlessly
rewrite a prompt when repeated evidence indicates a model limitation.

## 7. Controlled iteration

When practical, change one major variable at a time: lighting only; focus
only; camera movement only; material description only; identity/reference
strategy only. Keep the rest constant so the result teaches something. Record
the model, version, reference images, prompt version, and observed outcome.

## 8. Dynamic quality-design reference and validation boundary

Use `references/16_CINEMATOGRAPHY_CASEBOOK_NIGHT_RIDE.md` and
`examples/night_car_visual_design_case.md` as a reference for the level of
photographic deliberateness expected in dynamic work: readable faces in a
difficult interior, motivated and coherent sources, physically plausible
camera placement, intentional focus, differentiated materials, motivated
reflections and movement, and stable two-person geography.

Transfer the decision quality, not the warm-dashboard / cool-city look. The
reference is a design target, not a guarantee of generated video quality.

Report these levels separately:
- dynamic decision workflow documented;
- prompt-design assessment;
- actual footage assessment;
- repeated-scene / cross-model validation.

Until footage is inspected, dynamic generation quality remains unverified.

## 9. Acceptance criteria

A shot may pass when approved story action is intact; primary subject is
recognizable; expression and key action are readable; light and exposure
support the scene; materials are plausible at the chosen scale; camera and
focus behavior are coherent; and no major physical or continuity defect
exists.

A sequence may pass when individual shots pass; screen geography and character
identity remain stable; colour and lighting feel coherent; cuts preserve action
state and eyelines; and the sequence communicates the intended story.

Aesthetic preference can still lead to a revision, but distinguish preference
from technical failure.

# 09 — Video prompt engineering

## 1. Objective

Translate a professional visual plan into concise, unambiguous instructions
that a video model can interpret. Prompt quality is measured by clarity,
priority, feasibility, and fidelity—not by length.

## 2. Prompt hierarchy

Use this order, omitting irrelevant fields:

1. **Task and format:** output type, aspect ratio, duration, and whether the
   sequence is one continuous take or controlled multi-shot coverage.
2. **Story lock:** exact approved action, dialogue, speaker, order, and
   prohibitions.
3. **Reference mapping and scope:** which reference controls which
   attributes; do not allow unrelated attributes to inherit.
4. **Global scene contract:** location, time, world, and overall visual
   language.
5. **Global image-quality contract:** face/subject detail, exposure intent,
   materials, optics, and motion character.
6. **Opening frame and spatial anchor:** what is visible at the start, where
   subjects/props are, camera side, landmarks, orientation, and gaze.
7. **Shot-specific instruction:** composition, camera, optical result, focus,
   approved action, and local lighting.
8. **Audio/dialogue:** exact supplied lines, speaker/listener behaviour, and
   ambience only when applicable.
9. **Continuity handoff:** incoming/outgoing state and relevant cut relation.
10. **Negative constraints:** only high-risk errors that matter.

The hierarchy is a priority guide, not a requirement to write ten headings
for every short clip.

## 3. Global versus shot-specific information

Put stable information in the global section: character identity; wardrobe;
location; time of day; overall palette; broad lighting logic; general
photographic character; reference scopes; and sequence-wide continuity rules.

Put changing information inside each shot: opening composition; camera
position and movement; focus target; action; dialogue; local lighting or
exposure change; prop state; and outgoing continuity state.

Do not repeat the entire global description in every shot. Repeat only
critical identity, first-frame, or spatial anchors when the model may lose
them.

## 4. Use observable instructions

Weak: "Make it cinematic, beautiful, realistic, high quality."

Stronger: "Frame a close three-quarter portrait from passenger-side eye
level. Keep the near eye in sharp focus. Warm dashboard light softly
illuminates the lower face while cool city light enters from the side window.
Preserve natural skin texture and the dark night environment."

Weak: "Use an 85mm lens for a cinematic portrait."

Stronger: "Keep the camera far enough away to preserve natural facial
proportions. Frame the subject tightly while the distant city background
appears visually compressed and softly defocused."

Translate in this order:
- photographic intent;
- observable image result (subject scale, perspective, background relation,
  depth, distortion, and focus behaviour);
- the simplest model-executable instruction.

Use focal length, aperture, angle, or equipment terms only when they help and
the target model can interpret them. Camera position strongly affects
perspective; lens choice is not a magic guarantee. See references 05 and 18.

## 5. One shot, one primary camera task

A single shot may contain several approved actions, but it should have one
dominant camera task. Avoid asking the model to execute multiple unrelated
camera moves, change lenses repeatedly, rack focus several times without
clear motivation, reveal a new location and complete a complex action
simultaneously, or maintain extreme close-up detail while showing full-body
choreography.

If a shot is overloaded, simplify the camera instruction while preserving
the approved action and the audience information.

## 6. Action and opening-frame clarity

Use concrete verbs and clear subjects. State who acts, what moves, direction,
starting state, ending state, and relevant contact or prop handling.

For the first visible frame, specify only what matters:
- which required subjects/objects are already visible;
- their screen positions and meaningful spatial relationships;
- camera side and important fixed landmarks;
- body orientation and gaze target separately;
- hand and prop state.

Do not let the model insert an unintended empty opening or start after the
approved action has begun. An empty establishing frame remains correct when
it is the intended audience information. Prefer grounded relative locations
over invented exact measurements.

Preserve exact dialogue and speaker assignment. Do not paraphrase dialogue
unless authorized. If lip synchronization matters, explicitly request the
correct speaker's mouth movement to match the supplied line.

## 7. Prompt density

Include a detail when it controls story fidelity, identity, opening state,
framing, light, focus, material, physics, continuity, audio, or model risk.
Remove a detail if it repeats another instruction, adds a contradiction, is
invisible at the chosen shot size, has no relationship to the scene, is an
unverified technical claim, or asks for mutually incompatible results.

## 8. Negative constraints

Use negative instructions selectively. Prioritize no identity drift, no
wardrobe changes, no extra characters if prohibited, no modern objects in a
period setting, no impossible camera movement, no subtitles if unwanted, no
extra dialogue, no unintended magic/effects, and no scene transition if the
shot must remain continuous. Long negative lists can dilute priorities.

## 9. Model adaptation

Before finalizing, identify the target model if known. Adapt maximum clip
duration, aspect ratios, reference-image behaviour, camera-motion
controllability, first/last-frame support, dialogue/audio support, multi-shot
sequencing, seed/variation controls, and editing/extension workflow.

If documentation or repeated tests do not establish a capability, do not
invent platform-specific controls. Use model-neutral wording and state
uncertainty. See `references/18_MODEL_ADAPTATION.md`.

## 10. Reference images and authority

Map each reference explicitly and limit its authority to the assigned scope.
Examples:
- Reference A = character identity only;
- Reference B = second character identity only;
- environment reference = location/architecture/design language only;
- prop/vehicle reference = object design and relevant state;
- style reference = visual treatment only;
- composition/first-frame reference = layout only when explicitly assigned.

A reference does not automatically control unrelated background, layout,
pose, camera angle, text, identity, or story action. If two references
conflict on the same property, follow the user's explicit priority. If no
priority exists and the conflict matters, ask rather than averaging them.
When only character references are supplied, create the location from the
approved text description; do not imply an environment reference exists.

For the full authority rule and conflict handling, use reference 18.

## 11. Single-take and multi-shot construction

At sequence level, choose the minimum coverage that communicates the
approved information:
- use one continuous take when a single feasible viewpoint can preserve the
  necessary action, reaction, and geography;
- use controlled multi-shot coverage when distinct viewpoints are required
  for information, reactions, action clarity, or a deliberate attention
  transfer.

Do not choose multi-shot merely because the model supports it. Do not force a
single take when it hides essential information.

For multi-shot sequences:
- number shots in approved order;
- give each shot one primary information job and a self-contained camera
  plan;
- state the opening visible frame for each shot when it matters;
- preserve relevant incoming/outgoing action and spatial states;
- state cut/transition intent only when relevant;
- maintain shared identity, wardrobe, geography, axis, prop, and lighting
  anchors;
- do not add timecodes unless requested or required by a verified model
  control.

If clips are generated separately, each prompt must be independently usable
while preserving sequence-wide continuity. The next shot inherits the
previous outgoing state unless an intentional discontinuity is specified.

## 12. Dialogue and sound

Use only story-director-supplied dialogue and sound intentions. Identify the
speaker, exact line, listener, and any approved reaction. Request lip-sync
only when the model supports it or as a clear visual intention with capability
uncertainty stated. Keep non-speaking characters in the approved listening
state. Separate dialogue from ambience and effects so important speech stays
intelligible. Do not invent extra words, vocalizations, or sound events.

If the model lacks reliable audio generation, keep the audio plan separate
from the visual prompt or identify the limitation.

## 13. Language

Use the language that the target model follows most reliably or that the user
requests. English is often useful for technical prompt phrasing, but do not
assume it is always superior. Dialogue must remain in the exact requested
language.

## 14. Final prompt test

A video model should be able to answer from the prompt:
- what sequence format is intended and what is the shot order?
- who is in the shot and which reference controls each identity?
- what is visible in the first frame and where is everyone?
- where are the camera and important spatial landmarks?
- what happens and what must remain unchanged?
- what observable perspective, depth, and focus result is intended?
- what is the exposure priority and where does the light come from?
- who speaks, who listens, and what sound is required, if any?
- what state must match at the next cut?
- what must not happen?

If a critical answer is missing, revise only the missing or conflicting
instruction.

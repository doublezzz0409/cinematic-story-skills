# 09 — Video prompt engineering

## 1. Objective

Translate a professional visual plan into concise, unambiguous instructions
that a video model can interpret. Prompt quality is measured by clarity,
priority, feasibility, and fidelity—not by length.

## 2. Prompt hierarchy

Use this order:
1. **Task and format:** what is generated, aspect ratio, duration or shot count.
2. **Story lock:** exact approved action, dialogue, speaker, order, exclusions.
3. **Reference mapping:** which uploaded image defines which character/object.
4. **Global scene contract:** location, time, world, overall visual language.
5. **Global image-quality contract:** face, exposure, material, optics.
6. **Shot-specific instruction:** composition, camera, focus, action, light.
7. **Continuity lock:** identity, wardrobe, props, geography, lighting.
8. **Negative constraints:** only high-risk errors that matter.

## 3. Global versus shot-specific information

Put stable information in the global section: character identity; wardrobe;
location; time of day; overall palette; broad lighting logic; general
photographic character; continuity rules.

Put changing information inside each shot: framing; camera position; movement;
focus target; action; dialogue; local lighting change; local prop state.

Do not repeat the entire global description in every shot. Repeat only
critical anchors when the model may lose them.

## 4. Use observable instructions

Weak: "Make it cinematic, beautiful, realistic, high quality."

Stronger: "Frame a close three-quarter portrait from passenger-side eye
level. Keep the near eye in sharp focus. Warm dashboard light softly
illuminates the lower face while cool city light enters from the side window.
Preserve natural skin texture and the dark night environment."

Weak: "Dynamic camera."

Stronger: "Begin in a medium two-shot from the rear-centre of the cabin. Make a
slow, steady push toward the passenger while keeping the driver readable in
the background."

## 5. One shot, one primary camera task

A single shot may contain several actions, but it should have one dominant
camera task. Avoid asking the model to execute multiple unrelated camera moves,
change lenses repeatedly, rack focus several times without clear motivation,
reveal a new location and complete a complex action simultaneously, or
maintain extreme close-up detail while showing full-body choreography.

If a shot is overloaded, simplify the camera instruction while preserving the
approved action.

## 6. Action clarity

Use concrete verbs and clear subjects. State who acts, what moves, direction,
starting state, ending state, and relevant contact or prop handling. Preserve
exact dialogue and speaker assignment. Do not paraphrase dialogue unless
authorized. If lip synchronization matters, explicitly request the correct
speaker's mouth movement to match the supplied line.

## 7. Prompt density

Include a detail when it controls story fidelity, identity, framing, light,
focus, material, physics, continuity, or model risk. Remove a detail if it
repeats another instruction, adds a contradiction, is invisible at the chosen
shot size, has no relationship to the scene, is an unverified technical claim,
or asks for mutually incompatible results.

## 8. Negative constraints

Use negative instructions selectively. Prioritize no identity drift, no
wardrobe changes, no extra characters if prohibited, no modern objects in a
period setting, no impossible camera movement, no subtitles if unwanted, no
extra dialogue, no unintended magic/effects, and no scene transition if the
shot must remain continuous. Long negative lists can dilute priorities.

## 9. Model adaptation

Before finalizing, identify the target model if known. Adapt maximum clip
duration, reference-image behavior, prompt length, camera-motion controllability,
dialogue/audio support, aspect ratio, and single-shot versus multi-shot
workflow. If model documentation is unavailable, do not invent platform-
specific capabilities. Use model-neutral language and state uncertainty.

## 10. Reference images

Map references explicitly: Reference A = named character identity; Reference B
= second character identity; wardrobe reference = clothing only if applicable;
environment reference = location/style only if applicable. Do not tell the
model to reproduce a reference's unrelated background, layout, pose, or text
unless intended.

When only character references are provided, create the environment from text
without asking the model to reproduce an unprovided location image.

## 11. Multi-shot prompt construction

Begin with a global contract; number shots in approved order; give each shot a
self-contained camera and lighting plan; preserve shared character and
location anchors; state the cut or transition only when relevant; state
whether each shot is one continuous take; do not add timecodes unless asked.

If the user generates clips separately, make each shot independently usable
while preserving sequence-wide continuity instructions.

## 12. Language

Use the language that the target model follows most reliably or that the user
requests. English is often useful for technical prompt phrasing, but do not
assume it is always superior. Dialogue must remain in the exact requested
language.

## 13. Final prompt test

A video model should be able to answer from the prompt: who is in the shot;
where are they; where is the camera; what is in frame; what happens; what is in
focus; where does the light come from; what should remain consistent; and what
must not happen. If a critical answer is missing, revise the prompt.

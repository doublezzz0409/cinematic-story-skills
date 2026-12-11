# 37 — Dynamic shot decision engine

## Status and purpose

CVS 1.3.2 refines the existing six-decision dynamic workflow. It integrates
shot-coverage choice, opening-frame and spatial anchoring, optical-intent
translation, exposure intent, conditional dialogue/audio handling, reference
scope, and shot-boundary continuity into the original decisions.

- The decision specification is documented.
- Actual video-generation quality remains pending real-world production review.
- A prompt-design pass is not a footage pass.
- This does not create a balanced-dynamic mode. The accepted static
  character-first, environment-first, and balanced-static systems remain
  separate and unchanged.

The purpose is not to make prompts longer. It is to help an AI decide what
must be controlled, when that control matters, and how to express it in a
form the target model can plausibly execute.

## Governing rule

> **The camera serves the information the audience needs to receive. Decide the shot's information and coverage first, anchor the approved action in space, then design the camera and only the visual/audio responses that are actually needed.**

Camera movement, focus changes, lighting changes, physical effects, sound
cues, and reference constraints are not decorations. Each must serve an
approved story event, audience-information need, or physical cause.

## Fast route: the six decisions

Run the six decisions in order. Some checks operate at sequence level and
some at individual-shot level. Do not turn them into six long reports.
Perform the reasoning internally; deliver the selected decisions, concise
reasons, a copy-ready prompt, and material risks.

### D1 — Audience information and shot integrity

First determine:

1. What must the audience notice, understand, or feel?
2. What is the primary job of the shot or sequence?
3. Can the required information be captured clearly in one continuous take,
   or does it genuinely require controlled multi-shot coverage?

Choose the minimum shot structure that serves the audience:

- **Single continuous take:** use when one physically plausible camera
  position and movement can preserve all essential information, performance,
  and spatial relationships.
- **Controlled multi-shot sequence:** use when separate viewpoints are
  needed to reveal information, show distinct reactions, establish geography
  before detail, cover an action that cannot be clearly captured in one take,
  or provide a deliberate change in audience attention.

Do not choose multi-shot merely because the model can generate several
shots. Do not force a single take when it hides essential information.
Choose the minimum number of shots that communicates the approved beat.
This is a coverage decision, not a requirement to use one generation format:
the target model may require each shot to be generated as a separate clip.

For each resulting shot, identify:
- primary audience attention;
- one dominant shot job (establish space, observe performance, follow
  movement, reveal information, emphasize reaction, show interaction,
  transfer attention, connect or conclude a beat);
- secondary information that must remain readable.

If a shot split would change approved story order, timing, action, or meaning,
propose it to the overall director instead of silently changing the story.

**Decision output:** single take or controlled multi-shot, a concise reason,
and one audience-information job per shot.

### D2 — Lock approved movement and opening spatial state

Extract the story director's approved action. Do not invent, embellish, or
silently change it.

Record only what matters:
- approved starting state and action/path;
- direction, movement character, and critical contact/event;
- body orientation and gaze target as separate facts;
- ending state and position;
- relevant prop/object state and hand ownership.

Then anchor the shot's **first visible frame**:

- who or what is already visible;
- where each important subject sits in the frame and in the physical space;
- the camera side and action axis;
- foreground, middle-ground, background, and fixed spatial landmarks;
- meaningful relative distances and contact relationships;
- each character's body orientation and gaze target separately;
- the state and location of story-critical props.

The first frame must express the approved starting state. Do not let the model
insert an unintended empty establishing view, delay a required character's
appearance, or begin after the approved action has already started. Conversely,
do not force a person into frame when an intentional empty establishing frame
is the audience's required information.

Use screen-left/right, named landmarks, relative distance, and contact
relationships by default. Use exact measurements only when supplied or
essential and reliably grounded. Do not invent precise metres to create false
certainty.

Keep three kinds of movement distinct:
- **subject movement:** what the character, vehicle, animal, or object does;
- **environment movement:** what genuinely moves in the world;
- **camera movement:** how the viewpoint changes.

A character turning does not automatically require a camera orbit. A moving
background does not automatically mean the camera is tracking.

**Decision output:** approved movement map plus a concise opening-frame and
spatial anchor. Omit anchors that do not affect this shot.

### D3 — Choose camera relationship and translate optical intent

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
- opening composition and intended end composition;
- direction, path, and speed character;
- relationship to subject (lead, follow, parallel, observe, orbit, mounted);
- one dominant camera task.

Do not combine unrelated push, orbit, pan, pull-back, and handheld shake merely
to make the shot feel dynamic. Confirm that the camera can physically occupy
and travel through the specified space.

#### Optical-intent translation

Do not jump from a vague style label or lens number directly to a prompt.
Translate the visual intention in three steps:

1. **Photographic intent:** what relationship should the image create?
   Examples: intimate portrait while retaining the other speaker; strong
   environmental context; compressed city background; natural facial
   proportions; several depth planes readable.
2. **Observable image result:** describe what the audience should actually
   see: subject size in frame, camera-to-subject distance, perspective,
   foreground/background relationship, apparent background compression,
   depth-of-field behaviour, and acceptable distortion.
3. **Model-executable instruction:** express that result in the simplest
   language the target model is known or reasonably expected to follow.

Camera position is the primary control of perspective; focal length mainly
changes field of view and framing from that position. Lens ranges, aperture,
angle values, and equipment names are optional aids, not guarantees. Use
specific numbers only when they materially help and the target model can
interpret them. If optical controls are unknown, prioritize visible outcomes.

Focus and depth-of-field choices must still follow the audience-information
need. Use deeper focus when geography, multiple people, or multiple depth
planes must remain readable; use shallow focus only when it supports the
intended attention hierarchy.

**Decision output:** one camera task, plausible camera path, and a concise
optical result translated into model-ready language.

### D4 — Trigger visual, exposure, physical, and audio responses

Only include responses that have a real trigger.

#### Focus

| Observable condition | Decision |
|---|---|
| Subject moves toward/away from camera and leaves the useful focus range | use follow focus, or deeper focus if several planes must remain readable |
| Subject remains within the same useful focus plane | hold focus |
| Audience attention must transfer to another depth plane | consider one motivated rack focus with clear start plane, destination plane, and cue |
| Multiple people/objects across depth must remain readable | use an appropriate deeper-focus strategy |
| No distance or attention change requires focus action | keep one stable focus target |

Follow focus maintains sharpness on a moving subject. Rack focus transfers
attention between depth planes. Distance change alone does not require rack
focus.

#### Lighting and exposure intent

First establish the source map: source location, direction, quality, colour
relationship, affected surfaces, and plausible bounce. Then identify the
shot's exposure intent from D1:

- **primary exposure target:** the face, action, prop, environmental anchor,
  or overall scene information that must read most clearly;
- **secondary protected information:** what must retain enough tonal detail
  to remain understandable;
- **permitted falloff:** which non-essential areas may naturally recede into
  shadow, highlight, or defocus.

A face is not automatically the exposure priority. Protect face detail when
the face or performance carries essential information. If the environment
or a practical highlight is the primary information, preserve that intent
without making other critical information unreadable. Keep highlight and
shadow detail appropriate to the scene. Do not create random exposure
pumping, unexplained source drift, or global brightness changes.

Then check whether the approved movement causes a genuine change:
- subject enters or exits a lighting zone;
- subject turns relative to a fixed source;
- camera changes angle relative to subject and source;
- a practical/environmental source enters or leaves frame;
- a moving vehicle or environment causes motivated reflections;
- an actual source, weather condition, or environment state changes.

A fixed source may produce changing face modelling as the subject or camera
moves; the source itself must not drift unless it physically moves.

#### Physical and motion-rendering responses

Add only what the approved movement causes:
- acceleration, braking, turning, or stopping → inertia and body response;
- walking, running, or turning → gait, balance, hair and clothing lag;
- contact → grip, pressure, support, compression, and release;
- vehicle movement → plausible body/seat response, vibration, and exterior
  motion;
- relative camera/subject movement → parallax and motion blur consistent with
  direction and speed;
- carried viewpoint → restrained handheld micro-movement, only when intended.

Do not add generic wind, cloth flutter, particles, camera shake, or effects
without a cause. Do not smear faces or obscure story-critical action.

#### Conditional dialogue and sound

Activate this branch only when the handoff contains dialogue or meaningful
sound requirements.

- Preserve the exact supplied words, language, speaker, and order.
- Identify who speaks, who listens, and the intended listening/reaction state.
- Request mouth movement only for the assigned speaker and only during that
  speaker's line, unless the approved performance says otherwise.
- Keep non-speaking characters in the approved listening behaviour; do not
  invent extra dialogue, vocalizations, or reactions.
- Separate dialogue, ambience, and sound effects by their role and relative
  prominence. Do not let ambience mask story-critical speech.
- Use event order or timing cues the target model can support. Do not invent
  exact timecodes, and do not claim reliable audio/lip-sync controls when
  model support is unknown.

If the model cannot generate synchronized audio, keep the visual performance
and audio design as separate deliverables or note the limitation. Do not
change story dialogue to compensate for a model limitation.

**Decision output:** only the triggered focus, light/exposure, physical,
motion-rendering, and audio responses. Omit irrelevant branches.

### D5 — Run the feasibility, continuity, and complexity gate

Check:

1. Can the camera physically occupy and travel through the space?
2. Can the approved action complete within the available duration?
3. Does camera movement support rather than fight subject movement?
4. Does focus match actual distance and attention changes?
5. Does the source map explain light on the subject and environment?
6. Does the exposure priority preserve the information the audience needs?
7. Are reflections, shadows, contact, inertia, and parallax physically
   motivated?
8. Can the target model plausibly execute the simultaneous demands?
9. Are instructions redundant, contradictory, decorative, or invisible at
   the chosen shot size?

For multi-shot work, compare each shot's incoming state with the previous
shot's outgoing state. Preserve only the relevant continuity anchors:
identity, wardrobe, position, body orientation, gaze, screen direction,
action axis, prop/hand state, geography, vehicle/object state, and lighting.
The next shot inherits the previous ending state unless an intentional time
jump, action reset, axis change, or other discontinuity is explicitly
approved and communicated. A new camera angle may change composition; it
must not accidentally reset the physical scene.

Default complexity budget per shot:
- one dominant camera task;
- one approved action sequence;
- one primary focus strategy, with at most one motivated rack-focus transfer
  unless a clearly staged reason requires more;
- one coherent source map and explicit exposure intent;
- only necessary physical, motion-rendering, and audio responses;
- one clear ending state.

If overloaded, simplify photographic execution first. Preserve approved story
action and audience information. If a necessary change would alter story
order, timing, or meaning, ask the overall director.

**Decision output:** feasible / simplify / model capability unknown, with the
smallest required adjustment and any shot-boundary risk.

### D6 — Scope references, compile, adapt, and verify

Before compiling, assign every supplied reference a specific authority:

- character reference → identity anchors, unless the user assigns additional
  scope;
- environment reference → location, architecture, and design language, not
  camera framing by default;
- prop/vehicle reference → the referenced object's design and relevant state;
- style reference → specified visual treatment, not character identity or
  story facts;
- composition/first-frame reference → layout and opening composition only
  when explicitly assigned that role.

A reference has no automatic authority outside its assigned scope. If two
references conflict on the same property, follow an explicit user-designated
priority. If none exists and the conflict materially affects the result,
surface it for resolution instead of averaging or silently blending the
references. Do not reproduce unrelated background, pose, text, or framing
from an identity reference.

Then compile one self-contained prompt per shot using
`references/09_VIDEO_PROMPT_ENGINEERING.md`.

Suggested priority:
1. task/format and selected single-take or multi-shot structure;
2. story lock and exact approved action/dialogue;
3. scoped reference mapping;
4. opening frame and spatial anchors;
5. audience information, composition, and camera task;
6. observable optical result and focus strategy;
7. motivated source map and exposure intent;
8. necessary physical/motion/audio responses;
9. incoming/outgoing continuity state;
10. selective exclusions and model-specific caveats.

Keep stable information in the global sequence contract and changing
information in each shot. Repeat only critical identity or spatial anchors
that the target model may otherwise lose. Adapt wording to known model
capabilities using `references/18_MODEL_ADAPTATION.md`. If a technical
control is unsupported or unknown, describe the visible result and state
uncertainty rather than pretending the control is guaranteed.

**Decision output:** a compact decision summary, scoped reference map, one
copy-ready prompt per shot, and known execution risks.

## Visual-storytelling and performance integration (CVS 1.4.0)

This section strengthens D1–D4; it does not add a seventh decision or a
separate workflow. Load reference 39 when the scene depends on relationship
interaction, a key action, dialogue, a visual reveal, or a sequence-level
visual motif.

### D1 — Discover the visual event, not just the shot label

Alongside the primary audience-information target, ask what the audience must
see happen: a discovery, a shared reaction, a change in distance, an action
result, a spatial reveal, or a final visual payoff. Let the shot's primary job
serve that event. Adjacent shots should provide complementary information;
not every shot needs to be spectacular or independently memorable. A two-shot
may be more valuable than alternating close-ups when the action and response
must be read together. A locked camera may be more expressive than camera
movement when the characters' own movement changes the composition.

A visual motif is optional. If one emerges naturally, let it evolve and pay
off without repeating it mechanically or allowing it to overwhelm the
characters.

### D2 — Preserve semantic behaviour and capture its full process

When the story handoff provides ACT-A/B/C:
- preserve ACT-A's required behaviour, initiator/recipient, order, and result;
- preserve ACT-B's intent, initiative, consent/refusal, information state,
  emotional direction, relationship meaning, and required end state;
- design ACT-C only within those invariants;
- keep VIS decisions independent and visual-director-owned.

Map the relevant action flow: starting state, trigger, initiation, development,
other character's reception/reaction, resolution, and ending state. Include
only the stages that materially affect the scene. The purpose is to make the
action continuous and readable, not to multiply gestures. Separate subject
movement from camera movement and environment movement.

If ACT labels are absent, infer only what the approved handoff supports. If a
micro-action would change initiative, consent, information, intimacy, or
relationship meaning, classify it as a story/hand-off issue and request
approval rather than adding it silently.

### D3 — Make camera choices serve the relationship and action

Choose whether the audience needs to observe both people together, follow one
person, discover a detail, or witness a spatial change. Keep a shared frame
when simultaneous reactions are the information. Let the characters change
the frame when their movement is the story. Use close-ups when they add
information that cannot be read in the shared frame; do not fragment a single
relational event into decorative inserts. Every shot still has one primary
camera task and one coherent camera-to-subject relationship.

### D4 — Capture dialogue as interaction, not recitation

When dialogue is approved, preserve exact wording, language, speaker, order,
and story-approved listener behaviour. Make the speaker's delivery and the
listener's reception readable where the shot requires them. Use natural
phrase rhythm, pauses, emphasis, breath, and reaction timing only where
motivated by the character and moment. Do not make every line equally
emotional, fast, slow, or emphatic. Do not compress dialogue to fit a nominal
paper duration if it destroys natural delivery; surface the conflict and
recommend a production solution.

### Timing and segmentation

The temporal state map remains preferred to arbitrary timecodes. Do not add
hard timecodes by default. Use meaningful action states and shot boundaries;
estimate duration only when the user or production workflow requires it. If
the user selects segmented generation, organize the sequence around those
actual segments and preserve their incoming/outgoing states. The 《只是构图》
case records one user-observed improvement after removing timecodes and
generating in approximately 30-second sections; it is a case observation, not
a universal rule.

### Review focus

When inspecting generated video, judge the motion between states: initiation,
continuity, contact, listening, reaction, resolution, and the next state. Do
not award a motion pass because a few sampled frames look attractive. Preserve
successful performance and visual decisions when repairing a local defect.

## Temporal state map: check meaningful changes, not arbitrary timecodes

Use this only when it helps explain motion. Do not force all four states.

| State | What to record |
|---|---|
| S0 — Start | first visible frame, subject positions/orientation/gaze, prop state, camera composition |
| S1 — Change | the event that changes a relevant spatial, focus, light, or physical relationship |
| S2 — Critical moment | the most important action, reaction, reveal, or attention point |
| S3 — End | final subject/camera state and outgoing continuity state |

Each state records what changed since the previous state. Omit irrelevant
states. Do not invent story beats or add timecodes unless requested or
required by a verified target-model control.

For a continuous take, check that motion between states is physically and
optically plausible. For multi-shot work, each cut has an outgoing state and
a compatible incoming state. A deliberate temporal or spatial discontinuity
must be identified rather than mistaken for a continuity error.

## Reusable quality floor: night-vehicle dialogue reference

Use `references/16_CINEMATOGRAPHY_CASEBOOK_NIGHT_RIDE.md` and
`examples/night_car_visual_design_case.md` as a **quality-design benchmark**,
not a universal look preset.

Transfer the underlying photographic deliberateness:
- faces and expressions remain readable in a difficult low-light interior
  when they carry story information;
- light has motivated sources and coherent relationships;
- camera positions are physically possible inside the cabin;
- focus changes have a specific attention cue and remain stable otherwise;
- skin, hair, glass, leather, and other materials respond distinctly;
- passing reflections and exterior motion are tied to vehicle movement;
- two-person geography, eyelines, seat positions, and shot-boundary states
  remain coherent;
- each shot has a clear audience-information target, opening state, and
  ending state.

Do not copy dashboard warmth, cool city ambience, night exposure, lens
choices, or car framing into unrelated scenes. Transfer the decision quality,
not the specific visual style. When a criterion is irrelevant (for example,
no face is present), apply the corresponding quality standard to the actual
primary information.

This is a minimum **design target**, not a guarantee of generated video
quality. Actual footage must be inspected before claiming a dynamic pass.

## Specialist references: load only when triggered

The engine is the entry point. Do not reread the entire knowledge base for
every shot.

| Trigger / question | Load |
|---|---|
| camera position, shot size, lens perspective, optical result, movement, focus | `05_CINEMATOGRAPHY_AND_OPTICS.md` |
| material response, contact, inertia, physical behaviour | `06_MATERIALS_AND_PHYSICAL_REALISM.md` |
| shot-to-shot geography, eyelines, props, incoming/outgoing state | `08_VISUAL_CONTINUITY.md` |
| prompt structure, first frame, shot format, reference mapping | `09_VIDEO_PROMPT_ENGINEERING.md` |
| defect diagnosis and minimal repair | `12_QUALITY_ASSURANCE_AND_REPAIR.md` |
| camera/blocking/focus/light/exposure integration | `17_CAMERA_LIGHTING_INTEGRATION.md` |
| target-model capabilities, reference behaviour, model wording | `18_MODEL_ADAPTATION.md` |
| independent-agent transfer and benchmark | `19_GENERATION_BENCHMARK.md` |
| night-vehicle dialogue quality reference | `16_CINEMATOGRAPHY_CASEBOOK_NIGHT_RIDE.md` and `examples/night_car_visual_design_case.md` |

Use `15_VISUAL_DECISION_ENGINE.md` as the general information-first
foundation. Reference 37 is the video-specific execution algorithm; it does
not replace specialist references.

## Required compact output

For each sequence and shot, provide only what is relevant:

1. **Coverage choice:** single take or controlled multi-shot, with a brief
   reason (sequence level).
2. **Audience information / shot job.**
3. **Opening frame and spatial anchor:** who/what is visible and the few
   relationships that must be correct.
4. **Approved movement and camera decision:** start, action/path, critical
   event if any, end; one dominant camera task.
5. **Triggered responses:** optical result, focus, lighting/exposure,
   physical, motion, and audio only where applicable.
6. **Incoming/outgoing state and model risk:** include only when continuity
   or model behaviour makes it relevant.
7. **One copy-ready prompt per shot.**

Do not output a long catalogue of every possible lens, move, effect, or camera
body. Do not expose private chain-of-thought. Show selected decisions and
concise reasons, not every rejected alternative.

## Dynamic quality status

CVS 1.3.2 establishes an integrated dynamic decision specification. It has
not yet passed real-world video-production evaluation. Track separately:
- decision specification documented;
- independent prompt-design assessment;
- single-clip footage assessment;
- repeated-scene reliability;
- cross-scene and cross-model transfer.

Never label dynamic video quality as passed based only on this document.

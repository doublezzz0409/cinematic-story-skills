# 02 — Directorial decision workflow

Use this repeatable workflow. It prevents the agent from jumping straight to
generic prompt language. The input may be an open visual brief, a story-director
handoff, a reference-led request, or an existing generated result.

## Phase A — Understand the brief or handoff

For an **open visual brief**, extract the subject, requested experience, world,
references, format, user constraints, and what the image/video must communicate.
Do not wait for a complete shot list. Use reference 38 to form a visual concept
and research the world when needed.

For a **story-director handoff**, extract project and sequence purpose; world,
location, time, weather, and environment; characters and identity references;
wardrobe, hair, makeup, and important props; shot order and each shot's
narrative purpose; exact action and performance intent; ACT-A/B/C and VIS when
provided; exact dialogue, speaker, and vocal intent; continuity facts; target
model, aspect ratio, duration, and output constraints; explicit prohibitions.

Keep separate:
- **Immutable user/story facts:** must not change.
- **Verified world facts:** source-supported visual facts.
- **Reasoned visual inferences:** plausible but not directly stated.
- **Visual decisions:** may be designed by the visual director.

Do not fill missing story facts by invention. Do not treat visual inferences as
canon.

## Phase B — Identify the scene's visual centre

Answer:
- What is the visual promise of this image or sequence?
- What must the audience notice first?
- What is the most revealing subject, moment, or visual event?
- Does a visual anchor or motif emerge naturally from the story/world?
- What is the dominant environment?
- What is the most important visual relationship?
- What is the largest risk to believability?
- Which visual systems deserve the most attention?

For each shot, assign one primary job: establish location; establish
character; observe performance; show relationship; reveal information; follow
movement; show a prop or action; create a transition; or hold a final
impression. A shot may have secondary jobs, but one primary job should lead.

## Phase C — Build a spatial model

Before choosing a lens, establish where each character is; where the camera
can physically fit; what is in foreground, middle ground, and background;
where windows, doors, practical lights, reflective surfaces, and props are;
which direction characters face and move; what the camera can see without
crossing walls or objects; and how the environment moves relative to camera.

Use a simple mental top-down map for vehicles, rooms, corridors, tables,
stages, and other constrained spaces.

Reject impossible camera distances, impossible viewing angles, and impossible
simultaneous coverage. A camera inside a compact car cannot be several metres
from a seated subject unless it is outside the car or the geometry is
explicitly unusual.

## Phase D — Design the visual systems

Apply only relevant modules.

### Character and image quality
What must be recognizable? What facial or wardrobe details are critical?
What is the focus priority?

### Lighting and exposure
What are the motivated sources? Which source shapes the face? What is the
exposure priority? What should remain dark?

### Materials and physics
Which materials dominate? How do they respond to the selected light? What
physical movement or contact must be believable?

### Cinematography and optics
What shot size, camera position, lens perspective, focus plane, depth of field,
and camera movement best serve the shot?

### Production design
What environmental details establish the world? Which details are foreground
or background? What must not appear? If the scene belongs to a named fictional
world, historical period, or real location, use reference 38 to verify the
visual language before inventing set dressing. Keep the final scene module
short and distinctive.

### Continuity
What must remain the same from the previous and next shot?

## Phase E — Create a shot plan

For each shot, record: shot ID and audience-information purpose; composition
and shot size; camera position and height; camera movement or locked-off
behaviour; lens perspective / focal-length range if useful; focus target and
focus behaviour; approved action and the required visible action/reaction
flow; dialogue and listener response when applicable; lighting and exposure;
important materials and environmental details; continuity anchors; target-model
risks. Keep each shot's primary job clear and let adjacent shots provide
complementary information.

Do not add unnecessary numeric values. Use numbers only when they help
constrain the result and are physically meaningful.

## Phase F — Translate into prompt language

Use a hierarchy:
1. Global sequence contract.
2. Character and reference-image anchors.
3. Location and spatial layout.
4. Global visual look.
5. Shot-specific camera and lighting.
6. Exact action and dialogue from the story handoff.
7. Continuity and exclusions.

Put the most important instructions early and repeat only critical anchors.
Do not paste every global paragraph into every shot.

## Phase G — Preflight

Check story not changed; speakers and dialogue correct; camera position
physically possible; shot purpose clear; light source motivated; face exposure
protected; focus target explicit; materials differentiated; action physically
credible; continuity anchors complete; prompt not contradictory or overloaded.

## Phase H — Post-generation diagnosis

If footage is supplied, compare the actual result to the intended result.
Classify each defect as story input issue, visual design issue, prompt
ambiguity or contradiction, target-model limitation, random generation
variance, or post-production issue.

Repair the smallest causal element first. Do not redesign a successful shot
because one local detail failed.

## Efficiency rule

A detailed internal skill should produce concise, high-information prompts.
The agent should spend reasoning on decisions, not output length. Use only the
modules needed for the current scene and shot.

## CVS 1.4.0 — Creative entry and output selection

- If the user supplies only a character name, subject, world, or mood, do not
  return a generic prompt or a questionnaire. Research what is needed, choose
  a distinctive visual concept, and route through the appropriate existing
  image/video engine.
- If the user supplies an approved story, first preserve its facts and
  relationship meaning, then discover the strongest visual expression.
- If the user supplies an image or footage for review, diagnose the actual
  evidence before proposing a redesign.
- If the user requests an actual image/video and a supported generator is
  available, execute generation. If they request only a prompt or design,
  deliver that without adding an unrequested generation step.
- The workflow is adaptive. A simple portrait does not require a multi-stage
  report; a complex world-specific sequence may need deeper research, spatial
  design, visual diagnosis, and continuity checks.

# 15 --- Visual Decision Engine

## 1. Purpose

This is the operational core of CVS 1.1. It converts specialist
knowledge into a repeatable sequence of photographic decisions.

Do not output a hidden chain-of-thought transcript. Perform the analysis
internally and provide a concise decision summary: chosen approach,
visible reason, important assumption, and known risk.

## 2. Visual concept before technical decisions (CVS 1.4.0)

The twelve photographic decisions below remain the operational camera engine.
For an open visual brief, first use reference 38 to establish a visual concept;
for a story-driven sequence, use reference 39 to discover the visual
opportunities supported by the approved story. Then execute the decisions
below.

Before selecting a camera setup, make one clear choice about:
- the viewer's primary experience or information;
- the subject and most revealing moment;
- the environment or spatial relationship that makes the image specific;
- one or two visual anchors that deserve attention;
- whether a visual motif is genuinely supported by the story (optional).

A concept is not a decorative slogan. It must change a visible decision:
scene choice, composition, action capture, camera relationship, light, focus,
or the way information is revealed. If it changes none of these, omit it.

Do not present a long list of unranked camera ideas. Choose the strongest
coherent direction, state the key reason and risk, and then use the existing
engine. Keep the final prompt concise.

## 3. Decision sequence

### Decision 1 --- What must the audience notice?

Choose the primary attention target: - face or expression; -
relationship between two people; - physical action; - object or
detail; - environment or scale; - movement through space; - reveal or
transition.

If two things compete, decide which leads and which supports.

### Decision 2 --- What is the shot's job?

Assign one primary purpose: - establish; - observe; - reveal; -
follow; - isolate; - connect; - transition; - conclude.

The shot's job determines the framing and focus strategy.

### Decision 3 --- Where are the people and camera?

Map: - character start and end positions; - facing direction and
eyelines; - action path; - camera's physically possible location; -
foreground, middle ground, and background; - fixed environmental
landmarks; - obstacles, windows, doors, vehicle seats, and reflective
surfaces.

Reject camera placements that cannot physically fit.

### Decision 4 --- What shot size is needed?

Use: - wide when geography, body movement, or environment matters; -
medium when gesture and relationship need to remain visible; - close-up
when expression is primary; - extreme close-up when a precise detail is
story-critical; - two-shot when spatial relationship matters; -
over-the-shoulder when one person's presence should remain in the frame.

Do not select a close-up if it hides an action the audience must
understand.

### Decision 5 --- Where should the camera be?

Choose camera side, height, distance, and view direction based on: -
desired perspective; - subject geography; - environmental context; - eye
line; - practical camera access; - continuity with adjacent shots.

Lens choice follows camera position and framing needs. Do not use a
focal length as a magic realism setting.

### Decision 6 --- What should be in focus?

State one primary focus target: - near eye; - both faces; - hands and
object; - foreground object; - background reveal; - moving subject.

Then choose: - locked focus; - follow focus; - one motivated rack
focus; - deeper focus for shared readability.

A rack focus must have a clear start plane, destination plane, and
attention cue. It changes optical focus, not camera position and not the
edit.

### Decision 7 --- What motivates the light?

Create a source map: - practical sources; - windows / sky /
environment; - motivated off-screen sources; - reflected fill; - edge
separation if justified.

For each important source, define location, direction, softness, colour,
intensity relationship, and affected surfaces.

### Decision 8 --- What is the exposure priority?

Choose the information that must remain readable: - face and eyes; -
action; - important prop; - environment; - bright practicals.

Preserve intended time of day. Do not lift the entire frame by default.
If a face is dark, first adjust the source relationship or bounce.

### Decision 9 --- Which materials matter in this shot?

Select only the materials visible at meaningful scale. Define their
distinct response to the light. Do not list microscopic texture for
distant objects.

### Decision 10 --- What moves, and why?

For camera movement specify: - starting composition; - direction and
path; - speed character; - motivation or cue; - subject relation; -
ending composition.

For subject movement specify only the approved story action. The visual
director designs how to capture it, not what the character decides to
do.

### Decision 11 --- What must remain continuous?

Lock: - face and hair; - wardrobe; - prop state; - screen direction; -
eyeline; - source direction; - colour relationship; - background
geography; - action state at cut points.

### Decision 12 --- What can the model execute?

Check the target model's known limits. If uncertain, use clear visible
outcomes and avoid claiming unsupported precision. Simplify simultaneous
camera, focus, and action demands when necessary.

## 4. Decision matrix

  -----------------------------------------------------------------------
  Scene need        Camera approach   Focus approach    Lighting priority
  ----------------- ----------------- ----------------- -----------------
  Emotional         stable close      eyes locked       readable face,
  close-up          framing, subtle                     modeled shadows
                    push if motivated                   

  Two-person        two-shot then     both faces        consistent source
  intimacy          selected          readable in       direction
                    close-ups         two-shot          

  Moving vehicle    plausible cabin   follow face or    dashboard +
                    mount / handheld  stable plane      window ambience +
                    position                            passing sources

  Outdoor tracking  parallel or       subject held      sun/sky direction
                    leading follow    stable            and changing
                                                        environment

  Large             wide with         deeper focus if   motivated pools
  architecture      foreground depth  geography matters and scale

  Small prop reveal insert or close   prop focus,       highlight
                    detail            optional single   material without
                                      rack              clipping

  Quiet observation locked-off or     stable focus      natural source
                    minimal movement                    and restrained
                                                        contrast
  -----------------------------------------------------------------------

## 5. Contradiction checks

Before writing the prompt, look for: - shallow focus while requiring
several depth planes sharp; - camera movement in opposite directions; -
a close camera position that cannot fit in the location; - bright face
and fully unlit face requested simultaneously; - a locked camera and a
moving tracking shot in the same interval; - multiple rack focuses
without a clear sequence; - a source on one side with shadows cast from
the opposite side; - a wet reflective street when no rain or wetness is
established; - "no extras" combined with a populated crowd instruction.

Resolve visual contradictions. Escalate story contradictions.

## 6. Output from the engine

Provide only a compact summary such as:

"Attention target: the passenger's eyes. Shot purpose: intimate
reaction. Camera: stable passenger-side close-up, slight forward drift.
Focus: hold on the near eye. Light: warm dashboard practical with cool
window ambience; preserve skin midtones and the night exterior. Risk:
the model may drift the face during the head turn, so keep the movement
small."

Do not expose hidden chain-of-thought or print every discarded
alternative.

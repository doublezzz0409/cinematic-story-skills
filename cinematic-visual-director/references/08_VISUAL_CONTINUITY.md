# 08 — Visual continuity standard

## 1. Objective

Maintain the illusion that all shots belong to the same scene, characters,
time, and physical world.

Continuity has two related domains: story continuity (what happened and why)
and visual continuity (what the audience sees and where it is). The story
director owns story continuity. The visual director owns visual continuity
and flags conflicts.

## 2. Character continuity bible

For each character record reference-image ID or filename; identity anchors;
hairstyle and colour; wardrobe and accessories; makeup and visible condition;
body proportions and posture anchors; permitted changes; prohibited changes.

Do not use a generic "same character" instruction alone. State the visible
features that matter.

## 3. Wardrobe and prop continuity

Track clothing layers, buttons, ties, jewellery, pins, belts, shoes, hair
accessories, props and their owner, which hand holds each prop, prop state and
orientation, and when an item enters or leaves the frame. A prop's position
must follow the approved action. Do not teleport it between shots.

## 4. Spatial continuity

For each location establish character positions, camera side, screen
direction, eyelines, doors and windows, furniture and fixed landmarks, travel
direction, and axis of action. For dialogue, maintain the 180-degree
relationship unless a motivated crossing is deliberately designed and clearly
shown.

## 5. Lighting continuity

Track time of day, dominant source direction, colour relationship, shadow
direction, practical source positions, exposure level, weather, and ambient
conditions. Lighting may change when a character moves or a motivated source
changes, but it must not jump randomly between adjacent shots.

## 6. Colour continuity

Maintain skin tone, wardrobe colour, environmental palette, highlight/shadow
relationship, saturation level, contrast, and black level. A close-up should
not unexpectedly turn a green dress blue or a warm interior cool unless the
scene motivates the change.

## 7. Action-state continuity

Track the state at shot boundaries: before action, action in progress, after
action, object position, gaze direction, hand position, body orientation, and
expression state. A shot ending with a raised wand must hand off a compatible
arm and wand position unless the edit intentionally changes time or angle.

## 8. Shot-boundary handoff

For each shot, define only the relevant **incoming state** and **outgoing
state**. In a multi-shot sequence, the next shot inherits the previous shot's
outgoing physical state unless an intentional time jump, action reset, or
spatial discontinuity is approved.

A handoff may need:
- character position and seating;
- body orientation and gaze target (recorded separately);
- hand position and prop ownership/state/orientation;
- action phase (not started / in progress / completed);
- vehicle or moving-object state and travel direction;
- screen direction, camera side, and action axis;
- fixed landmarks and relative spatial relationships;
- lighting direction, practical-source state, and time/weather continuity.

A new camera angle may change composition. It must not accidentally reset the
physical scene. Do not require identical framing across a cut; require
compatible geography and action state. If the edit intentionally crosses the
axis, changes time, or skips action, identify that editorial choice explicitly.

| Shot | Incoming state | Approved change | Outgoing state | Next-shot handoff |
|---|---|---|---|---|
| A | | | | |
| B | must match A unless intentional change | | | |

Do not fill every field for every shot. Record only what is needed to prevent
a meaningful continuity failure.

## 9. Continuity matrix

| Anchor | Shot 1 | Shot 2 | Shot 3 | Risk |
|---|---|---|---|---|
| Character identity | same | same | same | face drift |
| Wardrobe | fixed | fixed | fixed | costume change |
| Screen position / axis | established | compatible | compatible | axis error |
| Body orientation / gaze | outgoing state | inherited or motivated change | preserved | eyeline reversal |
| Prop / hand | state at end | compatible incoming state | follows action | prop teleport |
| Light direction | source A | source A or motivated change | coherent | light jump |
| Background geography | location X | same space / route | coherent | geography reset |
| Action phase | in progress | continues / intentional cut | resolved | action jump |

## 10. Continuity QA

Check faces and hair; wardrobe and accessories; prop ownership and hand;
seating and body position; body orientation separately from eyeline; screen
direction and camera axis; fixed landmarks and relative geography; source
direction and colour; vehicle/object state; and action state at every cut.
Inspect the actual first visible frame of each shot and the outgoing/incoming
boundary, not just a representative middle frame.

## 11. When continuity conflicts with model capability

If the model cannot preserve identity across complex angle changes, simplify
the angle changes; strengthen scoped reference-image mapping; use fewer
simultaneous actions; reduce unnecessary lighting changes; generate shots
separately if the workflow allows; and use post-production matching where
appropriate. Use a prior clip's final frame only when the user intends direct
continuation and the target model supports that workflow. Do not promise
perfect continuity from text alone.

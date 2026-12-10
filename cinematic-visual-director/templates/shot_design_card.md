# SHOT DESIGN CARD

> Use for each shot. For static images, omit the dynamic-only sections.
> For video, make decisions in the order defined by `references/37_DYNAMIC_SHOT_DECISION_ENGINE.md`.
> Do not force every field: include only information that affects this shot.

## Shot identity

- Shot ID:
- Narrative purpose:
- Primary audience attention:
- Secondary information that must remain readable:

## Dynamic decision summary (video only)

- Primary shot job:
- Story-approved movement (start → action/path → critical event → end):
- Dominant camera-to-subject relationship:
- Why this camera task serves the audience information:
- Complexity risk / smallest simplification if needed:

## Temporal state map (video only; no timecodes unless requested)

Record only meaningful changes. Omit unused states. Each row states what changed since the previous state.

| State | Subject / action | Camera / composition | Focus / light / physical response |
|---|---|---|---|
| S0 — Start | | | |
| S1 — Change | | | |
| S2 — Critical moment | | | |
| S3 — End | | | |

## Triggered visual responses (video only)

Only include a response when a real trigger exists.

- Focus: hold / follow focus / one motivated rack / deeper focus; trigger:
- Lighting: fixed source map; movement-caused change, if any:
- Physics: relevant inertia / contact / clothing / hair / vehicle response:
- Motion rendering: relevant parallax / blur / camera micro-movement:
- Untriggered systems that remain stable:

## Blocking and geography

- Character start position:
- Character path / action:
- Character end position:
- Camera physical position:
- Screen direction / axis:
- Foreground / middle / background:

## Camera

- Shot size:
- Camera height / side:
- Lens perspective:
- Movement start:
- Movement path / direction:
- Movement speed / quality:
- Subject relationship (lead / follow / parallel / observe / mounted / other):
- Movement end:

## Focus

- Primary focus target:
- Starting focus plane:
- Destination focus plane, if rack focus:
- Focus cue:
- Required depth of field:
- Why focus changes or remains stable:

## Lighting

- Key source:
- Fill / bounce:
- Practical / environmental sources:
- Direction and softness:
- Face exposure priority:
- Background exposure:
- Dynamic light changes and their physical trigger:

## Materials and physical behavior

- Critical materials:
- Contact / compression:
- Reflections / shadow:
- Motion / inertia:
- Only the physical responses visible at this shot scale:

## Continuity

- Identity:
- Wardrobe:
- Props:
- Light direction:
- Screen direction / eyeline:
- Action state at end:
- Required match to previous / next shot:

## Model risk

- Target model / version:
- Known or suspected limitation:
- Unsupported controls to avoid claiming:
- Likely failure:
- Simplification if needed:

## Final prompt preflight

- [ ] One primary audience-information target and shot job.
- [ ] Story-approved action is unchanged.
- [ ] One dominant, physically plausible camera task.
- [ ] Focus strategy is triggered by distance or attention, not decoration.
- [ ] Lighting changes have a physical source or movement trigger.
- [ ] Physics and motion rendering are included only when relevant.
- [ ] Start and end states are coherent.
- [ ] Prompt is concise, self-contained, and model-aware.

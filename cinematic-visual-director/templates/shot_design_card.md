# SHOT DESIGN CARD

> Use for each shot. For static images, omit dynamic-only sections.
> For video, follow `references/37_DYNAMIC_SHOT_DECISION_ENGINE.md`.
> This is a decision aid, not a form that must be fully completed. Include
> only fields that materially affect the shot.

## Sequence-level coverage (video only; decide once per sequence)

- Coverage: single continuous take / controlled multi-shot
- Why this is the minimum coverage that serves audience information:
- Approved shot order (if multi-shot):
- Target model's multi-shot / separate-clip support, if known:

## Shot identity

- Shot ID:
- Narrative purpose:
- Primary audience information:
- Secondary information that must remain readable:

## Opening frame and spatial anchor (video only; selective)

- First visible frame: who/what is already visible?
- Subject screen positions / physical relationships:
- Fixed landmarks and foreground/middle/background:
- Camera side / action axis:
- Body orientation:
- Gaze target (separate from body orientation):
- Relevant hand / prop / vehicle state:
- Intentional empty opening, if any:

## Story behaviour contract (only when supplied / consequential)

- ACT-A | Required story behaviour and result:
- ACT-B | Semantic invariants to preserve:
- ACT-C | Micro-performance space within A/B:
- Semantic change that would require story approval:

## Approved movement

- Starting state:
- Approved action / path / direction:
- Critical event or contact, if any:
- Ending state:
- Distinguish subject / environment / camera movement:

## VIS — Camera and optical intent

- Primary shot job:
- Dominant camera-to-subject relationship:
- Camera physical position / height:
- Starting and ending composition:
- One dominant camera task and path:
- Photographic intent:
- Observable result (subject scale, perspective, depth, background relation):
- Model-executable wording:
- Lens / optical parameters only if useful and supported:

## Focus

- Primary focus target:
- Hold / follow focus / rack focus / deeper focus:
- Trigger and focus planes, if a transition is needed:
- Why focus changes or remains stable:

## Lighting and exposure

- Source map (location, direction, quality, colour relationship):
- Primary exposure target:
- Secondary information to protect:
- Permitted falloff:
- Movement-caused lighting changes, if any:

## Physical and motion responses (only when triggered)

- Contact / compression / inertia:
- Hair / clothing / vehicle response:
- Reflection / shadow / parallax:
- Motion blur / camera micro-movement:
- Untriggered systems that remain stable:

## Dialogue and audio (only when applicable)

- Exact supplied line and language:
- Speaker:
- Listener / approved listening reaction:
- Mouth movement / lip-sync requirement:
- Ambience and effects:
- Target-model audio capability / uncertainty:

## Reference scope (when references are supplied)

| Reference | Assigned authority | Explicitly out of scope |
|---|---|---|
| | | |

- Conflict on the same attribute? If yes, explicit priority or director decision:

## Shot-boundary handoff (multi-shot or continuation only)

- Incoming state:
- Outgoing state:
- Next shot must inherit:
- Intentional discontinuity, if approved:

## Model risk and complexity gate

- Target model / version:
- Known, unknown, or unsupported controls:
- Main execution risk:
- Smallest simplification if needed:

## Final prompt preflight

- [ ] Coverage serves audience information; no unnecessary cut or forced long take.
- [ ] First visible frame matches the approved starting state.
- [ ] Spatial anchors, body orientation, gaze, and props are correct where relevant.
- [ ] Reference scopes are explicit and non-conflicting.
- [ ] One dominant, physically plausible camera task.
- [ ] Optical intent is expressed as observable image results.
- [ ] Focus and lighting changes have real triggers.
- [ ] Exposure priority protects the required audience information.
- [ ] Audio is exact and conditional, when applicable.
- [ ] Shot-boundary state is compatible or intentional.
- [ ] Prompt is concise, self-contained, and model-aware.

# 21 — Environment-first static decision engine

## Objective
The environment is a primary subject, not portrait bokeh. Make a world that can be inspected: clear spatial relationships, meaningful architecture or landform, material separation, coherent light and shadow, believable scale and atmosphere. Preserve the accepted natural photographic quality of V3.1. A beautiful but geographically wrong or physically incoherent scene is not a pass when accuracy matters.

## Transfer from the character method
The earlier character-first sequence chose identity → attention → camera → focus → light → materials → integration → QA. Reuse that sequence at environmental scale: location identity → spatial anchor → camera position → depth coverage → illumination map → material scale → atmosphere → QA. Do not transplant portrait framing, near-eye focus, beauty light or shallow depth of field onto an environmental establishing shot. Do not replace good portrait quality with globally sharper processing.

## Mandatory decision sequence (observable decisions, not a reasoning transcript)
**D1 — Intent and identity.** Identify the setting and what must make it recognizable. Separate explicit facts, references, inferred visual choices and optional decoration. If an exact real place, period or canon location is required, use user references or reliable research when accessible; never assert geographic accuracy without verification. An imagined location is labelled as such outside the prompt. No gratuitous world-building changes.

**D2 — Primary anchor.** Choose one environmental anchor (castle mass, skyline, coastline arc, aquarium volume, giant creature relative to buildings) plus at most a few secondary anchors. Choose the visible emotion: awe by relative scale and framing, tranquillity by openness and gentle tonal transitions, threat by obstruction and scale, summer vitality by direct sun and clear colour. Avoid adding spectacle that changes the scene.

**D3 — Spatial skeleton.** Before texture, establish ground plane or waterline, horizon, major volumes, adjacency, entrances, terrain and scale. Give foreground, middle distance and distance distinct functions where appropriate; a minimal seascape need not contain an artificial foreground object. Select only structures necessary for recognition. See 22.

**D4 — Camera placement.** Choose an actual vantage point, height, viewing direction and framing. Decide whether the scene needs expanded perspective, normal perspective or distant compression. Camera position determines perspective; focal length sets field of view for a given format. Describe the observable geometry rather than pretending a text prompt sets exact optics. Keep scale references consistent.

**D5 — Depth and legibility.** Define the primary focus region and the far/near regions that must be readable. Choose deep, moderate or selective depth based on the task. Avoid portrait bokeh by default for establishing images, but permit physically plausible near-edge softness and distance attenuation. See 23.

**D6 — Illumination and tonal budget.** Locate sources, assign their direction, relative strength, softness and spatial influence. Protect meaningful highlights and meaningful shadow detail simultaneously without flattening time of day. Decide how surfaces reflect and how the atmosphere transmits/scatters light. See 24.

**D7 — Material and detail allocation.** Select the most important material classes; describe structure before microtexture and actual optical response instead of generic detail. Distinguish foreground texture, midground object edges and distant silhouettes. Suppress synthetic noise, false detail and repeating textures through positive specifications, not global sharpening. See 25.

**D8 — Atmospheric integration.** Assign the air or water a medium, density, location and reason. Maintain visible structure through clear regions; distance contrast decreases naturally. Do not cover weaknesses with uniform fog, rain, grain or bloom. See 26.

**D9 — Prompt and check.** Produce one coherent still prompt with no contradictory instruction. Lead with scene identity, vantage, environmental anchor and depth; then light and tonal relationships, surface behaviour, atmosphere and high-risk exclusions. Use the template as a decision aid, not a requirement to print every field. Perform the QA in 27 before delivery.

## Decision table
| Task | Vantage and framing | Required readable content | Main risk |
|---|---|---|---|
| Monumental architecture | ground or elevated vantage with scale anchor; rectilinear perspective | building mass, towers, bridge connections, terrain | melted or disconnected geometry |
| City disaster | street-level or elevated view with foreground evidence and skyline | street layout, building structure, scale of threat | noise disguised as debris, uniform fog |
| Sunny coast | shore-level or overlook, horizon and coastline | sand/water boundary, vegetation, cloud volume | clipped whites, synthetic saturation, fake waves |
| Aquarium | visitor-side vantage, window/tank geometry and depth | people if allowed, large animals and acrylic structure, tank vs hall | murky background, false reflections, impossible scale |
| Night city | plausible street viewpoint, landmarks and street axis | readable urban volumes and selected signs | neon soup, clipped light, fake period |
| Small interior | corner/doorway or normal eye level, actual room geometry | furniture, door and window connections | wide-angle distortion or impossible layout |

## Efficiency and overrides
Do not output a long report when user wants an image or a prompt. Use the decision card for repeatable planning, then compress to concrete prose. Keep exact user constraints over scene defaults. If model limits make all detail impossible, prioritize anchor geometry, tonal separation and material legibility; suggest a higher supported output resolution or different composition only if appropriate. Do not assume a renderer exposes optical controls, seeds or denoise controls.

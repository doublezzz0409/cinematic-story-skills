# 27 — Environment static QA and targeted repair

## Before generation (required)
Check user locks, location identity, people permission, dominant anchor, vantage, spatial skeleton, depth coverage, source map, tonal allocation, material scale and medium. Remove conflicting instructions. A prompt-only pass means design is coherent, not that the image passes. Use template `environment_decision_record.md` internally; deliver only the requested artifact.

## After generation
Inspect the original image, not just its thumbnail if available. First view the whole composition; then inspect near, middle and far regions at native resolution. Record visible evidence and location in the image. Never infer measured sensor dynamic range, true aperture, or an exact model-internal cause from a rendered image. If no image supplied, mark footage/image evaluation not performed.

Score 0–4 using the existing CVS 1.1 benchmark scale: 0 unusable, 1 major failure, 2 partial/inconsistent, 3 good with minor defects, 4 strong and coherent. N/A only for genuinely inapplicable categories. Record 8 environment categories plus portrait regression where applicable:

| Criterion | Evidence expected |
|---|---|
| Identity / world fidelity | key location, period, design and constraints recognizable; verified if exact fidelity requested |
| Spatial geometry and scale | coherent perspective, support, terrain, object proportions |
| Composition and depth | clear anchor, readable spatial layers, appropriate framing |
| Focus and detail fidelity | adequate detail at intended planes, no destructive smearing or fake texture |
| Lighting and tonal range | motivated illumination, relevant highlight and shadow separation, no unjustified grade |
| Materials and physical response | identifiable materials, plausible reflections, contacts, surface texture scale |
| Atmosphere and optics | plausible visibility gradients and transmission; no artificial veil or halo |
| Technical artifacts | no major broken edges, duplicated structures, invented readable text, oversharpening or compression defects |
| Portrait regression (if present) | identity, natural skin, eyes and approved lighting maintained at appropriate image scale |

Proposed internal release criterion (not industry certification): each applicable core environment category ≥3, no critical failure, and no new major portrait defect. A previously accepted style is not proof every generation passes. Minor deviations in decorative detail are not blockers. User decides final acceptance. Critical gates include prohibited people, wrong key location when exact fidelity is required, major impossible geometry, unreadable primary anchor, destructive highlight/shadow loss, significant texture collapse, or identity failure on a required person. A critical failure cannot be averaged away.

## Diagnose and repair
| Observed symptom | Candidate cause (not proven) | Minimal repair |
|---|---|---|
| Main building soft, shapes coherent | depth/focus mismatch | specify sharp primary structure and adequate depth, keep atmosphere |
| Main building smeared or windows merge | model/detail overload or weak geometry anchor | reduce redundant detail, anchor facade rhythm/edges and material scale |
| Distant trees look like noise | excessive microtexture or limited resolution | use coherent canopy groups, distance-appropriate texture; inspect original |
| Geometry bends or repeats | vantage or ambiguous structure | fix one spatial relationship before texture |
| Night too dark | source hierarchy or tonal allocation | local bounce / sky fill on primary structure, preserve dark recesses |
| White cloud or sand loses texture | highlight handling | protect meaningful highlight gradients, preserve shadow contrast |
| Fog conceals main anchor | atmosphere density/placement | localize haze and leave a clearer sightline |
| Glass reflections incorrect | material/transmission mismatch | specify transparent medium and physically located reflections |
| Environment improved but face degraded | priority overcorrection | protect portrait anchors and natural sharpness, adjust depth/composition only |

Do not rewrite the whole prompt if a local fix can solve it. If edit controls are available, repair only the affected region or variable. If regenerating, explicitly preserve the approved identity, composition, source direction, grade and unchanged environment elements. Record risk that text alone cannot lock every pixel. Avoid claiming controlled repair without observing the next result.

## Transfer benchmark
Use same input, reference images, model/version, aspect ratio, resolution, settings and seed when exposed. Compare baseline and new method under the same conditions; if random sampling is unavoidable, use several outputs per condition (e.g. 3–5) and report all outcomes, not only best samples. Score blind where practical. Separate prompt-only, actual image, user acceptance and cross-agent portability. Include a character-first regression test and environment cases: aquarium, large architecture at night, complex night city, high-contrast natural daylight. User-approved source images are visual anchors, not proof of causal attribution. See 28 and `templates/environment_qa_scorecard.md`.

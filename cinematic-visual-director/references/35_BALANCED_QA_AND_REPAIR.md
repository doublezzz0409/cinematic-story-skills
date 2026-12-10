# 35 — Balanced-mode quality assurance and repair

## Status

This is the experimental QA protocol for balanced static images. It evaluates the actual generated image, not the prompt's apparent sophistication. It does not certify cross-model portability.

## 1. Inspect at the intended viewing scale

Inspect:
1. the full image for audience information and composition;
2. the person at native resolution for identity, anatomy, skin, hair, and wardrobe;
3. the environment at native resolution for geometry, depth, materials, and detail;
4. the person-environment boundary for lighting, perspective, occlusion, reflections, and contact.

Do not judge only from a thumbnail. Do not infer sensor dynamic range, true aperture, or exact model-internal causes from a rendered image.

## 2. Score three pillars independently

Use the CVS 0–4 scale:
- 0: absent / unusable;
- 1: major failure;
- 2: partial / inconsistent;
- 3: good with minor defects;
- 4: strong and coherent.

### A. Portrait pillar

| Criterion | Evidence |
|---|---|
| Identity | reference identity and distinctive anchors retained |
| Facial anatomy | natural human proportions, no unintended anime/doll/CG structure |
| Skin | natural texture and tonal variation, no wax/plastic smoothing |
| Eyes and hair | correct gaze, eye detail, natural hair structure |
| Wardrobe | design, fit, seams, folds, material remain credible |
| Portrait light | face readable, dimensional, highlights and shadows natural |
| Scale adequacy | enough image area for the required identity and expression |

### B. Environment pillar

| Criterion | Evidence |
|---|---|
| Location / world identity | required place or world cues are recognizable |
| Geometry and scale | coherent perspective, adjacency, support, proportions |
| Composition and depth | foreground/midground/background serve the scene |
| Focus and detail | important environmental planes readable without fake sharpening |
| Lighting and tonal range | motivated sources, protected highlights and shadows |
| Materials | surfaces have distinct and plausible optical behavior |
| Atmosphere | depth and visibility are credible, not obscured by generic effects |
| Technical integrity | no major melted geometry, repetition, noise, or broken edges |

### C. Integration pillar

| Criterion | Evidence |
|---|---|
| Camera coherence | one physically plausible camera and perspective |
| Focus coherence | one feasible focus/depth strategy |
| Shared illumination | person and environment respond to the same motivated sources |
| Exposure coherence | skin and environmental highlights/shadows coexist naturally |
| Spatial integration | scale, occlusion, contact, reflections, and atmosphere agree |
| Information delivery | viewer receives both required person and environment information |
| Story fidelity | approved action, gaze, pose, wardrobe, and emotional intent are unchanged |

## 3. Hard gates: no averaging away failure

Balanced mode passes only if:

- no critical identity or anatomy failure exists;
- portrait quality meets the accepted character-first baseline at the actual image scale;
- environment quality meets the accepted environment-first baseline for the required anchors and depth;
- no major camera, lighting, exposure, or spatial contradiction exists;
- both person and environment carry their required audience information;
- approved story action and performance intent are preserved.

Do not average a weak portrait score with a strong environment score. Do not average a weak environment score with a strong portrait score. If either pillar fails a critical requirement, the balanced image fails.

Suggested internal gate: all applicable core criteria should score at least 3, with no critical failure. This is an internal project threshold, not an industry certification. The overall director retains final acceptance.

## 4. Defect diagnosis

| Observed defect | Likely design area | Minimal repair |
|---|---|---|
| Person becomes anime-like or CG | portrait contract / model interpretation | strengthen live-action anatomy and identity anchors; remove stylized conflicting terms; preserve other elements |
| Face quality falls below portrait-first baseline | scale / reference / prompt overload / model variance | increase face pixel area or use a more suitable framing; simplify environment detail demands; reinforce portrait contract |
| Environment becomes generic or blurred | spatial anchor / depth / composition | strengthen location cues and required readable planes; adjust framing and depth |
| Person looks pasted onto background | integration / shared light / perspective | correct source direction, colour spill, contact shadow, scale, occlusion, and atmospheric depth |
| Face and background have different light directions | lighting integration | create one source map; use plausible bounce/fill only |
| Sea/window/sky clips while face is correct | exposure / tonal budget | manage contrast and source balance; protect highlights without global flattening |
| Everything looks equally sharp and synthetic | focus / detail distribution | restore natural focus hierarchy and distance-dependent detail |
| Face is too small for identity | composition / output resolution | move camera closer, enlarge subject, or use a different aspect ratio; do not promise invisible detail |
| Camera perspective distorts the face | viewpoint / lens | move camera farther back or choose a more natural perspective |
| User action or gaze changes | story fidelity | restore the exact approved action and gaze; do not "improve" performance silently |

These are candidate causes, not proven model-internal explanations. Confirm with controlled iteration where possible.

## 5. Minimal repair protocol

1. Identify whether the defect belongs to portrait, environment, integration, story fidelity, or model limitation.
2. Name the visible evidence, not an assumed internal cause.
3. Preserve all passed pillars and approved content.
4. Change one primary variable family at a time when possible.
5. Regenerate or edit only what is necessary.
6. Compare against the same criteria.
7. Record whether the repair improved the failed pillar without regressing the others.

If the target tool supports local editing or masks, use them only when the requested change is local and the tool can preserve the rest. Do not claim a localized edit if the entire image was regenerated.

## 6. Validation levels

Report the correct level:

- **Decision-logic accepted:** the user accepts the workflow or reasoning.
- **Prompt-design pass:** the compiled prompt is coherent and feasible.
- **Single-image conditional pass:** one generated image meets the defined criteria with noted limitations.
- **Repeated scene pass:** multiple outputs for the same scene consistently meet criteria.
- **Cross-scene pass:** several materially different scenes meet criteria.
- **Cross-model transfer pass:** independent agents/models reproduce the method under controlled conditions.

Do not promote one level into another. A user approving the decision logic does not automatically mean the generated image passed every quality gate.

## 7. Controlled test protocol

When testing a change:
- hold character reference, scene facts, aspect ratio, target model/version, resolution, settings, and seed constant where available;
- compare the original character-first and environment-first baselines against the balanced method;
- generate multiple samples if randomness cannot be controlled;
- score portrait, environment, and integration separately;
- report all tested samples, not only the best;
- record user acceptance separately from the assistant's assessment.

The experiment should demonstrate that balanced mode preserves both specialist baselines, not merely that the image contains both a person and a location.

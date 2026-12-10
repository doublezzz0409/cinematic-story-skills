# 34 — Balanced prompt compiler

## Purpose

Convert the three design stages into one clear, model-executable image prompt. The internal design record may be detailed. The final prompt should be concise enough for the target model to follow without losing critical information.

## 1. Compilation rule

Do not append the portrait brief, environment brief, and integration brief as three unedited blocks. Compile them into one coherent scene description.

The final prompt must describe one camera, one composition, one focus strategy, one coherent lighting system, and one shared physical space.

## 2. Recommended prompt order

1. **Scene and audience intent:** what the image depicts and what the viewer must receive.
2. **Person and identity:** identity references, natural live-action appearance, facial and wardrobe anchors.
3. **Environment identity:** exact or inspired location, spatial anchor, architecture/landscape, depth layers.
4. **Composition and camera:** viewpoint, camera height, framing, subject scale, perspective.
5. **Focus and depth:** primary focus target and required readable secondary planes.
6. **Shared lighting and exposure:** source origin, direction, quality, bounce, highlights, midtones, shadows.
7. **Materials and physical integration:** skin, hair, clothing, surfaces, contact, reflections, atmospheric depth.
8. **Approved action and performance:** use the story director's exact action and intent.
9. **Selective exclusions:** only the likely failure modes relevant to this scene.

## 3. Language principles

- Use concrete observable descriptions rather than adjective piles.
- Put identity, story action, spatial anchor, camera, focus, and light early.
- Do not repeat the same quality adjective in every paragraph.
- Avoid incompatible lens, aperture, depth-of-field, or light-direction demands.
- Avoid generic "everything ultra sharp" language.
- Avoid "perfect", "flawless", "8K", "HDR" or equipment brands as substitutes for photographic decisions.
- Use "photorealistic live-action" only when that is the requested style; do not suppress a deliberately stylized art direction.
- Negative prompts should be selective: exclude only likely failures, not an enormous catalogue of unrelated defects.
- Do not demand microscopic skin detail when the person's face occupies too few pixels.
- Do not ask a text-only prompt to preserve exact pixels or guarantee a specific outcome.

## 4. Model-aware compilation

If the target model is unknown:
- write plain, direct natural language;
- keep one dominant composition and one clear focus strategy;
- avoid overly technical numbers unless they constrain a visible result;
- express the source and its effects on surfaces;
- use concise identity anchors from references.

If the target model is known:
- follow its documented image/reference syntax and constraints;
- do not assume it supports independent negative prompts, seed control, masks, layers, or exact optical settings unless verified;
- preserve the same photographic intention when adapting syntax.

## 5. Output format

Unless the user asks otherwise, return:

### Visual decision summary
One or two sentences describing why balanced mode was selected and what information is protected.

### Copy-ready prompt
One complete prompt. No separate incompatible "portrait prompt" and "environment prompt" should be sent as simultaneous final instructions.

### Optional exclusions
Only if the target platform has a separate negative-prompt field.

### Preflight
A short checklist confirming:
- identity and action preserved;
- environment anchor included;
- camera and lens perspective compatible;
- focus and depth feasible;
- shared light and exposure coherent;
- no unintended people/props/text;
- both quality contracts represented.

Do not expose hidden chain-of-thought. A concise rationale is enough.

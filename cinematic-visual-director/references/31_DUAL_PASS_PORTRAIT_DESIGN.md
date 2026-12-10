# 31 — Dual-pass portrait design

## Purpose

Create a portrait-quality contract before solving the full person-environment composition. This pass inherits the accepted character-first standards rather than inventing a weaker "balanced portrait" style.

This is a **design pass**, not a requirement to generate a separate portrait image.

## 1. Read the story and identity handoff

Extract only approved information:

- character identity and reference-image mapping;
- identity anchors visible in the references;
- approved wardrobe, hair, makeup, accessories, and props;
- approved pose, action, expression, gaze, and performance intention;
- age presentation and any user-specified boundaries;
- required image scale and whether the face must be recognizable.

Do not invent an action, expression, relationship beat, or costume change to make the portrait more attractive.

## 2. Load the portrait quality baseline

Always consult:

- `03_IMAGE_QUALITY_STANDARD.md`
- `04_LIGHTING_AND_EXPOSURE.md`
- `05_CINEMATOGRAPHY_AND_OPTICS.md`
- `06_MATERIALS_AND_PHYSICAL_REALISM.md`
- `14_VISUAL_SIGNATURE_V31.md`
- `15_VISUAL_DECISION_ENGINE.md`

Preserve the accepted character-first image-quality standard:

### Identity and anatomy
- Preserve face shape, feature spacing, eye shape, nose, lips, jaw, complexion, and distinctive identity anchors.
- Use natural human facial proportions.
- Avoid enlarged anime eyes, doll-like symmetry, generic beauty-face substitution, and game-render facial structure when live-action realism is requested.
- Keep natural asymmetry and believable expression.
- Do not overstate microscopic details at a scale where they cannot resolve.

### Skin
- Preserve natural skin texture and tonal variation.
- Use plausible pores, fine lines, peach fuzz, and small imperfections only at an appropriate scale.
- Avoid wax, plastic, porcelain, airbrushed, or uniformly glossy skin.
- Avoid global sharpening as a substitute for real texture.

### Eyes and hair
- Keep the intended eye shape, catchlights, and gaze.
- Hair should have coherent strand groups, believable flyaways, roots, and directional light response.
- Do not render hair as a solid painted mass or a noisy halo.

### Wardrobe and materials
- Preserve the approved design and fit.
- Identify the fabric and its real optical behavior.
- Keep seams, folds, stitching, edges, and contact believable at the selected scale.

### Portrait lighting
- Define the desired facial modeling and readable tonal range.
- Preserve dimensionality without theatrical over-lighting.
- Keep catchlights plausible and consistent with the environment to be designed in pass two.
- Do not globally brighten or over-sharpen by default.

## 3. What this pass must decide

Create a concise Portrait Design Brief with:

1. Identity anchors that must survive.
2. Face and skin quality requirements.
3. Hair and wardrobe requirements.
4. Story-approved pose, expression, gaze, and action.
5. Required portrait scale and minimum face readability.
6. Preferred facial-light character and acceptable shadow detail.
7. Any identity or realism failure modes to prohibit.

## 4. What this pass must not lock prematurely

Do not finalize:

- exact camera position;
- final focal length;
- final aperture or depth of field;
- final subject placement in the complete frame;
- final key-light direction if the environment has not been designed;
- final exposure if the environment's highlight and shadow demands are unknown.

These are resolved in the integration pass. The portrait pass defines quality requirements and candidate capture needs, not an isolated studio setup that ignores the location.

## 5. Portrait Design Brief template

Use `templates/portrait_pass_brief.md`. If the scene has multiple people, create one brief per identity-critical person or a compact shared brief with separate identity anchors.

## 6. Completion test

The pass is complete when another visual director can identify what must be preserved for the person to meet the accepted portrait standard without needing to guess the character's identity, approved behavior, or wardrobe.

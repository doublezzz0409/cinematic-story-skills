# 03 — Image quality standard

## 1. Objective

Create images that look photographed rather than artificially beautified.
The goal is not maximum sharpness everywhere. The goal is credible detail,
stable identity, natural tonal structure, and a deliberate distribution of
sharpness and softness.

## 2. Character identity comes first

When reference images are supplied:
- map each reference to a named character;
- state which features are identity anchors;
- preserve face shape, eye spacing, nose, mouth, jaw, complexion, hairstyle,
  and other distinctive visible traits;
- preserve wardrobe only when the reference is intended to define wardrobe;
- do not let background, pose, or studio layout in a reference override the
  new scene;
- do not invent extra identity details that conflict with the reference.

If no reference exists, use a concise, coherent character description. Avoid
listing dozens of facial adjectives that may conflict.

## 3. Skin and face

Aim for natural skin texture at an appropriate viewing distance; subtle pores
and fine irregularities where visible; believable skin translucency and tonal
variation; natural under-eye, lip, cheek, and forehead detail; realistic eye
moisture and restrained catchlights; stable facial geometry and natural
asymmetry; expressions that remain human rather than frozen or exaggerated.

Avoid plastic or waxy skin, excessive beauty retouching, pore patterns that
look stamped or oversized, over-sharpened facial edges, fake glossy skin,
exaggerated eye size, artificial catchlights, and face reshaping between
shots.

Do not demand visible pores in a wide shot. Detail must respect shot size,
focus, lighting, and resolution.

## 4. Hair

Describe hairstyle identity, strand grouping and natural flyaways, volume and
direction, response to backlight or side light, and movement only when the
action or environment supports it. Avoid "every strand razor sharp" in all
shots. Hair detail should be visible where focus and light permit it.

## 5. Wardrobe detail

Describe construction, not merely attractiveness: fabric type; weave, pile,
nap, sheen, or translucency; seams, embroidery, buttons, folds, and fit; how
the material bends and compresses; and how it responds to the scene's light.
A velvet gown, leather coat, cotton shirt, wool robe, and satin dress should
not all have the same glossy response.

## 6. Sharpness and detail hierarchy

Use this hierarchy:
1. primary focus target: highest meaningful detail;
2. face and action-critical features: clear enough to read;
3. secondary subject: readable according to shot purpose;
4. foreground and background: naturally softened by optics, distance, motion,
   atmosphere, or lighting;
5. nonessential detail: do not artificially sharpen.

Sharpness is affected by focus, lens, motion, exposure, sensor/rendering,
compression, and generation model. Do not treat it as one global slider.

## 7. Natural image texture

Use restrained fine grain, natural highlight roll-off, realistic contrast,
subtle lens character, and natural colour separation when appropriate. Do not
add heavy grain to hide poor detail. Do not add bloom, halation, chromatic
aberration, vignette, or lens dirt unless the style and scene justify them.

## 8. Resolution language

Do not rely on "8K", "4K", "ultra HD", or "extreme detail" as the main
quality instruction. State what should be resolved: stable eyes and facial
features; natural skin texture; believable hair structure; readable fabric
construction; realistic material response; clean but not artificially
sharpened edges. Respect the target model's output resolution.

## 9. Shot-size calibration

- Extreme close-up: prioritize focus accuracy and natural skin.
- Close-up: eyes and expression are the priority; avoid excessive sharpening.
- Medium shot: wardrobe construction and gesture should read; pores need not.
- Wide shot: body silhouette, spatial relation, and environmental detail lead.
- Moving shot: prioritize stable identity and readable action over tiny static
  texture.

## 10. Standard image-quality language

Use only relevant parts:

"Preserve the character's distinctive facial structure and natural skin
texture. Keep the eyes in clear, stable focus. Render hair with natural strand
grouping and restrained flyaways. Preserve fabric construction and material-
specific response. Maintain a natural distribution of sharpness: the primary
subject is clearly resolved while depth, motion, and distance soften secondary
elements. Avoid plastic skin, artificial beauty smoothing, excessive digital
sharpening, and uniform edge-to-edge sharpness."

## 11. Image-quality failure diagnosis

- **Waxy face:** reduce beauty language and excessive smoothing; reinforce
  natural texture and realistic tonal variation.
- **Crispy edges:** reduce sharpening language; clarify focus priority.
- **Unstable eyes:** simplify camera movement and action; strengthen identity
  anchor and focus target.
- **Hair looks painted:** describe strand grouping and directional light,
  not "ultra-detailed hair".
- **Clothing looks plastic:** identify fabric and its specific optical
  behavior.
- **Face too dark:** fix exposure and source placement, not skin brightness
  alone.
- **Face changes between shots:** strengthen reference mapping and continuity;
  reduce unnecessary angle/lighting changes if the model cannot preserve it.

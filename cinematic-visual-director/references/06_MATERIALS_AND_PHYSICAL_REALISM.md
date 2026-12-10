# 06 — Materials and physical realism

## 1. Objective

Make objects feel like distinct physical materials occupying a shared
environment. Material detail must be appropriate to scale, light, focus, and
motion.

## 2. Material identity

Identify the material before describing its appearance.
- **Skin:** subtle texture, soft subsurface light response, natural oil
  variation.
- **Hair:** strand groups, directional sheen, soft edge light.
- **Velvet:** pile, directional sheen, light absorption.
- **Satin:** smoother, broader directional highlights.
- **Wool:** diffuse, fibrous, low sheen.
- **Cotton:** woven texture, restrained reflectance.
- **Leather:** grain, creases, soft specular response.
- **Polished wood:** visible grain and controlled reflection.
- **Brushed metal:** directional highlights.
- **Polished metal:** sharper reflections.
- **Glass:** transmission, reflection, thickness, and surface reflections.
- **Stone:** granular or porous surface, diffuse response.
- **Water:** reflections, refraction, ripples, and motion.
- **Paper:** matte surface, fibres at close range.

Do not apply one generic "shiny realistic texture" to every material.

## 3. Material response to light

For each important material, ask: Is it matte, glossy, rough, polished,
translucent, or reflective? Does it have directional sheen? Does it absorb or
scatter light? What scale of texture is visible at this shot size? What
happens when it bends, folds, or moves? What reflections should it receive
from nearby sources?

Avoid overdescribing microscopic texture when the camera is far away.

## 4. Physical interaction

When characters touch objects or each other, preserve contact points,
believable pressure, fabric compression, hand-object grip, object weight,
friction and release, natural movement range, and correct object orientation.
Do not let hands pass through objects, fingers merge, props float, or fabric
remain rigid during movement.

## 5. Motion and inertia

Movement should have an initiating force, acceleration and deceleration,
believable follow-through, weight and momentum, and appropriate secondary
motion.

Examples: earrings lag slightly behind head movement; loose hair responds to
head turn and airflow; a sleeve follows the arm with a slight delay; a vehicle
produces subtle body vibration; a handheld object moves with the wrist and
arm; a seated body shifts with braking or road motion only when motivated.

Do not add secondary motion that contradicts the environment.

## 6. Environmental physics

Consider gravity, wind direction and strength, rain direction and surface
wetness, smoke or fog movement, water flow, reflections, shadows, dust and
atmospheric particles, and vehicle motion/parallax. Do not use generic
"volumetric fog" in every environment. Atmospheric effects must have a reason
and a visible scale.

## 7. Contact and geometry QA

Check object dimensions and proportions; hand anatomy and grip; feet-ground
contact; seated posture and seat compression; clothing contact and folds;
prop orientation; shadow contact; reflection consistency; and no unexplained
floating or penetration.

## 8. Prompt language

Prefer:
"The emerald velvet absorbs most broad light and shows a restrained
directional sheen along the folds; the silver embroidery catches narrow
highlights without looking metallic across the entire fabric."

Avoid:
"Beautiful ultra-realistic shiny dress with extreme details."

## 9. Repair by material class

If all materials look plastic, simplify global gloss language and specify
material-specific responses. If only one material fails, repair that material
without changing the whole lighting plan. If texture looks noisy, reduce
microscopic detail and match it to shot distance and focus.

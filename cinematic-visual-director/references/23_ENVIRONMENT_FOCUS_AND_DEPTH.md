# 23 — Environment focus, depth and legibility

## Decision rule
Focus follows subject importance and camera geometry. Optical depth of field, atmospheric attenuation, motion blur, model texture defects and output resolution are different phenomena. A wide lens alone does not guarantee deep focus. Aperture, focus distance, focal length, format and camera position affect depth; models may not execute exact lens numbers. Prefer desired visible outcome.

| Strategy | Trigger | Prompt outcome |
|---|---|---|
| Broad/deep readable depth | landscape, city establishing, architecture plate | primary architecture/landforms and mid-distance clear; distant contours and contrast fall off naturally; near edge may be soft if too close |
| Moderate depth | environment-first scene with nearby secondary person or object | face recognizable if present; main setting legible; no creamy portrait bokeh covering main space |
| Selective environmental focus | isolated architectural detail or environmental object is the anchor | selected surface/feature sharp; surrounding depth softly recedes without losing necessary context |

## Procedure
1. Locate primary environmental information. State which region is the sharpest or most resolved (e.g. central castle walls and bridge, or shoreline and trees).
2. Identify necessary secondary depth planes (near stones, far skyline). Do not demand identical crispness across physically distant planes.
3. For a person in foreground and environment as primary, choose a medium-wide framing and a focus range that preserves meaningful facial readability and main environmental contours; if the face is tiny, don't demand pores. A very close extended hand may be out of focus naturally.
4. Describe distant detail through coherent silhouettes, edge separation, tonal contrast and large features, not fabricated tiny lettering or microtexture.
5. Set exceptions: intentional mist, far atmospheric softness, foreground framing, movement blur only if appropriate. Exclude global blur, portrait bokeh, smeared structures and artificial edge halos when they conflict with the task.

## Diagnose blur
- Smooth coherent out-of-focus edges at a plausible depth: optical blur; retain if intentional.
- Reduced contrast and colour saturation in distance, coherent forms: atmospheric perspective; retain where justified.
- Random texture clumps, changing shapes, incoherent repeated edges at a nominally sharp plane: possible generation defect; simplify or re-anchor geometry, material and local detail. Do not declare the exact internal cause from pixels alone.
- Uniform softness or pixel blocks: may be output resolution, compression or processing; inspect original at 100% and check export settings before changing optics.

## Repair
Change only the relevant focus/depth instruction first. Preserve framing, identity, light, palette and world. If details remain physically wrong, repair geometry/material separately. Do not increase global sharpening, clarity or noise removal as a substitute. When the original image is not available, mark diagnosis tentative.

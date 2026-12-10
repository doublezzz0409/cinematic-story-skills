# 24 — Environmental lighting and tonal range management

## Scope
This module extends the accepted lighting method to scene-wide luminance relationships. It does NOT prescribe teal/orange, bright nights, HDR processing or a mandatory grading preset. "Dynamic range" in these static tests means observed highlight/shadow separation and readable tonal structure; it is not measured sensor stops or proof of HDR output. Do not claim physical camera settings were actually used by a generative model.

## Source map
For each major source record position/direction, softness, relative strength, colour, affected surfaces and atmospheric interaction. Distinguish source, surface reflection and ambient/bounce; reflections are not independent emitters. A bright practical may be visible yet contribute little to distant walls. Source influence must fall off plausibly. Do not use a huge global coloured wash to represent a local source.

## Tonal allocation
| Zone | Protect | Allow |
|---|---|---|
| Highlights | cloud texture, moon surface if important, key pale material, shaped fire and bright windows | small clipped specular cores or lamp centres if natural, not large featureless areas |
| Midtones | structural surfaces, coastline, foliage, skin if relevant | local variation, shadows, colour contrast |
| Shadows | meaningful building forms, terrain and important surface detail | deep recesses and nonessential blacks may fall dark |
| Reflections | directional link to real source, roughness, water/wet surface geometry | broken ripples, changing brightness, localized speculars |

Choose the scene exposure anchor (bright cloud / architectural masonry / primary tank volume etc.). Preserve local contrast around it while allowing strong light ratios. Do not flatten shadows, brighten everything, make the night look like day or force every highlight below clipping. Avoid excessive tone-mapped HDR halos and oversaturated light sources.

## Situational choices
**High-contrast daylight:** direct sunlight with directional shadows, sky fill on shadow sides, cloud highlight gradation and water glints; sand stays light but textured, shaded vegetation remains dimensional. Do not use warm/cool contrast automatically or add fog to an otherwise clear coast.

**Moonlit architecture:** cool directional skylight/moonlight outlines roof and landform, subdued ambient fill keeps essential masonry legible. Local warm windows and lanterns light nearby stone; reflections follow water geometry. Distant lamps do not illuminate entire cliffs. Preserve night sky; moon detail only where relevant and plausible in the intended exposure/look.

**Disaster night:** primary atmospheric illumination plus local fires, emergency fixtures or established creature emission. Fire affects nearby smoke and surfaces; emissive creature elements illuminate nearby geometry only when strong enough. Searchlight cones visible only in scattering media. Wet asphalt reflects local sources with broken highlights. Keep important architecture clear through gaps in smoke. No gratuitous destructive event or new story element beyond the request.

**Aquarium:** tank illumination transmitted through water and glass/acrylic is the main environmental source; local hall lights and bounce support faces and walkways. Natural attenuation and reflections, no uniform blue skin. Caustics only where physically motivated; acrylic transmission remains readable.

**Overcast / low contrast:** broad sky source, soft shadows and gentle local material contrast. Do not force high contrast solely because previous tests used dramatic light.

## Repair table
| Symptom | First action | Preserve |
|---|---|---|
| Sky/clouds blown | protect highlight gradation at cloud/sand source; avoid lowering whole image indiscriminately | shadow structure, palette |
| Night architecture black | improve plausible ambient/bounce or local edge definition | night exposure and practicals |
| Flat grey night | restore source-to-shadow relationships and true dark recesses | recognizable geometry |
| Colour contamination | localize source and specify neutral/appropriate material colour | approved skin and overall palette |
| HDR halos | reduce exaggerated local contrast, bloom and edge enhancement | highlight shoulder, shadow separation |

## Acceptance
Check source plausibility, shadow direction, reflection geometry, key highlight gradation, shadow structure and intended time of day at normal viewing size. Distinguish aesthetic approval from quantified dynamic range. Quantify clipping only if original image data is available; no measured exposure range claims from rendered PNG alone.

# 25 — Environmental detail fidelity and material rendering

## Main difference from portrait rendering
A face is a relatively local object; a landscape or city combines many scales. The environment needs stable geometry at large scale, distinct objects at medium scale, and plausible surface texture at close scale. Detail is not synonymous with noise, high-frequency texture or a long list of objects. Treat model attention/detail allocation as a practical heuristic, not as a claim about actual internal compute allocation.

## Three-scale approach
1. Macro: silhouette, proportions, terrain, coastline, building footprint, large light/shadow shapes. This must work even at thumbnail size.
2. Meso: window rhythm, bridge arches, reef shapes, road markings, vegetation groups, wave fronts. Keep coherent, distinct, non-repeating where nature is irregular.
3. Micro: stone pores, mortar, grain, sand, droplets, leaves, scratches, fine ripples where physically resolved. Detail frequency declines with distance, atmosphere and optics.

Allocate description to major surfaces visible at useful scale; choose a few high-value features. Do not request microscopic texture from remote objects or fill every pixel with debris. Distant vegetation must not become identical leaves or random dots.

## Material library (select relevant only)
| Material | Visible behaviour | Avoid |
|---|---|---|
| Rough stone / masonry | diffuse rough surfaces, coherent joints, weathering at exposed edges, wet parts darken and reflect locally | melted masonry, repeated pores, chrome stone |
| Concrete / asphalt | aggregate at close range, matte dry areas, wet patches and broken speculars | all road mirror-polished, random granular noise |
| Glass / acrylic | thickness at edges, transmission and viewing-angle reflections, believable frames/seams; underwater distortion consistent | transparent holes, duplicated fish/reflections, opaque blue walls |
| Steel / metal | structured reflections following roughness and orientation, plausible seams and supports | painted-looking metal, generic white outline |
| Water | depth-dependent colour, refraction in shallows, ripples and broken reflections; foam at wave fronts | flat glass sea, identical wave patterns, impossible reflections |
| Sand / snow | fine granular or compacted texture nearby; smooth tonal shape at distance; local wetness or compression | white featureless mass, oversized grains |
| Vegetation | branching/leaf clusters and irregular growth, sunlit vs shaded canopy | stamped foliage, neon uniform green, random green noise |
| Clouds / smoke | coherent volume and illumination; softer density gradients than solid structures | noisy pasted texture, hard cutout edges, uniform blur blanket |

## Model-noise guard
Prefer positive visible constraints: clean coherent architectural boundaries, distinct window frames and mortar joints where resolved, smooth sky gradients, natural irregular foliage clusters, stable recognizable objects at mid-distance, natural optical falloff. Use targeted exclusions: no smeared textures, synthetic repeating micro-patterns, random speckles pretending to be detail, edge halos or uniform sharpening. Grain is optional style and should not hide detail. A noisy result is an observed symptom, not evidence of a particular denoiser or diffusion step failure. Only change actual denoise/resolution controls when supported and available.

## Environment detail versus clutter
Reduce incidental signage, redundant objects, particles and decorative elements if they compete with the main anchor. Exact text must be checked, not assumed. Natural wear is localized to touched, exposed or damaged areas. Keep meaningful empty space. A realistic environment may be clean if its use justifies it.

## Repair hierarchy
Geometry first → mid-scale object boundaries → material response → local microtexture → optional post-processing. Preserve successful portrait identity, lighting, composition and grade unless those are the actual defect. If resolution is the bottleneck, use supported higher resolution or crop test, not invented detail claims.

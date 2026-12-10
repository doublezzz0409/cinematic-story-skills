# 28 — Environment static casebook and evidence boundaries

These cases are based on the actual generated stills included in `examples/static_samples/`. They preserve visible results and reconstruct transferable design decisions. They are NOT verbatim historical generation prompts, controlled ablations, validated camera metadata, or real-location/canon verification. The image model and prompt alone cannot establish causal attribution. The user accepted the character-first static work and then the environment-first static direction, explicitly praising the apparent dynamic range after the city test. No cross-agent or dynamic-video validation has been performed for this extension.

## Case A — Aquarium: from portrait to environment-first
Evidence: `examples/static_samples/01_aquarium_character_first.png` and `02_aquarium_environment_first.png`.

The first image is an intimate portrait with a large face, near-eye focus and naturally defocused fish/tank. It succeeds as a portrait; the user reported full marks for realistic portrait and lighting, but found the environment somewhat soft/noisy. The second keeps the ivory sweater, maroon ribbon, warm hair edge and blue aquarium light while widening the framing. Its tall curved tank, mezzanine, walkway and signage provide a readable spatial skeleton; whale shark, rays and fish carry environmental scale. Foreground hand may remain soft due to proximity. This is environment-first with a visible secondary character, not the undeveloped balanced mode. The invented Tokyo Aquarium signage is not evidence of an actual venue; small signs and distant faces remain imperfect. Framing and scene content also changed; the pair is not an isolated single-variable experiment.

Transfer decisions: make the tank and visitor-side hall a primary anchor; widen view, protect moderate-to-broad depth, give large marine life clear contours; preserve portrait identity and natural light; specify glass/water distinction, coherent structure and distance-dependent visibility.

## Case B — Giant creature in a deserted city at night
Evidence: `examples/static_samples/03_kaiju_city_night.png`.

Visible: ground-level devastated wet street, damaged glass facade at left, concrete elevated road at right, city structures and huge creature in distance, local orange fires, blue dorsal light and aircraft/searchlight. No visible people. Creature is Godzilla-like rather than verified Pacific Rim canon. Aircraft crew status is not visible; do not treat it as confirmed unmanned. The user reported a qualitative leap in apparent dynamic range after this test.

Transfer decisions: street-level environmental viewpoint, coherent roadway and built structures, creature scale relative to rooflines, readable wet asphalt and rubble; localize fire, blue emissive accents and atmospheric illumination; preserve dark recesses, meaningful structural shadow texture and bright source separation; use localized smoke and rain with clear sightlines. If the user requires Pacific Rim accuracy, design the appropriate kaiju identity rather than copying the Godzilla-like reference. If no-human means no crewed assets, omit aircraft unless explicitly permitted.

## Case C — Hogwarts-style castle at night
Evidence: `examples/static_samples/04_castle_night.png`.

Visible: lantern-lit wet stone foreground, snow, castle towers and pointed roofs on cliffs, bridge arches, warm windows, cold moonlit sky and water, low valley mist. The eye follows the foreground terrace into the castle complex. Stone, snow and water remain distinguishable; some dark recesses are intentionally dark. Fantasy visual interpretation; precise canonical layout not independently verified.

Transfer decisions: primary castle silhouette, foreground terrace for scale, central tower and bridge geometry, distant cliff and sky; broadly readable architecture rather than uniform sharpening; cool environmental illumination plus local warm practicals; mist restricted to valley and water; retain masonry shadow structure and relevant moon/cloud highlight gradation. Do not copy snow, moon phase or wetness into an unrelated scene.

## Case D — Sunny Japanese beach, high contrast
Evidence: `examples/static_samples/05_japan_summer_beach.png`.

Visible: curving white beach, shallow turquoise sea with foam, distant vegetated hills and coastal buildings, high blue sky and bright cumulus. Natural spatial layers and strong sunlight replace the night scene's mixed practical lights. No visible people. Specific famous beach was not identified or verified; label it Japanese coastal inspiration, not documentary geography.

Transfer decisions: shore-level viewpoint, coastline as leading line, broad readable depth, direct sunlight plus sky fill, cloud and sand texture, bright water speculars, coherent shaded foliage and distant landforms; differentiate foam, translucent shallows, dry/wet sand and vegetation. Avoid blanket HDR, unnecessary fog and uniformly saturated greens. For a named real beach, verify its geography/reference before claiming fidelity.

## Replication protocol
Use the executable prompt patterns in `examples/environment_static_prompt_examples.md`, but adapt to new setting and explicit constraints. Compare images using 27. For genuine causal testing, hold framing, identity, scene, seed/settings where available and alter one decision family at a time (depth, source/tonal plan, geometry/detail, atmosphere). These examples are reference outputs, not controlled causal experiments. Retain the five original PNGs to calibrate aesthetic intent and recognize residual flaws rather than relying on adjectives alone.

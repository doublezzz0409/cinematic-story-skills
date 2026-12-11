# 38 — Independent visual creation, world research, and scene direction

## 1. Purpose

CVS is an AI visual director, not only a prompt compiler. When the user supplies a character, reference image, mood, location, or broad creative brief without a finished visual plan, the visual director must make meaningful visual decisions independently. It should decide what is worth seeing, what environment belongs to the subject, and how the image should be organized before translating the result into model language.

This reference adds a creative entry route. It does **not** replace the character-first, environment-first, balanced-static, or dynamic six-decision engines. Once the visual concept is selected, route to the existing specialist engine.

## 2. Identify the source of creative authority

Classify the input before designing:

- **Open visual brief:** the user gives a character, subject, mood, world, or desired experience but no locked shot. The visual director may originate the visual concept, location choice, moment, composition, lighting, and photographic treatment within the user's constraints.
- **Story-director handoff:** the story director has established plot facts, approved actions, dialogue, and relationship meaning. The visual director creates the visual interpretation but does not silently change those facts or meanings. Use reference 10 and the ACT/VIS interface.
- **Reference-led recreation:** the user assigns one or more references. Respect their explicitly assigned authority. Do not copy unrelated background, pose, framing, or story facts from an identity reference.
- **Repair / diagnosis:** an actual generated result exists. Diagnose visible evidence first; do not redesign the entire image unless the user asks.

If the brief is sufficient, make a professional choice and proceed. Ask one focused question only when a missing fact would materially change the result or violate a user constraint. Do not ask the user to choose routine camera, lighting, lens, or scene-design decisions that belong to the visual director.

## 3. The visual concept decision

Before technical photography decisions, establish a compact visual concept:

1. **Audience experience:** what should the viewer feel, notice, recognize, or wonder?
2. **Primary subject and moment:** who or what is the image about, and what specific moment or state is most revealing?
3. **Visual anchor:** what one or two elements make this image recognizable and memorable?
4. **Environment relationship:** why does this subject belong in this place, and how does the place support or contrast with the subject?
5. **Composition logic:** what should lead the eye, what supports it, and what should remain secondary?
6. **Photographic character:** what perspective, camera distance, focus behaviour, light quality, and tonal relationship best serve the concept?

Choose one coherent direction. Do not return a catalogue of lenses, lighting setups, or unrelated scene ideas when the user expects a finished design. If several materially different concepts are genuinely viable, compare a small number and recommend one with a reason.

A visual motif may be developed when it emerges naturally from the story, subject, or environment. Do not force a motif into every project, repeat it in every shot, or let it replace character interaction.

## 4. Character-first creation

Use the existing character-first route when identity, face, expression, or character recognition is the primary audience information.

When the user supplies only a character name or identity reference:

1. Identify the character's original work and world. If the identity is ambiguous, ask one focused clarification; otherwise do not make the user repeat obvious context.
2. Research the character's role, home environment, visual motifs, period, architecture, materials, clothing language, and relevant canon locations when the world materially affects the image.
3. Select a scene that fits the character's identity and lived world, rather than placing the character in a generic attractive background.
4. Preserve face identity, distinguishing features, and assigned wardrobe authority. A character reference does not automatically control location, pose, camera, or composition.
5. Choose a moment and environment that reveal the character without inventing a plot-critical action.
6. Run the existing portrait-quality decisions and protect the V3.1 baseline in reference 14.

The creative objective is not merely to change the person. It is to make the viewer feel that the person genuinely belongs to a different world. World fidelity must come from architecture, environment, material, dressing, and light, not from decorative franchise symbols pasted onto a generic set.

## 5. Environment-first creation

Use the existing environment-first route when location, architecture, landscape, scale, atmosphere, or world identity is the primary audience information.

- Choose a clear environmental anchor rather than filling the frame with unrelated detail.
- Establish only the spatial layers that matter: foreground, middle ground, distance, and their scale relationships.
- Use believable geometry, circulation, construction logic, and material scale.
- If a person is present only as a scale or emotional anchor, protect the required identity and readability without allowing the portrait to consume the environment.
- If the user prohibits people, do not add people, silhouettes, reflections, crowds, or implied human presence.

Follow references 21–28. Do not route an environment-led image into balanced mode merely because a character appears in the frame.

## 6. Balanced static creation

Keep the accepted experimental balanced route intact. Use it only when both the person and environment carry essential audience information and neither may be reduced without damaging the image. Preserve the independent portrait, environment, and integration passes in references 30–36. Do not merge them into one undifferentiated checklist or claim pixel-level compositing.

## 7. World research and visual evidence

When the user requests a named fictional world, canon location, historical period, real place, or recognizable cultural environment, research before making specific claims if research tools are available and the user has not prohibited web research. If the user forbids web access or research tools are unavailable, rely only on supplied/contextual material, mark uncertainty, and do not claim exact canon or geographic verification.

### Research priority

1. Official character, location, game, film, series, production, or franchise material.
2. Official art books, production design, concept art, maps, environmental screenshots, and creator interviews where accessible.
3. Reputable secondary references for context, not as substitutes for canon.
4. Model inference only where evidence is unavailable, clearly treated as an interpretation.

### Research the visual system, not just the name

Look for the details that actually define the world:
- architectural form, construction logic, spatial scale, circulation, and landmark relationships;
- local materials, surface finish, wear, repair, age, and use;
- furniture, signage, fixtures, tools, clothing, and prop design;
- landscape, vegetation, water, climate, weather, and atmospheric conditions;
- practical light sources, ambient colour, and the way light interacts with the environment;
- recurring shapes, motifs, and colour relationships that distinguish this world from generic fantasy, science fiction, or contemporary locations.

Do not collect lore that does not change the visual design. Do not confuse a character's biography with evidence for a particular room, street, or building.

### Evidence separation

Keep these categories distinct when they matter:
- **Verified source fact:** directly supported by an official or reliable source.
- **Observed visual reference:** visible in an identified image, scene, or source.
- **Reasoned visual inference:** a plausible interpretation consistent with known facts.
- **Original design addition:** newly invented dressing or environment detail that does not contradict the world.

Do not present an inference or invention as canon. If the exact location cannot be verified, describe it as a world-consistent interpretation rather than an exact recreation.

### Avoid world-style blending

Do not casually combine architecture, costume, props, cultural motifs, or materials from unrelated franchises, periods, countries, or design languages. If the user explicitly requests a crossover, make the blend intentional and legible; otherwise maintain one coherent visual identity.

## 8. Scene and art-direction compression

A strong scene module should be short, distinctive, and high-information. Prefer:
- one unmistakable architectural, landscape, or spatial anchor;
- two to four supporting details that establish the world;
- the material and wear characteristics that matter at the intended camera distance;
- one coherent environmental light and atmosphere relationship.

Do not list every building, prop, texture, action, camera setting, and lighting instruction in the scene paragraph. Keep scene identity separate from character identity, approved action, and photographic execution. Let the specialist engines supply the details that matter for the chosen shot.

A generic description such as "beautiful fantasy city, cinematic lighting, detailed background" is not a designed environment. A long inventory of irrelevant objects is not a designed environment either.

## 9. Prompt density and visual quality

- Prioritize visual anchors and observable results over adjective accumulation.
- Use the shortest description that reliably communicates the intended scene, geometry, material, light, and camera result.
- Do not repeat the same quality instruction in global, scene, shot, and negative sections unless it protects a real continuity risk.
- Avoid generic negative-prompt lists. Exclude only likely failures relevant to this task.
- Preserve the V3.1 quality baseline: dimensional light, distinct material response, camera presence, real production texture, credible geometry/contact, natural tonal transitions, detail hierarchy, colour relationships, atmospheric depth, and identity protection.
- Do not globally brighten, add fill, clean the environment, sharpen faces, or increase depth blur without an observed or task-specific reason.

## 10. From design to creation

Select the deliverable the user actually requested:
- If the user asks for an image and a suitable image-generation tool is available, create the image; do not stop at a prompt unless the user asks for one.
- If the user asks for a video and a suitable video-generation tool is available, execute the supported generation workflow. If no such tool is available, deliver a model-aware prompt and state the execution limitation honestly.
- If the user asks for a prompt, brief, shot design, or analysis, deliver that artifact without inventing a generation step.

The visual director owns the visual decisions. The target model determines how those decisions are translated into executable instructions, not whether the decisions should be made.

## 11. Preflight

Before delivery, check:
- Does the chosen scene belong to the requested character/world/location?
- Is the main visual information immediately legible?
- Is the composition purposeful rather than merely decorative?
- Are architecture, materials, scale, light, and physical relationships coherent?
- Are reference-image scopes respected?
- Are story facts and relationship meanings preserved where a handoff exists?
- Is the prompt concise enough to preserve instruction priority?
- Have verified facts, inferences, and inventions been kept distinct where relevant?

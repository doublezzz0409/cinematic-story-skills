# CINEMATIC VISUAL DIRECTOR

## CVS 1.3.2 — Portable AI visual-director skill

CVS converts approved story material, scripts, and shot lists into coherent
visual direction and copy-ready AI image/video prompts. It preserves the
accepted character-first and environment-first static methods, the tested
balanced-static workflow, and adds a reusable dynamic shot decision engine.
Dynamic video quality remains pending real-world footage evaluation.

## Core principle

**The camera must always serve the information the audience needs to receive,
not mechanically prioritize people or environments.**

The presence of both a person and a detailed location does not automatically
mean balanced mode. Use balanced mode only when both carry essential
information and neither may be reduced without damaging the image.

## Windows installation

Recommended path:

`C:\AI_SKILLS\CINEMATIC_VISUAL_DIRECTOR_CVS_1.3.2\`

Extract the entire ZIP. Do not copy only `SKILL.md`; references, templates,
and examples are required.

## Activate in another AI

Give the agent this instruction:

> Read `SKILL.md` first and follow its role boundaries, routing, and operating
> sequence. Read `references/20_VISUAL_PRIORITY_ROUTER.md` and the governing
> information principle in reference 29. Preserve the accepted character-first
> and environment-first standards. If both the person and environment carry
> essential audience information in a static image, use the experimental
> balanced workflow in references 30–36: complete the portrait design pass,
> complete the environment design pass, reconcile them into one physically
> coherent camera/focus/light/exposure plan, compile one unified prompt, and
> score portrait, environment, and integration separately. Do not treat the
> passes as separate image layers or claim compositing unless actually done.
> Do not change approved story actions, gaze, dialogue, or character intent.
> Report actual generation results honestly and distinguish decision-logic
> acceptance from image-quality and cross-model validation.

If the platform supports native Skills, register this directory. If it only
supports project instructions, add `SKILL.md` as the main instruction and
retain the references as accessible knowledge files. When references are
provided, assign each one a scope; do not let an identity, environment, or
style reference control unrelated attributes. See reference 18.

## Minimum useful input

- character names and identity references;
- approved location, time, and world facts;
- shot order and shot content;
- exact actions, dialogue, gaze, and performance intent;
- continuity locks and prohibited changes;
- target image/video model, if known;
- aspect ratio and resolution/duration constraints, if known.

The visual director owns photography and visual execution. The story director
owns story facts and character behavior.

## Recommended working loop

1. Story director hands over an approved scene.
2. Visual director maps audience information and routes the shot.
3. Visual director routes static work by audience information, or routes
   video through the existing six-step dynamic decision engine.
4. For balanced static work, visual director reconciles portrait and
   environment passes into one camera/focus/light/exposure/spatial plan.
5. For video, the six decisions now include coverage choice, opening-frame
   spatial anchoring, observable optical intent, conditional exposure/audio
   responses, shot-boundary handoff, and scoped reference compilation.
6. Visual director compiles the usable prompt.
7. User generates the image or footage.
8. Visual director diagnoses the actual output and proposes minimal repairs.
9. Story director checks story fidelity; overall director approves.

## Validation

The balanced method is experimental. The user has accepted its decision
logic, but this does not prove a universal image-quality pass or cross-model
transfer. Score the actual output using `templates/balanced_qa_scorecard.md`.
Do not average portrait, environment, and integration scores. Run repeated
and cross-model tests before making portability claims.

## Package map

- `SKILL.md`: master role, rules, workflow, and routing.
- `references/`: specialist standards and decision procedures.
- `templates/`: reusable handoff, design, prompt, repair, continuity, and QA
  formats.
- `examples/`: worked visual-design cases and bundled visual anchors.
- `package_manifest.json`: file inventory and SHA-256 integrity hashes.

See `VERSION.md` for the change log. Chinese quick start: `QUICKSTART_ZH.md`.


## Dynamic video status

CVS 1.3.2 makes the dynamic decision logic reusable through reference 37.
The night-vehicle dialogue case is the minimum design-quality anchor for
deliberate dynamic cinematography: readable faces, motivated light, feasible
camera placement, intentional focus, distinct materials, motivated
reflections/motion, and continuity. Transfer the reasoning, not its specific
night-car look.

The decision specification is documented; actual video-generation quality,
repeated-scene reliability, and cross-model transfer remain unvalidated until
real footage and independent-agent tests are reviewed.


## CVS 1.3.2 dynamic enhancement

CVS 1.3.2 integrates six execution controls into the existing dynamic
six-decision route; it does not add a second workflow:

- D1: choose one continuous take or minimum necessary controlled multi-shot
  coverage from audience information.
- D2: lock the approved movement and the first visible frame's relevant
  spatial relationships.
- D3: choose one camera task and translate optical intent into observable
  image results before model-specific wording.
- D4: integrate exposure intent with the source map; handle dialogue/audio
  only when applicable.
- D5: verify physical feasibility, complexity, and outgoing/incoming
  continuity states.
- D6: scope every reference, surface material conflicts, and compile
  model-aware prompts.

The static character-first, environment-first, and balanced-static methods
are retained. Dynamic video quality remains pending actual footage evaluation.

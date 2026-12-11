# CINEMATIC VISUAL DIRECTOR

## CVS 1.4.0 — Independent AI visual-director skill

CVS is a working visual director for AI still images and dynamic video. It can
originate a visual concept from an open brief or character/world request, carry
out world-aware scene and production design, direct photography and
performance capture, adapt the design to a target model, and diagnose actual
generated results. It also collaborates with Story Director Skill 2.2.0 through
ACT-A/B/C, VIS, SRC, and ISSUE-S/V/I/M.

CVS 1.4.0 preserves the original 1.3.2 photographic knowledge, character-first
and environment-first static methods, experimental balanced-static workflow,
dynamic six-decision engine, model adaptation, QA/repair, examples, templates,
and bundled images. The 1.3.2 source versions of every modified file are
archived under `provenance/CVS_1.3.2_originals/`.

## Core principle

**The camera must always serve the information the audience needs to receive,
not mechanically prioritize people or environments.**

The presence of both a person and a detailed location does not automatically
mean balanced mode. Use balanced mode only when both carry essential
information and neither may be reduced without damaging the image.

## Windows installation

Recommended path:

`C:\AI_SKILLS\CINEMATIC_VISUAL_DIRECTOR_CVS_1.4.0\`

Extract the entire ZIP. Do not copy only `SKILL.md`; references, templates,
and examples are required.

## Activate in another AI

Give the agent this instruction:

> Read `SKILL.md` first. You are an independent AI visual director, not only
> a prompt compiler. If given an open brief or a character/world request, use
> reference 38 to research the world, choose a distinctive scene and visual
> concept, then route through the existing character-first, environment-first,
> or balanced-static engine. For story-driven video, read references 37 and 39:
> preserve approved story facts and ACT-A/B, design ACT-C only within its
> semantic boundaries, and own VIS. Use the existing six-decision dynamic
> engine; do not create a second video workflow. When an image/video generator
> is available and the user asks for the actual result, create it. Otherwise
> provide the requested prompt or plan. Preserve the V3.1 baseline and report
> actual generation and cross-model validation honestly.

If the platform supports native Skills, register this directory. If it only
supports project instructions, add `SKILL.md` as the main instruction and
retain the references as accessible knowledge files. When references are
provided, assign each one a scope; do not let an identity, environment, or
style reference control unrelated attributes. See reference 18.

## Minimum useful input

An open visual brief can begin with only a subject/character, desired
experience, world or reference, and any non-negotiable constraints. The visual
director should make the remaining visual choices independently.

For story-directed video, useful handoff information includes:
- approved characters and identity/wardrobe reference scopes;
- world, location, time, and environmental facts;
- scene/shot order and audience-information purpose;
- exact actions, dialogue, speaker, listener intent, and ACT-A/B/C where used;
- continuity locks, prohibited changes, and unresolved story questions;
- target image/video model, aspect ratio, duration, and generation constraints.

The story director owns story facts and character meaning. The visual director
owns visual concepts, world-aware production design, photography, VIS, model
adaptation, and visual QA.

## Recommended working loop

The loop is adaptive rather than mandatory:

1. Identify whether the input is an open brief, story handoff, reference-led
   request, or generated result.
2. For open briefs, originate the visual concept and research the world when
   needed. For story handoffs, lock approved story facts and semantic meaning.
3. Route still images through character-first, environment-first, or the
   existing experimental balanced-static method.
4. Route video through the existing dynamic six-decision engine, integrating
   visual storytelling and performance capture when the scene requires it.
5. Generate the requested image/video when a suitable tool is available, or
   deliver the requested prompt/design artifact.
6. Inspect actual outputs, diagnose root causes, and apply minimal repairs.
7. In story-directed work, return story-impacting questions to the story
   director and preserve the ACT/VIS and S/V/I/M boundaries.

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
- `provenance/`: original 1.3.2 source hashes, exact snapshots of modified
  source files, and the source-preservation report.

See `VERSION.md` for the change log. Chinese quick start: `QUICKSTART_ZH.md`.


## Dynamic video status

CVS 1.4.0 retains the dynamic decision logic in reference 37 and integrates
visual storytelling, action flow, dialogue/listener performance, and the
Story Director 2.2 interface through reference 39. The dynamic decision
specification is documented; actual video-generation quality, repeated-scene
reliability, and cross-model transfer remain unvalidated until real footage
and independent-agent tests are reviewed.

CVS 1.3.2 makes the original dynamic decision logic reusable through reference 37.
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

## CVS 1.4.0 capability additions

- Independent visual concept creation from open briefs, character names,
  identity references, worlds, and desired audience experience.
- Canon-aware world research and concise, distinctive scene/art direction.
- Visual storytelling and performance capture integrated into the existing
  dynamic six-decision engine, not a second workflow.
- Story Director 2.2.0 compatibility: ACT-A/B/C, VIS, SRC, ISSUE-S/V/I/M,
  selective L1/L2/L3 diagnosis, and approval boundaries.
- A/B/C visual-capability benchmark definitions for reverse understanding,
  independent creation, and dual-director collaboration.

## Validation boundary

The package and its source preservation have been checked. The A/B/C
cross-model tests and new actual-footage tests have **not** been run as part of
this release. CVS 1.4.0 must not be described as having passed cross-model
transfer or general dynamic-video quality evaluation until independent models
and actual generated outputs are reviewed.

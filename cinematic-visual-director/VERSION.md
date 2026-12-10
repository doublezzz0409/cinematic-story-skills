# CVS 1.3.1 release record

## CVS 1.3.1

Status: Dynamic shot decision workflow added. Existing static methods and
accepted static quality standards are preserved. Dynamic video generation
quality remains pending real-world evaluation.

### Main additions

1. Added `references/37_DYNAMIC_SHOT_DECISION_ENGINE.md` as the single
   dynamic-video entry point. It gives independent AIs a six-decision
   operating sequence: audience information, approved movement,
   camera-to-subject relationship, triggered visual responses,
   feasibility/complexity gate, and prompt compilation.
2. Added conditional triggers so focus, lighting, physics, parallax, motion
   blur, and handheld movement are used only when motivated by spatial,
   narrative, or physical changes.
3. Added a compact temporal state map (S0 start, S1 change, S2 critical
   moment, S3 end). It records only meaningful changes and does not force
   timecodes.
4. Added a complexity gate: one dominant camera task by default, one coherent
   source map, only necessary focus and physical responses, and model-aware
   simplification without rewriting story action.
5. Updated `SKILL.md` to route video through reference 37 and load specialist
   references only when triggered.
6. Updated `templates/shot_design_card.md` to make the decision logic
   executable while retaining the existing camera, focus, lighting,
   continuity, and model-risk fields.
7. Updated QA and benchmark references 12 and 19 with temporal inspection,
   dynamic defect diagnosis, decision-transfer testing, and separate
   prompt-design / footage validation.
8. Established the accepted night-vehicle dialogue case as a quality-design
   anchor. Transfer its photographic deliberateness, not its specific
   dashboard/city lighting look.
9. Updated README and Chinese quick start with a concise activation instruction
   for independent AIs.

### Preserved without change

- Character-first static specialist standards.
- Environment-first static workflow and references 21–28.
- Balanced static dual-pass workflow and references 29–36.
- Governing information-first camera principle.
- Story-director / visual-director role boundaries.
- Original night-car casebook and bundled static samples.

### Validation boundary

The user has confirmed static quality testing passed. CVS 1.3.1 documents a
reusable dynamic decision specification, but actual video-generation quality
has not yet been evaluated in the user's upcoming production work. No dynamic
footage pass, repeated-scene pass, or cross-model transfer pass is claimed.

## CVS 1.3.0

Status: Experimental balanced-static workflow added. Existing character-first and environment-first specialist standards retained.

### Main additions

1. Added governing principle 29: the camera serves the information the audience needs to receive, not a mechanical person/environment priority.
2. Updated router 20 to distinguish character-first, environment-first, and balanced experimental static tasks by audience information, not by the mere presence of a person or location.
3. Added reference 31: independent portrait design pass, inheriting the accepted character-first quality standard.
4. Added reference 32: independent environment design pass, inheriting the accepted environment-first quality standard.
5. Added reference 33: cinematic integration pass, reconciling one camera position, framing, perspective, focus/depth, shared lighting, exposure, materials, and spatial contact.
6. Added reference 34: prompt compiler that turns the three design stages into one coherent final prompt.
7. Added reference 35: separate portrait, environment, and integration QA gates, with minimal repair rules and explicit validation levels.
8. Added reference 36 and a worked example for the Nanami Mami seaside-classroom scenario, including evidence boundaries and transfer lessons.
9. Added reusable portrait, balanced-design, integration, QA, and final-prompt templates.

### What remains unchanged

- The accepted character-first image-quality standard and its specialist references are retained.
- The accepted environment-first static workflow and its specialist references are retained.
- The original night-car casebook and five environment/portrait sample images remain included.
- Story ownership and the story-director / visual-director boundary remain unchanged.

### Experimental status and evidence boundary

The user accepted the dual-pass balanced decision logic. This is a decision-logic acceptance, not proof of a universal image-quality pass, repeated-scene pass, cross-scene pass, or cross-model transfer. The passes are sequential design analyses, not separate image layers. The default is one unified generation. Balanced mode is documented for static images only; dynamic video behavior is not validated.

## CVS 1.2.0

Added environment-first static decision workflow, geometry, depth, tonal-range management, material fidelity, atmosphere, QA, and original generated teaching samples. Existing 1.1 specialist files were preserved. Environment-first direction was accepted by the user; no cross-agent or dynamic-video validation was claimed. Balanced mode was reserved and inactive in 1.2.0.

## CVS 1.1.0

Added the accepted V3.1 visual signature baseline, visual decision engine, reconstructed night-car casebook, camera/light integration, model adaptation, generation benchmark, and four reusable templates.

## CVS 1.0.0

Initial portable release with role boundaries, workflow, image quality, lighting, cinematography, materials, production design, continuity, prompt engineering, handoff, output formats, QA/repair, scene playbooks, templates, and a night-car example.

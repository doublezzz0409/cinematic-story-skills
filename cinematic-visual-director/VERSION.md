# CVS 1.3.2 release record

## CVS 1.3.2

Status: Integrated refinement of the existing dynamic six-decision workflow.
The accepted static systems are retained. Dynamic video quality remains
pending real-world footage evaluation.

### Design objective

Strengthen the bridge between a correct photographic decision and reliable
video-model execution without adding a second workflow, duplicating existing
specialist knowledge, or increasing prompt length by default.

### Integrated enhancements

1. **Shot integrity within D1:** decide between one continuous take and the
   minimum necessary controlled multi-shot coverage according to audience
   information. This is a coverage decision, not a forced generation format.
2. **Opening frame and spatial anchoring within D2:** establish the first
   visible frame, relevant subject positions, landmarks, camera side, body
   orientation, gaze, and prop state. Use grounded relative relationships;
   do not invent precise measurements or force an empty/person-filled opening.
3. **Optical-intent translation within D3:** translate photographic intent
   into observable perspective, subject scale, depth, and background results,
   then into model-executable wording. Lens and equipment labels remain
   optional aids, not guarantees.
4. **Exposure intent within D4:** select the primary exposure target and
   secondary information to protect as part of the existing source map.
   Face priority is conditional on the audience-information task.
5. **Conditional dialogue/audio within D4:** preserve exact supplied lines,
   speaker/listener roles, mouth movement, and sound hierarchy only when
   dialogue/audio is part of the approved handoff and supported by the model.
6. **Shot-boundary handoff within D5:** compare outgoing and incoming states
   across cuts, preserving only relevant spatial, action, gaze, prop, vehicle,
   and lighting anchors unless a discontinuity is approved.
7. **Reference scope within D6 and the shared Skill rules:** each reference
   controls only assigned attributes. Genuine same-attribute conflicts are
   surfaced rather than silently blended.

### Existing files refined

- `SKILL.md`: updated dynamic route and shared reference-authority principle.
- `references/37_DYNAMIC_SHOT_DECISION_ENGINE.md`: integrated all six
  enhancements into the original six decisions.
- `references/05_CINEMATOGRAPHY_AND_OPTICS.md`: strengthened observable
  optical-result reasoning.
- `references/08_VISUAL_CONTINUITY.md`: added explicit outgoing/incoming
  shot-state handoff.
- `references/09_VIDEO_PROMPT_ENGINEERING.md`: integrated coverage,
  first-frame, reference-scope, optical, audio, and continuity controls.
- `references/12_QUALITY_ASSURANCE_AND_REPAIR.md`: added targeted preflight
  and defect diagnosis for the new controls.
- `references/17_CAMERA_LIGHTING_INTEGRATION.md`: integrated exposure intent
  into the existing source-map logic.
- `references/18_MODEL_ADAPTATION.md`: made design-intent translation and
  reference authority operational.
- `references/19_GENERATION_BENCHMARK.md`: expanded independent-agent and
  footage validation criteria.
- `templates/shot_design_card.md`, `templates/shot_prompt_template.md`, and
  `templates/master_video_prompt_template.md`: added optional execution fields.
- README and Chinese quick start updated.

### Preserved

- Character-first static quality method.
- Environment-first static workflow and references 21–28.
- Balanced static dual-pass workflow and references 29–36.
- Governing information-first camera principle.
- Story-director / visual-director ownership boundaries.
- Original night-car casebook and bundled static samples.
- Dynamic six-decision architecture, conditional triggers, complexity gate,
  temporal state map, and night-car quality-design anchor.

### Validation boundary

CVS 1.3.2 documents a more complete dynamic execution-control method. This is
not proof that generated video quality has passed. Actual footage, repeated
scene reliability, cross-scene performance, and cross-model transfer remain
unverified until tested. Static acceptance remains separate and is not
reopened by this release.

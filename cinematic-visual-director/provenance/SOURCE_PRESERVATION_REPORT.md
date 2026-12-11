# CVS 1.4.0 — Source preservation and provenance report

## 1. Development baseline

- **CVS source:** `CINEMATIC_VISUAL_DIRECTOR_CVS_1.3.2.zip`
- **Story interface:** `Story_Director_Skill_2.2.0.zip`
- **Development basis:** a clean independent copy of CVS 1.3.2.
- **CVS 2.0.0:** explicitly not used as a development baseline, architecture, or accepted release.
- **GitHub:** source repository was inspected through the connected GitHub integration. No original repository files, branches, commits, or remotes were modified; nothing was pushed.

## 2. Source archive fingerprints

| Source | SHA-256 |
|---|---|
| CVS 1.3.2 ZIP | `f5b7e1030046976cc76278f16cd9c619ef8f516eb17d2b5f32a1248526026709` |
| Story Director 2.2.0 ZIP | `4ed5587eae8df1029a0ba802b4cd074f4227daa2f354ab15522bf7ddbfe2432b` |

The original CVS 1.3.2 `package_manifest.json` is preserved byte-for-byte at
`provenance/CVS_1.3.2_originals/package_manifest.json`.

## 3. Source integrity results

### CVS 1.3.2

- Original files: **70**.
- Original manifest SHA-256 entries: **69** (the manifest does not hash itself).
- Original manifest checks: **69/69 passed**.
- Original paths retained in CVS 1.4.0: **70/70 present**.
- Original files unchanged at their original paths: **55**.
- Original files deliberately updated: **15**.
- Exact original snapshots of updated files: **15/15 preserved** under
  `provenance/CVS_1.3.2_originals/` and verified against the source copy.
- Original static sample images: **5/5 byte-identical** to CVS 1.3.2.
- No original file was deleted.

### Story Director 2.2.0

- Files in source package: **32**.
- Manifest SHA-256 entries: **31** (the manifest does not hash itself).
- Manifest checks: **31/31 passed**.
- The 2.2.0 interface was reviewed for ACT-A/B/C, VIS, SRC-A/B/C/D,
  ISSUE-S/V/I/M, L1/L2/L3 diagnosis, physical continuity ownership,
  challenge/response, approval, and stopping rules.
- Story Director source files were not copied over or modified.

## 4. Files deliberately updated

The following original files were extended or updated. Their exact CVS 1.3.2
versions are archived under `provenance/CVS_1.3.2_originals/`.

1. `SKILL.md`
2. `README.md`
3. `QUICKSTART_ZH.md`
4. `VERSION.md`
5. `package_manifest.json`
6. `references/01_ROLE_AND_BOUNDARIES.md`
7. `references/02_DIRECTORIAL_DECISION_WORKFLOW.md`
8. `references/07_PRODUCTION_DESIGN_AND_ENVIRONMENT.md`
9. `references/10_STORY_DIRECTOR_HANDOFF.md`
10. `references/11_OUTPUT_FORMATS.md`
11. `references/15_VISUAL_DECISION_ENGINE.md`
12. `references/19_GENERATION_BENCHMARK.md`
13. `references/37_DYNAMIC_SHOT_DECISION_ENGINE.md`
14. `templates/shot_design_card.md`
15. `templates/story_director_handoff_template.md`

The changes are additive or targeted. They do not replace the original
photography, optics, lighting, material, environment, static-mode, balanced
mode, model-adaptation, QA/repair, Night Ride, example, or template knowledge.

## 5. New authored content

1. `references/38_VISUAL_CREATIVE_DIRECTION_AND_WORLD_RESEARCH.md`
   - independent visual concept creation;
   - open-brief and character/world entry;
   - canon-aware research and evidence separation;
   - world-consistent scene selection and concise art direction;
   - prompt-density and actual-generation rules.
2. `references/39_VISUAL_STORYTELLING_AND_PERFORMANCE.md`
   - visual discovery and shot-value complement;
   - action/reaction flow and camera/subject/environment movement separation;
   - ACT-A/B/C and VIS execution boundaries;
   - dialogue/listener performance, timecode restraint, and generated-motion review.
3. `examples/just_composition_v2_visual_case.md`
   - a source-bounded reconstruction of the V2 case, separating original story
     facts from later visual discoveries, approved execution revisions, and
     user-reported generation observations.

## 6. 《只是构图》 evidence boundary

The original story master and the later visual discussions were present in the
prior conversation history; the Library also contained the 12-shot storyboard
and V2.1 targeted revision notes. The case study records the original six-stage
story progression and Japanese dialogue available from those sources, then
separates the later visual motif, shot design, phone/timer continuity, and
user feedback.

The complete original master and the complete final V2.1 prompt were not
available as standalone files in the materialized case-file set. Therefore,
the new casebook explicitly identifies itself as a reconstruction, not a
verbatim archive. It records the known final-prompt structure and continuity
facts without pretending to contain the missing verbatim prompt body. This is
an evidence limitation, not a claim that those details were never discussed.

## 7. Validation boundary

Completed for this package:
- source archive and original manifest checks;
- original path and archived-original preservation checks;
- exact image asset preservation checks;
- package inventory and SHA-256 manifest generation;
- local reference/link and structural checks;
- ZIP integrity and extraction checks.

Not completed and **not claimed as passed**:
- independent cross-model A/B/C tests;
- actual image-generation benchmark of the new independent-creation route;
- actual video-footage benchmark of the new performance/storytelling route;
- repeated-scene reliability or general model-transfer validation.

The user-reported 《只是构图》 improvement is treated as one qualitative case
observation, not controlled causal proof. The A/B/C protocols are defined in
`references/19_GENERATION_BENCHMARK.md`; they must be run with independent
agents/models and actual outputs before any transfer claim is made.

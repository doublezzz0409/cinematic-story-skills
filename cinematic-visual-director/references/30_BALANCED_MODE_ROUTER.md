# 30 — Experimental balanced-mode router

## Status and scope

Balanced mode is introduced in CVS 1.3.0 as an **experimental static-image workflow**. The user has accepted the decision architecture, not certified universal image quality or cross-model portability. Do not claim that balanced mode is production-validated.

This reference routes static image tasks. It does not establish a validated balanced workflow for moving video, multi-shot continuity, or temporal focus transitions. Existing video workflows remain in force unless a separate dynamic benchmark is completed.

## 1. When balanced mode is appropriate

Use balanced mode only when all of the following are true:

1. A person and an environment both carry essential audience information.
2. Neither can be reduced to a disposable background or incidental scale reference.
3. The shot must preserve both the portrait quality standard and the environment quality standard at their intended image scales.
4. The overall director or task explicitly requests balanced treatment, or the information analysis clearly shows that both domains are co-essential.

Balanced does not mean 50 percent person and 50 percent environment. It does not mean equal sharpness, equal screen area, equal contrast, or equal detail density.

## 2. Routing table

| Route | Audience-information condition | Workflow |
|---|---|---|
| CHARACTER FIRST | Face, identity, expression, intimacy, performance, or person-led emotion is dominant; environment supports | Existing character-first path. Apply secondary-environment protection from 29. |
| ENVIRONMENT FIRST | Location, architecture, landscape, scale, spatial experience, or atmosphere is dominant; person supports | Existing environment-first path 21–28. Apply secondary-person protection from 29. |
| BALANCED EXPERIMENTAL | Person and environment both carry non-sacrificable information | Dual-pass workflow 31–35. |
| VIDEO / MOTION | Any of the above in moving footage | Existing video workflow. Balanced static design may inform a frame, but does not validate temporal behavior. |

A shot may contain both a person and a detailed environment while remaining character-first or environment-first. Do not over-route to balanced mode.

## 3. Mandatory dispatch questions

Before routing, answer:

1. What must the audience recognize first?
2. What is the primary emotional or narrative information?
3. What environmental information is essential, not decorative?
4. If the person became smaller or less readable, would the image fail?
5. If the environment became generic or unreadable, would the image fail?
6. Can one domain safely support the other, or are both co-essential?

If the answer to questions 4 and 5 is "yes", balanced mode is a candidate. If only one is "yes", use that domain's specialist mode and protect the other.

## 4. Balanced workflow dispatch

When balanced mode is selected, follow this sequence:

1. `29_GOVERNING_INFORMATION_AND_SUBJECT_PROTECTION.md`
2. `31_DUAL_PASS_PORTRAIT_DESIGN.md`
3. `32_DUAL_PASS_ENVIRONMENT_DESIGN.md`
4. `33_CINEMATIC_INTEGRATION_PASS.md`
5. `34_BALANCED_PROMPT_COMPILER.md`
6. `35_BALANCED_QA_AND_REPAIR.md`
7. `36_BALANCED_MODE_CASEBOOK.md` when a worked example helps.

Use `templates/portrait_pass_brief.md`, the existing `templates/environment_decision_record.md`, `templates/balanced_design_record.md`, `templates/integration_conflict_matrix.md`, `templates/balanced_qa_scorecard.md`, and `templates/balanced_static_prompt.md` as needed.

## 5. Explicit priority and user overrides

- Follow an explicit user-selected mode when it is feasible and does not contradict the intended information.
- If a user explicitly wants both domains preserved, do not silently downgrade one to secondary.
- If the user asks for an impossible combination at the requested image scale, explain the resolution or model constraint and propose a feasible framing. Do not claim all details can be equally resolved.
- If the user requests a no-human image, that is a hard constraint. Do not add people, silhouettes, human reflections, or incidental figures.
- If story facts or approved actions are ambiguous, ask only the one clarification that materially changes the result. Do not invent story content.

## 6. Important interpretation: passes are design passes, not image layers

The dual-pass architecture means:

- First, independently define the portrait quality and capture requirements.
- Second, independently define the environmental quality and spatial requirements.
- Third, reconcile them into one physically coherent camera, lighting, focus, exposure, and composition plan.
- Finally, generate one unified image unless the user explicitly requests a separate compositing workflow.

Do **not** imply that two separate images were generated and composited. Do not use "overlay" as a literal pixel-compositing instruction unless the task specifically asks for compositing and an appropriate tool is available.

## 7. Current validation boundary

The method has been explored through several user-directed static-image scenarios. The user accepted the dual-pass decision logic. This is not equivalent to a controlled A/B test, a universal portrait-quality pass, an environment-quality pass for every scene, or cross-agent validation. Record actual outputs and user feedback separately. See 35 and 36.

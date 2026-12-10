# 20 — Visual priority router (CVS 1.3)

## Scope and precedence

CVS 1.3 preserves the accepted character-first static workflow and the accepted environment-first static workflow. It adds an **experimental balanced static workflow** based on sequential portrait design, environment design, and one cinematic integration pass.

Balanced mode is experimental. The user accepted the decision logic, but cross-model portability, repeatability, and universal image-quality performance are not established. Do not describe it as production-validated.

Read `references/29_GOVERNING_INFORMATION_AND_SUBJECT_PROTECTION.md` before routing any still that contains both a person and an environment.

## Dispatch before designing

1. Determine the artifact: still / video / repair / assessment.
2. Lock user requirements and approved story facts: subject, location, time/weather, people allowed, references, aspect ratio, action, gaze, performance intent, and intended audience experience.
3. Decide what information the audience must receive. Do not classify by object presence alone.
4. Determine whether the person and environment are co-essential or whether one can support the other.
5. Route using explicit user preference first, provided the request is feasible. Otherwise route by the primary information requirement.

| Mode | Trigger | Required path |
|---|---|---|
| CHARACTER FIRST | Face, identity, expression, intimacy, performance, or person-led emotion is dominant; environment supports | Existing character-first path, especially 03, 04, 05, 06, 14, 15. Apply secondary-environment protection from 29. |
| ENVIRONMENT FIRST | Location, architecture, landscape, scale, spatial experience, atmosphere, disaster, geographic context, or location plate is dominant; person supports | 21–28. Apply secondary-person protection from 29. |
| BALANCED EXPERIMENTAL | Person and environment both carry essential information and neither may be reduced without damaging the image | 29–36. Execute portrait pass, environment pass, integration pass, prompt compilation, and separate QA. |
| VIDEO / MOTION | Any of the above in moving footage | Existing video workflow. The balanced static method may inform a keyframe, but it does not validate temporal behavior, focus pulls, or multi-shot continuity. |

## Mandatory routing questions

- What must the viewer notice or understand first?
- What is the primary emotional or narrative information?
- What environmental information is essential rather than decorative?
- Would the image fail if the person's identity or expression became unreadable?
- Would the image fail if the location became generic or unreadable?
- Can one domain support the other, or are both co-essential?

If only the person is indispensable, use character-first and protect the environment. If only the environment is indispensable, use environment-first and protect the person. If both are indispensable, balanced mode is appropriate.

## Balanced-mode interpretation

Balanced does not mean 50/50 screen area, equal sharpness, equal contrast, or equal detail density. It means preserving both the accepted portrait quality contract and the accepted environment quality contract at the intended image scale.

The passes are sequential **design analyses**, not separate image layers. The default output is one unified image with one physically plausible camera, one focus/depth strategy, and one shared lighting/exposure system. Do not claim two images were composited unless that operation was actually requested and performed.

## Preserve quality without forcing sameness

- Character-first standards in the existing references remain protected. Do not apply environment-first focus or grade defaults to a portrait task.
- Environment-first standards in 21–28 remain protected. Do not apply portrait bokeh or beauty-light defaults to an environmental task.
- Balanced mode inherits both standards, then reconciles camera, focus, light, exposure, composition, and spatial relationships. It does not average them.
- No global brightness increase or sharpening by default.
- Do not demand microscopic skin detail when the person's face is too small to resolve.
- A secondary subject must retain the information necessary for the shot to work, but need not have equal sharpness or screen area.

## Still output routing

For a still, use the relevant specialist workflow. Balanced mode should use `templates/balanced_design_record.md` internally and compile one prompt using `templates/balanced_static_prompt.md`. Do not force a long design report if the user asks directly for an image or prompt. Provide only a concise decision summary when useful.

## Video boundary

The balanced dual-pass architecture is currently documented for static images. Do not claim it solves motion, temporal focus transitions, changing occlusion, multi-shot continuity, or character/environment movement. For video, retain the established video workflow and use balanced still design only as a previsualization aid until a separate motion benchmark is completed.

## Validation boundary

Separate these statuses:
- decision-logic accepted;
- prompt-design pass;
- single-image conditional pass;
- repeated scene pass;
- cross-scene pass;
- cross-model transfer pass.

Do not promote one status into another. See 35 and 36.

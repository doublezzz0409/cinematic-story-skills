# 18 — Target-model and reference adaptation

## 1. Purpose

A professional visual design and a model-executable prompt are related but
not identical. Different image/video models interpret camera language,
reference images, first/last frames, dialogue, and multi-shot instructions
differently.

Use this reference whenever model-specific controls or supplied references
materially affect the task. Do not assume identical controls across platforms.

## 2. Separate design intent from model instruction

For each important visual requirement, keep three layers:

### A. Photographic design intent

The result the director wants: stable intimate close-up; near eye in focus;
natural facial proportions; readable relationship between two people;
compressed city background; face and environment held within a deliberate
exposure hierarchy.

### B. Observable image result

Describe what should be visible: camera distance; subject scale; perspective;
foreground/background relationship; depth-of-field behaviour; focus target;
source direction; tonal detail; and motion quality.

### C. Model instruction

Use the simplest language the target model is likely to execute: "close-up
from passenger side"; "keep the near eye sharp"; "the distant city appears
compressed behind the subject"; "warm dashboard light shapes the lower face";
"preserve the same face and clothing".

Do not force technical terminology when a visible result is clearer. The
model instruction should not be more complex than needed. Do not claim that
the model has a true optical, lighting, or camera control unless supported by
documentation or repeated testing.

## 3. Identify capabilities before relying on them

When known, record:
- maximum clip duration and aspect ratios;
- reference-image count and role behaviour;
- character consistency features;
- camera and motion control support;
- first-frame and last-frame support;
- dialogue and audio generation/lip-sync support;
- multi-shot sequencing;
- seed or variation controls;
- editing, extension, or continuation workflow.

If unknown, do not invent capabilities. Use model-neutral wording and state
uncertainty. A design intention may still be specified, but do not promise
that the model can obey it.

## 4. Simplify overloaded shots

If a model repeatedly fails:
- reduce simultaneous camera moves;
- reduce unnecessary focus transitions;
- simplify complex hand-object contact;
- separate a sequence into shorter shots if the approved story structure
  allows and the overall director approves any story-affecting change;
- strengthen correctly scoped identity references;
- avoid unnecessary camera-angle changes;
- make the primary action and opening state unambiguous.

Preserve the story result. Simplify execution, not story content.

## 5. Reference-image discipline

State exactly what each reference controls:
- identity only;
- wardrobe only;
- environment/location only;
- prop or vehicle design only;
- style/visual treatment only;
- composition or first-frame layout only.

Do not let one reference image unintentionally control unrelated details.
When only character references are supplied, do not imply that a location
reference exists.

## 6. Reference scope and authority

This rule applies to static images and video.

| Reference type | Default authority | Does not automatically control |
|---|---|---|
| Character reference | identity anchors: face, hair, distinguishing features, body/identity cues | location, camera angle, framing, pose, story action, unrelated wardrobe |
| Wardrobe reference | clothing design and specified accessories | face identity, location, camera, action |
| Environment reference | location identity, architecture, spatial design, materials | final camera position, framing, subject pose, story action |
| Prop reference | object's appearance, construction, relevant state | who uses it, action, camera composition |
| Vehicle reference | vehicle design and relevant visible features | camera position, route, actor blocking |
| Style reference | explicitly assigned colour, contrast, texture, or photographic treatment | identity, plot, action, location facts |
| Composition / first-frame reference | layout and opening arrangement, only when explicitly assigned | identity or story details not shown/assigned |

The user’s explicit assignment overrides these defaults. A reference has no
automatic authority outside its assigned scope. Do not copy unrelated
background, pose, text, or composition from an identity reference.

### Conflict handling

1. First check whether the references actually conflict within the same
   attribute. Different references may control different domains without
   conflict.
2. Follow an explicit user-designated primary reference or priority.
3. If two references conflict on the same important property and no priority
   is given, identify the conflict and ask the overall director to resolve it.
4. Do not average, blend, or silently choose between contradictory
   identity, wardrobe, environment, or composition instructions.
5. If the conflict is immaterial to the requested shot, keep each reference
   within its own scope and proceed without expanding the issue.

Record a compact mapping such as:
"Ref A: character identity only; Ref B: environment architecture only;
Ref C: wardrobe only; no reference controls camera composition."

## 7. Prompt priority

Put the highest-risk requirements early. The order depends on audience
information, but commonly includes:
1. correct characters and identity;
2. exact approved action and dialogue;
3. first-frame spatial arrangement and camera position;
4. primary camera task and observable optical result;
5. focus and exposure intent;
6. lighting and material detail;
7. background and decorative detail.

For an environment-first shot, the environment anchor may move earlier.
Priority follows the shot's information task, not a fixed people-first rule.

## 8. Generation workflow

If the model supports separate clips:
- generate each shot or short beat separately when this best protects
  execution and continuity;
- keep identity, reference scope, and relevant spatial anchors stable;
- use the prior clip's final frame only when the user intends direct
  continuation and the model supports that workflow;
- inspect the transition between clips.

If the model supports a full multi-shot sequence:
- clearly label shot boundaries and each shot's opening state;
- keep the global look stable;
- avoid overloading each shot with multiple simultaneous actions;
- preserve outgoing/incoming state across cuts.

Do not assume that a multi-shot feature exists or that it guarantees
continuity.

## 9. Model-specific learning log

Record:
- model and version;
- date of test;
- prompt and Skill version;
- reference images and assigned scopes;
- first-frame and shot-structure method used;
- successful instructions and ignored instructions;
- recurring defects and reliable workarounds.

Do not turn a single lucky generation into a universal rule.

## 10. Adaptation verdict

Classify each important instruction:
- reliable in this model;
- partially reliable;
- untested;
- repeatedly ignored;
- unsupported.

This helps distinguish a weak visual design from a model capability limit.

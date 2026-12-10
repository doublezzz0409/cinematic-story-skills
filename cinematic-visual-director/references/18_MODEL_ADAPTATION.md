# 18 --- Target-model adaptation

## 1. Purpose

A professional visual design and a model-executable prompt are related
but not identical. Different video models interpret camera language,
reference images, dialogue, and multi-shot instructions differently.

Do not assume identical controls across platforms.

## 2. Separate design intent from model instruction

For each shot, keep two layers:

### Design intent

The photographic result desired: - stable close-up; - near eye in
focus; - warm dashboard source; - cool window ambience; - controlled
push-in; - face identity preserved.

### Model instruction

The simplest language the target model is likely to execute: - "close-up
from passenger side"; - "keep the near eye sharp"; - "warm dashboard
light on the face"; - "cool city light through the window"; - "slow
gentle push-in"; - "preserve the same face and clothing".

The model instruction should not be more complex than needed.

## 3. Identify capabilities before relying on them

When known, record: - maximum clip duration; - aspect ratios; -
reference-image count and role; - character consistency features; -
camera control support; - first/last frame support; - dialogue and audio
generation; - multi-shot sequencing; - seed or variation controls; -
editing / extension workflow.

If unknown, do not invent capabilities. Use model-neutral wording.

## 4. Simplify overloaded shots

If a model repeatedly fails: - reduce simultaneous camera moves; -
reduce the number of focus transitions; - simplify complex hand-object
contact; - separate a long sequence into shorter shots if the workflow
allows; - use stronger identity references; - avoid unnecessary
camera-angle changes; - make the primary action unambiguous.

Preserve the story result. Simplify only the execution.

## 5. Reference-image discipline

State exactly what each reference controls: - identity only; - wardrobe
only; - environment only; - prop design only; - composition / first
frame only.

Do not let one reference image unintentionally control unrelated
details.

When only character references are supplied, do not imply that a
location reference exists.

## 6. Prompt priority

Put the highest-risk requirements early: 1. correct characters and
identity; 2. exact approved action and dialogue; 3. camera position and
primary movement; 4. focus target; 5. lighting and exposure; 6. material
detail; 7. background and decorative detail.

This order may change if a shot is primarily an environment reveal or
prop insert.

## 7. Avoid unsupported technical claims

Do not assume a model can accurately emulate: - a named camera body; - a
specific lens coating; - a precise aperture; - a true optical rack
focus; - physically correct global illumination; - exact shutter
behavior; - exact motion blur characteristics.

Use such terms only as visual guidance, and pair them with visible
outcomes.

## 8. Generation workflow

If the model supports separate clips: - generate each shot or short beat
separately; - keep identity and continuity anchors stable; - use the
prior clip's final frame only when the user intends direct continuation
and the model supports it; - inspect the transition between clips.

If the model supports a full multi-shot sequence: - clearly label shot
boundaries; - keep the global look stable; - avoid overloading each shot
with multiple simultaneous actions.

## 9. Model-specific learning log

Record: - model and version; - date of test; - prompt version; -
reference images used; - successful instructions; - ignored
instructions; - recurring defects; - reliable workarounds.

Do not turn a single lucky generation into a universal rule.

## 10. Adaptation verdict

Classify each instruction: - reliable in this model; - partially
reliable; - untested; - repeatedly ignored; - unsupported.

This helps distinguish a weak visual design from a model capability
limit.

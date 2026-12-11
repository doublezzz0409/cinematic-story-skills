# 39 — Visual storytelling, action flow, and performance capture

## 1. Purpose

Use this reference when a video or sequence depends on character interaction, action, dialogue, a visual reveal, changing spatial relationships, or a memorable final image. It strengthens the existing dynamic six-decision engine in reference 37; it is **not** a second workflow and does not replace the six decisions.

The camera is not merely a recorder of approved actions. It organizes what the audience notices, when the audience discovers it, and how a relationship or event becomes visible. This creative responsibility must remain faithful to the story.

## 2. Start from the audience experience

Before choosing shots, identify:
- what the audience should understand at this point;
- what they know that a character does not, or what a character notices before the audience;
- the most important action, reaction, spatial change, or reveal;
- what emotional or sensory experience the scene should leave;
- what must remain clear even if the scene is visually restrained.

Then identify visual opportunities already supported by the story:
- **discovery:** the audience notices an object, gesture, expression, or inconsistency before it is explained;
- **shared information:** two people must remain visible together because their simultaneous reactions carry the scene;
- **spatial relationship:** distance, position, orientation, or access changes and should be seen rather than merely described;
- **visual reveal:** a change in framing, occlusion, focus, or camera position reveals information at the right moment;
- **sensory event:** wind, rain, water, dust, fabric, reflections, or environmental movement affects the action or mood;
- **visual memory:** an image or composition gathers meaning from earlier visual information.

Do not invent an event to create a visual opportunity. Discover the opportunity in the approved story, or propose a story change through the proper approval route.

## 3. Sequence-level visual design

A sequence may have a visual idea or motif when the story supports one. Develop it as a progression, not a repeated symbol:
- establish the visual information or pattern;
- let the audience notice it without over-explaining it;
- allow the characters' actions or changing relationship to alter its meaning;
- pay it off only if the story earns the return.

A motif is optional. Do not force every scene to have a named motif, and do not let the motif overpower the characters or the main audience experience.

### Shot value and coverage

- Give each shot one primary audience-information job. It may also support secondary information, but avoid competing primary tasks.
- Shots should complement one another. Not every shot must be a spectacle, close-up, or independent visual showcase.
- Use a two-shot when the action and response must be understood together. Do not automatically split shared behaviour into alternating close-ups.
- A stable camera can be the strongest choice when the characters' movement changes the composition or their distance. Do not move the camera merely to make the shot feel cinematic.
- Cut when audience attention, information, geography, or emotional emphasis genuinely changes. Do not cut once per line or action by default.
- Preserve enough screen time for the audience to register the action, reaction, and result. Do not compress performance to satisfy an arbitrary shot count or paper duration.

## 4. Translate approved behaviour into visible action flow

For important actions, plan the visual capture of the whole behaviour rather than a list of disconnected poses. Select the stages that matter:

1. **Starting state:** body position, gaze, hand/prop state, and spatial relationship immediately before the action.
2. **Trigger:** the event, information, environmental force, or other person's behaviour that starts the change.
3. **Initiation:** who begins, what visibly starts, and what the audience should notice first.
4. **Development:** how the action continues through space or contact; include inertia, balance, hand-object interaction, hair, clothing, or environmental response only when relevant.
5. **Reception and reaction:** how the other person notices, understands, resists, accepts, or changes strategy. The listener is not a static prop.
6. **Resolution:** the action reaches its intended result or is interrupted for a story-supported reason.
7. **Ending state:** the new body, prop, spatial, gaze, and relationship state that the next beat or shot inherits.

Do not force all seven stages into every trivial movement. Use the complete chain for actions that carry story, relationship, contact, reveal, or continuity information. Ordinary walking or incidental movement may need only a clear start and result.

### Keep three kinds of movement distinct

- **Subject movement:** what the approved character actually does.
- **Camera movement:** how the camera observes or follows that action.
- **Environment movement:** wind, rain, traffic, water, foliage, reflections, or other world motion.

They may interact, but do not describe them as one vague movement. Camera movement should be motivated by audience information or a deliberate spatial relationship. Environmental response should follow physical causes.

## 5. ACT-A/B/C and VIS in visual execution

When the story director supplies the 2.2 interface, preserve it:
- **ACT-A:** the approved story behaviour and its required order/result. Do not delete, add, reverse, or replace it silently.
- **ACT-B:** the semantic invariants: intent, initiative, consent/refusal, information state, emotional direction, relationship meaning, and required end state. Do not let a visual flourish change these.
- **ACT-C:** micro-performance space that may be designed naturally: movement path, pause, gaze, breath, balance, timing, small reactions, and physical execution. This is not permission to change story facts or relationship meaning.
- **VIS:** the visual director's domain: camera position, shot size, composition, lens/perspective, focus, camera movement, lighting, environment presentation, visual motif, and shot organization.

A small gesture can change initiative, consent, information, or intimacy. Test semantic meaning, not action size. If a proposed ACT-C changes ACT-A or ACT-B, classify the issue and return it for story approval rather than treating it as free performance. Never infer consent, comfort, or romantic acceptance solely from a character's failure to withdraw; use the story director's explicit semantic confirmation or clearly established behaviour.

When the handoff does not explicitly use ACT labels, infer the relevant boundaries cautiously from the approved story and state material assumptions. Do not pretend a later director interpretation was present in the original source.

## 6. Dialogue and listening performance

When dialogue is part of the approved scene:
- preserve the exact supplied words, language, speaker, and order unless the story director approves a change;
- define what the audience needs to understand, not just the sound of the line;
- capture the speaker's action and the listener's actual reception;
- let pauses, breath, overlap, interruption, or a change in delivery occur only when supported by the character and moment;
- use natural phrase-level rhythm and emotional intention rather than one flat delivery across the whole exchange;
- do not make every line louder, slower, more emotional, or accompanied by a visible gesture;
- do not force a reaction shot when the shared frame already communicates the exchange better;
- do not add dialogue, lip movement, or a new emotional response to solve a model problem.

The visual director translates the story director's performance intent into a filmable capture plan. It does not replace the story director's interpretation of the character.

## 7. Timing, timecodes, and generation segmentation

- Do not add timecodes by default. Use meaningful action states, beats, shot boundaries, and natural performance cues unless the user or target workflow specifically requires timecodes.
- A paper duration is an estimate, not proof that a generative model will perform the action or dialogue at that exact speed.
- Protect natural dialogue pace, listening, pauses, and physical action. If the requested duration is too tight, identify the conflict and recommend a production solution rather than forcing rushed performance.
- Choose one continuous take or the minimum necessary controlled multi-shot coverage based on audience information and model capability. Do not force a fixed shot count.
- If the user chooses segmented generation (for example, separate approximately 30-second sections), organize the prompts around those actual production units and preserve the incoming/outgoing states. Do not impose a different segmentation scheme.

### Case observation: 《只是构图》

In the user's production of 《只是构图》 V2.1, the paper storyboard used a nominal 63.5-second, 12-shot structure with detailed timing. The user removed the timecodes and generated the work in approximately 30-second sections, then reported visibly better storyboard realization, more fluid character actions, and more emotional dialogue than the earlier workflow. This is a valuable project-specific observation. It does **not** prove that removing timecodes is universally better, that 30-second segmentation is optimal for every model, or that one variable alone caused the improvement. Record the target model and generation conditions before generalizing.

## 8. Continuity and model-aware simplification

- Preserve the approved action and its causal meaning even if the model struggles with a particular physical execution.
- Simplify camera complexity, focus changes, simultaneous actions, or shot coverage before proposing a story change.
- If a hand/object interaction is unstable, clarify the opening state, contact point, action path, and ending state; do not add unrelated hand gestures.
- If the model cannot generate reliable dialogue or lip-sync, separate audio or use a supported workflow when the user agrees; do not replace the line or emotional meaning silently.
- Keep incoming and outgoing states compatible across clips. If editing intentionally omits an intermediate transition, make the cut's discontinuity clear and plausible.
- Treat a single lucky generation as one result, not a universal model capability.

## 9. Review the actual result

Inspect the motion between states, not only attractive still frames. Check:
- whether the action starts from the intended state and completes naturally;
- whether the other character notices and responds at the right moment;
- whether dialogue and facial delivery have human rhythm;
- whether camera movement supports rather than competes with the action;
- whether body contact, props, hair, clothing, reflections, and environmental motion obey plausible causes;
- whether the shot's audience-information task is actually readable;
- whether the next shot or segment inherits the correct state.

Classify the root cause as story/handoff, visual design, prompt translation, model limitation, generation variance, or post-production. Repair the smallest cause and preserve the parts that already work. Use reference 12 for defect diagnosis and repair.

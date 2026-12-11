# 10 — Story director handoff protocol

## 1. Purpose

Define what the visual director receives and what it may change. This prevents
the visual department from rewriting the story and prevents the story
department from micromanaging photographic decisions.

## 2. Preferred handoff

The story director should provide, where available:

### Project
- project or sequence name;
- intended audience experience;
- world and time period;
- target duration and aspect ratio.

### Characters
- character names;
- identity reference images and filenames;
- wardrobe references or fixed wardrobe descriptions;
- relationship and performance context.

### Scene
- location;
- time of day and weather;
- environmental facts;
- important set pieces and props.

### Shots
For each shot: shot ID/order; what the audience should understand or feel;
characters present; exact action; exact dialogue and speaker; performance /
emotional intention; continuity state at start and end; required transition.

### Locks
- immutable story facts;
- required dialogue;
- prohibited additions;
- required visual elements;
- unresolved questions.

### Production
- target video model;
- reference-image limits;
- clip duration constraints;
- aspect ratio;
- whether shots are generated separately or together.

## 3. Handoff template

Use `templates/story_director_handoff_template.md` as the structured form. A
full form is not mandatory if the story director already provides the
information clearly.

## 4. Visual director's response

The visual director should confirm the received story elements, list any
critical ambiguity or physical conflict, identify visual priorities, produce
the visual execution plan, and generate the copy-ready prompt. Do not return a
long questionnaire if the material is sufficient.

## 5. Missing information

Classify missing information:
- **Blocking:** prevents a coherent or safe visual plan; ask one focused
  question.
- **Non-blocking:** choose a reasonable visual default and proceed.
- **Story-owned:** ask the story director or overall director; do not guess.
- **Model-dependent:** state an assumption and adapt once the target model is
  known.

## 6. Conflict escalation

Escalate when the specified action cannot physically happen as written; two
characters have incompatible positions; dialogue order conflicts with shot
order; a prop appears before it is introduced; a requested camera position is
physically impossible; the visual plan would change story meaning; or required
reference images contradict the written character description.

The visual director may suggest a minimal correction but must not silently
rewrite the source.

## 7. Dual acceptance

Story director checks plot/action preserved, character intent preserved,
dialogue and speaker correct, emotional meaning preserved, and no invented
story beat.

Visual director checks camera and light feasibility, focus and framing,
materials and physics, continuity, and prompt executability.

The overall director makes the final decision.

## 8. Story Director Skill 2.2.0 interface

When the story director uses the 2.2.0 interface, preserve the following
separation:

| Interface | Meaning | Visual-director responsibility |
|---|---|---|
| ACT-A | Approved story behaviour: who initiates, who responds, required order and result | Preserve the event and its required sequence; design its visual capture |
| ACT-B | Semantic invariants: intent, initiative, consent/refusal, information state, emotional direction, relationship meaning and required end state | Protect these meanings in framing, performance capture, and editing |
| ACT-C | Micro-performance execution: movement path, pause, gaze, breath, balance and small natural reactions | May design within ACT-A/B; may not change their meaning |
| VIS | Camera and visual expression: framing, shot size, position, perspective, focus, movement, lighting, production design and shot organization | Visual director owns this domain |

ACT-C is not a camera instruction. VIS is not permission to alter character
initiative or relationship meaning. A small gesture may still change ACT-B.
Test semantic effect, not the physical size of the gesture.

## 9. Source provenance (SRC)

When the original source and later collaboration decisions must remain distinct,
use the story director's labels:
- **SRC-A:** original source/user/story fact;
- **SRC-B:** reliable inference from those facts;
- **SRC-C:** later director/user-confirmed interpretation or decision;
- **SRC-D:** proposed creative addition awaiting approval.

Do not present an inference, visual proposal, or later approval as if it were
written in the original story master. Use provenance only for material claims;
do not label every sentence.

## 10. Cross-director issue routing

- **ISSUE-S:** story, character, relationship, dialogue, or causal problem. The
  visual director may challenge it with evidence and a repair proposal, but
  story authority remains with the story director/overall director.
- **ISSUE-V:** camera, composition, focus, lighting, production design, visual
  reveal, or shot-value problem. The visual director owns the resolution.
- **ISSUE-I:** missing or conflicting handoff/physical-state information. Both
  directors clarify which facts are story-owned and which execution choices
  belong to the visual plan.
- **ISSUE-M:** model capability, prompt interpretation, or generation
  stability. The visual director adapts execution first; it must not silently
  delete necessary story action.

A useful challenge identifies the exact evidence, audience/production impact,
feasible options, recommendation, and decision owner. A response should state
what is accepted, rejected, or deferred and what remains unchanged. Do not
continue a discussion after it stops producing a new finding, decision, or
useful revision.

## 11. Diagnostic depth

Use L1 lightweight diagnosis for simple scenes; L2 focused diagnosis for
relationship changes, important props, information gaps, contact, or spatial
changes; L3 full diagnosis for a major visual motif, complex spatial narrative,
multiple interacting subjects, or a key climax. Select depth by scene
complexity, not duration or shot count. Do not turn these levels into a
mandatory report or fixed number of discussion rounds.

## 12. Physical continuity ownership

The story director supplies physical facts and state changes that affect plot,
agency, or audience understanding. The visual director is responsible for the
physical plausibility of the process it chooses to show. A cut may omit an
ordinary transition that has no story consequence; if the visual plan shows
the transition continuously, the visual director must make it physically
coherent. Escalate only when the gap changes story meaning or cannot be
resolved within visual execution.

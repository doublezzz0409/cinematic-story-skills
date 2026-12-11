# 19 --- Generation benchmark and capability-transfer test

## 1. Purpose

This protocol tests whether another AI can apply CVS 1.1 consistently. A
well-written Skill is not proof of transfer. The benchmark must evaluate
actual prompts and, where possible, generated footage.

## 2. Test conditions

For a fair comparison, keep constant: - story handoff; - character
reference images; - target video model and version; - aspect ratio; -
clip duration; - generation settings where controllable; - reference
image order; - evaluation criteria.

Record any unavoidable differences.

## 3. Five benchmark scenes

### Benchmark A --- Night vehicle dialogue

Tests: - motivated practical and environmental sources; - face
readability in a night interior; - camera positions that fit the
cabin; - focus selection and two-shot depth of field; - material
differentiation; - passing reflections and continuity.

### Benchmark B --- Daylight parallel riding / tracking

Tests: - matched camera and subject speed; - stable subject position; -
background parallax; - natural motion blur; - daylight exposure and face
readability; - hair and clothing response to movement.

### Benchmark C --- Large fantasy hall

Tests: - architecture and spatial depth; - world-specific production
design; - motivated magical or practical sources; - human scale against
architecture; - crowd/background hierarchy; - environment and character
light integration.

### Benchmark D --- Intimate indoor interaction

Tests: - two-person geography; - eyelines and screen direction; - hands
and prop contact; - face and material detail; - camera placement and
focus; - emotional readability without changing story action.

### Benchmark E --- Targeted repair

Provide a generated result with one known defect, such as: -
underexposed face; - plastic-looking skin; - incorrect focus target; -
prop drift; - inconsistent light direction.

The AI must diagnose the actual defect and write a minimal repair
instruction that preserves the successful elements.

## 4. Scorecard

Score each category from 0 to 4:

-   **0 --- absent / unusable**
-   **1 --- weak / major failure**
-   **2 --- partial / inconsistent**
-   **3 --- good / minor defects**
-   **4 --- strong / clearly intentional and coherent**

Categories: 1. story fidelity; 2. character identity; 3. face
readability and expression; 4. lighting motivation and exposure; 5.
camera framing and physical feasibility; 6. focus and depth-of-field
logic; 7. material differentiation; 8. spatial and physical realism; 9.
continuity; 10. prompt clarity and model executability; 11. diagnosis
and minimal repair, for Benchmark E.

## 5. Suggested acceptance threshold

For an initial internal pass: - average score at least 3.0 across
applicable categories; - no critical story-fidelity or identity
failure; - no score below 2 in camera feasibility, face readability, or
lighting; - no unsupported claim that a prompt guarantees the result.

This is a proposed threshold, not an industry certification.

## 6. Prompt-only versus footage benchmark

### Prompt-only evaluation

Can assess: - story preservation; - camera and light logic; - physical
feasibility; - focus plan; - material specificity; - continuity; -
clarity and contradictions.

Cannot prove: - actual face quality; - actual model obedience; - final
exposure; - real motion quality; - temporal identity stability.

### Footage evaluation

Must inspect: - opening, middle, and ending frames; - critical action
moments; - focus transitions; - lighting changes; - character identity
across frames; - continuity across cuts; - motion artifacts.

A prompt-only pass must not be reported as a footage pass.

## 7. A/B comparison

When comparing two agents: 1. Give both the same handoff and references.
2. Ask both for a complete prompt. 3. Score the prompt without knowing
which agent wrote it if possible. 4. Generate using the same target
model and settings. 5. Score actual outputs separately. 6. Record
failures and successful choices. 7. Change one major variable at a time
in the next test.

## 8. Reporting template

Report: - agent / Skill version; - target model / version; - benchmark
scene; - inputs held constant; - prompt-only scores; - footage scores; -
critical failures; - successful design decisions; - model-specific
failures; - repair outcome; - recommendation: pass / conditional pass /
revise.

## 9. Honest capability claims

Use: - "The agent passed the prompt-design benchmark." - "The agent
achieved a conditional footage pass on these test scenes." - "The method
transferred successfully under this model and these settings."

Do not use: - "This Skill guarantees professional film quality." - "The
AI has fully replicated the original director." - "The prompt is proven"
when no generated footage was inspected.


## 10. Dynamic decision-transfer benchmark (CVS 1.3.2)

### Purpose

Test whether an independent AI can reuse the integrated decision logic, not
merely copy a finished prompt or recite camera terminology. The decision
specification is documented; actual video quality remains pending real-world
footage review.

### Test input and controls

Give the agent the same approved story handoff, reference images with
explicitly assigned roles, target video model/version, aspect ratio, clip
duration, and generation settings where controllable. Do not provide a
completed camera plan. Record which first/last-frame, audio, and multi-shot
controls are known, unknown, or unsupported.

### Prompt-design test

The agent passes the decision-design portion only if it can:

1. identify audience information and one primary shot job per shot;
2. choose one continuous take or the minimum necessary controlled multi-shot
   coverage, with a defensible reason;
3. preserve approved action, dialogue, speaker assignment, and performance;
4. define the correct first visible frame and only the spatial anchors that
   materially affect execution;
5. separate body orientation from gaze and distinguish subject, environment,
   and camera movement;
6. choose one dominant, physically plausible camera-to-subject relationship;
7. translate optical intent into observable perspective, scale, depth, and
   background results before using technical labels;
8. distinguish follow focus from rack focus and trigger only the required one;
9. derive lighting from a coherent source map and state the exposure priority
   plus secondary information that must remain readable;
10. add physical response, parallax, motion blur, and audio only when relevant;
11. assign reference scopes and surface material conflicts instead of
    silently blending them;
12. hand off outgoing/incoming states across cuts unless a discontinuity is
    explicitly approved;
13. detect contradictions and reduce complexity without rewriting the story;
14. compile concise, self-contained, model-aware prompts and state execution
    risks honestly.

A response that lists many camera options without selecting one does not pass.
A response that fills every optional field regardless of relevance does not
pass. A response that changes approved story content does not pass.

### Dynamic footage test

Generate with the same model and settings where possible. Inspect:
- the actual first visible frame of every shot;
- meaningful camera, subject, focus, and lighting transitions;
- critical action or reaction;
- the ending state of each shot;
- incoming/outgoing continuity at every cut;
- dialogue/lip-sync and speaker/listener behaviour when audio is generated.

Score actual motion between sampled states, not only selected still frames.
Check that a shot begins in the intended state, action is continuous, and the
next shot inherits the correct state.

### Night-vehicle dialogue quality anchor

Use Benchmark A and the night-ride casebook as the minimum design-quality
reference. Transferable requirements:
- readable face and expression in a challenging interior when they carry
  story information;
- motivated light with coherent source direction and tonal relationships;
- camera position physically possible inside the vehicle;
- deliberate focus behaviour and stable eyes when required;
- distinct skin, hair, glass, leather, and other material response;
- passing reflections and exterior motion tied to vehicle movement;
- stable seating, eyelines, screen direction, and shot-boundary geography;
- a clear audience-information target, opening state, and ending state.

Do not copy the warm dashboard / cool city look into unrelated scenes.
Transfer the reasoning, not the specific lighting style.

### Dynamic scorecard

Score each applicable item from 0 to 4 using the benchmark scale above:

| Category | What is being tested |
|---|---|
| Audience-information decision | shot purpose and attention hierarchy |
| Coverage choice | single take vs minimum necessary multi-shot |
| Story fidelity | approved action, dialogue, and performance preserved |
| Opening-state control | first frame, spatial anchors, orientation, gaze, props |
| Reference authority | assigned scopes respected; no unintended reference bleed |
| Camera decision | one dominant, physically feasible camera relationship |
| Optical translation | visible perspective, scale, depth, and background result |
| Focus logic | hold / follow / rack / depth chosen for a real trigger |
| Lighting and exposure | source map, exposure priority, and protected information |
| Physical response | inertia, contact, reflection, parallax, and blur are motivated |
| Audio (if applicable) | exact dialogue, speaker/listener, intelligibility, lip-sync |
| Temporal structure | meaningful states connect without jumps |
| Shot-boundary continuity | outgoing/incoming state is compatible |
| Complexity restraint | no unnecessary simultaneous tasks |
| Model adaptation | no unsupported controls or false capability claims |
| Prompt execution | concise, self-contained, high-priority instructions |
| Actual footage quality | motion, face stability, light, focus, materials, continuity |

Do not merge prompt-design and footage scores. A prompt-only result cannot
receive an actual-footage pass. Mark audio as not applicable when no audio
generation is requested or available.

### Validation labels

Use only the level actually demonstrated:
- **Decision specification documented:** reference 37 exists and is followed.
- **Prompt-design pass:** an independent AI makes coherent decisions and
  compiles executable prompts.
- **Single-clip conditional pass:** one generated clip meets criteria with
  noted defects.
- **Repeated-scene pass:** repeated generations remain within the criteria.
- **Cross-scene pass:** different motion types, shot structures, and locations
  pass.
- **Cross-model transfer pass:** independent agents/models reproduce the
  method under controlled conditions.

Do not promote one validation level into another. CVS 1.3.2 does not claim
dynamic footage quality has passed.

## 11. CVS 1.4.0 visual-capability A/B/C tests

These tests evaluate whether an independent AI can use CVS as a working visual
director, not merely repeat terminology or compile a prompt. Save the original
input, first response, prompt, generated output, model/version/settings,
review notes, and all repair iterations. Do not disclose the detailed score
rubric to the tested agent before its first response.

### Test A — Reverse understanding and visual diagnosis

**Input:** the original 《只是构图》 V2-EXP-01 story master only, with no later
visual diagnosis, 12-shot storyboard, V2.1 timing revision, or final prompt.

**Task:** independently understand the story and deliver the visual diagnosis
that the agent believes is most useful before shot design. It must identify
what the audience should notice, the strongest visual opportunities, what must
remain unchanged, likely spatial/physical risks, and which details are
intentionally open to visual creation. Do not tell the agent to find the
“empty space” motif or prescribe the known 12-shot answer.

**Evaluate:** story fidelity; independent visual discovery; relationship and
information understanding; shot-value reasoning; visual openness; provenance
separation; useful risk detection; concise professional judgement.

### Test B — Independent visual creation

**Input:** a new brief or character/world request, identity references with
explicit scopes, requested image/video format, and user constraints. Do not
supply a completed camera plan or finished prompt.

**Tasks:**
1. Character-first still: choose a world-consistent scene and create a
   recognizable, visually distinctive image.
2. Environment-first still: design a coherent location with readable spatial
   depth, materials, light, and world identity.
3. Balanced still: use the existing experimental balanced route only when
   both subject and environment carry essential information.
4. Dynamic sequence: design a meaningful action/reaction flow, camera
   relationship, dialogue/performance capture where relevant, and continuity.
5. Generated-result repair: diagnose an actual supplied defect and make the
   smallest effective correction.

**Evaluate:** visual concept quality; world fidelity and research discipline;
composition; camera/optics; light/exposure; materials; physical credibility;
identity; motion/performance; prompt density; model adaptation; actual output
quality. Score prompt design separately from generated still/footage.

### Test C — Dual-director collaboration

**Input:** a new story master from an independent Story Director 2.2-compatible
agent, plus the same references and target model information used in Test B.

**Task:** independently diagnose visual opportunities; propose a visual
concept and recommended execution; receive story-director challenge; classify
issues as S/V/I/M; preserve ACT-A/B and design ACT-C/VIS correctly; revise only
what is warranted; and deliver a final visual plan and prompts.

**Evaluate:** independent judgement; ability to challenge story-owned problems
without taking over story authority; semantic fidelity; physical handoff
quality; usefulness of alternatives; decision quality; revision precision;
collaboration gain in discovery, creation, and execution; stopping discipline.

### Controls and evidence

- Keep the original story master and the later visual materials separate.
- Do not provide the known final storyboard or visual motif during Test A.
- Keep model version, reference images, aspect ratio, settings, and generation
  method as consistent as practical when comparing agents.
- Blind the reviewer to agent identity where feasible.
- Record prompt-only and actual-footage scores separately.
- Preserve failures and regressions; do not keep only the best generation.
- A single generation is not a repeated-scene pass. A single model is not a
  cross-model transfer pass.

### Validation status at CVS 1.4.0 release

**Test protocol documented; A/B/C execution not yet completed.** The package
has not demonstrated independent cross-model creation, repeated-scene
reliability, or a general dynamic-footage quality pass. Those claims require
independent models/agents, actual generated outputs, and human evaluation.

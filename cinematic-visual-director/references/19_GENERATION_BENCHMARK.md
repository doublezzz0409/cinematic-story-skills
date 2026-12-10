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


## 10. Dynamic decision-transfer benchmark (CVS 1.3.1)

### Purpose

Test whether an independent AI can reuse the **decision logic**, not merely
copy a finished prompt or recite camera terminology. The user has accepted
the dynamic decision architecture as a design direction; real-world video
quality remains pending the user's production evaluation.

### Test input

Give the agent the same approved story handoff, references, target video
model/version, aspect ratio, and clip duration. Do not give it a completed
camera plan. Ask it to design one shot using reference 37.

### Prompt-design test

The agent passes the decision-design portion only if it can:

1. identify the audience information and one primary shot job;
2. preserve the story-approved start, action/path, critical event, and end;
3. choose one dominant, physically plausible camera-to-subject relationship;
4. distinguish follow focus from rack focus and trigger only the required one;
5. derive lighting changes from a source map and actual movement;
6. add physics, parallax, and motion blur only when caused by the movement;
7. use a compact temporal state map without inventing timecodes or story beats;
8. detect contradictions and reduce complexity without rewriting the story;
9. compile one concise, self-contained, model-aware shot prompt;
10. state risks and validation limits honestly.

A response that lists many camera options without selecting one does not pass.
A response that fills every field regardless of relevance does not pass.
A response that changes the approved action does not pass.

### Dynamic footage test

Generate with the same model and settings where possible. Inspect:
- opening state;
- meaningful camera / subject transitions;
- focus or lighting transition cues;
- critical action or reaction;
- ending state;
- adjacent-shot boundaries where relevant.

Score actual motion, not only selected still frames. Check whether the in-between
movement is continuous and physically plausible.

### Night-vehicle dialogue quality anchor

Use Benchmark A and the night-ride casebook as the minimum **design-quality
reference**. The transferable requirements are:
- readable face and expression in a challenging interior;
- motivated light with coherent source direction and tonal relationships;
- camera position physically possible inside the vehicle;
- deliberate focus behavior and stable eyes when required;
- distinct skin, hair, glass, leather, and other material response;
- passing reflections and exterior motion tied to vehicle movement;
- stable seating, eyelines, screen direction, and two-person geography;
- a clear attention target and intentional shot beginning/end.

Do not copy the warm dashboard / cool city look into unrelated scenes.
Transfer the quality of the reasoning, not the specific lighting style.

### Dynamic scorecard

Score each applicable item from 0 to 4 using the benchmark scale above:

| Category | What is being tested |
|---|---|
| Audience-information decision | shot purpose and attention hierarchy |
| Story fidelity | approved action and performance preserved |
| Camera decision | one dominant, feasible camera-subject relationship |
| Focus logic | hold / follow / rack / depth chosen for a real trigger |
| Lighting logic | source map and movement-caused changes are coherent |
| Physical response | inertia, contact, reflection, parallax, and blur are motivated |
| Temporal structure | meaningful states connect without jumps |
| Complexity restraint | no unnecessary simultaneous tasks |
| Model adaptation | no unsupported controls or false capability claims |
| Prompt execution | concise, self-contained, high-priority instructions |
| Actual footage quality | motion, face stability, light, focus, materials, continuity |

Do not merge prompt-design and footage scores. A prompt-only result cannot
receive an actual-footage pass.

### Validation labels

Use only the level actually demonstrated:
- **Decision specification documented:** reference 37 exists and is followed.
- **Prompt-design pass:** an independent AI makes coherent decisions and
  compiles an executable prompt.
- **Single-clip conditional pass:** one generated clip meets criteria with
  noted defects.
- **Repeated-scene pass:** repeated generations remain within the criteria.
- **Cross-scene pass:** different motion types and locations pass.
- **Cross-model transfer pass:** independent agents/models reproduce the
  method under controlled conditions.

Do not promote one validation level into another. In particular, CVS 1.3.1
does not claim dynamic footage quality has passed.

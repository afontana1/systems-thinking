# 13 — Model Surprise

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concepts](../Concepts/README.md) · [Review](../Review/README.md) · [Flashcards](../Flashcards/README.md) · [Sources](../Sources/README.md)

**Playlist item 13 of 14 · Part 10**  
[Watch the exact playlist video](https://www.youtube.com/watch?v=8VFEIXdQwAI) · Caption endpoint approx. 16:27 · 124 timestamped caption segments visible at retrieval

**Evidence status:** The corresponding YouTube transcript was opened and inspected. Selected caption passages across the lecture were reviewed, with course descriptions, known chapters and relevant research used for cross-checking. These are original explanatory notes, not a transcript or official slide deck. Timestamp links are approximate entry points, not verbatim references.

[← 12](12-High-Frequency-Trading.md) · [Lecture index](README.md) · [14 →](14-Beyond-Surge-Capacity.md) · [Review questions (6)](../Review/13-Model-Surprise.md) · [Flashcards (8)](../Flashcards/13-Model-Surprise.md)

## Central argument

Woods revisits George Box's observation about models being wrong but useful. The more consequential lesson is that models are useful and limited simultaneously, modelers may be miscalibrated about those limits, and ongoing change eventually requires active revision or reframing. Treating wrongness as a residual list of rare corner cases invites brittleness.

## Key terms and concept notes

[Model Surprise, Staleness and Miscalibration](../Concepts/model-surprise.md) · [Perspective Contrast, Revision and Reframing](../Concepts/perspective-contrast.md) · [Competence Envelope and Borderlands](../Concepts/competence-envelope.md) · [Brittleness and Robust Yet Fragile](../Concepts/brittleness.md) · [The Law of Fluency](../Concepts/fluency.md) · [Graceful Extensibility](../Concepts/graceful-extensibility.md) · [Locality and Limits on Perspective](../Concepts/locality.md)

## Visual models for this lecture

These are original, offline SVG study aids rather than reproductions of the slides. Follow the linked concept notes for the expanded mechanisms, qualifications, and worked formalisms.

### Rare modeled variation ≠ model surprise

![Rare modeled variation ≠ model surprise](img/model-surprise.svg)

*A low-probability event can fit a model; a structural mismatch can require reframing. These are conceptual cases. Probability alone does not diagnose model adequacy.*

[Deep dive: Model Surprise, Staleness and Miscalibration](../Concepts/model-surprise.md).

### Perspective contrast supports model revision

![Perspective contrast supports model revision](img/perspective-contrast.svg)

*Seek an observation that distinguishes plausible accounts. Different perspectives can complement, conflict, or share the same blind spot.*

[Deep dive: Perspective Contrast, Revision and Reframing](../Concepts/perspective-contrast.md).

### Locality: each observer sees only part

![Locality: each observer sees only part](img/locality.svg)

*A central aggregate is also a perspective, not a view from nowhere. The partial views overlap, but no single signal establishes the complete state.*

[Deep dive: Locality and Limits on Perspective](../Concepts/locality.md).

[Explore the full diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md).

## Timestamped rewatch guide

| Rewatch from | Topic |
|---|---|
| [0:08](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=8s) | Re-examine Box's maxim |
| [1:03](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=63s) | Models are valuable and bounded |
| [1:43](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=103s) | Improvement alone does not justify deferring limits |
| [3:03](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=183s) | Model surprise is not merely rarity or a shrinking error count |
| [4:28](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=268s) | Events can challenge the model itself |
| [5:29](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=329s) | Known edge cases and robustness defenses |
| [7:33](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=453s) | Why edge-case treatment can overlook extensibility |
| [8:21](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=501s) | The limitations of emergency-mode/normal-mode dichotomy |
| [10:09](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=609s) | Routine gap-filling and the fluency law |
| [12:03](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=723s) | Miscalibration and the need for revision |
| [13:27](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=807s) | Reframing in response to contradicting evidence |
| [14:02](https://www.youtube.com/watch?v=8VFEIXdQwAI&t=842s) | Competence plus extensibility |

## Detailed study notes

### 1. A model is a selective resource

Models help actors interpret, predict, design and communicate. Their worth rests on relevant assumptions, context, relationships, scale and purposes. No model contains the whole changing world. Woods is not criticizing modeling itself. He criticizes interpretations of model limitations that allow the user to ignore how those limitations matter in present work.

Modelers and users require ongoing calibration: evidence about where the model is adequate and where it no longer functions. There is no privileged position from which an observer can permanently know its limits. Success of the current model can itself induce overconfidence.

### 2. Model surprise differs from low-probability events

A low-probability event can be included in a known model, with an estimated probability and a conceived response. Model surprise occurs when an actual challenge undermines the structure, assumptions or categories of the model in use. Improving a model can reduce specific known errors yet does not guarantee that the potential for future model surprise declines. New uses and changed interdependencies can expose different gaps.

Large-scale operation also changes how people experience rare cases. Events uncommon for one actor or time window may recur across many units and periods. More importantly, frequency does not establish whether the event is handled by the model or invalidates it. Avoid using a tail probability as the entire explanation of novelty.

### 3. Robust treatment of modeled edge cases has a role and limit

A design can identify corner cases, build defenses and assign special operating modes. This increases robustness and may be critical for safety. If these measures set the expectation that competent systems stay far from all boundaries, they obscure the reality of ordinary gap filling. People regularly encounter and solve smaller mismatches, and those successful accommodations are difficult to observe because of fluency.

A broad concept of adverse-event readiness asks how the system remains adaptable when an unrecognized interaction challenges familiar categories. It does not require knowing the precise future scenario to build ways to recognize a mismatch and respond.

### 4. Revision versus reframing

Revision can update parameters, rules, estimated probabilities, or details without changing the basic conception of the system. Reframing is a deeper cognitive change: reconsider which relationships matter, which problem is being solved, which scale is relevant, or which assumption needs to be replaced. Both are useful; the stronger change becomes necessary when a model's framing misrepresents reality.

Continuing to add exceptions to a stale framing may appear increasingly precise while avoiding the fundamental reinterpretation. In operational work, disagreement across viewpoints and unusual performance may reveal that the system itself has changed.

### 5. Calibration and the fluency law

A model that appears correct may rely on humans or other adaptive units filling gaps on its behalf. As those adaptations become invisible, modelers can attribute successful outcomes to the model, task simplification or automation rather than actual situated work. The pressure to improve scores may then erode the adaptive capacity responsible for success. This joins model surprise to net adaptive value and stretched systems.

### 6. Designing for competence and extensibility

Systems should work well within anticipated conditions and retain capacity to adapt the way they work. Maintain multiple perspectives and routes for incorporating disconfirming evidence. Ask not only how prediction errors can be reduced but also whether the model's relevance is being undermined by growth. Model revision and reframing are important antidotes to getting stuck in stale behaviors.

## Worked application (original illustration)

A hypothetical warehouse forecasts demand from historical orders and schedules staffing accordingly. A new sales channel causes a mix of orders with very different preparation needs. A model update that changes average demand but preserves the assumption that all orders require similar effort may fit volumes yet fail to anticipate workflow saturation. Reframing uses workload composition, dependencies and available expertise to reconceive the scheduling problem. This demonstrates how a model surprise can be about structure, not only forecast error.

## Common misunderstandings

| Tempting misreading | Better interpretation |
|---|---|
| All models are wrong, so wrong predictions do not matter. | Limits matter actively; useful models must be used with calibration and revised when their assumptions fail. |
| All surprises are improbable events. | Surprises in this sense challenge the model; known rare cases may be well understood. |
| Model refinement always reduces future surprise. | It can reduce known errors, yet co-adaptation and growth change the model's relevant boundary. |

## Connect this lecture

[05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [02 · Tangles, Tradeoffs, and Robust Yet Fragile](../Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) · [03 · Robust Yet Fragile — Director's Cut](../Lectures/03-Robust-Yet-Fragile-Directors-Cut.md) · [07 · Resilience Engineering for Systems Engineering](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) · [08 · Lines of Inquiry](../Lectures/08-Lines-of-Inquiry.md)

Further synthesis: [Whole-course map](../Synthesis/01-Course-Map.md) · [Diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Practical workbook](../Synthesis/04-Practice-Workbook.md)

## Review this lecture

1. Close the lecture notes and explain the central argument in your own words.
2. Complete the [review questions and answer key](../Review/13-Model-Surprise.md).
3. Practice the [retrieval cards](../Flashcards/13-Model-Surprise.md) and apply a concept to your own example.

## Source trail

- [Exact lecture video and transcript UI](https://www.youtube.com/watch?v=8VFEIXdQwAI): expand its description and choose **Show transcript**.
- [Video 10 — Model Surprise](../Sources/course10.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Carlson, J. M. & Doyle, J. (2002). Complexity and robustness.](../Sources/carlson2002.md)
- [Branlat, M. & Woods, D. D. (2010). How Do Systems Manage Their Adaptive Capacity to Successfully Handle Disruptions? A Resilience Engineering Perspective.](../Sources/branlat2010.md)

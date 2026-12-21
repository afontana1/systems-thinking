# Perspective Contrast, Revision and Reframing

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

Improving understanding by shifting among partial perspectives and examining differences, enabling model or strategy changes when evidence challenges assumptions.

## Mechanism and significance

Contrast is more than gathering agreement. Differences in observations and interpretations can reveal hidden dependencies or model assumptions. Revisions adjust a current representation; reframing changes which processes, relationships or goals are central to the problem. Both require the ability to recognize discrepancies and enough space to investigate them. Operational reviews can make conflicting accounts explicit, respecting the fact that each actor knew different things at different times. A useful architecture facilitates questioning prior success.

## Visual model

![Perspective contrast supports model revision](img/perspective-contrast.svg)

*Seek an observation that distinguishes plausible accounts. Different perspectives can complement, conflict, or share the same blind spot.*

### Related visual model

![From observations to a revisable explanatory model](img/evidence-to-model.svg)

*Investigate normal work, anomalous work, and different positions before claiming a mechanism. Original study workflow; iterative rather than a fixed required research protocol.*

## Second-pass concept deep dive

### Disagreement can reveal the limits of a shared frame

Contrasting perspectives is a method for learning, not simply collecting more data. Two accounts can disagree because they use different time windows, definitions of successful function, causal assumptions or experiences of the network's boundaries. Comparing those discrepancies can reveal an implicit assumption in the original frame. Sometimes the necessary change is a different action within a valid model; sometimes it is revising the model itself.

An inquiry should preserve local context: ask what signals a unit had, what explanations were plausible at the time, and what consequences it was responsible for. Retrospective knowledge makes a prior discrepancy appear more obvious than it was. Neither insiders nor fresh observers own a view from nowhere.

### Competing-model exercise

Suppose two hypotheses, H1 = a service lacks processing capacity, H2 = a dependency is intermittently delaying inputs. Both predict long completion times. Observing completion time alone therefore poorly distinguishes them. A discriminating observation might compare actual active processing time against waiting on dependency responses. It is useful to state expected observations under each model before seeking additional evidence.

One can express a residual in a common model as e_i=y_i−ŷ_i. Repeated structured residuals or disagreement among observers may prompt examination of observation functions, assumptions or system structure. But anomalous values can arise from measurement noise, and absence of a residual may reflect an observation blind spot. Do not automatically infer model error from one mismatch.

### Inquiry protocol

1. Record each perspective's account and goals independently enough to retain real contrast.
2. Identify the distinctions that lead to incompatible predictions or actions.
3. Seek observations that would discriminate among accounts, rather than evidence selected to confirm a favorite.
4. Reframe the problem if none explains the observed pattern; test the revised explanation against multiple perspectives.
5. Document residual uncertainty and implications for action, reporting and coordination.

This approach supports investigation of both successful and unsuccessful adaptations. It must not become an expectation that every worker share every signal continuously. Attention and time are finite; select contrasts that matter. Read [Lecture 7](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md), [Lecture 13](../Lectures/13-Model-Surprise.md), [locality](locality.md) and [work-as-done](work-as-done.md).

## Diagnostic question

what evidence cannot be reconciled with the current framing, and which other roles can help interpret it?

## Boundary / caution

Do not treat retrospective knowledge as information that an actor actually had during the event; differences are often informative.

## Lectures

[05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [07 · Resilience Engineering for Systems Engineering](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) · [08 · Lines of Inquiry](../Lectures/08-Lines-of-Inquiry.md) · [12 · High-Frequency Trading: A Case Study in Growth and Complexification](../Lectures/12-High-Frequency-Trading.md) · [13 · Model Surprise](../Lectures/13-Model-Surprise.md)

## Connected concepts

[Locality and Limits on Perspective](locality.md) · [Model Surprise, Staleness and Miscalibration](model-surprise.md) · [Work as Imagined and Work as Done](work-as-done.md) · [Co-adaptation and Efflorescence](coadaptation.md)
**Backlinks from other concepts:** [Three Patterns of Adaptive Failure](adaptive-failures.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Video 10 — Model Surprise](../Sources/course10.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

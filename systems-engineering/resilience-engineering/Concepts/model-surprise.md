# Model Surprise, Staleness and Miscalibration

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

Model surprise occurs when the world challenges the assumptions, structure or scope of the representation a unit is using; miscalibration is inaccurate belief about model fit or adaptive limits.

## Mechanism and significance

Known rare events are not the same as events that challenge a model. Refinement can improve predictions for known conditions without ensuring future adequacy. Success in a changing network can conceal the model's limits, especially where practitioners bridge mismatches. Encountering discrepancies is an opportunity to learn; actors need time, authority and diverse perspectives to examine why they occurred. Some require updating parameters or adding known cases; others demand a new framing. The 2018 theory treats calibration as a recurring problem rather than a one-time achievement.

## Visual model

![Rare modeled variation ≠ model surprise](img/model-surprise.svg)

*A low-probability event can fit a model; a structural mismatch can require reframing. These are conceptual cases. Probability alone does not diagnose model adequacy.*

## Second-pass concept deep dive

### Surprise can concern the frame, not the probability

An unlikely occurrence inside a valid model is different from an occurrence that requires revising the assumptions, variables, relationships, boundaries, or interpretation of the model. A rare simulated disturbance may be surprising in ordinary language, but it may not be model surprise. Conversely, a frequently occurring pattern can undermine a model if it reveals a class of interaction that designers assumed impossible or irrelevant. Staleness occurs when useful past models gradually lose fit as the system or surroundings change.

Miscalibration concerns the relation between confidence and actual fit. A unit can either overestimate or underestimate its own competence or that of another unit. Successful performance interpreted through the wrong lens may strengthen unwarranted confidence, especially when unseen adaptive work buffers errors. Skepticism alone does not ensure calibration; a well-fitting model remains useful.

### Two kinds of uncertainty

Let a probabilistic model M assign distributions to observations O. A low P_M(O) signals unusual data under M, not proof that M is wrong. A model may also omit a relevant variable, causal path, possible configuration or observation mechanism, making its predictions systematically misleading. High probability for an observed outcome does not establish causal correctness either: different models may predict the same output for different reasons.

Suppose a model assumes two queues are independent; an unexpected pattern of simultaneous delays is explained ad hoc as rare coincidence. A shared dependency discovered by contrasting perspectives alters the model structure. Test whether this alternative explains patterns across observations, including cases not used to generate it. The lesson is to keep models open to revision, not to assign every unexpected observation to an unmodeled cause.

### Revising frames under time pressure

Maintain provisional hypotheses and confidence levels; expose assumptions about dependencies and boundaries; identify evidence that would challenge them. In an acute situation, protective measures may be necessary before a complete explanation is available. Seek timely input from actors holding complementary views. Afterwards, investigate how stale assumptions were maintained and whether a new explanation works in other conditions.

Evidence can include contradictory forecasts, repeated anomalies normalized as exceptions, interference between routines, and circumstances in which practitioners changed how they reasoned. Do not use the label "unknown unknown" as a declaration that nothing can be done. Preparedness can cultivate detection, flexible response, model revision, and access to other perspectives. Read [Lecture 13](../Lectures/13-Model-Surprise.md), [Woods 2018](../Sources/woods2018.md), especially S2/S10, [locality](locality.md), [perspective contrast](perspective-contrast.md) and [brittleness](brittleness.md).

## Diagnostic question

does this evidence fit the modeled repertoire, or does it change what we consider the problem to be?

## Boundary / caution

A model's imperfection is not an excuse to ignore serious inaccuracies, and adding data alone does not automatically resolve a poor framing.

## Lectures

[07 · Resilience Engineering for Systems Engineering](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) · [12 · High-Frequency Trading: A Case Study in Growth and Complexification](../Lectures/12-High-Frequency-Trading.md) · [13 · Model Surprise](../Lectures/13-Model-Surprise.md)

## Connected concepts

[Perspective Contrast, Revision and Reframing](perspective-contrast.md) · [Competence Envelope and Borderlands](competence-envelope.md) · [Locality and Limits on Perspective](locality.md) · [Three Patterns of Adaptive Failure](adaptive-failures.md)
**Backlinks from other concepts:** [The Adaptive Universe](adaptive-universe.md) · [Work as Imagined and Work as Done](work-as-done.md) · [SNAFU Catching and Resilient Performance](snafu-catching.md) · [Co-adaptation and Efflorescence](coadaptation.md)

## Sources and further reading

- [Video 10 — Model Surprise](../Sources/course10.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

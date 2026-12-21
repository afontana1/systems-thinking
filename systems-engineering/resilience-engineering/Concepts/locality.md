# Locality and Limits on Perspective

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

All adaptive units and observers have position-dependent constraints on what they know and can do.

## Mechanism and significance

A view close to the work may reveal urgent difficulties and opportunities that a remote aggregate view hides; a broader view may reveal cross-scale consequences that a local actor does not see. The limitation pertains to both information and action: each unit has bounded authority, time and resources. There is no privileged location from which the whole evolving network is known. More data can help but cannot abolish every limit on perspective. This insight is central to understanding why local optimization and management inference can be miscalibrated.

## Visual model

![Locality: each observer sees only part](img/locality.svg)

*A central aggregate is also a perspective, not a view from nowhere. The partial views overlap, but no single signal establishes the complete state.*

## Second-pass concept deep dive

### All observations and decisions have a location

Locality describes a structural constraint, not a defect in intelligence or motivation. An operator, executive, analyst or automated service has access to particular signals, effects, goals and response channels. Even a central observer's view is produced through aggregation, delay, selection and interpretation. Different positions can make different aspects of the same evolving situation salient. The consequence is distributed knowledge and overlapping, sometimes conflicting responsibilities.

An actor often knows local context more richly than a remote observer but less about wider consequences. The remote observer may see regional trends while missing a transient condition that determines whether an intervention will work locally. Neither perspective can be declared universally privileged.

### Observation model

In elementary state estimation, let x(t) denote a hidden system condition and y_i(t)=h_i(x(t−τ_i))+ε_i(t) a signal at position i, with perspective-dependent observation function h_i, delay τ_i and noise ε_i. Different states can produce the same y_i: a local observation may be insufficient to discriminate among competing interpretations. Additional perspectives can help if they reveal complementary distinctions, but shared assumptions and correlated observations can limit their value.

For a distributed service, a front-end dashboard reports normal availability while customers experience some workflows timing out; a billing team sees a queue accumulating; a support team sees a pattern in requests. Each signal is valid within its definition. The discrepancy is a reason to investigate where the local models differ, not an excuse to dismiss one metric.

### Design and empirical implications

Map who knows what, when and through which channels. Ask which obligations shape attention; who observes downstream consequences; which signal becomes stale and which reports are transformed or lost through aggregation. Compare accounts from the units involved before constructing one narrative. Introduce ways to request context and clarify assumptions across boundaries rather than pretending information can be completely centralized.

[Woods 2018](../Sources/woods2018.md), statements 8–9, connects locality to limits of perspective. See [perspective contrast](perspective-contrast.md), [model surprise](model-surprise.md), [synchronization](synchronization.md) and [polycentric governance](polycentric-governance.md). Locality is not an argument against cross-system monitoring: it is an argument that every view, including the aggregate, remains situated.

## Diagnostic question

what does this role see clearly, what does it not see, and what alternative perspective would test its assumptions?

## Boundary / caution

Locality is not a claim that local perspectives are always superior, or that global goals are irrelevant.

## Lectures

[05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [07 · Resilience Engineering for Systems Engineering](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) · [08 · Lines of Inquiry](../Lectures/08-Lines-of-Inquiry.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [13 · Model Surprise](../Lectures/13-Model-Surprise.md)

## Connected concepts

[Perspective Contrast, Revision and Reframing](perspective-contrast.md) · [The Law of Fluency](fluency.md) · [Tangled Layered Networks and Units of Adaptive Behavior](tangled-networks.md) · [Model Surprise, Staleness and Miscalibration](model-surprise.md)
**Backlinks from other concepts:** [Polycentric Governance](polycentric-governance.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Video 4 — The Science and Pragmatics of RE through the lens of Complexification](../Sources/course4.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

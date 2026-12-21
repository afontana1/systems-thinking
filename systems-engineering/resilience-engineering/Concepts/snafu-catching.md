# SNAFU Catching and Resilient Performance

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

The routine skilled activity of noticing and handling the mismatches, disruptions and anomalies that arise despite plans and technology.

## Mechanism and significance

The phrase emphasizes that small difficulties regularly occur and that many are resolved before an external observer sees overt failure. Anticipation, sensemaking, prioritization and coordination are recurring mechanisms. In digital services, technical responders use distributed expertise and models to recognize unfamiliar conditions and keep services useful. This work can be costly and can introduce unintended effects. Research into it identifies what makes continued success possible and how to lower unnecessary coordination burdens. The point is to engineer support rather than depend on unlimited heroics.

## Visual model

![SNAFU catching: work that avoids visible disruption](img/snafu-catching.svg)

*A successfully handled discrepancy may leave no incident record. Stages can overlap or span units; a plausible counterfactual is not proof of a prevented outcome.*

## Second-pass concept deep dive

### The work that prevents a deviation from becoming visible harm

A SNAFU-catching lens examines everyday mismatches among plans, constraints and actual activity before they develop into larger disruptions. People and technology detect anomalous configurations, interpret incomplete cues and adjust activity to preserve important goals. The effective response is often distributed and spans nominal task boundaries. If only adverse outcomes become incidents, the system can accumulate almost no records of the expert activity that prevents them.

Successful catching is not a perfectly reliable layer added atop an otherwise defective design. It has its own limits, resources and costs. A caught problem may recur because the local adjustment leaves the structural source unchanged. Many independent demands for adjustment can together exceed the capacity for catching, even if each looks minor.

### An episode-level representation

Reconstruct an episode as signal → recognition → interpretation → adaptive response → coordination/verification. These stages need not be sequential, and several units can be active at once. At each step ask what evidence was available, what competing tasks existed and what made the response feasible.

For illustration, an experienced scheduling coordinator spots a resource conflict before two units commit. She confirms the dependency, brings a third team into the conversation and adjusts timings. No service interruption occurs. A metric counting interruptions would record zero, not the coordination required. If the coordinator is absent and the dependency exists only in her memory, the same path may no longer be caught. The lesson is not simply to write a longer checklist: investigate how the organization can distribute contextual knowledge and support the ability to recognize new variants.

### Learning from caught events

Sample successful episodes under different pressures. Record what was avoided without claiming a definite counterfactual outcome: "had the adjustment not occurred, these were plausible unresolved constraints." Distinguish detection from interpretation and from the ability to act. Examine which other tasks were deferred and how neighbor support made success possible. Consider how the recurring need to catch errors relates to changing architecture, not an inevitable stream of isolated individual mistakes.

See [Lecture 11](../Lectures/11-Why-Reliable-Systems-Fail.md), [Cook](../Sources/cook.md), and the [Stella report](../Sources/stella.md). The connections to [fluency](fluency.md), [work-as-done](work-as-done.md), [expert perspective](perspective-contrast.md), and [saturation](saturation.md) explain why routine success provides evidence that incident statistics alone cannot supply.

## Diagnostic question

what prevented the small anomaly from escalating, how much effort did it take, and would a new actor or new context have the same capacity?

## Boundary / caution

Not a synonym for “fix all incidents manually”; automated and organizational support may make people more capable of flexible response.

## Lectures

[10 · Trading Off Two Time Horizons for Seeking Opportunity and Managing Challenges](../Lectures/10-Two-Time-Horizons.md) · [11 · Why Do Reliable Systems Fail?](../Lectures/11-Why-Reliable-Systems-Fail.md)

## Connected concepts

[The Law of Fluency](fluency.md) · [Work as Imagined and Work as Done](work-as-done.md) · [Adaptive Capacity](adaptive-capacity.md) · [Model Surprise, Staleness and Miscalibration](model-surprise.md)


## Sources and further reading

- [SNAFU Catchers Consortium / Woods (2017). STELLA workshop report.](../Sources/stella.md)
- [Adobe Summit Talk — official companion](../Sources/adobe.md)
- [Cook, R. I. How Complex Systems Fail.](../Sources/cook.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

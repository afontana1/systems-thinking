# Saturation and Migrating Overload

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

Saturation is the exhaustion or imminent exhaustion of relevant adaptive capacity relative to demands and tempo.

## Mechanism and significance

When options, time or resources are consumed, the next disturbance may overwhelm the remaining capacity. This can happen without maximal utilization of every resource: one specialized capability or coordination limit may be decisive. Pressure can migrate to other units when demand is shifted, retries occur, or recovery actions add work elsewhere. Close-to-saturation operation can have different patterns from ordinary operation and may be difficult for external observers to detect. The goal is to regulate remaining maneuverability in time, including supporting neighboring units.

## Visual model

![Saturation: backlog outlasts demand peak](img/saturation.svg)

*When arrivals exceed effective processing, accumulated work remains after the peak. Invented fluid-queue example: 12 versus 10 tasks/h for 3 h; then 8 versus 10 for 3 h.*

### Related visual model

![Migrating overload: local relief can displace pressure](img/migrating-overload.svg)

*Trace the constraints on the focal unit and the receiving units through time. Illustrative network, not a rule that redistribution is harmful. Timely reconfiguration can interrupt propagation.*

## Second-pass concept deep dive

### The process of running out of effective response

Saturation occurs when a unit cannot adequately handle the demands and constraints with its available adaptive ability. It can involve cognitive attention, decision authority, skilled labor, time-sensitive coordination, physical resources, or combinations. A system may approach saturation while still reporting acceptable outcomes because work is deferred, effort increases, or another unit compensates. This is why saturation risk and the visible failure threshold are not the same thing.

### An elementary queue model

For a homogeneous flow over a short interval, let B(t) be backlog (tasks), λ(t) incoming task rate, and μ(t) achievable processing rate (tasks per time). A discrete fluid approximation is

$$
B(t+\Delta t)=\max\{0,B(t)+(\lambda(t)-\mu(t))\Delta t\}.
$$

If λ=12 and μ=10 tasks/hour for 3 hours, backlog grows by 6 tasks from zero. If ten minutes of urgent coordination lower μ, the effective growth is even larger. When λ drops to 8 with μ=10, clearing those six tasks takes three further hours under constant rates and no other changes. This makes visible why the end of a demand peak need not signal the end of overload.

The model assumes divisible homogeneous work, comparable rates, and no losses, priority changes, or network coupling. It does not equate all human adaptation with queueing. Deadlines, work mix, non-substitutable skills and resource depletion require richer models. A unit with low aggregate utilization can be saturated on one essential resource.

### Migration and positive feedback

A unit may discharge tasks or responsibilities to a neighbor. This solves a local constraint only if the receiving unit's capacity and coordination conditions fit. Multiple units may escalate to the same shared specialist, overloading what was previously a safety margin. Growing backlog also creates secondary work (status updates, triage, rescheduling), which can reduce effective service capacity and amplify pressure.

Study rate and duration together, track constraints that move across units, and compare reported performance with real signs of effort and abandoned activity. Ask which functions were sacrificed and how long it took to restore capacity. This is the practical problem that [reciprocity](reciprocity.md), [graceful extensibility](graceful-extensibility.md) and [beyond surge](beyond-surge.md) address. Read [Chuang et al. 2021](../Sources/formosa2021.md) for a grounded study of load trajectories and interacting adaptations, not a universal threshold.

## Diagnostic question

what is the current limiting resource or response option, how fast is demand changing, and where might overload migrate next?

## Boundary / caution

Do not use percent utilization alone as the definition of saturation; observe changing demand composition and usable options.

## Lectures

[04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [11 · Why Do Reliable Systems Fail?](../Lectures/11-Why-Reliable-Systems-Fail.md) · [14 · Beyond Surge Capacity](../Lectures/14-Beyond-Surge-Capacity.md)

## Connected concepts

[Capacity for Maneuver (CfM)](capacity-for-maneuver.md) · [Three Patterns of Adaptive Failure](adaptive-failures.md) · [Reciprocity, Initiative and Mutual Assistance](reciprocity.md) · [Growth and Complexification](complexification.md)
**Backlinks from other concepts:** [Adaptive Capacity](adaptive-capacity.md) · [The Law of Stretched Systems](stretched-systems.md) · [Beyond-Surge Capacity](beyond-surge.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Cook, R. & Rasmussen, J. (2005). “Going solid”: a model of system dynamics and consequences for patient safety.](../Sources/going-solid.md)
- [Adobe Summit Talk — official companion](../Sources/adobe.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

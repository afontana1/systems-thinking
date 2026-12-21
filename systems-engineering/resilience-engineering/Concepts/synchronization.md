# Synchronization

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

Adaptively aligning the activities, priorities and timing of different interdependent units so that they reinforce rather than undermine the region's purposes.

## Mechanism and significance

Synchronization supports productive composition of specialists and protects a network against cross-purposes. In a challenge it includes signals of changing workload, shared goals and awareness of how actions elsewhere affect available options. Units need not work in identical ways or on the same tempo. They may use slowed processes, rapid decisions, asynchronous coordination or differentiated authority to achieve alignment. It is a continuously maintained capability, not a one-time plan or communication ritual.

## Visual model

![Synchronization: prepare before the transfer](img/synchronization.svg)

*A signal must arrive early enough for another unit to change plans. Illustrative 30-minute preparation window; communication quality and available resources also matter.*

## Second-pass concept deep dive

### Coordination is more than simultaneity

Units need to adapt their activities in relation to changes elsewhere. Synchronization addresses the challenge of aligning relevant knowledge, expectations, timing, and action across partial perspectives. Perfectly simultaneous activity is neither necessary nor generally desirable. A unit may need to act early to prepare resources, another may wait for a stable handoff, and another may defer less urgent work. The question is whether the combined activities remain mutually compatible as the situation evolves.

Coordination can fail even while each unit is nominally performing its own task: a sender believes a receiver has capacity, a receiver believes a handoff will be delayed, and their respective actions jointly create an unexpected queue. Explicit shared plans help but must be revised when actual conditions contradict assumptions.

### Timing and information model

If unit A's decision changes the demand on B at time t_d, and B needs lead time L to prepare, a relevant signal must arrive by t_d−L in an elementary deterministic model. A signal at t_s leaves a preparation margin

$$
m=(t_d-t_s)-L.
$$

A negative margin indicates this particular preparation is too late. A positive margin is necessary, not sufficient: the message must be understood, the resource usable, and constraints elsewhere accommodated. In actual networks there can be several event windows with variable lead time, and decisions themselves may alter deadlines.

Illustration: moving 20 support requests to another team requires half an hour for the receiving team to arrange coverage. Notification only ten minutes before transfer leaves a twenty-minute deficit under this assumed preparation model. A different arrangement might defer some requests, provide advance notice, or secure another receiving unit. Increasing message count does not necessarily increase coordination quality.

### Evidence of synchrony

Look for explicit commitments, acknowledgments, forecasted demand shifts, changes to a shared picture after anomalies, and resolution of goal conflicts. Examine latency, interpretability and cost of coordination. Compare moments at which one unit recognized a changing condition with moments when its neighbors changed their plans. Overcommunication can consume attention; rigid centralized synchronization can slow local response and propagate stale assumptions.

See [Lecture 4](../Lectures/04-Synchronization.md), [reciprocity](reciprocity.md), [perspective contrast](perspective-contrast.md), and [TLNs](tangled-networks.md). The core idea is adapting together, not imposing one clock or one view.

## Diagnostic question

if one unit adjusts its priorities or pace, which other units must know and how can they adjust without incurring excessive coordination cost?

## Boundary / caution

Synchronization does not mean all information is centralized, all decisions unanimous, or a unit is fully independent.

## Lectures

[04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [14 · Beyond Surge Capacity](../Lectures/14-Beyond-Surge-Capacity.md)

## Connected concepts

[Tangled Layered Networks and Units of Adaptive Behavior](tangled-networks.md) · [Reciprocity, Initiative and Mutual Assistance](reciprocity.md) · [Capacity for Maneuver (CfM)](capacity-for-maneuver.md) · [Three Patterns of Adaptive Failure](adaptive-failures.md)
**Backlinks from other concepts:** [Polycentric Governance](polycentric-governance.md) · [Beyond-Surge Capacity](beyond-surge.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Branlat, M. & Woods, D. D. (2010). How Do Systems Manage Their Adaptive Capacity to Successfully Handle Disruptions? A Resilience Engineering Perspective.](../Sources/branlat2010.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

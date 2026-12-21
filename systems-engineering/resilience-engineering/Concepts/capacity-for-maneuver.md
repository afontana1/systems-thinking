# Capacity for Maneuver (CfM)

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

Remaining ability to alter effective responses or invoke options as present and potential future demands evolve.

## Mechanism and significance

CfM is a positive control target paired with risk of saturation. Rather than merely reacting to deterioration, units can monitor whether enough room remains to manage future demands. It can be extended by relaxing noncritical priorities, recruiting additional expertise, taking anticipatory action, or changing the configuration of relationships. Capacity is conditional on timing; the ability to obtain help after a deadline does not equal room to maneuver before it. Because precise boundaries are uncertain, multiple indicators and perspectives can be useful. A number such as spare servers or available staff is only a proxy.

## Visual model

![Capacity for maneuver: which responses remain usable?](img/capacity-for-maneuver.svg)

*Same nominal slack can conceal very different options at the actual constraint. Invented margin comparison. Skill, access, time, authority and commitments determine usability.*

## Second-pass concept deep dive

### A remaining, usable response range

CfM concerns what a unit can still do to respond as constraints and surroundings evolve. A unit's overall adaptive capacity is not all available for the next perturbation: some is already committed, some needs time to recover, some is contingent on neighbors. CfM is dynamic and partly relational. Near exhaustion, a unit may lose the ability to search for options at the very moment that new options matter most.

An apparently idle capability can be a reserve; conversely a nominal reserve may be tied up by permission, incompatibility, or competing need. The same utilization figure can therefore correspond to very different CfM. Avoid treating CfM as one minus average utilization; the relevant question is which response remains possible, within which deadline and constraints.

### Option-based proxy

An illustrative inventory at time t can list options a with resource vectors r(a), lead times ℓ(a), prerequisites P(a), and expected contribution to the current goal. An option remains actionable within your horizon H when

$$
r_k(a)\le R_k^{free}(t)\ \forall k,\qquad \ell(a)\le H,
$$

and the prerequisites, authority and required cross-unit commitments hold. The set of such options is a proxy for remaining maneuver possibilities—not a formal definition or measurement of CfM. Two options can rely on the same scarce resource and cannot necessarily be exercised together. The ability to create further options must also be considered.

Example: two organizations both have 20% unassigned staff time. In one, remaining time is distributed among people with the skills and access to take over critical work. In the other, the relevant specialist is fully occupied; the rest cannot substitute within the deadline. The numerical slack is identical but usable maneuver differs.

### Monitoring and preserving CfM

Use resource-specific margins, estimated time to mobilize critical assistance, duration of sustained high effort, queues, deferred obligations, and evidence that alternatives are closing. Ask what additional demand could be handled without abandoning key obligations, what would signal that answer changing, and who else can observe it. Check whether control mechanisms consume the same attention or authority needed for adaptation.

Design interventions to preserve **generative** options: cross-training, modularity, access, shared awareness, escalation routes, ability to reprioritize, and mutual aid. These have costs and may themselves become stretched. Revisit [adaptive capacity](adaptive-capacity.md), [saturation](saturation.md), [graceful extensibility](graceful-extensibility.md) and [Woods 2018](../Sources/woods2018.md).

## Diagnostic question

if demand increased or changed form now, which actions would still be feasible in time? What would replenish options?

## Boundary / caution

CfM is not necessarily fixed spare capacity, and cannot always be measured as one universal numerical variable.

## Lectures

[04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [06 · A Resilience Engineering Look at Tradeoffs](../Lectures/06-Tradeoffs.md) · [14 · Beyond Surge Capacity](../Lectures/14-Beyond-Surge-Capacity.md)

## Connected concepts

[Adaptive Capacity](adaptive-capacity.md) · [Saturation and Migrating Overload](saturation.md) · [Synchronization](synchronization.md) · [Graceful Extensibility](graceful-extensibility.md)
**Backlinks from other concepts:** [Beyond-Surge Capacity](beyond-surge.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Chuang, S. et al. (2021). Rethinking preparedness planning in disaster emergency care: lessons from a beyond-surge-capacity event.](../Sources/formosa2021.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

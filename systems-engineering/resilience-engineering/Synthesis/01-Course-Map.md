# Whole-course concept map

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concept index](../Concepts/README.md) · [Review index](../Review/README.md)

This map is an original synthesis of the playlist, not a reproduction of CSEL's slides. Compare it with the two official visuals on the [course companion](https://resiliencefoundations.github.io/overview.html).

## Visual orientation

![Course-level causal and conceptual map](img/course-map.svg)

*An integrating view: adaptation occurs in a changing network with finite capacity. Reading map, not a complete causal model or the original companion’s artwork.*

[All 33 diagrams](03-Diagram-Atlas.md) · [Worked modeling lab](07-Formalism-and-Measurement.md).

## One causal narrative

```mermaid
flowchart TD
 V["Viability over time"] --> O["Seek opportunity"]
 V --> H["Handle challenge"]
 C["Finite resources + continuing change"] --> B["Bounded competence and recurring surprise"]
 A["Other units adapt"] --> G["Growth and changing interdependence"]
 O --> G
 G --> B
 B --> R["Robust optimality"]
 B --> E["Graceful extensibility"]
 H --> E
 R --> T["Inter-constrained trade-off"]
 E --> T
 T --> N["Net adaptive value"]
 N --> V
 G --> S["Stretched systems"]
 H --> F["Fluency hides adaptive work"]
 F --> M["Miscalibration"]
 S --> M
 M --> X["Risk of saturation, cross-purposes, stale models"]
 X --> P["Anticipate, synchronize, revise"]
 P --> E
```

**Plain-text interpretation:** finite resources and change limit competence. Opportunity seeking transforms the network and produces new conditions. Challenge handling often succeeds through hidden adaptation. Other units consume improvements, which can create greater intensity; the observer may mistake smooth outcomes for easy work. The system needs both ordinary competence and the ability to extend response at a boundary. Three recurrent adaptive failures show why anticipation, synchronization and model revision are necessary. NAV reflects the joint requirement.

## Where lectures fit

| Stage | Study question | Main lecture notes |
|---|---|---|
| Foundations | What is viability and why is the future open? | [01](../Lectures/01-Viability.md), [02](../Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) |
| Boundary regimes | Why aren't reliability and robustness sufficient? | [03](../Lectures/03-Robust-Yet-Fragile-Directors-Cut.md) |
| Network control | Why does local optimality threaten regional performance? | [04](../Lectures/04-Synchronization.md) |
| Synthesis and design | How does growth change the system, and how can we outmaneuver constraints? | [05](../Lectures/05-Science-Pragmatics-Complexification.md), [06](../Lectures/06-Tradeoffs.md), [07](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md), [08](../Lectures/08-Lines-of-Inquiry.md) |
| Adaptive work | Why is today's success an unreliable guide to tomorrow? | [09](../Lectures/09-Fluency-and-Stretched-Systems.md), [10](../Lectures/10-Two-Time-Horizons.md) |
| Applied cases | What do service incidents, markets and disaster care reveal? | [11](../Lectures/11-Why-Reliable-Systems-Fail.md), [12](../Lectures/12-High-Frequency-Trading.md), [14](../Lectures/14-Beyond-Surge-Capacity.md) |
| Models and learning | What changes when a model is surprised? | [13](../Lectures/13-Model-Surprise.md) |

## Mechanism rather than label

A useful explanation makes causal links explicit. Suppose a service becomes faster. Ask which other role reacts, what changed pressure results, which difficult tasks are now hidden, whether remaining response options shrink, whether the network can mobilize help, and whether a stale conception of demand persists. Only after establishing those links should you invoke robust-yet-fragile, stretch, fluency or saturation. An analysis that adds resilience vocabulary without reconstructing the interaction is shallow.

## High-value connection chains

1. [Viability](../Concepts/viability.md) → [two horizons](../Concepts/two-horizons.md) → [NAV](../Concepts/net-adaptive-value.md). Viability is the goal, horizons separate decision contexts, NAV reminds us both capabilities matter.
2. [Coadaptation](../Concepts/coadaptation.md) → [complexification](../Concepts/complexification.md) → [competence envelope](../Concepts/competence-envelope.md) → [model surprise](../Concepts/model-surprise.md). Growth changes the relevant context, not only performance.
3. [Fluency](../Concepts/fluency.md) → [work as done](../Concepts/work-as-done.md) → [stretched systems](../Concepts/stretched-systems.md) → [saturation](../Concepts/saturation.md). Invisible work can lead to appropriation of gains and depleted margins.
4. [Locality](../Concepts/locality.md) → [perspective contrast](../Concepts/perspective-contrast.md) → [model revision](../Concepts/model-surprise.md). Model limitations cannot be solved by assuming one omniscient observer.
5. [Tangled networks](../Concepts/tangled-networks.md) → [synchronization](../Concepts/synchronization.md) → [reciprocity](../Concepts/reciprocity.md) → [extensibility](../Concepts/graceful-extensibility.md). A network provides options that no isolated unit possesses.

Next: [Theory deep dive](02-Graceful-Extensibility-Theory.md), [Diagram atlas](03-Diagram-Atlas.md), [Pragmatic design workbook](04-Practice-Workbook.md).

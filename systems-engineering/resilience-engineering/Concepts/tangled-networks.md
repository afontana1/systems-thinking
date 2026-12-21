# Tangled Layered Networks and Units of Adaptive Behavior

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

A dynamic network of interacting, bounded adaptive units (UABs) located across scales and roles.

## Mechanism and significance

A UAB is a modeler's useful unit of analysis: a controller, person, team, department, organization or other unit that adjusts actions to pursue goals. Units may be composed of smaller units, and relationships may cross layers. Their goals partly overlap and partly conflict; one unit's optimization changes the demands or resources of another. Tangling captures more than the number of links: relationships evolve, and previously obscure dependencies can become important under stress. Modeling the network is perspective- and purpose-dependent. The 2018 paper discusses the fluidity of the network as both units and their descriptions change.

## Visual model

![A tangled layered network](img/tangled-networks.svg)

*The same units participate in distinct kinds of relationship. Illustrative multiplex graph; links are selective and can change. A node is a chosen unit of analysis.*

## Second-pass concept deep dive

### Read the connections, not just the hierarchy

A unit of adaptive behavior (UAB) is a chosen locus of analysis: an individual, team, subsystem, organization or other arrangement capable of adapting with respect to objectives. The choice depends on the question. In a tangled layered network, functional and resource relationships cross organizational tiers and nominal boundaries. A local unit can be dependent on multiple peers and higher-level units at once, while its adaptations alter their constraints.

An organizational chart captures authority; a service dependency graph captures certain technical relations; neither alone describes a TLN. Work, expertise, shared resources, norms, priorities, and communication need not follow the same edges. Some relations are dormant until a challenge calls them into action. Their meaning depends on direction and timing.

### A multiplex-network lens

Represent units V with a family of directed graphs G_l=(V,E_l), one for each layer l (for example work transfer, authority, information, shared resources, expertise). For an edge i → j in the work layer, define its meaning explicitly: perhaps that work from i becomes demand at j. A demand reconstruction might use

$$
D_j(t)=d_j(t)+\sum_i w_{ij}(t)q_i(t),
$$

where q_i is outgoing relevant work and w_ij specifies the fraction or conversion factor reaching j. This is only a model of one layer, valid if terms use comparable units; it does not capture trust, meaning, or causation from topology alone. An authority edge might shorten an approval delay without carrying work.

Example: a technical service desk passes an unusual issue to a product team, which needs a shared database expert who is also supporting another product. A manager changes the project deadline and the expert becomes unavailable. The original work-transfer arrangement is unchanged on paper, but the joint capacity for response has changed.

### Tracing a tangle

Start from an actual episode of successful coordination or a near miss. Draw nodes for the relevant adaptive units, label the direction and substance of each edge, and note the time interval when it mattered. Trace one transferred constraint in both directions: what did it solve locally and what did it create elsewhere? Then add the ability to request, reject, or renegotiate work. Do not seek a complete universal map; seek a revisable map sufficient for the present question. Contrast nominal interfaces with evidence from [work-as-done](work-as-done.md).

This lens connects [locality](locality.md), [reciprocity](reciprocity.md), [polycentric governance](polycentric-governance.md) and [saturation](saturation.md). Read [Woods 2018](../Sources/woods2018.md) on network constraints and [Alderson & Doyle](../Sources/alderson2010.md) on architecture and distributed control.

## Diagnostic question

who depends on whom, who controls resources, and which dependencies become important only when a unit approaches saturation?

## Boundary / caution

Do not confuse a diagram of a current TLN with a complete stable map or assume an organizational hierarchy captures every relation.

## Lectures

[02 · Tangles, Tradeoffs, and Robust Yet Fragile](../Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) · [04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [07 · Resilience Engineering for Systems Engineering](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) · [08 · Lines of Inquiry](../Lectures/08-Lines-of-Inquiry.md)

## Connected concepts

[Locality and Limits on Perspective](locality.md) · [Co-adaptation and Efflorescence](coadaptation.md) · [Synchronization](synchronization.md) · [Polycentric Governance](polycentric-governance.md)
**Backlinks from other concepts:** [Reciprocity, Initiative and Mutual Assistance](reciprocity.md) · [Growth and Complexification](complexification.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Video 2 — Tangles, Tradeoffs, and Robust yet Fragile](../Sources/course2.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

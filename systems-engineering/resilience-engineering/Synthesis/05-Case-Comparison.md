# Case comparison and transfer

[Home](../README.md) · [Practice workbook](04-Practice-Workbook.md) · [Review](../Review/Cumulative-Exam.md)

These comparisons reflect themes emphasized by Woods in the lectures, not claims that all case events follow an identical sequence. In each case investigate local evidence, chronology, and relevant domain-specific research.

| Case | What initially creates value | Adaptive issue | Potential learning direction |
|---|---|---|---|
| [Systems engineering history](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) | Decomposition, specialization, modeling, design verification | Evolving dependencies and fragmented viewpoints challenge earlier assumptions | Preserve useful models while integrating operations and multiple perspectives |
| [Critical digital services](../Lectures/11-Why-Reliable-Systems-Fail.md) | Reliable technical infrastructure and regular gap handling | Novel combinations, migrating overload, hidden coordination and work | Understand SNAFU catching, response capacity and management support |
| [High-frequency trading narrative](../Lectures/12-High-Frequency-Trading.md) | Networked technology changes opportunities for advantage | Co-adaptation, model surprise, innovation stalls | Study cycles, motives and changing practical constraints; reframe anomalies |
| [Formosa emergency-care response](../Lectures/14-Beyond-Surge-Capacity.md) | Practiced routine capacity and network relationships | Demand outstrips familiar surges, help has integration costs, overload can shift | Examine response tempo, mobilization, generated capability and recovery burden |

## Why comparison matters

The value of a general theory is not in forcing these domains into the same story. It is in seeking recurring constraints and mechanisms that survive contextual changes. All four examples contain bounded roles that observe a local slice and interact with a changing network. But each exhibits different important pressures, time scales, responsibilities and available forms of maneuver. The market narrative is not the same evidence type as a cross-hospital retrospective study. Treat a historical anecdote as an illustrative perspective until verified with records; treat a study as empirical evidence with limits.

## Transfer test

A hypothetical publishing platform adds real-time collaboration. Usage grows, users rely on it for new workflows, and storage and identity services become more interdependent. An unfamiliar failure creates simultaneous support queues and engineering investigation. A local fix moves demand to another team.

1. Explain growth and complexification.
2. Locate fluency-driven hidden work.
3. Describe a stretch-system mechanism.
4. Distinguish the modeled failure from model surprise.
5. Name which capacity could become saturated (not simply a component name).
6. Identify one reciprocity mechanism and one risk of coordination overload.
7. Propose how to monitor performance on both present fit and future extensibility.

Suggested analysis: real-time collaboration offers genuine value; reliance transforms the network; internal investigators compensate for anomalies; apparent productivity can encourage adoption or resource reallocation. The event may expose an unmodeled interdependency. Responder attention, expertise and shared services may saturate; cross-team assistance can both help and impose briefing cost. Measures should cover ordinary successful performance and the availability and activation speed of alternative response arrangements. This is an original hypothetical example.

## Cross-case visualization

![Migrating overload: local relief can displace pressure](img/migrating-overload.svg)

*Trace the constraints on the focal unit and the receiving units through time. Illustrative network, not a rule that redistribution is harmful. Timely reconfiguration can interrupt propagation.*

The figure is generic, not data from any historical event. Use it to compare transfers of pressure and changes in coordination across the cases above; see [saturation](../Concepts/saturation.md) and [adaptive failures](../Concepts/adaptive-failures.md).

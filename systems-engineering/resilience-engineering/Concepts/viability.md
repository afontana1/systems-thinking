# Viability

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

The capacity of a system to continue delivering valued function over time as its context, demands and relationships change.

## Mechanism and significance

Rather than asking only whether a component is reliable or a target was achieved, ask whether the activity can stay useful through cycles of change. Viability links two tasks that compete for finite adaptive capacity: pursuing opportunity and coping with challenge. A system may be profitable, fast or dependable today without remaining able to adapt how it operates. Define the focal unit, the valued function, which stakeholders bear costs, and a suitable time scale before making any claim about viability. In one setting viability may mean continuing an essential service; in another it may mean persisting as a useful institution without sacrificing future ability to change.

## Visual model

![Viability: staying able to continue](img/viability.svg)

*Current outcomes and the state that supports future outcomes are different. Conceptual trajectories; the viable region and requirement boundary are context-dependent.*

### Related visual model

![Course-level causal and conceptual map](img/course-map.svg)

*An integrating view: adaptation occurs in a changing network with finite capacity. Reading map, not a complete causal model or the original companion’s artwork.*

## Second-pass concept deep dive

### Viability is a trajectory, not a snapshot

To ask whether a system is viable, first specify **whose valued function must continue, in what context, and over what time**. A high score on today's performance indicator is not enough. A unit can maintain service for a shift by borrowing personnel, deferring maintenance, or absorbing work that other teams cannot do; those same adaptations may reduce tomorrow's options. The distinction is between maintaining an outcome now and maintaining the ability to maintain outcomes as conditions change.

A useful decomposition is (1) continued achievement of critical functions, (2) adequate response repertoire for anticipated variation, (3) capacity to generate new responses under pressure, and (4) investment and coordination that renew those capacities. These are not independent checklist items: improving one may constrain another. A system that simply repeats a previously successful response can cease to be viable when its environment changes.

### A state-space lens (illustrative mathematics)

Let a simplified state x(t) contain performance, fatigue, deferred work, available resources and relevant relationships. Let K(t) be the set of states compatible with critical requirements at time t. An illustrative controlled dynamical model is:

$$
x_{t+1}=f_t(x_t,u_t,d_t),\qquad x_t\in K(t).
$$

Here u is an admissible adaptation, d an environmental or network disturbance. A **viable trajectory** stays within critical constraints over the chosen horizon; the ability to select a future feasible trajectory matters as much as the initial state. In a changing adaptive network, f, K, the admissible adaptations, and the disturbance model may themselves change; this is a teaching lens drawn from dynamical reasoning, not an assertion that these objects can be exhaustively specified.

Consider a service organization whose staffing is just enough to serve current customers. It remains inside its announced service target by delaying internal investment. A second organization sometimes accepts lower noncritical throughput to train backups and retire a brittle dependency. The former may look superior over a week, yet the latter may preserve more ways to continue functioning under changed demand. Neither alternative is automatically preferable without specifying costs, values and time.

### Operational inquiry

- Identify the critical function(s) and the constituencies who experience the consequences of trade-offs.
- Reconstruct how present success is sustained, including dependencies, work deferred, and favors borrowed from adjacent units.
- Look for changing viability conditions: new users, policies, resource constraints, and consequences previously excluded from performance metrics.
- Ask which mechanisms renew the repertoire, not merely how quickly performance rebounds.

Contrast [robustness](robustness.md), which concerns maintaining function under specified variation, with [graceful extensibility](graceful-extensibility.md), which concerns extending ability under boundary challenges. Together with [two horizons](two-horizons.md), they make viability an ongoing problem of governance, not a fixed property. The organizing role of viability is explicit in [the official overview](../Sources/overview.md) and [Lecture 1](../Lectures/01-Viability.md).

## Diagnostic question

what must continue to be possible after the current improvement succeeds or the next unfamiliar challenge arrives?

## Boundary / caution

Not equivalent to uptime, existence, profit, or personal toughness. It concerns functioning and adapting at the chosen system scale.

## Lectures

[01 · It's All About Viability](../Lectures/01-Viability.md) · [10 · Trading Off Two Time Horizons for Seeking Opportunity and Managing Challenges](../Lectures/10-Two-Time-Horizons.md) · [12 · High-Frequency Trading: A Case Study in Growth and Complexification](../Lectures/12-High-Frequency-Trading.md)

## Connected concepts

[The Adaptive Universe](adaptive-universe.md) · [Acute and Future-Oriented Time Horizons](two-horizons.md) · [Net Adaptive Value (NAV)](net-adaptive-value.md)


## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Foundations of Resilience Engineering — official overview](../Sources/overview.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

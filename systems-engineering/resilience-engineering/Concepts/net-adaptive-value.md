# Net Adaptive Value (NAV)

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

A conceptual joint evaluation of robust optimality for base performance and graceful extensibility under challenge, considering resources and constraints.

## Mechanism and significance

The two types of adaptive capacity are both necessary but interdependent. A change may raise ordinary productivity and reduce response options; large untargeted reserves may improve resilience potential but carry unsustainable cost. NAV directs attention to how resources contribute to the two regimes and how those contributions change with context. The 2018 theory emphasizes their respective relations between performance and resources. The lecture asks for separate appreciation of both rather than collapsing performance into one measure. Useful assessment may include observations of normal and challenged operation as well as model limitations.

## Visual model

![Net adaptive value: two dimensions](img/net-adaptive-value.svg)

*A comparison should preserve both forms of adaptive value and their trade-off. Illustrative scores only. RO and GE are distinct measures; no universal combined NAV score is implied.*

### Related visual model

![Performance/resource relationships in NAV](img/nav-performance-resource.svg)

*Far from saturation and near saturation require different evaluations. Schematic interpretation of Woods (2018), §2.4.2; not empirical curves or equivalent ratios.*

## Second-pass concept deep dive

### Evaluate both base fitness and extendibility

NAV integrates the adaptive value associated with normal/base performance and the value associated with extending performance near saturation. These are interdependent forms of value; both use resources and both are important for continued adaptation. The subtle distinction in [Woods 2018](../Sources/woods2018.md), §2.4.2, is the change in performance-resource relationship: efficiency gains under familiar conditions may support a comparable outcome using fewer resources; extending performance under pressure may make more effective response possible for a constrained resource level. One should not assume a resource reduction that improves the first also improves the second.

The total effective range of adaptation matters, along with the ability to sustain the balance over time. The paper does not hand us a universal numerical NAV scoring method. A two-dimensional visualization can preserve the distinction without fabricating an overall scalar or pretending that these dimensions have commensurable units.

### Two-coordinate worksheet (not a definition)

Use (RO, GE) as a conceptual performance pair: robust optimality in the specified familiar context, graceful extensibility for a specified boundary challenge. For example, posit (hypothetical scores):

| Arrangement | RO | GE | Interpretation |
|---|---:|---:|---|
| Original | 7 | 6 | Reference point |
| Optimized routine setup | 9 | 3 | Base gain, extension loss |
| Prepared reconfiguration | 6 | 8 | Base cost, more extension |
| Improved shared architecture | 8 | 8 | Both improve against reference |

These scores encode a scenario analyst's chosen rubric, not empirically valid estimates. The final arrangement dominates the original only under the selected dimensions, context and scoring assumptions. It does not dominate either extreme. If a decision requires thresholds (e.g., minimum base service), check those before considering any aggregate preference score. In real cases use separate context-appropriate evidence rather than scoring by intuition alone.

### What evidence supports each dimension?

For base fitness, examine outcome quality, repeatable throughput, cost and ordinary variation in a reference context. For extension, examine changes in feasible responses during anomalous demand, timely reciprocity, time to mobilize, and remaining capacity after response. Consider what investments enable these results. Compare like challenge classes and account for effort, not merely outcomes. A successful one-time extraordinary response is weak evidence of sustainable extension if subsequent capacity is exhausted.

The question is not "which dimension is the real resilience score?" but whether architecture and governance allow both to be balanced and improved in changing contexts. Use [tradeoffs](tradeoffs.md), [robustness](robustness.md), [graceful extensibility](graceful-extensibility.md), and the [proto-theorem guide](../Synthesis/02-Graceful-Extensibility-Theory.md), especially S7. Compare [Lecture 6](../Lectures/06-Tradeoffs.md) and [Lecture 10](../Lectures/10-Two-Time-Horizons.md).

## Diagnostic question

which dimension improves, which may decline, what is the evidence, and what happens after other units adapt?

## Boundary / caution

NAV is not a universally validated fixed formula, a single KPI, or a permission to arbitrarily weight serious consequences.

## Lectures

[05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [06 · A Resilience Engineering Look at Tradeoffs](../Lectures/06-Tradeoffs.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [10 · Trading Off Two Time Horizons for Seeking Opportunity and Managing Challenges](../Lectures/10-Two-Time-Horizons.md)

## Connected concepts

[Robustness, Reliability and Robust Optimality](robustness.md) · [Graceful Extensibility](graceful-extensibility.md) · [Acute and Future-Oriented Time Horizons](two-horizons.md) · [Trade-offs and Tradespace](tradeoffs.md)
**Backlinks from other concepts:** [Viability](viability.md) · [The Law of Stretched Systems](stretched-systems.md)

## Sources and further reading

- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Video 5 — A Resilience Engineering look at Tradeoffs](../Sources/course5.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

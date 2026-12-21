# 01 — It's All About Viability

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concepts](../Concepts/README.md) · [Review](../Review/README.md) · [Flashcards](../Flashcards/README.md) · [Sources](../Sources/README.md)

**Playlist item 01 of 14 · Part 1**  
[Watch the exact playlist video](https://www.youtube.com/watch?v=Y20ssNkxuds) · Caption endpoint approx. 9:54 · 76 timestamped caption segments visible at retrieval

**Evidence status:** The corresponding YouTube transcript was opened and inspected. Selected caption passages across the lecture were reviewed, with course descriptions, known chapters and relevant research used for cross-checking. These are original explanatory notes, not a transcript or official slide deck. Timestamp links are approximate entry points, not verbatim references.

[Lecture index](README.md) · [02 →](02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) · [Review questions (6)](../Review/01-Viability.md) · [Flashcards (8)](../Flashcards/01-Viability.md)

## Central argument

Resilience engineering starts with a question more fundamental than reliability: can the system keep fulfilling valued purposes as its world changes? Woods presents viability as the orienting goal of adaptation across biological, technical, organizational, and social scales. The system must both make use of opportunities and respond to challenges; concentrating on one aim undermines the other.

## Key terms and concept notes

[Viability](../Concepts/viability.md) · [The Adaptive Universe](../Concepts/adaptive-universe.md) · [Adaptive Capacity](../Concepts/adaptive-capacity.md) · [Trade-offs and Tradespace](../Concepts/tradeoffs.md) · [The Law of Fluency](../Concepts/fluency.md) · [The Law of Stretched Systems](../Concepts/stretched-systems.md)

## Visual models for this lecture

These are original, offline SVG study aids rather than reproductions of the slides. Follow the linked concept notes for the expanded mechanisms, qualifications, and worked formalisms.

### Viability: staying able to continue

![Viability: staying able to continue](img/viability.svg)

*Current outcomes and the state that supports future outcomes are different. Conceptual trajectories; the viable region and requirement boundary are context-dependent.*

[Deep dive: Viability](../Concepts/viability.md).

### The adaptive universe: coupled change

![The adaptive universe: coupled change](img/adaptive-universe.svg)

*Adaptation alters the setting within which other units adapt. The arrows show influence, not a deterministic or complete system model.*

[Deep dive: The Adaptive Universe](../Concepts/adaptive-universe.md).

### Four concepts of resilience: different questions

![Four concepts of resilience: different questions](img/four-concepts.svg)

*Do not collapse recovery, robustness, extension, and sustained adaptation into one metric. Original categorization guide based on Woods (2015); boundaries can overlap in practice.*

[Further explanation](../Sources/woods2015.md).

[Explore the full diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md).

## Timestamped rewatch guide

| Rewatch from | Topic |
|---|---|
| [0:06](https://www.youtube.com/watch?v=Y20ssNkxuds&t=6s) | Viability as the unifying objective, across scales of adaptation |
| [2:26](https://www.youtube.com/watch?v=Y20ssNkxuds&t=146s) | Two complementary forms of adaptation: dealing with challenges and creating opportunities |
| [4:17](https://www.youtube.com/watch?v=Y20ssNkxuds&t=257s) | Finite resources as an inescapable constraint |
| [5:01](https://www.youtube.com/watch?v=Y20ssNkxuds&t=301s) | Continuous change and the recurring obsolescence of models |
| [6:31](https://www.youtube.com/watch?v=Y20ssNkxuds&t=391s) | Other adaptive actors transform the conditions of operation |
| [7:49](https://www.youtube.com/watch?v=Y20ssNkxuds&t=469s) | The law of stretched systems |
| [8:53](https://www.youtube.com/watch?v=Y20ssNkxuds&t=533s) | The law of fluency |

## Detailed study notes

### 1. Viability is not a snapshot of performance

What matters is whether the activity, organization, or larger network can continue capable operation over time. A perfectly functioning component at one moment says little about the future viability of the encompassing system. The criterion must be tied to what stakeholders value: providing a dependable service, meeting a mission, protecting people, continuing to operate under changing demand. A cell and an organization are very different kinds of things, yet each must regulate finite capacities amid disturbance.

Define the focal unit before assessing viability. What is the purpose, what counts as an unacceptable loss, and over what time horizon? An organization can improve its short-term numbers while undermining its longer-term ability to remain useful. Different parties in a network can have different definitions of success.

### 2. Two modes of adaptation form a single problem

Seeking opportunity means exploring and acting on possibilities: new technologies, markets, methods, capabilities, and relationships. Handling challenge means offsetting new disturbances, threats, or obstacles to valued performance. Neither is optional. The organization that never experiments may become irrelevant, while the organization that pursues every gain without preserving the capacity to absorb unexpected costs can collapse.

The two modes also cause each other. Expansion creates interdependencies and changes the landscape of challenge. Effective recovery can expose better ways of doing ordinary work, thereby opening opportunities. This is more than a simple distinction between proactive and reactive activity; both modes can be anticipatory and both operate at multiple time scales.

### 3. Three persistent drivers in the lecture

* **Finite resources.** Attention, expertise, money, time, material, and available response options have limits. Adding resources can relax a particular constraint but cannot eliminate boundedness.
* **Ongoing change.** The environment, technology, work, and constraints continue to evolve. A once-adequate model is not permanently calibrated to the world.
* **Other adapting units.** A unit is embedded among other actors and scales. What seems like exogenous change to one unit may be a deliberate adaptation by another. Other actors exploit successes, respond to shortages, and move goals or boundaries.

The 2018 theory starts from two formal assumptions (finite resources and continuous change); the course foregrounds the third co-adaptive driver as well. Surprise is a consequence of finite capacity and ongoing change, not an assumption that all events are equally unpredictable.

### 4. How success changes the system

The law of stretched systems explains why improvements do not necessarily create lasting ease. Others organize around the gained capacity, raising pace, scope, or intensity. The law of fluency explains a complementary observational trap: successful adaptive work appears smoother than the challenges it actually resolved. This can conceal its costs from a more distant observer.

Together the patterns expose why maintaining yesterday's method is inadequate even after yesterday's performance improved. To engineer resilience, study how improvement, changing interdependence, pressures, and adaptations interact.

### 5. A useful frame for subsequent lectures

Consider viability as the organizing objective; opportunity and challenge as the two recurring kinds of work; and constraints as the forces that change the balance. The course will ask how a network of bounded units can sustain the ability to adapt despite these forces. Part 2 introduces network structure, the tradespace, and robust-but-fragile performance as consequences, not unrelated topics.

## Worked application (original illustration)

A hypothetical municipal water utility installs better remote monitoring. Initially, crews detect problems faster. Managers then expand the territory covered by the same crew, relying on the new dashboard. A storm introduces simultaneous faults and telecommunications disruptions; the crew now has less maneuvering room than before. The technology is useful and the improvement real, but future viability depends on recognizing the changed work and retaining ways to coordinate, reprioritize, and add response capability. The example demonstrates a possible mechanism, not a case reported by Woods.

## Common misunderstandings

| Tempting misreading | Better interpretation |
|---|---|
| Viability equals profitability or uptime. | Both can matter but are only possible indicators of valued ongoing function, and may conceal eroding future adaptability. |
| Adaptation is always beneficial. | A local response can undermine another unit or lock the system into a poor long-run pattern. |
| Resilience only matters during disruption. | Readiness to respond and the effects of growth are created in ordinary work well before a crisis. |

## Connect this lecture

[03 · Robust Yet Fragile — Director's Cut](../Lectures/03-Robust-Yet-Fragile-Directors-Cut.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [10 · Trading Off Two Time Horizons for Seeking Opportunity and Managing Challenges](../Lectures/10-Two-Time-Horizons.md) · [12 · High-Frequency Trading: A Case Study in Growth and Complexification](../Lectures/12-High-Frequency-Trading.md) · [02 · Tangles, Tradeoffs, and Robust Yet Fragile](../Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md)

Further synthesis: [Whole-course map](../Synthesis/01-Course-Map.md) · [Diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Practical workbook](../Synthesis/04-Practice-Workbook.md)

## Review this lecture

1. Close the lecture notes and explain the central argument in your own words.
2. Complete the [review questions and answer key](../Review/01-Viability.md).
3. Practice the [retrieval cards](../Flashcards/01-Viability.md) and apply a concept to your own example.

## Source trail

- [Exact lecture video and transcript UI](https://www.youtube.com/watch?v=Y20ssNkxuds): expand its description and choose **Show transcript**.
- [Foundations of Resilience Engineering — official overview](../Sources/overview.md)
- [Video 1 — It's all about viability](../Sources/course1.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)

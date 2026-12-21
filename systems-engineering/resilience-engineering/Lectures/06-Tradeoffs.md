# 06 — A Resilience Engineering Look at Tradeoffs

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concepts](../Concepts/README.md) · [Review](../Review/README.md) · [Flashcards](../Flashcards/README.md) · [Sources](../Sources/README.md)

**Playlist item 06 of 14 · Course video 5**  
[Watch the exact playlist video](https://www.youtube.com/watch?v=KQBj9CaE6KU) · Caption endpoint approx. 14:20 · 106 timestamped caption segments visible at retrieval

**Evidence status:** The corresponding YouTube transcript was opened and inspected. Selected caption passages across the lecture were reviewed, with course descriptions, known chapters and relevant research used for cross-checking. These are original explanatory notes, not a transcript or official slide deck. Timestamp links are approximate entry points, not verbatim references.

[← 05](05-Science-Pragmatics-Complexification.md) · [Lecture index](README.md) · [07 →](07-Resilience-Engineering-for-Systems-Engineering.md) · [Review questions (6)](../Review/06-Tradeoffs.md) · [Flashcards (8)](../Flashcards/06-Tradeoffs.md)

## Central argument

Trade-offs are not an unfortunate engineering detail to optimize away. They constrain adaptive work across many dimensions, and they shift as capabilities and conditions change. Woods uses a graphical device associated with John Doyle to show how systems can move dynamically within a tradespace, change the attainable frontier, and combine unlike units to outmaneuver constraints.

## Key terms and concept notes

[Trade-offs and Tradespace](../Concepts/tradeoffs.md) · [Net Adaptive Value (NAV)](../Concepts/net-adaptive-value.md) · [Capacity for Maneuver (CfM)](../Concepts/capacity-for-maneuver.md) · [Robustness, Reliability and Robust Optimality](../Concepts/robustness.md) · [Graceful Extensibility](../Concepts/graceful-extensibility.md) · [Acute and Future-Oriented Time Horizons](../Concepts/two-horizons.md)

## Visual models for this lecture

These are original, offline SVG study aids rather than reproductions of the slides. Follow the linked concept notes for the expanded mechanisms, qualifications, and worked formalisms.

### Tradespace: frontier versus structural change

![Tradespace: frontier versus structural change](img/tradeoffs.svg)

*An improvement can shift the feasible frontier rather than merely select another point. Hypothetical benefit dimensions; points are illustrative, not measurements or a universal frontier.*

[Deep dive: Trade-offs and Tradespace](../Concepts/tradeoffs.md).

### Net adaptive value: two dimensions

![Net adaptive value: two dimensions](img/net-adaptive-value.svg)

*A comparison should preserve both forms of adaptive value and their trade-off. Illustrative scores only. RO and GE are distinct measures; no universal combined NAV score is implied.*

[Deep dive: Net Adaptive Value (NAV)](../Concepts/net-adaptive-value.md).

### Performance/resource relationships in NAV

![Performance/resource relationships in NAV](img/nav-performance-resource.svg)

*Far from saturation and near saturation require different evaluations. Schematic interpretation of Woods (2018), §2.4.2; not empirical curves or equivalent ratios.*

[Further explanation](../Concepts/net-adaptive-value.md).

[Explore the full diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md).

## Timestamped rewatch guide

| Rewatch from | Topic |
|---|---|
| [0:00](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=0s) | Fundamental multidimensional trade-offs |
| [1:31](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=91s) | Plot two competing desirable dimensions and a constraint frontier |
| [3:21](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=201s) | Actual operation, dynamic movement, and changing conditions |
| [4:21](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=261s) | Attention switching between concentration and detection of disturbances |
| [6:09](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=369s) | Compose adaptive network units |
| [8:29](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=509s) | Robust optimality contrasted with extensibility |
| [11:14](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=674s) | Change position with uncertainty and turbulence |
| [12:04](https://www.youtube.com/watch?v=KQBj9CaE6KU&t=724s) | Efficiency–thoroughness and sacrifice across dimensions |

## Detailed study notes

### 1. How to read an idealized trade-off plot

Place two desirable dimensions on separate axes; for illustration call them X and Y. A frontier describes the best jointly feasible combinations given resources and architecture. Beyond the boundary, both cannot be obtained simultaneously. An operating point might lie below the frontier because the actual system has imperfections, maintenance constraints or knowledge gaps. A curve is a simplified visualization, not necessarily a fitted functional relationship.

Do not mistake the frontier for a moral judgment. A point near one extreme may be appropriate for a specific goal and context. The point judged best depends on consequences, priorities and what is happening now or expected next. Moving closer to a frontier can be valuable; moving along it changes the balance; shifting it outward requires changing capabilities or constraints.

### 2. Dynamic operating points

The lecture illustrates attention with a contrast between focusing on examinations and navigating a busy environment. Focus limits distracting input when concentration is the priority, but vigilance toward surroundings matters when new movement creates potential hazards. Human attention can switch based on context. Engineering can support similar dynamic switching rather than committing the system to an unchanging operating policy.

This is an important temporal capability: a point reasonable for stable conditions may be dangerous under novelty. Conversely, maintaining maximum defensive attention all the time can impede ordinary useful work. Effective control includes recognizing when a switch is warranted and executing it while the situation remains manageable.

### 3. Compose complementary units

A network may combine units at different positions in a trade-off: one handles common cases quickly and another handles ambiguous or complex cases carefully. If escalation, feedback and division of labor are well coordinated, the region may perform beyond the frontier of either unit alone. The improvement belongs to the composed architecture and is not an abolition of the fundamental trade-off. If handoffs are slow or conflicting, the combination introduces new trade-offs.

### 4. Robust optimality versus graceful extensibility

Optimizing ordinary performance while adding known defenses yields robust optimality. Resources for graceful extensibility may appear underused in the current context. The two dimensions are inter-constrained, and over-pursuit of robust optimality can reduce future maneuverability. Increasing extensibility requires resources but simply distributing expensive slack everywhere is not necessarily sustainable. The fundamental question is which capabilities provide effective readiness across changing conditions.

Picture a two-dimensional plot with high robust optimality toward the top, high extensibility toward the right, and a downward-sloping illustrative frontier. A design change may move the curve outward; a changing context may require a different operating point. No numerical shape, optimum or functional relationship is assumed here.

### 5. Multiple simultaneous dimensions

Efficiency versus thoroughness represents decisions about work process; acute versus chronic describes temporal responsibilities; other dimensions include the allocation of expertise and the organization of control. Woods notes that the precise count is not the main point and suggests a system may face roughly five fundamental dimensions. Related literature uses differing labels. In practice, ask which sacrifices are being made, by whom, with which repercussions. Under pressure a system can gain on one dimension by degrading another, possibly without noticing the accumulating risk.

### 6. A design test

Compare two alternatives on at least two criteria plus extensibility near a boundary. Identify possible context changes that would reorder priorities; identify what enables switching. Then ask what complementary capabilities can be recombined. This goes beyond a single multi-criteria ranking: it asks how future adaptation of the decision itself will work.

## Worked application (original illustration)

A hypothetical technical support service could assign a general triage team to resolve familiar cases quickly and a specialist group to diagnose anomalies. With reliable escalation signals and shared context, ordinary work is fast while unusual work receives depth. Cutting the specialist group to maximize ticket closure may make regular statistics look better but creates fragility when an unfamiliar fault propagates. The right architecture balances speed, thoroughness and future expertise; the curve is not an empirically measured one.

## Common misunderstandings

| Tempting misreading | Better interpretation |
|---|---|
| There is a single universally best operating point. | The priority balance depends on context, time horizon and consequences. |
| An outward shift means trade-offs cease to exist. | It expands or changes combinations presently feasible; resources and constraints remain. |
| Trade-space analysis should report one weighted score. | Useful decisions reveal the dimensions, assumptions, sacrifices, and ability to switch rather than hide them in a scalar. |

## Connect this lecture

[02 · Tangles, Tradeoffs, and Robust Yet Fragile](../Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) · [03 · Robust Yet Fragile — Director's Cut](../Lectures/03-Robust-Yet-Fragile-Directors-Cut.md) · [10 · Trading Off Two Time Horizons for Seeking Opportunity and Managing Challenges](../Lectures/10-Two-Time-Horizons.md) · [05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [11 · Why Do Reliable Systems Fail?](../Lectures/11-Why-Reliable-Systems-Fail.md)

Further synthesis: [Whole-course map](../Synthesis/01-Course-Map.md) · [Diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Practical workbook](../Synthesis/04-Practice-Workbook.md)

## Review this lecture

1. Close the lecture notes and explain the central argument in your own words.
2. Complete the [review questions and answer key](../Review/06-Tradeoffs.md).
3. Practice the [retrieval cards](../Flashcards/06-Tradeoffs.md) and apply a concept to your own example.

## Source trail

- [Exact lecture video and transcript UI](https://www.youtube.com/watch?v=KQBj9CaE6KU): expand its description and choose **Show transcript**.
- [Video 5 — A Resilience Engineering look at Tradeoffs](../Sources/course5.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Hoffman, R. R. & Woods, D. D. (2011). Beyond Simon's Slice: Five Fundamental Trade-Offs that Bound the Performance of Macrocognitive Work Systems.](../Sources/tradeoff-reading.md)

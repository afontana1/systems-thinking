# 11 — Why Do Reliable Systems Fail?

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concepts](../Concepts/README.md) · [Review](../Review/README.md) · [Flashcards](../Flashcards/README.md) · [Sources](../Sources/README.md)

**Playlist item 11 of 14 · Adobe Summit, 2022 supplementary talk**  
[Watch the exact playlist video](https://www.youtube.com/watch?v=fbwDnpuys7w) · Caption endpoint approx. 15:28 · 117 timestamped caption segments visible at retrieval

**Evidence status:** The corresponding YouTube transcript was opened and inspected. Selected caption passages across the lecture were reviewed, with course descriptions, known chapters and relevant research used for cross-checking. These are original explanatory notes, not a transcript or official slide deck. Timestamp links are approximate entry points, not verbatim references.

[← 10](10-Two-Time-Horizons.md) · [Lecture index](README.md) · [12 →](12-High-Frequency-Trading.md) · [Review questions (6)](../Review/11-Why-Reliable-Systems-Fail.md) · [Flashcards (8)](../Flashcards/11-Why-Reliable-Systems-Fail.md)

## Central argument

This industry-facing talk applies the science to critical digital services and management. Woods argues that highly reliable systems may possess unrecognized brittleness, robust defenses against known conditions are necessary but insufficient, and actual resilient performance is often produced by hidden human and organizational adaptation.

## Key terms and concept notes

[Robustness, Reliability and Robust Optimality](../Concepts/robustness.md) · [Brittleness and Robust Yet Fragile](../Concepts/brittleness.md) · [SNAFU Catching and Resilient Performance](../Concepts/snafu-catching.md) · [Graceful Extensibility](../Concepts/graceful-extensibility.md) · [Saturation and Migrating Overload](../Concepts/saturation.md) · [Reciprocity, Initiative and Mutual Assistance](../Concepts/reciprocity.md) · [Three Patterns of Adaptive Failure](../Concepts/adaptive-failures.md)

## Visual models for this lecture

These are original, offline SVG study aids rather than reproductions of the slides. Follow the linked concept notes for the expanded mechanisms, qualifications, and worked formalisms.

### SNAFU catching: work that avoids visible disruption

![SNAFU catching: work that avoids visible disruption](img/snafu-catching.svg)

*A successfully handled discrepancy may leave no incident record. Stages can overlap or span units; a plausible counterfactual is not proof of a prevented outcome.*

[Deep dive: SNAFU Catching and Resilient Performance](../Concepts/snafu-catching.md).

### Robust-yet-fragile: similar success, different edges

![Robust-yet-fragile: similar success, different edges](img/brittleness.svg)

*Two arrangements can meet routine goals equally well and diverge when challenged. Qualitative performance curves; sharpness and thresholds vary by context.*

[Deep dive: Brittleness and Robust Yet Fragile](../Concepts/brittleness.md).

### Three patterns of adaptive failure

![Three patterns of adaptive failure](img/adaptive-failures.svg)

*Distinct analytical questions; all three patterns can appear in one episode. Patterns follow Branlat & Woods (2010); arrows and examples are original study interpretations.*

[Deep dive: Three Patterns of Adaptive Failure](../Concepts/adaptive-failures.md).

[Explore the full diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md).

## Timestamped rewatch guide

| Rewatch from | Topic |
|---|---|
| [0:00](https://www.youtube.com/watch?v=fbwDnpuys7w&t=0s) | Why repeated outages occur despite reliable infrastructure |
| [1:51](https://www.youtube.com/watch?v=fbwDnpuys7w&t=111s) | Three problems: excess brittleness, limits of robustness, hidden sources of resilience |
| [2:42](https://www.youtube.com/watch?v=fbwDnpuys7w&t=162s) | Robust-yet-fragile behavior as a signature of complexity |
| [3:44](https://www.youtube.com/watch?v=fbwDnpuys7w&t=224s) | SNAFU catching as essential adaptive work |
| [4:49](https://www.youtube.com/watch?v=fbwDnpuys7w&t=289s) | Designing for future adaptive potential |
| [7:10](https://www.youtube.com/watch?v=fbwDnpuys7w&t=430s) | The difficulty of sustaining capacity that appears idle |
| [8:11](https://www.youtube.com/watch?v=fbwDnpuys7w&t=491s) | The next unfamiliar challenge and ability to keep pace |
| [9:59](https://www.youtube.com/watch?v=fbwDnpuys7w&t=599s) | Migrating saturation in digital incident cases |
| [12:12](https://www.youtube.com/watch?v=fbwDnpuys7w&t=732s) | Difficulty seeing saturation and cross-layer effects |
| [13:17](https://www.youtube.com/watch?v=fbwDnpuys7w&t=797s) | Management, anticipation and architecture |

## Detailed study notes

### 1. Reliability and resilience answer different questions

The talk begins with dependable digital systems that still experience disruptive outages, despite substantial expertise and investment. A reliable service is a valuable achievement. But a record of successful operation does not establish that surprise is rare or that the response repertoire covers every future challenge.

Woods highlights excess brittleness that is not yet recognized, the continuing importance but insufficiency of robust defenses, and the overlooked sources of extensibility. These are design and organizational questions: can a system respond when new disturbances, interdependencies or combinations exceed the modes for which it has prepared?

### 2. SNAFU catching is normal work

Technical systems are never exactly as their models imply. Operators notice anomalies, improvise, reconcile plans with conditions, communicate across layers, and act to avoid larger problems. SNAFU catching names the continuous adaptive work that prevents gaps and disturbances from becoming losses of valued function. It is not synonymous with heroic rescue after catastrophe.

The STELLA workshop report, a complementary empirical source, studied how technical responders handle unusual behavior and why post-event inquiry should make their knowledge and coordination work visible. A resilience perspective treats this work as evidence of the capacity needed in the system, not as a nuisance to eliminate by assumption.

### 3. Readiness, not merely response success

An incident demonstrates something about the match between a challenge and a system's capability at that time. The harder question is whether the organization has a way to extend its response under the next case, which may be unfamiliar. Readiness cannot be invented reliably in the middle of severe time pressure; it arises from prior training, skills, relationships, information, authority, and options.

A practical management challenge is sustaining those capabilities despite pressure to achieve ordinary short-term efficiencies. If adaptive potential does not show up in regular performance metrics, it may appear superfluous. Removing it seems inexpensive until challenge demands exceed remaining options.

### 4. Migrating saturation and “going solid”

As one part of a network becomes overloaded, actions intended to protect it may transmit pressure into adjacent layers. A component's limitation might be technically fixed but leave operators, customer-facing teams or coordinators saturated. The next bottleneck can be in a different subsystem or role entirely. The talk uses this as a way to analyze digital incidents, in parallel with observations from clinical settings.

Cook and Rasmussen's complementary study of hospital dynamics shows how erosion of buffers makes distant actions tightly coupled. The term going solid is useful in understanding a sudden transition to a harder-to-control regime, but do not infer the same causal mechanism for every incident without investigation.

### 5. Why managers need adaptive capacity too

During severe challenges, management is another bounded unit in a layered network. It can create room for maneuver or intensify problems through information demands, conflicting target pressures, delayed decisions and misjudgment of response capacity. The relevant design includes the social and organizational layers, not just technical failover.

Useful questions: Can decision makers see how different units cope? Can support be offered without overloading scarce responders? Can nonessential work be deferred and regional consequences understood? Can management revise its assumptions based on evidence from practice? Resilience is an orientation toward future adaptive capability, not a static certification.

## Worked application (original illustration)

A fictitious cloud service passes known failover tests. An unfamiliar combined partial failure triggers retry storms and ambiguous symptoms. Engineers fix the primary fault, but recovery traffic increases pressure on a dependent service and on the incident coordination channel. A useful investigation examines how saturation moves, what responders noticed, where support increased or consumed capacity, and what preparatory investments would support the next unusual case. This is a synthetic example, not a factual reconstruction of an outage.

## Common misunderstandings

| Tempting misreading | Better interpretation |
|---|---|
| More reliability engineering means resilience is no longer needed. | Reliability and robustness are valuable within their modeled scope; surprise and boundary vulnerability persist. |
| A postmortem should focus only on the broken component and preventing recurrence. | It should also discover how adaptive work succeeded or was stymied and prepare for different future surprises. |
| Managers only need to demand faster recovery. | Demanding immediate performance can consume the capacity that response teams need; management has its own adaptive limits. |

## Connect this lecture

[14 · Beyond Surge Capacity](../Lectures/14-Beyond-Surge-Capacity.md) · [02 · Tangles, Tradeoffs, and Robust Yet Fragile](../Lectures/02-Tangles-Tradeoffs-Robust-Yet-Fragile.md) · [03 · Robust Yet Fragile — Director's Cut](../Lectures/03-Robust-Yet-Fragile-Directors-Cut.md) · [04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md)

Further synthesis: [Whole-course map](../Synthesis/01-Course-Map.md) · [Diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Practical workbook](../Synthesis/04-Practice-Workbook.md)

## Review this lecture

1. Close the lecture notes and explain the central argument in your own words.
2. Complete the [review questions and answer key](../Review/11-Why-Reliable-Systems-Fail.md).
3. Practice the [retrieval cards](../Flashcards/11-Why-Reliable-Systems-Fail.md) and apply a concept to your own example.

## Source trail

- [Exact lecture video and transcript UI](https://www.youtube.com/watch?v=fbwDnpuys7w): expand its description and choose **Show transcript**.
- [Adobe Summit Talk — official companion](../Sources/adobe.md)
- [SNAFU Catchers Consortium / Woods (2017). STELLA workshop report.](../Sources/stella.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Cook, R. I. How Complex Systems Fail.](../Sources/cook.md)
- [Cook, R. & Rasmussen, J. (2005). “Going solid”: a model of system dynamics and consequences for patient safety.](../Sources/going-solid.md)

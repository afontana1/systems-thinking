# 07 — Resilience Engineering for Systems Engineering

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concepts](../Concepts/README.md) · [Review](../Review/README.md) · [Flashcards](../Flashcards/README.md) · [Sources](../Sources/README.md)

**Playlist item 07 of 14 · Part 1 of 2**  
[Watch the exact playlist video](https://www.youtube.com/watch?v=EfBjAIttqWI) · Caption endpoint approx. 1:12:34 · 536 timestamped caption segments visible at retrieval

**Evidence status:** The corresponding YouTube transcript was opened and inspected. Selected caption passages across the lecture were reviewed, with course descriptions, known chapters and relevant research used for cross-checking. These are original explanatory notes, not a transcript or official slide deck. Timestamp links are approximate entry points, not verbatim references.

[← 06](06-Tradeoffs.md) · [Lecture index](README.md) · [08 →](08-Lines-of-Inquiry.md) · [Review questions (7)](../Review/07-Resilience-Engineering-for-Systems-Engineering.md) · [Flashcards (8)](../Flashcards/07-Resilience-Engineering-for-Systems-Engineering.md)

## Central argument

The longest lecture turns resilience engineering back on the engineering profession itself. Woods uses his work and recollections of nuclear power, aviation and digital systems to illustrate how design methods respond to complexification but can become constrained by their own previous successes, institutional roles and assumed models. The central insight is that component decomposition and verification cannot fully anticipate the emergent behavior of an evolving sociotechnical system.

## Key terms and concept notes

[Growth and Complexification](../Concepts/complexification.md) · [Tangled Layered Networks and Units of Adaptive Behavior](../Concepts/tangled-networks.md) · [Model Surprise, Staleness and Miscalibration](../Concepts/model-surprise.md) · [Work as Imagined and Work as Done](../Concepts/work-as-done.md) · [Locality and Limits on Perspective](../Concepts/locality.md) · [Three Patterns of Adaptive Failure](../Concepts/adaptive-failures.md) · [Perspective Contrast, Revision and Reframing](../Concepts/perspective-contrast.md)

## Visual models for this lecture

These are original, offline SVG study aids rather than reproductions of the slides. Follow the linked concept notes for the expanded mechanisms, qualifications, and worked formalisms.

### Locality: each observer sees only part

![Locality: each observer sees only part](img/locality.svg)

*A central aggregate is also a perspective, not a view from nowhere. The partial views overlap, but no single signal establishes the complete state.*

[Deep dive: Locality and Limits on Perspective](../Concepts/locality.md).

### Work imagined versus work performed

![Work imagined versus work performed](img/work-as-done.svg)

*A comparison reveals how situated adaptations handle conditions not captured in the plan. Neither departure nor compliance automatically establishes safety, quality or blame.*

[Deep dive: Work as Imagined and Work as Done](../Concepts/work-as-done.md).

### From observations to a revisable explanatory model

![From observations to a revisable explanatory model](img/evidence-to-model.svg)

*Investigate normal work, anomalous work, and different positions before claiming a mechanism. Original study workflow; iterative rather than a fixed required research protocol.*

[Further explanation](../Synthesis/07-Formalism-and-Measurement.md).

[Explore the full diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md).

## Timestamped rewatch guide

| Rewatch from | Topic |
|---|---|
| [0:00](https://www.youtube.com/watch?v=EfBjAIttqWI&t=0s) | Introduction to systems engineering as an adaptive practice |
| [1:48](https://www.youtube.com/watch?v=EfBjAIttqWI&t=108s) | Three Mile Island as a disruption of accepted engineering assumptions |
| [5:02](https://www.youtube.com/watch?v=EfBjAIttqWI&t=302s) | Complexity, control and the need to revise models |
| [12:00](https://www.youtube.com/watch?v=EfBjAIttqWI&t=720s) | Different institutional roles and perspectives on good engineering |
| [14:55](https://www.youtube.com/watch?v=EfBjAIttqWI&t=895s) | Early alarm system and control-room design work |
| [21:09](https://www.youtube.com/watch?v=EfBjAIttqWI&t=1269s) | Decomposition; connections between components |
| [24:14](https://www.youtube.com/watch?v=EfBjAIttqWI&t=1454s) | Risk analysis and interactions beyond individual failures |
| [28:35](https://www.youtube.com/watch?v=EfBjAIttqWI&t=1715s) | Sneak paths and unexpected dependency routes |
| [33:04](https://www.youtube.com/watch?v=EfBjAIttqWI&t=1984s) | Common-mode problems and tractability |
| [37:39](https://www.youtube.com/watch?v=EfBjAIttqWI&t=2259s) | Failure attribution and the limits of requiring work to rule |
| [42:03](https://www.youtube.com/watch?v=EfBjAIttqWI&t=2523s) | Emergent consequences and fragmentation |
| [49:21](https://www.youtube.com/watch?v=EfBjAIttqWI&t=2961s) | Integration and the limits of complete dependency maps |
| [53:55](https://www.youtube.com/watch?v=EfBjAIttqWI&t=3235s) | Digital service observations: discoveries about how systems really work |
| [1:01:12](https://www.youtube.com/watch?v=EfBjAIttqWI&t=3672s) | Fresh perspectives and expertise |
| [1:04:14](https://www.youtube.com/watch?v=EfBjAIttqWI&t=3854s) | Remaining capacity and local versus regional views |
| [1:08:44](https://www.youtube.com/watch?v=EfBjAIttqWI&t=4124s) | Stale views and the continuing evolution of engineering |

## Detailed study notes

### 1. A disruption exposes the model, not only the failure

Woods begins with the aftermath of the Three Mile Island nuclear accident, discussed as a learning event for the discipline. His concern is how assumptions about control of a complex process, the relation of people and technology, and the ability of engineering to specify good operation are challenged by real events. A disruption is a test of a model's limits, including whether designers understand the operating environment and whether operators have information for reasoning about process conditions.

The lecture is partly autobiographical and retrospective. Treat its accounts as Woods's perspective on the evolution of engineering, not a neutral or exhaustive event chronology. The value is in comparing modeling assumptions before a challenge with what the system did under actual conditions.

### 2. Decomposition is valuable with limitations

A traditional engineering strategy divides a complicated design into mostly independent pieces, specifies interfaces, designs and validates each piece, and integrates them. This is an important method for keeping work manageable. But success depends on assumptions about the stability and completeness of interfaces and their interactions. When combinations create unexpected effects, individually verified components can produce undesirable emergent system behavior.

The lecture discusses risk analysis and the search for unexpected pathways through a design. A sneak path refers to an interaction that bypasses intended assumptions or expected routes. Common-mode effects arise when nominally separate safeguards or functions depend on a shared source of disruption. These concepts point toward the limits of independence and completeness assumptions. The design challenge expands from calculating outcomes for known scenario sequences toward supporting discovery of novel combinations and capacity to adapt.

### 3. Systems engineering is itself a TLN

Engineers, vendors, specialists, management, operators and regulators occupy different roles and experience different pressures. Interface contracts, milestones, organizational responsibilities and verification tasks distribute work, but also fragment what each party sees. Local competence at meeting a specification does not guarantee that regional mission goals are met. Changes made to satisfy one unit's constraint can transfer a problem into another's work.

When a failure occurs, pressure can favor blame, restrictive rule enforcement, or retreat into a narrow role. Those responses may obscure the relationship between normal adaptations and event outcomes. The lecture encourages looking at how the system is controlled in practice, and what other ways of functioning are available when the originally specified arrangement proves inadequate.

### 4. Be cautious about the dream of exhaustive maps

Cross-system maps, requirements and tests can improve the shared model. Woods questions whether exhaustive identification of all evolving interdependencies is tractable, particularly as changes modify the thing being mapped. A component status can be technically correct while misleading system-level interpretation. In digital services, practitioners may discover unexpected behavior during a successful or unsuccessful response; learning can concern how the system normally works, not just what broke.

This is not a reason to abandon modeling. It is a reason to keep models revisable, to expose contradictions, and to include multiple operational and engineering perspectives. Good maps should help actors anticipate and coordinate rather than substitute for adaptation.

### 5. Human expertise and engineering adaptation

The lecture invokes firsthand work on alarm systems and other cross-domain projects to demonstrate that expertise does not mean merely executing a predetermined rule set. Good practitioners adjust work, recognize meaningful anomalies, and draw on knowledge outside their nominal scope when the need emerges. This skill is not unlimited; expert people have bounded attention, time and access to what is happening elsewhere.

Fresh perspectives can challenge what insiders have normalized. Conversely, outsiders can misunderstand the difficult work that insiders continually manage. Combine perspectives rather than romanticizing either position. This supports the idea of work-as-done and the law of fluency, developed later in the playlist.

### 6. Why the discipline must adapt

Systems engineering has evolved in response to disruptions, new technological possibilities and accumulated experience. Earlier adaptations achieved valuable capability, but their institutionalization can also narrow what future problems get recognized. The proper response to a model surprise is sometimes to revise or reframe the method used to reason about the system, not just modify the product specification.

The implication is especially salient at integration boundaries. Support shared knowledge of emerging dependencies; ensure actors can collaborate beyond fixed roles; investigate normal and challenged work; preserve mechanisms to reconfigure the design and organization when assumptions no longer fit.

### 7. Suggested way to revisit this lecture

Watch in segments. First focus on the historical narrative and its challenges to established models; second on decomposition, interface assumptions and emergent interactions; third on organizational conditions and pressure; finally on capacity, perspective and continuing adjustment. Use the chapter markers as approximate entry points, then follow the actual transcript for the nuanced examples. The lecture spans enough ground that treating it as a single narrow thesis loses much of its meaning.

## Worked application (original illustration)

A fictional rail signaling upgrade specifies every new component against its own contract. The integration exercise passes familiar test cases. In live operation, rerouting, maintenance work and a software version change interact in a way that none of the component teams modeled. A resilience-oriented review would preserve the benefits of verification while examining the changing dependencies, how operators detect discrepancies, how teams can adjust priorities and how quickly cross-role expertise can be mobilized. The example is an analogy, not an accident reconstruction or operational recommendation.

## Common misunderstandings

| Tempting misreading | Better interpretation |
|---|---|
| The lecture is an argument against decomposition or verification. | These remain valuable; the argument is against treating them as sufficient for every evolving interaction. |
| A complete static dependency inventory would make all surprise impossible. | The network and its use change, so any inventory remains bounded and must be updated. |
| Human departures from procedures are necessarily defects. | Some adaptations maintain viable function under conditions that procedures did not anticipate; they can also introduce risk and require study. |

## Connect this lecture

[05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [08 · Lines of Inquiry](../Lectures/08-Lines-of-Inquiry.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [12 · High-Frequency Trading: A Case Study in Growth and Complexification](../Lectures/12-High-Frequency-Trading.md) · [13 · Model Surprise](../Lectures/13-Model-Surprise.md)

Further synthesis: [Whole-course map](../Synthesis/01-Course-Map.md) · [Diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Practical workbook](../Synthesis/04-Practice-Workbook.md)

## Review this lecture

1. Close the lecture notes and explain the central argument in your own words.
2. Complete the [review questions and answer key](../Review/07-Resilience-Engineering-for-Systems-Engineering.md).
3. Practice the [retrieval cards](../Flashcards/07-Resilience-Engineering-for-Systems-Engineering.md) and apply a concept to your own example.

## Source trail

- [Exact lecture video and transcript UI](https://www.youtube.com/watch?v=EfBjAIttqWI): expand its description and choose **Show transcript**.
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Branlat, M. & Woods, D. D. (2010). How Do Systems Manage Their Adaptive Capacity to Successfully Handle Disruptions? A Resilience Engineering Perspective.](../Sources/branlat2010.md)
- [Cook, R. I. How Complex Systems Fail.](../Sources/cook.md)
- [David Woods — Ohio State University faculty profile](../Sources/woods-profile.md)

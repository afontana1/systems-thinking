# Three Patterns of Adaptive Failure

[Concept index](README.md) · [Course map](../Synthesis/01-Course-Map.md) · [Home](../README.md)

## Definition

Three recurrent ways systems lose effective adaptation: decompensation, locally useful but globally damaging action, and persistence with previously successful but stale behaviors.

## Mechanism and significance

Decompensation concerns tempo: the capacity to respond is exhausted as challenges develop and cascade. Cross-purposes concerns interdependence and scale: a local goal-directed response harms the region. Rigidity concerns learning and context: a model or tactic continues after conditions move beyond it. The mechanisms reinforce each other. A stale view can encourage a local decision that overloads another role and leads to decompensation. The opposites are timely anticipation and extension, synchronization and reciprocity, and revision and reframing. Analyze concrete evidence of interactions rather than labeling every adverse result with all three.

## Visual model

![Three patterns of adaptive failure](img/adaptive-failures.svg)

*Distinct analytical questions; all three patterns can appear in one episode. Patterns follow Branlat & Woods (2010); arrows and examples are original study interpretations.*

## Second-pass concept deep dive

### Three patterns, not three mutually exclusive root causes

Branlat and Woods's framework earns its value by directing attention to how adaptation is organized, rather than assigning a generic label after an undesirable outcome. Each failure pattern asks a different question about the dynamic relation between demand, responses and the network:

1. **Decompensation:** escalating demands exhaust the system's ability to keep compensating. Reorganization or mobilization may come too late.
2. **Working at cross-purposes:** locally reasonable adaptations conflict when combined, because actors have partial views and interact through dependencies or shared goals.
3. **Getting stuck in outdated behaviors:** previously effective ways of working persist after the assumptions behind them have changed.

The same episode can exhibit all three. A unit clings to an outdated prioritization scheme; multiple units send work to the same resource; accumulating secondary demand then overwhelms that resource. The labels are analytical patterns rather than a sequence of necessary stages.

### Distinguishing evidence in an episode

| Pattern | Evidence to seek | Counterexample to avoid |
|---|---|---|
| Decompensation | rising compensatory work, fewer alternatives, inability to recover between demands, nonlinear decline | every isolated processing error |
| Cross-purposes | interdependent local decisions, incompatible timing or resource usage, transferred constraints | mere disagreement without operational interaction |
| Outdated behavior | evidence that model fit changed, signals overlooked or interpreted through old assumptions, unchanged response despite new condition | continuing a proven method that still fits |

For a hypothetical data processing incident: a batch grows beyond routine capability, operations and development independently use the same fallback resource, and a checklist designed for local outages sends both to that same resource. Investigate the growth of queue/work effort, the overlap of decisions and the mismatch of the checklist—not just the final service outcome.

### Implications for intervention

Decompensation calls for detecting diminishing options and enabling redistribution/reconfiguration before exhaustion. Cross-purposes calls for revealing relationships, synchronizing and negotiating goal conflicts. Outdated behavior calls for discovering anomalies, contrasting perspectives and revising frames. These are hypotheses for improving the arrangement, not automatic treatments; a new coordination layer might itself add load, and indiscriminate policy changes may destroy working adaptations.

Read [Branlat & Woods](../Sources/branlat2010.md) and [Lecture 8](../Lectures/08-Lines-of-Inquiry.md). See [saturation](saturation.md), [tangled networks](tangled-networks.md), [model surprise](model-surprise.md), [synchronization](synchronization.md) and [perspective contrast](perspective-contrast.md).

## Diagnostic question

which capacity is being consumed, which goals conflict, and which beliefs have not caught up with change?

## Boundary / caution

Not a taxonomy of human faults; these are emergent patterns of adaptive systems, including well-intentioned actors.

## Lectures

[04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [07 · Resilience Engineering for Systems Engineering](../Lectures/07-Resilience-Engineering-for-Systems-Engineering.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [11 · Why Do Reliable Systems Fail?](../Lectures/11-Why-Reliable-Systems-Fail.md) · [14 · Beyond Surge Capacity](../Lectures/14-Beyond-Surge-Capacity.md)

## Connected concepts

[Saturation and Migrating Overload](saturation.md) · [Synchronization](synchronization.md) · [Model Surprise, Staleness and Miscalibration](model-surprise.md) · [Perspective Contrast, Revision and Reframing](perspective-contrast.md)


## Sources and further reading

- [Branlat, M. & Woods, D. D. (2010). How Do Systems Manage Their Adaptive Capacity to Successfully Handle Disruptions? A Resilience Engineering Perspective.](../Sources/branlat2010.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Video 4 — The Science and Pragmatics of RE through the lens of Complexification](../Sources/course4.md)

## Practice

Explain this idea with a concrete example. Then identify a superficially similar example that does **not** demonstrate it, and state why. Use the [practical workbook](../Synthesis/04-Practice-Workbook.md) for an extended application.

**Deep-dive study:** [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) · [Advanced concept flashcards](../Flashcards/Concept-Deep-Dive.md) · [Full SVG atlas](../Synthesis/03-Diagram-Atlas.md).

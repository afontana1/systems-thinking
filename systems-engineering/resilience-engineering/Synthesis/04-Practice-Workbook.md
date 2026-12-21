# Practical resilience engineering workbook

[Home](../README.md) · [Theory deep dive](02-Graceful-Extensibility-Theory.md) · [Case comparison](05-Case-Comparison.md)

Use these analytic exercises to apply the course. They are original prompts, not official CSEL methods or validated assessment scales. They do not prescribe clinical, financial, aviation or other safety-critical operations. Use domain-specific standards and specialists for real interventions.

## 1. Define the system and its viability

Choose an activity you know (e.g., production support, local logistics, a public service, or a university group). State:
- Focal system or region:
- Valued services / goals:
- Relevant stakeholders:
- Typical operating conditions:
- Time horizon:
- Unacceptable loss:
- Evidence of successful ordinary performance:
- Uncertainties about future conditions:

Compare a proximal metric with a longer-range concern. What trade-off does the metric hide? [Viability](../Concepts/viability.md)

## 2. Map interacting units and constraints

| Unit or role | Goals and pressures | Resources & expertise | What it observes | Dependencies and costs imposed elsewhere | What helps when it approaches saturation |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

Draw provisional edges between units. Label which dependencies are ordinary, newly strengthened, intermittent, or known only under strain. List views that the map may omit. Revisit the diagram after a change and note what new links appeared. [TLN](../Concepts/tangled-networks.md)

## 3. Study ordinary successful adaptation

Interview or observe people with consent; distinguish their account of the time from hindsight. Questions:
1. What was difficult despite the successful outcome?
2. Which small mismatch did you handle before it became a problem?
3. Which goals conflicted? What did you put aside, and how did you know?
4. What expertise, tool or relationship made the difference?
5. Which of these mechanisms was invisible to surrounding roles?
6. If work increased by a modest amount, what would you have had to change?

Capture evidence instead of judgment:

| Observation | Work as believed by others | Work as observed/reported | What it reveals about constraints | Further evidence needed |
|---|---|---|---|---|
| | | | | |

Connect to the [fluency law](../Concepts/fluency.md) and [SNAFU catching](../Concepts/snafu-catching.md). Do not attribute undocumented motives to participants.

## 4. Trace capacity and tempo

Make a conceptual timeline around a challenge. Note these separately:
- demand trajectory and composition;
- actions available at each phase and their activation time;
- emerging bottlenecks and options remaining;
- changes in information or uncertainty;
- attempts to recruit help and coordination costs;
- shifting priorities and trade-offs;
- effects on adjacent units;
- recovery and deferred work.

Identify whether there is evidence for a declining response rate relative to challenges, a local action that transfers pressure, or a model that became stale. These are possible hypotheses, not a checklist of mandatory conclusions. [Three traps](../Concepts/adaptive-failures.md)

## 5. Assess net adaptive value of an improvement

| Criterion | Before | Expected after | Evidence to track post-deployment | Potential unintended consequence |
|---|---|---|---|---|
| Ordinary value / robust optimality | | | | |
| Handling unfamiliar conditions | | | | |
| Skill and expertise availability | | | | |
| Scalable coordination | | | | |
| Change in demand and scope | | | | |
| Time to make help effective | | | | |

Ask if another role will consume the gain, whether future adaptability becomes more or less expensive, and which metrics could obscure that change. Record how to revisit the decision after future changes. [Trade-offs](../Concepts/tradeoffs.md) · [NAV](../Concepts/net-adaptive-value.md)

## 6. Explore alternatives rather than prescribe one intervention

Generate three candidate interventions:
- improve normal or modeled performance;
- improve future extensibility;
- change the organization of the network or its information flow to support both.

For each, specify the mechanism rather than the label, costs, assumptions, roles affected, and one possible failure mode of the intervention. Could it reduce another unit's capacity? What would falsify your prediction?

## 7. Recalibrate models

Write down a current model of how a process works. List three assumptions and where each is valid. Choose a discrepancy, compare accounts by people from different roles, and record what is known, uncertain and contradicted. Decide whether incremental revision appears sufficient or a more fundamental reframing is warranted. Revisit after the process changes. [Model surprise](../Concepts/model-surprise.md)

## 8. Capstone deliverable

Create a short analysis with this structure:
1. System and valued functions.
2. Initial model with explicit assumptions.
3. Adaptive history and opportunity/change trajectory.
4. Current network map and trade-space.
5. Evidence of fluent work, strain or shifting boundaries.
6. Analysis of the three patterns, where supported.
7. Candidate interventions for anticipation, synchronization and reframing.
8. Evaluation using the two types of capacity, trade-offs and uncertainty.
9. What would you seek to learn next?

Rubric (original training rubric): 0 = absent, 1 = asserted, 2 = specific with evidence. Score each of the nine elements. Prefer quality of evidence and mechanism over using every concept. A high score does not certify the real system as resilient.

## Second-edition support

![From observations to a revisable explanatory model](img/evidence-to-model.svg)

*Investigate normal work, anomalous work, and different positions before claiming a mechanism. Original study workflow; iterative rather than a fixed required research protocol.*

Use the [formalism and measurement lab](07-Formalism-and-Measurement.md) and [advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) to practice constructing and critiquing models.

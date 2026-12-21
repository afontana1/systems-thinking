# Formalism, measurement & worked modeling lab

[Home](../README.md) · [Concept index](../Concepts/README.md) · [Diagram atlas](03-Diagram-Atlas.md) · [Advanced exercises](../Review/Concept-Deep-Dive-Exercises.md)

The point of mathematical representations is to clarify **which assumptions make a claim true**, not to establish an all-purpose resilience score. The course draws on mathematical robust-yet-fragile work and Woods's theory, but the examples in this note are newly authored teaching models, not equations claimed to have been supplied in the lectures.

![Robustness, restoration, graceful extensibility and sustained adaptability](img/four-concepts.svg)

## 1. A vocabulary of models and their domains

| Representation | Explained quantity | Assumptions to check | Primary concept |
|---|---|---|---|
| State and viable set | Trajectories compatible with critical constraints | relevant state, time horizon, valued functions, feasible actions | [Viability](../Concepts/viability.md) |
| Feasible option set | Which actions can be activated | adequate resources, authorization, lead times, joint feasibility | [CfM](../Concepts/capacity-for-maneuver.md) |
| Disturbance set and robust optimization | Worst modeled performance | specified loss, uncertainty set and model fit | [Robustness](../Concepts/robustness.md) |
| Pareto front | Non-dominated alternatives on selected objectives | comparable context, direction of preference, feasibility | [Trade-offs](../Concepts/tradeoffs.md) |
| Fluid queue | Backlog accumulation and drainage | homogeneous jobs, compatible rates, no loss, known service rate | [Saturation](../Concepts/saturation.md) |
| Multiplex network | Relationships mediating local action | defined edge semantics, changing topology and timing | [TLNs](../Concepts/tangled-networks.md) |
| Partial observation model | Different views of underlying state | observation process, delay, blind spots, noise | [Locality](../Concepts/locality.md) |
| Two-coordinate performance | Base and boundary adaptive value | explicit contexts, distinct evidence, no unjustified aggregate | [NAV](../Concepts/net-adaptive-value.md) |

## 2. Worked example: a queue with a second unit

Assume one homogeneous class of requests, constant time steps of one hour, and no initial backlog. Unit A processes up to 10 tasks/hour; its arrivals are 12/hour in hours 1–3, then 8/hour. Without assistance its backlog evolves 0, 2, 4, 6, 4, 2, 0. After an arrival peak, A still has three hours of extra work.

Introduce unit B with 7 tasks/hour processing capacity and 5 own incoming tasks/hour. From hour 2, A redirects 3 incoming tasks/hour to B for two hours. A now sees 9/hour for hours 2–3; its backlog goes from 2 to 1 to 0. B's load goes from 5 to 8/hour while the transfer occurs; it accumulates two tasks across two hours, then clears them in an hour after transfer stops. Local relief is real but not free, and joint clearance time changes.

![Overload migrates across dependencies](img/migrating-overload.svg)

Modify the problem: B requires a specialist already working for A, and the transfer consumes coordination time. The arithmetic above no longer holds because service rates and coordination obligations become coupled. Ask what observations would let us estimate the change in effective processing and whether a different allocation helps both units.

This does **not** model actual clinical demand, deadlines, multiple skills, fatigue, or time-varying urgency. Those are reasons to use it as a transparent approximation only.

## 3. Worked example: common cause and conditional guarantees

Under independent component unavailability p for each of two backups, both unavailable has probability p². If a shared cause with probability q disables both, and conditional on no shared cause their individual unavailability remains independent with probability p, the probability of joint unavailability is q + (1−q)p².

With p=.02 and q=.01, this changes from .0004 (0.04%) to .010396 (about 1.04%). The model's purpose is to reveal the assumed dependency, not to estimate a real outage probability. Conditional probability p has a different role in the modified model. An observed history of successful failover for independent component failures tells us relatively little about a previously omitted shared cause.

For an assessment, specify the disturbance types included in tests, locate shared dependencies, and record residual risks. Compare [robustness](../Concepts/robustness.md) and [brittleness](../Concepts/brittleness.md).

## 4. Worked example: time and option feasibility

A challenge requires an effective response in 45 minutes. Invent four options for a unit:

| Option | Prep and execution time | Other conditions | Currently feasible? |
|---|---:|---|---|
| A | 30 min | local authority present, right skill available | Yes |
| B | 50 min | suitable help available | No, late |
| C | 15 min | required access denied | No |
| D | 20 min | relies on same scarce specialist as A | Yes alone, not necessarily jointly |

If only option B fits a newly recognized challenge, prior capacity to select A and D is irrelevant. A response may require generating another option, changing the deadline (if permissible), or reorganizing prerequisites. If a neighboring unit makes access possible, C enters the feasible repertoire. If the challenge type changes again, feasibility needs reassessment.

This is an illustrative option-by-option test, richer than a headcount but still unable to quantify trust, novel strategies, fatigue, or the entire range of future challenge.

## 5. Worked example: comparing two kinds of adaptive value

![Two different performance/resource relationships](img/nav-performance-resource.svg)

Using the example scores in [NAV](../Concepts/net-adaptive-value.md), a team compares original (7,6), optimized (9,3), prepared (6,8), and changed architecture (8,8). The first coordinate describes robust optimality and the second extension. The changed architecture dominates the original in this chosen scoring rubric. Suppose a non-negotiable criterion requires GE ≥ 6; the optimized alternative is infeasible regardless of its RO score. If RO ≥ 7 is also necessary, the prepared alternative is infeasible as well.

Thresholds are not universally supplied by the theory. They must be chosen with the relevant stakeholders and grounded in evidence and critical constraints. A scalar score adds further normative assumptions and can conceal a failure to meet a threshold. A better architecture may change the frontier without eliminating trade-offs.

## 6. Worked example: hidden effort through competing hypotheses

One month of reported service success looks like the prior month. Hypothesis A: actual work became easier. Hypothesis B: the work became more demanding, but expert compensation preserved outcomes. Arrival volume and outcome reliability alone do not distinguish them. Evidence might include exception-handling work, coordination messages, delays in preventive tasks, skill requirements, and contemporaneous accounts.

![Iterative inquiry](img/evidence-to-model.svg)

Interpret those indicators carefully. More communication can reflect investment in new relationships rather than overload. More deferred work may be a deliberate rescheduling decision. Observation across contexts and perspectives is necessary before making a causal claim.

## 7. From metric to evidence

| Explanatory claim | Possible evidence | Why the indicator alone is not enough |
|---|---|---|
| Saturation risk is increasing | backlog slope, deferred tasks, rising coordination effort, narrowing options | work mix, priority and recovery ability may change |
| CfM is eroding | unavailable skills, long lead times, lost authority or repeated drawdown of reserves | a nominal resource count does not show usable options |
| Neighbor support extended capacity | timing of aid, released bottleneck, alternative routes, aftereffects | aid may displace load or coincide with external improvement |
| Current performance conceals strain | stable output alongside effort and deferred commitments | rising effort may be transitional or preparatory |
| Model fit is stale | invalidated predictions, discrepant observations, unseen dependency | rare events or noisy observations alone are insufficient |
| Both dimensions of NAV improved | distinct before/after base and boundary evidence under comparable contexts | shifts in demand and selection bias can distort comparisons |

When deciding whether a representation is useful, record: system boundary, unit of analysis, timescale, variables and units, required goals, data origin, uncertainty, assumptions about relationships, plausible alternatives, and a criterion for revising the model.

## 8. Exercises and further reading

Use the [advanced exercises](../Review/Concept-Deep-Dive-Exercises.md) to calculate and critique these models, and the [advanced flashcards](../Flashcards/Concept-Deep-Dive.md) for retrieval practice. Read [Alderson & Doyle 2010](../Sources/alderson2010.md), [Carlson & Doyle 2000](../Sources/carlson2000.md), [Woods 2015](../Sources/woods2015.md), and [Woods 2018](../Sources/woods2018.md) for their own formulations and qualifications; contrast with the empirical application in [Chuang et al. 2021](../Sources/formosa2021.md).

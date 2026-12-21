# Advanced concept exercises — modeling and interpretation

[Home](../README.md) · [Review index](README.md) · [Formalism and measurement lab](../Synthesis/07-Formalism-and-Measurement.md) · [Advanced flashcards](../Flashcards/Concept-Deep-Dive.md)

14 new exercises using original hypothetical scenarios. For each, state assumptions, calculate where appropriate, then critique the model and explain what further evidence is necessary. Model answers are illustrative and not exhaustive.

## 01 · Viability

A team meets all current service targets but postpones training and preventive work for six weeks. Construct a viable-state model with at least four state variables and explain which data could challenge the claim of viability.

<details>
<summary>Show model answer</summary>

Include current outcome quality, available qualified capacity, deferred work and recovery/learning capacity. Specify critical limits over a future horizon. Successful current output is insufficient; rising deferred work, shrinking feasible options, loss of coverage and demand changes can threaten future trajectories. See adaptive capacity and two horizons.

[Concept deep dive](../Concepts/viability.md) · [Open concept figure](../img/viability.svg)

</details>

## 02 · The Adaptive Universe

A capability upgrade reduces processing time by 40%, but six months later the system again appears pressured. Propose two competing causal explanations and observations to distinguish them.

<details>
<summary>Show model answer</summary>

Induced new demand and dependencies may consume the gain; an unrelated change in work mix or staffing may independently constrain capacity. Trace changes in user expectations, commitments, dependencies, work mix and resource availability. Initial success alone does not establish which mechanism drove current stress.

[Concept deep dive](../Concepts/adaptive-universe.md) · [Open concept figure](../img/adaptive-universe.svg)

</details>

## 03 · Trade-offs and Tradespace

Consider plans A=(9,3), B=(7,7), C=(4,9), D=(6,5), maximizing both scores. Identify dominated points. Add E=(8,8), then require both scores ≥6. Which options remain admissible and non-dominated?

<details>
<summary>Show model answer</summary>

D is dominated by B. Before E, A/B/C are non-dominated. With E, B and D are dominated. With both minimums, B and E are admissible, but only E is non-dominated. These scores are invented and the choice of criteria and constraints is normative.

[Concept deep dive](../Concepts/tradeoffs.md) · [Open concept figure](../img/tradeoffs.svg)

</details>

## 04 · Competence Envelope and Borderlands

A unit handles 100 routine requests at once or 20 novel requests; a mixed batch of 70 routine and 15 novel ones exceeds its capability. Why is this coherent? Sketch a two-dimensional envelope and list missing assumptions.

<details>
<summary>Show model answer</summary>

The total quantity is not the only relevant dimension. Work types may require overlapping non-substitutable specialist time and concurrent coordination. Plot routine and novel demand separately; two demonstrated points do not fix the whole boundary. Inspect deadlines, skill mix, shared resources, current obligations and ability to reorganize.

[Concept deep dive](../Concepts/competence-envelope.md) · [Open concept figure](../img/competence-envelope.svg)

</details>

## 05 · Brittleness and Robust Yet Fragile

In the hypothetical two-backup model, p=.04 conditional on no shared cause and q=.005. Compute the probability both are unavailable and explain why success on known failover tests can miss it.

<details>
<summary>Show model answer</summary>

q+(1−q)p² = .005 + .995×.0016 = .006592 (0.6592%). Without shared cause the independent value is .0016 (0.16%). The guarantee depends on the modeled structures and common dependence assumptions; this is not a real reliability estimate.

[Concept deep dive](../Concepts/brittleness.md) · [Open concept figure](../img/brittleness.svg)

</details>

## 06 · Synchronization

A receiving unit needs 35 minutes to prepare, notification arrives 20 minutes before handoff, and its work must start at handoff. Compute the lead-time margin and describe a non-numerical failure mode.

<details>
<summary>Show model answer</summary>

20−35=−15 minutes under the simple model. Even timely notification may not help if the message omits the work type, the skill is unavailable, authority is missing, or another unit has made an incompatible commitment.

[Concept deep dive](../Concepts/synchronization.md) · [Open concept figure](../img/synchronization.svg)

</details>

## 07 · Saturation and Migrating Overload

Backlog starts at 4 tasks; arrivals are 15/hour and effective processing 12/hour for 2 hours. Then arrivals fall to 10/hour with processing at 12/hour. What is backlog at the end of the peak and time to clear? State assumptions.

<details>
<summary>Show model answer</summary>

Backlog grows by 6 to 10; clearing at net 2/hour takes 5 hours. Homogeneous divisible tasks and constant rates, no new coordination work, losses or different priorities. Not a general measure of adaptive capacity.

[Concept deep dive](../Concepts/saturation.md) · [Open concept figure](../img/saturation.svg)

</details>

## 08 · Reciprocity, Initiative and Mutual Assistance

Unit A redirects work to unit B, which has nominal spare time but needs the same specialist as A. Explain how both units' maneuver could shrink and design an inquiry.

<details>
<summary>Show model answer</summary>

The specialist becomes a joint bottleneck; handoffs and context-switching add work and may make both lose response options. Trace actual qualification, availability, work pathways, coordination cost, resource commitments and subsequent recovery. Compare alternative arrangements that change load or mobilize another skill.

[Concept deep dive](../Concepts/reciprocity.md) · [Open concept figure](../img/reciprocity.svg)

</details>

## 09 · Three Patterns of Adaptive Failure

An obsolete runbook routes three teams to the same fallback service. Each follows its own duty, but the service degrades as coordination requests increase. Identify the three patterns and candidate responses.

<details>
<summary>Show model answer</summary>

Outdated behavior: old model/runbook fails to account for shared reliance. Cross-purposes: independent local actions compete at same fallback. Decompensation: service and response capacity exhaust through load and secondary work. Probe updated dependencies, synchronized prioritization, and early options to reconfigure.

[Concept deep dive](../Concepts/adaptive-failures.md) · [Open concept figure](../img/adaptive-failures.svg)

</details>

## 10 · The Law of Fluency

A service reports unchanged reliability for three months. Propose an observation plan that could detect whether the law of fluency is relevant without assuming overload.

<details>
<summary>Show model answer</summary>

Compare exception handling, coordination work, manual adjustments, workload mix and deferred tasks across comparable periods; interview multiple roles and review ordinary successes and near misses. Look for pattern of hidden compensation; distinguish routine efficiency from growing effort or planned investment.

[Concept deep dive](../Concepts/fluency.md) · [Open concept figure](../img/fluency.svg)

</details>

## 11 · Acute and Future-Oriented Time Horizons

A team chooses to remove unused cross-training hours to improve this quarter's throughput. Analyze it with the 2×2 framework and specify evidence that could change your conclusion.

<details>
<summary>Show model answer</summary>

Near opportunity: more present throughput. Near challenge: fewer people unavailable for current work but potentially fewer backups. Future opportunity: slower development of new roles. Future challenge: diminished mobilizable coverage. Assess relevance of training, costs, alternative education, time to mobilize and anticipated demand; avoid assuming all slack is valuable.

[Concept deep dive](../Concepts/two-horizons.md) · [Open concept figure](../img/two-horizons.svg)

</details>

## 12 · Net Adaptive Value (NAV)

Two designs achieve equal familiar throughput; one uses fewer people but loses its only backup expert, the other preserves backup coverage. How should you assess NAV?

<details>
<summary>Show model answer</summary>

Measure resource/outcome relationship for base performance, then separately assess the accessibility, timeliness, suitability and costs of extension in boundary scenarios. Examine network effects and funds for renewing both capabilities. Do not average a throughput proxy and a backup count into an unvalidated NAV score.

[Concept deep dive](../Concepts/net-adaptive-value.md) · [Open concept figure](../img/net-adaptive-value.svg)

</details>

## 13 · Model Surprise, Staleness and Miscalibration

A system has a statistically rare delay, which repeats in apparent clusters. The model assumes independence. What would distinguish a tail event, a bad probability estimate and structural surprise?

<details>
<summary>Show model answer</summary>

Check measurement and timing, compare observed distribution with modeled variation, investigate shared causes and other coupling, seek evidence from related actors. A bad parameter estimate can exist within an otherwise useful model; a shared dependency missing from the structure may require reframing. Clustering alone is not conclusive.

[Concept deep dive](../Concepts/model-surprise.md) · [Open concept figure](../img/model-surprise.svg)

</details>

## 14 · Beyond-Surge Capacity

In a generic service, resource pressure ratios are staff 0.9, specialist slots 1.4 and workspace 0.6. What does the toy maximum-ratio model suggest, and why is it inadequate for a real emergency plan?

<details>
<summary>Show model answer</summary>

The specialist ratio is the apparent binding constraint; more workspace alone need not help. Real overload depends on service timing, work mixes, complementarities, deadlines, fatigue, substitution and coordination. Look at changing bottlenecks and support pathways over time. This is not clinical guidance.

[Concept deep dive](../Concepts/beyond-surge.md) · [Open concept figure](../img/beyond-surge.svg)

</details>

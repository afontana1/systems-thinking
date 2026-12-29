# Axis 9. Complexity, emergence, and adaptation

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](08-dynamics-and-behavior.md) · [Next →](10-control-and-governance.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-9) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-9) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *What makes whole-system behavior difficult to infer from parts, and how do new collective behaviors arise?*

**On this page**

- [Conceptual introduction](#conceptual-introduction)
- [Scope and distinctions](#scope-and-distinctions)
- [Classification hierarchy](#classification-hierarchy)
- [Mathematical foundations](#mathematical-foundations)
- [Analytical implications and related axes](#analytical-implications-and-related-axes)
- [Worked classifications](#worked-classifications)
- [Common misconceptions](#common-misconceptions)
- [Minimum classification record](#minimum-classification-record)
- [References](#references)

**Classification facets:** [9.1 Structural and interaction complexity](#91-structural-and-interaction-complexity) · [9.2 Behavioral complexity](#92-behavioral-complexity) · [9.3 Adaptive characteristics](#93-adaptive-characteristics) · [9.4 Emergence and collective effects](#94-emergence-and-collective-effects)

## Conceptual introduction

Complexity is multidimensional. It can involve number/diversity of elements, nonlinear coupling, feedback, adaptive agents, uncertainty, and changing structures. A complicated engineered mechanism can be demanding to design yet tractable by decomposition; a smaller adaptive social network may be harder to predict.

Complexity is not simply the number of parts in a system. A machine with many precisely constrained components can be complicated to construct yet its behavior can be explained from a well-specified decomposition. A smaller network of adaptive participants can be difficult to predict because responses alter other responses, interactions accumulate, and system-level outcomes depend on the collective pattern. Complexity concerns why that inference becomes challenging for a stated question.

Emergence describes properties or patterns of the whole that arise through interactions rather than being usefully attributed to each constituent in isolation. A traffic wave can form as successive drivers adjust to nearby vehicles; no one driver needs to reproduce the entire wave. Adaptation concerns change in the parameters, rules or strategies governing responses under experience or selection, rather than any change of state. The four facets separate structural, behavioral, adaptive and collective characteristics and should not be compressed into a single complexity score.

## Scope and distinctions

The classification is contextual to the chosen constituent decomposition, relationship, timescale, state representation and inquiry. Distinguish [Axis 5](05-scale-and-aggregation.md) (resolution and extent), [Axis 6](06-architecture-and-topology.md) (structure), [Axis 8](08-dynamics-and-behavior.md) (formal dynamical behavior), [Axis 11](11-evolution-and-lifecycle.md) (change of configuration over time) and [Axis 13](../layer-c-assessment/13-observability-and-uncertainty.md) (knowledge limitations). An inability to predict can arise from weak evidence without establishing a particular emergent mechanism. As the existing taxonomy emphasizes, there is no universal scalar measure of complexity; any measure below addresses a specific property.

**Cross-axis consistency.** Use a common structural metric record if a count, graph density or hierarchy has already been described under Axes 5–6. A small network may have richly adaptive behavior, whereas a large regular network may be decomposable. Historical origin (1.1.3/1.3.3), emergence during operation (9.4), learning at an agent (10.2.3), and evolutionary configuration change (11.2) can be linked to a particular mechanism but are not interchangeable. See the [facet contracts for Axis 9](../../part-4-ontology/semantics/facet-contracts.md#axis-9) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-9).

## Classification hierarchy

**Level 1: Complexity and emergence**

### 9.1 Structural and interaction complexity

Structural and interaction complexity concerns the number and diversity of relevant constituents, their relationship types, connectivity, loops, distribution and interdependence across scales. These features can complicate decomposition and make indirect effects significant. High component variety and high connectivity are different properties; a sparse network with heterogeneous node types may have substantial component complexity, and a few mutually dependent elements may exhibit significant interaction complexity. State the considered layer, scope and evidence rather than deriving behavior automatically from node or edge counts.

#### 9.1.1 Low-connectivity/low-variety

**Definition.** Relevant connections and/or constituent-type variety are low relative to a named comparison convention; few nodes alone does not establish either.

A simple tank with an inlet and outlet can be represented using a small number of relationships for a water balance; an isolated task group may have only a few significant interfaces. Specify the granularity, type variety and connectivity criterion rather than using a universal size cutoff. Low connectivity need not mean low constituent variety, or vice versa; the compound label requires qualification. A small nonlinear system can be dynamically complex despite a simple structural representation.

#### 9.1.2 High-component complexity

**Definition.** Many component types or interfaces must be understood, yet a tractable decomposition or integration model may remain useful.

A mechanical watch contains many precisely fitted parts and relationships. Designing and assembling it requires knowledge of each component and interface, but its nominal operation can often be derived from specified mechanisms. Identify component count, diversity, interface types and what decomposition can explain. The classification concerns structural burden; it does not prove predictability under failure, tight coupling, or emergent behavior. Complexity can change when omitted physical or organizational layers are included.

#### 9.1.3 Highly interconnected/networked

**Definition.** Numerous interacting dependencies, feedback loops or indirect pathways characterize the relevant network.

A supply network may link suppliers, inventory, customer demand and financial commitments; disruptions can have indirect effects through multiple paths. A densely connected graph or a network with consequential feedback loops can make analysis more demanding. Specify the relationship and direction, actual connectivity and salient dependencies. Many edges alone do not demonstrate high causal coupling, loop effects or risk propagation; analyze capacity, buffers, timing and observed mechanisms. Structural paths can also increase redundancy or alternative opportunities.

#### 9.1.4 Multi-scale/interdependent

**Definition.** Important interactions couple processes and outcomes at different levels of organization, extent or time.

In ecosystems local organism interactions can influence population and landscape patterns; aggregate conditions in turn affect local resources. A regional infrastructure failure can alter local equipment loading, which changes the regional response. Identify the scales, aggregation or disaggregation relationships, causal pathways and relevant timescales. A list of nested units alone does not establish multiscale interdependence. Demonstrate why behavior at one scale cannot be adequately assessed without the other for the inquiry.

### 9.2 Behavioral complexity

Behavioral complexity concerns the difficulty of deriving relevant trajectories, outcomes or collective behavior from a description of elements and interactions. It can depend on nonlinearities, feedback, history, adaptive responses and regime transitions. The labels are relative and not a universal ladder: complicated structures may yield simple output patterns; highly nonlinear mechanisms may be predictable in a stated regime. Record the target behavior, comparison model, time horizon, and evidence supporting claims about decomposition, interactions or transitions.

#### 9.2.1 Simple/regular

**Definition.** Relevant behavior is regular enough to be described or predicted adequately by a comparatively simple representation in the stated regime.

A steady flow through a controlled tank under nearly constant conditions may be explained by a small balance model; a routine repetitive task may follow a schedule adequately for capacity estimates. Specify variables, conditions, prediction accuracy and horizon; regularity in normal operation may fail during disturbances. The label is not an intrinsic claim that the system is trivial, always linear or safe, or that all internal mechanisms have been explained.

#### 9.2.2 Complicated but decomposable

**Definition.** Behavior requires detailed constituent or interface analysis yet remains adequately explicable through useful decomposition and integration.

A sophisticated mechanical instrument can depend on many interacting parts, but known component laws, interfaces and boundary conditions may support reliable predictions over a specified range. Identify the decomposition, constituent models and evidence that their integration achieves the intended accuracy. “Complicated” does not mean unimportant or infallible; deviations, hidden coupling or changed conditions may expose mechanisms not captured by decomposition. Model tractability is relative to the question and available methods.

#### 9.2.3 Complex/emergent

**Definition.** Relevant whole-level behavior is strongly conditioned by interactions, history, context or adaptation beyond isolated component descriptions.

In traffic, interactions among drivers and road conditions can form congestion waves which cannot be predicted from a single driver's motion in isolation. Reciprocal adjustments may change the local conditions governing later decisions. Identify the whole-level property, constituent interactions, alternatives and evidence that the cross-constituent mechanism contributes to it. The description may still be approachable by mechanistic models or aggregate regularities; emergent does not mean inherently inexplicable, random or mathematically chaotic.

#### 9.2.4 Near critical/transitioning

**Definition.** Behavior is sensitive to approaching or crossing specified thresholds, regime transitions or critical conditions.

A queue near capacity may show rapidly increasing delay when small changes push demand close to service limits; an ecological process may transition between regimes under changing conditions. These illustrate threshold sensitivity but not necessarily a formal critical point, bifurcation or phase transition. Specify the control variable, operating regime, transition evidence and relevant response. If a mathematically defined critical state is asserted, supply an appropriate criterion and model. A sharp change alone does not prove universal tipping behavior or instability.

### 9.3 Adaptive characteristics

Adaptation is change in behavior-generating parameters, decision policies, relationships or composition in response to experience, interaction or selection. Ordinary state changes under a fixed rule do not necessarily count as adaptation. A fixed controller may adjust its action to a changing measured input without altering its policy; an adaptive controller adjusts its own parameter estimates or control settings. Specify what changes, what causes the update, the relevant horizon, purpose if any, and evidence of the update mechanism.

#### 9.3.1 Nonadaptive

**Definition.** Relevant behavior-generating rules or settings remain fixed with respect to experience over the declared scope and horizon.

A nonadaptive thermostat may change its heating command as temperature varies while retaining fixed thresholds and logic. A mechanical linkage responds to forces but may not change its response law under ordinary operation. State the rule being considered, the comparison horizon and whether damage, maintenance or replacement is outside scope. Nonadaptive does not mean static, unregulated or insensitive to inputs; uncertainty over whether settings change should remain an unresolved assertion rather than proof of no adaptation.

#### 9.3.2 Parameter-adaptive

**Definition.** Internal tuning parameters or settings change through a specified operating-feedback or adjustment mechanism.

An adaptive regulator may adjust coefficients based on measured response rather than use fixed gains; a replenishment system might revise reorder parameters as demand estimates change. Specify the adjusted parameter, update rule, experience/input history, constraints and evidence of actual setting changes. A fluctuating command from an unchanged control law is not parameter adaptation. The updated setting does not necessarily improve performance, establish learning, or alter the system's structure.

#### 9.3.3 Learning/agent-adaptive

**Definition.** Individual or collective agents modify decision policies or strategies on the basis of experience or interaction.

A dispatch policy may learn how to allocate vehicles from past operating outcomes; participants in a market may revise their strategies in response to changing incentives and competitors. Identify the agent, policy or decision rule, information and feedback, update mechanism, and constraints. Distinguish selecting a different action using a fixed pre-existing policy from changing the policy itself. Learning can be maladaptive or context-specific; do not infer increased competence without performance evidence.

#### 9.3.4 Self-organizing/evolutionary

**Definition.** System-level structure, membership or rules develop through local interactions, adaptation or selection without necessarily a central blueprint.

A community of interacting organisms may change composition through differential survival and reproduction; a decentralized technology ecosystem may develop new participation patterns as local variants are retained or abandoned. Identify the units, mechanism of variation and retention or self-organizing interaction, and timescale. Self-organization and evolutionary selection are related but not equivalent: an emergent physical pattern need not undergo generational selection. Planned reconfiguration can coexist with local emergence and should be separately documented.

### 9.4 Emergence and collective effects

Collective effects concern how properties at the level of the whole relate to contributions of constituents and interactions. Additive aggregation, synergistic outcomes, unforeseen behavior and patterned emergence identify different relationships; none is inherently beneficial or harmful. Define the whole-level property and a baseline for isolated or alternative constituent behavior. Examine interaction and observation mechanisms rather than treating emergence as a catch-all for unexplained outcomes.

#### 9.4.1 Aggregate

**Definition.** A whole-level property is well approximated by adding or otherwise combining specified constituent contributions under a justified aggregation rule.

Total inventory may be obtained by summing stores across warehouses when counts refer to compatible products and times; total load may be computed from component contributions under consistent accounting. Specify units, overlap, dependencies and the aggregation mapping. Additive totals can conceal local distribution and limits; a sum of individual reliability or welfare scores is not necessarily meaningful. This descriptor concerns a property under a scope, not the absence of emergence in all other properties.

#### 9.4.2 Synergistic

**Definition.** Constituent interactions create or enhance a specified capability beyond what the chosen isolated-contribution baseline provides.

A coordinated sensor array can reveal spatial patterns unavailable from an individual sensor; several specialized teams can deliver a service that no team delivers alone. State the capability, reference baseline, interface conditions and evidence of incremental benefit or qualitatively new outcome. Additional components or larger capacity alone need not demonstrate synergy; compare the interaction-dependent contribution against the appropriate alternative. Synergy in one function can coexist with adverse effects elsewhere.

#### 9.4.3 Unexpected/unintended

**Definition.** Interaction, feedback or adaptation produces an outcome not anticipated or intended from a documented perspective.

A policy that improves one local target may induce participants to change behavior in a way that worsens another outcome. The resulting effect may be beneficial, detrimental or neutral. Specify who did not expect or intend it, the reference design or forecast, observed outcome, and plausible interaction mechanism. Unexpectedness is relative to prior expectations; it is neither proof of fundamentally irreducible emergence nor a guarantee that no observer anticipated the effect.

#### 9.4.4 Pattern-forming

**Definition.** Collective spatial, temporal or organizational regularities arise from local constituent interactions or rules.

Flocking can produce coherent group motion from locally responding agents, and traffic waves can arise from linked speed adjustments. The macro-pattern may be stable even though individual states or members change. Identify the pattern, micro-level interaction mechanism, relevant external forcing and evidence that the pattern is generated or sustained by those interactions. A pattern simply imposed by a central schedule or external periodic signal calls for a different explanation; pattern formation can occur without adaptation or chaos.

### Classification guidance

Use facet-specific descriptions and evidence: a transport network may be highly interconnected (9.1.3), exhibit congestion waves in some regimes (9.2.3, 9.4.4), and use fixed driver-policy approximations (9.3.1) for a particular model. Distinguish additive accounting, synergistic capability and unexpected consequences through explicit outcome baselines. Connectivity or entropy values in the formal treatments below measure specific quantities, not a general complexity ladder or proof of emergence.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Directed-graph density](#directed-graph-density) · [Agent-level updates and macro-patterns](#agent-level-updates-and-macro-patterns) · [Policy learning or adaptation](#policy-learning-or-adaptation) · [Lyapunov exponent and sensitive dependence](#lyapunov-exponent-and-sensitive-dependence) · [Shannon entropy of a distribution](#shannon-entropy-of-a-distribution)

### Directed-graph density

**Intuition.** Density asks what fraction of all possible direct connections is present. It helps compare connection patterns when the graph convention is the same.

For a simple directed graph without self-links, density can be written:

<a id="axis-09-formula-01"></a>

$$
\rho=\frac{m}{n(n-1)}
$$

where **m** is the number of directed edges and **n** the number of nodes. This measures one structural property—not system complexity as a whole.

**How to read it.** $n$ is the node count and $m$ the number of directed edges. In a simple loop-free directed graph with $n\ge 2$, each node can point to $n-1$ other nodes, yielding $n(n-1)$ possible directed edges. $\rho$ divides actual by possible and lies between zero and one.

**Illustration.** A 4-node network has $4\times3=12$ possible directed edges. If 6 exist, density is $6/12=0.5$. If arranged differently, the same 6 edges could create a bottleneck or leave a node isolated.

**Use and limits.** Density is a structural descriptor at the chosen node granularity and relation type; undirected graphs, self-loops and multigraphs need different conventions. A high density is not proof of complex dynamics, high coupling strength, or efficient coordination.

### Agent-level updates and macro-patterns

**Intuition.** Collective patterns can arise because individual agents respond to their surroundings. Rather than specifying the collective pattern directly, an agent model specifies local decisions and then observes the resulting whole.

A simple agent-based model expresses local state and interaction rules:

<a id="axis-09-formula-02"></a>

$$
x_i(t+1)=f_i\bigl(x_i(t),\{x_j(t):j\in N_i(t)\},u_i(t),\xi_i(t)\bigr),
$$

with $N_i(t)$ the neighbors of agent $i$ and $\xi_i$ exogenous or stochastic influences. A macro-observable might be an aggregation $M_t=H(x_1(t),\ldots,x_n(t))$. Emergence should be tested by the relationships between the micro-model, macro-observable, and evidence—not asserted because this equation has many agents.

**How to read it.** $x_i(t)$ is agent $i$'s state at time $t$; $N_i(t)$ lists its current neighbors, so the braces collect their states. $u_i(t)$ denotes relevant inputs, $\xi_i(t)$ outside or random influences, and $f_i$ the local update rule. Together they determine the agent's next state. In the inline expression $M_t=H(x_1(t),\ldots,x_n(t))$, $H$ measures a whole-population property.

**Illustration.** Three agents start with values 0, 3 and 6. If each simultaneously updates to the mean of all three values, each next value is 3. Their average stays 3, but their disagreement falls from a range of 6 to zero. More local interaction rules can produce very different patterns. Sequential updates may also differ from simultaneous ones.

**Use and limits.** Specify neighborhood, update schedule, inputs, stochastic assumptions and macro-observable. Use simulation or analysis to test whether the local rules explain observations, not as evidence of emergence just because many agents are represented.

### Policy learning or adaptation

**Intuition.** An agent changing an action in response to a new input is not necessarily learning. Learning changes the rule or policy by which it selects future actions.

If agents learn, their policy may update as:

<a id="axis-09-formula-03"></a>

$$
\pi_{i,t+1}=\mathcal{U}\bigl(\pi_{i,t},\,\mathcal{D}_{i,0:t}\bigr),
$$

where $\mathcal{D}_{i,0:t}$ is information or experience available to the agent. The update rule, exploration behavior, and organizational constraints determine whether the resulting dynamics are learning, adaptation, strategic response, or drift.

**How to read it.** $\pi_{i,t}$ is the policy (a mapping from information to choices) of agent $i$ at time $t$; $\mathcal D_{i,0:t}$ is its experience or data up to then. $\mathcal U$ is an update rule, returning a new policy. The data history may be summarized if the summary preserves what the learner needs.

**Illustration.** Suppose a dispatch agent estimates travel time as 10 minutes and observes 14 minutes. A simple learner assigns weight 0.25 to that observation: the updated estimate becomes $0.75(10)+0.25(14)=11$ minutes. If the estimate is part of route-choice policy, the same inputs can now yield a different action. Merely choosing another route under unchanged rules is not the same claim.

**Use and limits.** This is an abstract learning form. Specify what changes, the feedback and update rule, and whether the change improves a defined outcome. Learning need not produce improvement; selection, exploration, external rule changes and random drift may be different mechanisms.

### Lyapunov exponent and sensitive dependence

**Intuition.** Two initially almost identical trajectories can become different. The question is whether infinitesimal errors grow or shrink at an average exponential rate in the modeled dynamics.

For a deterministic differentiable dynamical system where the limit exists, a largest Lyapunov exponent describes asymptotic growth of infinitesimal perturbations:

<a id="axis-09-formula-04"></a>

$$
\lambda_{\max}=\lim_{t\to\infty}\frac{1}{t}
\log\!\left(\frac{\|\delta x(t)\|}{\|\delta x(0)\|}\right).
$$

A positive exponent is evidence of sensitive dependence in the modeled regime, not a universal criterion for social complexity, and estimation from finite noisy data is difficult.

**How to read it.** $\delta x(0)$ is a nonzero infinitesimal starting perturbation and $\delta x(t)$ its evolution under the tangent dynamics; double bars denote a chosen norm, or size. The ratio is dimensionless. The logarithm (natural log in the usual rate convention) turns multiplicative growth into additive growth; dividing by elapsed time gives a rate. The limit represents long-time behavior. For the largest exponent, use a perturbation direction capturing maximal asymptotic growth, not an arbitrary invariant direction that may probe a smaller exponent.

**Illustration.** If a hypothetical tangent perturbation grows exactly as $\lVert\delta x(t)\rVert=\lVert\delta x(0)\rVert e^{0.2t}$ with time in seconds, the log ratio is $0.2t$, so the exponent is $0.2$ per second. Its small-signal doubling time is about $0.693/0.2=3.47$ seconds.

**Use and limits.** This estimates asymptotic infinitesimal sensitivity under specified differentiable dynamics and conditions where the limit exists. Finite perturbations can saturate, cross regimes, or leave the domain. Positive divergence alone need not establish chaos (for example unbounded unstable growth); do not infer organizational chaos from everyday unpredictability.

### Shannon entropy of a distribution

**Intuition.** If possible outcomes have similar probabilities, knowing the outcome beforehand is harder than when one outcome is nearly certain. Entropy quantifies that uncertainty for a specified alphabet and distribution.

For a discrete distribution of specified states, Shannon entropy is:

<a id="axis-09-formula-05"></a>

$$
H(X)=-\sum_{k}p_k\log p_k.
$$

This measures uncertainty in **that distribution** given the chosen state alphabet. It is not, by itself, a complete complexity measure; maximal randomness can have high entropy without meaningful organized structure.

**How to read it.** $X$ is a discrete random variable with states indexed by $k$ and probabilities $p_k$ that sum to one. Each term $-p_k\log p_k$ weights the state's surprise by its chance of occurrence; their sum is expected surprise. Adopt the convention $0\log 0=0$. Logarithm base 2 measures bits; natural logarithms measure nats.

**Illustration.** A fair binary signal has probabilities $0.5,0.5$. In bits, each log is $-1$, and entropy is $-0.5(-1)-0.5(-1)=1$. If it always produces the same value, entropy is 0. A perfectly random signal may thus have high entropy without meaningful functional organization.

**Use and limits.** Specify state partition, sampling and estimated probability distribution; compare only compatible entropy conventions. Entropy is not a universal measure of structural organization, emergence or forecastability across all timescales; sequential dependence may require a model of entropy rate.

## Analytical implications and related axes

**Caveats.** “Simple → complicated → complex → chaotic” should not be used as an inevitable maturity ladder. **Chaos** has a precise meaning in dynamical systems and should not be equated with organizational disorder. The Cynefin framework, when used, classifies decision situations/context rather than serving as a universal physical taxonomy. **Emergence** is not evidence of magic or irreducibility in every sense; it often reflects differences in level of description.

**Optional diagnostics.** Network density, degree distribution, coupling strength, feedback loop structure, entropy-like measures, sensitivity, and adaptation rates can illuminate particular sources of complexity. There is **no universal scalar complexity score** accepted for every type of system.

**Analytical implications.** Start with causal-loop and interaction maps, network analysis, sensitivity testing, and mechanisms. For adaptive populations, use agent-based simulation or evolutionary/game-theoretic approaches; for critical transitions, use stress scenarios and nonlinear stability analysis. Avoid relying solely on average-case forecasts.

A high part count is not sufficient evidence of complex behavior. An engineered clock may be structurally intricate but comparatively predictable when component dynamics and tolerances are known. A small group of competing agents can be behaviorally complex if actions change one another's incentives, information, and beliefs. Complexity should be characterized along **structural** (heterogeneity, connectivity, modularity), **dynamical** (feedback, nonlinearity, instability, path dependence), **adaptive** (learning and selection), and **epistemic** (limits of data, inference, and forecast) dimensions.

![Local pedestrian interactions producing a group-scale pattern, without requiring each individual to have the group pattern.](../../img/axes/10-emergence.png)

*Figure 10. Schematic micro-to-macro explanation of an emergent pattern. The mechanism and evidence must be specified, and a macro-pattern alone is not proof of adaptation or chaos.*

**Emergence** is especially easy to misuse. It means that a pattern or capability of a whole is meaningfully described at a higher level than the micro-interactions from which it arises; it does not automatically mean that lower-level mechanisms are unknowable. Traffic waves can emerge from locally interacting drivers, and an organization's norms can emerge from repeated decisions without central specification. The important question is whether a macro-level model captures a robust regularity that explains or predicts something not readily visible from the description of one isolated element.

**Adaptation** needs a defined unit of learning: controller parameters, individual agent policies, population frequencies, organizational rules, or structure. A self-adjusting thermostat is parameter-adaptive under a narrow definition, but does not entail evolving institutions. Near a critical transition, small disturbances can cause large changes, but not every nonlinear threshold is a mathematically proven phase transition.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** A large warehouse with fixed routing rules may be complicated but decomposable. Adding adaptive congestion-aware robots and strategic external suppliers creates co-evolving behavior; an agent-based or network model may then reveal bottlenecks or unexpected cycles that an average-throughput model misses.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A system is complex because its node count or graph density is large. | Counts and topology are structural diagnostics; behavioral mechanisms and conditions need separate evidence. |
| A surprising output or irregular path proves emergence or chaos. | Specify the macro-pattern, micro-interactions, anticipating observer and appropriate dynamical criterion. |
| Changing actions in response to new observations proves learning. | A fixed policy may choose different actions. Adaptation requires evidence of change to the policy, parameter, structure or population mechanism. |

## Minimum classification record

**Record at minimum:** which complexity dimension is asserted, spatial and temporal scale, proposed emergence mechanism, evidence of adaptation, observed macro-pattern, sensitivity to initial conditions or policies, and limits of prediction.

## References

References: \[[R7](../../part-5-references/23-bibliography.md#r7), [R11](../../part-5-references/23-bibliography.md#r11), [R12](../../part-5-references/23-bibliography.md#r12)\].

---

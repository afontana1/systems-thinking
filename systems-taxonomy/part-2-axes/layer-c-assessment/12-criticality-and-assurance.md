# Axis 12. Criticality, value, assurance, and consequences

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](../layer-b-characteristics/11-evolution-and-lifecycle.md) · [Next →](13-observability-and-uncertainty.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-12) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-12) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *What matters about performance or failure, who is affected, and what evidence is necessary?*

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

**Classification facets:** [12.1 Consequence domain](#121-consequence-domain) · [12.2 Quality and assurance objective](#122-quality-and-assurance-objective) · [12.3 Evidence and assurance needs](#123-evidence-and-assurance-needs) · [12.4 Value and stakeholder plurality](#124-value-and-stakeholder-plurality)

## Conceptual introduction

These classifications are **conditional on mission, use, regulation, stakeholders, and failure consequences**. A particular component can be noncritical in a laboratory but safety-critical once embedded in an aircraft or medical device. “Criticality” is not identical to “reliability,” and neither is a universal intrinsic type.

Criticality asks what can be lost, harmed or compromised if a system or capability fails or performs inadequately in a specified scenario. A water-quality sensor on a training bench may have limited consequences, while the same device deployed in a safety-related process can become consequential for people depending on that service. The hardware alone does not establish criticality; function, use, hazard, dependencies, stakeholders and acceptance criteria matter.

Quality and assurance objectives describe properties people require or use to judge a system, such as availability, safety, resilience and fairness. Assurance is justified confidence in a specified claim through an appropriate argument and evidence, not merely a high score, a successful test or a formal document. A component can be reliable but unsafe when it reliably performs a hazardous behavior; a rapidly repaired service can be frequently interrupted yet have high availability. The labels distinguish consequence, desired quality, strength of supporting evidence, and which values or trade-offs are involved.

## Scope and distinctions

Value and criticality are conditional on stakeholder, decision, configuration, mission, use conditions and applicable requirements. Assess failure or misuse scenarios, severity, uncertainty and evidence, rather than treating the descriptors as universal severity ranks or inherent classifications of devices. Distinguish [Axis 3](../layer-a-identity/03-function-purpose-capability.md) (function and capability), [Axis 7](../layer-b-characteristics/07-boundary-and-coupling.md) (dependencies and excluded effects), [Axis 10](../layer-b-characteristics/10-control-and-governance.md) (authority and accountability), and [Axis 13](13-observability-and-uncertainty.md) (knowledge and model validity). Compliance, safety, security and acceptable residual risk require scope-specific substantiation; this taxonomy is not itself a certification or prescriptive regulatory standard.

**Cross-axis consistency.** A consequence domain (12.1) identifies what is at stake, not a universal severity level. 12.2 quality objectives are not observed quality; 12.3 evidence obligations, achieved verification, argument and continuing review must distinguish required from demonstrated. A validated forecast model (13.5) can support an assurance argument but cannot by itself establish system validation or safe deployment. Record claim, intended use, criterion, evidence and affected stakeholders separately. See the [facet contracts for Axis 12](../../part-4-ontology/semantics/facet-contracts.md#axis-12) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-12).

## Classification hierarchy

**Level 1: Criticality, value, and assurance**

### 12.1 Consequence domain

Consequence domain identifies the type of outcome that may be materially affected by failure, degradation, misuse or inadequate performance of a defined capability. More than one domain may be critical for the same scenario. The relevant severity thresholds and definitions of unacceptable outcomes depend on the decision context, stakeholders, governing requirements and time horizon. State the failure condition, exposed parties, consequence, and basis for criticality; failure likelihood and consequence severity are different dimensions.

#### 12.1.1 Safety-critical

**Definition.** Failure or inappropriate behavior in a stated use scenario can create unacceptable injury or harm to people.

A braking function in passenger transport may be safety-critical because a failure could cause loss of controlled motion and harm occupants or bystanders. Identify hazards, exposed people, circumstances, dependencies, and applicable criteria for unacceptable harm. Safety criticality describes the consequence of a scenario, not an observation that the system is currently unsafe, or an estimate of its reliability. Protection may lower residual risk while the function remains safety-critical. Do not infer acceptability from a successful nominal test alone.

#### 12.1.2 Security-critical

**Definition.** Compromise of confidentiality, integrity, availability or other relevant security properties can have consequential effects.

Unauthorized disclosure of sensitive service data, tampering with control commands, or disruption of a critical information service illustrates distinct security concerns. Identify assets, threat scenarios, access/control boundaries and affected outcomes; specify the property and criteria. Security criticality is not synonymous with vulnerability, evidence of an actual attack, or the presence of confidential data alone. Security compromises can also generate safety, mission, economic or privacy consequences under particular conditions.

#### 12.1.3 Mission-/service-critical

**Definition.** Loss or degradation of the named capability can jeopardize essential mission or service outcomes in a defined operating context.

A dispatch function may be mission-critical during a time-sensitive response even where failure causes no immediate physical harm; a critical municipal service may require continued delivery through disturbances. Define the mission, beneficiary, required capability, time window, minimum acceptable service level, alternatives and failure consequences. The same component can be replaceable or noncritical in a different context. Importance or frequent use alone is not evidence that mission failure would result.

#### 12.1.4 Environment-/society-critical

**Definition.** Failure or inadequate performance can cause material environmental, societal or systemic harm for named affected groups or ecosystems.

A wastewater service interruption may adversely affect a receiving ecosystem or public welfare; a failure of interconnected infrastructure can have consequences beyond direct users. Assess pathways, affected populations, spatial and temporal scope, ecological or social objectives and applicable criteria. Environmental harm and societal harm are distinct and may overlap; avoid reducing all impacts to monetary loss or a single aggregate score. A boundary that excludes affected communities does not remove their potential consequences.

#### 12.1.5 Financial-/reputation-critical

**Definition.** Failure or inappropriate performance can cause significant economic, legal or reputational consequences for specified stakeholders.

An incorrect settlement or accounting process may produce losses, disputes, contractual consequences or erosion of trust. State whose losses or reputation matter, the transaction or event, threshold, time horizon, and evidence. Cost, legal exposure and reputation can be related but are not interchangeable; for instance, modest direct costs may coexist with major trust consequences. Criticality is a scoped evaluation, not proof that losses will occur or that financial consequences automatically take precedence over other harms.

### 12.2 Quality and assurance objective

Quality and assurance objectives identify desired, measured or evaluated characteristics of system behavior and impacts. Define what is expected, under which conditions, how it is evaluated and why it matters. The existing compound labels join related properties; they do not establish equivalence. A quality objective is distinct from an achieved attribute; a program can pursue resilience, for example, without demonstrating it. Several objectives may coexist, require different types of evidence, and conflict under constrained resources.

#### 12.2.1 Reliability/availability

**Definition.** Reliability concerns successful function over a stated mission interval; availability concerns readiness or proportion/probability of time available under stated conditions.

Consider two repairable services. One fails frequently but is restored quickly; another fails less frequently but takes much longer to restore. Their mission reliabilities and long-run availabilities can differ in ordering depending on failure and restoration processes. Specify function, failure definition, mission duration or demand, operating/maintenance conditions and whether the measure is reliability, availability or both. High availability does not establish high uninterrupted reliability, correct behavior, safety or resilience. Distinguish requirements, predicted metrics and observed evidence.

#### 12.2.2 Maintainability/supportability

**Definition.** Maintainability concerns ability to restore required function; supportability concerns feasibility of sustaining operation through support resources and arrangements.

A modular pump that can be diagnosed and replaced using available spares may be easier to maintain; a fleet's support system may require trained staff, documentation, tools, supply chains and repair facilities. Record relevant maintenance task, failure condition, time criteria and support resources, and whether the assessment concerns repair ease, actual restoration time, or availability of support. Easy repair alone does not guarantee spare parts or safe access, and supportability does not by itself establish reliable operation.

#### 12.2.3 Resilience/recoverability

**Definition.** Resilience concerns absorbing, adapting to and recovering from disruptions; recoverability emphasizes the restoration of specified capability after disruption.

A data service may maintain partial function during a network fault, reroute workloads, and restore normal service once capacity returns. Define the disturbance scenarios, pre-disturbance and minimum service levels, recovery target, horizon, adaptations and collateral impacts. A system may recover quickly but have little absorption capacity; a system may absorb a disturbance without needing restoration. Do not infer resilience from redundancy, spare capacity, reliability or availability alone; assess actual performance under specified disruptions and dependencies.

#### 12.2.4 Safety/security/privacy

**Definition.** Targets protection from specified safety hazards, security threats or privacy-related misuse or inappropriate processing.

A service may need to prevent harmful physical outcomes, protect access and data integrity, and respect privacy constraints on collection or use of personal information. These quality objectives overlap but differ: a properly authorized disclosure can still raise a privacy issue, and safety can be affected by failures without malicious action. Specify protected parties/assets, threat or hazard scenarios, required outcomes and acceptance criteria. Evidence for one property does not establish others; actual tests and risk assessments depend on scope and applicable requirements.

#### 12.2.5 Sustainability/equity/human welfare

**Definition.** Targets lifecycle sustainability, distributional equity and/or human welfare using explicitly defined measures and stakeholder perspectives.

A mobility service may seek lower lifecycle impacts, equitable access and safe, usable journeys. The objectives and affected populations can differ, and resource use or emissions estimates need explicit units and boundaries. Define the aspect, relevant recipients and distribution over time and groups, acceptance criteria and evidence. Sustainability, equity and welfare are not synonyms or a universal scalar score; a positive aggregate outcome may conceal unequal burdens or trade-offs. State whose values and applicable constraints govern the evaluation.

### 12.3 Evidence and assurance needs

Evidence and assurance needs concern the level and type of justified support required for a named system claim and use, relative to consequences of error, evidence availability and applicable acceptance processes. More documentation does not automatically yield stronger evidence. Verification evaluates conformity to requirements; validation evaluates adequacy for intended use; an assurance argument connects explicit claims to evidence and assumptions. Continual monitoring can support updating that argument but does not establish adequacy automatically. Identify evidence standards without implying that the taxonomy itself supplies legal or sector-specific requirements.

#### 12.3.1 Low-formality evidence

**Definition.** Limited-consequence exploratory use may justify proportionate, informal or provisional evidence explicitly scoped to its purpose.

A conceptual workshop might rely on preliminary observations and documented assumptions to compare nonconsequential alternatives before committing to design. State the claim, exploratory intent, limitations, consequences of error and what evidence would be required before higher-consequence reliance. Low formality does not mean absent evidence, permission to invent facts, or suitability for every later use. Record material unknowns; raise the evidence standard if use or consequences change.

#### 12.3.2 Verified requirements/test evidence

**Definition.** Claims of requirement conformity are supported through traceable evaluation against specified acceptance criteria.

An equipment requirement may state that a function works under defined conditions and tolerances; a relevant test, inspection, analysis or demonstration provides evidence for that claim within tested/modelled scope. Identify the requirement and tested configuration, method, data, criterion, result, assumptions and limitations. Verification may use non-test evidence as appropriate. A passed test against a poorly specified requirement does not demonstrate fitness for intended use or coverage of every failure scenario.

#### 12.3.3 High-assurance argument

**Definition.** A consequential claim requires a structured high-assurance justification, supported by relevant evidence, assumptions and appropriate review.

For a safety- or security-related function, an assurance argument may connect scoped claims about hazards or threats, requirements and mitigation to test results, analysis, operational evidence and independent review where required. State what is claimed, subject/configuration, intended use, acceptance criteria, key assumptions, residual uncertainty and responsibilities. An impressive argument structure or formal certification label does not guarantee its premises are supported or its use remains in scope. Applicable evidence demands must be established separately.

#### 12.3.4 Continual assurance

**Definition.** Confidence is maintained or reassessed through ongoing operational monitoring, evidence collection and update of claims as conditions or configurations change.

A service that changes software or faces evolving environments may track failure indicators, incidents, requirements coverage and assumptions, and trigger reassessment after significant changes. Document monitoring scope, evidence provenance, thresholds or review triggers, responsibility and revalidation decisions. Ongoing assurance may supplement verified requirements or high-assurance arguments; it is not proof that prior deficiencies are resolved or every operational risk is monitored. Distinguish a planned monitoring process from evidence of its operation and effectiveness.

### 12.4 Value and stakeholder plurality

Value and stakeholder plurality concerns which outcomes are sought, whose values are recognized, how multiple objectives are compared and how benefits or harms are distributed. Purposes (Axis 3) are related to but not identical with criteria for evaluating alternatives. Some objectives are metrics to improve, some requirements or legal obligations constrain permissible choices, and some stakeholder expectations may be contested. State the decision, parties, criteria and governance process without assuming every value can be reduced to a common unit.

#### 12.4.1 Single dominant objective

**Definition.** One identified outcome or criterion is the dominant documented priority for the stated decision, without necessarily exhausting all constraints.

An exploratory maintenance choice might prioritize minimizing interruption duration while still requiring cost and safety constraints to be met. Identify the decision, authority, metric definition, admissible alternatives and binding requirements. A dominant objective can be analytically convenient, but does not establish a single goal for the entire system or uniform stakeholder preferences. State what has been omitted, and revisit the decision scope when material external consequences or conflicts emerge.

#### 12.4.2 Multiobjective trade-offs

**Definition.** Alternatives are evaluated with respect to multiple potentially complementary or competing objectives and explicit constraints.

A transit design may compare cost, journey time, reliability, accessibility and environmental impact. Pareto reasoning can identify alternatives that cannot improve one specified objective without worsening another, within a defined feasible set. It does not choose which trade-off is desirable. Specify objectives, units, value direction, constraints and decision authority; any weighting or aggregation represents assumptions and value judgments. Multiple objectives need not conflict in every feasible choice.

#### 12.4.3 Conflicting stakeholder values

**Definition.** Stakeholders hold competing accounts of acceptable outcomes, priorities, rights or trade-offs for the named decision.

Residents, operators and regulators may evaluate a proposed service expansion differently because they experience different benefits, burdens or obligations. Identify perspectives, evidence for expressed preferences, affected interests, jurisdiction and unresolved disagreements. A mathematically optimal result under one weighting does not settle disagreement or establish legitimate authority. Distinguish factual disagreement over outcomes from normative disagreement over how those outcomes should be valued.

#### 12.4.4 Distributional/long-horizon effects

**Definition.** Consequences vary by affected population, place or time, including distributional impacts and long-term effects.

A transport project might improve average travel time while reducing accessibility for particular neighborhoods, or shift environmental burdens into future years. Document beneficiaries and affected groups, spatial/temporal boundary, relevant measures and heterogeneity, weighting or thresholds and uncertainty. Aggregate metrics can hide concentrated harms and unequal benefits. Long-horizon and distributional impacts can coexist but are distinct; assess temporal and group variation explicitly rather than assuming a uniform outcome.

### Classification guidance

For a medication delivery service, safety, mission and security-critical scenarios (12.1.1, 12.1.3, 12.1.2) can coexist. Reliability and availability targets (12.2.1) are different from safety requirements (12.2.4); evidence may combine traceable verification, structured assurance and ongoing monitoring (12.3). Stakeholders may have competing or distributional objectives (12.4). Record scenario, exposed parties, outcome thresholds, claim and evidence scope; do not derive acceptance from a calculated expected loss or Pareto position alone.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Probability-weighted expected loss](#probability-weighted-expected-loss) · [Pareto trade-offs under constraints](#pareto-trade-offs-under-constraints) · [Scenario definition and avoiding double counting](#scenario-definition-and-avoiding-double-counting) · [Series reliability for required components](#series-reliability-for-required-components) · [Parallel reliability for independent redundancy](#parallel-reliability-for-independent-redundancy) · [Long-run availability of a repairable system](#long-run-availability-of-a-repairable-system) · [Conditional value at risk and tail loss](#conditional-value-at-risk-and-tail-loss)

### Probability-weighted expected loss

**Intuition.** A rare severe outcome and a frequent minor outcome both matter. Expected loss combines how likely each scenario is with how large the loss would be under it.

**Risk formalism.** When probabilities and losses are defensible, a simplified expected-loss expression is:

<a id="axis-12-formula-01"></a>

$$
\mathbb{E}[L]=\sum_{k=1}^{K}P(H_k)\,\mathbb{E}[L\mid H_k]
$$

where **Hₖ** are mutually exclusive and collectively exhaustive scenarios/events under the chosen model. Real risk analysis may need dependencies, tail effects, uncertainty in probabilities, ambiguous outcomes, and ethical/legal constraints. **Expected loss is not an adequate stand-alone safety criterion**, especially for catastrophic outcomes.

**How to read it.** $L$ is the defined nonnegative loss quantity; $H_k$ is scenario $k$ of $K$ scenarios. $P(H_k)$ gives its probability, while $\mathbb E[L\mid H_k]$ gives average loss if that scenario occurs. Multiplying and adding across a partition gives the overall expected loss in the same units as $L$. Expectations describe a distribution, not an observed loss for every event.

**Illustration.** Suppose a notional component mission has 98% chance of no loss and 2% chance of loss of 1,000 units. Its expected loss is $0.98(0)+0.02(1000)=20$ units. Neither scenario actually incurs 20 units.

**Use and limits.** This is the law of total expectation under a well-defined, exhaustive, mutually exclusive partition (and finite expected loss). A low mean can conceal catastrophic tails. It is useful for specified trade analysis but not sufficient as an acceptance criterion; separately specify constraints, severity distributions, stakeholders, and probability uncertainty.

### Pareto trade-offs under constraints

**Intuition.** A design can be cheaper but less reliable; one objective cannot automatically stand in for the other. Separate the objectives to trade from the conditions every admissible alternative must satisfy.

For engineering trade-offs, a vector of evaluation objectives may be written:

<a id="axis-12-formula-02"></a>

$$
\min_{d\in\mathcal{D}}\Bigl(f_1(d),\ldots,f_p(d)\Bigr)
\quad\text{subject to}\quad
h_j(d)\leq 0
$$

where **d** is a design or policy alternative. A Pareto-efficient solution cannot improve one objective without worsening at least one other objective, given the feasible set and stated objective directions. Real engineering decisions additionally involve stakeholder legitimacy and nonnegotiable constraints.

**How to read it.** $d$ denotes a design/policy in candidate set $\mathcal D$. Functions $f_1,\ldots,f_p$ are the objectives, here all to minimize; $h_j(d)\leq0$ expresses each constraint. Pareto efficiency means no other feasible alternative is as good in all objectives and better in at least one, as introduced in [Axis 3](../layer-a-identity/03-function-purpose-capability.md).

**Illustration.** Compare feasible designs A=(cost 100, modeled lost-service hours 5) and B=(cost 150, lost-service hours 2); neither dominates the other. C=(cost 170, hours 5) is dominated. If a binding accessibility requirement rules out A, its lower cost does not make it feasible. No weighted sum is implied.

**Use and limits.** A Pareto set makes trade-offs visible, but it cannot decide acceptable risk, whose costs count, or which constraints may be relaxed. Establish nonnegotiable criteria first; support objective estimates with evidence and involve responsible decision makers.

### Scenario definition and avoiding double counting

**Intuition.** Expected-loss arithmetic only works if each possible outcome is allocated to the appropriate scenario exactly once in the partition. Overlapping hazard labels are useful descriptively but cannot always be added as separate probability branches.

For mutually exclusive and exhaustive scenarios $H_k$ with credible probabilities, expected loss is:

<a id="axis-12-formula-03"></a>

$$
\mathbb{E}[L]=\sum_{k=1}^{K}\Pr(H_k)\,\mathbb{E}[L\mid H_k].
$$

If scenario sets overlap, summing their risks this way double counts loss; scenario definition and joint-event handling matter. When probability models are not defensible, use scenarios, bounds, stress testing, and qualitative evidence instead.

**How to read it.** The notation $\Pr$ here is the same probability operation written $P$ above. $\mathbb E[L\mid H_k]$ is the mean loss conditional on each scenario; summing its probability-weighted contribution gives the unconditional mean. The repeated formula is retained because it also motivates scenario-model discipline.

**Illustration.** Suppose a hypothetical loss of 100 units occurs whenever event A or B happens. Assume A occurs with probability 0.10, B with probability 0.10, and both together with probability 0.05. The disjoint partitions A only, B only, both, neither have probabilities 0.05, 0.05, 0.05, 0.85. Expected loss is $100(0.05+0.05+0.05)=15$, not $100(0.10+0.10)=20$. This assumes one loss of 100 even when both occur.

**Use and limits.** Build joint or conditional scenario branches for dependencies, specify consequent losses including interactions, and check probability consistency. With poorly supported probabilities, use scenarios or bounds rather than treating a numerical output as precise evidence.

### Series reliability for required components

**Intuition.** If a mission needs every component to remain functional, one failed component can end the mission. The reliability of the entire chain depends on the joint chance that all required components survive.

For a **nonrepairable** independent series system whose entire mission requires all $n$ components to survive time $t$:

<a id="axis-12-formula-04"></a>

$$
R_{\mathrm{series}}(t)=\prod_{i=1}^{n}R_i(t).
$$

**How to read it.** $R_i(t)$ is component $i$'s probability of surviving the mission to time $t$; $n$ counts the required components. The product symbol $\prod$ means multiply the reliability factors. With independent survival events and the stated nonrepairable series success logic, the result $R_{\mathrm{series}}(t)$ is the chance that all survive.

**Illustration.** Two required components with mission reliabilities 0.90 and 0.80 give $0.90\times0.80=0.72$ under independence. Thus system reliability is lower than either individual value, despite both components having fairly high individual reliabilities.

**Use and limits.** Use for a precisely defined mission and all-required logic; failure dependence, switching, restoration or more complex fault logic requires another model. Independence is an assumption about survival events, not a conclusion derived from components being physically separate.

### Parallel reliability for independent redundancy

**Intuition.** If either of two paths can perform the mission, failure occurs only when every acceptable path fails. Redundancy can improve reliability when the alternatives do not fail together.

For independent redundant parallel paths with success if any path functions:

<a id="axis-12-formula-05"></a>

$$
R_{\mathrm{parallel}}(t)=1-\prod_{i=1}^{n}\bigl(1-R_i(t)\bigr).
$$

Independence and the fault logic are crucial; common-cause failures can invalidate both simple expressions.

**How to read it.** $1-R_i(t)$ is probability that path $i$ has not survived through $t$. Multiplying those failure probabilities gives the chance that all paths fail if their survival events are independent. Subtracting from one gives the chance at least one survives, which is the nonrepairable parallel success logic.

**Illustration.** Two alternative paths with mission reliabilities 0.90 and 0.80 yield $1-(0.10)(0.20)=0.98$ under independence. If both paths instead rely on a shared failed supply, 0.98 can be an overestimate; verify shared dependencies rather than assuming redundancy.

**Use and limits.** A block diagram must represent complete paths and actual success conditions, not merely redundant-looking components. Load sharing, common-cause failure, imperfect switching and standby operation change the calculation. Availability and restoration are distinct from this mission survival calculation.

### Long-run availability of a repairable system

**Intuition.** An item can fail during operation yet be available most of the time if restoration is rapid. Availability measures readiness or uptime, not the probability of never failing during a mission.

For a two-state repairable process with constant failure and restoration rates, steady-state availability is:

<a id="axis-12-formula-06"></a>

$$
A_{\infty}=\frac{\mu}{\lambda+\mu}
=\frac{\mathrm{MTBF}}{\mathrm{MTBF}+\mathrm{MTTR}},
$$

under consistent renewal/repair assumptions. Real operations may require scheduled downtime, dependencies, spare-parts delays, and nonconstant hazards.

**How to read it.** $A_\infty$ is steady-state availability. In the two-state continuous-time model, $\lambda$ is the failure transition rate while operating and $\mu$ the repair/restoration rate while down, both in inverse-time units. With exponential up/down durations their reciprocals are mean uptime and mean downtime. The formula uses MTBF to mean mean *operating* time to failure between restorations and MTTR mean time to restore. If a convention defines MTBF to include repair time, the printed MTBF ratio must instead be interpreted using mean uptime. A long-run alternating-renewal uptime fraction also takes the latter ratio under appropriate finite-mean regenerative assumptions.

**Illustration.** An illustrative repairable process has mean operating time 100 hours and mean restoration time 5 hours. The steady availability is $100/(100+5)\approx0.9524$, or 95.24%. A mission requiring uninterrupted operation for a particular interval needs a separate reliability estimate.

**Use and limits.** The rates form assumes the specified two-state constant-rate model and steady state; actual operational availability can include scheduled downtime, logistics, partial capacity and nonstationary behavior. Define up/down states, clock convention and what readiness means for the mission. As a check, a full failure-to-failure cycle of 105 hours that includes 5 hours of repair has 100 operating hours; its uptime fraction is 100/105, not 105/110. Specify the time convention in the evidence record.

### Conditional value at risk and tail loss

**Intuition.** Expected loss averages common and rare outcomes; decision makers may also need to know how severe losses become in the worst portion of a specified distribution. CVaR emphasizes that upper tail.

A tail-risk objective for loss $L$ is conditional value at risk:

<a id="axis-12-formula-07"></a>

$$
\mathrm{CVaR}_{\alpha}(L)
=\inf_{\eta\in\mathbb{R}}
\left[\eta+\frac{1}{1-\alpha}\mathbb{E}(L-\eta)_+\right],\qquad 0<\alpha<1.
$$

Here $(z)_+=\max(z,0)$. CVaR describes a chosen loss distribution's tail; it does not solve unknown scenario probabilities or ethical disagreements about whose losses count.

**How to read it.** $L$ denotes a loss (larger is worse); $\alpha$ is a level between 0 and 1, so the upper-tail fraction is $1-\alpha$. $\eta$ is a trial loss threshold in the same units as $L$. The positive part $(L-\eta)_+$ counts only the loss above it. The expectation averages those excesses over the distribution; dividing by the tail fraction and adding $\eta$ gives a candidate value. The infimum selects the lowest value of that expression. For an integrable distribution this corresponds to the mean of the worst $1-\alpha$ probability mass, allocating fractional mass at a tied quantile where needed.

**Illustration.** Take loss 0 with probability 0.90, loss 100 with probability 0.08, and loss 1,000 with probability 0.02. At $\alpha=0.90$, the worst 10% comprises the 100 and 1,000 losses: $(0.08(100)+0.02(1000))/0.10=280$ units. The ordinary mean is 28. Substituting $\eta=0$ or $100$ into the threshold expression yields 280, illustrating that minimizers need not be unique.

**Use and limits.** This is a risk functional of a specified integrable loss distribution, not a guarantee or an ethical aggregation rule. Choose the confidence level and distribution transparently, test sensitivity to poorly known tail probabilities, and keep nonnegotiable safety and stakeholder consequences separate.

## Analytical implications and related axes

**Caveats.** A “risk score” is not universally transferable between projects. Security threats are purposeful and adaptive in ways that random failure models may not capture. The same system may simultaneously be safety-, mission-, environment-, and security-critical.

**Analytical implications.** Hazard analysis, FMEA/FMECA, fault trees, STPA, probabilistic risk assessment, assurance cases, reliability block diagrams, resilience stress tests, lifecycle assessment, multi-criteria decision analysis, and economic analysis.

Criticality concerns the **consequences of failure in a particular mission and context**. It is not interchangeable with reliability (how consistently a function is performed), availability (time or probability of readiness), safety (freedom from unacceptable harm), security (protection against relevant threats), resilience (absorbing, adapting, and recovering), or assurance (structured justification supported by evidence). High reliability does not automatically imply safety, as a reliably harmful behavior can be unacceptable. A safety argument must specify hazards, assumptions, mitigations, operating domain, and evidence.

A system can be safety-, mission-, security-, and environment-critical simultaneously. Criticality should be tied to a *hazard–scenario–stakeholder–consequence* record instead of a single vague score. For uncertain futures, expected loss may be insufficient: rare catastrophic failures and unequal exposure warrant tail-risk, worst-case, or equity-sensitive analysis. A formal assurance case should separate claims, argument structure, and supporting evidence, with configuration and validity dates.

![Requirements and intended-use claims linked to verification and validation evidence and an assurance assessment.](../../img/axes/13-assurance.png)

*Figure 13. Verification addresses specified requirements; validation addresses fitness for intended use. Assurance assesses the justification for scoped claims from evidence and criteria.*

**Verification** asks whether an implementation meets its specified requirements; **validation** asks whether the selected solution is appropriate for its intended use; **assurance** asks whether justified confidence has been established for specified claims. Passing tests is evidence but does not guarantee safety in every environment. Human, institutional, and environmental harms may also resist reduction to a single numeric utility.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** A smart medication pump may have strong uptime statistics but still be safety-critical due to dose-selection errors, cybersecurity exposures, and alarm/handoff hazards. Assurance should connect those scenarios to requirements, mitigations, verification tests, field observations, and residual-risk decisions.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| High reliability is proof of safety. | Reliable performance of a harmful function is unacceptable; assess scenario, harm, requirements and evidence. |
| A lower expected loss always makes an alternative acceptable. | Mean loss can hide severe tails, unequal exposure, nonnegotiable constraints and uncertainty. |
| Successful model validation establishes system assurance. | Model adequacy is conditional on its use/domain/version; system claims need relevant requirements, argument and supporting evidence. |

## Minimum classification record

**Record at minimum:** operational context, stakeholder and consequence types, failure/hazard scenarios, uncertainty representation, explicit acceptance criteria, assurance claims, evidence and reviewers, and residual risks.

## References

References: \[[R9](../../part-5-references/23-bibliography.md#r9), [R10](../../part-5-references/23-bibliography.md#r10), [R16](../../part-5-references/23-bibliography.md#r16), [R24](../../part-5-references/23-bibliography.md#r24)\].

For general-distribution CVaR, including the probability-atom qualification, see [S4](../../part-5-references/23-bibliography.md#s4). For hazard rates and reliability models, see [M2](../../part-5-references/23-bibliography.md#m2).

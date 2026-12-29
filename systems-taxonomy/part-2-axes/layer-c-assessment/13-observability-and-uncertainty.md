# Axis 13. Observability, modelability, identifiability, and uncertainty

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](12-criticality-and-assurance.md) · [Next →](../../part-3-application/14-classification-procedure.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-13) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-13) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *What can we know about the system, how reliably, and with which analytical tools?*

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

**Classification facets:** [13.1 Access to states and mechanisms](#131-access-to-states-and-mechanisms) · [13.2 Parameter and causal identification](#132-parameter-and-causal-identification) · [13.3 Modeling suitability](#133-modeling-suitability) · [13.4 Uncertainty source](#134-uncertainty-source) · [13.5 Validation and evidence maturity](#135-validation-and-evidence-maturity)

## Conceptual introduction

Information about a system is not the same as the system itself. An operator may see the pressure in a water pipe without seeing every leak, a researcher may observe customer purchases without knowing why they occurred, and a model may predict overall service demand without faithfully representing all the mechanisms that produced it. The analyst must distinguish what is observed, what is inferred, what remains uncertain, and what decisions the available evidence can support.

Consider a vehicle traveling on a straight track. A position sensor records where the vehicle is at successive times. Even if velocity is not directly measured, the positions and their evolution can help establish velocity under a motion model. In contrast, if the vehicle's mass and engine force are both unknown, observing its motion might establish acceleration without distinguishing all possible combinations of mass and force. A fitted model can reproduce previous observations and still give poor forecasts if the operating conditions change.

These examples introduce four central ideas and a fifth evidence question:

| Concept | Everyday question | Technical or analytical distinction |
|---|---|---|
| Observability | Can we work out what condition the system is in? | Reconstructing specified internal states from inputs and outputs under a chosen dynamical/measurement model |
| Identifiability | Can we distinguish which explanation or parameter value produced the evidence? | Distinguishing parameter values, model structures, or causal effects under stated experiments and assumptions |
| Modelability | Can we build a useful representation for this particular purpose? | Adequacy of the chosen abstraction to the inquiry, which need not require full mechanistic prediction |
| Uncertainty | What remains variable, unknown, or disputed? | Origin and representation of incomplete knowledge, variability, future scenarios, or strategic responses |
| Evidence maturity | Why should a proposed use of a model be trusted? | Strength, relevance, independence and scope of the observations, calibration, validation and monitoring |

A **state** represents the condition of the system within a model (e.g. water level). A **parameter** describes a modeled mechanism or persistent characteristic (e.g. a leakage coefficient). An **observation** is the recorded value produced by a measurement or data-collection process (e.g. a pressure sensor reading). Separating these three makes it clear that a sensor reading, an inferred state, and an estimated mechanism are not interchangeable.

## Scope and distinctions

Axis 13 is relational and inquiry-specific: the knowledge position depends on the referent, selected state/parameter definitions, instruments, data access, experiments, and available model families. An unobservable state in one instrumentation configuration can become observable after a sensor is added. A model calibrated on one period may have inadequate validity in another. No classification should attribute lack of knowledge intrinsically to every observer of the referent.

Axis 8 describes the dynamics and uncertainty representation of a particular mathematical model; Axis 13 asks what can be inferred about it and the referent, which information supports it, and its limits of validity. Axis 9 concerns sources of behavioral complexity, not the amount of uncertainty in a particular observer's knowledge. Axis 12 deals with consequences, criteria and assurance: a valid prediction of one variable is not proof that a system is safe or acceptable. Modelability and uncertainty can support but cannot replace assurance.

In control theory, observability has formal definitions under stated models; qualitative social or institutional inquiry may instead use notions of accessibility, evidence credibility, stakeholder perspective and explanatory adequacy. The taxonomy accommodates those differences without claiming that a linear algebra criterion applies directly to every enterprise, community or natural phenomenon.

**Cross-axis consistency.** Direct measurement, formal state observability and parameter/causal identification have distinct targets and criteria. A deterministic model (8.3.1) may have epistemic uncertainty because its parameters or structure are unknown. 13.2.2 requires explicit practical precision/results; it is not proof of successful practical identification. Model calibration, validation and monitoring concern a specific model version/use; they are not equivalent to the system assurance claim (12.3). Model-form uncertainty should be separated from parameter uncertainty even when both are recorded under 13.4.2. See the [facet contracts for Axis 13](../../part-4-ontology/semantics/facet-contracts.md#axis-13) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-13).

## Classification hierarchy

**Level 1: Observability, modelability, and uncertainty**

### 13.1 Access to states and mechanisms

This facet asks how quantities or conditions of interest become known. A direct measurement targets the quantity through an instrument or observation procedure; an indirect inference combines proxies with a model or reasoning. A hidden or latent state is not necessarily unobservable: it may leave distinguishable traces in the observations. Structural unobservability refers more strongly to an inability of the selected idealized model and observation scheme to distinguish certain states, even without ordinary measurement noise. Specify the target state, available signals, model, inputs, admissible states, timescale, and accuracy needed.

#### 13.1.1 Directly measurable

**Definition.** A named target quantity can be measured directly by a defined sensing or collection procedure with stated units or coding convention, resolution and uncertainty; actual observations are a separate record.

A directly measurable quantity can be observed through a sensing or data-collection procedure intended to measure that target quantity, with specified resolution and accuracy. A tank's level may be measured by a level gauge; a service's handled transactions may be counted from recorded events. Such observations still depend on instrument calibration, sampling rules, coverage, and definitions.

Record the quantity, units, device or method, calibration, timing, and uncertainty. Direct does not mean exact or theory-free: a thermometer relies on a measurement model and a transaction register may omit events. Directly measuring selected states does not establish that every relevant state or mechanism of the system is known.

#### 13.1.2 Indirectly observable/inferable

**Definition.** A state can be inferred from observations and a suitable model under specified input, horizon and accuracy conditions.

An indirectly observable quantity is not measured directly but leaves information in available observations such that it can be inferred under appropriate assumptions. A moving object's velocity may be inferred from successive position measurements if the motion model and sampling times are understood. A hidden tank state may be estimated by combining measured flows with known dynamics.

Specify the inference model, inputs, measurements, horizon, and attainable estimation accuracy. Under a formal observability claim, demonstrate that alternative candidate states can be distinguished under the defined model and information. A numerical estimate or a plausible proxy alone does not establish unique reconstruction; poor conditioning and noisy data may limit practical estimation even if structural observability holds.

#### 13.1.3 Partially observable/latent

**Definition.** Relevant state components are hidden or incompletely known; latent variables may still be indirectly inferable.

A partially observed system has relevant state information that is missing from immediate measurements or cannot be fully reconstructed with the current evidence. A **latent** state is a variable not directly observed, such as internal wear or unreported demand. It may nonetheless be indirectly inferable under suitable assumptions. A queue length counted at one entrance does not necessarily reveal waiting times in other parts of the service.

Identify which state components are measured, hidden, constrained indirectly, or unresolved, and report what evidence supports any inference. Distinguish missing measurements, latent variables, and formal lack of observability: a hidden variable can be completely inferable, while another hidden component may remain indistinguishable under all available outputs.

#### 13.1.4 Structurally unobservable under selected model/sensors

**Definition.** Distinct admissible states produce indistinguishable ideal output histories under the selected model, sensors and admissible input/observation conditions.

Structural unobservability arises when distinct admissible internal states produce indistinguishable ideal output histories under the specified model and available observation/input conditions. Imagine two independent tanks whose only sensor reports their total water content, and whose individual changes cannot be distinguished by the defined inputs or dynamics. Different allocations between tanks can have the same observed total, however accurately it is measured.

State the model, state alternatives, sensors, and allowed input experiments; support the claim with an appropriate observability analysis or explicit indistinguishable alternatives. More precise repetitions of the same uninformative measurement may not solve structural unobservability. New sensor types, differently informative inputs, or a justified change of state definition may help. Do not confuse structural unobservability with poor calibration, short data records, or high noise.

### 13.2 Parameter and causal identification

This facet asks whether competing explanations can be distinguished from the supplied evidence. Even if the state trajectory can be inferred, parameters describing its mechanism may remain uncertain. **Structural identifiability** asks whether ideal information from the allowed experiments is, in principle, sufficient to distinguish parameters of a specified model. **Practical identifiability** asks whether the actual finite, noisy or limited observations constrain the quantities to useful precision. **Causal identification** asks whether an effect of changing one condition can be distinguished from rival influences under defensible design and assumptions. These are related but different inference problems, and no single test establishes all of them.

#### 13.2.1 Identifiable

**Definition.** Admissible model parameter or structure alternatives have distinguishable ideal observation laws under a stated experiment class.

A parameter or model distinction is identifiable relative to a stated model and experiment class if different admissible values or structures yield distinguishable ideal observational laws. For example, if a proportional relation has a single unknown coefficient and a known nonzero input, an ideal measured response may distinguish that coefficient. In more complicated settings, the whole collection of outputs and experiment conditions may be needed.

Specify the quantity of interest, parameter domain, competing models if any, experiment class, identification criterion, and assumptions. Global structural identifiability concerns uniqueness throughout the stated domain; local results only establish distinctions in a neighborhood. Evidence of identifiability does not prove the specified model is physically correct, causally valid, or accurately estimated from finite data.

#### 13.2.2 Weakly/practically identifiable

**Definition.** In-principle distinction may hold but attainable parameter precision is weak with actual data; qualify structural vs practical.

This existing descriptor refers to an unknown quantity that may be distinguishable in principle but is weakly constrained in practice. Differences between predicted outcomes for rival parameter values may be very small relative to measurement noise, sampling limitations, input conditions, or sample size. A temperature sensor might in principle reveal cooling rates from the decay curve, but measurements clustered over an overly short interval may provide little information about the rate.

Assess attainable precision using suitable methods such as confidence regions, posterior distributions, profile likelihoods, or sensitivity to data and experiment conditions. Report which parameter or combination is weakly informed and what precision matters for the decision. Structural and practical identifiability are distinct: more informative observations can improve practical identifiability, while repeating a structurally uninformative experiment cannot establish unique parameters. The label does not assert successful practical identification; retain the measured uncertainty and evidence.

#### 13.2.3 Non-identifiable/confounded

**Definition.** Non-identifiability concerns observational equivalence under a stated model and experiment; causal confounding concerns rival influences that obscure causal interpretation of associations. Qualify separately.

Non-identifiability means multiple parameter values, structures, or explanations cannot be distinguished by the admissible evidence under stated assumptions. If a measured output is determined only by the sum of two unknown coefficients, observing the sum does not reveal how it is divided between them. **Confounding**, in causal inference, refers to effects of other factors that obscure or bias interpretation of an observed association as a causal effect. For example, a relationship between road maintenance spending and subsequent failures may be affected by prior road condition, because damaged roads receive more maintenance and may also fail more often.

Record the observationally equivalent alternatives, the specified model, and the mechanism or assumptions behind any claimed confounding. Non-identifiability of parameters need not arise from causal confounding, and confounding must be analyzed in a specific causal model rather than inferred from correlation alone. The two concerns share the original compound code here but should be qualified separately.

#### 13.2.4 Intervention-dependent

**Definition.** The current evidence/design cannot distinguish a claimed effect or mechanism without an intervention, additional informative variation or stronger defensible assumptions.

This descriptor applies when distinguishing an effect, parameter or mechanism requires an intervention, independent variation, or another specifically informative design beyond the currently admissible passive observations and assumptions. An active pressure test might change a valve condition to distinguish leak mechanisms that lead to similar ordinary pressure readings. An organizational study might require a suitable policy change or quasi-experimental comparison to evaluate a causal hypothesis.

State what cannot be distinguished, what variation would be informative, whether it is feasible and ethical, and the assumptions connecting that variation to a causal or parametric result. Deliberate randomization is not required in every causal inference problem; observational identification may be possible under defensible design and assumptions. An intervention may also remain uninformative if it is uncontrolled, too small, or redundant with previous evidence.

### 13.3 Modeling suitability

Models represent selected aspects of a system for a purpose. A useful model can be a mechanistic equation, a data-driven predictor, a network representation, or a structured qualitative account of stakeholder experience. Greater detail does not automatically mean greater usefulness: unnecessary variables may be poorly identified or create unwarranted precision. Suitability depends on the question, available evidence, prediction or explanation requirements, regime, and cost of error. Multiple model families can be valid for different purposes within the same inquiry; the descriptor is a claim about adequacy or feasibility for a named use, not a general ranking of intellectual value.

#### 13.3.1 Mechanistic/formal modelable

**Definition.** Mechanistic or formal structure supports the stated analytical use under scoped assumptions and evidence.

A mechanistic model represents hypothesized or established mechanisms linking state, inputs and outcomes, often using structural equations, balances, logic or dynamics. For a bounded water tank, known geometry and conservation accounting may support a differential-equation model; a protocol may be modeled through formal rules. The model's mechanism and parameters must be credible for the intended questions.

State the mechanism, model abstraction, parameters, boundary conditions, evidence base, and use. Formal does not guarantee mechanistic or empirical truth: a mathematically precise rule can encode an inaccurate hypothesis. Mechanistic models can be capable of explanation, prediction, control design or scenario analysis only within their tested or justified validity domains.

#### 13.3.2 Empirical/statistical modelable

**Definition.** Data-derived patterns support a stated predictive/descriptive use without requiring complete mechanism knowledge.

An empirical or statistical model learns or summarizes relationships in observed data without requiring a complete mechanistic explanation. A service operator might forecast daily demand from historical observations, day-of-week effects and known events. The model may predict well within a stable population even when detailed individual decision processes are not understood.

Identify target variables, training data, model family, validation method, operating population, and limits under changed conditions. Correlation or predictive success does not guarantee that interventions based on the predictor will have the forecasted causal effect. Empirical and mechanistic approaches can be combined; model suitability depends on intended use, not a presumption that one approach always supersedes the other.

#### 13.3.3 Qualitative/soft-systems modelable

**Definition.** Structured qualitative or stakeholder-perspective representations support a named explanatory/inquiry purpose.

A qualitative or soft-systems representation helps investigate meanings, stakeholder perspectives, relationships, boundary choices, and causal hypotheses using structured descriptions rather than necessarily numeric predictions. A study of an organizational service might use process maps, rich pictures, interviews, alternative purpose statements, and a jointly reviewed problem framing to reveal conflicting requirements.

Specify whose perspectives are included, the evidence and interpretation process, the question, assumptions, and how conclusions will be checked or challenged. Qualitative models can be rigorous, traceable and useful for decisions even without numerical prediction. They should not be treated as arbitrary opinion, nor used as a substitute for quantitative performance evidence when the decision explicitly requires it.

#### 13.3.4 Model-limited/open-world

**Definition.** Incomplete or changing conditions limit requested model adequacy; local or qualitative models may remain useful.

A modeling inquiry is limited when important mechanisms, boundaries, actors, information, or conditions are not sufficiently stable or knowable to support the requested general predictions. An evolving market or a newly formed coordination network may admit local descriptions but not credible long-range general forecasting under a fixed mechanism. The environment may introduce previously unmodeled constraints or actors.

State the prediction horizon or question for which adequacy fails, sources of model limitations, and possible bounded scenarios or qualitative representations. This is not a claim that the system cannot be modeled at all. Here open-world denotes an inquiry open to changing or incomplete relevant conditions; it should not be confused with the formal open-world assumption in the ontology, which concerns what follows from absence of a fact.

### 13.4 Uncertainty source

Uncertainty can originate in variability represented by a model, limits of knowledge about its state or structure, disagreement over future scenarios and probabilities, or agents' ability to react strategically to a forecast. The same observed variation may support several interpretations depending on model resolution and evidence. Distinguish the source from the chosen representation: a probability distribution, interval, scenario, expert account, or qualitative description may be suitable for different uncertainty sources. Do not invent probabilities simply to make a calculation possible. Record assumptions, units, horizon, information position, and consequences of uncertainty for the decision.

#### 13.4.1 Aleatory/variability

**Definition.** Variation modeled as stochastic or irreducible at the chosen resolution; specify law and assumptions.

Aleatory uncertainty denotes variability treated as stochastic or irreducible at the adopted level of modeling. A service may experience variable arrival times; even if their distribution is accurately estimated, the exact timing of the next arrival remains uncertain under that description. This is distinct from not knowing the arrival-rate parameter.

Specify the variable, sampling frame, probability law or empirical variability, and any known dependencies. The designation is relative to chosen resolution and model: additional information about a process may explain some apparent variability. A probability model is an assumption supported to varying degrees; describing uncertainty as aleatory does not establish independence or stationary probabilities.

#### 13.4.2 Epistemic/knowledge-limited

**Definition.** Limits of knowledge of states, parameters, mechanisms, measurements or model form; distinguish uncertainty within a model from uncertainty about model structure.

Epistemic uncertainty arises from incomplete knowledge about quantities, initial states, mechanisms, parameter values, measurement errors, or model structure. For an uninspected pipe, analysts may lack reliable knowledge of its roughness or damage; new inspection or controlled testing may reduce relevant uncertainty.

Record what is unknown, plausible alternatives or intervals, evidence quality, and feasible information-gathering actions. Some epistemic limits may be practically difficult or impossible to remove given the model or observation design. A probability distribution can express epistemic beliefs under stated assumptions, but a numerical probability is not obligatory. Model-form uncertainty (which equations or mechanisms are suitable) should not silently be combined with uncertainty about parameters within one model.

#### 13.4.3 Scenario/deep uncertainty

**Definition.** Plausible future scenarios, probabilities or model/outcome assumptions cannot be credibly specified or agreed.

Deep or scenario uncertainty arises when plausible futures, relevant models, outcomes, or the probabilities of scenarios cannot be credibly specified or agreed for the inquiry. Long-term infrastructure planning may depend on alternative development, policy and technology trajectories without enough evidence to assign reliable probabilities to all alternatives.

Document scenario narratives and drivers, plausibility constraints, disputed assumptions, decision horizon, and outcomes across scenarios. Evaluate robustness or sensitivity rather than treating invented likelihoods as established frequencies. Scenario analysis can also be used when probabilities are known; using scenarios alone does not demonstrate deep uncertainty. Explicitly state where disagreement or knowledge limits prevent a defensible conventional probability law.

#### 13.4.4 Strategic/reflexive uncertainty

**Definition.** Agent choices and responses to forecasts, policies or other agents influence the outcomes.

Strategic uncertainty arises when outcomes depend on agents' choices and responses to one another. Reflexivity emphasizes that publishing a forecast, changing a rule, or making a measurement can itself alter the behavior being predicted. A traffic forecast recommending an alternative road may divert enough drivers to change actual congestion patterns.

Record relevant actors, their possible information and responses, assumptions about incentives and authority, and feedback to the measurement or model. Historical behavior may be unreliable if the policy or forecast changes incentives. Address these mechanisms using scenario analysis, strategic models, or participatory inquiry where appropriate. Strategic uncertainty can coexist with aleatory variation and epistemic uncertainty; it is not simply random error.

### 13.5 Validation and evidence maturity

Evidence maturity concerns the relationship between a model, its purpose, and the available evidence that the representation is adequate for that purpose. Conceptual plausibility, calibration, validation, and continuing monitoring answer different questions. They are related but not an automatic, irreversible maturity ladder: a monitored model may be poorly validated, and a previously validated model may lose adequacy when its intended-use domain or configuration changes. Document the model version, use, acceptance criteria, data provenance, and evidence independent of data used to choose the model where feasible.

#### 13.5.1 Conceptual hypothesis

**Definition.** Plausible or provisional model with limited use-specific evidence.

A conceptual hypothesis expresses a provisional model of relevant entities, relationships, mechanisms, or stakeholder accounts, with limited empirical testing. A team may propose that inspection delays contribute to equipment downtime before collecting operational records capable of distinguishing the proposed mechanism from rival explanations.

Use this descriptor when a representation is being formulated or explored rather than certified for the intended use. Record rationale, evidence available and missing, alternative hypotheses, necessary tests, and uncertainty. A coherent diagram or detailed mathematical model can remain a hypothesis; formal precision does not by itself establish validity.

#### 13.5.2 Calibrated against observations

**Definition.** Specified model quantities adjusted to fit selected observations; not independent validation.

Calibration adjusts model parameters, initial states, measurement coefficients or other specified choices to improve agreement with selected observations. A cooling model may fit a heat-loss coefficient so the simulated temperature curve agrees with an observed test. A fit can be good even when parameters are poorly identifiable or different model structures reproduce those same observations.

Document the fitted quantities, data selection, fitting objective, estimation method, residuals, uncertainty, configuration and time range. Distinguish calibration of an instrument from calibration of a system model. Do not infer prediction quality on new data, causal identification or suitability for a consequential use merely from agreement with calibration data.

#### 13.5.3 Validated for a defined use

**Definition.** Evidence supports adequacy for a named use, configuration, regime and acceptance criteria.

Validation establishes scoped evidence that a model is adequate for its intended application, according to explicit acceptance criteria and relevant conditions. A model for daily reservoir scheduling may be validated against held-out operating periods and agreed errors in daily storage predictions, while remaining unsuitable for second-by-second pressure transients. Validation is not a declaration of universal correctness.

State the intended decision or claim, configuration and regime, reference observations or other credible evidence, evaluation criteria and limitations. Separate tests used to tune the model from evidence evaluating its adequacy wherever feasible, and account for departures from the target population or conditions. Verification of implementation correctness supports but does not establish empirical validity. The level of confidence needed depends on the consequences of error (Axis 12).

#### 13.5.4 Continuously updated/monitored

**Definition.** Performance, uncertainty or drift are tracked and/or model updates made under explicit review and revalidation rules; monitoring or updating alone is not validation.

An updated or monitored model has an explicit process for tracking its predictions, uncertainty, calibration or validity as new observations arrive or conditions change. A forecast service may compare predicted demand with realized demand, flag drift, and trigger re-evaluation or recalibration. Updates may also alter model structure or parameter values.

Document which metrics are monitored, sampling and review cadence, drift or failure thresholds, update authority, evidence provenance, and criteria for revalidation after change. Monitoring and updating are distinct activities: one may monitor a fixed model without updating it. A model is not newly validated simply because its predictions are monitored or its parameters are frequently retrained.

### Classification guidance

| Distinction | What is actually asserted? | What does not follow? |
|---|---|---|
| Direct vs. indirect access | The measurement/inference route to the stated state | Perfect accuracy, complete knowledge |
| Structural observability vs. identifiability | Uniqueness of states vs. model parameters under defined information | That a model is causally correct or practically well conditioned |
| Structural vs. practical identification | In-principle uniqueness vs. attainable precision | Good fit alone establishes either |
| Modelability vs. validation | Suitability of an abstraction vs. evidential support for its use | More detail or calibration guarantees better decisions |
| Source of uncertainty vs. representation | Why knowledge or outcomes are uncertain vs. how the uncertainty is encoded | A chosen probability law exhausts the uncertainty |
| Monitoring vs. validation | Evidence tracking versus demonstrated scoped adequacy | Monitoring repairs model-form error automatically |

![State observability, parameter identifiability and model predictive validity answer different questions from the same measurements.](../../img/axes/14-knowledge-and-models.png)

*Figure 14. Different knowledge limitations call for different tests and interventions; none alone establishes causal truth.*

## Mathematical foundations

The following six mathematical formalisms describe ways to formalize particular knowledge questions. Formal analysis is useful only where its defined model, measurement assumptions, experiments, and mathematical prerequisites are credible. The examples below use small hypothetical numbers for illustration; they are not estimates for actual systems.

### Linear-system observability

Imagine that a sensor measures vehicle position but not velocity. If constant velocity is assumed over the observation interval, position measured again one second later supplies information about both initial position and velocity. In another system, a sensor may always report the same sum of two states; measurements at multiple times may convey only the same combination, leaving the individual components indistinguishable.

For the linear time-invariant state-space model of [Axis 8](../layer-b-characteristics/08-dynamics-and-behavior.md), the baseline classical observability condition is:

<a id="axis-13-formula-01"></a>

$$
\mathcal{O}=
\begin{bmatrix}
C\\ CA\\ CA^2\\ \vdots\\ CA^{n-1}
\end{bmatrix},
\qquad \mathrm{rank}(\mathcal{O})=n
$$

Here $n$ is the dimension (number of scalar components) of the modeled state. $A$ specifies how the state evolves, and $C$ specifies which combinations of state variables the measurements expose. Stacking $C$, $CA$, $CA^2$, and further products combines the information available through the measurement map and the dynamical evolution. For a continuous-time LTI system, these terms correspond to contributions to successive derivatives of ideal outputs after accounting for known input contributions; for a discrete-time LTI system, they correspond to successive time-step outputs after known inputs are accounted for. The **rank** is the number of linearly independent rows or columns. Rank $n$ means all state dimensions are independently constrained by the measurement/dynamics relationships.

**Read it aloud:** do the measurements and the known evolution together supply enough independent information to distinguish every component of the modeled initial state?

**Worked example.** Consider a discrete one-second constant-velocity model whose state is position $p$ (meters) and velocity $v$ (meters/second). In numerical coordinates with a one-second step, $A$ has rows $(1,1)$ and $(0,1)$, and $C=(1,0)$ selects position. Then $CA=(1,1)$. The two distinct rows of the two-state observability matrix are independent, so its rank is 2. If positions at 0 and 1 second are 10 and 15 meters, infer an initial position of 10 meters and a constant velocity of 5 meters/second, under the idealized model.

Now compare two independent tanks whose contents remain unchanged during a test but whose combined total is measured. Their measurement map is $C=(1,1)$ and the discrete evolution matrix is the identity, so $CA=(1,1)$ again. The two rows are repetitions and the rank is only 1 although there are two states. A total of 100 liters cannot distinguish 30 + 70 liters from 60 + 40 liters. More observations of the unchanged total supply no independent allocation information.

![Two ideal two-state observation histories: measured position at two times reveals constant velocity; repeated total-only measurements cannot distinguish two tank allocations.](../../img/axes/13-observability.png)

*Pilot Figure 13-A. Repeated measurement can provide new independent information when dynamics reveal a hidden variable. Repetition of the same unchanging combination does not resolve structurally indistinguishable states. These examples assume the stated ideal measurement and input conditions.*

**Use and limits.** Full rank establishes structural observability of the specified LTI model with known inputs and ideal output history under its assumptions. The result does not imply accurate inference with finite, noisy, poorly sampled observations or an ill-conditioned observability problem. For continuous-time systems observed only at particular sample instants, examine the corresponding sampled model. The criterion does not generalize as a universal numerical test for societies, ecosystems or organizations. It is distinct from parameter identifiability.

### Bayesian updating of uncertainty

When evidence arrives, beliefs about unknown parameters or alternative explanations can be revised. Bayesian inference expresses this process by combining a probability law representing prior knowledge with a statistical model of how the evidence would be produced under each possible unknown value. Evidence favoring one explanation over another can shift their relative probabilities, without guaranteeing either is true.

<a id="axis-13-formula-02"></a>

$$
 p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}
$$

Here $\theta$ is an uncertain parameter or hypothesis, $D$ is observed evidence, $p(\theta)$ is the prior distribution, $p(D\mid\theta)$ is the likelihood (the probability mass or density of that observation under a specified $\theta$), and $p(\theta\mid D)$ is the posterior distribution after conditioning on the evidence. $p(D)$ is the marginal probability mass or density of the evidence, obtained by summing or integrating likelihood times prior across the admissible values of $\theta$; it normalizes the posterior. The notation covers discrete or continuous cases with appropriate measure conventions.

**Read it aloud:** weight each previous possibility by how compatible the observed evidence is with that possibility, then normalize those weights into an updated probability distribution.

**Worked example.** An illustrative water network alarm analysis has two exclusive possibilities in a defined period: leak or no leak. Assume a prior leak probability of 0.10, an alarm probability of 0.80 if a leak occurs, and 0.20 if there is no leak. The joint weight for leak and alarm is $0.10\times0.80=0.08$; for no leak and alarm it is $0.90\times0.20=0.18$. The total alarm probability is 0.26. The posterior leak probability after an alarm is $0.08/0.26\approx0.308$, or about 31%. The alarm raises the modeled probability substantially without establishing certainty. All inputs are hypothetical.

**Use and limits.** Bayesian updating requires a specified and appropriate prior and likelihood, and positive marginal evidence support at the observed data. The result depends on assumptions about measurement errors, selection, model structure, and dependencies. A narrow posterior does not establish a correct model or causal relation. Where the probability law is disputed or unjustified, intervals, scenarios, qualitative evidence or sensitivity to alternative priors/likelihoods may be more appropriate.

### Measurement model: from state to observed value

A measured signal may depend on both the true modeled state and instrument behavior. A water level gauge may translate a physical level into an electrical or recorded value, and the reading can differ from the expected signal because of calibration errors, noise, or other discrepancies. This relationship should be explicit rather than equating the reading with the entire internal condition.

<a id="axis-13-formula-03"></a>

$$
y_t=h(x_t,\theta,u_t)+v_t,
$$

$x_t$ is the modeled state at time $t$, $\theta$ represents relevant parameters (for example, calibration coefficients), $u_t$ known or supplied inputs, and $h$ the measurement mapping to the expected or ideal measured coordinates. $v_t$ is an additive discrepancy term with compatible units. It may represent modeled random error, systematic discrepancies, or other residuals under specified assumptions; the equation alone does not assert that it has mean zero, is independent, or follows a Gaussian distribution. $y_t$ is the resulting observed output.

**Worked example.** Suppose a level sensor's ideal reading in meters is the actual level plus a known 0.05-meter calibration offset, encoded by $h$. A 2-meter level gives an ideal reading of 2.05 meters. If the additive measurement discrepancy at that instant is -0.01 meters, the observed value is 2.04 meters. A sensor reading of 2.04 meters alone cannot establish the exact state and error separately.

**Use and limits.** State the target, instrument response, sampling, resolution, bias/noise assumptions, and data provenance. Not all measurements admit a useful additive-error description; saturation, censoring, missingness or multiplicative effects may require alternatives. Inferring the state also requires the appropriate dynamics and inputs across the observation horizon. The existence of a sensor or a fitted model does not guarantee formal observability or adequate estimation precision.

### Structural identifiability: distinguishable explanations

To identify a model parameter, available experiments must produce observations that differ between admissible parameter values. One may know an output law precisely without uniquely knowing the mechanisms it aggregates. Global structural identifiability expresses this as a one-to-one relationship between admissible parameter values and their observational signatures under the stipulated experiment design or experiment class.

<a id="axis-13-formula-04"></a>

$$
p(y_{0:T}\mid\theta_1,u_{0:T})
=p(y_{0:T}\mid\theta_2,u_{0:T})
\quad\Longrightarrow\quad \theta_1=\theta_2,
$$

The data history is $y_{0:T}$, the input history is $u_{0:T}$, and $\theta_1,\theta_2$ are two admissible candidate parameter vectors. The equality of the two conditional observation laws is interpreted as equality of the full probability law (not agreement at just one observed value). The implication arrow means that, if both candidate values produce the same observational law under the identification assumptions, then their values must coincide. In a fixed experiment this is injectivity for that experiment; when considering a class of admissible experiments, require distinguishability through the collection of permitted experiments (identical laws across the entire class imply equality), not necessarily uniqueness from every single experiment. Specify initial states, nuisance parameters, uncertainties and any equivalence conventions.

**Read it aloud:** if two candidate parameter values cannot be told apart by all the ideal evidence available in the stipulated experiment or experiment class, they must actually be the same for global structural identifiability.

**Worked example.** Suppose the ideal measured output at every input with a known scalar multiplier depends only on the sum of two unknown coefficients. Values $(2,3)$ and $(1,4)$ both yield a total of 5 and give identical results under that class of experiments. The total may be identifiable while its individual contributions are not. A new informative measurement or experiment that separately constrains one contribution can change the situation.

**Use and limits.** This criterion concerns structural uniqueness in a specified model and parameter domain. Practical identification may remain weak due to noise, sparse data, insensitive parameters, or poor experiment design. More data of an uninformative kind may not solve structural non-identifiability. Establishing that model parameters are uniquely determined is not the same as identifying causal effects between real-world variables under alternative interventions; causal identification additionally needs defensible causal assumptions and design.

### Fisher information: local informativeness of evidence

Even when parameters are distinguishable in principle, some observations may be much more informative about them than others. If a small change in a parameter produces a noticeable change in the predicted distribution of data, observations can help discriminate nearby values. If the predicted distributions barely change, estimation is likely difficult. The Fisher information matrix formalizes this local statistical sensitivity for appropriate differentiable probability models.

<a id="axis-13-formula-05"></a>

$$
\mathcal{I}(\theta)=
\mathbb{E}_{\theta}\!\left[
\nabla_{\theta}\log p(D\mid\theta)\,
\nabla_{\theta}\log p(D\mid\theta)^{\!\top}
\right].
$$

Here $p(D\mid\theta)$ is the likelihood for the complete data $D$ specified by the model. $\log$ is the natural logarithm, and $\nabla_\theta\log p(D\mid\theta)$ is the **score**: a vector of derivatives of the log likelihood with respect to each parameter. It describes how the log likelihood changes locally as each parameter changes. Multiplying the score column by its transpose ($\top$) forms a matrix recording contributions in different parameter directions. $\mathbb{E}_{\theta}$ averages this matrix over possible data under the specified probability law at $\theta$. The result is a local measure of expected information, not a count of observations.

**Read it aloud:** evaluate how sensitive the log likelihood of potential data is to small changes in the unknown parameters; combine the sensitivities in all parameter directions and average according to the assumed data-generating law.

**Worked example.** Consider a scalar parameter that is the mean of independent normal measurements with known standard deviation $\sigma$. Under this model the information for $N$ readings is $N/\sigma^2$. For ten readings with standard deviation 2 units, information is $10/4=2.5$ inverse-square units; with the same ten readings but standard deviation 4 units, it is $10/16=0.625$. The second set carries one quarter as much information about the mean under these assumptions. Repeated measurements help when they are independently informative; correlated or redundant readings need their own model.

**Use and limits.** Under appropriate differentiability and regularity conditions, the matrix supports local assessments of parameter precision, experiment design, sensitivity, and in applicable settings lower bounds on estimation variance. Small eigenvalues can indicate weakly informed parameter directions, but their magnitudes depend on parameter scaling and units; use meaningful comparisons. Local information does not prove global identifiability, external validity, correct model structure, causal identification or good performance after deployment.

### First-order uncertainty propagation

An inferred output inherits some uncertainty from the uncertain inputs or states used to compute it. A small measurement error in a tank level, for example, can cause uncertainty in the estimated water volume. If the output is locally insensitive to a state variable, small uncertainties in that variable have little first-order effect; if it is highly sensitive, the effect may be amplified. Dependencies between state errors also matter.

<a id="axis-13-formula-06"></a>

$$
\Sigma_z\approx J_g\,\Sigma_x\,J_g^{\top},
\qquad J_g=\left.\frac{\partial g}{\partial x}\right|_{\hat{x}}.
$$

$z=g(x)$ is a differentiable mapping from state $x$ to output $z$; $\hat{x}$ is the reference estimate at which it is approximated. $\Sigma_x$ is a covariance matrix describing uncertainties in the state (diagonal entries are variances and off-diagonal entries describe joint variation between state components). $J_g$ is the Jacobian, the matrix of local partial derivatives of each output component with respect to each state component. $\Sigma_z$ is the approximate covariance matrix of the output, and $J_g^{\top}$ is the transpose of the sensitivity matrix. The approximation sign signals that this treatment truncates the local expansion at first order.

**Read it aloud:** use the output's local sensitivity to each uncertain state variable, together with the magnitude and dependencies of those uncertainties, to estimate the uncertainty of the calculated output.

**Worked example.** Suppose water volume in a fixed-area tank is measured as $z=2x$ in cubic meters, where the water level $x$ is in meters and the area is 2 square meters. The sensitivity is 2 square meters. If the level's standard deviation is 0.10 meters, its variance is 0.01 square meters. The estimated volume variance is $2\times0.01\times2=0.04$ in squared cubic-meter units, giving an output standard deviation of 0.20 cubic meters. In this simple linear mapping with no additional uncertainty, the covariance relationship is exact. For nonlinear mappings the first-order approximation is generally local. If errors in different states are correlated, the off-diagonal covariance terms can amplify or reduce output variation.

**Use and limits.** Specify the state uncertainty representation, units, reference point and differentiability of the mapping. Large uncertainty, discontinuities, multimodal distributions or strong curvature may need Monte Carlo simulation, interval analysis or other models. Parameter and model-form uncertainty, independent measurement errors or future disturbances must be represented explicitly if they matter: propagating a state covariance alone does not include them. It does not establish that the covariance estimates or the model are correct.

## Analytical implications and related axes

| Information concern | Candidate response | Related axis |
|---|---|---|
| Relevant state is inaccessible or unobservable | Assess sensors/measurement maps; change instrumentation or model state; design informative input tests | [Axis 6](../layer-b-characteristics/06-architecture-and-topology.md), [Axis 8](../layer-b-characteristics/08-dynamics-and-behavior.md) |
| Certain parameters remain unresolved | Sensitivity analysis, structural/practical identifiability tests, experiment design | [Axis 8](../layer-b-characteristics/08-dynamics-and-behavior.md) |
| Rival causal explanations remain viable | Clarify mechanism and assumptions; seek suitable observational/interventional evidence or qualified alternatives | [Axis 1](../layer-a-identity/01-origin-and-genesis.md), [Axis 9](../layer-b-characteristics/09-complexity-and-emergence.md) |
| Model disagreement or unreliable forecasts | Compare models, scenarios, error diagnostics and validation evidence; check distribution shift | [Axis 11](../layer-b-characteristics/11-evolution-and-lifecycle.md) |
| Uncertainty affects a consequential decision | Calibrate uncertainty, test sensitivity and robustness, establish acceptance criteria and evidence | [Axis 12](12-criticality-and-assurance.md) |

Evidence maturity should be linked to the decision. A rough causal map may be adequate to reveal stakeholder disagreements; a consequential engineering control law may require quantified uncertainty, verification of assumptions, and independent test coverage. More detail is not automatically more trustworthy. For deep uncertainty or contested meanings, qualitative systems mapping and participatory scenarios are legitimate, clearly labeled approaches.

## Worked classifications

### Case: water distribution network and suspected leakage

Suppose a utility records pressures and known valve commands but lacks direct observations of flow at several branches. Some pressure response data are compatible with multiple leak locations and pipe resistance settings. The aim is to identify where inspection is likely to be productive, not to certify public safety or prove a unique cause without corroboration.

| Facet | Candidate classification in the hypothetical inquiry | Evidence or next step |
|---|---|---|
| 13.1 | 13.1.1 pressure directly measured; 13.1.2 or 13.1.3 other states indirectly inferred or unresolved | Specify measurement accuracy and locations; test whether alternative hidden states produce distinct histories. 13.1.4 only if indistinguishability under the model/sensors is demonstrated. |
| 13.2 | 13.2.2 weakly constrained parameters; 13.2.3 rival leak/resistance hypotheses if observationally equivalent; 13.2.4 if active test is justified and needed | Compare predictions of competing explanations; assess informative pressure/flow measurements or controlled test variation subject to operational constraints. |
| 13.3 | 13.3.1 mechanistic network model; 13.3.2 empirical anomaly detection | Define intended inspection prioritization and required accuracy; distinguish detection from explanation. |
| 13.4 | 13.4.1 modeled demand variability; 13.4.2 unknown leakage, sensor biases or mechanisms | State probability or bounds assumptions separately; examine model-form alternatives. |
| 13.5 | 13.5.2 if fit to historical pressure data; 13.5.3 only with appropriate independent use-specific evidence; 13.5.4 when ongoing monitoring is specified | Compare estimates with independent inspection/measurements and track model performance as conditions change. |

The analysis may recommend better observation design when states are unresolved, a more informative experiment when parameters cannot be separated, or a change of model when predictions fail. Report which decision is supported and which alternatives remain observationally equivalent. Numerous sensors do not automatically make the exact leak location identifiable.

### Contrasting case: organizational service improvement

An analyst may directly observe registered tasks and completion times but infer unrecorded workload and staff coordination from interviews and process records. An empirical forecasting model can be useful for routine demand while a participatory qualitative model exposes disputed service priorities. Limited historical data and policy changes can create epistemic and reflexive uncertainty. Calibration of the demand predictor does not establish that reducing a measured activity would causally improve service quality. The two model families can coexist, each with a scoped use and different validation criteria.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A quantity is either directly measured or unknowable. | Appropriate dynamics, other measurements and assumptions can make hidden states inferable. |
| More sensors automatically establish observability. | Redundant measurements may supply no independent state information. |
| A fully observable state implies identifiable model parameters. | The state-reconstruction and parameter-uniqueness problems are different. |
| A good fit proves the mechanism. | Many parameter values or rival models may fit the same data. |
| Statistical prediction establishes causation. | Intervention effects need causal identification and assumptions beyond predictive association. |
| A probability distribution eliminates uncertainty. | It represents uncertainty under assumptions and may omit poorly understood alternatives. |
| A qualitative model is always less legitimate than a formal model. | Adequacy depends on the inquiry and evidence, not mathematical notation alone. |
| Calibration, validation, and continuous updating are the same. | They address fit, intended-use adequacy, and ongoing evidence respectively. |

## Minimum classification record

- Referent and scoped decision/inquiry; associated model, configuration, operating and validation domains.
- Distinct states, parameters, structures and causal effects of interest; measurement devices, observed outputs, sampling and observation horizons.
- Inputs and admissible experiments; observable or indistinguishable alternatives; structural and practical identification methods and attained precision where applicable.
- Model family, intended use, evidence adequacy, omitted mechanisms, input and measurement assumptions.
- Uncertainty sources and representations (variability, knowledge, scenarios, strategic response), provenance, and unresolved alternatives.
- Calibration data, evaluation criteria, validation evidence and its independence/limitations; monitoring, update/revalidation triggers and decision consequences.
- Qualified assertion status, reviewers, dates and evidence references.

Maintain different claims for access to state, parameter identification, causal identification, use-specific model validity, and evidence maturity. No universal numerical threshold for adequacy or modelability is implied by these descriptors.

## References

References: [R11](../../part-5-references/23-bibliography.md#r11) (system analysis), [R12](../../part-5-references/23-bibliography.md#r12) (models and viewpoints), [R22](../../part-5-references/23-bibliography.md#r22) (sensors and observations), [R27](../../part-5-references/23-bibliography.md#r27) (measurement uncertainty and propagation). The examples are illustrative calculations or conceptual cases; formal results apply under the locally stated assumptions.

For first-order uncertainty propagation, see [S3](../../part-5-references/23-bibliography.md#s3). For feedback and observability, see [M1](../../part-5-references/23-bibliography.md#m1).

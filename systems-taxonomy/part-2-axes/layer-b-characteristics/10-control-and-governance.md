# Axis 10. Control, agency, autonomy, and governance

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](09-complexity-and-emergence.md) · [Next →](11-evolution-and-lifecycle.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-10) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-10) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *Who or what regulates the system, makes decisions, sets objectives, and holds authority?*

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

**Classification facets:** [10.1 Control structure](#101-control-structure) · [10.2 Decision agency](#102-decision-agency) · [10.3 Operational autonomy](#103-operational-autonomy) · [10.4 Governance and institutional authority](#104-governance-and-institutional-authority)

## Conceptual introduction

Four separate concepts often get conflated here: **control mechanism** (how behavior is regulated), **agency** (capacity for action or choice), **autonomy** (degree of independent operation within bounds), and **governance** (legitimate authority, accountability, and rule-making). They should be separate subfields in a machine-readable taxonomy.

A system can regulate its own condition without having decision authority over its operating environment. A heating controller changes an action based on room temperature; a person or supervisory system may select the target; an owner or regulator determines which actions are permitted and who is accountable. All can influence behavior, but in different senses. Control is the mechanism by which actions influence a variable or process. Agency concerns selecting or initiating actions. Operational autonomy concerns which tasks may proceed without direct intervention, under what conditions. Governance concerns recognized authority, responsibility, accountability and rules.

This distinction applies beyond automation: natural feedback can regulate biological variables without a human-like agent, and institutional rules can coordinate people without a technical controller. A decentralized decision process may use centrally managed computing, while a bounded autonomous device can be under strict institutional supervision. A descriptive capability claim does not authorize action or establish legitimacy.

## Scope and distinctions

Specify the control target, controller or decision unit, task, operating domain, time horizon, human involvement and authority relationship. Distinguish open-loop control from openness of the system itself [Axis 7](07-boundary-and-coupling.md); feedback structure and dynamical stability [Axis 8](08-dynamics-and-behavior.md); allocation [Axis 6](06-architecture-and-topology.md); adaptive changes [Axis 9](09-complexity-and-emergence.md); consequences and accountability [Axis 12](../layer-c-assessment/12-criticality-and-assurance.md). The four facets should remain separate assertions; no global autonomy or governance rating follows simply from a controller diagram.

**Cross-axis consistency.** A passive physical response is not a choice by an agent (10.2.1). Operational autonomy must name a task and mode: approval, supervision and bounded execution can coexist across aspects of one task. Governance is an actual allocation of recognized decision rights, not simply a distribution of processors (6.3) or an SoS coordination mode (4.4). Observability and ability to steer a state under specified constraints are distinct; permission to act establishes neither. See the [facet contracts for Axis 10](../../part-4-ontology/semantics/facet-contracts.md#axis-10) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-10).

## Classification hierarchy

**Level 1: Control, agency, autonomy, and governance**

### 10.1 Control structure

Control structure describes how a named state, output, process or action is influenced or regulated. A control action can be predetermined, adjusted through measured effects, or coordinated through multiple controllers. A natural regulatory mechanism may not have a single identifiable designer or person-like controller. Identify the regulated variable, measurements, input/actuation, reference or constraints when relevant, timescale and evidence. Unlike a governance chart, a control law describes or specifies an influence mechanism.

#### 10.1.1 Uncontrolled/unregulated for the selected variable

**Definition.** No relevant regulation mechanism is identified for a named variable in the stated model or operating context.

A passive reservoir without a level regulator may experience level changes from inflow and outflow; a particular laboratory setup may leave room humidity unregulated while regulating temperature. Identify the target variable, scope and whether evidence establishes absence of regulation or regulation has simply not been identified. Passive physical constraints can influence behavior without a controller. Unregulated for one variable does not imply absence of regulation of other variables, instability or an undesirable outcome; do not turn missing evidence into proof of no control.

#### 10.1.2 Open-loop

**Definition.** Control actions are determined without adjusting them from measured outcomes of the specified controlled variable.

A fixed-time irrigation program opens a valve on schedule, irrespective of measured soil moisture, even if it uses forecast or scheduled inputs. This is open-loop for soil moisture; a low-level valve position mechanism may nevertheless use feedback. Specify target, action policy, inputs and absence of the relevant feedback signal, rather than the absence of all sensing. Open-loop control can be appropriate in predictable conditions but disturbance performance depends on the model and operating environment.

#### 10.1.3 Closed-loop/feedback

**Definition.** Measurements of a target variable or relevant state influence subsequent control action through a feedback loop.

A thermostat measures temperature relative to a target and changes heating, which then affects temperature. A level controller similarly changes flow in response to measured level. Identify measurement, comparison/reference (where applicable), decision policy, actuator, controlled process and return path; document timing, uncertainty and evidence of actual loop behavior. Feedback can regulate or destabilize, and positive/negative loop sign alone does not establish stability. A closed-loop controller need not enclose the whole system or exercise governance authority.

#### 10.1.4 Supervisory/hierarchical

**Definition.** Multiple control levels coordinate or supervise lower-level control processes, typically with different responsibilities or timescales.

A factory supervisor assigns production setpoints while local machine controllers regulate motion rapidly; a vehicle guidance planner may supply references to a stabilization controller. Describe each level's controlled variables, command/feedback interfaces, response rates and authority to override or constrain lower levels. Supervisory control includes technical coordination and is not the same as a legal reporting hierarchy. Local loops may continue independently during loss of supervision if their design permits it; establish actual fallback behavior.

#### 10.1.5 Distributed/cooperative

**Definition.** Interacting local controllers realize regulation through distributed or cooperative action rather than dependence on a single operating controller.

Several building-zone controllers can adjust local conditions while coordinating shared capacity or exchanging information. Identify local laws, information flow, interaction constraints, coordination objectives and any central coordinator. A distributed implementation can still be centrally governed or receive common references, and independently acting controllers are not necessarily cooperative. Assess whether interaction leads to intended system-level behavior under relevant disturbances; separate the technical allocation from organizational rights.

### 10.2 Decision agency

Agency concerns a decision unit's capacity and mechanisms for selecting actions, not necessarily consciousness, intention or legal personhood. An actor may respond according to fixed rules, reason over a model and goals, learn a policy, or act strategically alongside other agents. These characteristics can coexist within an arrangement and vary by task. Distinguish the ability to select an action from authority to enact it, and from evidence of effective performance.

#### 10.2.1 Passive/reactive

**Definition.** Behavior is passive or selected by predetermined condition–response rules without the specified deliberative or learning process; passive response alone is not agency.

A passive check valve permits flow under a pressure relation; a fixed thermostat reacts to a measured threshold. Passive physical response and rule-based reactive agency are distinct concepts within this broad descriptor. Identify the mechanism and whether a decision unit exists; do not assign human-like intentions to passive constituents. A reactive controller may be highly responsive or perform complex fixed logic, but performing a predetermined policy is not necessarily learning that policy.

#### 10.2.2 Deliberative/planning

**Definition.** A decision process evaluates possible actions against represented goals, conditions or models and selects a plan.

A route-planning component may compare feasible routes under speed, closure and destination constraints; a maintenance planner may select work orders from predicted needs. Identify represented goals, information, alternatives, model assumptions and criteria, and distinguish actual planning from merely following a stored plan. Deliberation does not imply consciousness, correct foresight, learning or permission to execute. A deliberative agent can also use reactive control for subordinate tasks.

#### 10.2.3 Learning/adaptive agent

**Definition.** An acting unit changes its decision policy or strategy using experience or feedback.

An adaptive dispatch system may revise priority policies based on operating outcomes; a learning agent may update a model or policy from new observations. Specify what internal decision rule changes, available information, update method, constraints and evaluation evidence. Recomputing an action using an unchanged policy is not learning. Changes may degrade outcomes under shifted conditions; do not infer safe or generally superior performance. Understanding the update rule and monitoring its consequences are separate from authority to deploy it.

#### 10.2.4 Multi-agent/strategic

**Definition.** Several decision-making units interact, with actions influenced by one another's choices, incentives or anticipated behavior.

Peer organizations may negotiate shared resources; competing suppliers may respond to prices and other participants' strategies. Identify agents and their possible actions, available information, objectives where supportable, interaction rules and constraints. Multiple software processes do not automatically qualify as strategically independent actors, and agency does not imply adversarial behavior. Cooperative, competitive or mixed interactions can coexist; use evidence of reciprocal influence or distinguish assumed strategic scenarios from observed decisions.

### 10.3 Operational autonomy

Operational autonomy describes the extent to which particular tasks can be executed without direct human intervention or approval within stated conditions and authority. The inquiry is about task-specific allocation of action and supervision: different tasks in one system may use different arrangements, and operating conditions can require transitions. Record the operating domain, authorized actions, supervision, intervention and fallback mechanisms, and observed or required performance. These are not a universal linear scale of intelligence or safety.

#### 10.3.1 Human-operated

**Definition.** Completion of the named task requires direct human action or control during its execution.

A manually operated crane may require a person to select and command lifting actions throughout the task, though powered mechanisms assist implementation. Identify what the human does, any automated subfunctions, required attention and response timing. Human operation does not mean all mechanical or informational processes are manual. It also does not imply full authority, absence of safety constraints, or error-free performance; responsibility and assurance must be separately established.

#### 10.3.2 Human-in-the-loop

**Definition.** A system performs specified processing or action selection but requires human participation or approval at defined decision points.

A scheduling system may propose an allocation that a human must approve before dispatch. A human may also supply an indispensable decision input. Specify which tasks require approval, whether prior approval or action-specific approval is needed, what information is provided, and what occurs if approval is withheld or delayed. A human merely capable of intervening is not necessarily in the decision loop for each action. Nominal approval does not establish meaningful oversight or adequate time to evaluate the decision.

#### 10.3.3 Human-on-the-loop/supervised

**Definition.** A system acts within a defined scope while a human monitors the activity and can intervene or override under specified conditions.

Supervisory control of a treatment process may allow routine automatic regulation while an operator watches indicators and handles exceptions. Identify the independently executed tasks, monitoring responsibility, information, intervention windows, authority, and fallback behavior. Distinguish actual operational monitoring from assumptions that a human could somehow intervene. Human supervision is not continuous action approval, and its effectiveness requires interface, workload, training and timing evidence.

#### 10.3.4 Bounded autonomous

**Definition.** Authorized tasks are executed without real-time human approval within a stated operational design domain and constraints.

An automated warehouse vehicle may navigate prescribed aisles and stop or request assistance when conditions exceed those it is designed to handle. Define the task, environment and limits, which decisions/actions are authorized, and how it detects boundary conditions or enters an alternative mode. Bounded autonomy does not imply absence of institutional oversight, independent ownership, learning or unlimited competence. Evidence of valid operation in the stated domain is essential; outside-domain operation is a separate claim.

#### 10.3.5 Unrestricted autonomy (claim requiring qualification)

**Definition.** A proposed claim of unrestricted autonomy requires explicit qualification and cannot establish unlimited competence or authority.

“Unrestricted” may mistakenly collapse technical capability, absence of real-time supervision, permissible actions and legitimate authority. A system can appear to act without human contact across an observed test interval while still depending on assumptions about environments, tasks, resources and permissions. Retain this existing descriptor as a flag for scrutiny, identify the claimed task/conditions, evidence and omitted constraints, and qualify or reject an unsupported assertion. Do not treat the label as established proof that any real system has unlimited competence or action rights.

### 10.4 Governance and institutional authority

Governance concerns recognized or exercised authority, rules, accountability, oversight and coordination in an arrangement. Formal ownership, legal authority and actual influence can differ. Identify which decisions are governed, actors, sources of rights, jurisdiction, agreements and evidence of practice; where rights are invalid, disputed or unresolved retain the relevant viewpoint and status. These labels characterize the organization of authority, not a mathematical control law.

#### 10.4.1 Single authority/owner

**Definition.** One identified entity holds primary authority or ownership in the stated decision domain.

A utility may be the primary owner of a processing plant and hold decisions about asset replacement under applicable rules. Regulatory authorities and managers may nevertheless influence or constrain operation. Specify the actual legal/recognized or exercised decision rights, scope and exceptions; ownership of assets is not identical to authority over all relevant actions or outcomes. Primary authority does not require that one entity personally operates or monitors every element.

#### 10.4.2 Hierarchical delegation

**Definition.** Authority and responsibilities are allocated through a hierarchical delegation arrangement.

A firm's governing body authorizes management, which delegates decisions within budgets or safety rules to operational units. Identify who delegates what rights, to whom, under which constraints, and who can review or revoke a decision. Hierarchical delegation may coexist with decentralized operational decision-making or local feedback. A reporting chart alone does not prove effective decision authority or compliance; distinguish formal delegation from actual behavior.

#### 10.4.3 Federated/negotiated

**Definition.** Separate authorities or owners coordinate through negotiated agreements or recognized shared mechanisms while retaining scoped decision rights.

Independent municipal utilities may agree on mutual-aid procedures and standards without transferring all operating authority. Identify participating authorities, negotiated rights, commitments, areas of retained jurisdiction and dispute mechanisms. A federation may have joint coordinating functions, and agreements may be binding within their domain. Distinguish governance arrangements from mere distributed technical processing or geographic separation.

#### 10.4.4 Collaborative/voluntary

**Definition.** Coordinated objectives or practices emerge through voluntary collaboration under the stated governance conditions.

Participants in a professional standards initiative may jointly discuss proposals and align practices because they choose to cooperate, even if they retain the right to withdraw. Record participating entities, coordination rules, incentives and limits of enforceability. Voluntary is not synonymous with no rules or no influence; participants may face pressures or contractual commitments for some activities. If significant binding obligations or overarching authority exist, qualify the actual governance domain.

#### 10.4.5 Polycentric/disputed

**Definition.** Multiple partially overlapping authority centers and/or disputed jurisdictions; polycentric organization alone does not establish disagreement.

Multiple local, regional and sectoral entities may hold authority over a shared resource or service, resulting in coordination, conflicting mandates or negotiation. Polycentric governance may work cooperatively without dispute; disputed authority requires evidence of unresolved or contested claims. Identify actors, specific decision domains, legal or recognized rights, actual practice and disagreement. Record alternative viewpoints and relations rather than equating multiple centers with organizational failure. The two concepts warrant separate qualification under the existing compound label.

### Classification guidance

A district energy system may use local feedback loops (10.1.3), supervisory scheduling (10.1.4), bounded automation (10.3.4) in nominal conditions, human supervision (10.3.3) for specified exceptions and hierarchical/federated governance (10.4.2 or 10.4.3) under defined authority relationships. Those descriptions are not a single global autonomy rating. Qualify “unrestricted” claims and keep policy, actual performance, permission and accountability distinct.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Control as a policy over observations](#control-as-a-policy-over-observations) · [Closed-loop error correction and dynamics](#closed-loop-error-correction-and-dynamics) · [Authorization within a domain of delegation](#authorization-within-a-domain-of-delegation) · [Decision rights as a governance relation](#decision-rights-as-a-governance-relation)

### Control as a policy over observations

**Intuition.** A controller chooses what to do based on what it has observed, what outcome is desired, and the rules or limits under which it operates. The policy is the rule for choosing action, not the action itself.

**Feedback formalism.** A control law may use observations to determine an action:

<a id="axis-10-formula-01"></a>

$$
 u_t=\pi(y_{0:t},r_{0:t},\mathcal{K})
$$

where **r** is a reference or target, and **K** represents knowledge, rules, or constraints. Classical control is a special case; social or institutional control may be rule-based, incentive-mediated, or negotiated rather than a simple actuator loop.

**How to read it.** $u_t$ denotes the action at time $t$; $y_{0:t}$ is the observed output history from the start through that time, and $r_{0:t}$ the corresponding target history. $\mathcal K$ represents available knowledge, rules and constraints. $\pi$ is the policy mapping that information to an action. A policy may depend on just the latest measurement or on an internal memory of earlier ones.

**Illustration.** A room controller observes 18 degrees with a 20-degree target and a maximum permitted heat setting. It may choose “heat on”; on reaching the target it may turn it off, using a dead band or time history to avoid rapid switching. The resulting action is determined by the particular policy, not the equation alone.

**Use and limits.** This abstract policy form supports analysis of technical or organizational decision mechanisms. It does not establish effective regulation, authority, autonomy, legal legitimacy or intentionality. Specify sensing, actions, constraints, information access, decision timing and evidence.

### Closed-loop error correction and dynamics

**Intuition.** Feedback regulation compares what is happening with what is wanted, adjusts an input, and observes the response. The process repeats; effects of delays, disturbances and excessive correction can determine whether it succeeds.

For a classical feedback-controlled plant, one illustrative relation is:

<a id="axis-10-formula-02"></a>

$$
e(t)=r(t)-y(t),\qquad u(t)=K\bigl(e_{[0,t]}\bigr),\qquad
\dot{x}=f(x,u,d),
$$

where $K$ is a possibly dynamic controller, $r$ is a target, $y$ is measured output, and $d$ represents disturbances. This identifies a control loop, not a moral or legal actor. For a linear plant $\dot{x}=Ax+Bu$, state-feedback $u=-Kx$ yields closed-loop matrix $A-BK$; pole placement and stability claims require appropriate controllability or stabilizability assumptions.

**How to read it.** $r(t)$ is the reference, $y(t)$ measured output in compatible units, and $e(t)$ their difference. $K$ maps the error history $e_{[0,t]}$ to actuator input $u(t)$; $\dot x$ is the rate of change of the plant state, and $f$ gives that rate under state $x$, action $u$ and disturbance $d$. Neither positivity nor magnitude of correction is automatic; the controller must use the appropriate sign and units.

**Illustration.** With a 20-degree target and 18-degree reading, error is 2 degrees. A simple proportional controller of gain 3 actuator units per degree commands 6 actuator units, subject to limits. After the plant responds, the error changes. In the inline linear model $\dot x=Ax+Bu$, $A$ describes intrinsic evolution, $B$ how action enters, and $u=-Kx$ substitutes into the dynamics to give $\dot x=(A-BK)x$. In a scalar example with $A=-1$, $B=1$, $K=2$ in compatible scaled units, the coefficient is $-3$ instead of $-1$, so the modeled perturbation decays faster.

**Use and limits.** This is a family of closed-loop models; stable feedback requires system-specific analysis. Linearized results may be local, and state feedback requires access to state or a suitable estimator; saturation, delays and disturbances can change conclusions. A loop is not in itself an autonomous or accountable institutional actor.

### Authorization within a domain of delegation

**Intuition.** An automated or human actor may be authorized to act within a defined scope without further permission. Being capable of acting and being permitted to act are different properties.

An authorization predicate can be defined by task $a$, actor or controller $i$, and situation $z$:

<a id="axis-10-formula-03"></a>

$$
\mathrm{Permitted}(i,a,z)=1
\quad\Longleftrightarrow\quad z\in\mathcal{D}_i\ \land\ a\in\mathcal{A}_i(z),
$$

where $\mathcal{D}_i$ is the declared operating domain and $\mathcal{A}_i(z)$ an authority-granted action set. This is a **normative rule model**, not proof that software will comply; runtime enforcement and audit evidence are separate concerns.

**How to read it.** $i$ identifies the actor/controller, $a$ the proposed action, and $z$ the situation. $\mathcal D_i$ lists situations within the assigned domain; $\mathcal A_i(z)$ lists allowed actions in that situation. The symbol $\land$ means both conditions are required, and $\Longleftrightarrow$ says the modeled permission is true exactly when both hold. The 1 represents the permitted case under this rule.

**Illustration.** An industrial vehicle may be authorized to move in its marked service zone at limited speeds. If it is in that zone and the proposed action is within the approved action set, the predicate gives 1. An out-of-zone move is not permitted even if technically achievable. A required emergency stop can be modeled by an independently specified rule.

**Use and limits.** This is a formal model of declared authorization, not evidence of compliance, safety, enforcement or legal validity. Record the origin and precedence of rules, domain boundaries, override paths, and what happens when the situation is uncertain or policies conflict.

### Decision rights as a governance relation

**Intuition.** Governance asks who may propose, approve, reject or override particular decisions, and under what circumstances. A relation can capture these rights without confusing them with physical control or ownership.

For institutional governance, a rights-assignment relation may be represented as:

<a id="axis-10-formula-04"></a>

$$
G\subseteq\mathcal{A}\times\mathcal{D}\times\mathcal{R}\times\mathcal{C},
$$

where $\mathcal{A}$ denotes actors, $\mathcal{D}$ decisions, $\mathcal{R}$ rights such as propose/approve/veto, and $\mathcal{C}$ contexts. Such relations describe formal allocation of decision rights but may not represent informal power, incentives, or compliance. Those require additional evidence and often separate behavioral models.

**How to read it.** $\mathcal A$ is the actor set, $\mathcal D$ decisions, $\mathcal R$ rights and $\mathcal C$ contexts. Their Cartesian product contains every possible ordered four-part combination. $G$ is the subset of recognized rights assignments, each identifying an actor, a decision, a particular right and a context.

**Illustration.** A maintenance planner may have (planner, equipment replacement, propose, routine operations), while a supervisor has (supervisor, equipment replacement, approve, routine operations). An emergency controller may have different rights under a declared emergency. Representing an approval right does not establish that approval actually occurred.

**Use and limits.** Analyze responsibility, overlap, missing decision owners, escalation and accountability. Where a rule requires multiple approvals, a hierarchy of permissions, or temporal conditions, express that additional logic rather than assume membership in the relation is sufficient. Informal influence and real behavior require separate evidence.

## Analytical implications and related axes

![Technical feedback loop contrasted with operator command and institutional governance.](../../img/axes/11-control-and-governance.png)

*Figure 11. Regulation of a variable, operational command and authority over rules are distinct semantic relations. A controller need not be an institutional agent.*

**Caveats.** A thermostat is a closed-loop controller but not thereby a social actor. A highly autonomous robot may remain owned and governed centrally. A distributed algorithm can still be subject to a single organization's authority. Never infer ethical or legal legitimacy from functional autonomy.

**Analytical implications.** Use feedback and stability analysis for physical control; human factors and supervisory-control studies for mixed-initiative operations; decision theory and multi-agent models for strategic agency; governance mapping, institutional analysis, and accountability analysis for enterprises and SoS.

A system can have feedback without agency, agency without operational independence, autonomy without ownership, or authority without effective control. **Control** concerns mechanisms that influence state or output; **agency** concerns entities capable of selecting actions; **autonomy** concerns the extent of action permitted or feasible without external approval; **governance** concerns rights, rules, accountability, and legitimate decision processes. They have different evidence requirements and should never be compressed into one categorical variable.

For example, a commercial drone may stabilize itself with classical feedback, plan a route using onboard algorithms, require a remote operator to authorize takeoff, and be governed by an organizational safety management system and aviation regulation. Its control is closed loop, its planning is partly autonomous, its operational authority is bounded, and its governance is multi-layered. Calling it merely “autonomous” obscures the safety case.

**Operational design domain (ODD)** or a comparable **scope of delegation** is essential. An automated action may be authorized for specific weather, locations, patients, or financial amounts but prohibited elsewhere. Mode confusion and human handoff failures often arise at the boundary of this delegation. Governance analysis must also distinguish legal authority, effective influence, delegated responsibility, oversight, and ownership; contractual ownership does not entail real-time control.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** In a regional power outage, protective relays execute millisecond closed-loop safety actions, grid operators coordinate restoration, independent utilities retain asset authority, and government agencies impose emergency requirements. One must model control loops and inter-organizational decision rights separately to understand delayed or conflicting actions.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| Feedback implies a stable system. | A loop may amplify or damp disturbances; investigate the actual dynamics, delays, regime and criterion. |
| An autonomous robot is an independent legal authority. | Capacity to execute a task, permitted scope, approval, oversight and decision rights differ. |
| Distributed computation implies distributed decision authority. | Many processors may enact centrally defined rules; name the allocation domain and actual authority. |

## Minimum classification record

**Record at minimum:** controlled variables, feedback and decision mechanisms, actor capabilities, delegation scope, override and fallback paths, authority/ownership, accountability, and evidence of safe handoffs.

## References

References: \[[R4](../../part-5-references/23-bibliography.md#r4), [R9](../../part-5-references/23-bibliography.md#r9), [R17](../../part-5-references/23-bibliography.md#r17), [R23](../../part-5-references/23-bibliography.md#r23)\].

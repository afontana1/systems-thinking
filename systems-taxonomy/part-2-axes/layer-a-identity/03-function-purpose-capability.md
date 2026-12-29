# Axis 3. Function, purpose, and capability

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](02-composition-and-substrate.md) · [Next →](04-engineering-context.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-3) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-3) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *What transformation or contribution does the system make, and for whom or what?*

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

**Classification facets:** [3.1 Primary process/function](#31-primary-processfunction) · [3.2 Principal operand or object of function](#32-principal-operand-or-object-of-function) · [3.3 Purpose attribution](#33-purpose-attribution)

## Conceptual introduction

This axis must distinguish (a) **observed function** (what occurs), (b) **intended purpose** (what designers or stakeholders seek), and (c) **capability** (what the system can reliably achieve under specified conditions). A natural system may have functions without being assumed to possess human-like intentions.

Magee and de Weck provide a useful foundation: transform, transport, store, exchange, and control processes applied to matter, energy, information, or value \[[R5](../../part-5-references/23-bibliography.md#r5)\]. The additional coordinating and sustaining categories below are pragmatic extensions, not part of their original five-process scheme.

Function describes a contribution or transformation in an identified context. Purpose expresses an intended or valued outcome attributed by an actor; capability describes what may feasibly be achieved under specified conditions; performance concerns the observed or predicted degree of achievement. A reservoir stores and releases water (functions), an authority may intend flood protection and irrigation (purposes), its capacity and safe discharge range delimit capability, and measured deliveries or peak-flow reduction describe performance. The same physical function may support different purposes.

A useful function description pairs an active verb with an operand, identifies inputs and outputs, and avoids assuming a particular implementation where alternatives are possible. A function is not identical to what a component is: pumps, gravity and manual delivery may all transport liquid. Natural systems can contribute to processes without possessing intentions. For a natural system, specify an observed causal or evolutionary contribution and the perspective from which it is called a function.

## Scope and distinctions

The primary process, principal operand and purpose attribution facets are distinct: one asks how a transformation occurs, another what is affected, and a third who assigns meaning or value to the contribution. More than one entry in each may be relevant. Capability, performance, requirements, and acceptance evidence must be stated separately even where they describe the same function. Relate the assignment to [Axis 2](02-composition-and-substrate.md), [Axis 10](../layer-b-characteristics/10-control-and-governance.md) and [Axis 12](../layer-c-assessment/12-criticality-and-assurance.md).

**Cross-axis consistency.** Bind process and operand codes to a particular function record, rather than treating every selected verb as acting on every selected operand. 3.3.4 is an explicit analytical choice not to assign teleology, not a default unknown or explicit proof of no purpose. Capability has no dedicated leaf family in this edition: use a qualified function–capability assertion with conditions and measure, not a new code. Requirement, achieved performance and fitness for use are assessed separately (Axes 12–13). See the [facet contracts for Axis 3](../../part-4-ontology/semantics/facet-contracts.md#axis-3) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-3).

## Classification hierarchy

**Level 1: Function, purpose, and capability**

### 3.1 Primary process/function

The primary process facet identifies the kind of contribution a system performs or is intended to perform. These verbs provide a functional vocabulary across domains; a physical, informational or institutional implementation may realize a similar abstract process. Specify whether the assignment is a documented design function, observed causal role or requirement. The same system can provide several functions concurrently, and a high-level function can be decomposed into subfunctions allocated across components.

#### 3.1.1 Transform/process

**Definition.** Changes the state, form, composition or representation of a named operand.

A chemical plant changes feedstocks into products; a compiler transforms source instructions into another representation; biological nutrient cycling changes the chemical forms or availability of matter. The transformation is described by comparing a defined input and output or initial and final condition, not just by naming the device. Identify the affected property, transformation relation and constraints. Transport may accompany a transformation, but if relocation without a significant change of the relevant property is the contribution, transport is the more specific functional descriptor.

#### 3.1.2 Transport/distribute

**Definition.** Moves or distributes a named resource, agent, energy flow or information between locations or network positions.

A railway transports people or materials between destinations; an electrical transmission network delivers power to users; a message network moves information between endpoints. Distribution adds the possibility of allocation among multiple destinations. Document the resource or entity, origin and destination, route or interface, delivery criteria and flow constraints. Physical motion is not required for informational transport, and financial assignment of ownership may be an exchange rather than relocation. Storage and processing can support the transport function.

#### 3.1.3 Store/buffer

**Definition.** Retains a resource or information across time, potentially buffering mismatch between inflow and outflow.

A reservoir retains water between rainfall and demand; a battery accumulates recoverable energy; an archive stores records and a warehouse holds inventory. A buffer can absorb temporary variability so that upstream and downstream operations need not occur simultaneously. Identify the stored quantity, capacity, retention interval, loss/decay mechanisms and conditions of retrieval. A resource simply passing through a channel is not necessarily stored in the analytically relevant sense. Storage does not guarantee indefinite retention, reliability or accessibility.

#### 3.1.4 Exchange/mediate

**Definition.** Facilitates transfers, commitments, or transactions between participating entities.

A market mediates interactions between buyers and sellers; a payment network facilitates authorization and exchange of value-related claims. The function may change ownership, responsibility or allocation without moving a physical object. Record the counterparties, item or commitment, transfer rules and completion conditions. Exchange is not automatically a fair or voluntary transaction, and a communication or material transfer can occur without transfer of rights. Distinguish the exchange mechanism from stakeholder objectives and measured transaction performance.

#### 3.1.5 Control/regulate

**Definition.** Influences system trajectories or maintains specified conditions through regulation or action.

A thermostat adjusts heating to regulate room temperature, while a biological regulatory network can influence a physiological variable. Identify the target variable, controlled process, available action, relevant disturbances and the intended or observed effect. Note whether the mechanism is feedback, scheduled intervention or another form of regulation; detailed control structure belongs to Axis 10. A passive constraint may restrict behavior without constituting an active controller. Regulating a variable does not establish the effectiveness, safety, or legitimacy of the regulation.

#### 3.1.6 Coordinate/integrate

**Definition.** Aligns or integrates distributed actions, information, resources or decisions to achieve coherent operation.

An emergency dispatch network gathers information, directs resources, and coordinates handoffs; a manufacturing scheduler aligns operations so materials are available when required. Coordination differs from direct control of physical state: participants may retain independent authority while negotiating timings and dependencies. Record the contributing participants, shared information, synchronization or allocation rules and expected coordinated outcomes. Mere connection or common ownership does not establish coordinated behavior; evidence of compatible actions and interfaces is needed.

#### 3.1.7 Sustain/maintain/reproduce

**Definition.** Preserves viability, continuity, replenishment or reproduction of a system or relevant capability over time.

Homeostatic processes help maintain conditions for biological viability; repair and replenishment services sustain equipment availability; reproductive processes continue a population across generations. These mechanisms do not all imply the same notion of identity, control or biological intent. Specify what is being sustained, the relevant horizon and conditions, acceptable loss or replacement, and the contribution of the mechanism. Sustaining one capability can compete with other purposes; actual continued viability must be evidenced independently.

### 3.2 Principal operand or object of function

An operand is the entity, quantity, condition or kind of resource upon which a function operates. It helps connect functional descriptions across implementations: storing records and storing water share a high-level verb but require different measures and constraints. Record operand type, units or semantic meaning and, where possible, input/output state. The operand need not be a conserved physical quantity; information, values, rights and welfare cannot simply be added like mass.

#### 3.2.1 Matter/material

**Definition.** The relevant function operates on physical material, substances or objects.

Manufacturing reshapes or combines material, water treatment changes composition, and cargo transport relocates objects. Identify the material, states, amount and physical conditions; where a conserved quantity is relevant use consistent accounting. The material operand should not be confused with the substrate performing the function: software may coordinate movement of physical material without itself being the cargo. Assessment may also require information, energy, labor or other associated operands.

#### 3.2.2 Energy

**Definition.** The relevant function generates, converts, transfers or stores usable energy or an energy-related quantity.

A generator converts energy from an input resource to electricity, a battery stores recoverable energy, and a transmission network distributes electrical energy. State which form, units, time basis and delivery conditions are significant. Distinguish power (rate of energy transfer) from energy over an interval; energy conversion is not creation from nothing. Benefits, losses and constraints depend on boundaries and efficiency, and energy expenditure may be an input rather than the principal operand of an information service.

#### 3.2.3 Information

**Definition.** The relevant function transforms, senses, stores, communicates or organizes information or knowledge.

A sensor produces a representation of a measured quantity; a processor transforms encoded data; a library indexes records for retrieval. Information can be replicated or transformed without the same accounting semantics as matter. Define representation, meaning, format, source, target and requirements such as integrity and timeliness. A physical signal transports energy while representing information; distinguish these operands rather than assuming the physical medium defines the informational function.

#### 3.2.4 Value/rights/commitments

**Definition.** The relevant function changes, transfers or administers value claims, rights, commitments, obligations or entitlements.

Contracting creates or modifies obligations; a payment system records and transfers value-related claims; a registry maintains recognized rights. The transformation relies on institutional rules, authorized participants and acceptance semantics. Identify the kind of claim, transfer/creation rules, parties, validity and evidence. “Value” here need not mean a universal numerical measure; legal or social rights require their own definitions rather than being treated as conserved material stocks.

#### 3.2.5 Living agents and welfare

**Definition.** The named object of contribution is a living agent, population, or aspect of welfare and viability.

Health delivery seeks changes in health, education in knowledge or capabilities, conservation in population or ecosystem viability. The people or organisms involved can be both recipients and participating agents rather than passive materials. Specify whose condition is affected, the dimensions of welfare or viability, intended and observed outcomes, relevant heterogeneity and consent or rights where applicable. Avoid equating welfare with a single universal numerical objective or assuming all affected groups share the same purpose.

### 3.3 Purpose attribution

Purpose attribution asks how an outcome becomes a named end or valued contribution and who assigns that account. An explicitly specified objective, a recurring de facto role, a contested purpose and a purely descriptive study are distinct. The purpose can be assigned from different viewpoints over time; absence of an assigned purpose is not proof that the system has no function. Evidence of stakeholder intent must not be confused with measured system behavior.

#### 3.3.1 Intended/explicit

**Definition.** A purpose is explicitly attributed through documented mission, design intent, mandate or stakeholder objective.

The stated mission of a water utility may be reliable provision of potable water; a conservation program may explicitly seek habitat preservation. Identify the attributing party, scope, document or testimony, and validity period. A purpose can be unmet, conflicting, or partially implemented. Do not treat stated objectives as observations of performance or as proof of a universal shared goal among users, operators and affected communities.

#### 3.3.2 Emergent/de facto

**Definition.** A recurring contribution or de facto role is recognized even without a centrally specified purpose for the whole.

An informal trading network may facilitate exchange despite lacking a central designer; an ecosystem process may provide water purification through observed mechanisms without human intention. The first example may involve individual intentions while the whole-level contribution is emergent; the second can be described causally. State who attributes the contribution, evidence of the recurring behavior, and conditions under which it occurs. Do not infer that the whole possesses consciousness or an intrinsic goal.

#### 3.3.3 Multiple/contested

**Definition.** Different stakeholders attribute multiple, potentially conflicting purposes to the same system or scoped arrangement.

A reservoir may support water supply, flood mitigation and ecological flows, and different communities may disagree about priorities. Multiple purposes can be complementary or conflicting; contested claims must retain the speakers and relevant contexts. Identify the documented objectives, competing outcomes, authority and any trade-off or negotiation process. Do not average away disagreements or assume performance measures establish whose values should prevail.

#### 3.3.4 No assigned teleological purpose

**Definition.** The analyst deliberately describes the system without assigning an intentional or teleological end; nonassignment is not evidence of no purpose or a default unknown.

A weather system can be analyzed by describing transport of heat and moisture without assuming a purpose for atmospheric circulation. A study may intentionally suspend purpose attribution to investigate physical or causal behavior. Record that stance and distinguish nonassignment from evidence of no possible purpose, insufficient information, a contested account, or an explicitly not-applicable claim. The system may still exhibit useful functions relative to another observer or a broader natural process.

### Classification guidance

Start with a verb–operand pair, actor or perspective where relevant, and evidence of intent or contribution. For a reservoir, 3.1.3 + 3.2.1 describes water storage; 3.3.1 describes the attributed flood-protection mission, and 3.3.3 may capture competing irrigation and ecological purposes. The rated storage and safe release range are capability limits, not taxon labels or proof of actual performance. The formal functional matrix below is illustrative rather than exhaustive.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Input–state–output capability model](#inputstateoutput-capability-model) · [Conservation and resource balance](#conservation-and-resource-balance) · [Conditional statistical capability](#conditional-statistical-capability) · [Several competing objectives](#several-competing-objectives)

### Input–state–output capability model

**Intuition.** A system's function describes what it does, but a capability depends on the starting condition, available resources and environment. A state-based model keeps track of what the system retains from earlier activity as well as what it delivers now.

A function can be specified as an input–state–output mapping under a stated operating domain $\mathcal{D}$:

<a id="axis-03-formula-01"></a>

$$
(x_{t+1},y_t)=F(x_t,u_t,d_t;\theta),\qquad (x_t,u_t,d_t)\in\mathcal{D},
$$

where $u$ is a controlled input, $d$ a disturbance, and $y$ the delivered outcome. A purely descriptive function model need not be dynamically executable; this form is useful when state, inputs, and outputs are measurable.

**How to read it.** $x_t$ is current state, $u_t$ a controlled input, $d_t$ an external disturbance, and $\theta$ model parameters such as capacity. $F$ returns a pair: state at the next step $x_{t+1}$ and output $y_t$ at the current step under the chosen convention. $\mathcal D$ is the domain of admissible combinations of state, input and disturbance; $\in$ means “belongs to.” The time step and output timing must be specified.

**Illustration.** In one hour, a hypothetical storage facility begins with 50 units, receives 10 and dispatches 8. Ignoring other changes, the next inventory is $50+10-8=52$ units; the delivered output is 8 units. Under a lower initial inventory or a blocked dispatch gate, the same requested output may be infeasible.

**Use and limits.** Useful for executable models of function and performance; the form alone specifies no feasible capacity, desired purpose or actual outcome. Validate the state variables, mechanisms and domain before making capability claims.

### Conservation and resource balance

**Intuition.** When a function moves or stores a conserved quantity, every inflow and outflow should be accounted for. A transfer changes the quantities at both ends; it does not create material inside the entire network.

For conserved-resource functions, a network balance provides stronger discipline:

<a id="axis-03-formula-02"></a>

$$
\dot{z}=Bq+r,
$$

where $z$ is a vector of stored quantities, $B$ the signed incidence matrix, $q$ edge flows, and $r$ net generation or consumption within nodes. Unit-consistent modeling is essential: information and social commitments need their own well-defined accounting semantics; physical conservation must not be applied metaphorically.

**How to read it.** $z$ lists stock quantities at nodes; $\dot z$ lists how quickly each changes. $q$ lists signed edge-flow rates, and $B$ is an incidence matrix whose column assigns opposite signs to the source and destination of an internal transfer (under the stated sign convention). Multiplying $Bq$ adds all incoming and outgoing contributions for each node. $r$ supplies local sources, sinks or boundary exchanges, in matching units per time.

**Illustration.** Store A sends 4 litres/minute to store B, and A receives 1 litre/minute from outside. With no other changes, A changes by $-4+1=-3$ litres/minute, B by $+4$, and their combined stock by $+1$. The internal transfer cancels in the total.

**Use and limits.** Balances help verify resource-accounting consistency and identify missing exchanges. They need appropriate control volumes and consistent quantity, units and time convention; processing may consume or generate a tracked quantity. Use separate accounting semantics for nonconserved information or commitments. See [Axis 6](../layer-b-characteristics/06-architecture-and-topology.md) for incidence structure.

### Conditional statistical capability

**Intuition.** “Can deliver at least this output” often means a specified proportion of operations succeed under specified conditions, rather than a guarantee under every imaginable disturbance.

A statistical capability claim should specify an operational envelope and performance criterion:

<a id="axis-03-formula-03"></a>

$$
\Pr\!\left(Q\ge q_{\min}\mid D\in\mathcal{D},\,c\right)\ge 1-\varepsilon,
$$

where $Q$ is a performance measure, $D\in\mathcal{D}$ describes admissible conditions, $c$ a specified configuration, and $\varepsilon$ an agreed exceedance tolerance. This is a **requirement form**; satisfying it requires evidence, an uncertainty model, and a test or analysis plan.

**How to read it.** $Q$ is the actual or modeled performance quantity; $q_{\min}$ the minimum acceptable value in its units. $D$ is the condition variable and $\mathcal D$ its admissible set. The vertical bar means “conditional on” the stated domain and configuration $c$. $\Pr$ is probability; $\varepsilon$ is the allowed probability of falling short, so $1-\varepsilon$ is the required success probability. The condition is a domain-conditioned probability, not a guarantee for each individual condition.

**Illustration.** Suppose a facility is required to deliver at least 8 units/hour with probability 0.95 under its nominated demand and staffing distribution. Here $\varepsilon=0.05$. If 96 of 100 representative trial hours succeed, the observed fraction is 0.96, but finite sampling uncertainty and representativeness still matter; that count does not itself certify compliance.

**Use and limits.** Specify the domain, distribution or scenario sampling, metric, horizon, uncertainty and acceptance evidence. If a claim must hold at each allowed condition, specify a stronger requirement separately. Do not confuse this requirement with observed performance or safety across out-of-domain operations.

### Several competing objectives

**Intuition.** A system may have more than one valued purpose. If one alternative is faster but more costly than another, the mathematics should expose that trade rather than silently choose whose preference matters.

Multiobjective trade-offs can be represented as:

<a id="axis-03-formula-04"></a>

$$
\min_{a\in\mathcal{A}}\;\bigl(J_1(a),J_2(a),\ldots,J_m(a)\bigr)
\quad\text{subject to }g_j(a)\le 0.
$$

This defines a Pareto problem, not a unique scalar optimum. Weighted sums impose value judgments through chosen weights and may fail to recover portions of a nonconvex Pareto frontier.

**How to read it.** $a$ is a candidate alternative from set $\mathcal A$. Each $J_i(a)$ is an objective to minimize under the indicated convention (a maximization can instead be expressed with a negative objective). $m$ counts objectives; $g_j(a)\le 0$ denotes each feasibility constraint. The expression seeks feasible alternatives for which no other feasible alternative is at least as good on all objectives and strictly better on one: Pareto efficiency. It is a partial ordering, not ordinary scalar minimization.

**Illustration.** Compare three feasible routes by (minutes, cost): A=(10,6), B=(12,4), C=(14,7). A and B trade time against cost; C is dominated by either. If a separate constraint requires at most 11 minutes, only A of these three is feasible.

**Use and limits.** The formulation exposes conflicts and eliminates dominated choices under the specified objectives; it cannot establish the legitimate value weights, accepted constraints or distribution of benefits. Record stakeholder judgments and evidence separately. [Axis 12](../layer-c-assessment/12-criticality-and-assurance.md) elaborates assurance constraints.

## Analytical implications and related axes

**Optional functional matrix.** One may form a matrix whose rows are primary processes and whose columns are operands. Cells represent candidate functional classes; a single real system often occupies many cells.

| Process ↓ / Operand → | Matter | Energy | Information | Value |
|---|---|---|---|---|
| Transform | Refinery | Power converter | Computer | Currency conversion mechanism |
| Transport | Freight rail | Power grid | Fiber network | Payment rails |
| Store | Warehouse | Battery | Archive | Deposit account infrastructure |
| Exchange | Commodity market | Energy market | Data exchange | Securities exchange |
| Control | Process controller | Grid frequency control | Network management | Monetary/regulatory policy mechanism |

These are **illustrative analogies**, not a claim that the process/operand pair fully describes the example.

**Analytical implications.** Function classification provides a bridge to functional architecture, requirements allocation, conservation laws, operations research, system dynamics, economic analysis, and stakeholder value models. Multiple purposes may require explicit multiobjective trade studies.

![Function, purpose, capability and performance are separate assertions about a reservoir.](../../img/axes/05-function-purpose-capability.png)

*Figure 5. Functions describe contributions; purposes express valued ends; capability is conditional and performance is evidence about accomplishment.*

An important ontological separation is between **function** (the contribution or transformation performed), **purpose** (an actor's reason for valuing or designing that contribution), **capability** (an ability under defined conditions), and **performance** (observed or predicted degree of accomplishment). A pump can perform liquid transport, a utility can aim to supply potable water, a community can value equitable access, and a specific installation may demonstrably deliver only a limited flow under low voltage. These are related claims, but none is a substitute for the others.

Functions can be expressed at different levels: “provide mobility” decomposes into sense, plan, propel, steer, brake, communicate, and maintain safe separation. The decomposition should relate abstract functions to allocated elements and interfaces without asserting a one-to-one mapping. A subsystem can serve several functions, and one function can require many elements. In natural systems, *function* can describe causal contribution to a larger phenomenon without assuming intentional goals—for example, wetland vegetation retaining nutrients.

**Purpose plurality** changes architecture trades. A regional transit network may be expected to minimize delay, maintain affordability, reduce emissions, and ensure accessibility. Those objectives need not be commensurable, and a “single best design” may not exist without an explicitly negotiated decision rule. Therefore, distinguish *requirements* (constraints or verifiable expectations), *objectives* (properties to improve), and *metrics* (indicators used to assess them).

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** For a flood-control reservoir, distinguish functions (store, release, attenuate flows), purposes (protect downstream communities, maintain water supply, support ecology), capabilities (peak-release or storage bounds under specified inflows), and performance observations. A hydrograph analysis estimates physical outcomes; a stakeholder trade study explains acceptable alternatives.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A useful outcome proves that somebody designed the system for that purpose. | Observed contribution, attributed purpose and documented intent are distinct claims. |
| A specification of capability is a demonstration of performance. | Capability is conditional ability, measured achievement requires evidence, and the requirement is a normative criterion. |
| Multiple objectives imply there is one mathematically best alternative. | A Pareto comparison can expose trade-offs; stakeholder priorities and feasibility constraints are separate choices. |

## Minimum classification record

**Record at minimum:** function verb and operand, beneficiary and attributed purpose, operating conditions, performance measures, allocation to elements, requirements, trade-offs, and evidence of demonstrated capability.

## References

References: \[[R5](../../part-5-references/23-bibliography.md#r5), [R9](../../part-5-references/23-bibliography.md#r9), [R11](../../part-5-references/23-bibliography.md#r11)\].

For functional classification and stock–flow models, see [S5](../../part-5-references/23-bibliography.md#s5) and [S1](../../part-5-references/23-bibliography.md#s1).

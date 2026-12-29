# Axis 7. Boundary, openness, and environmental coupling

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](06-architecture-and-topology.md) · [Next →](08-dynamics-and-behavior.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-7) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-7) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *What lies inside the system, what lies outside, and how strongly do they interact?*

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

**Classification facets:** [7.1 Boundary definition](#71-boundary-definition) · [7.2 Exchange with environment](#72-exchange-with-environment) · [7.3 Coupling/dependence](#73-couplingdependence) · [7.4 Boundary stability](#74-boundary-stability)

## Conceptual introduction

A boundary is the distinction by which we identify the whole under investigation and distinguish it from its surroundings. The word may suggest a wall, but a system need not have a visible enclosure to have a meaningful boundary. A hospital medication service, an ecosystem, and a software service all have boundaries, even though different criteria determine what belongs to each.

Imagine a reservoir supplying a town. If the system of interest is the reservoir alone, rainfall, inflowing streams, downstream demand, and operating instructions are external influences. If the inquiry concerns the entire water supply service, the pipes, treatment works, operators, and some decision processes may become internal. The reservoir itself has not changed; the question and scope have. The system of interest (SoI) is the identified whole whose behavior, organization, or performance is being studied.

**Boundary, environment, interface, exchange, and coupling are related but distinct.** The boundary establishes membership. The environment comprises relevant things outside that boundary. An interface is a location, mechanism, or agreed arrangement through which internal and external entities interact. An exchange is something crossing the boundary, such as water, heat, electrical power, information, money, or a request. Coupling describes how significantly behavior on one side affects behavior on the other. An interface may exist even when no exchange currently occurs, and a large measured flow does not necessarily mean a system is highly dependent on that particular connection.

For a given inquiry, identify (1) what is inside, (2) what is outside yet relevant, (3) what crosses the boundary and through which interfaces, (4) how disturbances and dependencies propagate, and (5) how membership and interfaces change over time. These questions structure the four subdimensions below.

## Scope and distinctions

System boundaries are foundational in systems engineering: engineers define the SoI boundary to allocate responsibility, specify interfaces, and determine what the design must accommodate. In systems science, boundaries may instead be material, jurisdictional, functional, negotiated, or analytically selected. External systems remain relevant to outcomes even where they are outside an investigator's authority. A single referent may need several compatible boundaries, each recorded as a distinct scoped view. This is consistent with [1.1 Formal definition and criteria for systemhood](../../part-1-foundations/01-systemhood.md#11-formal-definition-and-criteria-for-systemhood) and [Rule 2 in the construction principles](../../part-1-foundations/02-taxonomy-construction.md), which require the inquiry and scope to be declared.

Axis 6 describes arrangement, connectivity, and allocation of functions; Axis 7 examines boundary-crossing relationships and dependence. The same topology can support very different degrees of coupling. Axis 5 determines the resolution and time horizon at which exchanges are significant. Axis 10 addresses decision authority and governance, which can shape a boundary but need not coincide with its physical extent.

The Level 2 categories below are distinct aspects, not mutually exclusive system types. In particular, selectivity is compatible with openness, and coupling strength, feedback structure, and dependence asymmetry can coexist. Apply descriptors to a named boundary, operand, interface or relationship, operating regime, and time window as appropriate.

**Cross-axis consistency.** The boundary policy is a property of the scoped view. A sealed process may receive energy and operate under closed-loop temperature regulation; neither label contradicts closure to matter. Describe coupling strength, direction/asymmetry and feedback topology as potentially coexisting properties of a relationship. The ability to reconfigure a boundary (7.4) is not evidence that membership changed during an interval, and changed membership does not automatically change referent identity (11.4). See the [facet contracts for Axis 7](../../part-4-ontology/semantics/facet-contracts.md#axis-7) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-7).

## Classification hierarchy

**Level 1: Boundary and coupling**

### 7.1 Boundary definition

This facet asks what criterion establishes membership in the SoI. Boundary choices are consequential: a narrow definition can make the design task manageable but conceal external dependencies or harms; a broad definition can expose those consequences but include more mechanisms than can be modeled credibly. A boundary does not have to be impermeable, static, or physically tangible. Compare plausible alternative boundaries and document what changes in the analysis. A single system may be described through several boundary criteria; do not force them to coincide.

#### 7.1.1 Physical/material

**Definition.** Membership defined by a physical/material interface, enclosure or specified spatial region.

A physical boundary is defined by a material interface, an enclosure, a spatial perimeter, or another physically specified region. A cell membrane separates intracellular processes from a surrounding medium; the wall of a pressure vessel distinguishes its contents from the environment. A watershed perimeter identifies a region by how surface runoff drains, rather than by an impermeable wall.

Use this descriptor when material or spatial criteria determine what counts as inside. Identify the actual geometry or inclusion rule, relevant interfaces, and whether the boundary moves. A fence may delimit a factory's physical site without defining the entire enterprise or its supply-chain dependencies.

#### 7.1.2 Functional/logical

**Definition.** Membership defined by function, logical interface contract, or process scope rather than necessarily physical location.

A functional or logical boundary distinguishes activities, responsibilities for a transformation, information structures, or components allocated to a defined function. It is defined by what the system does and the interfaces through which that behavior is supplied or invoked, rather than necessarily where its parts are located.

A payment service may consist of software and data hosted on multiple machines, yet have a coherent logical boundary expressed by its service contract. A laboratory testing workflow can be bounded from receipt of a specimen to delivery of a verified result. Classify using the function, input/output contract, included processes, and known dependencies. An interface specification alone does not establish that physical or organizational boundaries coincide with the functional one.

#### 7.1.3 Organizational/jurisdictional

**Definition.** Membership defined by authority, ownership, jurisdiction or responsibility; these criteria may differ.

This boundary distinguishes entities and activities according to authority, ownership, legal jurisdiction, accountability, or responsibility. A municipal water utility may operate pipes crossing several neighborhoods while its authority is limited by licenses, contracts, or administrative jurisdictions. A contractor may maintain equipment inside a factory without belonging to the factory's legal organization.

Use the descriptor when an inclusion rule is institutional or responsibility-based. Record the relevant authority, mandate, and overlapping or disputed responsibilities. Ownership, regulation, and operational control are not interchangeable; the organization drawing a boundary may not control every process that affects it.

#### 7.1.4 Perceptual/analytical

**Definition.** Grouping selected for a named inquiry or model with explicit inclusion/exclusion rationale.

An analytical boundary is selected by an observer to make a particular investigation meaningful. It may group phenomena that do not constitute a single enclosure or formal organization. An urban mobility study might include travelers, transit services, road demand, and traffic signals while treating regional migration as an external influence. A separate study of air quality might include a wider region and different processes.

This descriptor is appropriate when model scope or inquiry relevance determines membership. Record the viewpoint and why omitted mechanisms can be treated externally, aggregated, or neglected. An observer-selected grouping is not proof that a distinct entity exists independently of the inquiry; the analysis must still respect the proposal's systemhood and evidence criteria.

### 7.2 Exchange with environment

Once a boundary is established, ask what crosses it, in which direction, at what rate, through which mechanisms, and during what interval. The exchanged quantity or category is the **operand**. A system can receive energy while retaining its material contents, or permit authorized information while rejecting other requests. The terms open, closed, isolated, and selectively permeable therefore require an explicit operand and scope. This facet concerns the occurrence and conditions of exchange, not the consequences of losing the exchange (which belong to 7.3 and Axis 12).

#### 7.2.1 Open

**Definition.** Exchanges a named relevant operand with the environment; specify boundary, direction and time.

An open system exchanges one or more relevant operands with its environment. A river reach receives and releases water and sediment; an enterprise receives materials, information, payments, and services and delivers products. Such exchanges can be essential to the continued operation of the system.

Classify with direction, operand, boundary, and time window. Openness to heat, for example, says nothing by itself about openness to matter; openness to approved network messages is not equivalent to unrestricted network access. A system may maintain a stable identity despite ongoing exchange of constituents. In thermodynamics, an open system conventionally permits mass transfer across its boundary; the broader taxonomy must state when another meaning is intended.

#### 7.2.2 Closed with respect to a specified flow

**Definition.** Exchange of a specified operand is absent or negligible within the stated interval and tolerance; other exchanges may occur.

Closure means that exchange of a named operand is absent, or negligible for the stated analytical tolerance and interval. A sealed vessel can be modeled as closed with respect to matter while heat crosses the vessel wall. A computational sandbox can be closed to outbound network traffic under an enforced policy while still exchanging electricity and heat.

Specify the category, tolerance, duration, and evidence. In conventional thermodynamics, a closed system permits energy transfer but not mass exchange. In other domains, closure is operand-specific and often approximate. A closed boundary does not imply internal equilibrium, lack of internal interaction, or absence of all environmental influence.

#### 7.2.3 Approximately isolated

**Definition.** All named relevant exchanges negligible during a stated interval under a justified approximation.

Approximate isolation is a modeling judgment that all named, relevant exchanges are sufficiently small over a specified interval that neglecting them does not materially alter the conclusions. For a short thermal experiment, a well-insulated and sealed container may be treated as isolated relative to permitted heat and mass error. Over longer periods, small heat leakage can accumulate and invalidate that approximation.

An ideal thermodynamically isolated system exchanges neither matter nor energy. In practical applications, specify the set of operands, interval, estimates of residual exchange, and sensitivity of the conclusion to those residuals. Do not infer isolation because one interface is sealed, or because a measurement of exchange was unavailable. An isolated idealization is distinct from an observed absence of interaction.

#### 7.2.4 Selectively permeable

**Definition.** Boundary permits selected operands, directions or conditions of exchange while restricting others.

Selective permeability means the boundary permits some kinds, directions, conditions, or instances of exchange while restricting others. A biological membrane permits particular substances to cross through transport mechanisms. A software gateway may admit authenticated requests under policy and reject other traffic; a filter may allow fluid to pass while retaining particles above a specified size.

State the selection mechanism and the operative limits (for example, size, authorization, direction, rate, or pressure). Selective permeability can coexist with openness and closure relative to different operands. It is not a claim that all unwanted exchanges are prevented: leakage, failure, or policy violations may make observed behavior differ from the intended boundary contract.

![Open, closed and isolated thermodynamic systems compared by matter and energy exchange.](../../img/axes/08-boundary-exchanges.png)

*Figure 8. Thermodynamic meanings are specific to matter and energy. Other exchange operands and the boundary and horizon require separate specification.*

**Terminology caution.** Thermodynamic *closed* conventionally means no matter crosses a system boundary, while energy may cross; *isolated* means neither matter nor energy is exchanged. In general systems discourse, “closed” is sometimes used more loosely. **Specify the exchanged quantity and time window** before making the claim; where a balance law is used, also specify the conservation or accounting assumptions.

### 7.3 Coupling/dependence

Coupling concerns how a change in one system or constituent influences another. A **perturbation** is a change from an operating condition (a demand surge, sensor error, component outage, or delayed message). Propagation describes how the effects of that change reach other constituents, potentially across a system boundary. Buffering, redundancy, independent capacity, and replacement options can limit propagation. The presence or magnitude of an exchange alone is insufficient to determine dependence: a small indispensable signal may matter more than a large substitutable resource flow.

The existing four descriptors answer different questions. Weak/strong coupling addresses effect strength and localization on a relevant timescale; feedback addresses whether influence forms a loop; asymmetry compares the consequences experienced by the two sides. They need not be mutually exclusive. There is no universal cutoff for weak versus strong coupling; choose an outcome, a disturbance range, a timescale, and a criterion relevant to the inquiry.

#### 7.3.1 Weak/loose coupling

**Definition.** A specified disturbance produces limited or buffered effects on the other side in the stated regime.

Weak coupling means that a specified change on one side produces relatively limited effects on the other, or that resources, interfaces, or control arrangements provide sufficient buffers to preserve partial independence. Two software services connected by a durable message queue may continue operating during a short interruption of the other service. Facilities with independent inventory may absorb a brief supplier delay without interrupting production.

Weak coupling does not mean that a connection is absent. A buffer may only postpone failure, and dependence may become strong over a longer period. Support the label with response measurements, outage tests, interface timing, or reasoned evidence about buffering and substitutability. State which disturbance was considered and what degree of effect counted as limited.

#### 7.3.2 Strong/tight coupling

**Definition.** Substantial influence or dependence for a named variable, direction, perturbation and regime, often with rapid propagation and limited buffering; not inferred from interface design alone.

Strong coupling means that the behavior of one side is substantially affected by the other in the specified regime. Rapid propagation with little buffering is a common instance, such as a tightly synchronized production line whose upstream stoppage quickly halts downstream production. Interconnected electrical networks can require coordinated responses to changes in generation and demand.

Strong coupling can also manifest through delayed but consequential dependence; the term is not restricted to instantaneous interactions. It can support coordination and efficient shared resource use, while introducing vulnerability to cascades. Identify the sensitive variable, response magnitude and timing, constraints on independent operation, and evidence from perturbations or model-based scenarios. Do not assume high message volume or a densely connected diagram establishes tight coupling.

#### 7.3.3 Feedback-coupled

**Definition.** Interaction forms a causal loop in which influence eventually returns; strength is a separate characteristic.

Feedback coupling exists when an influence on another part of the system eventually returns to affect the original variable, subsystem, or decision process. A tank's water level affects a level-sensor signal, which changes inlet-valve operation, which in turn changes the water level. Such loops can cross a system boundary: a utility's charges influence user demand, and measured demand may influence subsequent charges.

A loop may oppose a deviation (balancing or negative feedback), reinforce it (reinforcing or positive feedback), or create oscillatory behavior through delays and interactions. The sign of a loop alone does not establish stability. Trace a plausible directed mechanism around the loop and record the delay, expected effect, and supporting evidence. Feedback describes the structure of influence, not necessarily its strength; a weakly coupled loop is possible.

#### 7.3.4 Asymmetric dependence

**Definition.** Disruption or loss of interaction has unequal consequences for different participants under the same scenario.

Dependence is asymmetric when the consequences of disruption or withdrawal differ substantially between participants. A manufacturer may be highly dependent on a specialized supplier for a particular component, whereas the supplier has many other customers and can absorb the loss of that buyer. Both parties can influence one another, but the practical consequences of losing the relationship are unequal.

State the capability or outcome threatened, the disruption scenario, available alternative paths or suppliers, and recovery horizon for each side. One-way flow does not automatically establish asymmetric dependence, and bidirectional exchange need not be symmetric. Asymmetry can arise from constraints, substitutability, resource concentration, or authority even when measured flows are similar.

![Three independent questions about coupling: response magnitude and buffering, a feedback loop, and unequal consequences of loss.](../../img/axes/07-coupling-distinctions.png)

*Pilot Figure 7-A. Coupling strength, feedback structure, and dependence asymmetry are different characteristics of a relationship. The schematic arrows are qualitative, not measured causal effects.*

### 7.4 Boundary stability

Boundaries can be fixed for an inquiry or change through operating choices, design, membership turnover, and evolving social practices. This facet asks whether the membership criterion and actual included constituents/interfaces remain adequate over the period being examined. It differs from dynamical stability in Axis 8, which concerns state trajectories or perturbation responses, and from lifecycle/identity continuity in Axis 11, which concerns how a system changes while retaining or changing identity.

#### 7.4.1 Stable

**Definition.** Membership criterion and principal interfaces remain sufficiently constant during the inquiry; state may change.

A stable boundary is one for which the membership criterion, constitution, and principal interfaces remain sufficiently constant for the inquiry. A laboratory instrument may have a fixed set of sensor ports and internal components over a test. An institution may have a stable charter while replacing individual employees; depending on the chosen resolution, roles rather than named people define membership.

Record the reference configuration, interval, and allowed variation. A stable boundary does not imply a constant state or steady operation. Water can flow through a stable reservoir boundary; its level can vary substantially. If a change alters which exchanges or responsibilities count, reassess the classification.

#### 7.4.2 Reconfigurable

**Definition.** Constituents, roles or interfaces can change through an identifiable policy, design or admission mechanism; this capacity does not prove membership actually changed.

A reconfigurable boundary can change its constituents, roles, or interfaces through identifiable mechanisms. A distributed computing platform may add or remove nodes in response to demand; a logistics network may substitute transport providers through contracts. A configuration policy, admission rule, or planned transition describes how the change is permitted or implemented.

Document the available configurations, triggers and constraints, responsible authority, and effects on dependencies. A change in operating mode alone is not boundary reconfiguration if the membership and interfaces remain unchanged. Distinguish permitted reconfiguration from an observed instance and from a change of referent identity.

#### 7.4.3 Emergent/negotiated

**Definition.** Membership or responsibility evolves through interaction, collective interpretation, bargaining or changing norms.

An emergent or negotiated boundary develops through interactions, collective interpretation, bargaining, or changing norms rather than following only a fixed predefined membership rule. Participation in a loosely organized research community can evolve as contributors, platforms, and expectations change. Regional service partnerships may negotiate who assumes which responsibilities as new needs arise.

Describe which actors participate, how membership or responsibilities become recognized, when alternative boundary accounts coexist, and what evidence supports each view. Negotiated does not mean arbitrary or unenforceable, and emergent does not mean unforeseeable in every respect. Record disputed viewpoints separately rather than coding one interpretation as settled fact.

### Classification guidance

| Facet | What is classified? | Necessary qualification |
|---|---|---|
| 7.1 | Criterion of membership | Inquiry, included/excluded entities, perspective |
| 7.2 | Exchange with the surroundings | Operand, direction, horizon, approximation tolerance |
| 7.3 | Influence structure or dependence | Disturbance, outcome, comparison, regime |
| 7.4 | Boundary persistence or change mechanism | Valid interval, configuration, inclusion rules |

For example, a reservoir can simultaneously have a physical and analytical boundary, be open to water, be selectively permeable at a screened intake, exhibit feedback coupling with its controller, and retain a stable physical boundary while water level varies. Different operand scopes or viewpoints may justify seemingly opposing labels. Within the same operand, boundary, time, and tolerance, do not assert mutually inconsistent factual exchange claims.

## Mathematical foundations

The formalisms below concern defined stocks and exchanges, network interfaces, and a descriptive cross-boundary interaction ratio. They are alternative or complementary analytical representations; none alone defines systemhood, demonstrates a causal dependency, or supplies a universal boundary classifier.

### Discrete interfaces: stock and flow balance

A **stock** is the amount of a specified quantity currently contained inside the system. A **flow** is the amount crossing an interface per unit time. The ordinary-language principle of a stock balance is that the stock increases when additions exceed removals and decreases when removals exceed additions. An internal process can also produce or consume a tracked quantity (such as a chemical species); for a strictly conserved total quantity, internal net creation must be zero if all relevant internal processes are accounted for.

For a conserved or appropriately accounted stock, retain the balance law:

<a id="axis-07-formula-01"></a>

$$
\frac{dM}{dt}=\sum_i \dot{m}_{i,\mathrm{in}}-\sum_j \dot{m}_{j,\mathrm{out}}+r_M
$$

| Symbol | Interpretation |
|---|---|
| $M$ | Amount of the tracked quantity inside the declared boundary |
| $dM/dt$ | Rate of change of that amount |
| $\dot{m}_{i,\mathrm{in}}$, $\dot{m}_{j,\mathrm{out}}$ | Rates through the respective incoming and outgoing interfaces |
| $\sum_i$, $\sum_j$ | Add the contributions of all relevant incoming or outgoing interfaces |
| $r_M$ | Net internal generation or consumption rate of the tracked quantity |

**Read it aloud:** the rate of accumulation inside the system equals total inflow minus total outflow plus net internal generation or consumption, using the same units throughout.

**Worked example.** A reservoir receives 80 liters/minute through an inlet and loses 50 liters/minute through an outlet, with no other sources or losses. The net rate is +30 liters/minute. If these rates persist for ten minutes and capacity is not reached, stored water increases by 300 liters. At equal flows the stock is constant even if water continually crosses both interfaces; zero accumulation is not evidence of closure.

**Use and limits.** This bookkeeping model supports estimates of accumulation, depletion, throughput, equilibration, and overlooked exchanges. The operands and units must be compatible. Do not add liters of water to kilowatt-hours of energy or treat every social influence as a conserved physical flow. For an actual reservoir, precipitation, seepage and evaporation may need separate accounting. Observing a mass imbalance may reveal missing data or an omitted pathway; it does not by itself establish the cause.

### Distributed interfaces: flux across a surface

In the preceding example, inflows and outflows could be listed as discrete pipes. A lake exchanging heat over its entire exposed surface or a membrane exchanging substances across its area requires a distributed description. Rather than counting individual pipes, the analyst adds the local contributions from all small pieces of the boundary.

For a defined region $\Omega$ and boundary $\partial\Omega$, the existing general balance law is:

<a id="axis-07-formula-02"></a>

$$
\frac{dM}{dt}=\int_{\partial\Omega}\!\phi_{\mathrm{in}}\,dA
-\int_{\partial\Omega}\!\phi_{\mathrm{out}}\,dA+R_{\Omega},
$$

Here $\Omega$ is the region under study and $\partial\Omega$ its boundary. The quantities $\phi_{\mathrm{in}}$ and $\phi_{\mathrm{out}}$ are suitably defined inward and outward flux densities (amount per unit area per unit time). The infinitesimal $dA$ represents a small area element; integration adds the contributions of the entire surface, including spatial differences in flux. $R_{\Omega}$ is the net internal rate of generation or consumption over the region.

**Read it aloud:** add the incoming flux over the whole boundary, subtract the outgoing flux over the whole boundary, and include the net internal source or sink. The result is the rate at which the stock changes inside.

**Worked example.** A fixed membrane patch of 2 square meters admits a substance at a uniform inward flux of 3 grams per square meter per minute and releases none. Its inward contribution is 6 grams/minute. A second 1-square-meter patch releases that substance at 2 grams per square meter per minute; the net contribution across these two patches is then 4 grams/minute, assuming other patches have negligible flux. The integral generalizes this addition to nonuniform fluxes over continuous surfaces.

**Use and limits.** Specify a physically meaningful stock, consistent units and orientation, and a well-defined boundary. The expression assumes incoming/outgoing fluxes are defined consistently over that boundary. If the boundary moves, its motion must enter the flux calculation, for example through velocity relative to the moving surface; a fixed-control-volume balance cannot be used unchanged. Do not confuse flux density with the total flow after integrating over area. In ordinary classical mass accounting the total mass of a reacting mixture is conserved internally, even though a particular chemical species can be generated or consumed. A source term must therefore name the quantity being balanced.

### Network interfaces: the edge cut

A network is often represented as a graph of nodes (entities) connected by edges (relationships). For a chosen grouping, some nodes are internal and others external. The crossing edges are useful candidates for defining interfaces and investigating dependencies. The boundary is represented by a set membership rule, not necessarily a physical surface.

For internal nodes $V_S$ and external nodes $V_E$, retain the edge cut:

<a id="axis-07-formula-03"></a>

$$
\delta(V_S)=\{(i,j)\in E:\ i\in V_S,\ j\in V_E\ \text{or vice versa}\}.
$$

The expression denotes the set of edges $(i,j)$ in $E$ for which exactly one endpoint lies within the system and the other lies in its environment, under the declared internal/external node partition. The notation $\delta(V_S)$ names this crossing set; the condition after the colon specifies which edges qualify.

**Worked example.** Suppose a water service study includes a pump, filter, and storage tank. A pipe from the pump to the filter is internal. An electricity connection from an external grid to the pump and a water connection from the tank to an external user are crossing edges; both belong to the edge cut. If the study boundary expands to include the users, the user connection may become internal without changing the physical pipes.

**Use and limits.** An edge cut assists interface inventory, exposure assessment, network partitioning, and boundary sensitivity analysis. Specify whether edges are directed or undirected and how distinct edge types are represented; for an undirected graph count each edge once. Crossing edges are candidate interfaces, not proof of active exchange or causation. Important unrecorded dependencies may be absent from the graph.

### Descriptive cross-boundary interaction ratio

The edge cut identifies the existence of interfaces, but it does not describe the share of modeled interaction associated with those interfaces. If edges can be assigned a common, defensible nonnegative weight, compare the sum of crossing-edge weights with the sum of all internal and crossing-edge weights.

A contextual coupling ratio is:

<a id="axis-07-formula-04"></a>

$$
\kappa=\frac{\sum_{(i,j)\in\delta(V_S)}w_{ij}}
{\sum_{(i,j)\in E_S\cup\delta(V_S)}w_{ij}},
$$

Here $E_S$ is the set of internal edges (both endpoints inside), $\delta(V_S)$ is the crossing-edge set, and $w_{ij}$ is the chosen nonnegative weight for an edge (for example, average transfer volume over the same interval). The numerator sums crossing interactions; the denominator sums internal plus crossing interactions of the same measure. With a nonzero denominator and disjoint edge sets, $\kappa$ lies between zero and one.

**Read it aloud:** of all the weighted internal and cross-boundary interactions counted for this scope, what fraction crosses the boundary?

**Worked example.** Suppose internal water transfers have total recorded weight 60 liters/minute and cross-boundary transfers total 40 liters/minute, counting each defined flow once. The ratio is $40/(60+40)=0.4$. If the boundary or represented transfers change, the ratio may change even with unchanged physical behavior. Such internal transfers may be counted more than once along successive links by design; the ratio is a network accounting statistic, not a physical stock balance.

**Use and limits.** This is a descriptive statistic that can highlight relative cross-boundary interaction for a common weight definition. It is not an invariant measure of causal coupling strength: a low-volume control signal may be indispensable and a high-volume supply may be readily replaceable. Do not add energy weights to information weights without a defensible common measure. Weight selection, counting convention, time averaging, and the direction of interaction all matter. Evidence of perturbation response, delay, buffering, and alternatives is still needed to classify 7.3 strength or dependence.

## Analytical implications and related axes

| Question | Candidate approach | Related axis |
|---|---|---|
| What roles, assets, and dependencies are inside or outside? | Context diagram, scope alternatives, stakeholder/boundary critique | [Axis 4](../layer-a-identity/04-engineering-context.md), [Axis 5](05-scale-and-aggregation.md) |
| Which entities exchange what, through which interfaces? | Interface inventory; material/energy accounting; edge cuts | [Axis 6](06-architecture-and-topology.md) |
| How do disturbances cross the boundary? | Dependency maps, time-domain perturbation tests, cascade and buffer analysis | [Axis 8](08-dynamics-and-behavior.md), [Axis 9](09-complexity-and-emergence.md) |
| Who can define or modify the interface and who bears excluded effects? | Authority mapping, scenario analysis, stakeholder inquiry | [Axis 10](10-control-and-governance.md), [Axis 12](../layer-c-assessment/12-criticality-and-assurance.md) |
| Can the exchanges and dependencies be evidenced? | Measurement design, sensitivity tests, comparison of plausible boundary models | [Axis 13](../layer-c-assessment/13-observability-and-uncertainty.md) |

Boundary critique should explicitly test externalities (effects on actors or environments outside the SoI) and endogenous responses (influences represented as internal processes whose behavior changes in response to the system). If adding vehicles to a road alters travel demand, a demand model endogenous to the traffic study may be more appropriate than fixed external demand. Where affected populations cannot control the boundary, document who chose it and whose interests or harms were excluded. Tight coupling suggests attention to cascades, buffer capacity, coordinated control, and common-cause failure; it is not intrinsically undesirable.

## Worked classifications

### Case: medication delivery as a sociotechnical service

A narrow boundary around a dispensing machine excludes prescribing, patient identification, clinical policy, and pharmacy supply. For an end-to-end safety inquiry, consider widening the boundary to include prescribing, dispensing, administration, and handoffs while identifying responsible interface parties that remain outside the SoI. The following is a hypothetical classification, not a finding about a specific hospital.

| Facet | Candidate classification in this inquiry | Evidence or qualification |
|---|---|---|
| 7.1 | 7.1.2 functional/logical; 7.1.3 organizational/jurisdictional | Define the medication episode, handoff contracts, departmental and external responsibilities |
| 7.2 | 7.2.1 open; 7.2.4 selectively permeable | Medicines and information cross defined interfaces; authorization and identity checks regulate selected transfers |
| 7.3 | 7.3.2 strong/tight for time-critical handoffs; 7.3.3 feedback where administration results modify orders | Demonstrate timing, alternative capacity, actual causal loop and failure propagation; do not infer from a diagram alone |
| 7.4 | 7.4.1 stable over a defined routine episode; 7.4.2 reconfigurable where staffing or routing policies change constituent roles | Distinguish the episode scope from a longer configuration horizon |

The consequence of choosing the end-to-end boundary is that some risks previously treated as external assumptions become internal design or coordination problems, while external suppliers and authorities remain dependencies to manage. The classification should be recorded for the chosen view, not generalized to every hospital activity.

### Case: a managed reservoir

The physical boundary may follow a fixed control volume for water accounting while a resource-management inquiry uses the watershed and an institutional inquiry follows the utility's authority. Water exchange is open; some solid material is selectively retained by screens. A level-control loop introduces feedback coupling. An external electricity supplier may be an asymmetric dependency if loss of supply disables pumping and the supplier can readily absorb the customer's loss. The statements require the named interface, time horizon, and outage evidence. The physical boundary can remain stable while institutional arrangements are negotiated.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A system boundary must be a physical wall. | Functional, jurisdictional and analytical inclusion rules can define a boundary. |
| Closed means nothing can influence the system. | Closure must name an operand; internal dynamics and other exchanges may remain. |
| A constant stock proves there is no exchange. | Inflow and outflow can balance at a nonzero throughput. |
| Isolation is a permanent property. | Approximate isolation depends on relevant operands, time, and tolerated error. |
| A large proportion of crossing-edge weight establishes strong dependence. | Dependence requires consequence, dynamics, and alternative-path evidence. |
| Weak, strong, feedback and asymmetric are four exclusive types. | Strength, loop structure and direction of dependence can coexist. |
| Boundary stability implies dynamical stability. | Membership/interface persistence and perturbation response are different questions. |

## Minimum classification record

For a qualified Axis 7 assertion, record:

- System referent and scoped view; purpose of analysis and alternatives considered.
- Membership criterion and owner/authority, included and excluded entities, configuration and valid time.
- Interfaces and operands, directions, units and rates or qualitative evidence, applicable tolerances.
- Coupling or dependence subject/object, disturbance or loss scenario, affected outcome, response timing, relevant buffering and alternatives.
- Boundary-change rule, trigger, responsible actor (if applicable), observed versus permitted change.
- Evidence, uncertainty, applicability, analyst, and review status; record unresolved or contested claims separately.

This record follows the shared assertion contract.

## References

Relevant sources: [R3](../../part-5-references/23-bibliography.md#r3) (system context and boundary), [R6](../../part-5-references/23-bibliography.md#r6) (boundary), [R9](../../part-5-references/23-bibliography.md#r9) (systems engineering), [R14](../../part-5-references/23-bibliography.md#r14) (soft systems and boundary perspectives). Examples and numerical values are illustrative.

For stock–flow models and fluid continuity, see [S1](../../part-5-references/23-bibliography.md#s1) and [S2](../../part-5-references/23-bibliography.md#s2).

# 19. Ontological relations, distinctions, and a machine-readable systems knowledge model

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part IV](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [← Previous](18-browsing-hierarchy.md) · [Next →](20-candidate-dimensions.md)

---

**On this page**

- [19.1 What the ontology must represent: entities, kinds, roles, and assertions](#191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions)
- [19.2 Key ontological distinctions and category errors](#192-key-ontological-distinctions-and-category-errors)
- [19.3 A richer relation vocabulary, grouped by semantic family](#193-a-richer-relation-vocabulary-grouped-by-semantic-family)
  - [A. Type systems, vocabulary, and identity](#a-type-systems-vocabulary-and-identity)
  - [B. Constitution, aggregation, membership, and space](#b-constitution-aggregation-membership-and-space)
  - [C. Interaction, interface, flows, and coupling](#c-interaction-interface-flows-and-coupling)
  - [D. Function, capability, behavior, and allocation](#d-function-capability-behavior-and-allocation)
  - [E. Institutions, authority, agency, and rights](#e-institutions-authority-agency-and-rights)
  - [F. Dependencies, mechanisms, and causality](#f-dependencies-mechanisms-and-causality)
  - [G. Models, semantics, provenance, and lifecycle](#g-models-semantics-provenance-and-lifecycle)
  - [H. Requirements, risks, and assurance traceability](#h-requirements-risks-and-assurance-traceability)
- [19.4 Relation properties and legitimate inference](#194-relation-properties-and-legitimate-inference)
- [19.5 Relations that are naturally n-ary](#195-relations-that-are-naturally-n-ary)
- [19.6 Boundaries, time, identity, and competing viewpoints](#196-boundaries-time-identity-and-competing-viewpoints)
- [19.7 Formalize uncertainty, truth status, and provenance separately](#197-formalize-uncertainty-truth-status-and-provenance-separately)
- [19.8 How classification assertions connect to the 13 axes](#198-how-classification-assertions-connect-to-the-13-axes)
- [19.9 YAML implementation contract: structure and field semantics](#199-yaml-implementation-contract-structure-and-field-semantics)
- [19.10 Validation strategy: syntax, structure, semantics, and assurance](#1910-validation-strategy-syntax-structure-semantics-and-assurance)
- [19.11 Competency questions: what the ontology should let us answer](#1911-competency-questions-what-the-ontology-should-let-us-answer)
- [19.12 Alignment with established modeling and knowledge standards](#1912-alignment-with-established-modeling-and-knowledge-standards)

The 13 axes classify systems; an **ontology** additionally describes what kinds of things exist *in the model*, how those things relate, and which inferences are permitted. This difference is fundamental. Two systems may both be sociotechnical, distributed, dynamic, and mission-critical while having radically different constituent relationships, contractual responsibilities, control loops, hazards, and dependencies. The graph of relationships gives a classification its explanatory and engineering value.

This section supplies an **proposed ontology profile** suitable for adaptation to systems-science studies, systems analysis, architecture repositories, and MBSE. It is **not** an official INCOSE/ISO/OMG ontology or an exact serialization of SysML v2. It intentionally distinguishes *ontological claims about a referent* from *analytical assumptions, classifications, requirements, and evidence-backed judgments*. Formal alignments with SysML v2, OWL, SKOS, PROV-O, and SHACL would require additional mappings, not simply changing file extensions \[[R17](../part-5-references/23-bibliography.md#r17)–[R22](../part-5-references/23-bibliography.md#r22)\].

**Master relationship table.** The table begins with foundational system relations, followed by a broader set of typed relations. It is intentionally written in ordinary systems-engineering language: the first column gives a human-readable relation; [Section 19.3](#193-a-richer-relation-vocabulary-grouped-by-semantic-family) specifies the more precise candidate predicate names, operand types, and inference caveats. None of these labels is automatically a normative OWL/SysML property. The table is a reference catalog, not a claim that every edge belongs in every model.

| Relationship | Meaning | Example | Common modeling mistake |
|---|---|---|---|
| **is-a** | Subtype or specialization | A lithium-ion battery is a type of electrochemical energy-storage system | Treating “part of” as “is-a” |
| **part-of** | Scoped compositional relation; use a distinct membership predicate for group membership | A flight-control computer is part of an aircraft avionics architecture | Assuming a part inherits all whole-system properties |
| **interacts-with** | Exchanges or constraints across an interface | Aircraft receives pilot commands | Omitting direction, medium, or conditions |
| **performs** | Function/behavior realization | A pump performs fluid transport | Assuming a function is necessarily intentional |
| **has-property** | Characteristic of an entity under a condition | Grid segment is weakly coupled in a specified model | Treating context-dependent descriptors as universal |
| **controlled-by** | Technical regulation or control channel; distinguish operational command | Actuator controlled by flight controller | Confusing command with legal governance |
| **governed-by** | Authority/rule relation | Utility regulated by public authority | Conflating governance with technical feedback |
| **constrains** | Limits behavior or design choices | Emissions regulation constrains plant operation | Assuming every constraint is a component |
| **provides-capability-to** | Enables another system or actor | Cloud platform provides data processing to hospital | Confusing service with product ownership |
| **models** / **represented-by** | Model–referent correspondence | Simulation represents a watershed | Assuming a model shares the substrate of its referent |
| **depends-on** | A directed operational or informational dependency | Hospital depends on regional power supply | Assuming dependence implies ownership |
| **evolves-into** | Historically successive system state or identity | Legacy network evolves into federated network | Treating all lifecycle versions as identical |
| **instance-of** *(typing)* | Individual instantiates a class, distinct from a subclass relation | The operating aircraft N123 is an instance of Aircraft | Using a particular asset as if it were a subclass |
| **classified-as** *(typing)* | A contextual assertion assigns one or more taxonomy facets | A response network is classified as federated for one study | Making a provisional label into a timeless intrinsic type |
| **has-role-in** *(typing)* | An entity fills a context-dependent role | The hospital is an emergency shelter in one scenario | Equating a temporary role with a permanent species of entity |
| **broader-concept-than** *(typing)* | A vocabulary concept is more general for navigation | Energy storage is broader than battery in a controlled vocabulary | Equating SKOS broader with logical subclass inheritance |
| **equivalent-concept-to** *(typing)* | Two concepts have matching meanings in a specified vocabulary context | Two taxonomies align their equipment failure concepts | Assuming similarly worded terms are exactly equivalent |
| **maps-approximately-to** *(typing)* | Concepts across schemes correspond only partially | One agency’s incident class approximately maps to another’s | Inferring exact equivalence or interchangeable data constraints |
| **same-referent-as** *(typing)* | Two identifiers pick out the same individual under stated identity rules | Two asset databases identify the same pump P-103 | Merging similar but distinct assets without evidence |
| **distinct-from** *(typing)* | Two referenced individuals are asserted not to be identical | Backup pump P-104 is distinct from duty pump P-103 | Interpreting different names as proof of different identities |
| **has-part** *(composition)* | Whole has a declared compositional part; inverse of scoped part-of | An engine assembly has a fuel pump | Inferring that stored spare parts are installed components |
| **structural-part-of** *(composition)* | Entity is integrated into a defined physical or logical composition | Power module is part of a specified controller configuration | Confusing membership, location, and composition |
| **functional-subsystem-of** *(composition)* | System is decomposed by functional responsibility within a viewpoint | Fault detection is a functional subsystem of plant monitoring | Assuming one-to-one correspondence with hardware assemblies |
| **constituent-system-of** *(composition)* | A system participates in a SoS while retaining justified independence | Agency dispatch system is a constituent of a regional response SoS | Treating constituent systems as ordinary controlled components |
| **member-of** *(composition)* | Actor or item belongs to a group or collection | A fire department belongs to a mutual-aid consortium | Treating organizational membership as physical parthood |
| **participates-in** *(composition)* | An actor or system takes part in a process or event | A nurse participates in a medication handoff | Making event participation a permanent part-whole relation |
| **contained-in** *(composition)* | Entity falls within a spatial, logical, or procedural container | Spare battery is contained in a storage cabinet | Inferring installation, ownership, or parthood from containment |
| **located-in** *(composition)* | Entity occupies a place or region at a given time | Mobile generator is located at hospital site B | Ignoring movement and observation timestamps |
| **assembled-into** *(composition)* | Part is incorporated through an assembly/configuration activity | Replacement actuator is assembled into a flight-control unit | Treating a future work order as completed integration |
| **shares-resource-with** *(composition)* | Systems access a common resource or capacity pool | Two wards share a backup generator | Assuming resource sharing means direct exchange or equal priority |
| **connects-to** *(interaction)* | Physical or logical connectivity exists, without proven transfer | Router A connects to switch B over fiber | Assuming traffic actually flows or that direction is known |
| **has-interface** *(interaction)* | Element possesses a specified interaction surface or contract | Flight computer has a command bus interface | Confusing an interface definition with observed interoperability |
| **interfaces-with** *(interaction)* | Two systems interact via identified interfaces | Ambulance dispatch interfaces with hospital bed management | Omitting protocol, owner, version, and interface constraints |
| **exchanges-with** *(interaction)* | Systems transfer material, energy, information, or value | Grid operator exchanges telemetry with a control center | Collapsing bidirectional flows into a directionless connection |
| **transmits-to** *(interaction)* | A source sends a named operand to a target | Sensor transmits pressure samples to controller | Leaving message type, rate, latency, or loss unqualified |
| **receives-from** *(interaction)* | Target receives a named operand from source | Controller receives temperature measurements from sensor | Assuming that receipt guarantees correctness or acceptance |
| **senses** *(interaction)* | Agent or sensor is capable of detecting a property | Radar senses target range in its operating domain | Equating sensing capability with a valid observation |
| **actuates** *(interaction)* | Component commands or effects a change in a target state | Valve actuator changes valve opening | Confusing issued command with achieved physical effect |
| **coupled-to** *(interaction)* | Components or systems influence one another through a mechanism | Turbine shaft is mechanically coupled to generator | Omitting mechanism, direction, strength, or operating regime |
| **feeds-back-to** *(interaction)* | An output affects an upstream control decision or input | Measured speed feeds back to motor controller | Calling any cyclic information path stabilizing feedback |
| **realizes-behavior** *(function)* | An entity actually exhibits a behavior or process | Pump realizes a transfer process under nominal operation | Conflating observed behavior with intended function |
| **enables** *(function)* | Entity or function makes a capability possible under conditions | Backup radio enables fallback dispatch | Treating enabling contribution as sufficient on its own |
| **provides-capability** *(function)* | System offers an ability under specified conditions | Cloud platform provides resilient data processing | Confusing potential ability with achieved service-level performance |
| **allocated-to** *(function)* | Responsibility for function or requirement is assigned to an element | Flight stabilization is allocated to the control computer | Assuming allocated responsibility proves implementation |
| **implemented-by** *(function)* | A design or specification is realized by an implementation | Logical interface is implemented by a deployed gateway | Assuming deployed configuration matches design baseline |
| **requires-input** *(function)* | A function needs a specified resource or signal | Dose-calculation function requires current patient weight | Treating optional input as universally necessary |
| **produces-output** *(function)* | Execution yields a specified result or operand | Weather model produces a precipitation forecast | Confusing expected output with a correct observed result |
| **contributes-to** *(function)* | A function or component advances an objective partially | Battery buffer contributes to service continuity | Interpreting partial contribution as proof of goal satisfaction |
| **has-operating-mode** *(function)* | System supports a named operational mode | Grid controller has islanded operation mode | Equating available mode with current state or permitted use |
| **owned-by** *(governance)* | Legal or contractual title attaches to an actor | Utility owns the substation transformer | Inferring that the owner operates or commands the asset |
| **operated-by** *(governance)* | Actor runs or maintains a system during a period | Vendor operates a managed cloud service | Assuming operator holds regulatory authority or asset ownership |
| **commanded-by** *(governance)* | Operational instructions originate from a command authority | Response unit commanded by incident commander | Confusing command hierarchy with technical feedback loops |
| **regulated-by** *(governance)* | External actor has oversight under applicable rules | Utility is regulated by an energy commission | Assuming regulator can directly actuate infrastructure |
| **responsible-for** *(governance)* | Actor carries an explicitly scoped obligation or accountability | Hospital IT is responsible for backup restoration | Assuming responsibility implies requisite decision rights |
| **authorized-to** *(governance)* | Actor has permission to perform an action | Operator authorized to isolate a feeder | Inferring competence, obligation, or successful execution from permission |
| **delegates-to** *(governance)* | Actor passes defined authority or task to another | Incident command delegates dispatch to zone coordinator | Treating delegation as unlimited or permanent transfer |
| **has-stake-in** *(governance)* | Stakeholder is affected by or interested in an outcome | Patients have a stake in emergency-system availability | Mistaking stakeholder interest for ownership or control |
| **affects** *(causal)* | Source influences a target without asserting a proven mechanism | Storm conditions affect regional demand patterns | Treating broad influence as experimentally identified causation |
| **causes** *(causal)* | An event or mechanism produces an effect under defended assumptions | Loss of cooling causes an overheating event in a test | Inferring causality from correlation alone |
| **triggers** *(causal)* | Occurrence initiates a transition given guard conditions | High temperature triggers emergency shutdown | Ignoring guard logic or suppressed alarms |
| **inhibits** *(causal)* | Source suppresses or reduces a process or function | Access controls inhibit unauthorized commands | Assuming inhibition is absolute under all attack scenarios |
| **mitigates** *(causal)* | Measure reduces likelihood or impact of a hazard | Independent cooling mitigates thermal-runaway risk | Equating risk reduction with elimination of hazard |
| **exposes-to** *(causal)* | A scenario places a target in contact with a hazard | Flood conditions expose switching station to water ingress | Assuming exposure establishes occurrence of harm |
| **propagates-failure-to** *(causal)* | Failure can spread along a specified pathway | Feeder failure propagates disruption to dependent hospitals | Inferring inevitable propagation without redundancy analysis |
| **substitutes-for** *(causal)* | Alternative element can perform a role under conditions | Backup generator substitutes for grid supply during outage | Assuming unconstrained equivalence of capacity and duration |
| **specifies** *(representation)* | Information artifact states an intended condition or design | Interface specification specifies message schema | Confusing specification with observed conformity |
| **documents** *(representation)* | Artifact records a fact, design, or decision | Operations log documents a manual failover | Treating old documentation as current system state |
| **derived-from** *(representation)* | Information artifact inherits information lineage | Forecast report is derived from simulation runs | Assuming artifact lineage implies physical part-whole structure |
| **produced-by** *(representation)* | Activity generated an artifact or observation | Test campaign produced evidence record E-07 | Omitting generating activity and its relevant baseline |
| **attributed-to** *(representation)* | An agent is credited with a claim or artifact | Analysis report attributed to engineering team | Treating authorship as proof of technical correctness |
| **observed-at** *(representation)* | Observation is linked to when it was made | Pump pressure reading observed at 14:05 UTC | Confusing measurement time with data-entry time |
| **valid-during** *(representation)* | Assertion holds only over a specified interval | Configuration baseline valid during a deployment window | Treating historical descriptions as permanently true |
| **supersedes** *(representation)* | A later artifact or baseline replaces an earlier one | Requirement revision R4 supersedes R3 | Treating replacement as sameness or proof of correctness |
| **derives-requirement-from** *(assurance)* | Requirement traces to a stakeholder need or source | Backup power requirement derives from continuity objective | Treating derived requirement as a quotation of original need |
| **refines** *(assurance)* | Element adds detail to a higher-level specification | Subsystem requirement refines emergency availability requirement | Accidentally changing acceptance criteria while refining |
| **satisfies** *(assurance)* | Implementation conforms to requirement under supported conditions | Controller build satisfies latency requirement in acceptance test | Inferring satisfaction solely from design intention |
| **verifies** *(assurance)* | Test or evidence checks specified conformance criteria | Bench test verifies maximum response time requirement | Treating verification as validation of mission value |
| **validates** *(assurance)* | Assessment supports adequacy for a stated intended use | Operational exercise validates dispatch model for one scenario | Treating one scenario as proof of universal fitness |
| **has-hazard** *(assurance)* | System or activity is associated with a potential harm | Battery pack has a thermal-runaway hazard | Equating hazard existence with quantitative risk |
| **has-failure-mode** *(assurance)* | Element can fail in a named way | Valve has a fail-stuck-open mode | Treating a failure mode as guaranteed failure |
| **threatens** *(assurance)* | Threat or hazard may compromise an asset or objective | Cyber intrusion threatens dispatch continuity | Omitting exposure pathways and scenario likelihood |
| **has-risk-assessment** *(assurance)* | Entity or scenario is linked to a contextual risk judgment | Outage scenario has a safety risk assessment | Presenting a risk score without assumptions or uncertainty |
| **supported-by** *(assurance)* | Claim cites evidence that bears on it | Uptime claim supported by monitored event logs | Assuming cited evidence is complete or context-valid |
| **contradicted-by** *(assurance)* | Claim faces relevant counterevidence | Availability claim contradicted by outage record | Deleting conflicting evidence instead of recording its scope |
| **assured-by** *(assurance)* | Claim is backed by a structured assurance argument | Safety goal assured by a structured evidence case | Treating an argument outline as independently sufficient evidence |

**Reading and formalization rules for the table:**

1. **`is-a` describes a subtype, not membership of an individual in a class.** Read `LithiumIonBattery is-a Battery` as class specialization (`specializes` or `subclass_of`); read `BatteryUnit17 instance-of LithiumIonBattery` as class instantiation (`instance_of`). Taxonomic inference is valid only when the class membership conditions really establish inclusion. OWL distinguishes subclass axioms from class assertions \[[R17](../part-5-references/23-bibliography.md#r17)\].
2. **Parthood, membership, containment, and constituency are distinct relations.** Use `structural_part_of` for a defined whole–part relation, `member_of` for organizational/collection membership, `contained_in` for containment, and `constituent_system_of` when system-of-systems independence matters. These relations have different logical and temporal rules.
3. **Interaction, connection, interface, and flow are distinct.** `connects_to` establishes connectivity, `has_interface` identifies an interaction surface or contract, `exchanges_with` records exchange, and directed flows need source, target, operand, and operating conditions. `interacts-with` is a useful human-readable umbrella but too broad to support strong inferences by itself.
4. **Role, function, capability, performance, and purpose are distinct.** `has_role_in` is scoped to a context, `performs` concerns a function, `provides_capability` concerns a conditional ability, and measured performance needs observations and acceptance criteria. A normative purpose cannot be inferred solely from behavior.
5. **Dependencies, constraints, influences, and causes require separate predicates.** `depends_on` identifies a directed reliance, `constrains` limits admissible states or designs, `affects` notes influence, and `causes` requires substantive causal justification. Neither an observed correlation nor dependency alone proves causation.
6. **Authority is not technical control.** `owned_by`, `operated_by`, `controlled_by`, `commanded_by`, `governed_by`, and `regulated_by` differ in rights, responsibilities, and mechanisms. A relation may be true only during a particular contract or emergency declaration.
7. **Models, specifications, evidence, and realized systems are different referents.** `models` / `modeled_by`, `specifies`, `supported_by`, `verifies`, and `validates` should not be collapsed into a generic `describes` predicate.
8. **Temporal and contextual qualifications are usually necessary.** Scope, viewpoint, valid time, source, status, and uncertainty belong to each relationship claim as appropriate; absence of a link in an open-world graph does not imply the opposite claim. A given predicate is not symmetric, transitive, or causal by default \[[R17](../part-5-references/23-bibliography.md#r17)–[R21](../part-5-references/23-bibliography.md#r21)\].

For classes $A$ and $B$ and individual $x$, the intended `is-a` / `instance-of` semantics can be expressed as:

<a id="section-19-formula-01"></a>

$$
A \sqsubseteq B \quad\Longrightarrow\quad \forall x\,(x\in A \Rightarrow x\in B)
$$

Neither parthood nor operational dependence entails class specialization or causation:

<a id="section-19-formula-02"></a>

$$
\mathrm{partOf}(x,y,c,t) \not\Rightarrow \mathrm{isA}(x,y)
$$

<a id="section-19-formula-03"></a>

$$
\mathrm{dependsOn}(x,y,c,t) \not\Rightarrow \mathrm{causes}(y,x,c,t)
$$

**Relationship registry versus implementation coverage.** The master table is the human-facing *candidate vocabulary*. [Section 19.3](#193-a-richer-relation-vocabulary-grouped-by-semantic-family) defines detailed semantics for many of its rows; an implementation may select a **core subset**, plus a human-label-to-predicate mapping so that familiar labels such as `is-a` remain discoverable. Creating a production ontology requires normalizing labels, defining domains/ranges and qualification rules, and making any additional predicates explicit in the machine vocabulary.

## 19.1 What the ontology must represent: entities, kinds, roles, and assertions

The core ontology should distinguish a referent identifier $s$, its scoped description $\mathcal S^0_{s,q}$, and the assertions about both. An admissible description identifies elements, typed organizing relationships or constraints, and a membership policy; the ontology records and qualifies those commitments rather than assuming every asserted description is correct. A `SystemView` record may link the referent, context, boundary policy, element references, organizing relation/constraint references, and evidence. Classification assertions link that same referent and context to the profile in [Section 3.1](../part-1-foundations/03-formal-foundations.md#31-from-systemhood-to-classification-and-analysis).


A workable ontology needs at least the following **meta-level categories**. These should remain distinguishable even when a tool provides one convenient object for several purposes.

| Concept | Ontological meaning | Example | Why it must be distinct |
|---|---|---|---|
| **Class / kind / type** | A general category with membership conditions | `System`, `Interface`, `Organization` | A class is not a particular system |
| **Individual / instance** | A particular referent with an identity criterion | Regional dispatch network as operated in 2026 | May change state without ceasing to be the same instance |
| **Role** | A position an entity plays **relative to a context** | The hospital as *service provider* or *SoS constituent* | Roles are not necessarily enduring intrinsic kinds |
| **Attribute / quality** | A characteristic ascribed to a subject, sometimes time-dependent | Network latency, legal ownership status | Qualities are not always independent entities |
| **Relation** | A typed connection between two or more referents | `dispatch depends_on power grid` | Its semantics cannot be inferred from a vague link |
| **Relational assertion** | A particular **claim** that a relation holds, with qualifiers | That dependency during a defined disruption scenario | The claim can have author, evidence, status, and time |
| **Process / activity / event** | Something that occurs or unfolds in time | Dispatching a response, pump failure | Processes are not interchangeable with enduring objects |
| **State / configuration** | A condition or assignment of variables at a time | Dispatch units available at 08:00 | One state is not a new system unless identity changes |
| **Function / behavior** | What occurs or what a system does | Routing a request | Function may be observed without being intended |
| **Capability** | An ability realized under specified conditions | Coordinating response despite one site outage | Potential capability is not proof of achieved performance |
| **Requirement / norm** | A prescribed condition or acceptable behavior | Availability shall exceed an agreed threshold | A requirement is not an observation of compliance |
| **Model / representation** | An artifact used to represent another entity or situation | Discrete-event simulation | The simulation and the system it depicts are different |
| **Evidence / observation** | An information-bearing item supporting or contesting claims | Test record, operational log, interview | The provenance and applicability of evidence matter |
| **Boundary / context / viewpoint** | Rules specifying inclusion, inquiry, scope, and perspective | Operations during the first 72 hours | Inclusion and meaning may change with the question |
| **Agent / stakeholder / authority** | An actor that acts, bears interests, or holds decision rights | Utility, patient group, regulator | Being affected, operating, owning, and governing differ |
| **Time interval / lifecycle baseline** | Temporal scope and configuration identity | Architecture baseline valid in Q4 | Prevents mixing successive architectures as one snapshot |

A useful top-level typing inventory distinguishes **enduring referents** (people, equipment, institutions), **occurrents** (events, processes, activities), **abstract structures** (formal systems, mathematical objects), **information artifacts** (plans, models, requirements, evidence), and **contexts** (viewpoints, scenarios, boundaries). These categories need not be globally disjoint. Under [Section 1.1](../part-1-foundations/01-systemhood.md#11-formal-definition-and-criteria-for-systemhood), `System` is a broad kind of organized whole whose instances may occupy more than one such category; it is not restricted to enduring physical objects. This is a pragmatic separation, not a claim that all philosophical ontologies adopt exactly these labels. In particular, a software service can be represented both as a deployed operational system and as a specification or implementation artifact: the relationship between these representations must be made explicit.

An ontology graph can be expressed as:

<a id="section-19-formula-04"></a>

$$
\mathcal K=(\mathcal C,\mathcal I,\mathcal P,\mathcal A,\mathcal Q,\mathcal V)
$$

where **$\mathcal C$** is the set of classes and defined concepts; **$\mathcal I$** contains identified individuals; **$\mathcal P$** is the predicate vocabulary; **$\mathcal A$** is the set of contextual assertions; **$\mathcal Q$** is the set of constraints and reasoning rules; and **$\mathcal V$** is the set of controlled vocabularies, including the thirteen axes. These symbols describe an information model, not a physical system's dynamics.

For a particular relation claim, use a first-class assertion object:

<a id="section-19-formula-05"></a>

$$
 a_i=(s_i,p_i,o_i,c_i,[t_i^-,t_i^+),m_i,e_i,\sigma_i)
$$

where **$s_i$** and **$o_i$** are its subject and object, **$p_i$** the typed predicate, **$c_i$** the context/viewpoint, **$[t_i^-,t_i^+)$** its valid-time interval, **$m_i$** the epistemic modality (observed, specified, inferred, hypothesized, required), **$e_i$** the evidence/provenance references, and **$\sigma_i$** the assertion's review status (asserted, provisional, contested, rejected, superseded). Context and time qualifiers may be absent only when the predicate's meaning truly supports an unqualified claim.

This *reified assertion* design makes contradictory stakeholder accounts representable without silently choosing one as truth. It also supports evidence updates, temporal reasoning, and configuration changes.

![A classified-as claim links a particular entity to a taxon and carries contextual qualifiers and evidence.](../img/ontology/16-ontology-assertion.png)

*Figure 16. A qualified assertion is a first-class object, not an unqualified type edge; it can remain provisional or contested.*

## 19.2 Key ontological distinctions and category errors

Many ontology failures are not failures to list enough classes; they are failures to distinguish fundamentally different relationships. The following distinctions should be treated as **design rules**, not interchangeable synonyms.

| Distinction | One side | Other side | Error to avoid |
|---|---|---|---|
| **Class vs instance** | `EmergencyResponseSystem` kind | The 2026 regional network | Treating a taxonomy label as a particular asset |
| **Subtype vs role** | `Ambulance` specializes `Vehicle` | Ambulance serves as a *response resource* in a scenario | Mistaking temporary context roles for permanent types |
| **Type vs classification assertion** | A concept in a vocabulary | A sourced claim that an entity fits it | Assuming all proposed classifications are settled facts |
| **Structural part vs member** | Engine structurally part of aircraft | Agency belongs to an interagency committee | Membership is not automatically physical/compositional inclusion |
| **Structural part vs SoS constituent** | Aircraft actuator is integrated component | Independently operated dispatch agency contributes to SoS | Ignoring managerial/operational independence |
| **Part vs spatial containment** | Battery cell part of pack | Spare battery stored in warehouse | Location or containment is not necessarily parthood |
| **Participation vs constitution** | Nurse participates in a shift process | Nurse is a permanent element of an explicitly scoped team | Participation in an activity is time-qualified and need not be parthood |
| **Connection vs interface** | Two systems are connected | An interface defines interactions and obligations | A physical link is not automatically a defined contract |
| **Connection vs exchange** | Fiber nodes linked | Information transmitted between endpoints | Connectivity does not establish actual direction, flow, or rate |
| **Flow vs influence** | Energy crosses a feeder | Electricity price influences operator choices | Influence need not involve a conserved flow |
| **Interaction vs dependence** | Systems exchange information | One system cannot deliver a function without another | Interaction may be incidental; dependence may be asymmetric |
| **Dependence vs causation** | Hospital requires power | Outage causes specific service interruption | Dependence alone does not prove what caused an observed outcome |
| **Correlation vs causal mechanism** | Delays correlate with outages | Outages increase delays through communications loss | Observational association alone does not establish a mechanism |
| **Function vs behavior** | *Coordinate dispatch* is a defined function | Queue grows during overload | A behavioral pattern is not necessarily the intended function |
| **Function vs purpose** | Wetland removes nutrients | A manager intends water purification | An observed ecological effect does not imply intention |
| **Capability vs performance** | Network can support fallback routing | It meets target recovery time in a test | Potential ability is not measured achievement |
| **Allocation vs realization** | Controller assigned stabilization function | Deployed controller actually stabilizes aircraft | Design assignment is not evidence of functional success |
| **Control vs command vs governance** | Feedback loop regulates actuator | An organization gives operational instructions; a regulator sets rules | Technical control is not legal authority or accountability |
| **Ownership vs responsibility** | Owner holds property/contractual rights | Operator is accountable for uptime | Different organizations can own, operate, and assure a system |
| **Design model vs implemented system** | Logical architecture | Installed device and running software | Realized elements may diverge from specified design |
| **Model vs referent** | Epidemic simulation | Actual epidemic | Model type and referent type need not match |
| **Observation vs inference** | Sensor measures a current | Estimator reconstructs a hidden state | A derived estimate is not a direct measurement |
| **Verification vs validation** | Meets written specification | Adequate for intended operational need | Passing tests does not alone establish fitness for use |
| **Hazard vs risk vs criticality** | Potential source of harm | Likelihood/consequences under scenarios; role significance | A hazard is not a numeric risk, nor a safety-integrity level |
| **Epistemic vs aleatory uncertainty** | Incomplete knowledge of mechanism | Random variation under a model | Better data can address the former but not always the latter |
| **Identity vs configuration** | Same managed network over years | Baseline A replaced by baseline B | New configuration need not mean a new system identity |
| **Valid time vs record time** | Claim applied in April | Analyst entered it in June | Data-entry time is not when a fact held |
| **Descriptive vs normative statements** | Flow was 30 L/min | Flow shall exceed 25 L/min | A goal or requirement is not a measured fact |
| **Open world vs closed world** | Missing assertion means unknown | Missing entry may be treated as false in a validated closed dataset | A repository's absence is not evidence of world-level nonexistence |

**Important nuance on “is-a.”** Some modeling platforms use `is-a` informally for both *subclass of* (class-to-class) and *instance of* (individual-to-class). A rigorous profile should use separate predicates: `specializes` or `subclass_of` for the former, and `instance_of` for the latter. A controlled-vocabulary `broader` relation is a navigational concept relation and is **not automatically equivalent** to formal subclassing: SKOS explicitly provides its own semantics for concept hierarchies and mappings \[[R18](../part-5-references/23-bibliography.md#r18)\].

**Important nuance on system-of-interest roles.** Use `System` for the broad kind of identifiable organized whole, `system_of_interest` for a contextual role, and `structural_part_of`, `functional_subsystem_of` and `constituent_system_of` for scoped relationships with distinct criteria. Inside/outside status is determined by the declared boundary rather than by these type names. A power grid can be external to a hospital's medication process in one study and be the SoI in another. Preserve its stable identity while qualifying each role by context.

## 19.3 A richer relation vocabulary, grouped by semantic family

The following is a **candidate relation catalog**, not a claim that every predicate is standardized. Domain and range describe *recommended operand categories*. Some predicates are binary for ease of navigation but ought to be represented as contextual assertions when conditions matter. A relation should not be regarded as universally transitive, symmetric, or causal unless that is justified explicitly.

### A. Type systems, vocabulary, and identity

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `instance_of` | Individual → Class | This particular entity instantiates a defined type |
| `specializes` | Class → Class | Subtype relation with explicit inheritance criteria |
| `has_role_in` | Entity → Context/Role | Entity plays a role in a specified scope; record role assignment separately if the role itself needs identity |
| `classified_as` | Entity or qualified assertion target → Taxon | Facet label applied with evidence, viewpoint, and status; anchor to system/context. Some claims concern a relation, model, regime or assessment rather than intrinsic type. |
| `broader_concept_than` | Taxon → Taxon | Navigation/knowledge-organization breadth; **not necessarily** class inclusion |
| `equivalent_concept_to` | Concept → Concept | Strong conceptual correspondence; not necessarily identical individuals |
| `maps_approximately_to` | Concept → Concept | Cross-ontology mapping without claiming full equivalence |
| `same_referent_as` | Identifier/individual → Identifier/individual | Identity claim requiring a defensible identity criterion and provenance |

### B. Constitution, aggregation, membership, and space

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `structural_part_of` | Part → Whole | Physical, logical, or other *explicitly defined* strict compositional relation |
| `functional_subsystem_of` | System → System | Functional decomposition role; may differ from physical hierarchy |
| `constituent_system_of` | Independent System → SoS | Participation in SoS structure with independence justification |
| `member_of` | Actor/entity → Group | Membership in a collection or organization; not strict compositional parthood |
| `participates_in` | Actor/system → Process | Participation during a stated interval or event |
| `contained_in` | Entity → Container | Containment under a specified spatial, logical, or procedural interpretation |
| `located_in` | Entity → Place/region | Location relation, often time-dependent |
| `assembled_into` | Part → Assembly | Realization/configuration event context; not identical to timeless parthood |
| `adjacent_to` | Spatial entity → Spatial entity | Neighborhood relation under a declared adjacency rule |
| `shares_resource_with` | System → System | Common capacity/resource; not automatically an exchange or dependency |

### C. Interaction, interface, flows, and coupling

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `connects_to` | Element/interface → Element/interface | Presence of a connection; direction and use may be unspecified |
| `has_interface` | Element → Interface | Defined interaction surface or agreement |
| `interfaces_with` | System → System | Interaction established through specified interface(s) |
| `exchanges_with` | System → System | Resource/information exchange; use a flow record for direction and quantity |
| `transmits_to` | Source → Recipient | Directed transfer of named operand under a protocol or medium |
| `receives_from` | Recipient → Source | Received item in a qualified transfer; regard as inverse view only for the same evidenced successful transfer, not mere send attempt |
| `senses` | Sensor/agent → Property | Observation intent or capability; not necessarily a successful observation |
| `actuates` | Controller/actuator → Element | Directs or effects change in a physical/logical state; distinguish command/action from measured achieved effect |
| `coupled_to` | System → System | Mutual or directed linkage; qualify coupling mechanism and strength |
| `feeds_back_to` | Process/output → Earlier process/input | Closes a feedback path with direction and lag |

**Flows should usually be represented as entities** or n-ary records with *source port, target port, operand, quantity/unit, rate, direction, protocol, latency, loss, security class, and relevant state*. This prevents the uninformative statement “A interacts with B” from concealing whether the link carries power, messages, matter, authority, or value. Measurements belong to their observation/flow records, not to an unqualified generic edge.

### D. Function, capability, behavior, and allocation

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `performs` | Actor/system → Function | Function performed or claimed; distinguish observed from specified |
| `realizes_behavior` | Entity → Behavior/Process | Actual occurrence or execution under specified conditions |
| `enables` | System/function → Capability/function | Enables or makes feasible; not necessarily sufficient by itself |
| `provides_capability` | System → Capability | Conditional ability for stakeholder-relevant outcome |
| `allocated_to` | Function/Requirement → Element | Architecture assignment; says nothing about successful satisfaction |
| `implemented_by` | Design/specification → Realization | Realizing element; track baseline and version |
| `requires_input` | Function → Resource/Information | Necessary inputs under a chosen model |
| `produces_output` | Function → Resource/Information | Output produced by execution |
| `contributes_to` | Function/element → Objective | Contribution, not necessarily full sufficiency |
| `has_operating_mode` | System → Mode | Supported mode in specified baseline; current active mode and authorization are separate contextual assertions |

### E. Institutions, authority, agency, and rights

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `owned_by` | Asset/system → Owner | Legal/economic ownership under a jurisdiction and time |
| `operated_by` | System → Operator | Operational custody or execution, not automatically ownership |
| `controlled_by` | System/process → Controller | Technical regulation or control channel |
| `commanded_by` | Unit/process → Command actor | Operational command within an explicit authority chain |
| `governed_by` | System/organization → Rule-maker | Rule-setting, jurisdiction, or decision authority |
| `regulated_by` | Regulated entity → Regulator | Oversight authority; not necessarily operational command |
| `responsible_for` | Actor → Function/requirement/system | Accountability for specified obligations |
| `authorized_to` | Actor → Action/role | Permission under rule, contract, or law |
| `delegates_to` | Authority-holder → Delegate | Delegation of specified decision rights, with limits |
| `contracts_with` | Organization → Organization | Legal/organizational relationship with referenced agreement |
| `has_stake_in` | Stakeholder → System/outcome | Interest or exposure without implying legal authority |

### F. Dependencies, mechanisms, and causality

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `depends_on` | Dependent → Prerequisite | Conditional directional dependency; distinguish necessity, redundancy, and substitutes |
| `constrains` | Constraint/rule → Element/process | Limits permitted behavior/design; may be logical or physical |
| `affects` | Source → Target | Broad influence, **without** asserting causal identification |
| `causes` | Event/mechanism → Event/outcome | Causal claim requiring mechanism, counterfactual or other defensible evidence |
| `triggers` | Event → Event/transition | Event initiates transition under explicit guard conditions |
| `inhibits` | Entity/process → Function/process | Reduces or blocks occurrence or rate under stated conditions |
| `mitigates` | Control/requirement → Hazard/risk | Reduces one or more risk contributors; not proof of elimination |
| `exposes_to` | Environment/hazard → Subject | Creates potential exposure; requires scenario |
| `propagates_failure_to` | Element → Element | Failure propagation pathway under conditions |
| `substitutes_for` | Element/capability → Element/capability | Alternative realization under declared equivalence criteria |

### G. Models, semantics, provenance, and lifecycle

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `modeled_by` / `models` | Referent ↔ Model | Representation relation with coverage, fidelity, and intended use |
| `specifies` | Specification → Entity/behavior | Normative/intended description, not proof of implementation |
| `documents` | Artifact → Entity/decision | Recorded description; may be out of date |
| `derived_from` | Information artifact → Source artifact | Information provenance, not necessarily lineage of physical systems |
| `produced_by` | Artifact → Activity | Source activity of artifact or observation |
| `attributed_to` | Artifact/assertion → Agent | Responsibility or authorship for a statement/artifact |
| `supersedes` | New baseline → Old baseline | Replacement in a configuration lineage; not automatically identity |
| `evolves_into` | System state/edition → Later edition | Historical transformation with identity criterion |
| `observed_at` | Observation → Time | Time of phenomenon or result, qualified by meaning |
| `valid_during` | Assertion/configuration → Interval | Period over which an assertion is claimed to hold |

### H. Requirements, risks, and assurance traceability

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `derives_requirement_from` | Requirement → Need/source | Rationale lineage; preserve original stakeholder need |
| `refines` | Requirement/model element → Element | Adds detail without silently changing intent |
| `satisfies` | Implementation → Requirement | Evidence-backed conformance claim for stated version/context |
| `verifies` | Test/activity/evidence → Requirement | Checks conformance to specified acceptance criteria |
| `validates` | Assessment/evidence → System/model | Supports fitness for *specified intended use* |
| `has_hazard` | System/activity → Hazard | Identified potential harmful condition |
| `has_failure_mode` | Element/function → Failure mode | Characterized mode of loss, degradation, or incorrect operation |
| `threatens` | Hazard/threat → Asset/objective | Threat/exposure relation with scenario |
| `has_risk_assessment` | Scenario/system → Risk record | Contextual likelihood, severity, uncertainty, and criteria |
| `supported_by` | Claim/assertion → Evidence | Positive support with strength and limitations |
| `contradicted_by` | Claim/assertion → Evidence | Evidence challenging the claim |
| `assured_by` | Claim/requirement → Assurance argument | Argumentative linkage; should not shortcut underlying evidence |

**Qualified roles and capability recipients.** A role assignment needs entity, role and context; a provider offering a capability to a beneficiary needs provider, capability, recipient and operating conditions. A human-readable “provides-capability-to” link is not the same binary subject–object pair as the catalog’s `provides_capability` (system → capability). Preserve the recipient in a qualified record rather than substitute it for the capability. This clarification does not add a canonical predicate or schema key.

**Catalog discipline:** Avoid introducing vague predicates such as `associated_with`, `has`, or `related_to` as substitutes for carefully typed connections. They may be useful as search/navigation fallbacks but carry little reasoning value. Where a predicate admits several distinct interpretations, define subproperties (e.g., power dependence vs information dependence), or add mandatory qualifiers. An implementation may deliberately use a **selected core subset**, while the full table acts as a candidate extension registry.

## 19.4 Relation properties and legitimate inference

Each predicate should be documented with at least: **domain**, **range**, **definition**, **direction**, **inverse (if any)**, **temporal/context requirements**, **evidence rule**, and explicit **inference permissions**. When meaningful, also declare whether it is reflexive, irreflexive, symmetric, asymmetric, transitive, or functional. These terms have formal meanings in OWL 2 \[[R17](../part-5-references/23-bibliography.md#r17)\], but the local profile below must not be mistaken for automatically valid OWL axioms.

For a **strict, consistently scoped structural parthood** predicate $P(x,y)$ (read “$x$ is a proper structural part of $y$”), a useful constraint set is:

<a id="section-19-formula-06"></a>

$$
\forall x\;\neg P(x,x)
$$

<a id="section-19-formula-07"></a>

$$
\forall x,y,z\;\bigl(P(x,y)\land P(y,z)\bigr)\Rightarrow P(x,z)
$$

These express irreflexivity and transitivity for that specially defined relation. They **do not** imply that *member-of*, *contained-in*, *participates-in*, or *functional allocation* is transitive. Moreover, the inference is valid only when the links share compatible configuration, decomposition semantics, context, and time intervals. In engineering data, an apparently cyclic part graph may indicate an illegal decomposition, a bidirectional dependency mistaken for parthood, or two conflicting viewpoints.

For a graph slice at context $c$ and time $t$, a contextual relation can be written:

<a id="section-19-formula-08"></a>

$$
P_{c,t}(x,y)\land P_{c,t}(y,z)\Rightarrow P_{c,t}(x,z)
$$

**Do not** infer $P_{c_1,t_1}(x,z)$ from links defined in incompatible contexts or non-overlapping times. If a component changes assemblies, its structural containment is an **interval-valued assertion**, not an eternal fact.

Similarly, `depends_on` should generally **not** be treated as unrestricted transitive. If function A depends on B, and B depends on C, there may be a mediated dependency, but alternative paths, spare capacity, redundancy, and operating modes can defeat the naive implication that A fails when C fails. Model dependency as a conditional, typed statement:

<a id="section-19-formula-09"></a>

$$
D(A,B\mid c,\omega,m)
$$

where **$c$** is context, **$\omega$** an operating scenario, and **$m$** a dependency mechanism. A hazard pathway requires analysis of these conditions, not merely graph reachability.

`controlled_by` and `governed_by` are also **not inverses**: one concerns regulation or command over operational variables; the other concerns authority and rules. `owned_by` does not imply either. Likewise, realization (`implemented_by`, or its explicitly defined inverse where needed), `satisfies`, `verifies`, and `validates` form different traceability claims and should never be collapsed into one generic `traces_to` edge for reasoning.

**Cross-axis inference guardrails.** Use the [pairwise review](semantics/cross-axis-review.md#high-priority-reconciliation-rules) when related descriptors are both present. A common observation or dependency may support multiple assertions without supplying independent evidence. A sent item need not be received; an available operating mode need not be active or permitted; a decision right need not be exercised; a proposed implementation does not establish conformance. Model source, target, operand, direction, mission, mode, baseline and evidence explicitly. Incompatible semantic scope prevents chaining or equivalence, not merely lowers confidence.

## 19.5 Relations that are naturally n-ary

Many engineering facts cannot be expressed adequately as a bare binary triple. Represent these as **records** or reified nodes with links to the relevant participants.

| N-ary record | Minimum fields | Typical extensions |
|---|---|---|
| **Interface/flow** | Source, target, operand, interface, direction | Ports, units, rate, latency, protocol, capacity, security, loss behavior |
| **Function allocation** | Function, allocated element, context | Requirement, design baseline, mode, authority, evidence |
| **Capability claim** | System, capability, conditions, evaluation measure | Threshold, probability, environment, stakeholder, evidence |
| **Dependency** | Dependent, prerequisite, mechanism, scenario | Necessary/sufficient status, redundancy, failure effect, criticality |
| **Causal claim** | Candidate cause, effect, mechanism, conditions | Confounders, intervention, counterfactual, causal evidence |
| **Control loop** | Controlled variable, controller, plant, sensor, actuator | Setpoint, sampling, feedback path, delay, stability margin |
| **Governance assignment** | Authority, governed activity, mandate, jurisdiction | Delegation, accountability, time interval, applicable law |
| **Risk assessment** | Hazard/scenario, exposed subject, consequence, criteria | Probability interval, uncertainty, controls, residual risk |
| **Verification claim** | Requirement, system baseline, test/evidence, acceptance | Configuration, date, pass/fail, independent reviewer |
| **Model validity claim** | Model, referent, intended use, operating domain | Fidelity, calibration/validation evidence, uncertainty, limits |
| **Classification claim** | System, axis, taxon, context, status | Evidence, confidence, rationale, valid time, reviewer |

For example, a directed flow is better represented as:

<a id="section-19-formula-10"></a>

$$
 f=(s,p_s,t,p_t,q,\mu,\ell,\kappa,\omega)
$$

where **$s,t$** are source and target, **$p_s,p_t$** ports, **$q$** the operand (matter, energy, information, value, etc.), **$\mu$** measures or rate, **$\ell$** latency, **$\kappa$** the applicable contract/protocol, and **$\omega$** conditions or operating mode. Some fields may be unknown without making the entire record unusable.

## 19.6 Boundaries, time, identity, and competing viewpoints

A system boundary is neither a universal geometric box nor a timeless membership list. Define a **boundary policy**: which elements and interactions count as part of the system *for the current inquiry*. Possible policies include physical enclosure, operational responsibility, causal relevance, jurisdiction, network reachability, or an analytic convention.

**Three independent temporal notions** should be available in a mature implementation:

1. **Valid time:** when a claim is intended to be true of the world or model referent.
2. **Transaction/record time:** when a claim entered or changed in the repository.
3. **Model or scenario time:** when a modeled event occurs inside an analysis scenario (which may concern hypothetical or future conditions).

These are not interchangeable. A simulation of a 2030 disruption conducted in 2026 is neither an observation from 2030 nor a 2030-valid real-world architectural assertion. OWL-Time provides established constructs for instants, intervals, and temporal relations \[[R21](../part-5-references/23-bibliography.md#r21)\].

**Identity criteria** should accompany long-lived system entities. An airline, watershed, or regional dispatch enterprise may remain “the same system” despite replacing many parts; a particular deployed server instance may cease to exist when replaced. Choosing an identity criterion clarifies whether `supersedes` means a new baseline of the same system, a successor system, or merely a changed model.

**Multiple viewpoints** are legitimate, particularly in human activity systems. For example, an ambulance service may be treated as (a) an operational dispatch resource, (b) a legally independent operator, or (c) a healthcare service provider. Rather than enforcing one rigid hierarchy, attach role, scope, and assertions to a declared viewpoint. Conflicting classifications can remain **contested** until investigated.

## 19.7 Formalize uncertainty, truth status, and provenance separately

An observation, a stated requirement, an analyst hypothesis, and a verified finding need different epistemic treatment. Recommended assertion fields are:

- **Polarity:** positive or explicitly negative (not to be inferred from absence).
- **Modality:** observed, inferred, specified, required, or hypothesized.
- **Review status:** asserted, provisional, contested, rejected, or superseded.
- **Applicability:** applicable, not applicable, or undetermined.
- **Evidence:** stable identifiers for supporting and challenging material.
- **Confidence and limitations:** confidence level or probability only with a defined interpretation and assessment method.
- **Provenance:** originating source/activity/agent, reviewer, dates, and transformations.

If a confidence number is included, it must not be treated as a universal truth probability merely because it falls between zero and one. Expert confidence scales, model-based posterior probabilities, and measured frequencies are different objects. PROV-O supplies useful standard concepts for entities, activities, agents, derivation, generation, and attribution \[[R19](../part-5-references/23-bibliography.md#r19)\]. SOSA/SSN is a relevant extension for the distinction between sensors, observations, observable properties, and results \[[R22](../part-5-references/23-bibliography.md#r22)\].

A repository should generally adopt an **open-world posture** for real-world knowledge: absence of a relation is not proof of its negation. A specific closed dataset (e.g., an approved equipment bill of materials) can apply closed-world validation *within declared completeness bounds*. Local integrity checks and ontological reasoning therefore have different jobs.

**Disposition examples.** For an applicable but unassessed facet, do not assert a class or explicit negation; mark the value as undetermined/unassigned with the missing evidence or assessment task if known. For an inapplicable facet, record the reason under the declared inquiry rather than a negative classification. For a contradicted claim, preserve the assertion and the counterevidence; negative polarity is not the same as rejected review status. If two claims conflict only because they refer to different baselines, models, tasks or operands, preserve both scopes rather than marking disagreement. If scopes match and evidence truly conflicts, flag for adjudication. For 4.5.4, treat the retained legacy descriptor as a status bridge only; capture the actual applicability/assignment dimensions.

## 19.8 How classification assertions connect to the 13 axes

Store each axis assignment as a **typed classification assertion**, rather than as a single undifferentiated string on a system node. A system can have multiple compatible taxa within an axis and multiple, possibly conflicting, assignments across viewpoints. A classification record should link (a) system identity and scoped view, (b) axis and subdimension identifiers, (c) controlled taxon code when assigned, (d) viewpoint/context and any representation concerned, (e) polarity, modality, applicability and review status, (f) valid time and configuration, and (g) evidence and provenance.

A useful logical relation is:

<a id="section-19-formula-11"></a>

$$
\mathrm{Classifies}(s,a,k,c,e,\sigma)
$$

where **$s$** is a system, **$a\in\{1,\ldots,13\}$** an axis, **$k$** a taxon, **$c$** the context, **$e$** the evidence basis, and **$\sigma$** the structured epistemic qualifiers, including review status (the displayed relation abbreviates the fuller shared assertion contract). A missing value should **not** be silently converted into `false`, `not applicable`, or a default class.

**Target and comparison.** The system anchors the profile, but the proposition may concern a particular relation (e.g. coupling), scoped representation (model class), capability or assessment. Use the context/linked objects to name the actual target, model/configuration version and criterion. The [facet contracts](semantics/facet-contracts.md) define each family’s target, permissible coexistence and local conditions for comparison. No universal exactly-one rule or closed-world inference is implied. A schema can materialize these distinctions with explicitly qualified fields; a schema check is not empirical validation.

**Axis-specific constraints worth encoding:**

- **[Axis 1](../part-2-axes/layer-a-identity/01-origin-and-genesis.md):** origin mechanism is not identical to present-day composition.
- **[Axis 2](../part-2-axes/layer-a-identity/02-composition-and-substrate.md):** multiple substrates are permitted; an abstraction layer must be named.
- **[Axis 3](../part-2-axes/layer-a-identity/03-function-purpose-capability.md):** distinguish observed function, intended purpose, and capability assurance.
- **[Axis 4](../part-2-axes/layer-a-identity/04-engineering-context.md):** system-of-systems labels require evidence of constituent independence and applicable governance form; natural systems may be not applicable.
- **[Axis 5](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md):** scale values require organizational/spatial/temporal dimensions and level of resolution.
- **[Axis 6](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md):** specify whether centralization refers to data, computation, control, decision rights, or ownership.
- **[Axis 7](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md):** “open/closed” must name exchange operand and timescale, not just a generic adjective.
- **[Axis 8](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md):** mathematical behavior claims apply to a model and regime; a discrete-event model is not the whole ontology of the real-world referent.
- **[Axis 9](../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md):** emergence and adaptation claims should state evidence/mechanism; *complicated* is not a synonym for *complex*.
- **[Axis 10](../part-2-axes/layer-b-characteristics/10-control-and-governance.md):** control, agency, autonomy, and governance are separate subfields; autonomy needs task and operating domain.
- **[Axis 11](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md):** distinguish lifecycle stage from change mechanism, configuration history, and persistence of identity.
- **[Axis 12](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md):** criticality claims require stated consequences, stakeholder values, and assurance basis.
- **[Axis 13](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md):** observability/identifiability depend on instrumentation, models, and data; uncertainty needs a declared source and representation.

## 19.9 YAML implementation contract: structure and field semantics

A YAML representation can provide a **data-format illustration**, not a normative schema or ontology reasoner. It should have explicit identifiers, typed entity records, a predicate registry, contextual relation assertions, classification claims for all thirteen axes, assumptions, interface flow details, requirements, hazards, a proposed simulation-model description, evidence, and validation rules. An illustrative profile is maintained in the companion `example.yaml` file at the project root for use in tooling (maintained separately).

| Top-level key | Role in a usable repository | Common requirement |
|---|---|---|
| `specification` | Profile identity, version, namespace, external vocabulary alignments | No implied conformance to external standards |
| `relation_label_mapping` | Human-readable labels (including `is-a`) mapped to canonical predicates | Distinguish canonical names from ambiguous or context-dependent aliases |
| `vocabulary` | Controlled status, modality, axis names, taxon codes | Stable identifiers and versioning |
| `entity_type_definitions` | Local type inventory and inheritance hints | Distinguish kind, role, process, model, evidence |
| `predicate_definitions` | Typed relationship registry | Definition, domain/range, permitted inference, inverse if valid |
| `contexts` | SoI, inquiry, boundaries, stakeholders, horizon | At least one context for nontrivial system claims |
| `entities` | Individual systems and related referents | Stable ID and declared type |
| `system_views` | Scoped core representations linked to a referent | Boundary policy, element references, organizing relation/constraint references, identity criterion and context |
| `assumptions` | Hypotheses and operating assumptions | Status, owner, invalidation consequence |
| `classification_assertions` | Evidence-backed axis/taxon assignments | System, axis, code, context, status |
| `relation_assertions` | First-class qualified graph relationships | Subject, predicate, object, context, status |
| `interface_flows` | Directed exchange specifications | Typed source/target, operand, interface, failure behavior |
| `scenario_definitions` | Operational/environmental disturbances and bounds | Stressors, duration, measures, assumptions |
| `observations` | Measurements and data access | Measurement method, units, relevant timestamps |
| `requirements` | Normative conditions and acceptance criteria | Separate from verified compliance |
| `hazards` | Hazard scenarios and assessment status | Consequences, scope, mitigations and uncertainty |
| `evidence` | Source and evidence records | Stable identity, relevance, and stated limitations |
| `analytical_models` | Model-to-referent and validity relationships | Intended use, limits, evidence, representation |
| `analysis_questions` | Problems connecting classification to methods | Scope, methods, decision supported |
| `provenance` | Claim origin, activity, agent, source, review state | Traceability and re-evaluation |
| `validation_rules` | Local data quality and ontological checks | Error/warning severity and stated semantics |
| `example_status` | Explicit limitations of illustrative content | Avoid mistaking examples for field-verified assessments |

**Illustrative profile:** A fictional regional dispatch scenario can combine a minimal scoped system view and qualified classification claims aligned with Sections 1.1, 2.4, 3.1, and 19.7–19.8. The profile is a conceptual example, not evidence about any real regional emergency network.



## 19.10 Validation strategy: syntax, structure, semantics, and assurance

A successful YAML parser establishes **only syntax**, not scientific or engineering truth. A usable implementation should apply several validation layers:

1. **YAML parsing and structural shape:** Check duplicate keys, node types, required fields, data types, allowed enumerations, and stable IDs. YAML 1.2 parsers may differ on edge cases; use quoted timestamps and numeric-looking taxon codes to avoid accidental scalar coercion.
2. **Referential integrity:** Every referenced system, evidence record, context, interface, model, hazard, and requirement resolves; all predicate IDs and taxon codes exist and refer to the intended axes.
3. **Domain/range and ontology constraints:** A `validates` claim links evidence/activity to a system or model, not a person to a file location. Model design decisions such as `structural_part_of` irreflexivity and cycle detection should be checked per consistent context and time slice.
4. **Temporal and configuration consistency:** Valid intervals have ordered endpoints; a structural configuration cannot simultaneously assert mutually exclusive placements in the same released baseline unless explicitly modeled as alternatives or contested assertions.
5. **Scientific/engineering claim discipline:** No unproven causal links, assurance claims without criteria, “closed” systems without the named operand, or SoS independence without justification. This layer usually requires human review and domain methods, not merely a schema engine.
6. **Source and provenance checks:** Evidence is attributable, dated, relevant to the asserted use, and versioned. Supporting records do not themselves prove a proposition; they provide a documented basis for review.
7. **Reasoning and application tests:** Run competency queries, compare results with expert judgments, and test classification agreement over a set of heterogeneous systems.

![The validation strategy distinguishes syntactic, referential, semantic, temporal, evidential, and application checks.](../img/ontology/17-validation-layers.png)

*Figure 17. Each validation layer tests a different failure mode. Parsing or shape conformance alone does not establish empirical validity or assurance.*

**Validation is not logical entailment.** OWL 2 can define vocabulary semantics and infer consequences under its logic \[[R17](../part-5-references/23-bibliography.md#r17)\]; SHACL can check shapes and graph constraints \[[R20](../part-5-references/23-bibliography.md#r20)\]. Neither, by itself, proves a safety case or confirms that a model accurately represents reality. The YAML `validation_rules` are human-readable intended checks, **not SHACL code**; implementing them requires a validator or conversion to a formal schema and shape language.

A compact example of a traceability completeness query is:

<a id="section-19-formula-12"></a>

$$
\forall r\in\mathcal R_{\mathrm{critical}},\quad
\exists e,v,b:\;\mathrm{Allocated}(r,b)\land
\mathrm{Verifies}(e,r)\land
\mathrm{ValidForBaseline}(e,b,v)
$$

This is an **illustrative policy rule**, not a theorem about all requirements: some system-level requirements cannot be fully demonstrated at the component level, and validation may require operational evidence beyond verification testing. The rule is useful for flagging missing trace links and asking engineering teams to justify exceptions.

**Example invalid assertions and why they fail:**

| Bad assertion | Why it is invalid or unsupported | Better representation |
|---|---|---|
| `dispatch instance_of regional_network` | Instance-of target is not a class | `dispatch constituent_system_of regional_network` (if justified) |
| `simulated_grid structural_part_of actual_grid` | Model and referent incorrectly conflated | `actual_grid modeled_by simulated_grid` |
| `utility owned_by regulator` inferred from regulation | Legal oversight does not imply ownership | Record `regulated_by` separately |
| `hospital depends_on grid` therefore `grid_outage causes patient_harm` | Dependency does not prove specific causal outcome | Add failure pathway, alternatives, conditions, evidence |
| `class:04 = acknowledged SoS` with no independence assessment | Key SoS criterion missing | Provisional status and recorded justification task |
| `model validates system` without intended use | Validity is contextual and evidence-based | Store validity domain and assessment evidence |
| `missing evidence` therefore `not safety critical` | Open-world fallacy | `undetermined`, plus evidence-gathering action |

**Semantic acceptance examples.** The [consistency tests](semantics/consistency-tests.md) supply scoped synthetic cases for relation direction, type/role, aggregation/SoS, interface/coupling, model/referent, control/authority, time/identity and status. Treat an unresolved or unsupported inference as an evidence task, not automatically a negative class. They are documented desk checks, not executable reasoner rules or empirical validation. Implementation-specific checks and code migrations require separate owner review.

## 19.11 Competency questions: what the ontology should let us answer

A research-grade ontology is best judged through concrete queries rather than only diagram aesthetics. Its first operational release should support at least these:

1. **Composition:** Which elements are strict structural parts of the SoI in the released configuration, and which are merely external suppliers or members of an organization?
2. **SoS independence:** Which constituents retain separate management and useful operation outside the wider mission, and what evidence establishes this?
3. **Interface interoperability:** Which systems exchange which operands, through which ports, protocols, contracts, and operating modes?
4. **Dependency cascades:** Which high-priority functions may be lost if a common prerequisite fails, after accounting for redundancy and scenario assumptions?
5. **Control and governance:** Who actuates the relevant variable, who commands operators, who sets rules, and who is accountable for assurance?
6. **Requirement coverage:** Which requirements lack an allocated realizing element, an acceptance criterion, verification evidence, or validation evidence for the current baseline?
7. **Hazard exposure:** Which hazards threaten which capabilities, what mitigation mechanisms exist, and which claims remain provisional?
8. **Model validity:** Which models are appropriate for a particular decision and scenario, and which use cases are explicitly excluded?
9. **Boundary sensitivity:** How do the classification and analysis change when external providers are moved inside or outside the SoI boundary?
10. **Temporal evolution:** Which components, interfaces, authorities, assumptions, or risk claims changed between two architecture baselines?
11. **Stakeholder disagreement:** Which claims are contested across viewpoints, and what evidence would distinguish competing descriptions?
12. **Method selection:** Which modeling, simulation, optimization, control, human-factors, and assurance methods fit a given system/question pair?
13. **Cross-domain analogy:** Which apparently dissimilar natural and engineered systems share an interaction pattern or mathematical structure without being the same type of thing?
14. **Knowledge gaps:** Which analytical conclusions rely on unobserved states, weakly identified parameters, or outdated evidence?

A practical scoring scheme can measure *query answerability*, *traceability coverage*, *semantic contradiction rate*, *classification agreement*, and *maintenance cost*. None of these reduces to the sheer number of predicates. Ontological usefulness comes from **well-defined semantics and appropriate evidence**.

## 19.12 Alignment with established modeling and knowledge standards

A custom YAML profile is useful as a neutral interchange or implementation sketch; long-term interoperability calls for explicit transformations into established standards and ontologies. The following are **candidate alignments**, not claims of drop-in equivalence:

| Established resource | Potential role | Caution |
|---|---|---|
| **SysML v2 / KerML** \[[R23](../part-5-references/23-bibliography.md#r23)\] | Architecture definitions/usages, parts, ports, connections, allocations, actions, requirements, verification cases | Map terms to the actual metamodel; this YAML is not SysML v2 syntax |
| **OWL 2** \[[R17](../part-5-references/23-bibliography.md#r17)\] | Class/property semantics, inverses, disjointness, and selected reasoning | Incorrect transitivity or identity axioms create false deductions |
| **SKOS** \[[R18](../part-5-references/23-bibliography.md#r18)\] | Facet concepts, definitions, hierarchy/navigation, vocabulary mappings | `skos:broader` is not automatically formal `subClassOf` |
| **PROV-O** \[[R19](../part-5-references/23-bibliography.md#r19)\] | Evidence lineage, agents, activities, attribution and derivation | Attribution does not establish factual truth |
| **SHACL** \[[R20](../part-5-references/23-bibliography.md#r20)\] | Cardinality, required links, type and value constraints on graph data | Shape conformance is not proof of adequacy or safety |
| **OWL-Time** \[[R21](../part-5-references/23-bibliography.md#r21)\] | Valid-time intervals, events, temporal relations | Distinguish real and simulated time axes |
| **SOSA/SSN** \[[R22](../part-5-references/23-bibliography.md#r22)\] | Sensors, observable properties, observations, actuations and results | An observed value requires feature-of-interest and time/context |
| **ISO/IEC/IEEE 15288** \[[R8](../part-5-references/23-bibliography.md#r8)\] | Lifecycle and governance of engineering processes | The standard is not itself a universal ontology schema |

**Suggested development pattern:** begin with the domain-neutral ontology and controlled axes; implement the core graph and evidence model; validate with several cross-domain exemplars; then create explicit mappings for SysML v2 and RDF/OWL ecosystems. Preserve the original assertion IDs so model transformations, exports, and successive refinements remain auditable.

---

# A Unified Taxonomy of Systems

## Table of contents

**Part I — Conceptual foundations**

- [1. What counts as a system?](#1-what-counts-as-a-system)
  - [1.1 Formal definition and criteria for systemhood](#11-formal-definition-and-criteria-for-systemhood)
  - [1.2 Complementary views and working vocabulary](#12-complementary-views-and-working-vocabulary)
  - [1.3 Extended formal representation](#13-extended-formal-representation)
  - [1.4 A relational or network representation](#14-a-relational-or-network-representation)
- [2. Rules for constructing the taxonomy](#2-rules-for-constructing-the-taxonomy)
  - [2.1 Ontological and semantic principles](#21-ontological-and-semantic-principles)
  - [2.2 Epistemic and representational principles](#22-epistemic-and-representational-principles)
  - [2.3 Methodological principles](#23-methodological-principles)
  - [2.4 Shared assertion contract](#24-shared-assertion-contract)
- [3. Formal foundations of the taxonomy and three layers](#3-formal-foundations-of-the-taxonomy-and-three-layers)
  - [3.1 From systemhood to classification and analysis](#31-from-systemhood-to-classification-and-analysis)
  - [3.2 Three layers and their proper interpretation](#32-three-layers-and-their-proper-interpretation)

**Part II — The 13-axis taxonomy**

- [Axis 1. Origin and genesis](#axis-1-origin-and-genesis)
- [Axis 2. Composition, substrate, and constitutive elements](#axis-2-composition-substrate-and-constitutive-elements)
- [Axis 3. Function, purpose, and capability](#axis-3-function-purpose-and-capability)
- [Axis 4. Engineering context and system-of-interest role](#axis-4-engineering-context-and-system-of-interest-role)
- [Axis 5. Scale, aggregation, and level of resolution](#axis-5-scale-aggregation-and-level-of-resolution)
- [Axis 6. Architecture, topology, and organization](#axis-6-architecture-topology-and-organization)
- [Axis 7. Boundary, openness, and environmental coupling](#axis-7-boundary-openness-and-environmental-coupling)
- [Axis 8. Dynamics and mathematical behavior](#axis-8-dynamics-and-mathematical-behavior)
- [Axis 9. Complexity, emergence, and adaptation](#axis-9-complexity-emergence-and-adaptation)
- [Axis 10. Control, agency, autonomy, and governance](#axis-10-control-agency-autonomy-and-governance)
- [Axis 11. Evolution, change, and lifecycle](#axis-11-evolution-change-and-lifecycle)
- [Axis 12. Criticality, value, assurance, and consequences](#axis-12-criticality-value-assurance-and-consequences)
- [Axis 13. Observability, modelability, identifiability, and uncertainty](#axis-13-observability-modelability-identifiability-and-uncertainty)

**Part III — Applying the taxonomy**

- [14. An operational classification procedure](#14-an-operational-classification-procedure)
- [15. Crosswalk: system questions, characteristics, and methods](#15-crosswalk-system-questions-characteristics-and-methods)
- [16. Case studies: applying all 13 axes](#16-case-studies-applying-all-13-axes)
- [17. Additional cross-domain examples](#17-additional-cross-domain-examples)

**Part IV — Formal ontology and implementation**

- [18. A browsing hierarchy to complement the 13 axes](#18-a-browsing-hierarchy-to-complement-the-13-axes)
- [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#19-ontological-relations-distinctions-and-a-machine-readable-systems-knowledge-model)
- [20. Where the framework may still need more dimensions](#20-where-the-framework-may-still-need-more-dimensions)
- [21. Development roadmap for a research-grade taxonomy](#21-development-roadmap-for-a-research-grade-taxonomy)

**Part V — Foundations and references**

- [22. Intellectual lineage: what is borrowed and what is proposed](#22-intellectual-lineage-what-is-borrowed-and-what-is-proposed)
- [23. Source bibliography and further reading](#23-source-bibliography-and-further-reading)
- [24. Glossary of potentially ambiguous terms](#24-glossary-of-potentially-ambiguous-terms)
- [25. Closing synthesis](#25-closing-synthesis)

---

## Executive summary

A single branching tree is inadequate for classifying all systems. A watershed, aircraft, hospital, economic market, algorithm, and regional power grid differ in many *simultaneous* ways. A useful general framework therefore needs four mutually supporting components:

1. **A formal definition and minimal scoped representation:** an identifiable organized whole described through elements, relationships or constraints, and a boundary under a stated context.
2. **A common ontology:** typed entities, relationships, properties, contexts, assertions and permitted inferences.
3. **A multidimensional taxonomy:** a profile of system characteristics using explicitly constrained facets that need not be mutually exclusive.
4. **Modeling and analysis:** evidence-backed, purpose-specific representations and methods for scientific and engineering questions.

Twelve construction principles govern semantics, evidence, and methodological quality. The definition does not require all thirteen axes to apply or be known.

This framework groups **13 primary axes** into three layers:

| Layer | Axes | Key question |
|---|---|---|
| **A. System identity** | 1. Origin; 2. Composition; 3. Function; 4. Engineering context | What is the system, what is it made of, and what does it do? |
| **B. Structure, behavior, and organization** | 5. Scale; 6. Architecture; 7. Boundary/coupling; 8. Dynamics; 9. Complexity; 10. Control/agency/governance; 11. Evolution/lifecycle | How is it organized, connected, regulated, and changed over time? |
| **C. Engineering and analytical assessment** | 12. Criticality/value/assurance; 13. Observability/modelability/uncertainty | How should it be evaluated, modeled, designed, assured, or improved? |

**Important qualification:** These are 13 *umbrella axes*, not 13 perfectly independent mathematical variables. Within each axis, some of the subdimensions are independent (for example, discrete-versus-continuous and deterministic-versus-stochastic). Therefore, the classification is best implemented as a **typed, multi-label profile**, not as a forced choice of exactly one leaf from every branch.

### What this framework is for

- **Systems science:** compare general patterns across physical, biological, ecological, social, computational, and organizational systems.
- **Systems engineering:** identify a system of interest; define boundaries, architecture, requirements, interfaces, lifecycle, assurance obligations, and stakeholder value.
- **Systems analysis:** formulate questions; choose suitable models; evaluate alternatives, uncertainty, behavior, sensitivity, resilience, and trade-offs.
- **MBSE and ontology engineering:** provide a controlled vocabulary that can be translated into relationships, properties, constraints, viewpoints, and machine-readable profiles.

### What it is not

It is not a universal claim that all systems have a designer, intention, controller, owner, or measurable objective. These attributes can be **absent**, **unknown**, **contested**, or **not applicable**. Nor does assigning a class establish a quantitative property without evidence. Labeling a system “complex,” “resilient,” or “autonomous” should prompt further definition and testing.

---

# Part I — Conceptual foundations

## 1. What counts as a system?

### 1.1 Formal definition and criteria for systemhood

> **System.** An identifiable whole constituted by one or more elements organized through relationships or constraints, distinguishable from its environment under a specified context and level of resolution.

This is the proposed domain-neutral definition used throughout this framework. It applies to physical, biological, social, computational, institutional, processual, and abstract systems. It does not require a designer, intention, physical enclosure, measurable objective, input/output exchange, temporal dynamics, feedback, centralized control, adaptation, or emergence. These are **classifiable characteristics**, not necessary conditions of systemhood.

**Systemhood and the system of interest are distinct.** A referent can exist independently of an analyst's representation. A *system of interest* (SoI) is a particular referent selected for inquiry; its analyzed elements, boundary, organization, and descriptive resolution are qualified by the inquiry. A system's identity is established by a stated continuity or individuation criterion rather than by equality of its current parts or labels. Multiple descriptions may concern the same referent; multiple incompatible interpretations may also be retained as hypotheses. Neither situation makes the referent identical to a model.

#### Minimal formal representation

Let $s$ denote a candidate referent and $q$ a declared inquiry context (question, viewpoint, level of resolution, and relevant horizon or conditions). Let $U_q$ be a declared universe of eligible elements and $B_{s,q}$ a boundary/membership policy delimiting the candidate whole. The **minimal scoped representation** is

$$
\boxed{\mathcal S^0_{s,q}=(E_{s,q},R_{s,q},B_{s,q})}.
$$

For compactness, the variables **E**, **R**, and **B** below suppress the indices:

- **E** — the nonempty collection of constitutive elements at the selected resolution;
- **R** — typed organizing relationships, operations, or constraints on the elements; the representation may also capture boundary-crossing relationships to external entities;
- **B** — the membership policy that distinguishes included elements from the surrounding context.

In the simplest, crisp-boundary case, take $B:U_q\to\{0,1\}$, where 1 denotes inclusion. Then

$$
E_B=\{e\in U_q\mid B(e)=1\}.
$$

The proposed admissibility criterion is

$$
\begin{aligned}
\operatorname{AdmissibleSystemView}_q(E,R,B)\iff {}&
E\ne\varnothing \\
&\land E=E_B \\
&\land\operatorname{Organized}_q(E,R).
\end{aligned}
$$

Here `Organized` means that at least one relevant relationship, operation, or constraint contributes to specifying or explaining the whole's constitution, permitted configurations, collective structure, behavior, or identity. Mere co-listing, a shared label, or an arbitrary relation introduced only to make a set connected does not by itself establish organization. The relationship or constraint may be empirical (e.g., physical dependence) or specified (e.g., algebraic operations and axioms); it need not be a causal mechanism or a material flow.

This is an **explicit modeling criterion for admissible system descriptions**, not a mechanically decidable universal theory of existence. The organization predicate is a declared semantic commitment whose domain-specific evidence and operational definition must be supplied; it is not proven merely by writing a tuple. A particular classification of a real-world referent as a system can remain provisional until that criterion is adequately supported. The crisp membership equation is one special case: competing boundaries, context-dependent memberships, uncertain knowledge about membership, and graded boundaries can be represented explicitly by alternative policies, qualified assertions, or suitable extensions. An unknown membership claim is not the same as exclusion. The default profile assumes nonempty constitution; special degenerate formal structures may require an explicit extension.

![An illustrative system boundary showing internal elements, organizing relationships and an external entity linked by an interface.](img/01-system-boundary.svg)

*Figure 1. The minimal core is a distinction at a stated resolution, not necessarily a physical enclosure. Dashed boundaries denote the chosen membership policy; relationships, interfaces, and actual exchange are different concepts.*

#### Boundary cases and counterexamples

| Candidate description | Why it does or does not satisfy the proposed criterion |
|---|---|
| Arbitrary list of unrelated items | Mere inclusion in a list is insufficient; a meaningful organizing relation or constraint has not been established. |
| Ecosystem | Biotic and abiotic elements interact through ecological and physical mechanisms; no designer or central controller is required. |
| Mathematical group | Elements, an operation, and defining axioms specify an abstract organized whole; matter and temporal behavior are not required. |
| Hospital care-delivery process | Constitutive roles, activities, information and handoffs organize a processual and sociotechnical referent; stakeholder purposes may differ. |
| A black-box controller represented as one element | May qualify at the chosen resolution when its internal organization or specified behavior is justified; abstraction does not entail an absence of organization. |
| A simulation of an ecosystem | May be a computational system in its own right, but its ecological referent and its computational realization must not be identified with one another. |

The objective is not to declare whether every imaginable collection is intrinsically a system. It is to require analysts to make the constitution, organization, boundary, and context that justify the system interpretation explicit. See Rule 12 for testing boundary cases and Section 19 for operational ontology semantics.

### 1.2 Complementary views and working vocabulary

A system can be described through several complementary views. Its **composition** identifies elements, including components that may themselves be systems when examined at a finer scale. Its **relational or network structure** describes how those elements are linked, organized, or constrained; topology alone does not establish that material, energy, information, or value actually flows along each connection. Its **process and flow structure** identifies exchanges, transformations, accumulation, and feedback across elements and the system boundary. Its **dynamic description** addresses states, events, transitions, operating regimes, and the history that may influence future behavior. Its **informational description** addresses stored records, encoded rules, learned representations, and the knowledge used by participating agents, where such concepts are meaningful. Finally, its **context** identifies environmental conditions, interfaces, stakeholders, constraints, and the inquiry for which the boundary was drawn.

These views are related but not interchangeable. **Structure** specifies possible arrangements and pathways; **flows** describe what passes through them; **state** describes the system at a chosen instant or interval; **history** records earlier events or transitions; and **knowledge** refers to information that can inform interpretation or action, not merely to the observer's description of the system. A causal dependency is not automatically an interface, a network link is not necessarily a flow channel, and an individual component's behavior does not necessarily determine the behavior of the whole without considering interactions. The taxonomy keeps these distinctions explicit so that different scientific and engineering models can describe the same system without being mistaken for identical representations.

The following terms form the working vocabulary of the framework. Their meanings are intentionally broad enough for cross-domain use, while remaining precise enough to support engineering classification and analysis.

| Term | Working definition | Example |
|---|---|---|
| **System** | An identifiable whole constituted by elements organized through relationships or constraints (Section 1.1). | Hospital care-delivery process, ecosystem, or formal logical system. |
| **System of interest (SoI)** | The particular whole selected for inquiry, design, operation, or assessment, with a declared question and scope. | A hospital's medication-delivery process, from order to administration. |
| **Element** | A distinguishable constituent at the chosen level of resolution; it may be physical, biological, computational, social, or conceptual. | Nurse, barcode scanner, database, dosage rule. |
| **Subsystem / recursive component** | A system treated as a constituent in a scoped structural or functional decomposition of a parent system, with its own elements, relationships and boundary; behavior may be applicable. | An order-validation service with its own rules, modules, and interfaces. |
| **Composition / decomposition** | The part–whole organization of a system and the analytical choice to resolve an element into finer-scale constituents; not every association is a part–whole relation. | A pharmacy service decomposed into ordering, dispensing, and delivery functions. |
| **Relationship** | A typed association between elements, such as connection, dependency, membership, control, or causal influence; relationships need not carry a flow. | A prescription's authorization depends on a clinician's credential. |
| **Network / topology** | The pattern of nodes and typed links, including direction, connectivity, clustering, or hierarchy, without by itself specifying dynamic behavior. | Wards connected to a central medication-ordering service. |
| **Structure / architecture** | The organization of components, functions, interfaces, allocations, and governing design constraints; architecture is generally richer than topology alone. | Distributed ward devices connected to a shared clinical platform. |
| **Flow / exchange** | Movement or transfer of matter, energy, signals, information, resources, or value between elements or across a boundary; its type and units must be identified. | Medication packages move to a ward; administration records reach a database. |
| **Stock / accumulation** | A quantity retained or accumulated over an interval, potentially changed by inflows, outflows, generation, or consumption. | Number of medication doses awaiting dispensing. |
| **Boundary** | The rule distinguishing what is inside the SoI from what is outside it for the chosen inquiry; boundaries can be physical, functional, organizational, or conceptual. | Include ward dispensing and administration; exclude upstream drug manufacturing. |
| **Environment / context** | External entities, conditions, constraints, and interacting systems that influence, or are influenced by, the SoI. | Patient population, regulations, suppliers, utility services. |
| **Interface** | A defined point, channel, contract, or procedure by which systems or elements interact or exchange something; interfaces may be internal or external. | HL7/FHIR message exchange, electrical connector, or human handoff. |
| **Coupling / dependency** | The extent to which changes or failures in one element or system affect another, with the particular mechanism and operating conditions specified. | A network outage prevents remote prescription verification. |
| **Process / activity** | An ordered or condition-dependent set of actions or transformations through which a system operates. | Validate an order, dispense a dose, verify identity, administer it. |
| **Function** | A specified or attributed transformation, operation, or causal role performed by a system; a function does not always imply a designer's intention. | Verify that an order meets a dosage rule. |
| **Purpose / objective** | A desired or attributed end pursued by a designer, operator, agent, or stakeholder; it may be absent, plural, or contested. | Reduce preventable medication-administration errors. |
| **Capability** | An ability to achieve a defined effect under stated resources, conditions, and performance expectations. | Deliver the correct medicine to the intended patient within the required window. |
| **State** | A representation of the variables or conditions needed to characterize the system at a selected time and level of detail. | Current queue length, order status, and inventory level. |
| **Event / transition** | An occurrence or rule-governed change that moves a system between states or operating modes, possibly triggered by actions or disturbances. | A verified order moves from *pending* to *released*. |
| **Behavior / dynamics** | The pattern by which states, outputs, interactions, and performance change with time, inputs, and environmental conditions. | A staffing shortage increases queueing delays and exception handling. |
| **History / trajectory** | An ordered record of earlier states, events, actions, or configurations; it can matter when the present state alone does not explain subsequent behavior. | An audit trail of checks, overrides, and prior dispensing events. |
| **Information / knowledge / memory** | Recorded data, encoded rules, learned representations, or retained experience used by components or agents; distinguish these from knowledge held only by an external analyst. | Interaction rules in software and a pharmacist's clinical expertise. |
| **Feedback / control** | Influence of measured or inferred system conditions on subsequent actions, decisions, or operating behavior. | An inventory alert triggers replenishment or reassignment. |
| **Constraint / invariant** | A condition restricting permitted configurations or behavior; an invariant must hold throughout the stated regime, while a requirement may still be violated. | A dose limit in a validation rule; an audited identity-check requirement. |
| **Input / output / outcome** | Conditions, resources, or signals entering a system; responses or products leaving it; and consequential effects, which may extend beyond the boundary. | Input: prescription; output: dispensed dose; outcome: treatment delivered safely. |
| **Time horizon / operating regime** | The interval, temporal resolution, and circumstances within which a description or assertion is intended to apply. | Peak shift operations versus a month-long staffing disruption. |
| **Stakeholder / agent** | A person, group, or decision-making entity with interests, responsibilities, influence, or exposure to system consequences; not every element is an agent. | Patient, pharmacist, nurse, regulator, hospital administrator. |
| **Model / representation** | A selective formal, computational, physical, or conceptual description built for a stated use, with explicit assumptions and exclusions. | Process map, queueing simulation, digital twin, state-transition model. |
| **Evidence / provenance** | Observations, records, analyses, and source information supporting a claim, including how and when that support was obtained. | Audit logs and test results substantiating an interface-performance claim. |
| **Enabling system** | A separate system that supports the creation, deployment, operation, maintenance, or retirement of another system. | Training organization, test facility, or medicine supply chain. |

The choice of **scale is recursive**: a scanner is an element of a clinical workflow but may itself be analyzed as a system of sensors, processors, software, interfaces, and power supplies. Conversely, the clinical workflow may be one element of a hospital service, which may participate in a regional healthcare system. Thus an **element** is a contextual constituent, a **subsystem** is a system in a scoped part–whole relation to a parent, and a **system of interest** is a system selected for inquiry. Systemhood is not a fixed rank in a hierarchy of sizes.

A system description also need not contain every term in the table. An abstract logical system may have no physical flows; an ecosystem may have no centralized controller or declared purpose; a short-lived static representation may require no meaningful transition history. A complete **working description** is one that states the relevant distinctions, identifies omissions, and provides enough structure to answer the question at hand—not one that fills every possible field regardless of applicability.

### 1.3 Extended formal representation

The minimal view of Section 1.1 can be extended where a question demands additional modeling commitments. A useful, deliberately broad template is:

$$
\mathcal{S}^{\mathrm{ext}}_{s,q}=\bigl(E,R,B,D,\Phi,X,U,Y,F,G,K,H,C,T\bigr)
$$

Here **s** identifies the referent, **q** denotes the particular inquiry or viewpoint, and **E, R, B** are the minimal core. The remaining entries extend that core, as applicable. The terms group into composition and boundary (**E, R, B, D**), exchange and dynamics (**Φ, X, U, Y, F, G, T**), and information and context (**K, H, C**):

- **E:** elements or entities included at the selected scale;
- **R:** typed organizing relationships, operations and constraints, including network links, causal dependencies, functional allocations, and interfaces;
- **B:** boundary and membership criteria that separate the SoI from its environment;
- **D:** optional recursive decomposition that maps a selected element to a more detailed subsystem description;
- **Φ:** typed flows or exchanges along relevant pathways and across the boundary, where applicable;
- **X:** state space used to distinguish relevant conditions or configurations;
- **U:** inputs, interventions, external actions, and disturbances;
- **Y:** outputs, observations, or outcomes addressed by the model;
- **F:** the state-transition, process, or evolution rule;
- **G:** the observation or output relation linking conditions to recorded or experienced effects;
- **K:** information, encoded knowledge, rules, or memory represented *within* the system, where meaningful;
- **H:** relevant ordered history of events, prior states, transitions, or configurations;
- **C:** environmental context, constraints, external actors, assumptions, and operating conditions;
- **T:** the temporal index, event order, or other ordering structure.

This expression is a **descriptive schema**, not a claim that the 14 entries are ontologically independent or required in every domain. For example, internal memory may already be included in the state **X**; the network topology can be derived from **R**; and the relevant portion of a historical record **H** may be summarized into state variables. **K** does not imply that every system possesses human-like knowledge, and it must not be confused with the analyst's evidence *about* that system. The model should specify which terms are actual constituents, which are properties, and which are choices made for description or analysis.

For systems whose evolution is represented in discrete time, one illustrative dynamic form is:

$$
x_{t+1}=F(x_t,u_t,w_t;k_t,h_t,\theta),\qquad
y_t=G(x_t,u_t,v_t;\theta)
$$

Here **w** and **v** represent process and observation disturbances, **θ** denotes model parameters, **k** represents relevant encoded knowledge or decision rules, and **h** represents a relevant history or memory summary. If **x** is defined as a complete state that already contains the necessary memory and rules, the separate **k** and **h** arguments can be omitted. For history-dependent systems, a record may be updated as events occur; for example:

$$
h_{t+1}=\mathrm{append}(h_t,\eta_{t+1},x_{t+1})
$$

where **η** denotes an event (distinct from the element symbols **eᵢ** and set **E**). This represents one possible event-history record, not a claim that all systems retain a complete log. Many models instead use aggregated memory, delayed states, or a finite set of sufficient statistics.

For a quantitatively modeled, conserved stock of kind **k** at element **i**, flows can be related to accumulation by a balance equation:

$$
z_i^{(k)}(t+1)-z_i^{(k)}(t)
=\sum_j\phi_{ji}^{(k)}(t)-\sum_j\phi_{ij}^{(k)}(t)+s_i^{(k)}(t)
$$

where **φ** denotes quantities transferred per modeled time step and **s** represents locally generated, consumed, or externally supplied quantity under the adopted accounting convention. This is appropriate for selected conserved or accounted-for resources, **not** for every informational, causal, or organizational relationship. A network link may exist without any flow during the interval, and different flow types require different semantics and units.

Recursive decomposition can be expressed schematically as:

$$
e_i\in E(\mathcal S^{\mathrm{ext}}_{s,q}),\qquad D(e_i)=\mathcal S^0_{e_i,q^{\prime}}
\quad\text{when }e_i\text{ is analyzed as a subsystem.}
$$

The subsystem view uses its own resolution/context $q^{\prime}$, elements, relations and boundary; interfaces and further decomposition can be added where applicable. This is a change in resolution, not proof that each component is operationally independent or that every nested arrangement qualifies as a *system of systems*. The decomposition stops at the level needed for the inquiry; it need not continue to fundamental physical particles or the smallest organizational roles.

A deterministic, static, social, biological, or conceptual system may require a different or much simpler formalization. **These expressions specify optional modeling commitments, not a universal physical law or metaphysical definition of a system.**

### 1.4 A relational or network representation

Many systems can also be represented as a typed graph:

$$
\mathcal{G}=(V,E_g,\tau_V,\tau_E)
$$

where **V** is a set of nodes, **E₍g₎** is a set of relationships, and **τ** assigns node and relationship types. Nodes might represent pumps, people, business units, or species; relationships might be energy flows, information transfers, authority links, or ecological dependencies. In this equation, **E₍g₎** is the graph-edge set, distinct from the element set **E** used above.

Direction, weight, time dependence, and multiple relation types can be added when supported by evidence. **R** in the general system schema is broader than graph edges: a requirement involving three components, a conditional control rule, or an institutional obligation may need a typed, qualified, or n-ary relation rather than a single unqualified link. A graph makes connectivity explicit, but network structure alone does not specify actual flows, dynamics, resource balances, knowledge, or transition history. These must be modeled separately when they matter to the question.

## 2. Rules for constructing the taxonomy

The taxonomy serves three complementary tasks: **recognizing comparable kinds of systems**, **describing particular systems**, and **supporting scientific or engineering judgments**. These tasks are not interchangeable. A classification rule specifies how a claim is formed or interpreted; it does not establish its truth. The twelve foundational principles are organized into three complementary groups: ontological and semantic, epistemic and representational, and methodological. These are proposed design principles informed by systems science, systems engineering, and ontology practice, rather than verbatim normative requirements of any standard [R1–R3, R17–R20].

![Twelve construction principles arranged into ontological and semantic, epistemic and representational, and methodological groups.](img/02-construction-principles.svg)

*Figure 2. Construction principles clarify what is meant, how claims are supported, and how the vocabulary is tested and maintained.*

### 2.1 Ontological and semantic principles

**Rule 1 — Ontological distinction.** Distinguish an entity, its kind, role, attributes, relationships, and judgments about it.

- A **class** has defining membership conditions; an **individual** has an identity criterion; a **role** expresses contextual participation; an **attribute** characterizes an entity or relationship. “Aircraft” is a class, an identified airframe is an individual, “lead aircraft” is a mission role, and engine count is a configuration-dependent property. Roles may change or coexist without a change of individual identity. Use distinct type, role, and property assertions (Section 19).
- Separate descriptive and evaluative statements. “Distributed,” “nonlinear,” and “stochastic” characterize a structure or behavior under stated assumptions; “safe enough,” “acceptable,” and “efficient enough” require criteria, context, and often stakeholder values. A measured failure rate is not a demonstration of compliance with a safety requirement.
- Separately represent observations, model-based inferences, stakeholder interpretations, hypotheses, requirements, prescriptions, preferences, and decisions. A routing policy currently in use differs from a claim that the authority is legitimate, a requirement for continuity of service, and a judgment that the architecture is preferable. For an evaluation, record its criterion, threshold, scenario, pertinent stakeholders, and decision authority. Contested norms need not be encoded as natural facts [R11, R14–R17, R24].

**Rule 2 — Context and scale.** Declare the inquiry, referent, boundary, viewpoint, level of resolution, and basis for aggregation before assigning labels.

- Specify the scientific explanation or decision sought, SoI identity, included and excluded entities, stakeholders, horizon, and environmental context. A city can be analyzed as a habitat, transportation network, jurisdiction, or energy system; alternative boundary interpretations should be retained until their consequences are understood. Perspective does not make all claims equally valid [R3, R6, R14].
- Distinguish kind from level of organization. A flight controller is a system in its own right and a subsystem in an aircraft study. Size, number of constituents, budget, and geographical reach are not sufficient for system-of-systems status; assess meaningful operational and managerial independence where the SoS classification is proposed [R4].
- State the aggregation operation, dimensional scale, and unresolved mechanisms whenever drawing conclusions across levels. A redundant assembly may be more available than its components, and averages may conceal local vulnerability. Neither upward inference from parts to a whole nor downward inference from a whole to its parts is automatically justified. Document coarse-graining assumptions and losses of resolution.

**Rule 3 — Faceted classification.** Permit multiple labels and declare each subfacet's exclusivity, exhaustiveness, and cardinality.

- A hospital may be a service, enterprise, sociotechnical system, and constituent of a larger arrangement; a cyber-physical model may have continuous dynamics and discrete events. Preserve compatible secondary labels. Distinguish intended overlap, permissible overlap, and overlap arising from unclear definitions.
- For a declared classification universe $U$, disjointness and exhaustiveness are different conditions:

$$
A_i\cap A_j=\varnothing\quad(i\ne j),
\qquad
\bigcup_i A_i=U.
$$

Neither condition follows from sibling indentation or applies universally to the thirteen umbrellas. Declare whether the value set is exhaustive, disjoint, overlapping, or conditional in the relevant scope; specify zero-or-one, exactly one, many, or other cardinality constraints. If a particular application needs a primary label, state the selection rule and retain additional labels. Use separate subdimensions when a compound label would obscure independent properties.

**Rule 4 — Hierarchy and inheritance.** Use genuine type hierarchies locally and grant inference only to explicitly defined semantic relations.

- Level 1 is an umbrella axis, Level 2 a family of distinctions, and Level 3 a taxon, value, or more specific descriptor. A browsing hierarchy is not automatically a logical class hierarchy; its broader concepts, functions, parts, and operating regimes must not all be treated as subclass edges.
- Distinguish `specializes` / `subclass_of`, `instance_of`, `structural_part_of`, `member_of`, `participates_in`, and other qualified relations. A turbine specializes a rotating-machine class; turbine T17 instantiates the turbine class; its rotor is a structural part; a technician belongs to a team and participates in a repair. Only the first is subclasshood. SoS constituents are not automatically tightly integrated subsystems.
- For genuine extensional class inclusion, the justified inference is

$$
A\subseteq B\quad\Longrightarrow\quad
\forall x\,(A(x)\Rightarrow B(x)).
$$

The converse does not follow. A typical property of a parent class does not become a universal restriction of every child unless justified. An unverified design assumption or prototype performance expectation is not a hard inherited fact. Scope and time qualifications must be compatible before inferring compositional relations across levels [R17, R18].

**Rule 5 — Relational semantics.** Give each relation a semantic contract and require evidence appropriate to the inference.

- Specify definition, subject domain, object range, direction, inverse if any, required context and valid time, evidence, cardinality and permitted logical consequences. When relevant, declare symmetry, asymmetry, transitivity, reflexivity, or functionality. A connection is not necessarily an exchange; ownership does not entail governance; operational dependency does not automatically establish causality. A n-ary relation must retain all participants and qualifiers needed for interpretation (Section 19.3–19.5).
- Distinguish association, connectivity, influence, dependence, and causation. A directed graph edge or correlation does not demonstrate a causal effect. Support a stronger causal assertion with a plausible mechanism, appropriate temporal ordering, and where feasible intervention, counterfactual analysis, or other defensible identification strategy. Consider confounding, selection effects, alternative paths, and the operating conditions in which the dependency applies. A hospital may depend on grid power in nominal operation but retain service for a bounded interval on backup generation.
- Use the weaker relation when evidence does not support the stronger one. A semantic contract defines allowable inferences; it does not supply empirical evidence that the relation holds.

**Rule 6 — Domain neutrality.** Do not impose human intention, a designer, centralized control, ownership, or a universal objective on every system.

- Distinguish intended purpose, attributed function, observed effect, capability, and measured performance. A river transports sediment without having been designed as a transportation service; biological function may be interpreted as causal role or evolutionary contribution; a social institution may embody conflicting purposes.
- Allow plural, absent, contested, unknown, and inapplicable purposes, governance and agency in the appropriate context. For engineered systems, distinguish the design intention, actual operation, and emergent use. Treat natural regulation and technical feedback separately from social agency and institutional authority.

### 2.2 Epistemic and representational principles

**Rule 7 — Model–referent separation.** Distinguish a real, conceptual, or specified referent from the artifact or abstraction used to represent it.

- Record the referent and model identifiers, intended use, model family, resolution, assumptions, selected and omitted mechanisms, calibration and validity domain. A deterministic simulation can describe a stochastic process under assumptions; a graph omits some dynamics; a linearization can approximate a nonlinear process locally. These are representation choices, not proofs about the referent.
- A simulation of an ecosystem can itself be a computational system, but its substrate, state and validity properties do not thereby transfer to the ecosystem. Design specifications also differ from their implemented configurations. Justify any inference from model results to the referent with evidence and stated applicability [R12].

**Rule 8 — Epistemic integrity.** Preserve unknowns, explicit negation, applicability, knowledge-world assumptions, and uncertainty as different aspects of an assertion.

- Distinguish established, provisional, unknown (insufficient information), undetermined (not yet resolved), not applicable (meaningless for the scope), contested, and rejected or superseded claims. These are convenient human-facing outcomes, not necessarily one mutually exclusive enumeration: store **polarity**, **modality**, **applicability**, **evidence**, **review status**, and **limitations** as distinct fields. A missing label does not mean false. Do not manufacture a value to complete a profile. Where possible, document why a claim is unresolved and what would resolve it.
- State the knowledge-world policy for each relevant predicate and context. Under open-world reasoning, an absent ownership assertion is not proof of nonownership. A deliberately complete asset register can enforce a mandatory owner field without thereby establishing ownership of every worldly asset. Distinguish semantic consistency, closed-dataset completeness or shape validation, and empirical verification [R17, R20].
- Distinguish aleatory variability, epistemic uncertainty, and uncertainty in model structure or approximation. Use probability distributions, intervals, scenarios, bounded estimates, qualitative evidence, or other suitable representations only where justified. If a probability of a classification claim is meaningful, it may be modeled as $P(K\mid E,\mathcal I)$, where $K$ is the claim, $E$ is its evidence, and $\mathcal I$ are the assumptions; no numerical confidence is mandatory. Expert confidence, empirical frequency, and model-based posterior probability are not interchangeable. Truth status, evidence strength, uncertainty, and decision consequence remain separate [R27].

**Rule 9 — Evidential rigor.** Operationalize important terms, preserve measurements and units, and attach provenance to individual assertions.

- Define labels so competent analysts can usually apply them consistently under the same viewpoint and evidence. “Distributed” must identify what is distributed; “autonomous” the task, operating domain, delegation and fallback; “open” the exchanged operand and horizon; “complex” the relevant mechanism or observation. Use examples, counterexamples, measurement conventions, or a documented expert interpretation protocol. Do not invent universal thresholds for inherently contextual properties.
- Record the quantity, units, sampling interval, spatial resolution, measurement/calibration or estimation model, aggregation, uncertainty, and any classification threshold. “High reliability” without mission duration, a failure definition, duty cycle, and evidence has limited meaning. Bounded estimates, elicitation, and qualitative observations are acceptable when honestly distinguished from direct measurements.
- Attach the responsible analyst or agent, source/evidence identifiers, originating activity or method, rationale, record date, applicability, and review status to each consequential claim. Separate observed data, stakeholder statements, model-derived results, and design assumptions. Trace later changes in evidence to dependent claims, conclusions, requirements, and decisions [R19, R27].

**Rule 10 — Temporal and configurational validity.** Qualify claims by valid-time interval, operating conditions, system identity, and configuration.

- Maintain stable identifiers for systems, configurations, models, interfaces, assertions, and vocabulary terms. State the identity continuity criterion (e.g., serial asset identity, legal continuity, or continuity of a service). Preserve successive configurations and classification histories rather than overwriting past claims; version ontology semantics separately from referent configurations. Document migrations for split, merged, deprecated, or redefined terms.
- Differentiate **valid time**, **record/transaction time**, and **model or scenario time**. Distinguish an observed historical baseline from a planned change or simulated future. Review affected classifications after configuration changes, lifecycle transitions, and material environmental changes.
- Qualify stability, controllability, robustness, adaptation, capacity, autonomy and related behavioral claims by the input range, disturbances, initial conditions, operating mode, environmental regime, and performance criterion as applicable. Separate observed, predicted, specified, and desired behavior. Stability near one equilibrium, for example, does not warrant global stability; supervision needs can differ between nominal and degraded operation.

### 2.3 Methodological principles

**Rule 11 — Parsimony and utility.** Balance coverage, meaningful discrimination, and the practical consequences of classification.

- Introduce a global axis or subtype when it asks a recurring and distinct question, is definable and assessable, and improves comparison, explanation, communication, engineering decisions, or method selection. Avoid synonyms, redundant axes, arbitrary thresholds, and detail irrelevant to the inquiry. Prefer controlled domain extensions when a distinction applies chiefly to one specialty.
- Connect classifications to explicit scientific and engineering uses: boundaries, model choice, missing evidence, interfaces, requirements, alternative evaluation, assurance, and consequences. Do not mechanically associate one label with one analytical technique. Ask what the label licenses, what it does not establish, and what analysis or action changes because it is known. The thirteen umbrellas are a navigation decision, not a canonical count or proof of coverage.

**Rule 12 — Validation and refinement.** Test the vocabulary, inferential rules, and classification practice against diverse examples and review the results.

- Include ordinary, difficult, borderline and negative examples, spanning natural, technical, social, formal, and mixed systems: managed forest, digital twin, autonomous vehicle in fallback, informal economy, federated hospital service, formal mathematical structure, and evolving SoS. Use examples that should not satisfy a proposed label despite superficial similarities.
- Ask independent reviewers to classify the same well-described referents under the same evidence and scope. Investigate disagreement, ambiguity, semantic contradictions, classification burden, and inadequate discrimination; recognize genuine competing viewpoints. Agreement is evidence of usability, not truth.
- Evaluate coverage, reproducibility, interpretability, traceability, logical consistency, utility, and maintenance cost. Use competency questions and the layered validation strategy of Section 19.10–19.11 and maintain a versioned vocabulary and review process (Sections 20–21).

### 2.4 Shared assertion contract

The principles are implemented most coherently as qualified assertions, not bare labels. For example, a classification record may take the conceptual form

$$
a=\bigl(s,\alpha,k,q,b,\omega,\tau,E,\sigma,p\bigr),
$$

identifying the system, axis/subdimension, assigned class or value, inquiry, boundary/viewpoint, regime, validity interval, evidence, structured epistemic qualifiers, and provenance. A practical implementation can store related fields as separate linked objects; `σ` should distinguish polarity, modality, applicability and review status (Rule 8), and provenance can include record time (Rule 10). The tuple does not require every attribute to be applicable.

For example, “the regional emergency coordination network is collaborative” needs the identified network, constituent organizations, period, scenario, governance criterion, and basis of evidence. It can change to directed coordination under formally invoked emergency authority without losing constituent independence. Similarly, “the treatment process is closed” needs a named boundary, exchange operand, and time window; approximate closure to matter is compatible with energy exchange.

## 3. Formal foundations of the taxonomy and three layers

### 3.1 From systemhood to classification and analysis

The minimal system definition provides a common starting point; the ontology supplies typed entities, properties, predicates, axioms, and constraints; the taxonomy supplies a controlled, multi-label vocabulary of distinctions; and analytical models represent selected system phenomena for specific uses. These are complementary levels of specification, not a claim that all facets or empirical truths follow logically from the minimal core.

| Component | Formal role | Question answered |
|---|---|---|
| Definition | System kind and admissible scoped view $\mathcal S^0_{s,q}$ | What qualifies as a system or as a meaningful system description? |
| Ontology | Typed vocabulary, relations, contextual assertions and constraints $\mathcal K$ (Section 19.1) | What can be asserted, and what follows from explicitly defined semantics? |
| Taxonomy | Thirteen typed umbrella axes with subfacets and taxon values | In what respects does this system resemble or differ from others? |
| Modeling and analysis | Purpose-specific representational commitments and methods | How can behavior, structure, consequences, and alternative designs be explained or assessed? |

![Relationship among the system referent, formal definition, ontology, taxonomy, qualified profile, and analytical models.](img/03-formal-framework.svg)

*Figure 3. The referent remains distinct from its scoped representations, claims, and models. Evidence and analysis may revise the profile; an ontology or a model does not manufacture empirical facts.*

For an identified referent $s$ and inquiry context $q$, define the profile

$$
\mathcal P(s,q)=\langle A_1(s,q),\ldots,A_{13}(s,q)\rangle,
\qquad
A_i(s,q)\subseteq\mathcal A_i,
$$

where $\mathcal A_i$ is the collection of admissible qualified assertion records belonging to axis $i$ and $A_i(s,q)$ is the set recorded for that system and context. Each assertion identifies its subdimension, controlled value (or absence of an assigned value if unresolved or inapplicable), context, applicability, time, evidence, provenance and status. The field-level cardinality constraints of Rule 3 apply to subfacets, not indiscriminately to the whole axis. An empty set of recorded assertions says nothing by itself about truth or applicability.

The profile is not the referent's state and is not the system definition. Its values can be revised with new evidence even when the referent does not change. Many classifications cannot be inferred from $E,R,B$ alone: genesis (Axis 1) can depend on historical evidence, consequence and criticality (Axis 12) on stakeholder expectations and scenarios, and observability (Axis 13) on a specific measurement model. Classification therefore combines the core description with appropriate supplemental ontology commitments, evidence, and analysis (Section 14).

### 3.2 Three layers and their proper interpretation

![All thirteen axes grouped into the three layers.](img/04-axis-map.svg)

*Figure 4. Thirteen umbrella axes, grouped by the questions they answer. The groupings support navigation, not mutual exclusivity or mathematical independence.*

**Layer A: Identity** tends to be relatively stable within the chosen system boundary, although functions and composition can evolve. **Layer B: Characteristics** captures organization and behavior, often dependent on operating conditions. **Layer C: Assessment** is explicitly dependent on analytical objective, environment, regulatory obligations, stakeholder values, and available knowledge.

The structure follows the systems-science/engineering distinction in the SEBoK: systems science provides cross-domain principles; systems engineering applies systems approaches to engineered systems and their wider context [R1, R2, R3].

---

# Part II — The 13-axis taxonomy, Level 1 → Level 2 → Level 3


Equations throughout the axes describe suitable analytical models, not universal ontological laws. Some classifications are multi-label, viewpoint-dependent, or nonnumeric. Variables and applicability are specified locally; symbolic similarity across axes does not imply identical semantics.

## Layer A — System identity

## Axis 1. Origin and genesis

**Question:** *How did the system arise, and through what processes was its form established?*

This axis describes origins rather than material substrate or current purpose. It matters because evolutionary, intentionally engineered, and socially negotiated systems have different mechanisms of change and different degrees of available design authority.

**Level 1: Origin and genesis**

- **1.1 Naturally generated**
  - **1.1.1 Physical self-organization:** patterns arising through physical processes without intentional design; e.g., atmospheric circulation or a river drainage pattern.
  - **1.1.2 Biological evolution and development:** systems arising through reproduction, natural selection, ontogeny, and ecological interaction; e.g., a nervous system or coral reef.
  - **1.1.3 Spontaneous collective formation:** spontaneously arising patterns from many participants; e.g., pedestrian lanes or emergent trade networks.
- **1.2 Intentionally designed**
  - **1.2.1 Engineered artifact:** deliberately specified and realized technical arrangement; e.g., satellite, pump, database service.
  - **1.2.2 Designed institutional arrangement:** deliberately created roles, policies, and processes; e.g., a regulatory agency or hospital triage workflow.
  - **1.2.3 Designed abstract/formal system:** specified symbolic relations or rules; e.g., a logic calculus, protocol specification, accounting schema.
- **1.3 Co-evolved or hybrid**
  - **1.3.1 Human-modified natural system:** natural processes under intentional modification; e.g., managed forest, agricultural watershed.
  - **1.3.2 Evolutionary engineered system:** designed components subsequently altered by decentralized use, competition, and adaptation; e.g., the Internet ecosystem.
  - **1.3.3 Socially constructed and emergent system:** rules, norms, and relationships that emerge and are periodically redesigned; e.g., markets or professional communities.

**Caveats.** “Natural” does not mean untouched by humans; “social” need not mean centrally designed. A system can have a natural substrate, engineered components, and emergent collective behavior simultaneously. Genesis and the present mechanism of operation should be coded separately where possible.

**Analytical implications.** In intentionally engineered systems, requirement traceability and design verification are usually central. In evolved systems, causal inference, comparative analysis, field observation, evolutionary analysis, and adaptive management may be more useful.

The same *present-day composition* can be produced through quite different historical mechanisms. A river basin containing reservoirs and irrigation channels is physically and ecologically constituted, but its landscape may be formed through a combination of geomorphology, deliberate engineering, land-use policy, and unplanned settlement. Its classification therefore needs a **genesis history** rather than a single permanent label. Conversely, an artifact intentionally designed at its inception may acquire decentralized, emergent behavior when deployed in a large population. Design intent describes one causal influence on its formation; it does not guarantee continuing design control.

Four questions help distinguish origin classes: (1) What event or process produced the initial boundary and components? (2) Who, if anyone, deliberately specified a target configuration? (3) What subsequent selection, adaptation, or negotiation mechanisms altered the arrangement? (4) Which changes were planned, and which were unintended side effects? A manufacturing robot may be *designed* as a product, *configured* by an integrator, and *adapted* through local operating practices. These classifications concern different moments and causal processes and are not contradictions.

**Intentional design versus selection.** A population of competing technical standards can undergo variation, selective adoption, and retention even though individual protocols are deliberately designed. **Social construction versus centralized authorship.** Money, norms, and institutions may rely on collective recognition even when no single agent controls their full evolution. **Human modification versus full human control.** Managing a forest changes ecological boundary conditions without eliminating autonomous ecological processes. Do not equate “engineered” with “predictable” or “natural” with “uncontrolled.”

A useful *history-indexed* description separates the current configuration from the process that produced it:

$$
S(t)=\Phi\!\left(S(t_0),\,\{e_k\}_{t_0<t_k\le t},\,U_{[t_0,t]},\,E_{[t_0,t]}\right),
$$

where $S(t)$ is the configuration at time $t$, $e_k$ are discrete change events (design releases, migrations, regulatory decisions, disturbances), $U$ represents purposeful interventions, and $E$ denotes environmental influences. This is a *bookkeeping model*, not a universal physical law: the transition operator $\Phi$ must be specified or inferred for the system under study.

For event-oriented systems, the corresponding configuration-transition form is:

$$
C_{k+1}=T(C_k,e_k;\theta_k),
$$

where $C_k$ captures entities, relationships, rules, and boundary at configuration $k$. The parameter $\theta_k$ can encode design policy or selection environment. An engineer may know releases and approvals but not the unrecorded social events that shaped actual work practices.

If the research question concerns *the causal contribution* of an intervention, define a counterfactual outcome rather than assuming it from chronology:

$$
\Delta Y=Y\bigl(\mathrm{do}(U=u_1)\bigr)-Y\bigl(\mathrm{do}(U=u_0)\bigr).
$$

This is a causal estimand in an appropriate structural causal model, **not** an experimentally known quantity. Its identification requires defensible assumptions about confounding, interference, time, and comparability. A before–after difference does not by itself establish that engineering intervention caused the change.

**Worked classification.** For a managed watershed, record “naturally generated drainage network” alongside “designed dams and abstraction rules” and “co-evolving settlement and ecosystem responses.” The evidence record might link geological mapping, engineering as-built drawings, land-use histories, and stakeholder accounts to distinct origin claims. The engineering consequence is a combined physical process model, infrastructure configuration model, and institutional change history.

**Record at minimum:** genesis claims by component or period; intentional designers or decision rights (if present); evidence source; major transformations; current versus original configuration; and known ambiguities. [R1, R3, R13, R14]

## Axis 2. Composition, substrate, and constitutive elements

**Question:** *What types of entities and mechanisms constitute the system?*

Composition concerns what is *in* the system, not how it is arranged (Axis 6) or what it accomplishes (Axis 3). A mixed composition is often the defining feature of modern sociotechnical and cyber-physical systems.

**Level 1: Composition and substrate**

- **2.1 Predominantly physical / material**
  - **2.1.1 Mechanical/structural:** gears, frames, mechanisms, machines, built structures.
  - **2.1.2 Electrical/electromagnetic:** power networks, circuits, radio-frequency systems.
  - **2.1.3 Chemical/thermal/fluid:** reactors, heat exchangers, fluid networks, atmospheric systems.
- **2.2 Predominantly living or ecological**
  - **2.2.1 Molecular/cellular/physiological:** metabolic pathways, cells, organ systems.
  - **2.2.2 Organism/population:** living organisms, microbial populations, colonies.
  - **2.2.3 Ecological/multi-species:** food webs, ecosystems, microbiomes.
- **2.3 Predominantly computational or informational**
  - **2.3.1 Digital/software-executed:** applications, operating systems, distributed programs.
  - **2.3.2 Information/knowledge-organizing:** catalogs, ontologies, semantic networks, institutional records.
  - **2.3.3 Formal/conceptual:** mathematical structures, logical systems, rule-based abstractions.
- **2.4 Predominantly human or institutional**
  - **2.4.1 Individual/team-centered:** teams and coordinated human activity.
  - **2.4.2 Organizational/process-centered:** enterprises, agencies, business processes.
  - **2.4.3 Institutional/cultural:** legal, political, economic, and normative arrangements.
- **2.5 Hybrid composition**
  - **2.5.1 Cyber-physical:** sensing, computation, communication, and physical processes coupled by feedback; e.g., smart manufacturing cell.
  - **2.5.2 Sociotechnical:** people, procedures, institutions, and technology jointly constitute performance; e.g., air traffic control.
  - **2.5.3 Bioengineered/ecotechnical:** biological processes intentionally combined with technical interventions; e.g., bioreactor, engineered wetland.
  - **2.5.4 Multi-domain hybrid:** combinations spanning multiple material, social, and informational domains; e.g., smart city.

**Caveats.** All software has a physical implementation, but calling software “digital” is a useful abstraction. Composition tags are selected at the relevant descriptive resolution, rather than claiming mutually exclusive physical substances.

**Analytical implications.** Composition informs physical fidelity requirements, applicable conservation laws, interface types, validation evidence, and disciplinary expertise. Mixed systems may need coupled simulation, human factors analysis, and explicit interfaces between models.

A composition profile should describe *what constitutes a system at a chosen resolution*, while making clear whether the elements are physical objects, information structures, roles, or representations. Consider a hospital medication service: staff, facilities, drug inventory, clinical software, regulations, patient data, and handoff routines all matter, but they do **not** occupy the same ontological category. A human clinician is an individual and may enact several roles; a drug database is information instantiated in infrastructure; a regulation is a normative constraint; a workflow is a process rather than a component in the same sense as a syringe pump.

Three distinct questions should be recorded: **(i) membership/constitution:** which elements participate or form part of the system; **(ii) substrate:** by which physical or informational mechanisms the elements are realized; and **(iii) interaction mechanism:** how different substrates influence each other. This prevents the mistaken inference that a software-defined system has no physical realization, or that every information flow is automatically a material flow. Composition is often heterogeneous and context-dependent; percentages of “technical” and “social” components are rarely meaningful until a measurement denominator is chosen.

**Cyber-physical** and **sociotechnical** should be treated as overlapping descriptors. An automated medical device may be cyber-physical because computation and sensing regulate a physical process, and sociotechnical because human operators, protocols, and organizational decisions affect its safe use. Similarly, a biological control mechanism inside an engineered bioreactor is bioengineered without ceasing to obey biological dynamics.

Let the element set be $E$ and let $K$ be a controlled vocabulary of constituent kinds. Because some elements may have multiple roles, use a typed relation rather than forcing an exclusive partition:

$$
\tau:E\longrightarrow\mathcal{P}(K),\qquad \tau(e_i)\subseteq K.
$$

A more operational representation is a *typed attributed multigraph*:

$$
G=(V,\{R_k\}_{k\in K_R},\tau,\alpha),
$$

where $V$ holds identifiable elements, $R_k$ are different relation families (e.g., power, data, responsibility, physical contact), $\tau$ assigns types, and $\alpha$ stores attributes including location, mass, owner, operating mode, or interface standard. Distinguishing relation types avoids collapsing all links into an undefined “connection.” This mathematical object is a **model** of composition and interactions, not a proof that everything in the world can be reduced to a graph.

For physical–computational coupling, a two-domain dynamical model can take the form:

$$
\dot{x}_{p}=f_p(x_p,x_c,u_p,d_p),\qquad
x_{c,k+1}=f_c(x_{c,k},y_{p,k},u_{c,k}),
$$

with $x_p$ continuous physical states and $x_c$ sampled computational/controller states. The interface must specify sampling, timing, sensor noise, actuation, and unit conversion. A hybrid model is justified only where those cross-domain mechanisms affect the answer.

A *composition share* is only legitimate when the counted resource is explicit, for example:

$$
w_k=\frac{\sum_{i:\,k\in\tau(e_i)}m_i}{\sum_{i\in E}m_i},
$$

where $m_i$ is a well-defined nonnegative measure such as mass or cost. With overlapping type tags, shares may sum to more than one unless an exclusive allocation rule is used. This is not a general measure of how “biological” or “social” a system is.

**Worked classification.** For an autonomous warehouse, distinguish mechanical assets, power distribution, sensor/compute infrastructure, personnel, operational policies, and external transportation systems. Then model the interfaces connecting them: power and commands to vehicles, radio communications, human approvals, and inventory records. The choice of coupled simulation follows the *cross-domain mechanisms*, not merely the presence of diverse parts.

**Record at minimum:** element kinds, role-versus-type distinctions, representation/physical-realization links, interface types, lifecycle configuration, and boundaries for each composition claim. [R3, R12, R17, R23]

## Axis 3. Function, purpose, and capability

**Question:** *What transformation or contribution does the system make, and for whom or what?*

This axis must distinguish (a) **observed function** (what occurs), (b) **intended purpose** (what designers or stakeholders seek), and (c) **capability** (what the system can reliably achieve under specified conditions). A natural system may have functions without being assumed to possess human-like intentions.

Magee and de Weck provide a useful foundation: transform, transport, store, exchange, and control processes applied to matter, energy, information, or value [R5]. The additional coordinating and sustaining categories below are pragmatic extensions, not part of their original five-process scheme.

**Level 1: Function, purpose, and capability**

- **3.1 Primary process/function**
  - **3.1.1 Transform/process:** change state, form, composition, or representation; e.g., chemical plant, compiler, ecosystem nutrient cycle.
  - **3.1.2 Transport/distribute:** move material, energy, people, or information across space or network locations; e.g., railway, transmission grid.
  - **3.1.3 Store/buffer:** retain resources or information over time; e.g., reservoir, battery, archive, warehouse.
  - **3.1.4 Exchange/mediate:** facilitate transactions or resource transfers between agents; e.g., market or payment network.
  - **3.1.5 Control/regulate:** influence trajectories or maintain target conditions; e.g., thermostat, cellular regulatory network.
  - **3.1.6 Coordinate/integrate:** synchronize distributed actions, decisions, or information; e.g., emergency dispatch network.
  - **3.1.7 Sustain/maintain/reproduce:** preserve viability, continuity, replenishment, or reproduction; e.g., homeostasis, maintenance enterprise.
- **3.2 Principal operand or object of function**
  - **3.2.1 Matter/material:** manufacturing, water treatment, cargo transport.
  - **3.2.2 Energy:** generation, conversion, storage, transmission.
  - **3.2.3 Information:** computation, sensing, communication, knowledge organization.
  - **3.2.4 Value/rights/commitments:** financial exchange, legal transfer, contracting.
  - **3.2.5 Living agents and welfare:** healthcare, education, public health, conservation (an extension for application clarity).
- **3.3 Purpose attribution**
  - **3.3.1 Intended/explicit:** documented mission or stakeholder objective.
  - **3.3.2 Emergent/de facto:** observable recurring contribution without a central designer.
  - **3.3.3 Multiple/contested:** stakeholders have competing accounts of the system's purpose.
  - **3.3.4 No assigned teleological purpose:** studied descriptively without attributing intention.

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

![Function, purpose, capability and performance are separate assertions about a reservoir.](img/05-function-purpose-capability.svg)

*Figure 5. Functions describe contributions; purposes express valued ends; capability is conditional and performance is evidence about accomplishment.*

An important ontological separation is between **function** (the contribution or transformation performed), **purpose** (an actor's reason for valuing or designing that contribution), **capability** (an ability under defined conditions), and **performance** (observed or predicted degree of accomplishment). A pump can perform liquid transport, a utility can aim to supply potable water, a community can value equitable access, and a specific installation may demonstrably deliver only a limited flow under low voltage. These are related claims, but none is a substitute for the others.

Functions can be expressed at different levels: “provide mobility” decomposes into sense, plan, propel, steer, brake, communicate, and maintain safe separation. The decomposition should relate abstract functions to allocated elements and interfaces without asserting a one-to-one mapping. A subsystem can serve several functions, and one function can require many elements. In natural systems, *function* can describe causal contribution to a larger phenomenon without assuming intentional goals—for example, wetland vegetation retaining nutrients.

**Purpose plurality** changes architecture trades. A regional transit network may be expected to minimize delay, maintain affordability, reduce emissions, and ensure accessibility. Those objectives need not be commensurable, and a “single best design” may not exist without an explicitly negotiated decision rule. Therefore, distinguish *requirements* (constraints or verifiable expectations), *objectives* (properties to improve), and *metrics* (indicators used to assess them).

A function can be specified as an input–state–output mapping under a stated operating domain $\mathcal{D}$:

$$
(x_{t+1},y_t)=F(x_t,u_t,d_t;\theta),\qquad (x_t,u_t,d_t)\in\mathcal{D},
$$

where $u$ is a controlled input, $d$ a disturbance, and $y$ the delivered outcome. A purely descriptive function model need not be dynamically executable; this form is useful when state, inputs, and outputs are measurable.

For conserved-resource functions, a network balance provides stronger discipline:

$$
\dot{z}=Bq+r,
$$

where $z$ is a vector of stored quantities, $B$ the signed incidence matrix, $q$ edge flows, and $r$ net generation or consumption within nodes. Unit-consistent modeling is essential: information and social commitments need their own well-defined accounting semantics; physical conservation must not be applied metaphorically.

A statistical capability claim should specify an operational envelope and performance criterion:

$$
\Pr\!\left(Q\ge q_{\min}\mid D\in\mathcal{D},\,c\right)\ge 1-\varepsilon,
$$

where $Q$ is a performance measure, $D\in\mathcal{D}$ describes admissible conditions, $c$ a specified configuration, and $\varepsilon$ an agreed exceedance tolerance. This is a **requirement form**; satisfying it requires evidence, an uncertainty model, and a test or analysis plan.

Multiobjective trade-offs can be represented as:

$$
\min_{a\in\mathcal{A}}\;\bigl(J_1(a),J_2(a),\ldots,J_m(a)\bigr)
\quad\text{subject to }g_j(a)\le 0.
$$

This defines a Pareto problem, not a unique scalar optimum. Weighted sums impose value judgments through chosen weights and may fail to recover portions of a nonconvex Pareto frontier.

**Worked classification.** For a flood-control reservoir, distinguish functions (store, release, attenuate flows), purposes (protect downstream communities, maintain water supply, support ecology), capabilities (peak-release or storage bounds under specified inflows), and performance observations. A hydrograph analysis estimates physical outcomes; a stakeholder trade study explains acceptable alternatives.

**Record at minimum:** function verb and operand, beneficiary and attributed purpose, operating conditions, performance measures, allocation to elements, requirements, trade-offs, and evidence of demonstrated capability. [R5, R9, R11]

## Axis 4. Engineering context and system-of-interest role

**Question:** *In what engineered-system context is the system being treated, and what role does it play in delivering an outcome?*

This axis is **particularly useful in practice** but **not universal to every natural system**. SEBoK's four major contexts are **product, service, enterprise, and system of systems**; these are **overlapping lenses**, not a strict tree [R2]. A natural watershed may be tagged “not applicable” until it is studied in relation to an engineering intervention or service.

**Level 1: Engineering context**

- **4.1 Product-system context**
  - **4.1.1 Standalone/embedded product:** machine, medical device, propulsion subsystem.
  - **4.1.2 Software-intensive product:** avionics software, database engine, mobile device platform.
  - **4.1.3 Integrated product platform:** aircraft, industrial robot line, satellite constellation element.
- **4.2 Service-system context**
  - **4.2.1 Transactional service:** payments, licensing, ticketing.
  - **4.2.2 Continuous operational service:** electric utility, cloud hosting, municipal water provision.
  - **4.2.3 Human-intensive service:** health delivery, education, emergency response.
- **4.3 Enterprise-system context**
  - **4.3.1 Single-organization enterprise:** firm, hospital authority, government department.
  - **4.3.2 Extended enterprise:** supply-chain collaboration, multi-partner research program.
  - **4.3.3 Institutional/sectoral enterprise:** broad sector where strategy, policy, and organizational capacity are objects of change.
- **4.4 System-of-systems (SoS) context**
  - **4.4.1 Directed SoS:** central authority directs participating systems toward a defined common purpose.
  - **4.4.2 Acknowledged SoS:** shared objectives and coordination, but constituent systems retain ownership and operating responsibility.
  - **4.4.3 Collaborative SoS:** constituent systems coordinate voluntarily with no dominant overarching authority.
  - **4.4.4 Virtual SoS:** large-scale behavior emerges without a central management structure or necessarily a collectively agreed mission.
- **4.5 Other positions relative to the SoI**
  - **4.5.1 Constituent/subsystem:** part of a larger specified system.
  - **4.5.2 Enabling/support system:** training, maintenance, logistics, design, or test system supporting the SoI.
  - **4.5.3 External interacting system:** outside the boundary but exchanges resources, information, or control signals with the SoI.
  - **4.5.4 Not applicable/not yet assigned:** no pertinent engineered-system context is being asserted.

![An integrated system with internal subsystems versus a system of systems with independently managed constituents.](img/06-scale-and-sos.svg)

*Figure 6. Recursion and system-of-systems membership are not equivalent: SoS designation requires evidence of constituent independence and coordination.*

**Critical SoS distinction.** A large integrated aircraft is not automatically a system of systems. A genuine SoS typically contains systems that possess meaningful **operational and managerial independence**; geographical distribution and emergence often occur but are not sufficient by themselves [R4].

**Analytical implications.** Product systems emphasize technical architecture and integration; services emphasize operations and customer outcomes; enterprises emphasize organization, governance, and adaptation; SoS emphasize interoperability, independently managed constituents, incentives, and evolutionary coordination.

The four engineered-system contexts answer different questions. A **product** is an integrated solution delivered or operated as an artifact; a **service** is an ongoing arrangement that produces outcomes for beneficiaries; an **enterprise** is an organized actor or network of actors capable of pursuing purposes; and a **system of systems** is an arrangement of constituent systems whose independence matters to collective behavior. The same infrastructure may participate in all four contexts, with different system boundaries and responsible actors.

A particularly important test concerns **operational versus managerial independence**. A system can be technically capable of operating on its own yet have no independent owner or decision authority. Conversely, separately owned organizations can be constrained by an integrated platform. SoS analysis typically requires evidence that constituent systems have meaningful independent operation and management, rather than relying on size, geography, or component count alone. SoS labels such as directed, acknowledged, collaborative, and virtual characterize forms of coordination, not progressively larger scales.

The **system-of-interest role** is another distinct relationship: an element can be the SoI for a maintenance study and an enabling system for another mission. For example, a hospital information system is a product from a vendor's perspective, an enabling subsystem of clinical service delivery, and part of an enterprise transformation program. These labels must be associated with the *viewpoint and question* that justify them.

Represent context assignment as a multi-valued, viewpoint-dependent mapping:

$$
\Gamma(S,q,t)\subseteq\{\text{product},\text{service},\text{enterprise},\text{SoS}\},
$$

where $q$ states the inquiry and stakeholder perspective. This avoids falsely asserting that the classes are mutually exclusive or that an ecosystem necessarily belongs to one engineered context.

For candidate SoS $S$ with constituents $C(S)$, record operational and managerial independence as evidence-backed predicates:

$$
I_{\mathrm{op}}(c\mid q),\quad I_{\mathrm{mgmt}}(c\mid q),\qquad c\in C(S).
$$

These are **assessment claims**, not universally standardized Boolean tests. Operational independence should consider whether useful functionality continues outside the joint mission; managerial independence should consider authority, budget, ownership, and lifecycle decisions. One cannot derive SoS status from a high graph-node count.

Define a typed capability-dependency relation for cross-boundary delivery:

$$
D\subseteq\mathcal{C}\times\mathcal{S}\times\mathcal{K},
$$

where $(c,s,k)\in D$ means capability $c$ depends on constituent or service $s$ under context $k$. The relation alone does not specify causal strength, contractual authority, or propagation of failure. Those require additional predicates and evidence as discussed in Section 19.

**Worked classification.** In airport operations, aircraft and navigation equipment are products; passenger transport is a service; airlines, airport operators, and regulators are enterprises; and national air-traffic coordination can be examined as an SoS when operationally and managerially independent constituents interoperate. Which entity is “the system” depends on whether the inquiry addresses flight safety, passenger experience, organizational strategy, or airspace throughput.

**Record at minimum:** SoI name and boundary, stakeholder viewpoint, lifecycle role, overlapping context tags, constituent independence evidence, governance arrangement, and relevant external/enabling systems. [R2, R3, R4, R9]

---
## Layer B — Structure, behavior, and organization

## Axis 5. Scale, aggregation, and level of resolution

**Question:** *At what level of organization, extent, and timescale is the system being considered?*

“Scale” is not a single ladder. At minimum distinguish **structural aggregation**, **spatial extent**, **temporal horizon**, and **population/network scale**. A small physical device can be deeply complex; a geographically large system can be centrally managed and behaviorally simple under some questions.

**Level 1: Scale and aggregation**

- **5.1 Structural/organizational aggregation**
  - **5.1.1 Part or element:** a resistor, a person in a workflow, a cell.
  - **5.1.2 Assembly/module/subsystem:** flight-control module, organ, project team.
  - **5.1.3 Integrated system:** aircraft, organism, operating business unit.
  - **5.1.4 System of systems/ecosystem:** independently evolving connected infrastructures, ecological communities, market networks.
- **5.2 Spatial extent**
  - **5.2.1 Micro/local:** molecular machinery, local sensor cluster.
  - **5.2.2 Facility/community/regional:** manufacturing plant, municipal water network.
  - **5.2.3 National/global/planetary:** global logistics, climate system.
- **5.3 Temporal scale**
  - **5.3.1 Fast/transient:** milliseconds to seconds; e.g., flight stabilization.
  - **5.3.2 Operational:** minutes to months; e.g., inventory replenishment.
  - **5.3.3 Strategic/evolutionary:** years to generations; e.g., infrastructure investment, evolution of institutions.
- **5.4 Multiplicity and density**
  - **5.4.1 Few components/agents:** bounded and individually describable population.
  - **5.4.2 Large population:** many interacting similar or heterogeneous units.
  - **5.4.3 Multi-scale/nested:** important mechanisms occur at several scales at once.

**Scale caution.** “System → subsystem → component → part” is a *decomposition convention*, not an ontological ranking of importance. Moreover, SoS status requires independence, not simply a high number of elements. Choose units, resolution, time horizon, and aggregation logic explicitly.

**Analytical implications.** Finite-element or mechanistic modeling often suits fine-scale physics; network, continuum, aggregate stock-flow, or agent-based approaches may suit larger populations. Multi-scale coupling may need co-simulation, homogenization, or hierarchy of models. Aggregation can conceal critical local effects.

Scale has at least four analytically different meanings: **extent** (distance, geography, time), **granularity** (resolution of observation and model), **aggregation** (how elements are grouped into wholes), and **multiplicity** (how many elements or agents participate). A regional grid can be physically expansive yet modeled as one equivalent generator; the same grid can be represented as thousands of buses for stability analysis or as millions of households in a demand-response model. None of these views invalidates the others; they answer different questions.

A useful distinction is **mereological decomposition** versus **population membership**. A gearbox is a structural part of a machine; a hospital is a member of a regional healthcare network but need not be a physical part owned by that network. Increasing aggregation does not by itself produce a system of systems. Likewise, “micro,” “meso,” and “macro” are always relative to the chosen process and observable. A neuron is micro for a brain-network study but macro relative to molecular mechanisms.

The central engineering risk is **aggregation error**. Summing components can remove interactions, rare local vulnerabilities, timing differences, or distributional effects that matter to the decision. A mean occupancy level can conceal overloaded wards; a total network capacity can conceal a critical bottleneck. The right resolution is the coarsest one that preserves the outcomes and failure mechanisms relevant to the inquiry.

A formal aggregation operator maps fine-scale state $x\in\mathbb{R}^n$ to coarse state $X\in\mathbb{R}^m$:

$$
X=Hx,\qquad m<n,
$$

where $H$ might sum inventory across facilities or average temperature over cells. An adequate reduced dynamical model $\dot X=F(X,u)$ requires, at minimum, that evolution of the aggregated state be approximately expressible without inaccessible fine-scale detail:

$$
Hf(x,u)\approx F(Hx,u)
$$

for the operating region and accuracy tolerance that matter. If distinct microstates with identical $Hx$ lead to radically different $Hf(x,u)$, that aggregated representation does not close and may need additional states or memory terms.

For interacting fast and slow processes, singular perturbation notation can clarify timescale separation:

$$
\varepsilon\dot{x}_{f}=f(x_f,x_s,u),\qquad
\dot{x}_{s}=g(x_f,x_s,u),\qquad 0<\varepsilon\ll 1.
$$

Only under suitable stability and regularity conditions can the fast subsystem be approximated by a quasi-steady relation $f(x_f,x_s,u)=0$. “Fast” and “slow” refer to **characteristic process times**, not universal clock intervals.

Scale-dependent observables may be defined as:

$$
Y_{\ell,\tau}(t)=\mathcal{A}_{\ell,\tau}\bigl(x(\cdot,\cdot)\bigr),
$$

where $\mathcal{A}_{\ell,\tau}$ is a stated spatial–temporal averaging, sampling, or coarse-graining operator at scales $\ell$ and $\tau$. A claim of invariance across scales should be tested; it is not automatically implied by applying this notation.

**Worked classification.** To study wildfire effects on a water utility, one may couple hillslope runoff over minutes, reservoir storage over seasons, and infrastructure investment over decades. The precipitation model, water quality model, operations model, and capital planning model have different spatial and temporal grids. Explicit mapping operators and uncertainty propagation are needed at their interfaces.

**Record at minimum:** physical extent and units, horizon, sampling interval, component population, level of decomposition, aggregation operator, important unresolved mechanisms, and tests showing that the chosen resolution is decision-adequate. [R3, R11, R12]

## Axis 6. Architecture, topology, and organization

**Question:** *How are constituent elements arranged, connected, and allocated functions or responsibilities?*

This axis addresses structural relationships. It includes physical geometry, logical topology, function allocation, information and authority flows, and modular boundaries. **Architecture need not coincide with physical placement**: a geographically distributed network can have centralized logical control.

**Level 1: Architecture and organization**

- **6.1 Decomposition and modularity**
  - **6.1.1 Monolithic/integral:** functions tightly embodied in a small set of components; e.g., a single integrated process module.
  - **6.1.2 Modular:** replaceable modules with explicit interfaces; e.g., modular avionics.
  - **6.1.3 Layered/stratified:** distinct functional layers; e.g., communication protocol stack.
  - **6.1.4 Hierarchical/nested:** parent–child or supervisory arrangement; e.g., corporate reporting structure.
- **6.2 Connectivity/topology**
  - **6.2.1 Linear/serial:** processing steps in sequence; e.g., simple pipeline.
  - **6.2.2 Hub-and-spoke/star:** central exchange node with peripheral nodes; e.g., centralized dispatch.
  - **6.2.3 Mesh/peer-to-peer:** multiple direct pathways; e.g., resilient communication mesh.
  - **6.2.4 Tree/radial:** branching without loops under the chosen graph representation; e.g., radial distribution feeder.
  - **6.2.5 Multilayer/multiplex:** different interaction types overlaid; e.g., transport, communication, and governance networks.
- **6.3 Functional and decision allocation**
  - **6.3.1 Centralized:** key processing or decisions concentrated in one authority/location.
  - **6.3.2 Decentralized:** several authorities operate within assigned scopes.
  - **6.3.3 Distributed:** functions and/or computation realized across nodes; may still have central governance.
  - **6.3.4 Federated:** semi-independent domains interconnected through agreements and standards.
- **6.4 Interface and integration pattern**
  - **6.4.1 Tightly integrated:** high interdependence, frequent synchronized interaction.
  - **6.4.2 Loosely integrated:** stable interfaces and partial independence.
  - **6.4.3 Service-oriented/event-driven:** interactions mediated by published services or events.
  - **6.4.4 Heterogeneous interoperating:** different technologies, owners, or semantics requiring translation/alignment.

![Contrasting star, hierarchy, mesh and modular network topologies.](img/07-network-topologies.svg)

*Figure 7. Illustrative network topologies. Different structural layers may have different topologies; graph edges alone establish neither actual flows nor decision rights.*

**Caveats.** “Centralized,” “distributed,” and “federated” may refer to computation, data, decision authority, ownership, or physical layout. Always specify the **domain of centralization**. A system can be physically distributed, logically centralized, and institutionally federated simultaneously.

**Analytical implications.** Use architecture models and interface control documents for engineered systems; graph/network measures for connectivity; fault trees or dependency graphs for failure propagation; process maps or organizational network analysis for enterprises.

A simple adjacency representation is:

$$
A_{ij}=\begin{cases}
1, & \text{if the modeled relation from node }i\text{ to }j\text{ exists},\\
0, & \text{otherwise}.
\end{cases}
$$

The binary form is only a starting point; in real analysis, interactions may need direction, weight, capacity, latency, semantics, and uncertainty.

An architecture should capture **elements, their assigned functions, interface specifications, and organizing principles**. A topology diagram shows who is connected; it does not necessarily say what crosses the interface, how authority is assigned, or which quality attributes the structure supports. Three different network layers may coexist: physical resource flows, informational communication, and organizational decision rights. Treating these as one graph can conceal dependencies or suggest links that do not exist.

**Modularity** concerns the possibility of changing or replacing a part without unacceptable redesign elsewhere. It depends on interface stability, semantic compatibility, coupling intensity, timing, and configuration governance—not simply on the presence of boxes in a diagram. **Redundancy** also requires more than multiple components: duplicated modules sharing the same power supply or software defect may fail together. **Distributed** computation does not entail distributed authority, and **federated** governance does not require a mesh topology. Always qualify which architectural layer is being described.

Architecture also has an **allocation** dimension. Functions may be assigned to physical components, software services, humans, or combinations of all three. An allocation may be logical before implementation and may change over time. Effective comparison of alternatives thus needs a consistent function and requirement baseline, not merely a choice between pictures.

For directed interactions use an attributed graph $G=(V,E,w,\tau)$ where $\tau(e)$ names the relation type and $w(e)$ provides a meaningful property such as capacity or latency. For a graph of $n$ nodes, the weighted adjacency matrix $W$ has entries $W_{ij}$ representing an explicitly defined directed relation from $i$ to $j$; weights for energy, communication, and authority cannot be freely mixed.

Define an incidence matrix $B\in\{-1,0,1\}^{n\times m}$ with one $-1$ at a directed edge's source and one $+1$ at its target. Then network flows $q$ contribute to node balances as:

$$
\dot{x}=Bq+s,
$$

where $s$ captures boundary exchange and local generation/consumption. This form is powerful for conserved quantities but is not a valid conservation law for every governance or causal relation.

A simple *engineering coupling inventory* uses a design structure matrix $D$:

$$
D_{ij}=\begin{cases}
1,&\text{if element }i\text{ requires an interface with element }j,\\
0,&\text{otherwise.}
\end{cases}
$$

Block structure may suggest candidate modules, but a dependency matrix should record direction and interface type, and grouping should be evaluated against replacement, verification, and failure-isolation objectives.

For an **undirected** nonnegative weighted connectivity graph, $L=D_{\mathrm{deg}}-W$ is its Laplacian. Its second-smallest eigenvalue $\lambda_2(L)$ is positive when the graph is connected:

$$
\lambda_2(L)>0\quad\Longleftrightarrow\quad G\text{ is connected},
$$

under these assumptions. This is a structural connectivity indicator, **not** a general measure of operational resilience: capacities, loads, direction, and dependencies may dominate failure outcomes. [R25]

**Worked classification.** A grid-monitoring architecture may have geographically distributed sensors, a centrally aggregated data platform, local protective relays, and multiple regulatory owners. Map the four structures separately; then trace the event path from fault detection to relay action and operator awareness, recording latency and common-cause dependencies.

**Record at minimum:** architecture viewpoint, element/interface types, functional allocations, organizational rights, relevant graph layers, failure domains, timing requirements, and architecture decision rationale. [R9, R12, R23, R25]

## Axis 7. Boundary, openness, and environmental coupling

**Question:** *What lies inside the system, what lies outside, and how strongly do they interact?*

System boundaries are foundational in systems engineering. Engineers define a SoI boundary to allocate responsibility and specify interfaces, but external systems remain relevant to outcomes. In systems science, boundaries may be analytic conventions, material interfaces, institutional jurisdictions, or evolving social distinctions [R3, R6].

**Level 1: Boundary and coupling**

- **7.1 Boundary definition**
  - **7.1.1 Physical/material:** enclosure, geographic perimeter, membrane.
  - **7.1.2 Functional/logical:** interface contract, software service boundary, process scope.
  - **7.1.3 Organizational/jurisdictional:** authority, ownership, responsibility boundary.
  - **7.1.4 Perceptual/analytical:** observer-chosen grouping for explanation or modeling.
- **7.2 Exchange with environment**
  - **7.2.1 Open:** exchanges relevant matter, energy, information, or other resources with environment.
  - **7.2.2 Closed with respect to a specified flow:** exchanges in a particular category are absent or negligible at the chosen scale.
  - **7.2.3 Approximately isolated:** negligible exchanges over a specified interval, for specified quantities (often an idealization).
  - **7.2.4 Selectively permeable:** only certain resources or signals cross the boundary.
- **7.3 Coupling/dependence**
  - **7.3.1 Weak/loose coupling:** perturbations or delays are comparatively localized.
  - **7.3.2 Strong/tight coupling:** interactions propagate quickly, with little independent buffering.
  - **7.3.3 Feedback-coupled:** outputs affect future inputs through loops.
  - **7.3.4 Asymmetric dependence:** one side relies much more on the other.
- **7.4 Boundary stability**
  - **7.4.1 Stable:** membership and interfaces are mostly fixed during analysis.
  - **7.4.2 Reconfigurable:** constituents join, leave, or change roles by policy or design.
  - **7.4.3 Emergent/negotiated:** boundaries shift through evolving norms or interactions.

![Open, closed and isolated thermodynamic systems compared by matter and energy exchange.](img/08-boundary-exchanges.svg)

*Figure 8. Thermodynamic meanings are specific to matter and energy. Other exchange operands and the boundary and horizon require separate specification.*

**Terminology caution.** Thermodynamic *closed* conventionally means no matter crosses a system boundary, while energy may cross; *isolated* means neither matter nor energy is exchanged. In general systems discourse, “closed” is sometimes used more loosely. **Specify the conserved quantity and time window** before making the claim.

For a conserved stock, a balance law is:

$$
\frac{dM}{dt}=\sum_i \dot{m}_{i,\mathrm{in}}-\sum_j \dot{m}_{j,\mathrm{out}}+r_M
$$

where the terms represent inflows, outflows, and internal net generation/consumption of the quantity being modeled. This applies when the stock and flows are physically or conceptually well defined; not every abstract system admits a conservation equation.

**Analytical implications.** Context diagrams, interface analysis, material/energy accounting, dependency mapping, stakeholder analysis, and boundary critique help surface overlooked externalities. Tight coupling suggests attention to cascades, buffer capacity, coordinated control, and common-cause failure.

A boundary should specify **what is counted as internal**, **which exchanges cross it**, **why it was drawn**, and **how long the choice remains useful**. The legal boundary of a utility, the physical boundary of its pipe network, the scope of its cyber assets, and the spatial boundary of the watershed that supplies it are different. Confusing them creates “external” dependencies that are omitted from requirements or risk assessments even though they strongly affect outcomes.

Openness is also **operand-specific**. A sealed vessel may be closed to mass exchange over a test interval but open to heat transfer and control signals. An organization may be legally bounded but economically, informationally, and socially open. Coupling concerns *interaction strength and propagation*, not simply whether a link exists. Loose coupling can create buffers and fault isolation, while excessively tight coupling can make local disturbances become system-level failures. However, tight coupling can also be necessary for high-performance coordinated control; it is not intrinsically bad.

Boundary analysis should explicitly test **externalities** and **endogenous responses**. If adding vehicles to a road alters travel demand, the demand may need to be modeled within the system rather than treated as a fixed external input. When affected populations cannot control the boundary, boundary critique should document who chose it and whose interests or harms were excluded.

For a stock $M$ and a defined boundary $\partial\Omega$, a general balance law is:

$$
\frac{dM}{dt}=\int_{\partial\Omega}\!\phi_{\mathrm{in}}\,dA
-\int_{\partial\Omega}\!\phi_{\mathrm{out}}\,dA+R_{\Omega},
$$

where $\phi$ is an appropriate flux density and $R_{\Omega}$ internal generation/consumption. The equation requires consistent orientation, units, and a physically meaningful stock. If the boundary moves, its motion must be included in the flux terms (for example, via relative velocity); a fixed-boundary equation cannot be used unchanged.

For a networked system with an internal-node set $V_S$ and external set $V_E$, define an *edge cut*:

$$
\delta(V_S)=\{(i,j)\in E:\ i\in V_S,\ j\in V_E\ \text{or vice versa}\}.
$$

Every cut edge is a candidate external interface, but not every important external dependency has an observed graph edge; missing links must be elicited and tested.

A contextual **coupling ratio** can be constructed from a chosen nonnegative interaction measure $w_{ij}$:

$$
\kappa=\frac{\sum_{(i,j)\in\delta(V_S)}w_{ij}}
{\sum_{(i,j)\in E_S\cup\delta(V_S)}w_{ij}},
$$

provided the denominator is nonzero and all weights are comparable. This is a descriptive ratio of cross-boundary interaction weight, not an invariant physical measure of coupling strength. The same system can appear more or less coupled when the boundary or weight definition changes.

**Worked classification.** In hospital medication delivery, a narrow boundary around a dispensing machine excludes prescribing, patient identity, clinical policy, and pharmacy supply. An end-to-end safety inquiry should typically widen the boundary to include handoffs and external medication supplies, while assigning responsibility for interfaces that remain outside the SoI.

**Record at minimum:** boundary rationale and owner, included/excluded entities, flow types and units, significant external dependencies, exchange timescales, changing membership rules, and tested boundary alternatives. [R3, R6, R9, R14]

## Axis 8. Dynamics and mathematical behavior

**Question:** *How does the system's state evolve and how should that evolution be represented?*

This is not one exclusive four-way split: *time representation*, *linearity*, *uncertainty*, *event structure*, *stability*, and *memory* are independent subdimensions. Classification should specify the **model and operating regime**, because a nonlinear physical system may admit an approximately linear model near an operating point.

**Level 1: Dynamics and mathematical behavior**

- **8.1 Time and state evolution**
  - **8.1.1 Static/equilibrium:** time evolution is ignored or only steady state is studied.
  - **8.1.2 Continuous-time:** state evolves continuously; e.g., fluid pressure, temperature.
  - **8.1.3 Discrete-time:** state updates at intervals; e.g., weekly inventory accounting.
  - **8.1.4 Discrete-event:** state changes at events; e.g., arrivals and departures in a queue.
  - **8.1.5 Hybrid:** continuous dynamics plus discrete modes/events; e.g., switched power converter.
- **8.2 Linearity and nonlinearity**
  - **8.2.1 Linear/affine approximation:** superposition may hold for the linear part under stated assumptions.
  - **8.2.2 Nonlinear:** feedback, saturation, thresholds, and interactions defeat linear superposition.
  - **8.2.3 Piecewise linear/nonlinear:** separate local regimes or mode-dependent equations.
- **8.3 Predictability/uncertainty**
  - **8.3.1 Deterministic model:** state evolution specified by state, parameters, and inputs.
  - **8.3.2 Stochastic model:** explicitly probabilistic disturbance, transitions, or observations.
  - **8.3.3 Set-valued/interval-uncertain:** unknown parameters represented by bounded sets.
  - **8.3.4 Strategic/adversarial:** agents choose actions in response to incentives or opponents.
- **8.4 Dynamical regime**
  - **8.4.1 Stable/convergent:** returns toward an equilibrium or attractor under defined perturbations.
  - **8.4.2 Oscillatory/cyclic:** recurrent trajectories or cycles.
  - **8.4.3 Unstable/transient:** deviations grow or change rapidly under relevant conditions.
  - **8.4.4 Chaotic:** deterministic nonlinear dynamics with sensitive dependence on initial conditions in an applicable formal sense.
  - **8.4.5 Regime-switching/nonstationary:** mechanisms or parameters vary by mode or over time.
- **8.5 Memory and delay**
  - **8.5.1 Memoryless/Markov under chosen state:** future conditioned on current state, not full history.
  - **8.5.2 Delayed/history-dependent:** lags, accumulated experience, hysteresis, path dependence.

![A discrete mode transition with a continuous state trajectory and mode-dependent evolution.](img/09-hybrid-dynamics.svg)

*Figure 9. A stylized hybrid trajectory, not measured data: a continuous state may evolve while a discrete mode changes its governing dynamics.*

**Canonical model families**

Continuous-time state-space model:

$$
\dot{x}(t)=f\bigl(x(t),u(t),t;\theta\bigr),\qquad y(t)=g\bigl(x(t),u(t),t;\theta\bigr)
$$

Linear time-invariant approximation:

$$
\dot{x}(t)=Ax(t)+Bu(t),\qquad y(t)=Cx(t)+Du(t)
$$

Stochastic discrete-time transition:

$$
P(x_{t+1}\mid x_t,u_t,\theta)
$$

Hybrid dynamics with mode **q**:

$$
\dot{x}=f_q(x,u),\qquad q^+=\Delta(q,x,u)\ \text{at specified transition events}
$$

These are *model classes*. An observed system is not intrinsically “stochastic” solely because measurement is noisy; stochasticity may be in the mechanism, environment, measurement, or modeling treatment.

**Analytical implications.** The model family steers toward differential equations, control theory, discrete-event simulation, stochastic processes, system dynamics, hybrid automata, game theory, and uncertainty propagation. Validate simplifying assumptions and operating range.

“Dynamic,” “linear,” “stochastic,” and “chaotic” are not alternate labels on a single ladder. They refer to different properties of an explicit mathematical or empirical representation. An aircraft is not globally linear merely because a control engineer linearizes its equations near cruise conditions; a queue is not intrinsically discrete merely because arrival and completion events are counted. Classification should identify **the state variables, forcing/input assumptions, spatial and temporal resolution, and operating envelope** under which each statement is credible.

A **state** is a sufficient summary for predicting the modeled future given the inputs, parameters, and chosen uncertainty representation. If an apparently memoryless equation fails because of delays, wear, learning, or history dependence, enlarge the state or introduce explicit memory. **Equilibrium** denotes no modeled state change in the selected frame, not necessarily absence of continuous activity. **Deterministic chaos** concerns sensitive dependence within deterministic nonlinear dynamics; it differs from measurement noise, random disturbances, and practical unpredictability for institutional reasons.

Model choice should follow the question: transient control margins call for high-frequency dynamical models, service wait-times for event-based queues, long-term infrastructure adaptation for stocks/flows and decisions, and cyber-physical systems often for hybrid models that combine sampled logic and continuous physical processes.

Local linearization of a differentiable nonlinear dynamics model $\dot{x}=f(x,u)$ near $(x^\ast,u^\ast)$ gives:

$$
\delta\dot{x}\approx A\,\delta x+B\,\delta u,\qquad
A=\left.\frac{\partial f}{\partial x}\right|_{(x^\ast,u^\ast)},\quad
B=\left.\frac{\partial f}{\partial u}\right|_{(x^\ast,u^\ast)}.
$$

For an autonomous linearization around an equilibrium, eigenvalues of $A$ with strictly negative real parts indicate local asymptotic stability under standard smoothness conditions. Eigenvalues with positive real parts imply linearized instability; zero-real-part cases need additional analysis. These tests do not establish global stability.

A **delay differential equation** represents explicit memory:

$$
\dot{x}(t)=f\bigl(x(t),x(t-\tau),u(t)\bigr),\qquad \tau>0.
$$

A continuous stochastic model may instead use an Itô stochastic differential equation:

$$
dx_t=f(x_t,u_t,t)\,dt+G(x_t,t)\,dW_t,
$$

where $W_t$ is Wiener noise. Valid interpretation requires stochastic-process assumptions and suitable regularity; the diffusion term is not a universal model of epistemic uncertainty.

For a hybrid automaton, a discrete transition can reset continuous state:

$$
(q^+,x^+)=\bigl(\Delta(q,x),\,R_{q\to q^+}(x)\bigr)
\quad\text{when }(q,x)\in\mathcal{G},
$$

where $\mathcal{G}$ is a guard condition. In power electronics or autonomous vehicles, omitting event guards and resets can invalidate transient predictions even if each continuous mode is modeled correctly.

**Worked classification.** An automated elevator is continuous in motor position and velocity, discrete in door/dispatch modes, stochastic in passenger arrivals, and constrained by supervisory rules. A hybrid/discrete-event co-simulation can capture travel, queuing, failures, and interlocks; a static capacity ratio cannot predict all four.

**Record at minimum:** state, inputs/disturbances, time representation, model regime, parameter uncertainty, equilibrium or mode assumptions, delays, numerical accuracy, and observed validation range. [R11, R12, R26]

## Axis 9. Complexity, emergence, and adaptation

**Question:** *What makes whole-system behavior difficult to infer from parts, and how do new collective behaviors arise?*

Complexity is multidimensional. It can involve number/diversity of elements, nonlinear coupling, feedback, adaptive agents, uncertainty, and changing structures. A complicated engineered mechanism can be demanding to design yet tractable by decomposition; a smaller adaptive social network may be harder to predict.

**Level 1: Complexity and emergence**

- **9.1 Structural and interaction complexity**
  - **9.1.1 Low-connectivity/low-variety:** few relevant elements and links.
  - **9.1.2 High-component complexity:** many types of elements and interfaces, but relatively analyzable arrangements.
  - **9.1.3 Highly interconnected/networked:** numerous dependencies, feedback cycles, and indirect pathways.
  - **9.1.4 Multi-scale/interdependent:** local processes and global outcomes strongly interact.
- **9.2 Behavioral complexity**
  - **9.2.1 Simple/regular:** limited, easily modeled behavior under the chosen question.
  - **9.2.2 Complicated but decomposable:** requires expertise and integration but admits useful prediction from analyzed components.
  - **9.2.3 Complex/emergent:** collective behavior is strongly dependent on interactions, history, adaptation, or context.
  - **9.2.4 Near critical/transitioning:** behavior changes sharply near thresholds or tipping conditions.
- **9.3 Adaptive characteristics**
  - **9.3.1 Nonadaptive:** behavior rules are not updated in response to experience.
  - **9.3.2 Parameter-adaptive:** internal settings change under operating feedback.
  - **9.3.3 Learning/agent-adaptive:** agents change policies or strategies.
  - **9.3.4 Self-organizing/evolutionary:** structures, memberships, or rules change through local interaction and selection.
- **9.4 Emergence and collective effects**
  - **9.4.1 Aggregate:** total performance is largely an additive or well-characterized combination.
  - **9.4.2 Synergistic:** coupling creates capability unavailable to isolated elements.
  - **9.4.3 Unexpected/unintended:** unanticipated feedback or interactions yield consequential effects.
  - **9.4.4 Pattern-forming:** macroscale regularities arise from microscale rules; e.g., flocking, traffic waves.

**Caveats.** “Simple → complicated → complex → chaotic” should not be used as an inevitable maturity ladder. **Chaos** has a precise meaning in dynamical systems and should not be equated with organizational disorder. The Cynefin framework, when used, classifies decision situations/context rather than serving as a universal physical taxonomy. **Emergence** is not evidence of magic or irreducibility in every sense; it often reflects differences in level of description.

**Optional diagnostics.** Network density, degree distribution, coupling strength, feedback loop structure, entropy-like measures, sensitivity, and adaptation rates can illuminate particular sources of complexity. There is **no universal scalar complexity score** accepted for every type of system.

For a simple directed graph without self-links, density can be written:

$$
\rho=\frac{m}{n(n-1)}
$$

where **m** is the number of directed edges and **n** the number of nodes. This measures one structural property—not system complexity as a whole.

**Analytical implications.** Start with causal-loop and interaction maps, network analysis, sensitivity testing, and mechanisms. For adaptive populations, use agent-based simulation or evolutionary/game-theoretic approaches; for critical transitions, use stress scenarios and nonlinear stability analysis. Avoid relying solely on average-case forecasts.

A high part count is not sufficient evidence of complex behavior. An engineered clock may be structurally intricate but comparatively predictable when component dynamics and tolerances are known. A small group of competing agents can be behaviorally complex if actions change one another's incentives, information, and beliefs. Complexity should be characterized along **structural** (heterogeneity, connectivity, modularity), **dynamical** (feedback, nonlinearity, instability, path dependence), **adaptive** (learning and selection), and **epistemic** (limits of data, inference, and forecast) dimensions.

![Local pedestrian interactions producing a group-scale pattern, without requiring each individual to have the group pattern.](img/10-emergence.svg)

*Figure 10. Schematic micro-to-macro explanation of an emergent pattern. The mechanism and evidence must be specified, and a macro-pattern alone is not proof of adaptation or chaos.*

**Emergence** is especially easy to misuse. It means that a pattern or capability of a whole is meaningfully described at a higher level than the micro-interactions from which it arises; it does not automatically mean that lower-level mechanisms are unknowable. Traffic waves can emerge from locally interacting drivers, and an organization's norms can emerge from repeated decisions without central specification. The important question is whether a macro-level model captures a robust regularity that explains or predicts something not readily visible from the description of one isolated element.

**Adaptation** needs a defined unit of learning: controller parameters, individual agent policies, population frequencies, organizational rules, or structure. A self-adjusting thermostat is parameter-adaptive under a narrow definition, but does not entail evolving institutions. Near a critical transition, small disturbances can cause large changes, but not every nonlinear threshold is a mathematically proven phase transition.

A simple agent-based model expresses local state and interaction rules:

$$
x_i(t+1)=f_i\bigl(x_i(t),\{x_j(t):j\in N_i(t)\},u_i(t),\xi_i(t)\bigr),
$$

with $N_i(t)$ the neighbors of agent $i$ and $\xi_i$ exogenous or stochastic influences. A macro-observable might be an aggregation $M_t=H(x_1(t),\ldots,x_n(t))$. Emergence should be tested by the relationships between the micro-model, macro-observable, and evidence—not asserted because this equation has many agents.

If agents learn, their policy may update as:

$$
\pi_{i,t+1}=\mathcal{U}\bigl(\pi_{i,t},\,\mathcal{D}_{i,0:t}\bigr),
$$

where $\mathcal{D}_{i,0:t}$ is information or experience available to the agent. The update rule, exploration behavior, and organizational constraints determine whether the resulting dynamics are learning, adaptation, strategic response, or drift.

For a deterministic differentiable dynamical system where the limit exists, a largest Lyapunov exponent describes asymptotic growth of infinitesimal perturbations:

$$
\lambda_{\max}=\lim_{t\to\infty}\frac{1}{t}
\log\!\left(\frac{\|\delta x(t)\|}{\|\delta x(0)\|}\right).
$$

A positive exponent is evidence of sensitive dependence in the modeled regime, not a universal criterion for social complexity, and estimation from finite noisy data is difficult.

For a discrete distribution of specified states, Shannon entropy is:

$$
H(X)=-\sum_{k}p_k\log p_k.
$$

This measures uncertainty in **that distribution** given the chosen state alphabet. It is not, by itself, a complete complexity measure; maximal randomness can have high entropy without meaningful organized structure.

**Worked classification.** A large warehouse with fixed routing rules may be complicated but decomposable. Adding adaptive congestion-aware robots and strategic external suppliers creates co-evolving behavior; an agent-based or network model may then reveal bottlenecks or unexpected cycles that an average-throughput model misses.

**Record at minimum:** which complexity dimension is asserted, spatial and temporal scale, proposed emergence mechanism, evidence of adaptation, observed macro-pattern, sensitivity to initial conditions or policies, and limits of prediction. [R7, R11, R12]

---
## Axis 10. Control, agency, autonomy, and governance

**Question:** *Who or what regulates the system, makes decisions, sets objectives, and holds authority?*

Four separate concepts often get conflated here: **control mechanism** (how behavior is regulated), **agency** (capacity for action or choice), **autonomy** (degree of independent operation within bounds), and **governance** (legitimate authority, accountability, and rule-making). They should be separate subfields in a machine-readable taxonomy.

**Level 1: Control, agency, autonomy, and governance**

- **10.1 Control structure**
  - **10.1.1 Uncontrolled/unregulated for the selected variable:** no identifiable controller or regulation of that variable.
  - **10.1.2 Open-loop:** action not adjusted using measured outcome for the target variable.
  - **10.1.3 Closed-loop/feedback:** measurements of outputs or states influence future actions.
  - **10.1.4 Supervisory/hierarchical:** multiple nested control levels with distinct horizons.
  - **10.1.5 Distributed/cooperative:** interacting local controllers without a single operating controller.
- **10.2 Decision agency**
  - **10.2.1 Passive/reactive:** responds by fixed rules to conditions.
  - **10.2.2 Deliberative/planning:** chooses actions based on goals and internal models.
  - **10.2.3 Learning/adaptive agent:** changes decision policy through experience.
  - **10.2.4 Multi-agent/strategic:** independent actors respond to each other's incentives or behavior.
- **10.3 Operational autonomy**
  - **10.3.1 Human-operated:** action requires direct operator action.
  - **10.3.2 Human-in-the-loop:** human approval is required for specified decisions.
  - **10.3.3 Human-on-the-loop/supervised:** system acts within a domain; human monitors and may intervene.
  - **10.3.4 Bounded autonomous:** system carries out tasks without real-time approval inside an operational design domain.
  - **10.3.5 Unrestricted autonomy (claim requiring qualification):** avoid asserting unrestricted competence without specifying tasks, environment, and authority.
- **10.4 Governance and institutional authority**
  - **10.4.1 Single authority/owner:** one entity holds primary decision rights.
  - **10.4.2 Hierarchical delegation:** authority is assigned across levels.
  - **10.4.3 Federated/negotiated:** separate owners coordinate under agreements.
  - **10.4.4 Collaborative/voluntary:** goals and practices arise through voluntary coordination.
  - **10.4.5 Polycentric/disputed:** multiple overlapping authorities with potential conflict.

![Technical feedback loop contrasted with operator command and institutional governance.](img/11-control-and-governance.svg)

*Figure 11. Regulation of a variable, operational command and authority over rules are distinct semantic relations. A controller need not be an institutional agent.*

**Feedback formalism.** A control law may use observations to determine an action:

$$
 u_t=\pi(y_{0:t},r_{0:t},\mathcal{K})
$$

where **r** is a reference or target, and **K** represents knowledge, rules, or constraints. Classical control is a special case; social or institutional control may be rule-based, incentive-mediated, or negotiated rather than a simple actuator loop.

**Caveats.** A thermostat is a closed-loop controller but not thereby a social actor. A highly autonomous robot may remain owned and governed centrally. A distributed algorithm can still be subject to a single organization's authority. Never infer ethical or legal legitimacy from functional autonomy.

**Analytical implications.** Use feedback and stability analysis for physical control; human factors and supervisory-control studies for mixed-initiative operations; decision theory and multi-agent models for strategic agency; governance mapping, institutional analysis, and accountability analysis for enterprises and SoS.

A system can have feedback without agency, agency without operational independence, autonomy without ownership, or authority without effective control. **Control** concerns mechanisms that influence state or output; **agency** concerns entities capable of selecting actions; **autonomy** concerns the extent of action permitted or feasible without external approval; **governance** concerns rights, rules, accountability, and legitimate decision processes. They have different evidence requirements and should never be compressed into one categorical variable.

For example, a commercial drone may stabilize itself with classical feedback, plan a route using onboard algorithms, require a remote operator to authorize takeoff, and be governed by an organizational safety management system and aviation regulation. Its control is closed loop, its planning is partly autonomous, its operational authority is bounded, and its governance is multi-layered. Calling it merely “autonomous” obscures the safety case.

**Operational design domain (ODD)** or a comparable **scope of delegation** is essential. An automated action may be authorized for specific weather, locations, patients, or financial amounts but prohibited elsewhere. Mode confusion and human handoff failures often arise at the boundary of this delegation. Governance analysis must also distinguish legal authority, effective influence, delegated responsibility, oversight, and ownership; contractual ownership does not entail real-time control.

For a classical feedback-controlled plant, one illustrative relation is:

$$
e(t)=r(t)-y(t),\qquad u(t)=K\bigl(e_{[0,t]}\bigr),\qquad
\dot{x}=f(x,u,d),
$$

where $K$ is a possibly dynamic controller, $r$ is a target, $y$ is measured output, and $d$ represents disturbances. This identifies a control loop, not a moral or legal actor. For a linear plant $\dot{x}=Ax+Bu$, state-feedback $u=-Kx$ yields closed-loop matrix $A-BK$; pole placement and stability claims require appropriate controllability or stabilizability assumptions.

An authorization predicate can be defined by task $a$, actor or controller $i$, and situation $z$:

$$
\mathrm{Permitted}(i,a,z)=1
\quad\Longleftrightarrow\quad z\in\mathcal{D}_i\ \land\ a\in\mathcal{A}_i(z),
$$

where $\mathcal{D}_i$ is the declared operating domain and $\mathcal{A}_i(z)$ an authority-granted action set. This is a **normative rule model**, not proof that software will comply; runtime enforcement and audit evidence are separate concerns.

For institutional governance, a rights-assignment relation may be represented as:

$$
G\subseteq\mathcal{A}\times\mathcal{D}\times\mathcal{R}\times\mathcal{C},
$$

where $\mathcal{A}$ denotes actors, $\mathcal{D}$ decisions, $\mathcal{R}$ rights such as propose/approve/veto, and $\mathcal{C}$ contexts. Such relations describe formal allocation of decision rights but may not represent informal power, incentives, or compliance. Those require additional evidence and often separate behavioral models.

**Worked classification.** In a regional power outage, protective relays execute millisecond closed-loop safety actions, grid operators coordinate restoration, independent utilities retain asset authority, and government agencies impose emergency requirements. One must model control loops and inter-organizational decision rights separately to understand delayed or conflicting actions.

**Record at minimum:** controlled variables, feedback and decision mechanisms, actor capabilities, delegation scope, override and fallback paths, authority/ownership, accountability, and evidence of safe handoffs. [R4, R9, R17, R23]

## Axis 11. Evolution, change, and lifecycle

**Question:** *How does the system develop, adapt, age, transform, or end?*

**Lifecycle phase** and **mode of evolution** are different notions. Engineered systems often have identifiable acquisition/development/operation/retirement processes, but an ecosystem or market need not possess a single formal lifecycle. ISO/IEC/IEEE 15288 addresses system lifecycle processes for engineered systems; NASA and INCOSE likewise emphasize lifecycle-oriented engineering [R8–R10].

**Level 1: Evolution and lifecycle**

- **11.1 Lifecycle position (especially engineered systems)**
  - **11.1.1 Concept/need exploration:** problem framing, needs, alternative concepts.
  - **11.1.2 Definition/development:** architecture, requirements, detailed design and build.
  - **11.1.3 Integration/verification/transition:** assembling, testing, acceptance, deployment.
  - **11.1.4 Operation/support:** delivery of capability, maintenance, upgrades, monitoring.
  - **11.1.5 Retirement/disposal/repurposing:** withdrawal, decommissioning, recycling, substitution.
- **11.2 Mode of change**
  - **11.2.1 Stable/slow-changing:** comparatively stationary composition or rules within the horizon.
  - **11.2.2 Incremental/adaptive:** gradual tuning, replacement, learning, maintenance.
  - **11.2.3 Transformational/rearchitecting:** major redesign, regime change, institutional transition.
  - **11.2.4 Evolutionary/selection-driven:** population variation and selective retention.
  - **11.2.5 Degrading/aging:** wear, obsolescence, structural deterioration.
- **11.3 Change organization**
  - **11.3.1 Planned/baseline-controlled:** change subject to defined configuration control.
  - **11.3.2 Continuous delivery/adaptation:** frequent releases or operational adjustments.
  - **11.3.3 Uncoordinated/emergent:** local changes accumulate without global orchestration.
  - **11.3.4 Co-evolution:** coupled systems change reciprocally (e.g., technology, policy, user behavior).
- **11.4 Temporal continuity**
  - **11.4.1 Ephemeral:** transient assembly or event-specific coordination.
  - **11.4.2 Persistent:** stable identity maintained over a long period.
  - **11.4.3 Reconstituting:** components and membership change while a higher-level identity is maintained.

**Caveats.** An operational system often has components in different lifecycle phases simultaneously. “Retired” refers to a particular function or baseline, not necessarily disappearance of all material. In social or ecological systems, phases should be defined cautiously and empirically.

**Analytical implications.** Systems engineering uses lifecycle plans, configuration management, technology readiness, obsolescence analysis, requirements traceability, and maintenance optimization. Systems science uses path dependence, evolutionary modeling, regime transitions, adaptive cycles, and longitudinal network analysis.

A lifecycle description identifies the activities and decisions through which a system is conceived, realized, operated, modified, supported, and retired. An **evolutionary description** explains how its structure or behavior changes, including unplanned adaptation, replacement, selection, aging, and path dependence. The distinction matters because an infrastructure network may be continuously operational while individual devices are being designed, installed, maintained, and decommissioned at the same time.

![A persistent system identifier linked to successive configuration baselines, with separate valid and record times.](img/12-identity-and-time.svg)

*Figure 12. Changes in configuration and claim-entry date are not necessarily changes of referent identity. Intervals are illustrative.*

Versioning and identity require explicit rules. If every server in a cloud service is replaced, is it the same service? Often yes under a continuity rule based on mission, institutional identity, contract, or public interface. If an organization is reorganized after a merger, different stakeholders may reasonably apply different continuity criteria. Engineers should therefore track **persistent identity**, **configuration baseline**, **membership**, **relationships**, and **valid time** separately. Historical provenance is essential for failure analysis and requirements traceability.

Aging and obsolescence are also different. Physical degradation changes performance or failure rate; technology obsolescence concerns supportability or availability of replacements even when an item functions perfectly. **Path dependence** occurs when history matters beyond present measured quantities; regulations, installed base, skills, and switching costs may make a technically attractive migration infeasible.

Represent a time-dependent configuration as:

$$
C(t)=\bigl(E(t),R(t),\theta(t),b(t)\bigr),
$$

where $E(t)$ is the element set, $R(t)$ the current relationships, $\theta(t)$ element/rule attributes, and $b(t)$ the system boundary. A released baseline $C^{(v)}$ is a controlled **snapshot**, which need not equal the live configuration if undocumented changes occur. Model migration events with $C^{(v+1)}=T(C^{(v)},e_v)$, retaining a trace to the change rationale and evidence.

For components whose time-to-failure admits a hazard function $h(t)$, survival reliability is:

$$
R(t)=\Pr(T>t)=\exp\!\left(-\int_0^t h(s)\,ds\right).
$$

Aging is represented only if $h$ varies with time or relevant condition; a constant-hazard model does **not** imply wear-out. Maintenance and repairable-system availability require a different model of restoration and repeated failures.

For lifecycle economic analysis, a discounted expected cost over a specified horizon can be expressed as:

$$
\mathrm{LCC}(a)=C_0(a)+\sum_{t=1}^{T}
\frac{\mathbb{E}[C_t(a)]}{(1+r)^t},
$$

where $a$ is an alternative, $r$ is a justified discount rate, and $C_t$ includes appropriately defined lifecycle costs. The expression does not incorporate all nonmonetary harms; environmental and distributional consequences may need separate objectives or constraints.

**Worked classification.** A hospital clinical platform can be in “operation” for users while individual modules undergo iterative releases and legacy interfaces approach retirement. An outage investigation may require the exact deployed configuration at the event time, not merely the design that passed earlier acceptance tests.

**Record at minimum:** persistent IDs, life-phase for the SoI and key constituents, baseline versions, configuration changes, effective dates, support and end-of-life status, degradation mechanisms, and identity-continuity rules. [R8, R9, R10, R21]

## Layer C — Engineering and analytical assessment

## Axis 12. Criticality, value, assurance, and consequences

**Question:** *What matters about performance or failure, who is affected, and what evidence is necessary?*

These classifications are **conditional on mission, use, regulation, stakeholders, and failure consequences**. A particular component can be noncritical in a laboratory but safety-critical once embedded in an aircraft or medical device. “Criticality” is not identical to “reliability,” and neither is a universal intrinsic type.

**Level 1: Criticality, value, and assurance**

- **12.1 Consequence domain**
  - **12.1.1 Safety-critical:** failure can cause unacceptable injury or harm.
  - **12.1.2 Security-critical:** confidentiality, integrity, availability, or other security properties are consequential.
  - **12.1.3 Mission-/service-critical:** failure jeopardizes essential operational objectives.
  - **12.1.4 Environment-/society-critical:** failures produce material ecological, public welfare, or systemic harm.
  - **12.1.5 Financial-/reputation-critical:** significant economic, legal, or trust consequences.
- **12.2 Quality and assurance objective**
  - **12.2.1 Reliability/availability:** probability of correct operation; fraction of time operational under stated conditions.
  - **12.2.2 Maintainability/supportability:** speed and feasibility of restoring or sustaining function.
  - **12.2.3 Resilience/recoverability:** ability to absorb, adapt to, and recover from disturbances.
  - **12.2.4 Safety/security/privacy:** protection against specified hazards, threats, and misuse.
  - **12.2.5 Sustainability/equity/human welfare:** life-cycle environmental and social effects.
- **12.3 Evidence and assurance needs**
  - **12.3.1 Low-formality evidence:** appropriate for limited-consequence exploratory contexts.
  - **12.3.2 Verified requirements/test evidence:** specified acceptance criteria and traceability.
  - **12.3.3 High-assurance argument:** systematic safety/security claims supported by evidence, independent review as required.
  - **12.3.4 Continual assurance:** operational monitoring and updating of assurance evidence as environments evolve.
- **12.4 Value and stakeholder plurality**
  - **12.4.1 Single dominant objective:** one documented performance priority.
  - **12.4.2 Multiobjective trade-offs:** cost, quality, safety, schedule, sustainability, etc.
  - **12.4.3 Conflicting stakeholder values:** trade-offs across differently affected actors.
  - **12.4.4 Distributional/long-horizon effects:** benefits and harms vary by population and time.

**Risk formalism.** When probabilities and losses are defensible, a simplified expected-loss expression is:

$$
\mathbb{E}[L]=\sum_{k=1}^{K}P(H_k)\,\mathbb{E}[L\mid H_k]
$$

where **Hₖ** are mutually exclusive and collectively exhaustive scenarios/events under the chosen model. Real risk analysis may need dependencies, tail effects, uncertainty in probabilities, ambiguous outcomes, and ethical/legal constraints. **Expected loss is not an adequate stand-alone safety criterion**, especially for catastrophic outcomes.

For engineering trade-offs, a vector of evaluation objectives may be written:

$$
\min_{d\in\mathcal{D}}\Bigl(f_1(d),\ldots,f_p(d)\Bigr)
\quad\text{subject to}\quad
h_j(d)\leq 0
$$

where **d** is a design or policy alternative. A Pareto-efficient solution cannot improve one objective without worsening at least one other objective, given the feasible set and stated objective directions. Real engineering decisions additionally involve stakeholder legitimacy and nonnegotiable constraints.

**Caveats.** A “risk score” is not universally transferable between projects. Security threats are purposeful and adaptive in ways that random failure models may not capture. The same system may simultaneously be safety-, mission-, environment-, and security-critical.

**Analytical implications.** Hazard analysis, FMEA/FMECA, fault trees, STPA, probabilistic risk assessment, assurance cases, reliability block diagrams, resilience stress tests, lifecycle assessment, multi-criteria decision analysis, and economic analysis.

Criticality concerns the **consequences of failure in a particular mission and context**. It is not interchangeable with reliability (how consistently a function is performed), availability (time or probability of readiness), safety (freedom from unacceptable harm), security (protection against relevant threats), resilience (absorbing, adapting, and recovering), or assurance (structured justification supported by evidence). High reliability does not automatically imply safety, as a reliably harmful behavior can be unacceptable. A safety argument must specify hazards, assumptions, mitigations, operating domain, and evidence.

A system can be safety-, mission-, security-, and environment-critical simultaneously. Criticality should be tied to a *hazard–scenario–stakeholder–consequence* record instead of a single vague score. For uncertain futures, expected loss may be insufficient: rare catastrophic failures and unequal exposure warrant tail-risk, worst-case, or equity-sensitive analysis. A formal assurance case should separate claims, argument structure, and supporting evidence, with configuration and validity dates.

![Requirements and intended-use claims linked to verification and validation evidence and an assurance assessment.](img/13-assurance.svg)

*Figure 13. Verification addresses specified requirements; validation addresses fitness for intended use. Assurance assesses the justification for scoped claims from evidence and criteria.*

**Verification** asks whether an implementation meets its specified requirements; **validation** asks whether the selected solution is appropriate for its intended use; **assurance** asks whether justified confidence has been established for specified claims. Passing tests is evidence but does not guarantee safety in every environment. Human, institutional, and environmental harms may also resist reduction to a single numeric utility.

For mutually exclusive and exhaustive scenarios $H_k$ with credible probabilities, expected loss is:

$$
\mathbb{E}[L]=\sum_{k=1}^{K}\Pr(H_k)\,\mathbb{E}[L\mid H_k].
$$

If scenario sets overlap, summing their risks this way double counts loss; scenario definition and joint-event handling matter. When probability models are not defensible, use scenarios, bounds, stress testing, and qualitative evidence instead.

For a **nonrepairable** independent series system whose entire mission requires all $n$ components to survive time $t$:

$$
R_{\mathrm{series}}(t)=\prod_{i=1}^{n}R_i(t).
$$

For independent redundant parallel paths with success if any path functions:

$$
R_{\mathrm{parallel}}(t)=1-\prod_{i=1}^{n}\bigl(1-R_i(t)\bigr).
$$

Independence and the fault logic are crucial; common-cause failures can invalidate both simple expressions. For a two-state repairable process with constant failure and restoration rates, steady-state availability is:

$$
A_{\infty}=\frac{\mu}{\lambda+\mu}
=\frac{\mathrm{MTBF}}{\mathrm{MTBF}+\mathrm{MTTR}},
$$

under consistent renewal/repair assumptions. Real operations may require scheduled downtime, dependencies, spare-parts delays, and nonconstant hazards.

A tail-risk objective for loss $L$ is conditional value at risk:

$$
\mathrm{CVaR}_{\alpha}(L)
=\inf_{\eta\in\mathbb{R}}
\left[\eta+\frac{1}{1-\alpha}\mathbb{E}(L-\eta)_+\right],\qquad 0<\alpha<1.
$$

Here $(z)_+=\max(z,0)$. CVaR describes a chosen loss distribution's tail; it does not solve unknown scenario probabilities or ethical disagreements about whose losses count.

**Worked classification.** A smart medication pump may have strong uptime statistics but still be safety-critical due to dose-selection errors, cybersecurity exposures, and alarm/handoff hazards. Assurance should connect those scenarios to requirements, mitigations, verification tests, field observations, and residual-risk decisions.

**Record at minimum:** operational context, stakeholder and consequence types, failure/hazard scenarios, uncertainty representation, explicit acceptance criteria, assurance claims, evidence and reviewers, and residual risks. [R9, R10, R16, R24]

## Axis 13. Observability, modelability, identifiability, and uncertainty

**Question:** *What can we know about the system, how reliably, and with which analytical tools?*

This axis concerns both the system **and the observer's information position**. Distinguish *observability* (whether internal states can be inferred from outputs under assumptions), *identifiability* (whether model parameters or structures can be inferred), *modelability* (whether a model is adequate to a purpose), and *uncertainty* (what is unknown or variable). Their meanings differ between control theory, statistics, qualitative systems inquiry, and practice.

**Level 1: Observability, modelability, and uncertainty**

- **13.1 Access to states and mechanisms**
  - **13.1.1 Directly measurable:** principal target quantities can be sensed with defined accuracy.
  - **13.1.2 Indirectly observable/inferable:** states can be reconstructed using measurements and a model.
  - **13.1.3 Partially observable/latent:** important states are hidden or measured only through proxies.
  - **13.1.4 Structurally unobservable under selected model/sensors:** distinct states cannot be distinguished from available outputs.
- **13.2 Parameter and causal identification**
  - **13.2.1 Identifiable:** different parameter values lead to distinguishable evidence under defined experiments.
  - **13.2.2 Weakly/practically identifiable:** technically identifiable but poorly constrained with available data.
  - **13.2.3 Non-identifiable/confounded:** several explanations are observationally equivalent.
  - **13.2.4 Intervention-dependent:** causal identification requires experimental or quasi-experimental variation.
- **13.3 Modeling suitability**
  - **13.3.1 Mechanistic/formal modelable:** credible structure and parameters support predictive modeling.
  - **13.3.2 Empirical/statistical modelable:** useful patterns can be inferred without full mechanistic understanding.
  - **13.3.3 Qualitative/soft-systems modelable:** rich descriptions, stakeholder worldviews, and causal hypotheses support understanding.
  - **13.3.4 Model-limited/open-world:** boundaries, data, or mechanisms shift too rapidly for reliable general predictions.
- **13.4 Uncertainty source**
  - **13.4.1 Aleatory/variability:** modeled randomness or irreducible outcome variation at current resolution.
  - **13.4.2 Epistemic/knowledge-limited:** uncertain mechanisms, states, parameters, or structures.
  - **13.4.3 Scenario/deep uncertainty:** plausible futures and their probabilities are not agreed or credibly quantifiable.
  - **13.4.4 Strategic/reflexive uncertainty:** agents alter behavior in response to forecasts, rules, or other agents.
- **13.5 Validation and evidence maturity**
  - **13.5.1 Conceptual hypothesis:** provisional and weakly tested model.
  - **13.5.2 Calibrated against observations:** parameters aligned to observed behavior.
  - **13.5.3 Validated for a defined use:** evidence supports adequacy within stated conditions and acceptance criteria.
  - **13.5.4 Continuously updated/monitored:** model performance and uncertainty are tracked as conditions change.

For a linear time-invariant system, a classical **observability** condition uses the matrix:

$$
\mathcal{O}=
\begin{bmatrix}
C\\ CA\\ CA^2\\ \vdots\\ CA^{n-1}
\end{bmatrix},
\qquad \mathrm{rank}(\mathcal{O})=n
$$

This criterion applies only to its linear state-space assumptions. It should **not** be generalized as a universal numerical test for whether a society, ecosystem, or enterprise is “observable.”

For uncertainty updating, Bayesian inference can be expressed as:

$$
 p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}
$$

where **D** is evidence. The resulting posterior depends on the model, assumptions, likelihood, prior, and data quality; a narrow posterior does not prove the model structure is correct.

**Analytical implications.** Sensor architecture, estimation, experiment design, causal inference, uncertainty quantification, Bayesian analysis, sensitivity testing, validation planning, and robust decision-making. When formal prediction is not justified, qualitative systems mapping and participatory scenario analysis are legitimate, clearly labeled alternatives.

![State observability, parameter identifiability and model predictive validity answer different questions from the same measurements.](img/14-knowledge-and-models.svg)

*Figure 14. Different knowledge limitations call for different tests and interventions; none alone establishes causal truth.*

**Observability** asks whether internal states can be reconstructed from specified inputs and measurements within a model. **Identifiability** asks whether distinct model parameters or structures produce distinguishable evidence. **Predictive validity** asks whether a model produces sufficiently accurate results for its intended use, population, horizon, and conditions. **Uncertainty** describes incomplete knowledge, variability, or disagreement about outcomes or models. A system may be observable but poorly identifiable; well calibrated but invalid under a changed environment; or statistically predictable without a defensible causal mechanism.

In engineering practice these distinctions lead to different interventions. If states are unobservable, instrument the system or revise the state model. If parameters are not identifiable, collect new kinds of data or design informative experiments. If forecasts fail after policy change, investigate distribution shift and feedback between prediction and behavior. If several credible model families yield conflicting outcomes, represent model-form uncertainty rather than tuning one model to apparent precision.

Evidence maturity should be linked to the **decision being supported**. A rough causal map may be adequate to expose stakeholder disagreements; a safety-critical control law may require quantified error bounds, verified assumptions, and test coverage. More detailed models are not automatically more trustworthy if their additional parameters cannot be constrained or their structure is wrong.

A standard measurement model is:

$$
y_t=h(x_t,\theta,u_t)+v_t,
$$

where $x_t$ is latent state, $\theta$ unknown parameters, and $v_t$ measurement discrepancy. Observability depends on the complete dynamics, measurement map, inputs, and horizon. A rank test for a linear time-invariant realization is already given above; it cannot replace an empirical sensor-placement or data-quality study.

Global *structural identifiability* of $\theta$ can be expressed as injectivity of the model-to-observation law:

$$
p(y_{0:T}\mid\theta_1,u_{0:T})
=p(y_{0:T}\mid\theta_2,u_{0:T})
\quad\Longrightarrow\quad \theta_1=\theta_2,
$$

for all admissible experiments in the chosen class. If the implication fails, more of the same uninformative data may not distinguish the parameters. This is distinct from practical identifiability under finite, noisy observations.

Under differentiability and regularity assumptions, the Fisher information matrix is:

$$
\mathcal{I}(\theta)=
\mathbb{E}_{\theta}\!\left[
\nabla_{\theta}\log p(D\mid\theta)\,
\nabla_{\theta}\log p(D\mid\theta)^{\!\top}
\right].
$$

Small eigenvalues can indicate weakly informed parameter directions in the local statistical model. A large information matrix does not ensure structural correctness, unconfounded causality, or external validity.

For differentiable measurement function $z=g(x)$ with state covariance $\Sigma_x$, first-order uncertainty propagation gives:

$$
\Sigma_z\approx J_g\,\Sigma_x\,J_g^{\top},
\qquad J_g=\left.\frac{\partial g}{\partial x}\right|_{\hat{x}}.
$$

This is a local linear approximation; large uncertainty, discontinuities, and multimodality may require Monte Carlo simulation, interval methods, or alternative uncertainty models. Measurement uncertainty and model-form uncertainty should not be silently merged. [R27]

**Worked classification.** A water network may have many pressure sensors but poor observability of a leak's exact location because multiple pipe failures produce similar measurements. Instrumentation design, active tests, parameter identifiability, and posterior predictive checks address different weaknesses. A convincing model report states which decision is supported and which alternatives remain observationally equivalent.

**Record at minimum:** states/parameters of interest, sensor and data coverage, observation horizon, design of experiments, parameter-identification method, uncertainty sources, model validity domain, evidence maturity, and decision consequences. [R11, R12, R22, R27]

---
# Part III — Applying the taxonomy in systems engineering and analysis

## 14. An operational classification procedure

To classify an actual system, do **not** begin by choosing 13 labels in isolation. Begin with the question and system boundary. A repeatable sequence is:

1. **Declare the inquiry:** What decision, scientific explanation, engineering change, or assurance claim must be supported? Include stakeholders and horizon.
2. **Identify the system of interest:** Name the entity or activity being treated as a system. Describe its boundary and neighboring systems.
3. **Select viewpoints and resolution:** Choose functional, physical, logical, organizational, informational, behavioral, or other views relevant to the inquiry.
4. **Profile identity (Axes 1–4):** Record genesis, constitutive elements, functions, and engineering context, allowing multiple labels and nonapplicability.
5. **Profile organization and behavior (Axes 5–11):** Specify scale, topology, boundary interactions, dynamics, complexity, authority, and evolution. State operating regime and model assumptions.
6. **Profile analytical obligations (Axes 12–13):** Identify consequence severity, performance and assurance criteria, data quality, uncertainty, and model limits.
7. **Choose methods:** Match questions, system attributes, evidence, required confidence, constraints, and stakeholder needs to one or more complementary methods.
8. **Challenge the classification:** Test alternative boundaries, historical changes, unexpected stakeholders, and failure/edge cases.
9. **Record provenance:** Document reasons, data sources, responsible analysts, confidence, review dates, and model versions.
10. **Iterate:** Revise the profile as the system and inquiry evolve.

![Classification workflow beginning with the inquiry and system boundary and returning from review to scope.](img/15-classification-workflow.svg)

*Figure 15. Classification is iterative: define the inquiry and scope; profile the layers; select methods; challenge claims and document provenance.*

### 14.1 Classification is a function of system *and context*

One can represent the resulting set of labels as:

$$
\mathcal{C}(S,q,b,t,e)=\{c_1,c_2,\ldots,c_k\}
$$

where **S** is the referent system, **q** the inquiry, **b** the boundary/viewpoint, **t** the time or lifecycle condition, **e** the available evidence, and **C** a set of qualified classification assertions. Grouping these assertions by axis yields $\mathcal P(s,q)$ in Section 3.1; the apparent functional notation describes the produced profile, not an inevitable or uniquely determined truth. Competing assessments can be retained. Classifications need not be permanent or independent of study context.

### 14.2 Minimum classification record

A recommended practical record looks like this:

| Field | Purpose |
|---|---|
| System name and unique ID | Stable reference for the selected SoI |
| Inquiry/decision | Explains why a system is being classified |
| Boundary and exclusions | Prevents silent scope changes |
| Context and environment | Documents interactions and external conditions |
| Primary functions/outcomes | Connects taxonomy to stakeholder and scientific questions |
| Axis/subdimension/value | Stores one or many controlled labels |
| Evidence and confidence | Separates demonstrated facts from provisional interpretations |
| Operating regime and timeframe | Defines when the classification applies |
| Analytical methods selected | Links classification to planned work |
| Owner/reviewer/version | Makes the profile maintainable |

For a formal knowledge base, classification should be encoded as **claims with provenance**, rather than unqualified attributes detached from their evidence.

## 15. Crosswalk: system questions, characteristics, and methods

The classification helps select methods but cannot replace problem formulation. The table is a **decision aid**, not a deterministic algorithm.

| Analytical/engineering question | Relevant axes | Candidate methods | What to verify before using them |
|---|---|---|---|
| What are the elements, interfaces, and responsibilities? | 2, 4, 5, 6, 7 | System context diagrams, MBSE, interface analysis, N² diagrams, dependency maps | Boundary, ownership, semantics of interfaces |
| What functions are required, and how are they allocated? | 3, 4, 6, 12 | Functional decomposition, architecture trade studies, requirements analysis | Stakeholder intent and validation criteria |
| How does behavior unfold over time? | 7, 8, 11, 13 | Differential equations, hybrid simulation, time-series modeling, system dynamics | State definitions, timescales, calibration |
| How do queues, events, or resource constraints affect capacity? | 3, 5, 8, 12 | Discrete-event simulation, queueing theory, scheduling, operations research | Arrival/service assumptions, demand variation |
| What effects arise from network structure? | 5, 6, 7, 9 | Graph theory, network science, flow optimization | Node/edge definitions, capacity, direction, interdependence |
| How do agents adapt or compete? | 1, 9, 10, 11 | Agent-based modeling, game theory, evolutionary methods | Behavioral rules, incentives, empirical validation |
| Can we maintain or steer a desired state? | 7, 8, 10, 13 | Feedback control, estimation, optimization, robust/MPC control | Controllability, observability, actuator limits, uncertainty |
| What might fail, cascade, or cause harm? | 6, 7, 9, 12 | Hazard analysis, STPA, FMEA, FTA, common-cause analysis, stress testing | Hazard definitions, dependencies, scenario coverage |
| Which design or policy alternative should we select? | 3, 11, 12, 13 | Multi-criteria decision analysis, trade studies, cost-benefit analysis, robust optimization | Feasibility, stakeholder values, distributional effects |
| Are system predictions credible? | 8, 13 | Verification, validation, calibration, sensitivity analysis, uncertainty quantification | Model purpose, data independence, extrapolation limits |
| What are the governance and coordination failure modes? | 4, 6, 10, 11, 12 | Enterprise architecture, institutional analysis, organizational network analysis, responsibility matrices | Decision rights, incentives, legitimacy |
| How does intervention alter a wider system? | 1, 7, 9, 10, 11, 12 | Causal diagrams, system dynamics, agent-based models, scenarios, participatory methods | Externalities, feedback, reflexivity, counterfactual assumptions |
| How should performance be measured and assured? | 3, 8, 12, 13 | Requirements traceability, reliability engineering, assurance cases, operational monitoring | Mission conditions, thresholds, evidence strength |

### 15.1 Use more than one method when the system crosses domains

Many high-consequence systems need complementary models. A regional power grid might combine electrical power-flow models, control-theoretic frequency models, stochastic component reliability models, cyber threat models, and institutional coordination models. These representations answer **different questions**. Joining them requires explicit interface variables and assumptions, not just placing their outputs in the same report.

### 15.2 The engineering lifecycle crosswalk

| Engineering activity | Primary questions | Especially relevant axes |
|---|---|---|
| Need/problem framing | What value, capability, or problem exists in context? | 1, 3, 4, 7, 12 |
| Requirements and concept definition | What must be true, for whom, and under what conditions? | 3, 4, 7, 12, 13 |
| Architecture synthesis | What elements, functions, and interfaces are required? | 2, 5, 6, 10 |
| Detailed analysis and design | Will the proposed dynamics and interactions meet objectives? | 6, 7, 8, 9, 13 |
| Integration and verification | Does the realized design conform to specified requirements? | 4, 6, 8, 12, 13 |
| Validation and acceptance | Does the resulting system meet stakeholder needs in its intended environment? | 3, 7, 12, 13 |
| Operations and sustainment | Can capability be maintained and adapted at acceptable cost/risk? | 8, 10, 11, 12 |
| Retirement and transition | What consequences, obligations, and replacements remain? | 7, 11, 12 |

**Verification** asks whether a product or system meets its specified requirements; **validation** asks whether it serves its intended use and needs in context. Depending on the standard and project, detailed definitions may differ; retain the project’s governing definition in assurance plans.

## 16. Case studies: applying all 13 axes

The examples below describe **particular systems of interest and inquiries**, not universal labels for every system bearing the same name. They demonstrate why a faceted profile is more informative than a single classification.

### Case A — Natural watershed under drought and land-use change

**Inquiry:** Estimate water availability and flood/drought effects under alternative land-management and climate scenarios. **SoI:** watershed hydrological-ecological processes. **Boundary:** catchment draining to a specified outlet, including selected reservoirs and abstractions as external or internal based on the analytical purpose.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Naturally formed geomorphology with human-modified land cover |
| 2. Composition | Physical-fluid, geological, biological, ecological, and human-influenced |
| 3. Function | Transport, store, transform water and nutrients; ecosystem functions are observed rather than intentionally designed |
| 4. Engineering context | No intrinsic product/service class; it enters engineered water-management service/infrastructure context when interventions are studied |
| 5. Scale | Nested soil, stream, basin, and regional levels; seasonal to multidecade timescales |
| 6. Architecture | Branching drainage network, reservoirs, land-use patches, connectivity through runoff and groundwater |
| 7. Boundary/coupling | Open to precipitation, evaporation, groundwater exchange, extraction, upstream/downstream effects |
| 8. Dynamics | Nonlinear, seasonal, partially stochastic, continuous processes with discrete operations |
| 9. Complexity | Multi-scale feedback, ecological adaptation, possible thresholds |
| 10. Control/governance | Natural regulation plus distributed water management across jurisdictions |
| 11. Evolution | Erosion, ecological succession, infrastructure and land-use change |
| 12. Assurance/value | Flood safety, water security, ecological condition, agriculture, distributional water rights |
| 13. Knowledge limits | Sparse measurements, scenario uncertainty, structural model uncertainty |

**Candidate methods:** hydrological mass balance, distributed catchment models, GIS/spatial analysis, climate scenarios, ecological and social impact assessment, multiobjective planning. **Major failure mode:** treating the hydrological catchment boundary as if it also enclosed all relevant economic, jurisdictional, or ecological consequences.

### Case B — Aircraft flight-control system in a larger aircraft

**Inquiry:** Demonstrate commanded stability and acceptable safety under specified flight and failure conditions. **SoI:** flight-control subsystem; the aircraft, crew, maintenance systems, and atmospheric environment remain important to context.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Intentionally engineered product |
| 2. Composition | Cyber-physical: sensors, computers, actuation, control surfaces, operators |
| 3. Function | Sense, compute, control/regulate aircraft motion |
| 4. Engineering context | Product subsystem within aircraft product; supported by service/enterprise lifecycle systems |
| 5. Scale | Fast control dynamics; lifecycle spans years and many aircraft |
| 6. Architecture | Redundant, hierarchical and distributed components; explicit interfaces |
| 7. Boundary/coupling | Strong feedback coupling to aerodynamic plant; external weather and pilot inputs |
| 8. Dynamics | Continuous flight dynamics, discrete mode transitions, nonlinear behavior; local linear models may be used |
| 9. Complexity | Complicated integrated engineering with nonlinear coupling and potentially emergent failure interactions |
| 10. Control/governance | Closed-loop automated control plus human and supervisory authority |
| 11. Evolution | Certification baseline, upgrades, maintenance, retirement |
| 12. Assurance/value | Safety-critical, high availability and fault-tolerance obligations |
| 13. Knowledge limits | Sensor/state-estimation constraints, model fidelity, rare-failure evidence |

**Candidate methods:** requirements traceability, architecture and interface models, control and stability analysis, hybrid-mode analysis, fault trees, FMEA, scenario simulation, verification and validation, assurance argument. **Major failure mode:** showing nominal control stability while neglecting mode confusion, common-cause failures, or interaction between automation and human operators.

### Case C — Hospital medication delivery as a sociotechnical service

**Inquiry:** Reduce medication errors without degrading access or increasing staff workload unacceptably. **SoI:** end-to-end medication ordering, verification, dispensing, administration, and monitoring within a hospital.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Deliberately designed institutional workflow with historical/evolving practices |
| 2. Composition | People, professional roles, software, physical medications, devices, procedures |
| 3. Function | Transform clinical orders into safe treatment delivery; coordinate information and resources |
| 4. Engineering context | Human-intensive service within an enterprise; embedded products and external services |
| 5. Scale | Individual actions, ward workflows, hospital-wide operations; minutes to months |
| 6. Architecture | Layered decisions, interdepartmental handoffs, digital records, local autonomy |
| 7. Boundary/coupling | Tightly linked to labs, suppliers, pharmacy, patients, external regulations |
| 8. Dynamics | Discrete-event and queueing behavior; feedback through monitoring and escalations |
| 9. Complexity | Variable demand, shifting priorities, human adaptation, workarounds |
| 10. Control/governance | Clinician judgment, institutional protocols, professional and regulatory oversight |
| 11. Evolution | Changes in staffing, software, guidelines, clinical practice, patient mix |
| 12. Assurance/value | Patient safety, privacy, care quality, timeliness, workforce wellbeing, cost |
| 13. Knowledge limits | Incomplete error reporting, qualitative context, workflow variability |

**Candidate methods:** process mapping, service blueprinting, human factors, discrete-event simulation, hazard analysis, causal analysis, participatory systems mapping, safety monitoring. **Major failure mode:** assuming a technically correct software workflow necessarily yields safe practice in the presence of time pressure, local workarounds, and conflicting incentives.

### Case D — Regional electric power system as a cyber-physical SoS

**Inquiry:** Improve reliability and decarbonization while retaining affordable service and resilience to outages. **SoI:** a selected region’s generation, transmission, distribution, grid operations, and market/coordination arrangements. Whether it is formally an **SoS** depends on the independence of its participating systems and chosen SoI boundary.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Designed infrastructure co-evolving with demand, markets, and regulation |
| 2. Composition | Electrical, mechanical, computational, human, economic, institutional |
| 3. Function | Transform/generate, transport, store, exchange, and regulate energy |
| 4. Engineering context | Service and enterprise contexts; potentially a directed or acknowledged/federated SoS depending on governance |
| 5. Scale | Devices to continental networks; subsecond to multidecade phenomena |
| 6. Architecture | Interconnected network, mixed central/decentral dispatch, multiple administrative domains |
| 7. Boundary/coupling | Strong physical network coupling; fuel, weather, cyber, and financial dependencies |
| 8. Dynamics | Differential-algebraic dynamics, discrete switching, stochastic demand and renewables |
| 9. Complexity | Cascades, constraints, multi-actor adaptation, time-scale interaction |
| 10. Control/governance | Automatic local control, supervisory dispatch, multiple owners and regulators |
| 11. Evolution | Asset aging, grid expansion, changing generation mix, software upgrades |
| 12. Assurance/value | Reliability, safety, security, affordability, emissions, resilience |
| 13. Knowledge limits | Forecast and model error, hidden dependencies, rare compound events |

**Candidate methods:** power-flow and transient stability models, network reliability, market and optimization models, cyber-physical risk analysis, scenario planning, co-simulation, resilience testing. **Major failure mode:** separately optimizing generation, markets, and reliability without representing the mechanisms that couple them.

## 17. Additional cross-domain examples

| System | Especially discriminating labels | Most informative contrasting question |
|---|---|---|
| Forest ecosystem | Natural biological/ecological, adaptive, open, multi-scale | How do feedback and disturbances affect long-term ecological resilience? |
| Global commodity market | Social/institutional, exchange, multi-agent, distributed, reflexive | How do incentives and information alter prices or coordination? |
| Large language model serving stack | Engineered software-intensive service, distributed computation, stochastic output generation under chosen settings, evolving deployment | What changes with model version, data distribution, operational control, and user context? |
| Epidemic transmission network | Biological/social, open, networked, stochastic, evolving | How do contact topology, behavior, and intervention alter spread? |
| Semiconductor fabrication plant | Engineered product/service infrastructure, tightly coupled processes, discrete-event and continuous dynamics | Which bottlenecks and failure modes dominate yield and throughput? |
| Municipal emergency-response network | Sociotechnical, interorganizational, possibly SoS, dynamic, mission-critical | What coordination structure works during compound disruptions? |
| Mathematical proof system | Designed abstract, formal, rule-based | What claims are derivable under specified axioms and inference rules? |
| Managed agricultural landscape | Hybrid natural/engineered, ecological-economic, adaptive, multiscale | How do water, labor, ecology, and market decisions co-evolve? |

For abstract systems, some axes such as physical openness or safety criticality may be **not applicable to the abstract object itself** but relevant to a physical implementation or use context.

---
# Part IV — Formal ontology and implementation guidance

## 18. A browsing hierarchy to complement the 13 axes

People often need a visible hierarchy even when the scientifically correct representation is faceted. The following is a **navigation aid** that privileges genesis and composition; it is **not an exclusive partition**. A system may appear in more than one branch and the arrows are not all strict subtype relations.

```text
SYSTEMS (real, postulated, or conceptual systems of interest)
|
+-- A. Predominantly naturally arising
|   +-- A1. Physical and geophysical
|   |   +-- Astronomical/cosmological
|   |   +-- Geological/geophysical
|   |   +-- Atmospheric/hydrological
|   +-- A2. Biological
|   |   +-- Molecular/cellular
|   |   +-- Physiological/organismal
|   |   +-- Population/evolutionary
|   +-- A3. Ecological
|       +-- Communities/food webs
|       +-- Ecosystems/landscapes
|       +-- Planetary biogeochemical systems
|
+-- B. Predominantly intentionally designed
|   +-- B1. Physical technical systems
|   |   +-- Mechanical/structural
|   |   +-- Electrical/electronic
|   |   +-- Chemical/thermal/fluid
|   +-- B2. Digital and information systems
|   |   +-- Software/computational
|   |   +-- Data/knowledge/information
|   |   +-- Communication/cybernetic
|   +-- B3. Human-organizational and service systems
|   |   +-- Teams/processes/workflows
|   |   +-- Enterprises/services
|   |   +-- Institutional/governance arrangements
|   +-- B4. Designed abstract systems
|       +-- Formal/mathematical/logical
|       +-- Conceptual/semantic
|       +-- Models/specifications/architectures
|
+-- C. Predominantly emergent social or co-evolved
|   +-- C1. Social/institutional emergent
|   |   +-- Informal norms/communities
|   |   +-- Economic/market networks
|   |   +-- Political/cultural systems
|   +-- C2. Sociotechnical/cyber-physical hybrid
|   |   +-- Human-machine operations
|   |   +-- Federated infrastructure and SoS
|   |   +-- Platform/ecosystem systems
|   +-- C3. Ecotechnical/bioengineered hybrid
|       +-- Managed ecosystems/agriculture
|       +-- Biomedical and bioindustrial
|       +-- Coupled human-natural systems
|
+-- D. Systems viewed as representations
    +-- D1. Conceptual models
    +-- D2. Mathematical/formal models
    +-- D3. Computational/simulation models
    +-- D4. Physical scale models/digital twins
```

**Why D is separate:** a representation can be an engineered system in its own right, but its relation to what it represents is **models**, not **is a subtype of**. Treat D as a *viewpoint/role catalog*, not a disjoint fourth origin class. In a formal ontology, navigation and semantic relationships must be kept distinct.

**How to use the tree:** locate the approximate family, then apply the 13 axes to distinguish systems that have similar appearance but different architecture, dynamics, governing institutions, assurance obligations, or modelability.

## 19. Ontological relations, distinctions, and a machine-readable systems knowledge model

The 13 axes classify systems; an **ontology** additionally describes what kinds of things exist *in the model*, how those things relate, and which inferences are permitted. This difference is fundamental. Two systems may both be sociotechnical, distributed, dynamic, and mission-critical while having radically different constituent relationships, contractual responsibilities, control loops, hazards, and dependencies. The graph of relationships gives a classification its explanatory and engineering value.

This section supplies an **proposed ontology profile** suitable for adaptation to systems-science studies, systems analysis, architecture repositories, and MBSE. It is **not** an official INCOSE/ISO/OMG ontology or an exact serialization of SysML v2. It intentionally distinguishes *ontological claims about a referent* from *analytical assumptions, classifications, requirements, and evidence-backed judgments*. Formal alignments with SysML v2, OWL, SKOS, PROV-O, and SHACL would require additional mappings, not simply changing file extensions [R17–R22].

**Master relationship table.** The table begins with foundational system relations, followed by a broader set of typed relations. It is intentionally written in ordinary systems-engineering language: the first column gives a human-readable relation; Section 19.3 specifies the more precise candidate predicate names, operand types, and inference caveats. None of these labels is automatically a normative OWL/SysML property. The table is a reference catalog, not a claim that every edge belongs in every model.

| Relationship | Meaning | Example | Common modeling mistake |
|---|---|---|---|
| **is-a** | Subtype or specialization | A lithium-ion battery is a type of electrochemical energy-storage system | Treating “part of” as “is-a” |
| **part-of** | Scoped compositional relation; use a distinct membership predicate for group membership | A flight-control computer is part of an aircraft avionics architecture | Assuming a part inherits all whole-system properties |
| **interacts-with** | Exchanges or constraints across an interface | Aircraft receives pilot commands | Omitting direction, medium, or conditions |
| **performs** | Function/behavior realization | A pump performs fluid transport | Assuming a function is necessarily intentional |
| **has-property** | Characteristic of an entity under a condition | Grid segment is weakly coupled in a specified model | Treating context-dependent descriptors as universal |
| **controlled-by** | Regulation or command relation | Actuator controlled by flight controller | Confusing command with legal governance |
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

1. **`is-a` describes a subtype, not membership of an individual in a class.** Read `LithiumIonBattery is-a Battery` as class specialization (`specializes` or `subclass_of`); read `BatteryUnit17 instance-of LithiumIonBattery` as class instantiation (`instance_of`). Taxonomic inference is valid only when the class membership conditions really establish inclusion. OWL distinguishes subclass axioms from class assertions [R17].
2. **Parthood, membership, containment, and constituency are distinct relations.** Use `structural_part_of` for a defined whole–part relation, `member_of` for organizational/collection membership, `contained_in` for containment, and `constituent_system_of` when system-of-systems independence matters. These relations have different logical and temporal rules.
3. **Interaction, connection, interface, and flow are distinct.** `connects_to` establishes connectivity, `has_interface` identifies an interaction surface or contract, `exchanges_with` records exchange, and directed flows need source, target, operand, and operating conditions. `interacts-with` is a useful human-readable umbrella but too broad to support strong inferences by itself.
4. **Role, function, capability, performance, and purpose are distinct.** `has_role_in` is scoped to a context, `performs` concerns a function, `provides_capability` concerns a conditional ability, and measured performance needs observations and acceptance criteria. A normative purpose cannot be inferred solely from behavior.
5. **Dependencies, constraints, influences, and causes require separate predicates.** `depends_on` identifies a directed reliance, `constrains` limits admissible states or designs, `affects` notes influence, and `causes` requires substantive causal justification. Neither an observed correlation nor dependency alone proves causation.
6. **Authority is not technical control.** `owned_by`, `operated_by`, `controlled_by`, `commanded_by`, `governed_by`, and `regulated_by` differ in rights, responsibilities, and mechanisms. A relation may be true only during a particular contract or emergency declaration.
7. **Models, specifications, evidence, and realized systems are different referents.** `models` / `modeled_by`, `specifies`, `supported_by`, `verifies`, and `validates` should not be collapsed into a generic `describes` predicate.
8. **Temporal and contextual qualifications are usually necessary.** Scope, viewpoint, valid time, source, status, and uncertainty belong to each relationship claim as appropriate; absence of a link in an open-world graph does not imply the opposite claim. A given predicate is not symmetric, transitive, or causal by default [R17–R21].

For classes $A$ and $B$ and individual $x$, the intended `is-a` / `instance-of` semantics can be expressed as:

$$
A \sqsubseteq B \quad\Longrightarrow\quad \forall x\,(x\in A \Rightarrow x\in B)
$$

Neither parthood nor operational dependence entails class specialization or causation:

$$
\mathrm{partOf}(x,y,c,t) \not\Rightarrow \mathrm{isA}(x,y)
$$

$$
\mathrm{dependsOn}(x,y,c,t) \not\Rightarrow \mathrm{causes}(y,x,c,t)
$$

**Relationship registry versus implementation coverage.** The master table is the human-facing *candidate vocabulary*. Section 19.3 defines detailed semantics for many of its rows; the companion YAML implements a **selected core subset**, plus a small human-label-to-predicate mapping so that familiar labels such as `is-a` remain discoverable. Creating a production ontology requires normalizing labels, defining domains/ranges and qualification rules, and making any additional predicates explicit in the machine vocabulary.

### 19.1 What the ontology must represent: entities, kinds, roles, and assertions

The core ontology should distinguish a referent identifier $s$, its scoped description $\mathcal S^0_{s,q}$, and the assertions about both. An admissible description identifies elements, typed organizing relationships or constraints, and a membership policy; the ontology records and qualifies those commitments rather than assuming every asserted description is correct. A `SystemView` record may link the referent, context, boundary policy, element references, organizing relation/constraint references, and evidence. Classification assertions link that same referent and context to the profile in Section 3.1.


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

A useful top-level typing inventory distinguishes **enduring referents** (people, equipment, institutions), **occurrents** (events, processes, activities), **abstract structures** (formal systems, mathematical objects), **information artifacts** (plans, models, requirements, evidence), and **contexts** (viewpoints, scenarios, boundaries). These categories need not be globally disjoint. Under Section 1.1, `System` is a broad kind of organized whole whose instances may occupy more than one such category; it is not restricted to enduring physical objects. This is a pragmatic separation, not a claim that all philosophical ontologies adopt exactly these labels. In particular, a software service can be represented both as a deployed operational system and as a specification or implementation artifact: the relationship between these representations must be made explicit.

An ontology graph can be expressed as:

$$
\mathcal K=(\mathcal C,\mathcal I,\mathcal P,\mathcal A,\mathcal Q,\mathcal V)
$$

where **$\mathcal C$** is the set of classes and defined concepts; **$\mathcal I$** contains identified individuals; **$\mathcal P$** is the predicate vocabulary; **$\mathcal A$** is the set of contextual assertions; **$\mathcal Q$** is the set of constraints and reasoning rules; and **$\mathcal V$** is the set of controlled vocabularies, including the thirteen axes. These symbols describe an information model, not a physical system's dynamics.

For a particular relation claim, use a first-class assertion object:

$$
 a_i=(s_i,p_i,o_i,c_i,[t_i^-,t_i^+),m_i,e_i,\sigma_i)
$$

where **$s_i$** and **$o_i$** are its subject and object, **$p_i$** the typed predicate, **$c_i$** the context/viewpoint, **$[t_i^-,t_i^+)$** its valid-time interval, **$m_i$** the epistemic modality (observed, specified, inferred, hypothesized, required), **$e_i$** the evidence/provenance references, and **$\sigma_i$** the assertion's review status (asserted, provisional, contested, rejected, superseded). Context and time qualifiers may be absent only when the predicate's meaning truly supports an unqualified claim.

This *reified assertion* design makes contradictory stakeholder accounts representable without silently choosing one as truth. It also supports evidence updates, temporal reasoning, and configuration changes.

![A classified-as claim links a particular entity to a taxon and carries contextual qualifiers and evidence.](img/16-ontology-assertion.svg)

*Figure 16. A qualified assertion is a first-class object, not an unqualified type edge; it can remain provisional or contested.*

### 19.2 Key ontological distinctions and category errors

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

**Important nuance on “is-a.”** Some modeling platforms use `is-a` informally for both *subclass of* (class-to-class) and *instance of* (individual-to-class). A rigorous profile should use separate predicates: `specializes` or `subclass_of` for the former, and `instance_of` for the latter. A controlled-vocabulary `broader` relation is a navigational concept relation and is **not automatically equivalent** to formal subclassing: SKOS explicitly provides its own semantics for concept hierarchies and mappings [R18].

**Important nuance on system-of-interest roles.** Use `System` for the broad kind of identifiable organized whole, `system_of_interest` for a contextual role, and `structural_part_of`, `functional_subsystem_of` and `constituent_system_of` for scoped relationships with distinct criteria. Inside/outside status is determined by the declared boundary rather than by these type names. A power grid can be external to a hospital's medication process in one study and be the SoI in another. Preserve its stable identity while qualifying each role by context.

### 19.3 A richer relation vocabulary, grouped by semantic family

The following is a **candidate relation catalog**, not a claim that every predicate is standardized. Domain and range describe *recommended operand categories*. Some predicates are binary for ease of navigation but ought to be represented as contextual assertions when conditions matter. A relation should not be regarded as universally transitive, symmetric, or causal unless that is justified explicitly.

#### A. Type systems, vocabulary, and identity

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `instance_of` | Individual → Class | This particular entity instantiates a defined type |
| `specializes` | Class → Class | Subtype relation with explicit inheritance criteria |
| `has_role_in` | Entity → Context/Role | Entity plays a role in a specified scope; record role assignment separately if the role itself needs identity |
| `classified_as` | Entity → Taxon | Facet label applied with evidence, viewpoint, and status |
| `broader_concept_than` | Taxon → Taxon | Navigation/knowledge-organization breadth; **not necessarily** class inclusion |
| `equivalent_concept_to` | Concept → Concept | Strong conceptual correspondence; not necessarily identical individuals |
| `maps_approximately_to` | Concept → Concept | Cross-ontology mapping without claiming full equivalence |
| `same_referent_as` | Identifier/individual → Identifier/individual | Identity claim requiring a defensible identity criterion and provenance |

#### B. Constitution, aggregation, membership, and space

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

#### C. Interaction, interface, flows, and coupling

| Predicate | Intended subject → object | Intended semantics and caveat |
|---|---|---|
| `connects_to` | Element/interface → Element/interface | Presence of a connection; direction and use may be unspecified |
| `has_interface` | Element → Interface | Defined interaction surface or agreement |
| `interfaces_with` | System → System | Interaction established through specified interface(s) |
| `exchanges_with` | System → System | Resource/information exchange; use a flow record for direction and quantity |
| `transmits_to` | Source → Recipient | Directed transfer of named operand under a protocol or medium |
| `receives_from` | Recipient → Source | Explicit inverse transfer view, often qualified by received item |
| `senses` | Sensor/agent → Property | Observation intent or capability; not necessarily a successful observation |
| `actuates` | Controller/actuator → Element | Directs change in a physical/logical state |
| `coupled_to` | System → System | Mutual or directed linkage; qualify coupling mechanism and strength |
| `feeds_back_to` | Process/output → Earlier process/input | Closes a feedback path with direction and lag |

**Flows should usually be represented as entities** or n-ary records with *source port, target port, operand, quantity/unit, rate, direction, protocol, latency, loss, security class, and relevant state*. This prevents the uninformative statement “A interacts with B” from concealing whether the link carries power, messages, matter, authority, or value. Measurements belong to their observation/flow records, not to an unqualified generic edge.

#### D. Function, capability, behavior, and allocation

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
| `has_operating_mode` | System → Mode | Mode membership; may be state- or event-dependent |

#### E. Institutions, authority, agency, and rights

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

#### F. Dependencies, mechanisms, and causality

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

#### G. Models, semantics, provenance, and lifecycle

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

#### H. Requirements, risks, and assurance traceability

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

**Catalog discipline:** Avoid introducing vague predicates such as `associated_with`, `has`, or `related_to` as substitutes for carefully typed connections. They may be useful as search/navigation fallbacks but carry little reasoning value. Where a predicate admits several distinct interpretations, define subproperties (e.g., power dependence vs information dependence), or add mandatory qualifiers. The companion YAML catalog deliberately implements a **selected core subset**, while the full table acts as a candidate extension registry.

### 19.4 Relation properties and legitimate inference

Each predicate should be documented with at least: **domain**, **range**, **definition**, **direction**, **inverse (if any)**, **temporal/context requirements**, **evidence rule**, and explicit **inference permissions**. When meaningful, also declare whether it is reflexive, irreflexive, symmetric, asymmetric, transitive, or functional. These terms have formal meanings in OWL 2 [R17], but the local profile below must not be mistaken for automatically valid OWL axioms.

For a **strict, consistently scoped structural parthood** predicate $P(x,y)$ (read “$x$ is a proper structural part of $y$”), a useful constraint set is:

$$
\forall x\;\neg P(x,x)
$$

$$
\forall x,y,z\;\bigl(P(x,y)\land P(y,z)\bigr)\Rightarrow P(x,z)
$$

These express irreflexivity and transitivity for that specially defined relation. They **do not** imply that *member-of*, *contained-in*, *participates-in*, or *functional allocation* is transitive. Moreover, the inference is valid only when the links share compatible configuration, decomposition semantics, context, and time intervals. In engineering data, an apparently cyclic part graph may indicate an illegal decomposition, a bidirectional dependency mistaken for parthood, or two conflicting viewpoints.

For a graph slice at context $c$ and time $t$, a contextual relation can be written:

$$
P_{c,t}(x,y)\land P_{c,t}(y,z)\Rightarrow P_{c,t}(x,z)
$$

**Do not** infer $P_{c_1,t_1}(x,z)$ from links defined in incompatible contexts or non-overlapping times. If a component changes assemblies, its structural containment is an **interval-valued assertion**, not an eternal fact.

Similarly, `depends_on` should generally **not** be treated as unrestricted transitive. If function A depends on B, and B depends on C, there may be a mediated dependency, but alternative paths, spare capacity, redundancy, and operating modes can defeat the naive implication that A fails when C fails. Model dependency as a conditional, typed statement:

$$
D(A,B\mid c,\omega,m)
$$

where **$c$** is context, **$\omega$** an operating scenario, and **$m$** a dependency mechanism. A hazard pathway requires analysis of these conditions, not merely graph reachability.

`controlled_by` and `governed_by` are also **not inverses**: one concerns regulation or command over operational variables; the other concerns authority and rules. `owned_by` does not imply either. Likewise, `implements`, `satisfies`, `verifies`, and `validates` form different traceability claims and should never be collapsed into one generic `traces_to` edge for reasoning.

### 19.5 Relations that are naturally n-ary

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

$$
 f=(s,p_s,t,p_t,q,\mu,\ell,\kappa,\omega)
$$

where **$s,t$** are source and target, **$p_s,p_t$** ports, **$q$** the operand (matter, energy, information, value, etc.), **$\mu$** measures or rate, **$\ell$** latency, **$\kappa$** the applicable contract/protocol, and **$\omega$** conditions or operating mode. Some fields may be unknown without making the entire record unusable.

### 19.6 Boundaries, time, identity, and competing viewpoints

A system boundary is neither a universal geometric box nor a timeless membership list. Define a **boundary policy**: which elements and interactions count as part of the system *for the current inquiry*. Possible policies include physical enclosure, operational responsibility, causal relevance, jurisdiction, network reachability, or an analytic convention.

**Three independent temporal notions** should be available in a mature implementation:

1. **Valid time:** when a claim is intended to be true of the world or model referent.
2. **Transaction/record time:** when a claim entered or changed in the repository.
3. **Model or scenario time:** when a modeled event occurs inside an analysis scenario (which may concern hypothetical or future conditions).

These are not interchangeable. A simulation of a 2030 disruption conducted in 2026 is neither an observation from 2030 nor a 2030-valid real-world architectural assertion. OWL-Time provides established constructs for instants, intervals, and temporal relations [R21].

**Identity criteria** should accompany long-lived system entities. An airline, watershed, or regional dispatch enterprise may remain “the same system” despite replacing many parts; a particular deployed server instance may cease to exist when replaced. Choosing an identity criterion clarifies whether `supersedes` means a new baseline of the same system, a successor system, or merely a changed model.

**Multiple viewpoints** are legitimate, particularly in human activity systems. For example, an ambulance service may be treated as (a) an operational dispatch resource, (b) a legally independent operator, or (c) a healthcare service provider. Rather than enforcing one rigid hierarchy, attach role, scope, and assertions to a declared viewpoint. Conflicting classifications can remain **contested** until investigated.

### 19.7 Formalize uncertainty, truth status, and provenance separately

An observation, a stated requirement, an analyst hypothesis, and a verified finding need different epistemic treatment. Recommended assertion fields are:

- **Polarity:** positive or explicitly negative (not to be inferred from absence).
- **Modality:** observed, inferred, specified, required, or hypothesized.
- **Review status:** asserted, provisional, contested, rejected, or superseded.
- **Applicability:** applicable, not applicable, or undetermined.
- **Evidence:** stable identifiers for supporting and challenging material.
- **Confidence and limitations:** confidence level or probability only with a defined interpretation and assessment method.
- **Provenance:** originating source/activity/agent, reviewer, dates, and transformations.

If a confidence number is included, it must not be treated as a universal truth probability merely because it falls between zero and one. Expert confidence scales, model-based posterior probabilities, and measured frequencies are different objects. PROV-O supplies useful standard concepts for entities, activities, agents, derivation, generation, and attribution [R19]. SOSA/SSN is a relevant extension for the distinction between sensors, observations, observable properties, and results [R22].

A repository should generally adopt an **open-world posture** for real-world knowledge: absence of a relation is not proof of its negation. A specific closed dataset (e.g., an approved equipment bill of materials) can apply closed-world validation *within declared completeness bounds*. Local integrity checks and ontological reasoning therefore have different jobs.

### 19.8 How classification assertions connect to the 13 axes

Store each axis assignment as a **typed classification assertion**, rather than as a single undifferentiated string on a system node. A system can have multiple compatible taxa within an axis and multiple, possibly conflicting, assignments across viewpoints. A classification record should link (a) system identity and scoped view, (b) axis and subdimension identifiers, (c) controlled taxon code when assigned, (d) viewpoint/context and any representation concerned, (e) polarity, modality, applicability and review status, (f) valid time and configuration, and (g) evidence and provenance.

A useful logical relation is:

$$
\mathrm{Classifies}(s,a,k,c,e,\sigma)
$$

where **$s$** is a system, **$a\in\{1,\ldots,13\}$** an axis, **$k$** a taxon, **$c$** the context, **$e$** the evidence basis, and **$\sigma$** the review status. A missing value should **not** be silently converted into `false`, `not applicable`, or a default class.

**Axis-specific constraints worth encoding:**

- **Axis 1:** origin mechanism is not identical to present-day composition.
- **Axis 2:** multiple substrates are permitted; an abstraction layer must be named.
- **Axis 3:** distinguish observed function, intended purpose, and capability assurance.
- **Axis 4:** system-of-systems labels require evidence of constituent independence and applicable governance form; natural systems may be not applicable.
- **Axis 5:** scale values require organizational/spatial/temporal dimensions and level of resolution.
- **Axis 6:** specify whether centralization refers to data, computation, control, decision rights, or ownership.
- **Axis 7:** “open/closed” must name exchange operand and timescale, not just a generic adjective.
- **Axis 8:** mathematical behavior claims apply to a model and regime; a discrete-event model is not the whole ontology of the real-world referent.
- **Axis 9:** emergence and adaptation claims should state evidence/mechanism; *complicated* is not a synonym for *complex*.
- **Axis 10:** control, agency, autonomy, and governance are separate subfields; autonomy needs task and operating domain.
- **Axis 11:** distinguish lifecycle stage from change mechanism, configuration history, and persistence of identity.
- **Axis 12:** criticality claims require stated consequences, stakeholder values, and assurance basis.
- **Axis 13:** observability/identifiability depend on instrumentation, models, and data; uncertainty needs a declared source and representation.

### 19.9 YAML implementation contract: structure and field semantics

The accompanying YAML example is a **syntactically parseable data-format illustration**, not a normative schema or ontology reasoner. It has deliberately explicit identifiers, typed entity records, a predicate registry, contextual relation assertions, classification claims for all thirteen axes, assumptions, interface flow details, requirements, hazards, a proposed simulation-model description, evidence, and validation rules. The example profile is maintained in the separately linked [`example.yaml`](./example.yaml) file for use in tooling.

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

**Full YAML example:** [Open `example.yaml`](./example.yaml). The companion presents a fictional regional dispatch scenario. It includes a minimal scoped system view and qualified classification claims aligned with Sections 1.1, 2.4, 3.1, and 19.7–19.8. Keep it in the same directory as this Markdown document. No real regional emergency network has been audited or certified here.



### 19.10 Validation strategy: syntax, structure, semantics, and assurance

A successful YAML parser establishes **only syntax**, not scientific or engineering truth. A usable implementation should apply several validation layers:

1. **YAML parsing and structural shape:** Check duplicate keys, node types, required fields, data types, allowed enumerations, and stable IDs. YAML 1.2 parsers may differ on edge cases; use quoted timestamps and numeric-looking taxon codes to avoid accidental scalar coercion.
2. **Referential integrity:** Every referenced system, evidence record, context, interface, model, hazard, and requirement resolves; all predicate IDs and taxon codes exist and refer to the intended axes.
3. **Domain/range and ontology constraints:** A `validates` claim links evidence/activity to a system or model, not a person to a file location. Model design decisions such as `structural_part_of` irreflexivity and cycle detection should be checked per consistent context and time slice.
4. **Temporal and configuration consistency:** Valid intervals have ordered endpoints; a structural configuration cannot simultaneously assert mutually exclusive placements in the same released baseline unless explicitly modeled as alternatives or contested assertions.
5. **Scientific/engineering claim discipline:** No unproven causal links, assurance claims without criteria, “closed” systems without the named operand, or SoS independence without justification. This layer usually requires human review and domain methods, not merely a schema engine.
6. **Source and provenance checks:** Evidence is attributable, dated, relevant to the asserted use, and versioned. Supporting records do not themselves prove a proposition; they provide a documented basis for review.
7. **Reasoning and application tests:** Run competency queries, compare results with expert judgments, and test classification agreement over a set of heterogeneous systems.

![The validation strategy distinguishes syntactic, referential, semantic, temporal, evidential, and application checks.](img/17-validation-layers.svg)

*Figure 17. Each validation layer tests a different failure mode. Parsing or shape conformance alone does not establish empirical validity or assurance.*

**Validation is not logical entailment.** OWL 2 can define vocabulary semantics and infer consequences under its logic [R17]; SHACL can check shapes and graph constraints [R20]. Neither, by itself, proves a safety case or confirms that a model accurately represents reality. The YAML `validation_rules` are human-readable intended checks, **not SHACL code**; implementing them requires a validator or conversion to a formal schema and shape language.

A compact example of a traceability completeness query is:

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

### 19.11 Competency questions: what the ontology should let us answer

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

### 19.12 Alignment with established modeling and knowledge standards

A custom YAML profile is useful as a neutral interchange or implementation sketch; long-term interoperability calls for explicit transformations into established standards and ontologies. The following are **candidate alignments**, not claims of drop-in equivalence:

| Established resource | Potential role | Caution |
|---|---|---|
| **SysML v2 / KerML** [R23] | Architecture definitions/usages, parts, ports, connections, allocations, actions, requirements, verification cases | Map terms to the actual metamodel; this YAML is not SysML v2 syntax |
| **OWL 2** [R17] | Class/property semantics, inverses, disjointness, and selected reasoning | Incorrect transitivity or identity axioms create false deductions |
| **SKOS** [R18] | Facet concepts, definitions, hierarchy/navigation, vocabulary mappings | `skos:broader` is not automatically formal `subClassOf` |
| **PROV-O** [R19] | Evidence lineage, agents, activities, attribution and derivation | Attribution does not establish factual truth |
| **SHACL** [R20] | Cardinality, required links, type and value constraints on graph data | Shape conformance is not proof of adequacy or safety |
| **OWL-Time** [R21] | Valid-time intervals, events, temporal relations | Distinguish real and simulated time axes |
| **SOSA/SSN** [R22] | Sensors, observable properties, observations, actuations and results | An observed value requires feature-of-interest and time/context |
| **ISO/IEC/IEEE 15288** [R8] | Lifecycle and governance of engineering processes | The standard is not itself a universal ontology schema |

**Suggested development pattern:** begin with the domain-neutral ontology and controlled axes; implement the core graph and evidence model; validate with several cross-domain exemplars; then create explicit mappings for SysML v2 and RDF/OWL ecosystems. Preserve the original assertion IDs so model transformations, exports, and successive refinements remain auditable.

---

## 20. Where the framework may still need more dimensions

Thirteen umbrella axes are a strong starting point, but they are **not a proof of completeness**. The following candidate facets may become standalone axes in a large research ontology or specialist engineering framework:

| Candidate facet | Current location | Reason to split it out if needed |
|---|---|---|
| Information semantics/interoperability | 2, 6, 7 | Syntax, semantic alignment, trust and interoperability are central to SoS integration |
| Stakeholder, institutional and power relations | 4, 10, 12 | Social systems analysis may need dedicated authority, legitimacy, and equity descriptors |
| Resource intensity and constraints | 3, 7, 12 | Energy, materials, labor, computing and finance can dominate feasibility |
| Spatial and temporal rhythms | 5, 8, 11 | Timing, synchronization, delays and geographical footprint may warrant independent treatment |
| Controllability and reachability | 10, 13 | Observability does not imply ability to control or reach target states |
| Robustness, fragility and resilience | 9, 12 | Some analyses need explicit failure tolerance, degradation and recovery profiles |
| Human cognition, culture and trust | 2, 10, 12, 13 | Important in human-centered and organizational systems |
| Ethical, legal and regulatory constraints | 4, 10, 12 | Often governance requirements rather than intrinsic properties |
| Security threat/adversary model | 8, 10, 12, 13 | Intentional threats are not reducible to random faults |
| Sustainability and planetary impact | 7, 11, 12 | Cross-boundary, long-horizon impacts deserve structured metrics |
| Evolutionary fitness/viability | 3, 9, 11 | Organisms, organizations and adaptive ecosystems may require viability-specific methods |
| Epistemological viewpoint/ontology of inquiry | Foundations, 13 | Interpretive and critical systems thinking may reject purely objectivist classification |

**Recommended policy:** Keep 13 top-level umbrellas for navigation, but allow finer **subfacets** when a use case demands them. Do not defend the number 13 at the expense of a more coherent ontology.

## 21. Development roadmap for a research-grade taxonomy

**Phase 1 — Controlled vocabulary.** Turn the Level 2–3 descriptions into unique identifiers and concise definitions. Mark terms as exclusive, multi-label, conditional, or non-applicable. Add examples and counterexamples.

**Phase 2 — Ontology relations.** Separate subtype, part-of, interacts-with, operates-in, controlled-by, governed-by, and modeled-by. Establish formal constraints and provenance rules.

**Phase 3 — Representative corpus.** Build a corpus of perhaps 50–100 well-documented systems spanning technical, natural, ecological, institutional, informational, and hybrid domains. Include multiple viewpoints for the same system.

**Phase 4 — Inter-rater testing.** Have practitioners and researchers independently classify case systems; analyze disagreement, ambiguity, and unnecessary redundancy; revise terms.

**Phase 5 — Method-selection crosswalk.** Link profile features and analytical questions to candidate modeling approaches, required evidence, assumptions, and failure modes. Validate decisions with worked studies.

**Phase 6 — MBSE/knowledge-graph integration.** Implement typed data and relationships, requirements and verification/validation traces, architecture viewpoints, model references, configuration and change control.

**Phase 7 — Maintenance.** Assign stewardship, versioning, review cadence, and a process for resolving disputed terminology and adding new domain-specific subtypes.

---

# Part V — Foundations and references

## 22. Intellectual lineage: what is borrowed and what is proposed

This document integrates several overlapping intellectual traditions:

- **General systems theory and systems science** provide the ambition to identify structures and patterns that recur across different domains. Kenneth Boulding's 1956 hierarchy is an influential historical example; it is not used here as a rigid evolutionary ladder [R13].
- **Soft systems and human activity systems** highlight problem framing, stakeholder worldviews, purposeful activity, and the fact that a system boundary can be constructed for inquiry. Checkland's writings are a useful counterbalance to purely technical taxonomies [R14].
- **Functional classification** by Magee and de Weck motivates the process × operand representation, while their broader discussion demonstrates that origin, boundaries, dynamics, and ownership offer complementary classifications [R5, R7].
- **SEBoK** provides integrated systems-science and systems-engineering knowledge and four major overlapping engineered-system contexts: product, service, enterprise, and SoS [R1–R4].
- **INCOSE, ISO/IEC/IEEE, and NASA practice** inform the engineering emphasis on lifecycle, requirements, architecture, integration, verification/validation, risk, and assurance [R8–R10, R15].
- **Modeling and analysis disciplines** inform the treatment of mathematical dynamics, systems analysis, simulation, model purpose, uncertainty, and method selection [R11, R12, R16].

**Distinctive contributions of this framework:** the proposed minimal definition and scoped formal criterion, twelve construction principles, the grouping into three layers and 13 umbrellas; many of the Level 2–3 divisions; the relationship between classification, evidence, and method selection; and the proposed machine-readable profile and quality checks. These should be treated as hypotheses for further development, not received doctrine.

## 23. Source bibliography and further reading

Sources are presented as ordinary Markdown links. Official pages and primary works are preferred where available. A standard's public landing page does not necessarily provide its full normative text.

**Primary systems-engineering and systems-science resources**

- **[R1]** SEBoK, [Systems Science](https://sebokwiki.org/wiki/Systems_Science) and [Foundations of Systems Engineering](https://sebokwiki.org/wiki/Foundations_of_Systems_Engineering). Cross-domain theory and systems-engineering foundations.
- **[R2]** SEBoK, [Engineered Systems](https://sebokwiki.org/wiki/Engineered_Systems), [Applications of Systems Engineering](https://sebokwiki.org/wiki/Applications_of_Systems_Engineering), and [Structure of the SEBoK](https://sebokwiki.org/wiki/Structure_of_the_SEBoK). Product/service/enterprise/SoS contexts.
- **[R3]** SEBoK, [Engineered System Context](https://sebokwiki.org/wiki/Engineered_System_Context), [System Context](https://sebokwiki.org/wiki/System_Context_%28glossary%29), and [Introduction to Systems Engineering Fundamentals](https://sebokwiki.org/wiki/Introduction_to_System_Fundamentals). Context, boundaries, and SoI.
- **[R4]** SEBoK, [Systems of Systems](https://sebokwiki.org/wiki/Systems_of_Systems_%28SoS%29) and [SoS glossary definition](https://sebokwiki.org/wiki/System_of_Systems_%28SoS%29_%28glossary%29). Operational and managerial independence; directed, acknowledged, collaborative, and virtual SoS types.
- **[R5]** Magee, C. L. and de Weck, O. L. (2004), [Complex System Classification](https://dspace.mit.edu/entities/publication/1e99585f-cd4d-41b7-ae96-0cb60e54f5f2), MIT repository. Foundational functional process × operand classification.
- **[R6]** SEBoK, [System Boundary glossary](https://sebokwiki.org/wiki/System_Boundary_%28glossary%29). Boundary as a meaningful observer distinction.
- **[R7]** SEBoK, [Complex System Classification](https://sebokwiki.org/wiki/Complex_System_Classification) and [Emergence and Complexity](https://sebokwiki.org/wiki/Emergence_and_Complexity). Perspectives on classification and emergent behavior.

**Standards, lifecycle, and engineering practice**

- **[R8]** ISO/IEC/IEEE, [15288:2023 — System life cycle processes](https://www.iso.org/standard/81702.html). Normative systems lifecycle process standard (landing page).
- **[R9]** NASA, [Systems Engineering Handbook](https://www.nasa.gov/reference/systems-engineering-handbook/). Lifecycle engineering, systems integration, design and management.
- **[R10]** INCOSE (2023), [*Systems Engineering Handbook*, Fifth Edition](https://www.incose.org/resource/incose-systems-engineering-handbook-a-guide-for-system-life-cycle-processes-and-activities-5th-edition/). Systems engineering processes and activities.
- **[R11]** SEBoK, [System Analysis](https://sebokwiki.org/wiki/System_Analysis) and [Analysis and Selection between Alternative Solutions](https://sebokwiki.org/wiki/Systems_Analysis_Approach). Trade studies, comparisons, and evaluation of alternatives.
- **[R12]** SEBoK, [Representing Systems with Models](https://sebokwiki.org/wiki/Representing_Systems_with_Models), [System Modeling Concepts](https://sebokwiki.org/wiki/System_Modeling_Concepts), and [Types of Models](https://sebokwiki.org/wiki/Types_of_Models). Model types, viewpoints, and purpose.
- **[R15]** ISO/IEC/IEEE, [29148:2018 — Requirements engineering](https://www.iso.org/standard/72089.html). Requirements processes and related engineering practice (landing page).
- **[R16]** SEBoK, [Model-Based Systems Engineering (MBSE)](https://sebokwiki.org/wiki/Model-Based_Systems_Engineering_%28MBSE%29), [Risk Management](https://sebokwiki.org/wiki/Risk_Management), and [Systems Engineering and Other Disciplines](https://sebokwiki.org/wiki/Systems_Engineering_and_Other_Disciplines).

**Formal ontologies, semantic interoperability, and systems modeling**

- **[R17]** W3C, [OWL 2 Web Ontology Language: Structural Specification](https://www.w3.org/TR/owl2-syntax/). Classes, properties, transitivity, inverses, property restrictions and formal ontology constructs.
- **[R18]** W3C, [SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/skos-reference/). Controlled concept schemes, broader/narrower relations, and vocabulary mappings.
- **[R19]** W3C, [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/). Provenance entities, activities, agents, attribution, generation, and derivation.
- **[R20]** W3C, [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/). Graph-shape and constraint validation; distinct from proving physical or operational claims.
- **[R21]** W3C/OGC, [Time Ontology in OWL](https://www.w3.org/TR/owl-time/). Temporal instants, intervals, duration, and interval relations.
- **[R22]** W3C/OGC, [Semantic Sensor Network Ontology (SSN/SOSA)](https://www.w3.org/TR/vocab-ssn/). Sensor, observation, observable-property, and result representations.
- **[R23]** OMG, [Systems Modeling Language (SysML) 2.0 Specification](https://www.omg.org/spec/SysML/2.0). Definition/usage modeling, parts, ports, interfaces, actions, allocations, requirements, and verification cases; an alignment target, not the native format of this document's YAML example.

**Historical and theoretical perspectives**

- **[R13]** Boulding, K. E. (1956), [“General Systems Theory—The Skeleton of Science”](https://pubsonline.informs.org/doi/abs/10.1287/mnsc.2.3.197), *Management Science*, 2(3), 197–208. Historical hierarchical treatment of systems and generality.
- **[R14]** Checkland, P. (1981), *Systems Thinking, Systems Practice*. See also the SEBoK's [Systems Analysis Approach](https://sebokwiki.org/wiki/Systems_Analysis_Approach) for discussion of soft systems and problem situations. The Checkland tradition emphasizes human activity, models of purposeful activity, and multiple stakeholder worldviews.


**Mathematical and analytical references**

- **[R24]** NIST, [*SP 800-30 Rev. 1: Guide for Conducting Risk Assessments*](https://csrc.nist.gov/pubs/sp/800/30/r1/final). Domain-specific risk-assessment framework; its risk guidance does not define the proposed 13-axis taxonomy.
- **[R25]** NetworkX, [*Algebraic Connectivity*](https://networkx.org/documentation/stable/reference/generated/networkx.linalg.algebraicconnectivity.algebraic_connectivity.html). Second-smallest Laplacian eigenvalue for connectedness of undirected graphs under applicable assumptions.
- **[R26]** TU Wien, [*Modelling and Simulation Cookbook: System Dynamics and Stock–Flow Models*](https://modelling-and-simulation-cookbook-5355d2.git-pages.tuwien.ac.at/notebooks/system-dynamics/system-dynamics-stockflow/). Relationship between stock-flow representations and executable differential-equation models.
- **[R27]** NIST, [*Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results*](https://www.nist.gov/publications/simple-guide-evaluating-and-expressing-uncertainty-nist-measurement-results). Measurement models, error propagation, probability, and limits of uncertainty evaluation.

## 24. Glossary of potentially ambiguous terms

| Term | Meaning in this document |
|---|---|
| **System** | Identifiable organized whole constituted by elements and relationships or constraints, under a scoped representation (Section 1.1) |
| **System of interest** | A system selected for a stated inquiry; a contextual role rather than a subtype |
| **System view** | Scoped representation of a referent with a boundary, elements, organization, and context; not the referent itself |
| **Axis/facet** | A family of descriptive questions and associated classification values; not necessarily one independent scalar dimension |
| **Type** | A class defined by membership criteria; should not be assumed exclusive of other types |
| **Attribute/property** | Characteristic assigned to a particular system, context, and sometimes time |
| **State** | Information sufficient for the chosen dynamical representation under its assumptions |
| **Boundary** | A selected distinction specifying inclusion and interaction with the environment |
| **Subsystem** | System treated as a constituent within another system |
| **System of systems** | An arrangement of constituent systems with meaningful operational and managerial independence coordinated or interacting to produce wider capabilities |
| **Emergence** | Whole-system patterns or capabilities arising through interactions not adequately represented by isolated-element descriptions alone |
| **Complexity** | A multi-aspect property of system structure, behavior, adaptation, interdependence, or analysis difficulty; not a universal scalar |
| **Autonomy** | Degree of operational independence in specified tasks or environments |
| **Governance** | Allocation of authority, rules, accountability, and coordination mechanisms |
| **Observability** | Inferability of internal states from available observations under a specified model |
| **Identifiability** | Inferability of parameters or model features from evidence under specified assumptions |
| **Model validity** | Adequacy of a model for a declared use, domain, and performance standard |
| **Aleatory uncertainty** | Variation treated probabilistically under a defined model |
| **Epistemic uncertainty** | Uncertainty due to incomplete knowledge of states, parameters, relationships, or model structure |
| **Assurance** | Reasoned and evidence-based confidence that claims about a system are justified for a defined use or criterion |
| **Sociotechnical** | Interdependent people, institutions, technology, and processes jointly shaping outcomes |
| **Cyber-physical** | Computational/communication processes coupled to physical processes, often through feedback |

## 25. Closing synthesis

The **best unifying principle is not “everything belongs in one branch,” but “an identifiable organized whole can be described through a declared boundary, contextual relationships, and disciplined facets appropriate to an inquiry.”** The minimal system definition supports the ontology, the twelve construction principles constrain assertions, and the thirteen axes supply the multidimensional profile; none replaces evidence or purpose-specific modeling.

The proposed operational chain is:

**Define the system of interest and context → Identify origin, composition, and functions → Characterize structure and dynamics → Evaluate criticality and knowledge limits → Select and validate analytical/engineering methods → Reassess as the system evolves.**

The 13 axes provide broad coverage, but the most important safeguards are conceptual: **do not conflate a system with its model, part-whole relations with type relations, distributed architecture with decentralized governance, nonlinear dynamics with chaos, or uncertainty with risk**. Used with explicit assumptions and provenance, the taxonomy can function as a reference vocabulary, a systems-analysis checklist, and a starting point for a formal ontology or MBSE knowledge base.


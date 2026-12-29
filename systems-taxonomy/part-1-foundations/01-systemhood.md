# 1. What counts as a system?

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part I](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [Next →](02-taxonomy-construction.md)

---

**On this page**

- [1.1 Formal definition and criteria for systemhood](#11-formal-definition-and-criteria-for-systemhood)
  - [Minimal formal representation](#minimal-formal-representation)
  - [Boundary cases and counterexamples](#boundary-cases-and-counterexamples)
- [1.2 Complementary views and working vocabulary](#12-complementary-views-and-working-vocabulary)
- [1.3 Extended formal representation](#13-extended-formal-representation)
- [1.4 A relational or network representation](#14-a-relational-or-network-representation)

## 1.1 Formal definition and criteria for systemhood

> **System.** An identifiable whole constituted by one or more elements organized through relationships or constraints, distinguishable from its environment under a specified context and level of resolution.

This is the proposed domain-neutral definition used throughout this framework. It applies to physical, biological, social, computational, institutional, processual, and abstract systems. It does not require a designer, intention, physical enclosure, measurable objective, input/output exchange, temporal dynamics, feedback, centralized control, adaptation, or emergence. These are **classifiable characteristics**, not necessary conditions of systemhood.

**Systemhood and the system of interest are distinct.** A referent can exist independently of an analyst's representation. A *system of interest* (SoI) is a particular referent selected for inquiry; its analyzed elements, boundary, organization, and descriptive resolution are qualified by the inquiry. A system's identity is established by a stated continuity or individuation criterion rather than by equality of its current parts or labels. Multiple descriptions may concern the same referent; multiple incompatible interpretations may also be retained as hypotheses. Neither situation makes the referent identical to a model.

### Minimal formal representation

Let $s$ denote a candidate referent and $q$ a declared inquiry context (question, viewpoint, level of resolution, and relevant horizon or conditions). Let $U_q$ be a declared universe of eligible elements and $B_{s,q}$ a boundary/membership policy delimiting the candidate whole. The **minimal scoped representation** is

<a id="section-01-formula-01"></a>

$$
\boxed{\mathcal S^0_{s,q}=(E_{s,q},R_{s,q},B_{s,q})}.
$$

For compactness, the variables **E**, **R**, and **B** below suppress the indices:

- **E** — the nonempty collection of constitutive elements at the selected resolution;
- **R** — typed organizing relationships, operations, or constraints on the elements; the representation may also capture boundary-crossing relationships to external entities;
- **B** — the membership policy that distinguishes included elements from the surrounding context.

In the simplest, crisp-boundary case, take $B:U_q\to\{0,1\}$, where 1 denotes inclusion. Then

<a id="section-01-formula-02"></a>

$$
E_B=\{e\in U_q\mid B(e)=1\}.
$$

The proposed admissibility criterion is

<a id="section-01-formula-03"></a>

$$
\begin{aligned}
\mathrm{AdmissibleSystemView}_q(E,R,B)\iff {}&
E\ne\varnothing \\
&\land E=E_B \\
&\land\mathrm{Organized}_q(E,R).
\end{aligned}
$$

Here `Organized` means that at least one relevant relationship, operation, or constraint contributes to specifying or explaining the whole's constitution, permitted configurations, collective structure, behavior, or identity. Mere co-listing, a shared label, or an arbitrary relation introduced only to make a set connected does not by itself establish organization. The relationship or constraint may be empirical (e.g., physical dependence) or specified (e.g., algebraic operations and axioms); it need not be a causal mechanism or a material flow.

This is an **explicit modeling criterion for admissible system descriptions**, not a mechanically decidable universal theory of existence. The organization predicate is a declared semantic commitment whose domain-specific evidence and operational definition must be supplied; it is not proven merely by writing a tuple. A particular classification of a real-world referent as a system can remain provisional until that criterion is adequately supported. The crisp membership equation is one special case: competing boundaries, context-dependent memberships, uncertain knowledge about membership, and graded boundaries can be represented explicitly by alternative policies, qualified assertions, or suitable extensions. An unknown membership claim is not the same as exclusion. The default profile assumes nonempty constitution; special degenerate formal structures may require an explicit extension.

![An illustrative system boundary showing internal elements, organizing relationships and an external entity linked by an interface.](../img/foundations/01-system-boundary.png)

*Figure 1. The minimal core is a distinction at a stated resolution, not necessarily a physical enclosure. Dashed boundaries denote the chosen membership policy; relationships, interfaces, and actual exchange are different concepts.*

### Boundary cases and counterexamples

| Candidate description | Why it does or does not satisfy the proposed criterion |
|---|---|
| Arbitrary list of unrelated items | Mere inclusion in a list is insufficient; a meaningful organizing relation or constraint has not been established. |
| Ecosystem | Biotic and abiotic elements interact through ecological and physical mechanisms; no designer or central controller is required. |
| Mathematical group | Elements, an operation, and defining axioms specify an abstract organized whole; matter and temporal behavior are not required. |
| Hospital care-delivery process | Constitutive roles, activities, information and handoffs organize a processual and sociotechnical referent; stakeholder purposes may differ. |
| A black-box controller represented as one element | May qualify at the chosen resolution when its internal organization or specified behavior is justified; abstraction does not entail an absence of organization. |
| A simulation of an ecosystem | May be a computational system in its own right, but its ecological referent and its computational realization must not be identified with one another. |

The objective is not to declare whether every imaginable collection is intrinsically a system. It is to require analysts to make the constitution, organization, boundary, and context that justify the system interpretation explicit. See Rule 12 for testing boundary cases and [Section 19](../part-4-ontology/19-ontology-and-implementation.md#19-ontological-relations-distinctions-and-a-machine-readable-systems-knowledge-model) for operational ontology semantics.

## 1.2 Complementary views and working vocabulary

A system can be described through several complementary views. Its **composition** identifies elements, including components that may themselves be systems when examined at a finer scale. Its **relational or network structure** describes how those elements are linked, organized, or constrained; topology alone does not establish that material, energy, information, or value actually flows along each connection. Its **process and flow structure** identifies exchanges, transformations, accumulation, and feedback across elements and the system boundary. Its **dynamic description** addresses states, events, transitions, operating regimes, and the history that may influence future behavior. Its **informational description** addresses stored records, encoded rules, learned representations, and the knowledge used by participating agents, where such concepts are meaningful. Finally, its **context** identifies environmental conditions, interfaces, stakeholders, constraints, and the inquiry for which the boundary was drawn.

These views are related but not interchangeable. **Structure** specifies possible arrangements and pathways; **flows** describe what passes through them; **state** describes the system at a chosen instant or interval; **history** records earlier events or transitions; and **knowledge** refers to information that can inform interpretation or action, not merely to the observer's description of the system. A causal dependency is not automatically an interface, a network link is not necessarily a flow channel, and an individual component's behavior does not necessarily determine the behavior of the whole without considering interactions. The taxonomy keeps these distinctions explicit so that different scientific and engineering models can describe the same system without being mistaken for identical representations.

The following terms form the working vocabulary of the framework. Their meanings are intentionally broad enough for cross-domain use, while remaining precise enough to support engineering classification and analysis.

| Term | Working definition | Example |
|---|---|---|
| **System** | An identifiable whole constituted by elements organized through relationships or constraints ([Section 1.1](#11-formal-definition-and-criteria-for-systemhood)). | Hospital care-delivery process, ecosystem, or formal logical system. |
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

## 1.3 Extended formal representation

The minimal view of [Section 1.1](#11-formal-definition-and-criteria-for-systemhood) can be extended where a question demands additional modeling commitments. A useful, deliberately broad template is:

<a id="section-01-formula-04"></a>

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

<a id="section-01-formula-05"></a>

$$
x_{t+1}=F(x_t,u_t,w_t;k_t,h_t,\theta),\qquad
y_t=G(x_t,u_t,v_t;\theta)
$$

Here **w** and **v** represent process and observation disturbances, **θ** denotes model parameters, **k** represents relevant encoded knowledge or decision rules, and **h** represents a relevant history or memory summary. If **x** is defined as a complete state that already contains the necessary memory and rules, the separate **k** and **h** arguments can be omitted. For history-dependent systems, a record may be updated as events occur; for example:

<a id="section-01-formula-06"></a>

$$
h_{t+1}=\mathrm{append}(h_t,\eta_{t+1},x_{t+1})
$$

where **η** denotes an event (distinct from the element symbols **eᵢ** and set **E**). This represents one possible event-history record, not a claim that all systems retain a complete log. Many models instead use aggregated memory, delayed states, or a finite set of sufficient statistics.

For a quantitatively modeled, conserved stock of kind **k** at element **i**, flows can be related to accumulation by a balance equation:

<a id="section-01-formula-07"></a>

$$
z_i^{(k)}(t+1)-z_i^{(k)}(t)
=\sum_j\phi_{ji}^{(k)}(t)-\sum_j\phi_{ij}^{(k)}(t)+s_i^{(k)}(t)
$$

where **φ** denotes quantities transferred per modeled time step and **s** represents locally generated, consumed, or externally supplied quantity under the adopted accounting convention. This is appropriate for selected conserved or accounted-for resources, **not** for every informational, causal, or organizational relationship. A network link may exist without any flow during the interval, and different flow types require different semantics and units.

Recursive decomposition can be expressed schematically as:

<a id="section-01-formula-08"></a>

$$
e_i\in E(\mathcal S^{\mathrm{ext}}_{s,q}),\qquad D(e_i)=\mathcal S^0_{e_i,q^{\prime}}
\quad\text{when }e_i\text{ is analyzed as a subsystem.}
$$

The subsystem view uses its own resolution/context $q^{\prime}$, elements, relations and boundary; interfaces and further decomposition can be added where applicable. This is a change in resolution, not proof that each component is operationally independent or that every nested arrangement qualifies as a *system of systems*. The decomposition stops at the level needed for the inquiry; it need not continue to fundamental physical particles or the smallest organizational roles.

A deterministic, static, social, biological, or conceptual system may require a different or much simpler formalization. **These expressions specify optional modeling commitments, not a universal physical law or metaphysical definition of a system.**

## 1.4 A relational or network representation

Many systems can also be represented as a typed graph:

<a id="section-01-formula-09"></a>

$$
\mathcal{G}=(V,E_g,\tau_V,\tau_E)
$$

where **V** is a set of nodes, **E₍g₎** is a set of relationships, and **τ** assigns node and relationship types. Nodes might represent pumps, people, business units, or species; relationships might be energy flows, information transfers, authority links, or ecological dependencies. In this equation, **E₍g₎** is the graph-edge set, distinct from the element set **E** used above.

Direction, weight, time dependence, and multiple relation types can be added when supported by evidence. **R** in the general system schema is broader than graph edges: a requirement involving three components, a conditional control rule, or an institutional obligation may need a typed, qualified, or n-ary relation rather than a single unqualified link. A graph makes connectivity explicit, but network structure alone does not specify actual flows, dynamics, resource balances, knowledge, or transition history. These must be modeled separately when they matter to the question.

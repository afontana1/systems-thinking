<a id="document-top"></a>

# A Unified Taxonomy of Systems — Comprehensive reference

[Modular landing page](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Formalism inventory](#appendix-formalism-inventory)

This single-file reading reference contains the modular chapters and supplementary analytical material. The detailed definitions and examples are also available in the modular project. The illustrative profiles and mathematical examples are not independently validated field measurements.

## Overview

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

**Important qualification:** These are 13 *umbrella axes*, not 13 perfectly independent mathematical variables. Some subdimensions ask distinct questions that may coexist, such as the time domain of a model and its treatment of uncertainty; this conceptual distinction does not establish statistical independence. Therefore, the classification is best implemented as a **typed, multi-label profile**, not as a forced choice of exactly one leaf from every branch.

### What this framework is for

- **Systems science:** compare general patterns across physical, biological, ecological, social, computational, and organizational systems.
- **Systems engineering:** identify a system of interest; define boundaries, architecture, requirements, interfaces, lifecycle, assurance obligations, and stakeholder value.
- **Systems analysis:** formulate questions; choose suitable models; evaluate alternatives, uncertainty, behavior, sensitivity, resilience, and trade-offs.
- **MBSE and ontology engineering:** provide a controlled vocabulary that can be translated into relationships, properties, constraints, viewpoints, and machine-readable profiles.

### What it is not

It is not a universal claim that all systems have a designer, intention, controller, owner, or measurable objective. These attributes can be **absent**, **unknown**, **contested**, or **not applicable**. Nor does assigning a class establish a quantitative property without evidence. Labeling a system “complex,” “resilient,” or “autonomous” should prompt further definition and testing.

## Contents

- [Part I — Conceptual foundations](#part-1)
  - [1. What counts as a system?](#chapter-01)
  - [2. Rules for constructing the taxonomy](#chapter-02)
  - [3. Formal foundations of the taxonomy and three layers](#chapter-03)
- [Part II — The 13-axis taxonomy, Level 1 → Level 2 → Level 3](#part-2)
  - [Axis 1. Origin and genesis](#axis-01)
  - [Axis 2. Composition, substrate, and constitutive elements](#axis-02)
  - [Axis 3. Function, purpose, and capability](#axis-03)
  - [Axis 4. Engineering context and system-of-interest role](#axis-04)
  - [Axis 5. Scale, aggregation, and level of resolution](#axis-05)
  - [Axis 6. Architecture, topology, and organization](#axis-06)
  - [Axis 7. Boundary, openness, and environmental coupling](#axis-07)
  - [Axis 8. Dynamics and mathematical behavior](#axis-08)
  - [Axis 9. Complexity, emergence, and adaptation](#axis-09)
  - [Axis 10. Control, agency, autonomy, and governance](#axis-10)
  - [Axis 11. Evolution, change, and lifecycle](#axis-11)
  - [Axis 12. Criticality, value, assurance, and consequences](#axis-12)
  - [Axis 13. Observability, modelability, identifiability, and uncertainty](#axis-13)
- [Part III — Applying the taxonomy in systems engineering and analysis](#part-3)
  - [14. An operational classification procedure](#chapter-14)
  - [15. Crosswalk: system questions, characteristics, and methods](#chapter-15)
  - [16. Case studies: applying all 13 axes](#chapter-16)
  - [17. Additional cross-domain examples](#chapter-17)
- [Part IV — Formal ontology and implementation guidance](#part-4)
  - [18. A browsing hierarchy to complement the 13 axes](#chapter-18)
  - [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19)
  - [20. Where the framework may still need more dimensions](#chapter-20)
  - [21. Research, validation and practical integration](#chapter-21)
- [Part V — Foundations and references](#part-5)
  - [22. Intellectual lineage: what is borrowed and what is proposed](#chapter-22)
  - [23. Source bibliography and further reading](#chapter-23)
  - [24. Glossary of potentially ambiguous terms](#chapter-24)
  - [25. Closing synthesis](#chapter-25)
- [Supporting guides and examples](#supporting-guides)
  - [Reading the mathematics without advanced mathematical training](#appendix-mathematics-reading-guide)
  - [Formalism inventory](#appendix-formalism-inventory)
  - [Semantic consistency and cross-axis distinctions](#appendix-semantic-consistency)
  - [Facet contracts — What may be asserted, and under what scope](#appendix-facet-contracts)
  - [Cross-axis review — Distinguishing related questions](#appendix-cross-axis-review)
  - [Compound descriptors and scope](#appendix-compound-descriptors)
  - [Cross-axis consistency tests](#appendix-consistency-tests)
  - [Source-informed case profiles](#appendix-source-informed-cases)
  - [Method-selection exercises](#appendix-method-exercises)
  - [Evaluating classification agreement](#appendix-classification-validation)
  - [Independent review case packets](#appendix-review-packets)

---

<a id="part-1"></a>

## Part I — Conceptual foundations



This part establishes the definition of systemhood, what a scoped system view contains, how classifications are asserted, and the distinction between referent, ontology, taxonomy and model. Start here for the conceptual and formal basis.

<a id="part-1--contents"></a>

### Contents

- [1. What counts as a system?](#chapter-01)
  - [1.1 Formal definition and criteria for systemhood](#chapter-01--11-formal-definition-and-criteria-for-systemhood)
  - [1.2 Complementary views and working vocabulary](#chapter-01--12-complementary-views-and-working-vocabulary)
  - [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation)
  - [1.4 A relational or network representation](#chapter-01--14-a-relational-or-network-representation)
- [2. Rules for constructing the taxonomy](#chapter-02)
  - [2.1 Ontological and semantic principles](#chapter-02--21-ontological-and-semantic-principles)
  - [2.2 Epistemic and representational principles](#chapter-02--22-epistemic-and-representational-principles)
  - [2.3 Methodological principles](#chapter-02--23-methodological-principles)
  - [2.4 Shared assertion contract](#chapter-02--24-shared-assertion-contract)
- [3. Formal foundations of the taxonomy and three layers](#chapter-03)
  - [3.1 From systemhood to classification and analysis](#chapter-03--31-from-systemhood-to-classification-and-analysis)
  - [3.2 Three layers and their proper interpretation](#chapter-03--32-three-layers-and-their-proper-interpretation)

<a id="chapter-01"></a>

### 1. What counts as a system?



**On this page**

- [1.1 Formal definition and criteria for systemhood](#chapter-01--11-formal-definition-and-criteria-for-systemhood)
  - [Minimal formal representation](#chapter-01--minimal-formal-representation)
  - [Boundary cases and counterexamples](#chapter-01--boundary-cases-and-counterexamples)
- [1.2 Complementary views and working vocabulary](#chapter-01--12-complementary-views-and-working-vocabulary)
- [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation)
- [1.4 A relational or network representation](#chapter-01--14-a-relational-or-network-representation)

<a id="chapter-01--11-formal-definition-and-criteria-for-systemhood"></a>

#### 1.1 Formal definition and criteria for systemhood

> **System.** An identifiable whole constituted by one or more elements organized through relationships or constraints, distinguishable from its environment under a specified context and level of resolution.

This is the proposed domain-neutral definition used throughout this framework. It applies to physical, biological, social, computational, institutional, processual, and abstract systems. It does not require a designer, intention, physical enclosure, measurable objective, input/output exchange, temporal dynamics, feedback, centralized control, adaptation, or emergence. These are **classifiable characteristics**, not necessary conditions of systemhood.

**Systemhood and the system of interest are distinct.** A referent can exist independently of an analyst's representation. A *system of interest* (SoI) is a particular referent selected for inquiry; its analyzed elements, boundary, organization, and descriptive resolution are qualified by the inquiry. A system's identity is established by a stated continuity or individuation criterion rather than by equality of its current parts or labels. Multiple descriptions may concern the same referent; multiple incompatible interpretations may also be retained as hypotheses. Neither situation makes the referent identical to a model.

<a id="chapter-01--minimal-formal-representation"></a>

##### Minimal formal representation

Let $s$ denote a candidate referent and $q$ a declared inquiry context (question, viewpoint, level of resolution, and relevant horizon or conditions). Let $U_q$ be a declared universe of eligible elements and $B_{s,q}$ a boundary/membership policy delimiting the candidate whole. The **minimal scoped representation** is

<a id="chapter-01--section-01-formula-01"></a>

$$
\boxed{\mathcal S^0_{s,q}=(E_{s,q},R_{s,q},B_{s,q})}.
$$

For compactness, the variables **E**, **R**, and **B** below suppress the indices:

- **E** — the nonempty collection of constitutive elements at the selected resolution;
- **R** — typed organizing relationships, operations, or constraints on the elements; the representation may also capture boundary-crossing relationships to external entities;
- **B** — the membership policy that distinguishes included elements from the surrounding context.

In the simplest, crisp-boundary case, take $B:U_q\to\{0,1\}$, where 1 denotes inclusion. Then

<a id="chapter-01--section-01-formula-02"></a>

$$
E_B=\{e\in U_q\mid B(e)=1\}.
$$

The proposed admissibility criterion is

<a id="chapter-01--section-01-formula-03"></a>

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

<a id="chapter-01--boundary-cases-and-counterexamples"></a>

##### Boundary cases and counterexamples

| Candidate description | Why it does or does not satisfy the proposed criterion |
|---|---|
| Arbitrary list of unrelated items | Mere inclusion in a list is insufficient; a meaningful organizing relation or constraint has not been established. |
| Ecosystem | Biotic and abiotic elements interact through ecological and physical mechanisms; no designer or central controller is required. |
| Mathematical group | Elements, an operation, and defining axioms specify an abstract organized whole; matter and temporal behavior are not required. |
| Hospital care-delivery process | Constitutive roles, activities, information and handoffs organize a processual and sociotechnical referent; stakeholder purposes may differ. |
| A black-box controller represented as one element | May qualify at the chosen resolution when its internal organization or specified behavior is justified; abstraction does not entail an absence of organization. |
| A simulation of an ecosystem | May be a computational system in its own right, but its ecological referent and its computational realization must not be identified with one another. |

The objective is not to declare whether every imaginable collection is intrinsically a system. It is to require analysts to make the constitution, organization, boundary, and context that justify the system interpretation explicit. See Rule 12 for testing boundary cases and [Section 19](#chapter-19) for operational ontology semantics.

<a id="chapter-01--12-complementary-views-and-working-vocabulary"></a>

#### 1.2 Complementary views and working vocabulary

A system can be described through several complementary views. Its **composition** identifies elements, including components that may themselves be systems when examined at a finer scale. Its **relational or network structure** describes how those elements are linked, organized, or constrained; topology alone does not establish that material, energy, information, or value actually flows along each connection. Its **process and flow structure** identifies exchanges, transformations, accumulation, and feedback across elements and the system boundary. Its **dynamic description** addresses states, events, transitions, operating regimes, and the history that may influence future behavior. Its **informational description** addresses stored records, encoded rules, learned representations, and the knowledge used by participating agents, where such concepts are meaningful. Finally, its **context** identifies environmental conditions, interfaces, stakeholders, constraints, and the inquiry for which the boundary was drawn.

These views are related but not interchangeable. **Structure** specifies possible arrangements and pathways; **flows** describe what passes through them; **state** describes the system at a chosen instant or interval; **history** records earlier events or transitions; and **knowledge** refers to information that can inform interpretation or action, not merely to the observer's description of the system. A causal dependency is not automatically an interface, a network link is not necessarily a flow channel, and an individual component's behavior does not necessarily determine the behavior of the whole without considering interactions. The taxonomy keeps these distinctions explicit so that different scientific and engineering models can describe the same system without being mistaken for identical representations.

The following terms form the working vocabulary of the framework. Their meanings are intentionally broad enough for cross-domain use, while remaining precise enough to support engineering classification and analysis.

| Term | Working definition | Example |
|---|---|---|
| **System** | An identifiable whole constituted by elements organized through relationships or constraints ([Section 1.1](#chapter-01--11-formal-definition-and-criteria-for-systemhood)). | Hospital care-delivery process, ecosystem, or formal logical system. |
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

<a id="chapter-01--13-extended-formal-representation"></a>

#### 1.3 Extended formal representation

The minimal view of [Section 1.1](#chapter-01--11-formal-definition-and-criteria-for-systemhood) can be extended where a question demands additional modeling commitments. A useful, deliberately broad template is:

<a id="chapter-01--section-01-formula-04"></a>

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

<a id="chapter-01--section-01-formula-05"></a>

$$
x_{t+1}=F(x_t,u_t,w_t;k_t,h_t,\theta),\qquad
y_t=G(x_t,u_t,v_t;\theta)
$$

Here **w** and **v** represent process and observation disturbances, **θ** denotes model parameters, **k** represents relevant encoded knowledge or decision rules, and **h** represents a relevant history or memory summary. If **x** is defined as a complete state that already contains the necessary memory and rules, the separate **k** and **h** arguments can be omitted. For history-dependent systems, a record may be updated as events occur; for example:

<a id="chapter-01--section-01-formula-06"></a>

$$
h_{t+1}=\mathrm{append}(h_t,\eta_{t+1},x_{t+1})
$$

where **η** denotes an event (distinct from the element symbols **eᵢ** and set **E**). This represents one possible event-history record, not a claim that all systems retain a complete log. Many models instead use aggregated memory, delayed states, or a finite set of sufficient statistics.

For a quantitatively modeled, conserved stock of kind **k** at element **i**, flows can be related to accumulation by a balance equation:

<a id="chapter-01--section-01-formula-07"></a>

$$
z_i^{(k)}(t+1)-z_i^{(k)}(t)
=\sum_j\phi_{ji}^{(k)}(t)-\sum_j\phi_{ij}^{(k)}(t)+s_i^{(k)}(t)
$$

where **φ** denotes quantities transferred per modeled time step and **s** represents locally generated, consumed, or externally supplied quantity under the adopted accounting convention. This is appropriate for selected conserved or accounted-for resources, **not** for every informational, causal, or organizational relationship. A network link may exist without any flow during the interval, and different flow types require different semantics and units.

Recursive decomposition can be expressed schematically as:

<a id="chapter-01--section-01-formula-08"></a>

$$
e_i\in E(\mathcal S^{\mathrm{ext}}_{s,q}),\qquad D(e_i)=\mathcal S^0_{e_i,q^{\prime}}
\quad\text{when }e_i\text{ is analyzed as a subsystem.}
$$

The subsystem view uses its own resolution/context $q^{\prime}$, elements, relations and boundary; interfaces and further decomposition can be added where applicable. This is a change in resolution, not proof that each component is operationally independent or that every nested arrangement qualifies as a *system of systems*. The decomposition stops at the level needed for the inquiry; it need not continue to fundamental physical particles or the smallest organizational roles.

A deterministic, static, social, biological, or conceptual system may require a different or much simpler formalization. **These expressions specify optional modeling commitments, not a universal physical law or metaphysical definition of a system.**

<a id="chapter-01--14-a-relational-or-network-representation"></a>

#### 1.4 A relational or network representation

Many systems can also be represented as a typed graph:

<a id="chapter-01--section-01-formula-09"></a>

$$
\mathcal{G}=(V,E_g,\tau_V,\tau_E)
$$

where **V** is a set of nodes, **E₍g₎** is a set of relationships, and **τ** assigns node and relationship types. Nodes might represent pumps, people, business units, or species; relationships might be energy flows, information transfers, authority links, or ecological dependencies. In this equation, **E₍g₎** is the graph-edge set, distinct from the element set **E** used above.

Direction, weight, time dependence, and multiple relation types can be added when supported by evidence. **R** in the general system schema is broader than graph edges: a requirement involving three components, a conditional control rule, or an institutional obligation may need a typed, qualified, or n-ary relation rather than a single unqualified link. A graph makes connectivity explicit, but network structure alone does not specify actual flows, dynamics, resource balances, knowledge, or transition history. These must be modeled separately when they matter to the question.

<a id="chapter-02"></a>

### 2. Rules for constructing the taxonomy



**On this page**

- [2.1 Ontological and semantic principles](#chapter-02--21-ontological-and-semantic-principles)
- [2.2 Epistemic and representational principles](#chapter-02--22-epistemic-and-representational-principles)
- [2.3 Methodological principles](#chapter-02--23-methodological-principles)
- [2.4 Shared assertion contract](#chapter-02--24-shared-assertion-contract)

The taxonomy serves three complementary tasks: **recognizing comparable kinds of systems**, **describing particular systems**, and **supporting scientific or engineering judgments**. These tasks are not interchangeable. A classification rule specifies how a claim is formed or interpreted; it does not establish its truth. The twelve foundational principles are organized into three complementary groups: ontological and semantic, epistemic and representational, and methodological. These are proposed design principles informed by systems science, systems engineering, and ontology practice, rather than verbatim normative requirements of any standard \[[R1](#chapter-23--r1)–[R3](#chapter-23--r3), [R17](#chapter-23--r17)–[R20](#chapter-23--r20)\].

![Twelve construction principles arranged into ontological and semantic, epistemic and representational, and methodological groups.](../img/foundations/02-construction-principles.png)

*Figure 2. Construction principles clarify what is meant, how claims are supported, and how the vocabulary is tested and maintained.*

<a id="chapter-02--21-ontological-and-semantic-principles"></a>

#### 2.1 Ontological and semantic principles

**Rule 1 — Ontological distinction.** Distinguish an entity, its kind, role, attributes, relationships, and judgments about it.

- A **class** has defining membership conditions; an **individual** has an identity criterion; a **role** expresses contextual participation; an **attribute** characterizes an entity or relationship. “Aircraft” is a class, an identified airframe is an individual, “lead aircraft” is a mission role, and engine count is a configuration-dependent property. Roles may change or coexist without a change of individual identity. Use distinct type, role, and property assertions ([Section 19](#chapter-19)).
- Separate descriptive and evaluative statements. “Distributed,” “nonlinear,” and “stochastic” characterize a structure or behavior under stated assumptions; “safe enough,” “acceptable,” and “efficient enough” require criteria, context, and often stakeholder values. A measured failure rate is not a demonstration of compliance with a safety requirement.
- Separately represent observations, model-based inferences, stakeholder interpretations, hypotheses, requirements, prescriptions, preferences, and decisions. A routing policy currently in use differs from a claim that the authority is legitimate, a requirement for continuity of service, and a judgment that the architecture is preferable. For an evaluation, record its criterion, threshold, scenario, pertinent stakeholders, and decision authority. Contested norms need not be encoded as natural facts \[[R11](#chapter-23--r11), [R14](#chapter-23--r14)–[R17](#chapter-23--r17), [R24](#chapter-23--r24)\].

**Rule 2 — Context and scale.** Declare the inquiry, referent, boundary, viewpoint, level of resolution, and basis for aggregation before assigning labels.

- Specify the scientific explanation or decision sought, SoI identity, included and excluded entities, stakeholders, horizon, and environmental context. A city can be analyzed as a habitat, transportation network, jurisdiction, or energy system; alternative boundary interpretations should be retained until their consequences are understood. Perspective does not make all claims equally valid \[[R3](#chapter-23--r3), [R6](#chapter-23--r6), [R14](#chapter-23--r14)\].
- Distinguish kind from level of organization. A flight controller is a system in its own right and a subsystem in an aircraft study. Size, number of constituents, budget, and geographical reach are not sufficient for system-of-systems status; assess meaningful operational and managerial independence where the SoS classification is proposed \[[R4](#chapter-23--r4)\].
- State the aggregation operation, dimensional scale, and unresolved mechanisms whenever drawing conclusions across levels. A redundant assembly may be more available than its components, and averages may conceal local vulnerability. Neither upward inference from parts to a whole nor downward inference from a whole to its parts is automatically justified. Document coarse-graining assumptions and losses of resolution.

**Rule 3 — Faceted classification.** Permit multiple labels and declare each subfacet's exclusivity, exhaustiveness, and cardinality.

- A hospital may be a service, enterprise, sociotechnical system, and constituent of a larger arrangement; a cyber-physical model may have continuous dynamics and discrete events. Preserve compatible secondary labels. Distinguish intended overlap, permissible overlap, and overlap arising from unclear definitions.
- For a declared classification universe $U$, disjointness and exhaustiveness are different conditions:

<a id="chapter-02--section-02-formula-01"></a>

$$
A_i\cap A_j=\varnothing\quad(i\ne j),
\qquad
\bigcup_i A_i=U.
$$

Neither condition follows from sibling indentation or applies universally to the thirteen umbrellas. Declare whether the value set is exhaustive, disjoint, overlapping, or conditional in the relevant scope; specify zero-or-one, exactly one, many, or other cardinality constraints. If a particular application needs a primary label, state the selection rule and retain additional labels. Use separate subdimensions when a compound label would obscure independent properties.

**Operational interpretation.** Every existing Level 2 family now has a [facet contract](#appendix-facet-contracts): assertion target, local selection logic, conditions of comparison and discriminator/evidence requirements. None is assumed globally exhaustive or forced exactly-one. Local partitions need an explicit domain, matching scope and nonoverlapping criterion; a compound label can encode different dimensions. Use the [pairwise review](#appendix-cross-axis-review) to separate shared evidence from true semantic equivalence and the [compound-descriptor guide](#appendix-compound-descriptors) to version any future changes.

**Rule 4 — Hierarchy and inheritance.** Use genuine type hierarchies locally and grant inference only to explicitly defined semantic relations.

- Level 1 is an umbrella axis, Level 2 a family of distinctions, and Level 3 a taxon, value, or more specific descriptor. A browsing hierarchy is not automatically a logical class hierarchy; its broader concepts, functions, parts, and operating regimes must not all be treated as subclass edges.
- Distinguish `specializes` / `subclass_of`, `instance_of`, `structural_part_of`, `member_of`, `participates_in`, and other qualified relations. A turbine specializes a rotating-machine class; turbine T17 instantiates the turbine class; its rotor is a structural part; a technician belongs to a team and participates in a repair. Only the first is subclasshood. SoS constituents are not automatically tightly integrated subsystems.
- For genuine extensional class inclusion, the justified inference is

<a id="chapter-02--section-02-formula-02"></a>

$$
A\subseteq B\quad\Longrightarrow\quad
\forall x\,(A(x)\Rightarrow B(x)).
$$

The converse does not follow. A typical property of a parent class does not become a universal restriction of every child unless justified. An unverified design assumption or prototype performance expectation is not a hard inherited fact. Scope and time qualifications must be compatible before inferring compositional relations across levels \[[R17](#chapter-23--r17), [R18](#chapter-23--r18)\].

**Rule 5 — Relational semantics.** Give each relation a semantic contract and require evidence appropriate to the inference.

- Specify definition, subject domain, object range, direction, inverse if any, required context and valid time, evidence, cardinality and permitted logical consequences. When relevant, declare symmetry, asymmetry, transitivity, reflexivity, or functionality. A connection is not necessarily an exchange; ownership does not entail governance; operational dependency does not automatically establish causality. A n-ary relation must retain all participants and qualifiers needed for interpretation (Section 19.3–19.5).
- Distinguish association, connectivity, influence, dependence, and causation. A directed graph edge or correlation does not demonstrate a causal effect. Support a stronger causal assertion with a plausible mechanism, appropriate temporal ordering, and where feasible intervention, counterfactual analysis, or other defensible identification strategy. Consider confounding, selection effects, alternative paths, and the operating conditions in which the dependency applies. A hospital may depend on grid power in nominal operation but retain service for a bounded interval on backup generation.
- Use the weaker relation when evidence does not support the stronger one. A semantic contract defines allowable inferences; it does not supply empirical evidence that the relation holds.

**Rule 6 — Domain neutrality.** Do not impose human intention, a designer, centralized control, ownership, or a universal objective on every system.

- Distinguish intended purpose, attributed function, observed effect, capability, and measured performance. A river transports sediment without having been designed as a transportation service; biological function may be interpreted as causal role or evolutionary contribution; a social institution may embody conflicting purposes.
- Allow plural, absent, contested, unknown, and inapplicable purposes, governance and agency in the appropriate context. For engineered systems, distinguish the design intention, actual operation, and emergent use. Treat natural regulation and technical feedback separately from social agency and institutional authority.

<a id="chapter-02--22-epistemic-and-representational-principles"></a>

#### 2.2 Epistemic and representational principles

**Rule 7 — Model–referent separation.** Distinguish a real, conceptual, or specified referent from the artifact or abstraction used to represent it.

- Record the referent and model identifiers, intended use, model family, resolution, assumptions, selected and omitted mechanisms, calibration and validity domain. A deterministic simulation can describe a stochastic process under assumptions; a graph omits some dynamics; a linearization can approximate a nonlinear process locally. These are representation choices, not proofs about the referent.
- A simulation of an ecosystem can itself be a computational system, but its substrate, state and validity properties do not thereby transfer to the ecosystem. Design specifications also differ from their implemented configurations. Justify any inference from model results to the referent with evidence and stated applicability \[[R12](#chapter-23--r12)\].

**Rule 8 — Epistemic integrity.** Preserve unknowns, explicit negation, applicability, knowledge-world assumptions, and uncertainty as different aspects of an assertion.

- Distinguish established, provisional, unknown (insufficient information), undetermined (not yet resolved), not applicable (meaningless for the scope), contested, and rejected or superseded claims. These are convenient human-facing outcomes, not necessarily one mutually exclusive enumeration: store **polarity**, **modality**, **applicability**, **evidence**, **review status**, and **limitations** as distinct fields. A missing label does not mean false. Do not manufacture a value to complete a profile. Where possible, document why a claim is unresolved and what would resolve it.
- State the knowledge-world policy for each relevant predicate and context. Under open-world reasoning, an absent ownership assertion is not proof of nonownership. A deliberately complete asset register can enforce a mandatory owner field without thereby establishing ownership of every worldly asset. Distinguish semantic consistency, closed-dataset completeness or shape validation, and empirical verification \[[R17](#chapter-23--r17), [R20](#chapter-23--r20)\].
- Distinguish aleatory variability, epistemic uncertainty, and uncertainty in model structure or approximation. Use probability distributions, intervals, scenarios, bounded estimates, qualitative evidence, or other suitable representations only where justified. If a probability of a classification claim is meaningful, it may be modeled as $P(K\mid E,\mathcal I)$, where $K$ is the claim, $E$ is its evidence, and $\mathcal I$ are the assumptions; no numerical confidence is mandatory. Expert confidence, empirical frequency, and model-based posterior probability are not interchangeable. Truth status, evidence strength, uncertainty, and decision consequence remain separate \[[R27](#chapter-23--r27)\].

**Rule 9 — Evidential rigor.** Operationalize important terms, preserve measurements and units, and attach provenance to individual assertions.

- Define labels so competent analysts can usually apply them consistently under the same viewpoint and evidence. “Distributed” must identify what is distributed; “autonomous” the task, operating domain, delegation and fallback; “open” the exchanged operand and horizon; “complex” the relevant mechanism or observation. Use examples, counterexamples, measurement conventions, or a documented expert interpretation protocol. Do not invent universal thresholds for inherently contextual properties.
- Record the quantity, units, sampling interval, spatial resolution, measurement/calibration or estimation model, aggregation, uncertainty, and any classification threshold. “High reliability” without mission duration, a failure definition, duty cycle, and evidence has limited meaning. Bounded estimates, elicitation, and qualitative observations are acceptable when honestly distinguished from direct measurements.
- Attach the responsible analyst or agent, source/evidence identifiers, originating activity or method, rationale, record date, applicability, and review status to each consequential claim. Separate observed data, stakeholder statements, model-derived results, and design assumptions. Trace later changes in evidence to dependent claims, conclusions, requirements, and decisions \[[R19](#chapter-23--r19), [R27](#chapter-23--r27)\].

**Rule 10 — Temporal and configurational validity.** Qualify claims by valid-time interval, operating conditions, system identity, and configuration.

- Maintain stable identifiers for systems, configurations, models, interfaces, assertions, and vocabulary terms. State the identity continuity criterion (e.g., serial asset identity, legal continuity, or continuity of a service). Preserve successive configurations and classification histories rather than overwriting past claims; version ontology semantics separately from referent configurations. Document migrations for split, merged, deprecated, or redefined terms.
- Differentiate **valid time**, **record/transaction time**, and **model or scenario time**. Distinguish an observed historical baseline from a planned change or simulated future. Review affected classifications after configuration changes, lifecycle transitions, and material environmental changes.
- Qualify stability, controllability, robustness, adaptation, capacity, autonomy and related behavioral claims by the input range, disturbances, initial conditions, operating mode, environmental regime, and performance criterion as applicable. Separate observed, predicted, specified, and desired behavior. Stability near one equilibrium, for example, does not warrant global stability; supervision needs can differ between nominal and degraded operation.

<a id="chapter-02--23-methodological-principles"></a>

#### 2.3 Methodological principles

**Rule 11 — Parsimony and utility.** Balance coverage, meaningful discrimination, and the practical consequences of classification.

- Introduce a global axis or subtype when it asks a recurring and distinct question, is definable and assessable, and improves comparison, explanation, communication, engineering decisions, or method selection. Avoid synonyms, redundant axes, arbitrary thresholds, and detail irrelevant to the inquiry. Prefer controlled domain extensions when a distinction applies chiefly to one specialty.
- Connect classifications to explicit scientific and engineering uses: boundaries, model choice, missing evidence, interfaces, requirements, alternative evaluation, assurance, and consequences. Do not mechanically associate one label with one analytical technique. Ask what the label licenses, what it does not establish, and what analysis or action changes because it is known. The thirteen umbrellas are a navigation decision, not a canonical count or proof of coverage.

**Rule 12 — Validation and refinement.** Test the vocabulary, inferential rules, and classification practice against diverse examples and review the results.

- Include ordinary, difficult, borderline and negative examples, spanning natural, technical, social, formal, and mixed systems: managed forest, digital twin, autonomous vehicle in fallback, informal economy, federated hospital service, formal mathematical structure, and evolving SoS. Use examples that should not satisfy a proposed label despite superficial similarities.
- Ask independent reviewers to classify the same well-described referents under the same evidence and scope. Investigate disagreement, ambiguity, semantic contradictions, classification burden, and inadequate discrimination; recognize genuine competing viewpoints. Agreement is evidence of usability, not truth.
- Evaluate coverage, reproducibility, interpretability, traceability, logical consistency, utility, and maintenance cost. Use competency questions and the layered validation strategy of Section 19.10–19.11 and maintain a versioned vocabulary and review process (Sections 20–21).

<a id="chapter-02--24-shared-assertion-contract"></a>

#### 2.4 Shared assertion contract

The principles are implemented most coherently as qualified assertions, not bare labels. For example, a classification record may take the conceptual form

<a id="chapter-02--section-02-formula-03"></a>

$$
a=\bigl(s,\alpha,k,q,b,\omega,\tau,E,\sigma,p\bigr),
$$

identifying the system, axis/subdimension, assigned class or value, inquiry, boundary/viewpoint, regime, validity interval, evidence, structured epistemic qualifiers, and provenance. A practical implementation can store related fields as separate linked objects; `σ` should distinguish polarity, modality, applicability and review status (Rule 8), and provenance can include record time (Rule 10). The tuple does not require every attribute to be applicable.

For example, “the regional emergency coordination network is collaborative” needs the identified network, constituent organizations, period, scenario, governance criterion, and basis of evidence. It can change to directed coordination under formally invoked emergency authority without losing constituent independence. Similarly, “the treatment process is closed” needs a named boundary, exchange operand, and time window; approximate closure to matter is compatible with energy exchange.

<a id="chapter-03"></a>

### 3. Formal foundations of the taxonomy and three layers



**On this page**

- [3.1 From systemhood to classification and analysis](#chapter-03--31-from-systemhood-to-classification-and-analysis)
- [3.2 Three layers and their proper interpretation](#chapter-03--32-three-layers-and-their-proper-interpretation)

<a id="chapter-03--31-from-systemhood-to-classification-and-analysis"></a>

#### 3.1 From systemhood to classification and analysis

The minimal system definition provides a common starting point; the ontology supplies typed entities, properties, predicates, axioms, and constraints; the taxonomy supplies a controlled, multi-label vocabulary of distinctions; and analytical models represent selected system phenomena for specific uses. These are complementary levels of specification, not a claim that all facets or empirical truths follow logically from the minimal core.

| Component | Formal role | Question answered |
|---|---|---|
| Definition | System kind and admissible scoped view $\mathcal S^0_{s,q}$ | What qualifies as a system or as a meaningful system description? |
| Ontology | Typed vocabulary, relations, contextual assertions and constraints $\mathcal K$ ([Section 19.1](#chapter-19--191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions)) | What can be asserted, and what follows from explicitly defined semantics? |
| Taxonomy | Thirteen typed umbrella axes with subfacets and taxon values | In what respects does this system resemble or differ from others? |
| Modeling and analysis | Purpose-specific representational commitments and methods | How can behavior, structure, consequences, and alternative designs be explained or assessed? |

![Relationship among the system referent, formal definition, ontology, taxonomy, qualified profile, and analytical models.](../img/foundations/03-formal-framework.png)

*Figure 3. The referent remains distinct from its scoped representations, claims, and models. Evidence and analysis may revise the profile; an ontology or a model does not manufacture empirical facts.*

For an identified referent $s$ and inquiry context $q$, define the profile

<a id="chapter-03--section-03-formula-01"></a>

$$
\mathcal P(s,q)=\langle A_1(s,q),\ldots,A_{13}(s,q)\rangle,
\qquad
A_i(s,q)\subseteq\mathcal A_i,
$$

where $\mathcal A_i$ is the collection of admissible qualified assertion records belonging to axis $i$ and $A_i(s,q)$ is the set recorded for that system and context. Each assertion identifies its subdimension, controlled value (or absence of an assigned value if unresolved or inapplicable), context, applicability, time, evidence, provenance and status. The field-level cardinality constraints of Rule 3 apply to subfacets, not indiscriminately to the whole axis. An empty set of recorded assertions says nothing by itself about truth or applicability.

The profile is not the referent's state and is not the system definition. Its values can be revised with new evidence even when the referent does not change. Many classifications cannot be inferred from $E,R,B$ alone: genesis ([Axis 1](#axis-01)) can depend on historical evidence, consequence and criticality ([Axis 12](#axis-12)) on stakeholder expectations and scenarios, and observability ([Axis 13](#axis-13)) on a specific measurement model. Classification therefore combines the core description with appropriate supplemental ontology commitments, evidence, and analysis ([Section 14](#chapter-14)).

A profile assertion is anchored to the system but may be about its scoped view, relationship, function, model, scenario or an assessment target. Identify that subject within the context and qualifiers; the profile expression represents these qualified claims. Conceptual distinction between questions is not mathematical/statistical independence; [pairwise comparison](#appendix-cross-axis-review) documents where shared records, separate qualifiers and explicit inference conditions are needed.

<a id="chapter-03--32-three-layers-and-their-proper-interpretation"></a>

#### 3.2 Three layers and their proper interpretation

![All thirteen axes grouped into the three layers.](../img/foundations/04-axis-map.png)

*Figure 4. Thirteen umbrella axes, grouped by the questions they answer. The groupings support navigation, not mutual exclusivity or mathematical independence.*

**Layer A: Identity** tends to be relatively stable within the chosen system boundary, although functions and composition can evolve. **Layer B: Characteristics** captures organization and behavior, often dependent on operating conditions. **Layer C: Assessment** is explicitly dependent on analytical objective, environment, regulatory obligations, stakeholder values, and available knowledge.

The structure follows the systems-science/engineering distinction in the SEBoK: systems science provides cross-domain principles; systems engineering applies systems approaches to engineered systems and their wider context \[[R1](#chapter-23--r1), [R2](#chapter-23--r2), [R3](#chapter-23--r3)\].

---

<a id="part-2"></a>

## Part II — The 13-axis taxonomy, Level 1 → Level 2 → Level 3



Equations throughout the axes describe suitable analytical models, not universal ontological laws. Some classifications are multi-label, viewpoint-dependent, or nonnumeric. Variables and applicability are specified locally; symbolic similarity across axes does not imply identical semantics.

For the concise canonical definitions use the [condensed reference](../condensed.md). For selection logic and scope use the [facet contracts](#appendix-facet-contracts); to distinguish overlapping questions use the [cross-axis review](#appendix-cross-axis-review). The [mathematics reading guide](#appendix-mathematics-reading-guide) is optional preparation for the formulas.

<a id="part-2--contents"></a>

### Contents

The questions below link to the corresponding detailed chapters.

<a id="part-2--layer-a--system-identity"></a>

### Layer A — System identity

- [Axis 1. Origin and genesis](#axis-01) — *How did the system arise, and through what processes was its form established?*
- [Axis 2. Composition, substrate, and constitutive elements](#axis-02) — *What types of entities and mechanisms constitute the system?*
- [Axis 3. Function, purpose, and capability](#axis-03) — *What transformation or contribution does the system make, and for whom or what?*
- [Axis 4. Engineering context and system-of-interest role](#axis-04) — *In what engineered-system context is the system being treated, and what role does it play in delivering an outcome?*

<a id="part-2--layer-b--structure-behavior-and-organization"></a>

### Layer B — Structure, behavior, and organization

- [Axis 5. Scale, aggregation, and level of resolution](#axis-05) — *At what level of organization, extent, and timescale is the system being considered?*
- [Axis 6. Architecture, topology, and organization](#axis-06) — *How are constituent elements arranged, connected, and allocated functions or responsibilities?*
- [Axis 7. Boundary, openness, and environmental coupling](#axis-07) — *What lies inside the system, what lies outside, and how strongly do they interact?*
- [Axis 8. Dynamics and mathematical behavior](#axis-08) — *How does the system's state evolve and how should that evolution be represented?*
- [Axis 9. Complexity, emergence, and adaptation](#axis-09) — *What makes whole-system behavior difficult to infer from parts, and how do new collective behaviors arise?*
- [Axis 10. Control, agency, autonomy, and governance](#axis-10) — *Who or what regulates the system, makes decisions, sets objectives, and holds authority?*
- [Axis 11. Evolution, change, and lifecycle](#axis-11) — *How does the system develop, adapt, age, transform, or end?*

<a id="part-2--layer-c--engineering-and-analytical-assessment"></a>

### Layer C — Engineering and analytical assessment

- [Axis 12. Criticality, value, assurance, and consequences](#axis-12) — *What matters about performance or failure, who is affected, and what evidence is necessary?*
- [Axis 13. Observability, modelability, identifiability, and uncertainty](#axis-13) — *What can we know about the system, how reliably, and with which analytical tools?*

[Compact Level 2–3 inventory](../condensed.md) · [Formalism inventory](#appendix-formalism-inventory)

<a id="axis-01"></a>

### Axis 1. Origin and genesis


[Facet contracts](#appendix-facet-contracts--axis-1) · [Cross-axis review](#appendix-cross-axis-review--axis-1) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *How did the system arise, and through what processes was its form established?*

**On this page**

- [Conceptual introduction](#axis-01--conceptual-introduction)
- [Scope and distinctions](#axis-01--scope-and-distinctions)
- [Classification hierarchy](#axis-01--classification-hierarchy)
- [Mathematical foundations](#axis-01--mathematical-foundations)
- [Analytical implications and related axes](#axis-01--analytical-implications-and-related-axes)
- [Worked classifications](#axis-01--worked-classifications)
- [Common misconceptions](#axis-01--common-misconceptions)
- [Minimum classification record](#axis-01--minimum-classification-record)
- [References](#axis-01--references)

**Classification facets:** [1.1 Naturally generated](#axis-01--11-naturally-generated) · [1.2 Intentionally designed](#axis-01--12-intentionally-designed) · [1.3 Co-evolved or hybrid](#axis-01--13-co-evolved-or-hybrid)

<a id="axis-01--conceptual-introduction"></a>

#### Conceptual introduction

This axis describes origins rather than material substrate or current purpose. It matters because evolutionary, intentionally engineered, and socially negotiated systems have different mechanisms of change and different degrees of available design authority.

The origin of a system is an account of how its organizing relationships came into existence, not merely a description of what the system is made from today. Consider a river valley that now contains an engineered dam, a deliberately maintained agricultural landscape, and spontaneously developed settlements. Geological processes established much of its physical setting, people modified flows and land use, and many individual choices created patterns that no single person designed. These are different formation mechanisms within the same present-day whole.

The relevant history may involve several transitions rather than one founding event. Identify the population, entity or configuration whose genesis is being described; a designed artifact can become a constituent of an evolving network, and that network can acquire emergent properties. Origin matters for interpreting available design authority, why particular arrangements persist, and whether a historical explanation emphasizes physical processes, selection, intentional specification, or collective interaction.

<a id="axis-01--scope-and-distinctions"></a>

#### Scope and distinctions

Origin differs from present-day constitution [Axis 2](#axis-02), intended or attributed purpose [Axis 3](#axis-03), and subsequent change [Axis 11](#axis-11). A naturally formed system may be deliberately managed; a designed system may later evolve without its original designers. Assign labels to the relevant formation episode, constituent and time interval. Attribution of intent requires evidence of intentional specification, while a plausible evolutionary or collective explanation remains a hypothesis when history is uncertain.

**Cross-axis consistency.** Scope origin claims to the formation episode. A designed transit network may develop unplanned crowd patterns later (9.4), then change schedules or structure (11.2–11.3); neither fact changes its original genesis. If a successor is formed, establish when it is a new referent instead of merely a new configuration. Separate the actual history, causal hypothesis and uncertainty about it. See the [facet contracts for Axis 1](#appendix-facet-contracts--axis-1) and [cross-axis comparisons](#appendix-cross-axis-review--axis-1).

<a id="axis-01--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Origin and genesis**

<a id="axis-01--11-naturally-generated"></a>

##### 1.1 Naturally generated

This facet concerns formation through processes not dependent on deliberate design of the whole under the chosen scope. Ordered structures can arise through local physical interactions, reproduction and development, or repeated interactions among independently acting participants. The absence of a designer of the whole does not imply the absence of purposeful individual action, constraints, or prior designed constituents. Classify the observed or inferred formation mechanism, rather than treating the three descriptors as exclusive causal histories.

<a id="axis-01--111-physical-self-organization"></a>

###### 1.1.1 Physical self-organization

**Definition.** Organization arises through physical processes without intentional design of the resulting pattern.

Water movement and erosion can create a branching river drainage pattern; temperature and pressure differences can organize atmospheric circulation. Each local interaction follows physical constraints, while the large-scale pattern develops from those interactions. A container used in an experiment may be intentionally designed even when the circulation pattern within it self-organizes. Record the relevant physical mechanisms and scale, distinguish imposed geometry from emergent structure, and support the claim by observation, causal explanation, or an appropriate model.

<a id="axis-01--112-biological-evolution-and-development"></a>

###### 1.1.2 Biological evolution and development

**Definition.** Organization arises through biological reproduction, development, evolutionary selection, or ecological interaction.

An organism's nervous system takes form partly through developmental processes within an individual, whereas evolutionary changes occur across populations and generations. A coral reef develops through organisms, their interactions and environmental conditions. Development, natural selection, and ecological assembly are not identical mechanisms; specify which explains the feature and what time horizon is relevant. A deliberately bred population or engineered tissue can also have biological formation processes; the intentional intervention must be represented separately.

<a id="axis-01--113-spontaneous-collective-formation"></a>

###### 1.1.3 Spontaneous collective formation

**Definition.** A collective arrangement forms through many participants' local actions without a central design of the whole.

Pedestrians may establish informal lanes through mutual adjustment; local exchanges may generate an emergent trade network even though each trader pursues an individual goal. The pattern is neither a single participant's plan nor necessarily random. Identify the participants, interaction rules or incentives, and how the collective arrangement becomes established. Evidence of purposeful individual decisions does not establish that the resulting whole was intentionally designed. If coordinated planning established the arrangement, record that contribution as well.

<a id="axis-01--12-intentionally-designed"></a>

##### 1.2 Intentionally designed

Intentional design refers to deliberate specification of important features before or during realization. The object may be material, institutional or formal; designers can intentionally create rules or roles rather than build a machine. The classification is about origin and documented design acts, not proof of intended function, complete control, or design quality. Name the designing actor or authority, the artifact or arrangement specified, and evidence connecting the intention with realization.

<a id="axis-01--121-engineered-artifact"></a>

###### 1.2.1 Engineered artifact

**Definition.** A technical arrangement is deliberately specified and realized to perform an intended role.

A pump, satellite, or database service has a designed configuration, interfaces and expected capabilities. Its realized behavior may differ from its design requirements, and unplanned interactions can develop after deployment. Classify the identified artifact or configuration by evidence such as design specifications, decisions, and implementation history. A naturally shaped river is not an engineered artifact merely because people later use it for transportation; a deliberately constructed lock is.

<a id="axis-01--122-designed-institutional-arrangement"></a>

###### 1.2.2 Designed institutional arrangement

**Definition.** An institutional arrangement is deliberately established through roles, policies, authority or processes.

A regulatory agency created by a mandate or a planned hospital triage workflow exemplifies designed institutional organization. Its constituent relationships may depend on recognized responsibilities, rules and decisions rather than material fastening. Record the creating authority, enacted rules, intended arrangements and actual adoption. A policy document specifies an arrangement but does not itself establish observed compliance; informal norms and unwritten practices may grow alongside the designed structure.

<a id="axis-01--123-designed-abstractformal-system"></a>

###### 1.2.3 Designed abstract/formal system

**Definition.** A symbolic or formal system is deliberately specified through rules, relations, definitions or axioms.

A logic calculus, protocol specification, or accounting schema is organized by stipulated elements and rules of inference, communication, or representation. The formal object can be considered apart from the machines or records that instantiate it. Distinguish specification of the abstract system from implementation of a particular program. Classify the origin of the formal specification using version history and authorship or derivation, not merely the presence of notation in a description of a naturally occurring system.

<a id="axis-01--13-co-evolved-or-hybrid"></a>

##### 1.3 Co-evolved or hybrid

A hybrid genesis involves interacting formation mechanisms or successive episodes that change the character of an arrangement. Human intervention may alter natural processes; designed artifacts may develop within decentralized selection environments; and social order may be both negotiated and deliberately codified. Record the respective contributions and chronology instead of forcing a single origin label. Co-evolution specifically requires reciprocal influence over time; simple coexistence of origins is not itself evidence of that relationship.

<a id="axis-01--131-human-modified-natural-system"></a>

###### 1.3.1 Human-modified natural system

**Definition.** A naturally formed system has been deliberately modified or maintained through human intervention.

A managed forest retains biological growth and ecological interactions while planting, harvesting and fire management alter its composition. An agricultural watershed similarly combines naturally formed drainage with channels, crop choices and soil management. Identify the original processes, interventions, affected configuration and natural mechanisms that remain. A human-modified system is not necessarily entirely designed, fully controlled, or improved; the consequences of intervention require separate evidence.

<a id="axis-01--132-evolutionary-engineered-system"></a>

###### 1.3.2 Evolutionary engineered system

**Definition.** A deliberately engineered arrangement develops through decentralized adoption, competition, modification or adaptation.

The Internet ecosystem includes intentionally designed protocols and infrastructure, but changing standards, deployment decisions, users and organizations contribute to its evolving configuration. A technical platform may acquire extensions that were not specified at inception. Distinguish the individual designed artifact from the evolving population or network, and document variation, adoption, retention and design authority. This differs from a centrally approved single redesign, though both mechanisms can occur in the same history.

<a id="axis-01--133-socially-constructed-and-emergent-system"></a>

###### 1.3.3 Socially constructed and emergent system

**Definition.** Social rules and relationships take shape through collective interaction and may also be deliberately negotiated or codified.

Markets, professional communities and informal practices may depend on shared expectations acquired through repeated interactions, later reinforced or revised by formal rules. Neither a legal charter nor spontaneous behavior alone captures the whole genesis. Identify the participants, recognition mechanisms, negotiations, and deliberate institutions involved; retain contested accounts when participants disagree about what formed the system. Do not confuse social construction with an absence of material conditions or with arbitrary invention.

<a id="axis-01--classification-guidance"></a>

##### Classification guidance

A managed watershed might be simultaneously classified as physically self-organized in drainage (1.1.1), intentionally engineered in dam infrastructure (1.2.1), and human-modified at the catchment scale (1.3.1). These are qualified claims about distinct system constituents or historical mechanisms, not contradictory global origin types. A design specification does not establish that the whole implemented system developed as specified; distinguish documented intentions from observed formation and later change.

<a id="axis-01--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [History-indexed configuration](#axis-01--history-indexed-configuration) · [Event-by-event transition](#axis-01--event-by-event-transition) · [Causal contribution of an intervention](#axis-01--causal-contribution-of-an-intervention)

<a id="axis-01--history-indexed-configuration"></a>

##### History-indexed configuration

**Intuition.** Knowing what a system looks like today does not tell us how it came to exist. A history description starts with an earlier configuration and follows the changes that produced the current one; deliberate interventions and external developments can both matter.

A useful *history-indexed* description separates the current configuration from the process that produced it:

<a id="axis-01--axis-01-formula-01"></a>

$$
S(t)=\Phi\!\left(S(t_0),\,\{e_k\}_{t_0<t_k\le t},\,U_{[t_0,t]},\,E_{[t_0,t]}\right),
$$

where $S(t)$ is the configuration at time $t$, $e_k$ are discrete change events (design releases, migrations, regulatory decisions, disturbances), $U$ represents purposeful interventions, and $E$ denotes environmental influences. This is a *bookkeeping model*, not a universal physical law: the transition operator $\Phi$ must be specified or inferred for the system under study.

**How to read it.** $S(t_0)$ is the starting arrangement at time $t_0$; $S(t)$ is the arrangement now. The indexed collection contains change events $e_k$ at times $t_k$ between those dates; the subscript interval on $U$ and $E$ means their histories over that same interval, not just their final values. $\Phi$ (phi) is the rule that maps this entire history to a resulting configuration. If event order influences the result, retain event times and ordering in that representation. The equation says “today's configuration results from a prior configuration and what happened in between.”

**Illustration.** A hypothetical irrigation network begins with two canals, then adds a third by construction, loses one to sediment blockage, and introduces dispatch rules. Counting canals gives $2+1-1=2$ usable canals, just as at the start, but their identity, routing and rules may differ. A configuration model retains that distinction.

**Use and limits.** A history-indexed bookkeeping model helps substantiate origin labels and distinguish deliberate from unintended change. It is not a specified causal law until the transformation and evidence establish the mechanisms; histories may be incomplete or several explanations may fit them.

<a id="axis-01--event-by-event-transition"></a>

##### Event-by-event transition

**Intuition.** When change happens in recognizable steps, such as successive software releases or organizational reorganizations, ask what an event does to the arrangement that already exists.

For event-oriented systems, the corresponding configuration-transition form is:

<a id="axis-01--axis-01-formula-02"></a>

$$
C_{k+1}=T(C_k,e_k;\theta_k),
$$

where $C_k$ captures entities, relationships, rules, and boundary at configuration $k$. The parameter $\theta_k$ can encode design policy or selection environment. An engineer may know releases and approvals but not the unrecorded social events that shaped actual work practices.

**How to read it.** $k$ is an event index, not necessarily evenly spaced clock time; $C_k$ and $C_{k+1}$ describe configurations before and after it. $T$ is a transition rule; $e_k$ describes the event, and $\theta_k$ supplies conditions or policies affecting its effect. The semicolon distinguishes model parameters from the main arguments. This says “apply an event to the current configuration using the relevant transition conditions.”

**Illustration.** Suppose a three-module service replaces one module (event $e_1$), then enables an optional interface (event $e_2$). A replacement policy may require compatibility checks; under a different policy the same event could change the interface contract. Retaining actual versions and interfaces is more informative than keeping two generic change counts.

**Use and limits.** Use for versioned or event-oriented representations. If the effect depends on earlier history not contained in $C_k$ or the supplied event and conditions, augment the configuration with the missing history. Do not infer design intent from a transition log alone.

<a id="axis-01--causal-contribution-of-an-intervention"></a>

##### Causal contribution of an intervention

**Intuition.** Seeing a change after an intervention is different from knowing how much of the change the intervention caused. The comparison asks what would happen under two alternative interventions while using a defensibly comparable causal setting.

If the research question concerns *the causal contribution* of an intervention, define a counterfactual outcome rather than assuming it from chronology:

<a id="axis-01--axis-01-formula-03"></a>

$$
\Delta Y=Y\bigl(\mathrm{do}(U=u_1)\bigr)-Y\bigl(\mathrm{do}(U=u_0)\bigr).
$$

This is a causal estimand in an appropriate structural causal model, **not** an experimentally known quantity. Its identification requires defensible assumptions about confounding, interference, time, and comparability. A before–after difference does not by itself establish that engineering intervention caused the change.

**How to read it.** $Y$ is the defined outcome; $U$ is the intervention variable; $u_1$ and $u_0$ denote two intervention choices. The notation $\mathrm{do}(U=u)$ means setting that choice in a causal model rather than merely observing systems where it happened. $\Delta Y$ subtracts the outcome under the comparison intervention from the outcome under the focal intervention. For stochastic outcomes an analyst may separately define a comparison of expected outcomes or distributions.

**Illustration.** A stipulated causal model predicts harvest of 120 units if a new canal is installed and 100 under otherwise comparable conditions without it. Its estimated contrast is $120-100=20$ units. Observing 120 this year and 100 last year is not enough: rainfall and planting may have changed.

**Use and limits.** This is an intervention contrast, not a claim that both alternatives were observed in the same circumstances. Specify the outcome, counterfactual baseline, population, time, and causal assumptions; collect appropriate evidence or express uncertainty. The taxonomy can record purposeful modification even when its causal magnitude is unknown.

<a id="axis-01--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

**Caveats.** “Natural” does not mean untouched by humans; “social” need not mean centrally designed. A system can have a natural substrate, engineered components, and emergent collective behavior simultaneously. Genesis and the present mechanism of operation should be coded separately where possible.

**Analytical implications.** In intentionally engineered systems, requirement traceability and design verification are usually central. In evolved systems, causal inference, comparative analysis, field observation, evolutionary analysis, and adaptive management may be more useful.

The same *present-day composition* can be produced through quite different historical mechanisms. A river basin containing reservoirs and irrigation channels is physically and ecologically constituted, but its landscape may be formed through a combination of geomorphology, deliberate engineering, land-use policy, and unplanned settlement. Its classification therefore needs a **genesis history** rather than a single permanent label. Conversely, an artifact intentionally designed at its inception may acquire decentralized, emergent behavior when deployed in a large population. Design intent describes one causal influence on its formation; it does not guarantee continuing design control.

Four questions help distinguish origin classes: (1) What event or process produced the initial boundary and components? (2) Who, if anyone, deliberately specified a target configuration? (3) What subsequent selection, adaptation, or negotiation mechanisms altered the arrangement? (4) Which changes were planned, and which were unintended side effects? A manufacturing robot may be *designed* as a product, *configured* by an integrator, and *adapted* through local operating practices. These classifications concern different moments and causal processes and are not contradictions.

**Intentional design versus selection.** A population of competing technical standards can undergo variation, selective adoption, and retention even though individual protocols are deliberately designed. **Social construction versus centralized authorship.** Money, norms, and institutions may rely on collective recognition even when no single agent controls their full evolution. **Human modification versus full human control.** Managing a forest changes ecological boundary conditions without eliminating autonomous ecological processes. Do not equate “engineered” with “predictable” or “natural” with “uncontrolled.”

<a id="axis-01--worked-classification"></a>

<a id="axis-01--worked-classifications"></a>

#### Worked classifications

**Worked classification.** For a managed watershed, record “naturally generated drainage network” alongside “designed dams and abstraction rules” and “co-evolving settlement and ecosystem responses.” The evidence record might link geological mapping, engineering as-built drawings, land-use histories, and stakeholder accounts to distinct origin claims. The engineering consequence is a combined physical process model, infrastructure configuration model, and institutional change history.

<a id="axis-01--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A designed system cannot self-organize. | Genesis describes how an arrangement arose. Collective behavior during operation may emerge without changing its origin (Axes 9 and 11). |
| A natural system must be untouched by people. | Natural formation and later human modification can coexist; distinguish formation episode from intervention. |
| A before–after outcome difference identifies intervention effect. | Chronology is not causal identification; comparable conditions, mechanism and defensible evidence are required. |

<a id="axis-01--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** genesis claims by component or period; intentional designers or decision rights (if present); evidence source; major transformations; current versus original configuration; and known ambiguities.

<a id="axis-01--references"></a>

#### References

References: \[[R1](#chapter-23--r1), [R3](#chapter-23--r3), [R13](#chapter-23--r13), [R14](#chapter-23--r14)\].

<a id="axis-02"></a>

### Axis 2. Composition, substrate, and constitutive elements


[Facet contracts](#appendix-facet-contracts--axis-2) · [Cross-axis review](#appendix-cross-axis-review--axis-2) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *What types of entities and mechanisms constitute the system?*

**On this page**

- [Conceptual introduction](#axis-02--conceptual-introduction)
- [Scope and distinctions](#axis-02--scope-and-distinctions)
- [Classification hierarchy](#axis-02--classification-hierarchy)
- [Mathematical foundations](#axis-02--mathematical-foundations)
- [Analytical implications and related axes](#axis-02--analytical-implications-and-related-axes)
- [Worked classifications](#axis-02--worked-classifications)
- [Common misconceptions](#axis-02--common-misconceptions)
- [Minimum classification record](#axis-02--minimum-classification-record)
- [References](#axis-02--references)

**Classification facets:** [2.1 Predominantly physical / material](#axis-02--21-predominantly-physical--material) · [2.2 Predominantly living or ecological](#axis-02--22-predominantly-living-or-ecological) · [2.3 Predominantly computational or informational](#axis-02--23-predominantly-computational-or-informational) · [2.4 Predominantly human or institutional](#axis-02--24-predominantly-human-or-institutional) · [2.5 Hybrid composition](#axis-02--25-hybrid-composition)

<a id="axis-02--conceptual-introduction"></a>

#### Conceptual introduction

Composition concerns what is *in* the system, not how it is arranged ([Axis 6](#axis-06)) or what it accomplishes ([Axis 3](#axis-03)). A mixed composition is often the defining feature of modern sociotechnical and cyber-physical systems.

Composition asks what kinds of entities, processes and relations constitute the system at the resolution of the inquiry. A railway can be described through steel tracks, electrical infrastructure and vehicles; a service representation instead emphasizes people, schedules, contracts and information. Neither description is automatically more fundamental for every purpose. The material realization of an information system is important for energy consumption, while its symbolic rules are more important for determining whether a message conforms to a protocol.

A substrate is the medium or class of mechanism through which relevant system behavior is realized. It is different from the system's architectural arrangement, intended function, or origin. The labels below identify predominance in the declared scope, not a claim of ontological purity: a digital application is physically implemented, a biological organism also operates through electrical and chemical processes, and an institution is enacted by people and records.

<a id="axis-02--scope-and-distinctions"></a>

#### Scope and distinctions

Specify which aspects are constitutive for the question rather than merely present in the surroundings. Hybrid descriptors require evidence that multiple domains are meaningfully involved in realizing system behavior, not simply that people or computers happen to be nearby. Distinguish individual entities from roles, records, processes or rules; use separate ontology predicates for the relations among them. See [Axis 3](#axis-03), [Axis 6](#axis-06) and [Axis 7](#axis-07).

**Cross-axis consistency.** The software running a watershed model is computational; the watershed it represents is not thereby software. Similarly, a human may be an external service operator without being a constitutive part of a narrowly bounded device. Maintain separate model–referent, realization and participation/constitution assertions. An operand in Axis 3 describes what a function acts on, not necessarily what constitutes the system. See the [facet contracts for Axis 2](#appendix-facet-contracts--axis-2) and [cross-axis comparisons](#appendix-cross-axis-review--axis-2).

<a id="axis-02--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Composition and substrate**

<a id="axis-02--21-predominantly-physical--material"></a>

##### 2.1 Predominantly physical / material

This facet emphasizes material structure and physical processes, such as motion, forces, electrical fields, reactions, heat transfer and fluid flow. These mechanisms often call for dimensionally consistent descriptions and conservation/accounting laws. A physical constituent may be living or controlled by software, and these classifications can coexist; predominance depends on the inquiry and the mechanism being modeled.

<a id="axis-02--211-mechanicalstructural"></a>

###### 2.1.1 Mechanical/structural

**Definition.** Physical structures and mechanisms are characterized principally by geometry, forces, motion, or material load-bearing relations.

A gearbox is organized by gears, shafts, bearings, and load transmission; a bridge is organized by structural members and the paths through which they carry load. These are different mechanical roles within the same broad constituent category. Specify the relevant mechanical or structural components, constraints and interactions. A document describing a bridge is not itself load-bearing, and electrical control can be a separate constituent mechanism even when it drives mechanical motion.

<a id="axis-02--212-electricalelectromagnetic"></a>

###### 2.1.2 Electrical/electromagnetic

**Definition.** Electrical or electromagnetic processes and structures are central to the system's constitution.

A circuit contains components linked through electrical interactions; a power network connects sources, converters, lines and loads; a radio system uses electromagnetic transmission. The physical substrate includes not only wires but also applicable fields, media and devices. Record the physical electrical constituents and significant interactions, and distinguish electrical energy transfer from symbolic information conveyed by signals. A representation of an electrical network is not itself the physical network.

<a id="axis-02--213-chemicalthermalfluid"></a>

###### 2.1.3 Chemical/thermal/fluid

**Definition.** Chemical reactions, heat transfer, fluid motion or related material processes constitute the relevant mechanisms.

A chemical reactor transforms species through reactions, a heat exchanger transfers energy between streams, and an atmospheric region exhibits fluid circulation. These domains overlap: reaction rates may depend on temperature and mixing, and flow can transport both chemicals and heat. Identify the relevant material phases, reactions, flows, energy exchanges and operating conditions rather than treating the compound label as a claim that all three mechanisms are present.

<a id="axis-02--22-predominantly-living-or-ecological"></a>

##### 2.2 Predominantly living or ecological

Living and ecological systems are constituted by biological entities, physiological processes, populations or interactions among organisms and their environment. They obey physical constraints while exhibiting organization at distinct biological levels. A biological model can focus on mechanisms within a cell, competition within a population, or interactions among multiple species; the same system may need qualified labels at several scales.

<a id="axis-02--221-molecularcellularphysiological"></a>

###### 2.2.1 Molecular/cellular/physiological

**Definition.** Cellular, molecular or physiological processes form the principal biological realization of the system.

A metabolic pathway contains chemical species and reactions coupled by regulatory mechanisms; an organ system integrates tissues, cells and physiological processes. The category is relative to the chosen biological unit: the whole organism may be outside a cell-level inquiry. Record the molecular, cellular or physiological constituents, their roles and the relevant level of organization. A nonliving chemical reactor may imitate aspects of metabolism without being a living cell; do not classify solely by superficial analogy.

<a id="axis-02--222-organismpopulation"></a>

###### 2.2.2 Organism/population

**Definition.** Organisms or populations of living organisms are the principal constituents.

A microbial culture can be studied as a changing population; an ant colony as a coordinated set of organisms; an individual organism as an organized living entity. Population membership does not necessarily imply deliberate cooperation or common ownership. Identify the individual or population boundary, relevant species, membership rule and scale; distinguish organism-level state variables from population-level statistics. A sample of organisms in a laboratory may be part of an engineered system but retains its living composition at that level.

<a id="axis-02--223-ecologicalmulti-species"></a>

###### 2.2.3 Ecological/multi-species

**Definition.** Interactions among multiple species and their environment are central to the identified ecological system.

A food web organizes species through trophic relationships; a microbiome involves interacting microbial populations and host conditions; an ecosystem includes living and relevant nonliving material processes. Identify the species or functional groups, environment and interaction relationships at the chosen spatial/temporal scope. Multiple species in the same container do not by themselves establish the ecological interactions of interest; feedback with the environment and constituent interdependence require evidence.

<a id="axis-02--23-predominantly-computational-or-informational"></a>

##### 2.3 Predominantly computational or informational

This facet emphasizes symbol manipulation, executable software, representation, knowledge organization, or rule-defined abstract objects. The same software artifact may be classified differently as a running computation, as source code, or as a formal specification. State the level being studied and whether the physical implementation matters to the question. Avoid conflating the abstract object with the hardware or the human institution in which it is used.

<a id="axis-02--231-digitalsoftware-executed"></a>

###### 2.3.1 Digital/software-executed

**Definition.** Executable digital operations, programs and data structures constitute the system at the computational abstraction level.

An operating system coordinates computing resources; a distributed program processes messages through execution on nodes; an application realizes tasks through instructions and stored states. These activities require physical hardware, but the program logic can often be studied independently of a specific machine. Identify the executable components, data and execution environment that realize the computation. A nonexecuted algorithm specification is a formal object rather than evidence of a running digital system.

<a id="axis-02--232-informationknowledge-organizing"></a>

###### 2.3.2 Information/knowledge-organizing

**Definition.** Information structures, semantic relationships or knowledge-management arrangements principally constitute the system of interest.

A catalog organizes records and retrieval relationships; an ontology defines domain concepts and typed relations; institutional records maintain representations of events, entities and commitments. Here the focus is on the structure and semantic interpretation of information, not necessarily the algorithms that process it. Specify represented entities, meanings, relationships, provenance and access mechanisms as relevant. A data collection is not automatically an organized knowledge system; the organizing relations must be identified.

<a id="axis-02--233-formalconceptual"></a>

###### 2.3.3 Formal/conceptual

**Definition.** A rule-, axiom- or relation-defined abstract object is studied independently of a particular implementation.

A mathematical group is specified by a set and an operation subject to axioms; a logical calculus uses symbols and inference rules. These abstract relations determine its formal properties. Distinguish the abstract system from a computer program implementing operations or a document describing the axioms. State which elements and rules identify the formal object and avoid attributing material properties, energy exchange or actual execution to the abstract referent unless an implementation is separately scoped.

<a id="axis-02--24-predominantly-human-or-institutional"></a>

##### 2.4 Predominantly human or institutional

Human and institutional systems are organized through agents, roles, activities, norms, authority and shared practices. Physical people, organizational processes and institutional rules are related but ontologically different constituents. The classification should make their relevant contribution explicit rather than reducing them to mere components of a machine or treating a legal entity as identical to its facilities.

<a id="axis-02--241-individualteam-centered"></a>

###### 2.4.1 Individual/team-centered

**Definition.** Individuals, teams and coordinated interpersonal activity are the constitutionally salient entities and relations.

A project team coordinates tasks through communications, responsibilities and mutual adjustment; a clinical handoff depends on human decisions and interactions. Specify participants, roles, relationships and inclusion criteria rather than simply counting the people present. A person can fulfill several roles, and roles can persist after individuals change. Technical aids may play important hybrid roles, but human presence alone does not establish that an entire technical system should be primarily classified as human-centered.

<a id="axis-02--242-organizationalprocess-centered"></a>

###### 2.4.2 Organizational/process-centered

**Definition.** Organizational roles, units, workflows and decision processes constitute the principal arrangement being studied.

A government department, enterprise procurement process or hospital operations unit maintains roles, activities, responsibilities and resource allocation over time. The organization may persist while its personnel and buildings change. Record whether the referent is a legal entity, particular process, organizational unit or collaboration, and how roles and processes relate to it. An organizational chart records certain relationships but may omit actual operational and informal interactions.

<a id="axis-02--243-institutionalcultural"></a>

###### 2.4.3 Institutional/cultural

**Definition.** Recognized rules, institutions, norms and cultural relationships constitute the salient organizing mechanisms.

Legal arrangements define rights and duties; political systems allocate authority; economic and cultural arrangements depend on recognized practices and expectations. Such rules can constrain or enable actions even when individual participants change. Specify relevant actors, norms, authority, acceptance and contested meanings. Distinguish a written rule or idealized institutional model from observed social practice; the existence of a rule does not establish universal compliance or a single shared interpretation.

<a id="axis-02--25-hybrid-composition"></a>

##### 2.5 Hybrid composition

Hybrid classification indicates that mechanisms or constituents from different domains jointly realize significant system behavior. It is more informative to identify the interacting domains and their interfaces than to assign a hybrid label alone. Several hybrid descriptors may coexist; for example, an automated hospital infrastructure can be both cyber-physical and sociotechnical. The principal criterion is meaningful interdependence at the selected scope, not mere colocated objects.

<a id="axis-02--251-cyber-physical"></a>

###### 2.5.1 Cyber-physical

**Definition.** Computational sensing, decision/communication mechanisms and physical processes are coupled to realize behavior, often through feedback.

A smart manufacturing cell uses sensors to measure physical motion, computation to generate commands, and actuators to alter the process. The changed physical state can then affect subsequent sensed information or decisions. Identify the measured physical variables, computational elements, communication paths and actuation/interactions. A static spreadsheet describing machinery is not by itself a cyber-physical system; the information and physical process must be relevantly coupled in the actual or specified arrangement.

<a id="axis-02--252-sociotechnical"></a>

###### 2.5.2 Sociotechnical

**Definition.** Human, organizational and technical constituents jointly realize system performance through interacting roles, rules and mechanisms.

Air traffic coordination depends on communication equipment, data, procedures, operators, and institutional responsibilities. Technical reliability alone cannot determine outcomes when human decisions and coordination are significant. Record which actors, practices, authority relationships and technical components are constitutive, their interfaces, and evidence of joint contribution. The presence of a user near a machine does not necessarily establish a sociotechnical classification for a narrowly scoped internal component; it may be appropriate for the broader service.

<a id="axis-02--253-bioengineeredecotechnical"></a>

###### 2.5.3 Bioengineered/ecotechnical

**Definition.** Biological or ecological processes are intentionally integrated with technical interventions.

A bioreactor combines living organisms with engineered vessels, sensing and regulation; an engineered wetland uses ecological processes shaped by deliberate design to perform treatment. The technical arrangement affects biological activity and may rely on that activity for its function. Identify both biological mechanisms and relevant technical interventions; distinguish actual interactions from intended design. A naturally occurring ecosystem located next to infrastructure is not automatically bioengineered or ecotechnical.

<a id="axis-02--254-multi-domain-hybrid"></a>

###### 2.5.4 Multi-domain hybrid

**Definition.** Constitutive behavior spans several meaningful material, biological, informational, technical, human or institutional domains.

A smart-city mobility service can depend on physical transport assets, networked computation, users, operators, organizations and governance. The broad label is useful where more than one specific hybrid mechanism matters. Name the domains and interactions rather than using it as an unrestricted catch-all; assess whether narrower classifications also convey important properties. A broad inventory spanning several domains alone does not establish strong coupling, integration or common governance.

<a id="axis-02--classification-guidance"></a>

##### Classification guidance

Record the constituency and abstraction level for each label. An automated warehouse may be mechanical/structural for its conveyor, digital/software-executed for its routing program, cyber-physical for the connected sensing/actuation mechanism, and sociotechnical for the operation including staff and rules. Do not simply count parts of different types or infer a hybrid category from one incidental component. If predominance is needed, state a defensible criterion such as relevance to the inquiry, not an invented universal percentage.

<a id="axis-02--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Multiple constituent types](#axis-02--multiple-constituent-types) · [Typed attributed multigraph](#axis-02--typed-attributed-multigraph) · [Physical and computational dynamics](#axis-02--physical-and-computational-dynamics) · [Measured composition share](#axis-02--measured-composition-share)

<a id="axis-02--multiple-constituent-types"></a>

##### Multiple constituent types

**Intuition.** A constituent can be described in several valid ways without requiring us to choose exactly one kind. For example, a sensor assembly may have both physical and information-processing aspects, provided the labels refer to the same scoped entity and their meanings are clear.

Let the element set be $E$ and let $K$ be a controlled vocabulary of constituent kinds. Because some elements may have multiple roles, use a typed relation rather than forcing an exclusive partition:

<a id="axis-02--axis-02-formula-01"></a>

$$
\tau:E\longrightarrow\mathcal{P}(K),\qquad \tau(e_i)\subseteq K.
$$

**How to read it.** $E$ is the set of constituents; $e_i$ is one of them. $K$ is the vocabulary of kinds. $\mathcal P(K)$ means the power set: the collection of all subsets of $K$, including the empty set. The arrow says the typing function $\tau$ returns a subset of kinds for each element, and $\subseteq$ allows any such subset. It does not return a numerical amount.

**Illustration.** With vocabulary physical, digital and human, a particular embedded sensing device might receive the first two tags at a chosen resolution; an operator might receive human. Recording a role such as “approver” is a separate assertion unless that role is explicitly part of the typing vocabulary.

**Use and limits.** A multi-valued type assignment handles overlap without treating a hierarchy as a partition. An empty assigned set might mean no supported tags have been recorded, not that the constituent has no nature. Enforce restrictions in the vocabulary and evidence record, not by assuming each tag is mutually exclusive.

<a id="axis-02--typed-attributed-multigraph"></a>

##### Typed attributed multigraph

**Intuition.** Drawing a line between two components tells us very little until we say what the line means. A useful mixed-system representation can preserve different relations between the same pair and also record relevant properties of each object or relation.

A more operational representation is a *typed attributed multigraph*:

<a id="axis-02--axis-02-formula-02"></a>

$$
G=(V,\{R_k\}_{k\in K_R},\tau,\alpha),
$$

where $V$ holds identifiable elements, $R_k$ are different relation families (e.g., power, data, responsibility, physical contact), $\tau$ assigns types, and $\alpha$ stores attributes including location, mass, owner, operating mode, or interface standard. Distinguishing relation types avoids collapsing all links into an undefined “connection.” This mathematical object is a **model** of composition and interactions, not a proof that everything in the world can be reduced to a graph.

**How to read it.** $G$ names the graph model; $V$ is its vertex or element set; $K_R$ indexes relation kinds, and $R_k$ collects relations of kind $k$. $\tau$ supplies types; $\alpha$ assigns attributes, meaning recorded properties. A multigraph can retain multiple edges (or distinguish multiple relation instances) rather than merging their meanings. The parentheses assemble the ingredients of a representation; they do not express multiplication.

**Illustration.** Between a warehouse robot and its dock, a graph may record a physical charging connection, a data exchange, and a distinct maintenance dependency. Attributes could include charging capacity and message latency, each with its own units. Removing the data link need not remove the physical connection.

**Use and limits.** Choose node granularity, edge direction, relation semantics and evidence before applying graph analysis. A graph is a representation of a selected constitution and interaction layer, not a complete ontology or proof of actual causal influence. More expressive relations can require reification or other representation choices.

<a id="axis-02--physical-and-computational-dynamics"></a>

##### Physical and computational dynamics

**Intuition.** A digital controller changes its internal decisions at particular update times while the physical process may evolve between updates. A coupled model must explain how measurements reach computation and how decisions affect physical behavior.

For physical–computational coupling, a two-domain dynamical model can take the form:

<a id="axis-02--axis-02-formula-03"></a>

$$
\dot{x}_{p}=f_p(x_p,x_c,u_p,d_p),\qquad
x_{c,k+1}=f_c(x_{c,k},y_{p,k},u_{c,k}),
$$

with $x_p$ continuous physical states and $x_c$ sampled computational/controller states. The interface must specify sampling, timing, sensor noise, actuation, and unit conversion. A hybrid model is justified only where those cross-domain mechanisms affect the answer.

**How to read it.** $\dot x_p$ is the rate of change of the physical state $x_p$ (units of state per time). $x_c$ represents controller state; $f_p$ expresses the physical evolution influenced by controller state, physical input $u_p$ and disturbance $d_p$. $x_{c,k+1}$ is the controller state at the next update; $f_c$ computes it from the current state $x_{c,k}$, sampled physical output $y_{p,k}$ and controller input $u_{c,k}$. Continuous time and the update index $k$ require an explicit timing interface.

**Illustration.** In a hypothetical tank, a pump adds 3 litres per minute and a drain removes 2. While the pump is on, the level's volume increases by 1 litre per minute. A controller reading 9 litres at a sampling instant may switch the pump on until a later reading passes its threshold. The tank evolves between readings; the code updates only at those readings.

**Use and limits.** This is a family of hybrid modeling forms, not a complete simulation. Specify sensor and actuator mappings, hold behavior, delays, thresholds and operating region. Continuous and digital models alone may omit the interface at which failures occur.

<a id="axis-02--measured-composition-share"></a>

##### Measured composition share

**Intuition.** To say a system is “60% digital” or “mostly mechanical” is meaningful only if we say what we are counting. A share based on mass is different from a share based on acquisition cost or staff effort.

A *composition share* is only legitimate when the counted resource is explicit, for example:

<a id="axis-02--axis-02-formula-04"></a>

$$
w_k=\frac{\sum_{i:\,k\in\tau(e_i)}m_i}{\sum_{i\in E}m_i},
$$

where $m_i$ is a well-defined nonnegative measure such as mass or cost. With overlapping type tags, shares may sum to more than one unless an exclusive allocation rule is used. This is not a general measure of how “biological” or “social” a system is.

**How to read it.** The denominator adds the selected measure $m_i$ over the constituent set $E$. The numerator adds that same measure only for elements carrying kind $k$ in $\tau(e_i)$. The colon in the sum denotes “for indices satisfying the condition.” $w_k$ is a dimensionless fraction if numerator and denominator use the same units and the total is positive. The use of $i\in E$ in the denominator is shorthand for indexing the elements of $E$.

**Illustration.** An assembly consists of a mechanical frame costing 600 units, a combined sensing/compute module costing 300, and other equipment costing 100. If the module is tagged both physical and digital, its cost contributes to both of those tag totals; the digital share is $300/1000=0.30$. Summing all overlapping shares can count costs twice.

**Use and limits.** Specify an additive, consistently measured resource and period, avoid nested double-counting of elements, and state how shared resources are attributed. This is a resource-accounting ratio, not an intrinsic measure of a system's domain.

<a id="axis-02--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

**Caveats.** All software has a physical implementation, but calling software “digital” is a useful abstraction. Composition tags are selected at the relevant descriptive resolution, rather than claiming mutually exclusive physical substances.

**Analytical implications.** Composition informs physical fidelity requirements, applicable conservation laws, interface types, validation evidence, and disciplinary expertise. Mixed systems may need coupled simulation, human factors analysis, and explicit interfaces between models.

A composition profile should describe *what constitutes a system at a chosen resolution*, while making clear whether the elements are physical objects, information structures, roles, or representations. Consider a hospital medication service: staff, facilities, drug inventory, clinical software, regulations, patient data, and handoff routines all matter, but they do **not** occupy the same ontological category. A human clinician is an individual and may enact several roles; a drug database is information instantiated in infrastructure; a regulation is a normative constraint; a workflow is a process rather than a component in the same sense as a syringe pump.

Three distinct questions should be recorded: **(i) membership/constitution:** which elements participate or form part of the system; **(ii) substrate:** by which physical or informational mechanisms the elements are realized; and **(iii) interaction mechanism:** how different substrates influence each other. This prevents the mistaken inference that a software-defined system has no physical realization, or that every information flow is automatically a material flow. Composition is often heterogeneous and context-dependent; percentages of “technical” and “social” components are rarely meaningful until a measurement denominator is chosen.

**Cyber-physical** and **sociotechnical** should be treated as overlapping descriptors. An automated medical device may be cyber-physical because computation and sensing regulate a physical process, and sociotechnical because human operators, protocols, and organizational decisions affect its safe use. Similarly, a biological control mechanism inside an engineered bioreactor is bioengineered without ceasing to obey biological dynamics.

<a id="axis-02--worked-classification"></a>

<a id="axis-02--worked-classifications"></a>

#### Worked classifications

**Worked classification.** For an autonomous warehouse, distinguish mechanical assets, power distribution, sensor/compute infrastructure, personnel, operational policies, and external transportation systems. Then model the interfaces connecting them: power and commands to vehicles, radio communications, human approvals, and inventory records. The choice of coupled simulation follows the *cross-domain mechanisms*, not merely the presence of diverse parts.

<a id="axis-02--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| An algorithm is physical because it runs on hardware, so digital is not a useful descriptor. | Distinguish the abstract artifact, executing process and physical realization; classify the relevant referent at the stated resolution. |
| A system with humans and computers nearby is necessarily sociotechnical. | The constituents must participate meaningfully in the scoped behavior; external interaction is not constitution. |
| The percentage shares of all constituent kinds must total 100%. | Overlapping types may double count a chosen measure; name an additive denominator and allocation rule. |

<a id="axis-02--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** element kinds, role-versus-type distinctions, representation/physical-realization links, interface types, lifecycle configuration, and boundaries for each composition claim.

<a id="axis-02--references"></a>

#### References

References: \[[R3](#chapter-23--r3), [R12](#chapter-23--r12), [R17](#chapter-23--r17), [R23](#chapter-23--r23)\].

<a id="axis-03"></a>

### Axis 3. Function, purpose, and capability


[Facet contracts](#appendix-facet-contracts--axis-3) · [Cross-axis review](#appendix-cross-axis-review--axis-3) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *What transformation or contribution does the system make, and for whom or what?*

**On this page**

- [Conceptual introduction](#axis-03--conceptual-introduction)
- [Scope and distinctions](#axis-03--scope-and-distinctions)
- [Classification hierarchy](#axis-03--classification-hierarchy)
- [Mathematical foundations](#axis-03--mathematical-foundations)
- [Analytical implications and related axes](#axis-03--analytical-implications-and-related-axes)
- [Worked classifications](#axis-03--worked-classifications)
- [Common misconceptions](#axis-03--common-misconceptions)
- [Minimum classification record](#axis-03--minimum-classification-record)
- [References](#axis-03--references)

**Classification facets:** [3.1 Primary process/function](#axis-03--31-primary-processfunction) · [3.2 Principal operand or object of function](#axis-03--32-principal-operand-or-object-of-function) · [3.3 Purpose attribution](#axis-03--33-purpose-attribution)

<a id="axis-03--conceptual-introduction"></a>

#### Conceptual introduction

This axis must distinguish (a) **observed function** (what occurs), (b) **intended purpose** (what designers or stakeholders seek), and (c) **capability** (what the system can reliably achieve under specified conditions). A natural system may have functions without being assumed to possess human-like intentions.

Magee and de Weck provide a useful foundation: transform, transport, store, exchange, and control processes applied to matter, energy, information, or value \[[R5](#chapter-23--r5)\]. The additional coordinating and sustaining categories below are pragmatic extensions, not part of their original five-process scheme.

Function describes a contribution or transformation in an identified context. Purpose expresses an intended or valued outcome attributed by an actor; capability describes what may feasibly be achieved under specified conditions; performance concerns the observed or predicted degree of achievement. A reservoir stores and releases water (functions), an authority may intend flood protection and irrigation (purposes), its capacity and safe discharge range delimit capability, and measured deliveries or peak-flow reduction describe performance. The same physical function may support different purposes.

A useful function description pairs an active verb with an operand, identifies inputs and outputs, and avoids assuming a particular implementation where alternatives are possible. A function is not identical to what a component is: pumps, gravity and manual delivery may all transport liquid. Natural systems can contribute to processes without possessing intentions. For a natural system, specify an observed causal or evolutionary contribution and the perspective from which it is called a function.

<a id="axis-03--scope-and-distinctions"></a>

#### Scope and distinctions

The primary process, principal operand and purpose attribution facets are distinct: one asks how a transformation occurs, another what is affected, and a third who assigns meaning or value to the contribution. More than one entry in each may be relevant. Capability, performance, requirements, and acceptance evidence must be stated separately even where they describe the same function. Relate the assignment to [Axis 2](#axis-02), [Axis 10](#axis-10) and [Axis 12](#axis-12).

**Cross-axis consistency.** Bind process and operand codes to a particular function record, rather than treating every selected verb as acting on every selected operand. 3.3.4 is an explicit analytical choice not to assign teleology, not a default unknown or explicit proof of no purpose. Capability has no dedicated leaf family in this edition: use a qualified function–capability assertion with conditions and measure, not a new code. Requirement, achieved performance and fitness for use are assessed separately (Axes 12–13). See the [facet contracts for Axis 3](#appendix-facet-contracts--axis-3) and [cross-axis comparisons](#appendix-cross-axis-review--axis-3).

<a id="axis-03--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Function, purpose, and capability**

<a id="axis-03--31-primary-processfunction"></a>

##### 3.1 Primary process/function

The primary process facet identifies the kind of contribution a system performs or is intended to perform. These verbs provide a functional vocabulary across domains; a physical, informational or institutional implementation may realize a similar abstract process. Specify whether the assignment is a documented design function, observed causal role or requirement. The same system can provide several functions concurrently, and a high-level function can be decomposed into subfunctions allocated across components.

<a id="axis-03--311-transformprocess"></a>

###### 3.1.1 Transform/process

**Definition.** Changes the state, form, composition or representation of a named operand.

A chemical plant changes feedstocks into products; a compiler transforms source instructions into another representation; biological nutrient cycling changes the chemical forms or availability of matter. The transformation is described by comparing a defined input and output or initial and final condition, not just by naming the device. Identify the affected property, transformation relation and constraints. Transport may accompany a transformation, but if relocation without a significant change of the relevant property is the contribution, transport is the more specific functional descriptor.

<a id="axis-03--312-transportdistribute"></a>

###### 3.1.2 Transport/distribute

**Definition.** Moves or distributes a named resource, agent, energy flow or information between locations or network positions.

A railway transports people or materials between destinations; an electrical transmission network delivers power to users; a message network moves information between endpoints. Distribution adds the possibility of allocation among multiple destinations. Document the resource or entity, origin and destination, route or interface, delivery criteria and flow constraints. Physical motion is not required for informational transport, and financial assignment of ownership may be an exchange rather than relocation. Storage and processing can support the transport function.

<a id="axis-03--313-storebuffer"></a>

###### 3.1.3 Store/buffer

**Definition.** Retains a resource or information across time, potentially buffering mismatch between inflow and outflow.

A reservoir retains water between rainfall and demand; a battery accumulates recoverable energy; an archive stores records and a warehouse holds inventory. A buffer can absorb temporary variability so that upstream and downstream operations need not occur simultaneously. Identify the stored quantity, capacity, retention interval, loss/decay mechanisms and conditions of retrieval. A resource simply passing through a channel is not necessarily stored in the analytically relevant sense. Storage does not guarantee indefinite retention, reliability or accessibility.

<a id="axis-03--314-exchangemediate"></a>

###### 3.1.4 Exchange/mediate

**Definition.** Facilitates transfers, commitments, or transactions between participating entities.

A market mediates interactions between buyers and sellers; a payment network facilitates authorization and exchange of value-related claims. The function may change ownership, responsibility or allocation without moving a physical object. Record the counterparties, item or commitment, transfer rules and completion conditions. Exchange is not automatically a fair or voluntary transaction, and a communication or material transfer can occur without transfer of rights. Distinguish the exchange mechanism from stakeholder objectives and measured transaction performance.

<a id="axis-03--315-controlregulate"></a>

###### 3.1.5 Control/regulate

**Definition.** Influences system trajectories or maintains specified conditions through regulation or action.

A thermostat adjusts heating to regulate room temperature, while a biological regulatory network can influence a physiological variable. Identify the target variable, controlled process, available action, relevant disturbances and the intended or observed effect. Note whether the mechanism is feedback, scheduled intervention or another form of regulation; detailed control structure belongs to Axis 10. A passive constraint may restrict behavior without constituting an active controller. Regulating a variable does not establish the effectiveness, safety, or legitimacy of the regulation.

<a id="axis-03--316-coordinateintegrate"></a>

###### 3.1.6 Coordinate/integrate

**Definition.** Aligns or integrates distributed actions, information, resources or decisions to achieve coherent operation.

An emergency dispatch network gathers information, directs resources, and coordinates handoffs; a manufacturing scheduler aligns operations so materials are available when required. Coordination differs from direct control of physical state: participants may retain independent authority while negotiating timings and dependencies. Record the contributing participants, shared information, synchronization or allocation rules and expected coordinated outcomes. Mere connection or common ownership does not establish coordinated behavior; evidence of compatible actions and interfaces is needed.

<a id="axis-03--317-sustainmaintainreproduce"></a>

###### 3.1.7 Sustain/maintain/reproduce

**Definition.** Preserves viability, continuity, replenishment or reproduction of a system or relevant capability over time.

Homeostatic processes help maintain conditions for biological viability; repair and replenishment services sustain equipment availability; reproductive processes continue a population across generations. These mechanisms do not all imply the same notion of identity, control or biological intent. Specify what is being sustained, the relevant horizon and conditions, acceptable loss or replacement, and the contribution of the mechanism. Sustaining one capability can compete with other purposes; actual continued viability must be evidenced independently.

<a id="axis-03--32-principal-operand-or-object-of-function"></a>

##### 3.2 Principal operand or object of function

An operand is the entity, quantity, condition or kind of resource upon which a function operates. It helps connect functional descriptions across implementations: storing records and storing water share a high-level verb but require different measures and constraints. Record operand type, units or semantic meaning and, where possible, input/output state. The operand need not be a conserved physical quantity; information, values, rights and welfare cannot simply be added like mass.

<a id="axis-03--321-mattermaterial"></a>

###### 3.2.1 Matter/material

**Definition.** The relevant function operates on physical material, substances or objects.

Manufacturing reshapes or combines material, water treatment changes composition, and cargo transport relocates objects. Identify the material, states, amount and physical conditions; where a conserved quantity is relevant use consistent accounting. The material operand should not be confused with the substrate performing the function: software may coordinate movement of physical material without itself being the cargo. Assessment may also require information, energy, labor or other associated operands.

<a id="axis-03--322-energy"></a>

###### 3.2.2 Energy

**Definition.** The relevant function generates, converts, transfers or stores usable energy or an energy-related quantity.

A generator converts energy from an input resource to electricity, a battery stores recoverable energy, and a transmission network distributes electrical energy. State which form, units, time basis and delivery conditions are significant. Distinguish power (rate of energy transfer) from energy over an interval; energy conversion is not creation from nothing. Benefits, losses and constraints depend on boundaries and efficiency, and energy expenditure may be an input rather than the principal operand of an information service.

<a id="axis-03--323-information"></a>

###### 3.2.3 Information

**Definition.** The relevant function transforms, senses, stores, communicates or organizes information or knowledge.

A sensor produces a representation of a measured quantity; a processor transforms encoded data; a library indexes records for retrieval. Information can be replicated or transformed without the same accounting semantics as matter. Define representation, meaning, format, source, target and requirements such as integrity and timeliness. A physical signal transports energy while representing information; distinguish these operands rather than assuming the physical medium defines the informational function.

<a id="axis-03--324-valuerightscommitments"></a>

###### 3.2.4 Value/rights/commitments

**Definition.** The relevant function changes, transfers or administers value claims, rights, commitments, obligations or entitlements.

Contracting creates or modifies obligations; a payment system records and transfers value-related claims; a registry maintains recognized rights. The transformation relies on institutional rules, authorized participants and acceptance semantics. Identify the kind of claim, transfer/creation rules, parties, validity and evidence. “Value” here need not mean a universal numerical measure; legal or social rights require their own definitions rather than being treated as conserved material stocks.

<a id="axis-03--325-living-agents-and-welfare"></a>

###### 3.2.5 Living agents and welfare

**Definition.** The named object of contribution is a living agent, population, or aspect of welfare and viability.

Health delivery seeks changes in health, education in knowledge or capabilities, conservation in population or ecosystem viability. The people or organisms involved can be both recipients and participating agents rather than passive materials. Specify whose condition is affected, the dimensions of welfare or viability, intended and observed outcomes, relevant heterogeneity and consent or rights where applicable. Avoid equating welfare with a single universal numerical objective or assuming all affected groups share the same purpose.

<a id="axis-03--33-purpose-attribution"></a>

##### 3.3 Purpose attribution

Purpose attribution asks how an outcome becomes a named end or valued contribution and who assigns that account. An explicitly specified objective, a recurring de facto role, a contested purpose and a purely descriptive study are distinct. The purpose can be assigned from different viewpoints over time; absence of an assigned purpose is not proof that the system has no function. Evidence of stakeholder intent must not be confused with measured system behavior.

<a id="axis-03--331-intendedexplicit"></a>

###### 3.3.1 Intended/explicit

**Definition.** A purpose is explicitly attributed through documented mission, design intent, mandate or stakeholder objective.

The stated mission of a water utility may be reliable provision of potable water; a conservation program may explicitly seek habitat preservation. Identify the attributing party, scope, document or testimony, and validity period. A purpose can be unmet, conflicting, or partially implemented. Do not treat stated objectives as observations of performance or as proof of a universal shared goal among users, operators and affected communities.

<a id="axis-03--332-emergentde-facto"></a>

###### 3.3.2 Emergent/de facto

**Definition.** A recurring contribution or de facto role is recognized even without a centrally specified purpose for the whole.

An informal trading network may facilitate exchange despite lacking a central designer; an ecosystem process may provide water purification through observed mechanisms without human intention. The first example may involve individual intentions while the whole-level contribution is emergent; the second can be described causally. State who attributes the contribution, evidence of the recurring behavior, and conditions under which it occurs. Do not infer that the whole possesses consciousness or an intrinsic goal.

<a id="axis-03--333-multiplecontested"></a>

###### 3.3.3 Multiple/contested

**Definition.** Different stakeholders attribute multiple, potentially conflicting purposes to the same system or scoped arrangement.

A reservoir may support water supply, flood mitigation and ecological flows, and different communities may disagree about priorities. Multiple purposes can be complementary or conflicting; contested claims must retain the speakers and relevant contexts. Identify the documented objectives, competing outcomes, authority and any trade-off or negotiation process. Do not average away disagreements or assume performance measures establish whose values should prevail.

<a id="axis-03--334-no-assigned-teleological-purpose"></a>

###### 3.3.4 No assigned teleological purpose

**Definition.** The analyst deliberately describes the system without assigning an intentional or teleological end; nonassignment is not evidence of no purpose or a default unknown.

A weather system can be analyzed by describing transport of heat and moisture without assuming a purpose for atmospheric circulation. A study may intentionally suspend purpose attribution to investigate physical or causal behavior. Record that stance and distinguish nonassignment from evidence of no possible purpose, insufficient information, a contested account, or an explicitly not-applicable claim. The system may still exhibit useful functions relative to another observer or a broader natural process.

<a id="axis-03--classification-guidance"></a>

##### Classification guidance

Start with a verb–operand pair, actor or perspective where relevant, and evidence of intent or contribution. For a reservoir, 3.1.3 + 3.2.1 describes water storage; 3.3.1 describes the attributed flood-protection mission, and 3.3.3 may capture competing irrigation and ecological purposes. The rated storage and safe release range are capability limits, not taxon labels or proof of actual performance. The formal functional matrix below is illustrative rather than exhaustive.

<a id="axis-03--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Input–state–output capability model](#axis-03--inputstateoutput-capability-model) · [Conservation and resource balance](#axis-03--conservation-and-resource-balance) · [Conditional statistical capability](#axis-03--conditional-statistical-capability) · [Several competing objectives](#axis-03--several-competing-objectives)

<a id="axis-03--inputstateoutput-capability-model"></a>

##### Input–state–output capability model

**Intuition.** A system's function describes what it does, but a capability depends on the starting condition, available resources and environment. A state-based model keeps track of what the system retains from earlier activity as well as what it delivers now.

A function can be specified as an input–state–output mapping under a stated operating domain $\mathcal{D}$:

<a id="axis-03--axis-03-formula-01"></a>

$$
(x_{t+1},y_t)=F(x_t,u_t,d_t;\theta),\qquad (x_t,u_t,d_t)\in\mathcal{D},
$$

where $u$ is a controlled input, $d$ a disturbance, and $y$ the delivered outcome. A purely descriptive function model need not be dynamically executable; this form is useful when state, inputs, and outputs are measurable.

**How to read it.** $x_t$ is current state, $u_t$ a controlled input, $d_t$ an external disturbance, and $\theta$ model parameters such as capacity. $F$ returns a pair: state at the next step $x_{t+1}$ and output $y_t$ at the current step under the chosen convention. $\mathcal D$ is the domain of admissible combinations of state, input and disturbance; $\in$ means “belongs to.” The time step and output timing must be specified.

**Illustration.** In one hour, a hypothetical storage facility begins with 50 units, receives 10 and dispatches 8. Ignoring other changes, the next inventory is $50+10-8=52$ units; the delivered output is 8 units. Under a lower initial inventory or a blocked dispatch gate, the same requested output may be infeasible.

**Use and limits.** Useful for executable models of function and performance; the form alone specifies no feasible capacity, desired purpose or actual outcome. Validate the state variables, mechanisms and domain before making capability claims.

<a id="axis-03--conservation-and-resource-balance"></a>

##### Conservation and resource balance

**Intuition.** When a function moves or stores a conserved quantity, every inflow and outflow should be accounted for. A transfer changes the quantities at both ends; it does not create material inside the entire network.

For conserved-resource functions, a network balance provides stronger discipline:

<a id="axis-03--axis-03-formula-02"></a>

$$
\dot{z}=Bq+r,
$$

where $z$ is a vector of stored quantities, $B$ the signed incidence matrix, $q$ edge flows, and $r$ net generation or consumption within nodes. Unit-consistent modeling is essential: information and social commitments need their own well-defined accounting semantics; physical conservation must not be applied metaphorically.

**How to read it.** $z$ lists stock quantities at nodes; $\dot z$ lists how quickly each changes. $q$ lists signed edge-flow rates, and $B$ is an incidence matrix whose column assigns opposite signs to the source and destination of an internal transfer (under the stated sign convention). Multiplying $Bq$ adds all incoming and outgoing contributions for each node. $r$ supplies local sources, sinks or boundary exchanges, in matching units per time.

**Illustration.** Store A sends 4 litres/minute to store B, and A receives 1 litre/minute from outside. With no other changes, A changes by $-4+1=-3$ litres/minute, B by $+4$, and their combined stock by $+1$. The internal transfer cancels in the total.

**Use and limits.** Balances help verify resource-accounting consistency and identify missing exchanges. They need appropriate control volumes and consistent quantity, units and time convention; processing may consume or generate a tracked quantity. Use separate accounting semantics for nonconserved information or commitments. See [Axis 6](#axis-06) for incidence structure.

<a id="axis-03--conditional-statistical-capability"></a>

##### Conditional statistical capability

**Intuition.** “Can deliver at least this output” often means a specified proportion of operations succeed under specified conditions, rather than a guarantee under every imaginable disturbance.

A statistical capability claim should specify an operational envelope and performance criterion:

<a id="axis-03--axis-03-formula-03"></a>

$$
\Pr\!\left(Q\ge q_{\min}\mid D\in\mathcal{D},\,c\right)\ge 1-\varepsilon,
$$

where $Q$ is a performance measure, $D\in\mathcal{D}$ describes admissible conditions, $c$ a specified configuration, and $\varepsilon$ an agreed exceedance tolerance. This is a **requirement form**; satisfying it requires evidence, an uncertainty model, and a test or analysis plan.

**How to read it.** $Q$ is the actual or modeled performance quantity; $q_{\min}$ the minimum acceptable value in its units. $D$ is the condition variable and $\mathcal D$ its admissible set. The vertical bar means “conditional on” the stated domain and configuration $c$. $\Pr$ is probability; $\varepsilon$ is the allowed probability of falling short, so $1-\varepsilon$ is the required success probability. The condition is a domain-conditioned probability, not a guarantee for each individual condition.

**Illustration.** Suppose a facility is required to deliver at least 8 units/hour with probability 0.95 under its nominated demand and staffing distribution. Here $\varepsilon=0.05$. If 96 of 100 representative trial hours succeed, the observed fraction is 0.96, but finite sampling uncertainty and representativeness still matter; that count does not itself certify compliance.

**Use and limits.** Specify the domain, distribution or scenario sampling, metric, horizon, uncertainty and acceptance evidence. If a claim must hold at each allowed condition, specify a stronger requirement separately. Do not confuse this requirement with observed performance or safety across out-of-domain operations.

<a id="axis-03--several-competing-objectives"></a>

##### Several competing objectives

**Intuition.** A system may have more than one valued purpose. If one alternative is faster but more costly than another, the mathematics should expose that trade rather than silently choose whose preference matters.

Multiobjective trade-offs can be represented as:

<a id="axis-03--axis-03-formula-04"></a>

$$
\min_{a\in\mathcal{A}}\;\bigl(J_1(a),J_2(a),\ldots,J_m(a)\bigr)
\quad\text{subject to }g_j(a)\le 0.
$$

This defines a Pareto problem, not a unique scalar optimum. Weighted sums impose value judgments through chosen weights and may fail to recover portions of a nonconvex Pareto frontier.

**How to read it.** $a$ is a candidate alternative from set $\mathcal A$. Each $J_i(a)$ is an objective to minimize under the indicated convention (a maximization can instead be expressed with a negative objective). $m$ counts objectives; $g_j(a)\le 0$ denotes each feasibility constraint. The expression seeks feasible alternatives for which no other feasible alternative is at least as good on all objectives and strictly better on one: Pareto efficiency. It is a partial ordering, not ordinary scalar minimization.

**Illustration.** Compare three feasible routes by (minutes, cost): A=(10,6), B=(12,4), C=(14,7). A and B trade time against cost; C is dominated by either. If a separate constraint requires at most 11 minutes, only A of these three is feasible.

**Use and limits.** The formulation exposes conflicts and eliminates dominated choices under the specified objectives; it cannot establish the legitimate value weights, accepted constraints or distribution of benefits. Record stakeholder judgments and evidence separately. [Axis 12](#axis-12) elaborates assurance constraints.

<a id="axis-03--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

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

![Function, purpose, capability and performance are separate assertions about a reservoir.](../img/axes/05-function-purpose-capability.png)

*Figure 5. Functions describe contributions; purposes express valued ends; capability is conditional and performance is evidence about accomplishment.*

An important ontological separation is between **function** (the contribution or transformation performed), **purpose** (an actor's reason for valuing or designing that contribution), **capability** (an ability under defined conditions), and **performance** (observed or predicted degree of accomplishment). A pump can perform liquid transport, a utility can aim to supply potable water, a community can value equitable access, and a specific installation may demonstrably deliver only a limited flow under low voltage. These are related claims, but none is a substitute for the others.

Functions can be expressed at different levels: “provide mobility” decomposes into sense, plan, propel, steer, brake, communicate, and maintain safe separation. The decomposition should relate abstract functions to allocated elements and interfaces without asserting a one-to-one mapping. A subsystem can serve several functions, and one function can require many elements. In natural systems, *function* can describe causal contribution to a larger phenomenon without assuming intentional goals—for example, wetland vegetation retaining nutrients.

**Purpose plurality** changes architecture trades. A regional transit network may be expected to minimize delay, maintain affordability, reduce emissions, and ensure accessibility. Those objectives need not be commensurable, and a “single best design” may not exist without an explicitly negotiated decision rule. Therefore, distinguish *requirements* (constraints or verifiable expectations), *objectives* (properties to improve), and *metrics* (indicators used to assess them).

<a id="axis-03--worked-classification"></a>

<a id="axis-03--worked-classifications"></a>

#### Worked classifications

**Worked classification.** For a flood-control reservoir, distinguish functions (store, release, attenuate flows), purposes (protect downstream communities, maintain water supply, support ecology), capabilities (peak-release or storage bounds under specified inflows), and performance observations. A hydrograph analysis estimates physical outcomes; a stakeholder trade study explains acceptable alternatives.

<a id="axis-03--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A useful outcome proves that somebody designed the system for that purpose. | Observed contribution, attributed purpose and documented intent are distinct claims. |
| A specification of capability is a demonstration of performance. | Capability is conditional ability, measured achievement requires evidence, and the requirement is a normative criterion. |
| Multiple objectives imply there is one mathematically best alternative. | A Pareto comparison can expose trade-offs; stakeholder priorities and feasibility constraints are separate choices. |

<a id="axis-03--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** function verb and operand, beneficiary and attributed purpose, operating conditions, performance measures, allocation to elements, requirements, trade-offs, and evidence of demonstrated capability.

<a id="axis-03--references"></a>

#### References

References: \[[R5](#chapter-23--r5), [R9](#chapter-23--r9), [R11](#chapter-23--r11)\].

For functional classification and stock–flow models, see [S5](#chapter-23--s5) and [S1](#chapter-23--s1).

<a id="axis-04"></a>

### Axis 4. Engineering context and system-of-interest role


[Facet contracts](#appendix-facet-contracts--axis-4) · [Cross-axis review](#appendix-cross-axis-review--axis-4) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *In what engineered-system context is the system being treated, and what role does it play in delivering an outcome?*

**On this page**

- [Conceptual introduction](#axis-04--conceptual-introduction)
- [Scope and distinctions](#axis-04--scope-and-distinctions)
- [Classification hierarchy](#axis-04--classification-hierarchy)
- [Mathematical foundations](#axis-04--mathematical-foundations)
- [Analytical implications and related axes](#axis-04--analytical-implications-and-related-axes)
- [Worked classifications](#axis-04--worked-classifications)
- [Common misconceptions](#axis-04--common-misconceptions)
- [Minimum classification record](#axis-04--minimum-classification-record)
- [References](#axis-04--references)

**Classification facets:** [4.1 Product-system context](#axis-04--41-product-system-context) · [4.2 Service-system context](#axis-04--42-service-system-context) · [4.3 Enterprise-system context](#axis-04--43-enterprise-system-context) · [4.4 System-of-systems (SoS) context](#axis-04--44-system-of-systems-sos-context) · [4.5 Other positions relative to the SoI](#axis-04--45-other-positions-relative-to-the-soi)

<a id="axis-04--conceptual-introduction"></a>

#### Conceptual introduction

This axis is **particularly useful in practice** but **not universal to every natural system**. SEBoK's four major contexts are **product, service, enterprise, and system of systems**; these are **overlapping lenses**, not a strict tree \[[R2](#chapter-23--r2)\]. A natural watershed may be tagged “not applicable” until it is studied in relation to an engineering intervention or service.

Engineering context tells us which role an identified system plays in an arrangement for delivering outcomes. A pump offered as a product, the water provision delivered as a service, the utility operating the service as an enterprise, and the independently managed infrastructures involved in regional water management can each be studied as different systems of interest. They may refer to overlapping physical assets and activities, but their boundaries, responsibilities and success criteria differ.

The context is therefore relational and purpose-dependent: name the referent, the relevant broader system or beneficiary, lifecycle situation and inquiry. Do not force a natural system into an engineering context when none is pertinent; it may be studied independently or as a constituent in a human intervention.

<a id="axis-04--scope-and-distinctions"></a>

#### Scope and distinctions

Product, service, enterprise and SoS lenses can coexist when properly scoped; the last requires attention to operational and managerial independence, not simply great size. Distinguish them from composition [Axis 2](#axis-02), aggregation level [Axis 5](#axis-05), and governance [Axis 10](#axis-10). The role of an enabling system is relative to a named SoI; its own context may differ.

**Cross-axis consistency.** A 5.1.4 multi-system aggregate does not imply an SoS, federated architecture (6.3.4) does not imply one of the four SoS modes, and external/enabling status is relative to a named SoI. An independently justified engineering SoS may support both an Axis 4 coordination description and an Axis 5 aggregation description; link their common evidence rather than count them as independent tests. Use 4.5.4 only as a legacy status bridge with a separate applicability/assignment record. See the [facet contracts for Axis 4](#appendix-facet-contracts--axis-4) and [cross-axis comparisons](#appendix-cross-axis-review--axis-4).

<a id="axis-04--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Engineering context**

<a id="axis-04--41-product-system-context"></a>

##### 4.1 Product-system context

A product-system context focuses on an artifact or deliverable and its intended capability, integration, lifecycle or interfaces. Products can be physical, digital or mixed, standalone or embedded within another identified system. This perspective often highlights requirements, architecture, verification and configuration. It does not denote a particular commercial ownership model or imply that every supported outcome is embodied in the product alone.

<a id="axis-04--411-standaloneembedded-product"></a>

###### 4.1.1 Standalone/embedded product

**Definition.** An identifiable delivered artifact operates on its own or as an embedded constituent of another system.

A standalone pump has specified interfaces and operating conditions; a propulsion subsystem is recognizable as a product even when embedded in an aircraft. Determine what is delivered, its boundary, intended use and configuration. “Standalone” and “embedded” describe different integration contexts under the same existing code, not necessarily operational independence of the constituent. An embedded component may be unusable outside its host and is not by that fact an independent system of systems.

<a id="axis-04--412-software-intensive-product"></a>

###### 4.1.2 Software-intensive product

**Definition.** A delivered product depends substantially on software for its specified behavior or capability.

An avionics software release, database engine or mobile platform contains executable behavior and versioned interfaces crucial to intended use. Physical devices and embedded circuitry may also be constituents, and a delivered software product still requires deployment and support. Specify the release/configuration, software roles, interface and operating environment. Do not apply this label solely because a physical product contains a minor program; explain why software is constitutionally significant for the product context.

<a id="axis-04--413-integrated-product-platform"></a>

###### 4.1.3 Integrated product platform

**Definition.** An integrated platform combines constituent products or subsystems into a delivered capability baseline.

An aircraft integrates propulsion, structures, sensing, avionics and other subsystems; an industrial robot line may integrate machines and controls into a configured platform. Integration requires compatible interfaces and a verified overall arrangement. Identify system boundary, constituent products, configuration and integration responsibility. Many parts or vendors do not establish SoS status: if constituents lack meaningful independence and the platform is designed and managed as an integrated artifact, the product context remains appropriate.

<a id="axis-04--42-service-system-context"></a>

##### 4.2 Service-system context

A service-system context emphasizes ongoing or event-specific delivery of an outcome to a beneficiary rather than the artifact alone. The arrangement can include people, resources, technologies, information, obligations and procedures. One product may enable several services, and a service may continue through replacement of constituent products. Establish service recipients, delivery conditions and responsibility before classifying its delivery pattern or resource intensity.

<a id="axis-04--421-transactional-service"></a>

###### 4.2.1 Transactional service

**Definition.** Delivers discrete transactions or identifiable request–completion outcomes to service users.

Payments, licensing, and ticketing often operate through a request, processing or authorization, and a completion or rejection outcome. A transaction may have a significant duration and involve multiple actors. Name the interaction unit, service obligation, required information and completion/acceptance criteria. “Transactional” concerns the delivery model, not a claim that there is no ongoing infrastructure or relationship. A service can be continuously available while each request is transactional.

<a id="axis-04--422-continuous-operational-service"></a>

###### 4.2.2 Continuous operational service

**Definition.** Delivers or makes available an ongoing operational capability under specified service conditions.

Electric utilities, municipal water provision and cloud hosting offer capabilities over time; uninterrupted actual supply may be a target but is not guaranteed by the label. Define beneficiary, service level, delivery interval, demand and maintenance obligations, and criteria for outage or degradation. Internal activities may be discrete and user transactions may coexist with continuous availability. Distinguish the service's continuity objective from the mathematical claim that all modeled state variables are continuous.

<a id="axis-04--423-human-intensive-service"></a>

###### 4.2.3 Human-intensive service

**Definition.** Human effort, expertise, interaction or judgment is a salient constituent of service delivery.

Education, clinical care and emergency response may depend on human decision, communication and adaptation as well as technology. The label concerns the actual contribution of human activities, not merely a workforce count or number of beneficiaries. Identify essential roles, interfaces, service needs and discretion or authority. A highly automated service may still be sociotechnical but not human-intensive for a particular user interaction; explain what depends on human participation.

<a id="axis-04--43-enterprise-system-context"></a>

##### 4.3 Enterprise-system context

An enterprise context emphasizes organized pursuit of objectives through resources, functions, authority and coordination. Enterprises may be single organizations, extended collaborative arrangements or institutional sectors. Their objectives and governance may be plural or contested; they are not synonymous with buildings, technical platforms or one service. Specify legal or organizational boundary, decision scope and stakeholders when treating an enterprise as the SoI.

<a id="axis-04--431-single-organization-enterprise"></a>

###### 4.3.1 Single-organization enterprise

**Definition.** An identified organization is the principal unit whose capabilities, decisions or operations are under examination.

A firm, hospital authority or government department can be studied as an enterprise deploying resources toward multiple objectives. Its teams, assets and workflows may change while its organizational identity persists. Identify the organization, responsibilities, decision scope, objectives and relationship to other entities. One-organization enterprise context does not imply that decision authority is centralized or that every external supplier is part of its organization.

<a id="axis-04--432-extended-enterprise"></a>

###### 4.3.2 Extended enterprise

**Definition.** A cross-organizational enterprise arrangement coordinates capabilities, resources or processes under shared activities or agreements.

A supply chain, alliance or multi-partner research program can accomplish outcomes that require distinct participating organizations. Define membership, joint objectives or activities, contracts and coordination boundaries. Individual partners may retain separate ownership and governance. Extended enterprise describes the coordinated enterprise perspective; independently managed partners may also justify SoS context with appropriate evidence. A list of vendors or unrelated organizations is not itself an organized extended enterprise.

<a id="axis-04--433-institutionalsectoral-enterprise"></a>

###### 4.3.3 Institutional/sectoral enterprise

**Definition.** A sector or institutional field is treated as the unit for analysis or intervention where strategy, policy and capabilities interact.

A regional healthcare sector or industrial ecosystem can be examined through its institutions, participants, regulations, resource allocation and policy objectives. These need not constitute a single legal enterprise or shared authority. State the sector boundary, actors, relevant outcomes and coordination mechanisms or contested goals. Broad scope does not imply a coherent centrally directed strategy; use the descriptor for the declared sector-level inquiry, not a claim that all members share one purpose.

<a id="axis-04--44-system-of-systems-sos-context"></a>

##### 4.4 System-of-systems (SoS) context

A system of systems is an arrangement of constituent systems with meaningful operational independence (they can perform at least useful activities outside the joint configuration) and managerial independence (their own lifecycle or management decisions remain significant), participating in a larger capability. The subtypes characterize the coordination and governance of that joint arrangement. Size, complexity, networking, geographic distribution or numerous subsystems are insufficient alone. Record the authority relations, separate constituent objectives and evidence of independence; constituent independence can change by context.

<a id="axis-04--441-directed-sos"></a>

###### 4.4.1 Directed SoS

**Definition.** Independently significant constituent systems are coordinated toward a common purpose under an effective directing authority.

In a directed regional emergency coordination arrangement, separately operational agencies or systems may be tasked and coordinated by a defined command authority for a joint purpose, while retaining their own organizational or lifecycle significance outside that scope. State the directing authority, its rights and the constituent independence that remains. A tightly centralized integrated artifact with dependent modules is not a directed SoS merely because it has a controller; directed SoS still requires qualifying constituents.

<a id="axis-04--442-acknowledged-sos"></a>

###### 4.4.2 Acknowledged SoS

**Definition.** Constituent systems coordinate around acknowledged shared objectives while retaining separate ownership or operational responsibility.

A cross-utility interoperability program may have a recognized joint coordination function and shared objectives, while participating utilities retain their own local operation and lifecycle decisions. The joint manager may negotiate or secure cooperation rather than direct every constituent unilaterally. Record acknowledged objectives, coordination, applicable authority and actual governance rights. Distinguish this from directed arrangements with effective overarching direction, and from voluntary collaboration with no recognized overarching management role.

<a id="axis-04--443-collaborative-sos"></a>

###### 4.4.3 Collaborative SoS

**Definition.** Independently significant systems voluntarily coordinate for shared capabilities without dominant overarching operational authority.

Interoperating independent observatories may agree to share data and observation schedules, retaining autonomy over their assets and operations. The joint capability arises through agreements, protocols, or mutually accepted practices rather than unilateral direction. Identify participants, negotiated objectives, obligations and the actual mechanisms that sustain coordination. A formal agreement does not automatically imply central command, and isolated voluntary activity with no shared interaction is not a collaborating SoS.

<a id="axis-04--444-virtual-sos"></a>

###### 4.4.4 Virtual SoS

**Definition.** A larger pattern or capability emerges from interacting independent systems without central management or necessarily agreed collective objectives.

Independently managed Internet systems can interact using standards and local incentives to create a larger ecology of services; the whole may lack a single operational manager or shared mission. Identify constituent independence, interactions, emergent capability and evidence concerning absence or limits of overarching control. Virtual does not mean simulated, purely digital or imaginary. The classification should not obscure localized central authorities or coordinated arrangements within the larger scope.

<a id="axis-04--45-other-positions-relative-to-the-soi"></a>

##### 4.5 Other positions relative to the SoI

This facet characterizes the role of a system relative to a declared system of interest. The same referent can be the SoI of one inquiry, a constituent of another and an external or enabling system in a third. Role assignments therefore need the related SoI, valid time and interpretation. An inapplicable context is an epistemic/applicability outcome rather than a physical type.

<a id="axis-04--451-constituentsubsystem"></a>

###### 4.5.1 Constituent/subsystem

**Definition.** An identified system or subsystem belongs to a broader specified system under an explicit membership or part relation.

A flight-control subsystem is integrated into an aircraft; a department can be a constituent of an organizational system. Say what whole is being studied, how the constituent belongs to it, and what interfaces or capability allocations define that role. Constituent and subsystem may differ when independent systems participate without tightly integrated part-whole relations. Being a constituent does not establish separate operation, ownership or SoS status.

<a id="axis-04--452-enablingsupport-system"></a>

###### 4.5.2 Enabling/support system

**Definition.** A system supports the realization, operation, maintenance, training, logistics, design or testing of a named SoI.

A test facility helps verify a product; a maintenance service sustains an operating railway; a training platform develops operator capability. Such a system may lie inside or outside the SoI boundary depending on the inquiry. Identify the support relationship, lifecycle phase, responsible parties and dependency. “Enabling” describes a contribution to another system, not necessarily direct execution of its primary mission or ownership by the same organization.

<a id="axis-04--453-external-interacting-system"></a>

###### 4.5.3 External interacting system

**Definition.** A system outside the declared SoI boundary interacts with it through resources, signals, information or other dependencies.

An external power grid supplies electricity to a factory, an insurer or regulator exchanges relevant information or decisions with a healthcare service. Specify interface, direction, operand, contractual/physical relationships and boundary rationale. External does not mean irrelevant, uncontrollable or unowned; a broader scope may include the entity internally. An enabling system can be external as well, because location relative to the boundary and service contribution are independent aspects.

<a id="axis-04--454-not-applicablenot-yet-assigned"></a>

###### 4.5.4 Not applicable/not yet assigned

**Definition.** Legacy status bridge for an unassigned engineering context or relative role: distinguish inapplicability, unresolved claims and unassessed scope; this is not a system kind.

A natural watershed studied for hydrologic processes may have no pertinent product, service, enterprise or SoS context. In another inquiry, the analyst may know a complex technical arrangement exists but lack evidence to choose context. The first is an applicability judgment; the second an evidence state, not proof that no context applies. Record those conditions separately in accordance with Rule 8, and do not use this compound code as an ontological category or as a default forced label.

<a id="axis-04--classification-guidance"></a>

##### Classification guidance

Name the SoI and viewpoint first: a cloud platform can be a software-intensive product (4.1.2) from a deployment perspective, continuous operational service (4.2.2) from a customer perspective, and an enabling or external system (4.5.2/4.5.3) for another service. For SoS claims, demonstrate meaningful operational and managerial independence and characterize actual authority; collaborative, acknowledged, directed and virtual patterns should be scoped to governance state and time. The 4.5.4 distinction is retained for compatibility but is a candidate semantic refinement.

<a id="axis-04--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Engineering context as a scoped label set](#axis-04--engineering-context-as-a-scoped-label-set) · [Operational and managerial independence](#axis-04--operational-and-managerial-independence) · [Context-specific capability dependency](#axis-04--context-specific-capability-dependency)

<a id="axis-04--engineering-context-as-a-scoped-label-set"></a>

##### Engineering context as a scoped label set

**Intuition.** The same arrangement can be a purchased product, part of an ongoing service, and an element of an enterprise; the correct description depends on the question and boundary.

Represent context assignment as a multi-valued, viewpoint-dependent mapping:

<a id="axis-04--axis-04-formula-01"></a>

$$
\Gamma(S,q,t)\subseteq\{\text{product},\text{service},\text{enterprise},\text{SoS}\},
$$

where $q$ states the inquiry and stakeholder perspective. This avoids falsely asserting that the classes are mutually exclusive or that an ecosystem necessarily belongs to one engineered context.

**How to read it.** $S$ is the system under study, $q$ the inquiry or perspective, and $t$ the effective time. $\Gamma$ (gamma) maps that combination to a set of supported context labels. The subset sign says any combination of the four labels is possible in the vocabulary, subject to their definitions. It does not assign one exclusive label or a probability.

**Illustration.** At a given date, an integrated ticketing platform may be described as a product when assessing a vendor deliverable and as an enabling part of a service when assessing passenger journeys. The transport operator may be studied as an enterprise under another boundary. If an analyst claims several context labels of the same referent, record the supporting viewpoint for each.

**Use and limits.** A classification mapping organizes evidence for scoped assertions; it does not imply every system belongs to an engineered context. An empty assignment should be distinguished from “not applicable,” unknown or unassessed according to the assertion contract.

<a id="axis-04--operational-and-managerial-independence"></a>

##### Operational and managerial independence

**Intuition.** A subsystem that could perform a useful task alone is not necessarily free to make its own budget, operational or lifecycle decisions. These two kinds of independence are separate tests when evaluating a system-of-systems claim.

For candidate SoS $S$ with constituents $C(S)$, record operational and managerial independence as evidence-backed predicates:

<a id="axis-04--axis-04-formula-02"></a>

$$
I_{\mathrm{op}}(c\mid q),\quad I_{\mathrm{mgmt}}(c\mid q),\qquad c\in C(S).
$$

These are **assessment claims**, not universally standardized Boolean tests. Operational independence should consider whether useful functionality continues outside the joint mission; managerial independence should consider authority, budget, ownership, and lifecycle decisions. One cannot derive SoS status from a high graph-node count.

**How to read it.** $C(S)$ is the set of candidate constituent systems of $S$; $c$ is one such constituent. $I_{\mathrm{op}}(c\mid q)$ and $I_{\mathrm{mgmt}}(c\mid q)$ describe assessed operational and managerial independence respectively in the context of inquiry $q$. The bar here marks scope, not probability. A predicate is a statement about a property; these assessments might be supported, contradicted, partial or unknown rather than forced into a numerical score.

**Illustration.** Two public transport operators each run useful local routes outside a joint fare-coordination arrangement and each controls its budget and fleet renewal. This is evidence for both kinds of independence. By contrast, an internal dispatch module may run diagnostics alone but have no independent management authority.

**Use and limits.** Record the relevant functionality outside the joint mission and the actual authority to make decisions; document interoperation and coordination as well. Neither technical autonomy, physical separation nor mere size is sufficient evidence for a SoS.

<a id="axis-04--context-specific-capability-dependency"></a>

##### Context-specific capability dependency

**Intuition.** A joint capability may rely on different external services in different conditions. A useful dependency record says exactly what capability depends on what service and in which context.

Define a typed capability-dependency relation for cross-boundary delivery:

<a id="axis-04--axis-04-formula-03"></a>

$$
D\subseteq\mathcal{C}\times\mathcal{S}\times\mathcal{K},
$$

where $(c,s,k)\in D$ means capability $c$ depends on constituent or service $s$ under context $k$. The relation alone does not specify causal strength, contractual authority, or propagation of failure. Those require additional predicates and evidence as discussed in [Section 19](#chapter-19).

**How to read it.** $\mathcal C$ collects capabilities, $\mathcal S$ constituents or services, and $\mathcal K$ contexts. The multiplication signs denote a Cartesian product: the set of all possible ordered triples, not arithmetic. $D$ selects those triples that represent recognized dependencies. The order distinguishes the dependent capability from the supporting constituent and the context.

**Illustration.** Include the triple (night operations, runway lighting, nighttime) when the capability depends on that lighting in darkness. A daytime capability may have a different dependency set. A second triple may indicate a backup power service under an outage scenario.

**Use and limits.** This relation helps trace evidence, interface responsibility and candidate failure pathways. It does not alone specify whether dependencies are necessary or sufficient, redundant, substitutable or strongly coupled; define those distinctions and test mechanisms separately (see [Axis 7](#axis-07)).

<a id="axis-04--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

![An integrated system with internal subsystems versus a system of systems with independently managed constituents.](../img/axes/06-scale-and-sos.png)

*Figure 6. Recursion and system-of-systems membership are not equivalent: SoS designation requires evidence of constituent independence and coordination.*

**Critical SoS distinction.** A large integrated aircraft is not automatically a system of systems. A genuine SoS typically contains systems that possess meaningful **operational and managerial independence**; geographical distribution and emergence often occur but are not sufficient by themselves \[[R4](#chapter-23--r4)\].

**Analytical implications.** Product systems emphasize technical architecture and integration; services emphasize operations and customer outcomes; enterprises emphasize organization, governance, and adaptation; SoS emphasize interoperability, independently managed constituents, incentives, and evolutionary coordination.

The four engineered-system contexts answer different questions. A **product** is an integrated solution delivered or operated as an artifact; a **service** is an ongoing arrangement that produces outcomes for beneficiaries; an **enterprise** is an organized actor or network of actors capable of pursuing purposes; and a **system of systems** is an arrangement of constituent systems whose independence matters to collective behavior. The same infrastructure may participate in all four contexts, with different system boundaries and responsible actors.

A particularly important test concerns **operational versus managerial independence**. A system can be technically capable of operating on its own yet have no independent owner or decision authority. Conversely, separately owned organizations can be constrained by an integrated platform. SoS analysis typically requires evidence that constituent systems have meaningful independent operation and management, rather than relying on size, geography, or component count alone. SoS labels such as directed, acknowledged, collaborative, and virtual characterize forms of coordination, not progressively larger scales.

The **system-of-interest role** is another distinct relationship: an element can be the SoI for a maintenance study and an enabling system for another mission. For example, a hospital information system is a product from a vendor's perspective, an enabling subsystem of clinical service delivery, and part of an enterprise transformation program. These labels must be associated with the *viewpoint and question* that justify them.

<a id="axis-04--worked-classification"></a>

<a id="axis-04--worked-classifications"></a>

#### Worked classifications

**Worked classification.** In airport operations, aircraft and navigation equipment are products; passenger transport is a service; airlines, airport operators, and regulators are enterprises; and national air-traffic coordination can be examined as an SoS when operationally and managerially independent constituents interoperate. Which entity is “the system” depends on whether the inquiry addresses flight safety, passenger experience, organizational strategy, or airspace throughput.

<a id="axis-04--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| Every natural system must be a product, service, enterprise or SoS. | The engineering-context lenses may be inapplicable; do not force an assignment. |
| A very large integrated system is necessarily a system of systems. | SoS requires qualified operational and managerial independence and collective capability; size and nesting are insufficient. |
| Federated governance is synonymous with acknowledged SoS. | Federation describes specified allocation and retained authority; SoS coordination requires separate evidence of independence and relationship. |

<a id="axis-04--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** SoI name and boundary, stakeholder viewpoint, lifecycle role, overlapping context tags, constituent independence evidence, governance arrangement, and relevant external/enabling systems.

<a id="axis-04--references"></a>

#### References

References: \[[R2](#chapter-23--r2), [R3](#chapter-23--r3), [R4](#chapter-23--r4), [R9](#chapter-23--r9)\].

---

<a id="axis-05"></a>

### Axis 5. Scale, aggregation, and level of resolution


[Facet contracts](#appendix-facet-contracts--axis-5) · [Cross-axis review](#appendix-cross-axis-review--axis-5) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *At what level of organization, extent, and timescale is the system being considered?*

**On this page**

- [Conceptual introduction](#axis-05--conceptual-introduction)
- [Scope and distinctions](#axis-05--scope-and-distinctions)
- [Classification hierarchy](#axis-05--classification-hierarchy)
- [Mathematical foundations](#axis-05--mathematical-foundations)
- [Analytical implications and related axes](#axis-05--analytical-implications-and-related-axes)
- [Worked classifications](#axis-05--worked-classifications)
- [Common misconceptions](#axis-05--common-misconceptions)
- [Minimum classification record](#axis-05--minimum-classification-record)
- [References](#axis-05--references)

**Classification facets:** [5.1 Structural/organizational aggregation](#axis-05--51-structuralorganizational-aggregation) · [5.2 Spatial extent](#axis-05--52-spatial-extent) · [5.3 Temporal scale](#axis-05--53-temporal-scale) · [5.4 Multiplicity and density](#axis-05--54-multiplicity-and-density)

<a id="axis-05--conceptual-introduction"></a>

#### Conceptual introduction

“Scale” is not a single ladder. At minimum distinguish **structural aggregation**, **spatial extent**, **temporal horizon**, and **population/network scale**. A small physical device can be deeply complex; a geographically large system can be centrally managed and behaviorally simple under some questions.

Scale answers several questions rather than placing systems on a single ladder from small to large. A cell, an organism and a region can each be regarded as a whole at different levels of decomposition and may occupy very different spatial areas, timescales and populations. An individual pump can be analyzed as a system of interacting mechanical and electrical components, as a subsystem within a station, or as one of many devices aggregated in a regional service.

Resolution is the amount of detail retained in the description. Aggregation combines finer constituents, variables or relationships into coarser ones, such as replacing records for individual customers by average monthly demand. The simplification may capture a total well while hiding peak demand, bottlenecks or local failures. Hence the appropriate scale is the scale needed to answer the inquiry with adequate accuracy; scale influences but does not determine complexity or controllability.

<a id="axis-05--scope-and-distinctions"></a>

#### Scope and distinctions

Structural/organizational aggregation, geographic extent, temporal horizon and multiplicity require distinct qualifiers. Count of nodes is not density of edges; a structurally small system may have highly interconnected parts. Coarse-graining or aggregating a representation does not physically combine its referents. Relate level and boundary selection to [Axis 4](#axis-04), [Axis 6](#axis-06) and [Axis 8](#axis-08); see [Axis 9](#axis-09) for cross-scale behavioral complexity.

**Cross-axis consistency.** Record actual spatial extent, reference level, process timescale, study horizon, counts and density convention separately. Density is a quantitative property rather than an explicit Level 3 category here. A complex graph does not measure physical area, and multiscale structure does not automatically establish cross-scale behavioral complexity (9.1.4), hierarchy of command (10.1.4), or engineering SoS (4.4). See the [facet contracts for Axis 5](#appendix-facet-contracts--axis-5) and [cross-axis comparisons](#appendix-cross-axis-review--axis-5).

<a id="axis-05--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Scale and aggregation**

<a id="axis-05--51-structuralorganizational-aggregation"></a>

##### 5.1 Structural/organizational aggregation

Structural or organizational aggregation identifies what is treated as an element and what is treated as a whole relative to a stated system boundary and decomposition. Each element could itself be a system under another inquiry. A decomposition may concern physical parts, functional modules or organizational membership; distinguish these relations rather than treating hierarchy as automatic ontological subclasshood. A high level of aggregation does not itself establish independently managed constituents.

<a id="axis-05--511-part-or-element"></a>

###### 5.1.1 Part or element

**Definition.** An entity is treated as an individual part, constituent or elemental unit at the selected level of analysis.

A circuit analysis may represent a resistor by a resistance value; a workflow analysis may represent an individual worker through a defined role; a tissue model may track individual cells. An elemental abstraction ignores internal details unless they affect the inquiry. Identify the parent scope, chosen granularity, kind of relation and omitted internal mechanisms. Element does not mean indivisible in reality, or that a person has the same ontology as a physical part.

<a id="axis-05--512-assemblymodulesubsystem"></a>

###### 5.1.2 Assembly/module/subsystem

**Definition.** A grouping of constituents is treated as an assembly, module or subsystem within a broader defined arrangement.

A flight-control module groups sensing, computation and interfaces; an organ contains interacting tissues; a project team coordinates activities within an organization. A grouping may be based on structure, function or responsibility. State the parent, internal constituent roles, interface and grouping criterion. An assembly need not be replaceable like a deliberately modular design; a subsystem can be studied as a system in its own right and need not possess independent management.

<a id="axis-05--513-integrated-system"></a>

###### 5.1.3 Integrated system

**Definition.** A specified collection of interacting constituents is analyzed as an integrated system with whole-level behavior.

An aircraft, organism or operating business unit can be examined through a coordinated whole with distinct relationships and capabilities. Integration is relative to the chosen scope and does not imply a rigid physical enclosure or uniform central control. Record the internal and external boundaries, organizing relationships, relevant whole-level behavior and interface dependencies. Independent constituent system status is a separate assessment; integrated system is not a claim that it is at the highest possible level.

<a id="axis-05--514-system-of-systemsecosystem"></a>

###### 5.1.4 System of systems/ecosystem

**Definition.** A higher-level arrangement comprises interacting constituent systems (which may form an ecosystem); this alone does not establish engineering SoS status, which requires evidence of operational and managerial independence under 4.4.

Regional infrastructures, market networks and ecological communities can have whole-level interactions among constituent organizations, services or populations. Distinguish an ecological or broader multi-system aggregate from an engineering SoS, which requires evidence of operational and managerial independence under Axis 4. Record the participating systems and relation types, coordination or interaction mechanism, and chosen scale. Mere large size, geography or number of subsystems is insufficient for SoS classification.

<a id="axis-05--52-spatial-extent"></a>

##### 5.2 Spatial extent

Spatial extent identifies the physical domain or distribution of relevant phenomena, as measured by distance, area, volume, geographic coverage or spatial resolution. The category thresholds are relative to the inquiry: a room is local in a regional analysis but large compared to a nanoscale investigation. Logical networks and remotely distributed services can have a different physical extent than their functional scope. Name the region, units and inclusion rule.

<a id="axis-05--521-microlocal"></a>

###### 5.2.1 Micro/local

**Definition.** Spatial inquiry concerns a microscopic or comparatively local region at the stated reference scale.

A molecular motor is microscopic; a sensor cluster within a room is local relative to a campus monitoring system. These are different absolute sizes under a relative grouping. Identify length, area or domain and the comparison scale; specify whether the measurements or model resolve local features or only aggregates. A local event may create regional effects; local spatial extent does not imply weak environmental coupling or small complexity.

<a id="axis-05--522-facilitycommunityregional"></a>

###### 5.2.2 Facility/community/regional

**Definition.** Spatial inquiry concerns a facility, community or region whose coverage matters to the analysis.

A factory encompasses multiple production areas; a municipal network serves neighborhoods and crosses facility boundaries. Name the actual geographic or facility extent, population served and granularity. Community may refer to a spatial or social scope; make the intended sense explicit. This broad descriptor is not an assertion that all facilities and regions have similar dimensions, or that every asset inside the area belongs to the system.

<a id="axis-05--523-nationalglobalplanetary"></a>

###### 5.2.3 National/global/planetary

**Definition.** Spatial inquiry spans national, global or planetary extents relative to the stated system and scale.

A global logistics network crosses countries; a climate model may cover the planet. A distributed service can operate nationally despite having only a small number of physical sites. Record the geographic coverage, exclusions, spatial resolution, and whether extent describes the assets, participants, impacts or modeled domain. National, global and planetary are distinct ranges; the compound label is a broad grouping, not a precise scale or proof of worldwide integration.

<a id="axis-05--53-temporal-scale"></a>

##### 5.3 Temporal scale

Temporal scale concerns the characteristic duration of processes, the observation or planning horizon, and measurement/update intervals. These are not the same: a ten-year monitoring program may sample millisecond phenomena. What counts as fast is relative to slower mechanisms and the required response. Identify the duration and units rather than interpreting these examples as fixed thresholds.

<a id="axis-05--531-fasttransient"></a>

###### 5.3.1 Fast/transient

**Definition.** Emphasizes short-duration or rapid changes and transient behavior relative to the processes under study.

Flight stabilization may need millisecond-to-second responses, while a river flood's rapid onset may occur over hours relative to seasonal change. A transient is a changing response to a condition or disturbance, not necessarily an instability. Define the event/process duration, sampling interval, relevant fastest mechanism and acceptable approximation. A transient analysis can occur within a system with a long operational life, and not every fast process is a transient.

<a id="axis-05--532-operational"></a>

###### 5.3.2 Operational

**Definition.** Emphasizes the time horizon of delivery, scheduling, replenishment, service operation or routine management.

Warehouse restocking may operate over days or weeks, service queues over minutes, and seasonal resource operations over months. Identify the decision cadence, throughput or state variable, and operational window rather than applying a universal duration. The inquiry may aggregate fast events while tracking slower operational states. An operational timescale does not imply stable state, stationary statistics, or a lack of strategic decisions.

<a id="axis-05--533-strategicevolutionary"></a>

###### 5.3.3 Strategic/evolutionary

**Definition.** Emphasizes long-horizon strategic, evolutionary, institutional or lifecycle changes relative to routine operation.

Infrastructure investment can affect capacities over years; ecological and institutional evolution can span generations. Record the decision or process horizon, persistence of mechanisms, uncertainty and relevant interaction with shorter scales. A long-range inquiry may require scenarios rather than a precise trajectory. Do not infer evolutionary selection merely from duration, or confuse long horizon with a formal lifecycle position (Axis 11).

<a id="axis-05--54-multiplicity-and-density"></a>

##### 5.4 Multiplicity and density

Multiplicity concerns the number and variety of constituents or agents at the selected resolution; density concerns how concentrated they or their links are relative to a defined area, volume, or possible connections. A large sparse network may have many agents but low link density. Nesting is another distinction: significant mechanisms may span nested levels independently of population size. The existing descriptors group these related aspects; state separately what is counted, how links or concentration are defined and which scale relations matter.

<a id="axis-05--541-few-componentsagents"></a>

###### 5.4.1 Few components/agents

**Definition.** A relatively small, bounded constituent or agent population can be described individually at the chosen resolution.

An appliance has a manageable set of components for a particular interface study; a small coordination team can be modeled through named roles and relationships. State the counting unit, inclusion rule and reason individual description is appropriate. Few components do not imply few possible states, simple interactions, or low connection density. The same artifact may contain many lower-level components if represented at a finer scale.

<a id="axis-05--542-large-population"></a>

###### 5.4.2 Large population

**Definition.** The inquiry involves a comparatively numerous population of constituent units or agents, whose heterogeneity or distribution may matter.

A city contains many households, and an ecological study may include numerous interacting organisms. Aggregated statistics, sampling or agent-based descriptions can support analysis, but averages may hide important variability or rare cases. Specify population size, units, sampling, heterogeneity and actual links or spatial density separately. There is no universal threshold for a “large” system, and large multiplicity does not establish tight coupling or complexity.

<a id="axis-05--543-multi-scalenested"></a>

###### 5.4.3 Multi-scale/nested

**Definition.** Relevant mechanisms occur at multiple nested or interacting structural, spatial or temporal scales.

Organ-level physiology depends on cellular processes and contributes to organism-level behavior; a power service connects rapid equipment dynamics to daily demand and long-term infrastructure planning. Describe levels, aggregation or observation mappings and how cross-level interactions influence outcomes. A hierarchy of names alone does not establish multiscale coupling. Retain fine-scale mechanisms where coarse-graining would erase interactions needed for the decision.

<a id="axis-05--classification-guidance"></a>

##### Classification guidance

Use numeric extent, time units and counts when available, with the chosen resolution and comparison basis. For a municipal network, component-level valve response, neighborhood service over days and regional investment over decades are distinct inquiries. A regional large population can be modeled at a coarse-grained level with nested local mechanisms; density and structural complexity remain independently qualified. The formulas below characterize aggregation and timescale relations for appropriate models, not universal thresholds for assigning labels.

<a id="axis-05--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Mapping fine to coarse state](#axis-05--mapping-fine-to-coarse-state) · [Whether aggregated dynamics close](#axis-05--whether-aggregated-dynamics-close) · [Fast and slow timescales](#axis-05--fast-and-slow-timescales) · [Spatial and temporal aggregation of observations](#axis-05--spatial-and-temporal-aggregation-of-observations)

<a id="axis-05--mapping-fine-to-coarse-state"></a>

##### Mapping fine to coarse state

**Intuition.** A useful description of a large system often combines many local measurements into a smaller number of quantities. The simplification is a deliberate modeling choice, not a change to the actual system.

A formal aggregation operator maps fine-scale state $x\in\mathbb{R}^n$ to coarse state $X\in\mathbb{R}^m$:

<a id="axis-05--axis-05-formula-01"></a>

$$
X=Hx,\qquad m<n,
$$

where $H$ might sum inventory across facilities or average temperature over cells.

**How to read it.** $x$ is a vector (ordered list) of $n$ fine-scale states and $X$ a list of $m$ aggregate states, with fewer aggregate variables than fine ones. The notation $\mathbb R^n$ means $n$ real-valued quantities. $H$ is an $m$-by-$n$ matrix of weights; multiplying it by $x$ forms weighted sums of the fine states.

**Illustration.** Three warehouses hold 10, 20 and 30 units. Let $x=(10,20,30)$ and $H=(1,1,1)$. The aggregate inventory is $X=60$ units; using weights $(1/3,1/3,1/3)$ gives mean inventory 20 instead. These answer different questions. The total cannot uniquely reveal which warehouse holds what.

**Use and limits.** This is a linear aggregation model. Meaningful quantities, units, and weights must be justified; some mappings are nonlinear. Aggregation can discard distribution, location and timing information, which matters for the next expression.

<a id="axis-05--whether-aggregated-dynamics-close"></a>

##### Whether aggregated dynamics close

**Intuition.** A total can be easy to calculate but hard to predict on its own. To make a usable coarse model, ask whether systems with the same aggregate state tend to change in the same aggregate way.

An adequate reduced dynamical model $\dot X=F(X,u)$ requires, at minimum, that evolution of the aggregated state be approximately expressible without inaccessible fine-scale detail:

<a id="axis-05--axis-05-formula-02"></a>

$$
Hf(x,u)\approx F(Hx,u)
$$

for the operating region and accuracy tolerance that matter. If distinct microstates with identical $Hx$ lead to radically different $Hf(x,u)$, that aggregated representation does not close and may need additional states or memory terms.

**How to read it.** In a continuous model $\dot x=f(x,u)$, $f$ is the fine-scale rate of change given state and input $u$. $Hf(x,u)$ combines those rates, while $F(Hx,u)$ predicts the aggregate rate directly from the coarse state and input. The approximate equality means the two routes should agree within a justified tolerance. For constant linear $H$, differentiating $X=Hx$ gives $\dot X=H\dot x$.

**Illustration.** Consider two buildings with 20 units of stored energy in total. If the first loses 10% per hour and the second 1% per hour, state $(20,0)$ initially loses 2 units/hour while $(0,20)$ loses 0.2. Equal totals lead to different changes. A total-only model cannot represent both accurately under the same inputs.

**Use and limits.** This is a closure test for a reduced model, not an automatic consequence of aggregation. Test prediction error across relevant microstates and perturbations, retain additional states or history if necessary, and specify the tolerance in relation to the decision.

<a id="axis-05--fast-and-slow-timescales"></a>

##### Fast and slow timescales

**Intuition.** Some processes settle rapidly compared with others. If the fast process settles predictably, analysts may approximate it as near equilibrium while investigating the slow process.

For interacting fast and slow processes, singular perturbation notation can clarify timescale separation:

<a id="axis-05--axis-05-formula-03"></a>

$$
\varepsilon\dot{x}_{f}=f(x_f,x_s,u),\qquad
\dot{x}_{s}=g(x_f,x_s,u),\qquad 0<\varepsilon\ll 1.
$$

Only under suitable stability and regularity conditions can the fast subsystem be approximated by a quasi-steady relation $f(x_f,x_s,u)=0$. “Fast” and “slow” refer to **characteristic process times**, not universal clock intervals.

**How to read it.** $x_f$ and $x_s$ describe fast and slow state variables; dots denote rates of change. The functions $f$ and $g$ determine those rates given the two states and inputs $u$. After consistent nondimensionalization, $\varepsilon$ is a small positive time-scale ratio. Dividing the first relation by $\varepsilon$ magnifies the fast rate relative to its scaled right-hand side; $\ll$ means “much smaller than,” not a universal numeric threshold.

**Illustration.** For a simplified local model, suppose $\varepsilon=0.01$ and $f=x_s-x_f$. With $x_s$ temporarily fixed at 1 and $x_f=0$, the initial scaled fast rate is $100$, declining as $x_f$ approaches 1. The slow state might evolve on a characteristic time of 1 scaled unit rather than 0.01.

**Use and limits.** Singularity of the limit matters: simply dropping the fast derivative can miss initial transients, instability or switching. A quasi-steady approximation requires an appropriate attracting fast equilibrium and regularity over the regime of interest. Do not apply timescale tags just because one measured event is shorter.

<a id="axis-05--spatial-and-temporal-aggregation-of-observations"></a>

##### Spatial and temporal aggregation of observations

**Intuition.** A reported quantity depends on the area and interval over which it was collected. An hourly regional mean can answer a different question from a minute-by-minute measurement at a single site.

Scale-dependent observables may be defined as:

<a id="axis-05--axis-05-formula-04"></a>

$$
Y_{\ell,\tau}(t)=\mathcal{A}_{\ell,\tau}\bigl(x(\cdot,\cdot)\bigr),
$$

where $\mathcal{A}_{\ell,\tau}$ is a stated spatial–temporal averaging, sampling, or coarse-graining operator at scales $\ell$ and $\tau$. A claim of invariance across scales should be tested; it is not automatically implied by applying this notation.

**How to read it.** $x(\cdot,\cdot)$ stands for a field of fine-scale values across position and time. $\ell$ is the spatial scale and $\tau$ the temporal scale; $\mathcal A_{\ell,\tau}$ is the named operation (mean, maximum, sampling or another rule) over those scales. $Y_{\ell,\tau}(t)$ is the resulting observable associated with time $t$.

**Illustration.** At a site four equally spaced temperature readings are 20, 20, 20 and 40 degrees. Their equal-weight mean is 25 degrees, while their maximum is 40. Averaging is useful for some energy estimates but may hide a temperature threshold crossing. A spatial average over equally sized cells has the same kind of limitation.

**Use and limits.** State window boundaries, sample coverage, weighting and units. Changes in scale or statistic can alter conclusions; comparison across scales requires an explicit correspondence and evidence that relevant variations have not been hidden.

<a id="axis-05--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

**Scale caution.** “System → subsystem → component → part” is a *decomposition convention*, not an ontological ranking of importance. Moreover, SoS status requires independence, not simply a high number of elements. Choose units, resolution, time horizon, and aggregation logic explicitly.

**Analytical implications.** Finite-element or mechanistic modeling often suits fine-scale physics; network, continuum, aggregate stock-flow, or agent-based approaches may suit larger populations. Multi-scale coupling may need co-simulation, homogenization, or hierarchy of models. Aggregation can conceal critical local effects.

Scale has at least four analytically different meanings: **extent** (distance, geography, time), **granularity** (resolution of observation and model), **aggregation** (how elements are grouped into wholes), and **multiplicity** (how many elements or agents participate). A regional grid can be physically expansive yet modeled as one equivalent generator; the same grid can be represented as thousands of buses for stability analysis or as millions of households in a demand-response model. None of these views invalidates the others; they answer different questions.

A useful distinction is **mereological decomposition** versus **population membership**. A gearbox is a structural part of a machine; a hospital is a member of a regional healthcare network but need not be a physical part owned by that network. Increasing aggregation does not by itself produce a system of systems. Likewise, “micro,” “meso,” and “macro” are always relative to the chosen process and observable. A neuron is micro for a brain-network study but macro relative to molecular mechanisms.

The central engineering risk is **aggregation error**. Summing components can remove interactions, rare local vulnerabilities, timing differences, or distributional effects that matter to the decision. A mean occupancy level can conceal overloaded wards; a total network capacity can conceal a critical bottleneck. The right resolution is the coarsest one that preserves the outcomes and failure mechanisms relevant to the inquiry.

<a id="axis-05--worked-classification"></a>

<a id="axis-05--worked-classifications"></a>

#### Worked classifications

**Worked classification.** To study wildfire effects on a water utility, one may couple hillslope runoff over minutes, reservoir storage over seasons, and infrastructure investment over decades. The precipitation model, water quality model, operations model, and capital planning model have different spatial and temporal grids. Explicit mapping operators and uncertainty propagation are needed at their interfaces.

<a id="axis-05--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A geographically larger system is necessarily more complex. | Physical extent, count, density, interaction complexity and behavior are different quantities. |
| Two aggregate states with equal totals must evolve alike. | Different fine-scale states can produce different aggregate rates; test closure of the reduced model. |
| A short sample interval means the process itself is discrete-time. | Sampling, characteristic timescale, modeling time domain and study horizon are distinct (Axis 8). |

<a id="axis-05--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** physical extent and units, horizon, sampling interval, component population, level of decomposition, aggregation operator, important unresolved mechanisms, and tests showing that the chosen resolution is decision-adequate.

<a id="axis-05--references"></a>

#### References

References: \[[R3](#chapter-23--r3), [R11](#chapter-23--r11), [R12](#chapter-23--r12)\].

<a id="axis-06"></a>

### Axis 6. Architecture, topology, and organization


[Facet contracts](#appendix-facet-contracts--axis-6) · [Cross-axis review](#appendix-cross-axis-review--axis-6) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *How are constituent elements arranged, connected, and allocated functions or responsibilities?*

**On this page**

- [Conceptual introduction](#axis-06--conceptual-introduction)
- [Scope and distinctions](#axis-06--scope-and-distinctions)
- [Classification hierarchy](#axis-06--classification-hierarchy)
- [Mathematical foundations](#axis-06--mathematical-foundations)
- [Analytical implications and related axes](#axis-06--analytical-implications-and-related-axes)
- [Worked classifications](#axis-06--worked-classifications)
- [Common misconceptions](#axis-06--common-misconceptions)
- [Minimum classification record](#axis-06--minimum-classification-record)
- [References](#axis-06--references)

**Classification facets:** [6.1 Decomposition and modularity](#axis-06--61-decomposition-and-modularity) · [6.2 Connectivity/topology](#axis-06--62-connectivitytopology) · [6.3 Functional and decision allocation](#axis-06--63-functional-and-decision-allocation) · [6.4 Interface and integration pattern](#axis-06--64-interface-and-integration-pattern)

<a id="axis-06--conceptual-introduction"></a>

#### Conceptual introduction

This axis addresses structural relationships. It includes physical geometry, logical topology, function allocation, information and authority flows, and modular boundaries. **Architecture need not coincide with physical placement**: a geographically distributed network can have centralized logical control.

Architecture describes the significant elements of a system, their organization, relationships, interfaces and allocation of functions or decision roles. Topology is a more specific notion: where adjacency or connectivity matters, topology describes which elements are connected under a chosen representation, independently of some details such as physical distance. A railway network, an organizational reporting structure and a data service can have different kinds of relationships even when their diagrams appear graphically alike.

A modular product can be physically compact; a geographically distributed digital service can be governed centrally. Architecture therefore requires stating which layer is being described (physical placement, data, computation, functional allocation, authority, or their combination). Structure influences potential paths of material, energy, information or action, but the presence of a path does not establish actual flow, causal effect or decision rights.

<a id="axis-06--scope-and-distinctions"></a>

#### Scope and distinctions

Architecture differs from the nature of constituents [Axis 2](#axis-02), the level of decomposition [Axis 5](#axis-05), interaction strength and exchange [Axis 7](#axis-07), and regulation/authority [Axis 10](#axis-10). The classifications below may overlap: a system can be layered, modular and hierarchical, and its physical network may be radial while its information network is a mesh. Specify node/edge semantics, viewpoint, direction, layer and scope.

**Cross-axis consistency.** For 6.3, name the domain: computation, data, functional allocation or decision authority. One service can execute in distributed fashion under a single authority. In 6.4 distinguish the designed integration contract (e.g., replaceability at an interface) from the observed or modeled consequence of an interruption (7.3); a loose message-based interface can be indispensable during a mission. Graph properties are not evidence of actual flow, dependence or authority without corresponding claims. See the [facet contracts for Axis 6](#appendix-facet-contracts--axis-6) and [cross-axis comparisons](#appendix-cross-axis-review--axis-6).

<a id="axis-06--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Architecture and organization**

<a id="axis-06--61-decomposition-and-modularity"></a>

##### 6.1 Decomposition and modularity

Decomposition partitions or organizes a system into significant groupings, while modularity concerns the independence of development, change, replacement or reasoning made possible by internal organization and interfaces. Layering and hierarchy are organizing arrangements, not guaranteed signs of replaceability or low coupling. Identify the relevant decomposition, what functions and dependencies are localized, and how interfaces are specified or tested.

<a id="axis-06--611-monolithicintegral"></a>

###### 6.1.1 Monolithic/integral

**Definition.** Functions are realized in an integral arrangement with substantial shared constituent mechanisms or internal dependencies.

A compact integrated machine may allocate several functions to the same tightly integrated hardware; a software process may share internal state rather than expose independently deployable modules. Such integration can reduce mass or coordination overhead, but a change may require broader redesign or retesting. Specify which functions share mechanisms, interface boundaries and effects of change. Monolithic/integral is relative to decomposition: even an integral assembly contains elements, and one physical casing does not necessarily prove monolithic software design.

<a id="axis-06--612-modular"></a>

###### 6.1.2 Modular

**Definition.** Functions or constituents are grouped into units with defined interfaces and meaningful independence for specified changes or uses.

Modular avionics can use standardized electrical and data interfaces to enable replacement of qualified units; software modules can be changed under maintained contracts. The label is about a degree of separability, not the mere presence of named boxes. Identify interfaces, allocated functions and tolerated change; demonstrate actual compatibility and independent testing or replacement where claimed. Modular systems may still be strongly coupled by shared resources, tight timing or common failure mechanisms.

<a id="axis-06--613-layeredstratified"></a>

###### 6.1.3 Layered/stratified

**Definition.** Elements or functions are arranged into distinct functional or abstraction strata with specified inter-layer relationships.

A communication stack separates lower-level transmission from higher-level messaging; an organizational or control architecture may separate strategic and operational functions. Layers can constrain how functions depend on neighboring or lower strata, enabling reasoning at different abstraction levels. State what makes each stratum distinct and what crosses it. Layered is not necessarily a parent–child physical decomposition, and cross-layer optimization, exceptions and feedback may create dependencies.

<a id="axis-06--614-hierarchicalnested"></a>

###### 6.1.4 Hierarchical/nested

**Definition.** Elements or decision responsibilities are organized through nested parent–child, containment or supervisory relationships.

A product decomposition contains assemblies and subassemblies; a reporting structure allocates supervision across organizational levels. The relationships may be physical part-of, functional decomposition or authority; they must not be conflated. Record nodes, relation type, levels and whether multiple parents or cross-links are allowed. A hierarchy need not be a strict rooted tree across all interfaces; communication and secondary dependencies may create additional networks.

<a id="axis-06--62-connectivitytopology"></a>

##### 6.2 Connectivity/topology

Connectivity describes pathways in a graph representation. A node is a chosen element; an edge is a specified relationship such as a material link, data channel or dependency. A topology label is meaningful only for that relation, direction, scope and resolution. Physical layout and logical topology can differ. The labels concern structural pathways, not measured flow, available capacity or proven fault tolerance.

<a id="axis-06--621-linearserial"></a>

###### 6.2.1 Linear/serial

**Definition.** Relevant nodes or processing stages are connected in a predominant sequence.

A simple pipeline or assembly line routes material through successive stages. A serial data process may pass results from one stage to the next. Identify sequence, flow/dependency direction and exceptions such as bypasses, parallel steps or feedback. Serial topology can create dependencies on upstream stages but bottlenecks and interruption consequences require rate, buffer and operating evidence. Do not apply the term merely because no parallel links appear in an incomplete diagram.

<a id="axis-06--622-hub-and-spokestar"></a>

###### 6.2.2 Hub-and-spoke/star

**Definition.** Peripheral nodes are linked mainly through one or more identified central exchange or coordination hubs.

A hub-and-spoke dispatch architecture routes communications through a center; a transfer network relies on a central interchange. Define the hub and relevant link types, and whether peripheral nodes can also interact directly. A central node can simplify coordination but may create concentration of dependency; availability, redundancy and capacity must be assessed separately. Topological centrality does not prove centralized legal authority or ownership.

<a id="axis-06--623-meshpeer-to-peer"></a>

###### 6.2.3 Mesh/peer-to-peer

**Definition.** Nodes have multiple alternative or peer-to-peer relationships rather than relying exclusively on a single hub.

A mesh communication network may offer several paths between nodes; peers in a data system can exchange information directly. A mesh need not be fully connected; peer-to-peer can describe the interaction role even when not every pair communicates. Record actual and permissible links, direction and path availability. Multiple paths are potential alternatives, not a guarantee of resilience if they share power, software, routing constraints or other common dependencies.

<a id="axis-06--624-treeradial"></a>

###### 6.2.4 Tree/radial

**Definition.** The specified graph has a branching, tree-like or radial connectivity pattern, without loops for the stipulated tree representation.

A radial distribution feeder branches from a source toward downstream loads; a strict rooted tree has unique paths under the corresponding undirected representation. Specify edge set, direction, actual switch configuration and what is excluded. A physical network can contain additional normally open links that change the active topology when switched. Tree-like organization at one layer does not imply a loop-free graph across all auxiliary information or control relationships.

<a id="axis-06--625-multilayermultiplex"></a>

###### 6.2.5 Multilayer/multiplex

**Definition.** Several relation-specific networks overlap or interact across a common or linked set of entities.

A transport system has physical movement corridors, communication links, and organizational authority relations; each layer is meaningful in its own terms. A multiplex graph can represent different relation types among the same nodes, while a multilayer graph can also represent layers with distinct node sets and inter-layer connections. Specify layer and edge semantics and mappings. Collapsing layers may misrepresent available paths or combine incomparable weights; overlay does not itself establish causal coupling.

<a id="axis-06--63-functional-and-decision-allocation"></a>

##### 6.3 Functional and decision allocation

Functional and decision allocation concerns where computation, activities, information, and authority are situated and how they are distributed. Centralization is always centralization *of something*. Physical placement, execution allocation, data control, and institutional decision rights can differ. Record the specified domain and scope, identify who can act or decide, and use overlapping labels when distinct allocation dimensions justify them.

<a id="axis-06--631-centralized"></a>

###### 6.3.1 Centralized

**Definition.** A specified function, decision right, data resource or processing responsibility is concentrated in a stated center.

A centrally scheduled railway may have one coordinating timetable authority while infrastructure and drivers are geographically dispersed. A data system may use a central store despite distributed user interfaces. Identify what is centralized, the center, scope and exceptions or delegated responsibilities. Centralized topology may be relevant but is not sufficient evidence of governance or functional concentration. Concentration effects on efficiency and dependency require separate assessment.

<a id="axis-06--632-decentralized"></a>

###### 6.3.2 Decentralized

**Definition.** Decision authority or operational responsibilities are allocated among several relatively independent loci with defined scopes.

Local water utilities may independently manage local asset decisions while coordinating certain regional objectives; autonomous departments may have delegated decision domains. Specify the decisions or activities allocated locally, accountability and constraints from common authority. Delegation can be conditional and partially centralized. Decentralized authority does not necessarily imply distributed execution or a mesh topology; one centrally hosted software platform may support locally made decisions.

<a id="axis-06--633-distributed"></a>

###### 6.3.3 Distributed

**Definition.** Realization of a specified function, computation or activity is spread across multiple nodes or locations.

A distributed computation executes subtasks on networked machines; a service's delivery can be geographically distributed across facilities. The distinctive claim is about allocation of work or implementation, not governance. State the function, participating nodes, coordination and evidence of distributed realization. A central authority may own or direct all nodes. Simply having multiple locations does not establish that a relevant function is distributed rather than replicated or performed at one center.

<a id="axis-06--634-federated"></a>

###### 6.3.4 Federated

**Definition.** Semi-independent domains interoperate through agreed interfaces, standards or coordination arrangements while retaining defined local authority.

Federated data repositories may remain under local management while sharing access conventions and aggregate queries; independently governed organizations may cooperate through agreements. Identify the domains, retained authority or responsibility, common standards and coordination mechanisms. Federation is stronger than arbitrary distribution because domain boundaries and compatibility agreements matter. It can include a shared coordinator without making it a unitary centrally managed system.

<a id="axis-06--64-interface-and-integration-pattern"></a>

##### 6.4 Interface and integration pattern

Integration patterns describe how constituents interact and are assembled or operated together through interfaces. They concern contract stability, synchronization, dependencies, substitutability and interoperability. Specify the interfaces and mechanisms rather than inferring integration merely from topology or the fact that two products are purchased together. Integration properties can differ from coupling outcomes under disturbances (Axis 7).

<a id="axis-06--641-tightly-integrated"></a>

###### 6.4.1 Tightly integrated

**Definition.** The interface or integration arrangement involves significant interdependencies, synchronized interaction or shared realization constraints. Such organization need not be deliberately designed. Realized perturbation dependence is assessed separately under Axis 7.

A tightly coordinated robotic assembly line may require precise timing among controllers and machines; an integrated process module may share sensors, resources or configuration state. Identify constraints, interface timing, shared dependencies and coordination requirements. Tight integration can enhance performance and coordination while complicating independent updates or fault containment. Its consequences depend on actual perturbation response and buffering, not solely on the number of interface connections.

<a id="axis-06--642-loosely-integrated"></a>

###### 6.4.2 Loosely integrated

**Definition.** Constituents interact through sufficiently stable interfaces that retain specified forms of partial operational or implementation independence.

A message-based service may accept requests through a defined contract and allow clients to continue temporarily while the provider updates independently. A modular device can rely on standard mechanical and electrical interfaces. Specify which changes or interruptions can be accommodated, compatibility constraints, buffering and evidence of independence. Loose integration does not imply absence of reliance on a critical service, and independence may only persist within a limited interval.

<a id="axis-06--643-service-orientedevent-driven"></a>

###### 6.4.3 Service-oriented/event-driven

**Definition.** Interactions are organized through published service contracts and/or event notifications with defined semantics.

A service-oriented arrangement exposes operations through interfaces; an event-driven arrangement reacts to notifications as state changes occur. These patterns may coexist but are different: a request–response service need not be asynchronous, and an event may be processed within an integral application. Identify contract or event semantics, coupling, delivery/order guarantees, and participants. Published interfaces do not inherently ensure low dependency, correct interoperability or decentralized governance.

<a id="axis-06--644-heterogeneous-interoperating"></a>

###### 6.4.4 Heterogeneous interoperating

**Definition.** Constituents with differing technologies, domains, ownership or semantics interact through mechanisms that establish relevant interoperability.

A regional health-information exchange may coordinate different record schemas, organizations and communication systems through translation and agreements. Identify which differences matter, protocol/data mappings, semantic alignment, rights, and evidence of successful interactions under intended conditions. Coexistence or physical connection alone is not interoperability; incorrect interpretation may defeat a technically successful transmission. Heterogeneous interoperability can be tightly or loosely integrated and needs explicit evaluation.

<a id="axis-06--classification-guidance"></a>

##### Classification guidance

For a regional grid-monitoring arrangement, record the physical network, data pathways, computation allocation and governance as separate structural views. A radial feeder (6.2.4), mesh information network (6.2.3), distributed measurement functions (6.3.3), centralized aggregation (6.3.1), and federated asset responsibilities (6.3.4) may coexist without contradiction. Avoid deriving authority, interaction strength or resilience from a diagram alone. The following graph and matrix representations are models of named relations, not complete descriptions of every layer.

<a id="axis-06--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Binary adjacency matrix](#axis-06--binary-adjacency-matrix) · [Network incidence and node balance](#axis-06--network-incidence-and-node-balance) · [Design structure matrix](#axis-06--design-structure-matrix) · [Graph connectivity through the Laplacian](#axis-06--graph-connectivity-through-the-laplacian)

<a id="axis-06--binary-adjacency-matrix"></a>

##### Binary adjacency matrix

**Intuition.** A network diagram can be turned into a table of which nodes connect to which. This makes the intended direction and meaning of a connection explicit for computation.

A simple adjacency representation is:

<a id="axis-06--axis-06-formula-01"></a>

$$
A_{ij}=\begin{cases}
1, & \text{if the modeled relation from node }i\text{ to }j\text{ exists},\\
0, & \text{otherwise}.
\end{cases}
$$

The binary form is only a starting point; in real analysis, interactions may need direction, weight, capacity, latency, semantics, and uncertainty.

**How to read it.** $A$ is a matrix (a grid of numbers). Entry $A_{ij}$ refers to the ordered node pair from row $i$ to column $j$. The two-case expression assigns 1 if that modeled relation exists and 0 otherwise. For a directed graph, $A_{ij}$ need not equal $A_{ji}$.

**Illustration.** For nodes A, B and C with only A sending commands to B and B sending commands to C, the A-to-B and B-to-C entries are 1; the B-to-A and A-to-C entries are 0. An indirect path from A to C need not imply a direct edge.

**Use and limits.** Useful for topology, reachability and structural comparisons within a separately defined relation layer. A 1 does not say that a flow is occurring, how much can pass or how strong a causal effect is. Unknown links should not automatically be coded as confirmed absent.

<a id="axis-06--network-incidence-and-node-balance"></a>

##### Network incidence and node balance

**Intuition.** Whereas adjacency asks which nodes connect, incidence associates each particular link with its source and destination. For a flow network this shows where a transfer removes stock and where it adds stock.

Define an incidence matrix $B\in\{-1,0,1\}^{n\times m}$ with one $-1$ at a directed edge's source and one $+1$ at its target. Then network flows $q$ contribute to node balances as:

<a id="axis-06--axis-06-formula-02"></a>

$$
\dot{x}=Bq+s,
$$

where $s$ captures boundary exchange and local generation/consumption. This form is powerful for conserved quantities but is not a valid conservation law for every governance or causal relation.

**How to read it.** $x$ is the vector of stored node quantities; $q$ contains edge rates and $s$ net local or boundary source/sink rates. $B$ has one column per modeled directed edge and rows for nodes. Each ordinary edge has a negative entry at the source and a positive entry at the target; multiplying by $q$ sums those signed rates. $\dot x$ is the resulting rate, using consistent units.

**Illustration.** Three tanks form A→B→C, carrying 5 and 2 litres/minute respectively. With no external exchanges, A loses 5, B gains $5-2=3$, and C gains 2 litres/minute. The net change is zero. A boundary input of 1 to C makes total change 1.

**Use and limits.** This is a network balance for an appropriately conserved or accounted quantity, analogous to [Axis 3](#axis-03). Capacity, constitutive flow laws and initial stocks are additional conditions; a signed incidence matrix alone cannot predict actual rates or represent all social dependencies.

<a id="axis-06--design-structure-matrix"></a>

##### Design structure matrix

**Intuition.** Architectural coupling is not always a physical connection. A design structure matrix can record which element requires another element's interface, making redesign or coordination dependencies visible.

A simple *engineering coupling inventory* uses a design structure matrix $D$:

<a id="axis-06--axis-06-formula-03"></a>

$$
D_{ij}=\begin{cases}
1,&\text{if element }i\text{ requires an interface with element }j,\\
0,&\text{otherwise.}
\end{cases}
$$

Block structure may suggest candidate modules, but a dependency matrix should record direction and interface type, and grouping should be evaluated against replacement, verification, and failure-isolation objectives.

**How to read it.** $D_{ij}$ is a row–column entry: row $i$ is the requiring element and column $j$ the element with which an interface is required. The entry is 1 if the requirement exists, 0 otherwise. This is a convention for dependency direction, which may differ from resource-flow direction in an adjacency graph.

**Illustration.** A report module needs a database interface, and the database needs an authentication interface. Record 1 in report→database and database→authentication. A database schema change may affect the report; that inference still needs the interface and change details. No reverse requirement is implied automatically.

**Use and limits.** Reordering rows and columns may reveal clusters of dependencies worth studying as modules. A binary design inventory is not a numerical coupling-strength, change-cost or reliability measure. Document the relation semantics, timing and interface specification alongside the matrix.

<a id="axis-06--graph-connectivity-through-the-laplacian"></a>

##### Graph connectivity through the Laplacian

**Intuition.** In a symmetric network, it is possible to ask whether every node can reach every other by some path. The Laplacian translates that question into a property of a matrix.

For an **undirected** nonnegative weighted connectivity graph, $L=D_{\mathrm{deg}}-W$ is its Laplacian. Its second-smallest eigenvalue $\lambda_2(L)$ is positive when the graph is connected:

<a id="axis-06--axis-06-formula-04"></a>

$$
\lambda_2(L)>0\quad\Longleftrightarrow\quad G\text{ is connected},
$$

under these assumptions. This is a structural connectivity indicator, **not** a general measure of operational resilience: capacities, loads, direction, and dependencies may dominate failure outcomes. \[[R25](#chapter-23--r25)\]

**How to read it.** $W$ is the symmetric matrix of weights of links; $D_{\mathrm{deg}}$ is a diagonal matrix containing each node's sum of incident weights. $L=D_{\mathrm{deg}}-W$ is the graph Laplacian. An eigenvalue is a scaling factor for a special direction that the matrix maps into that same direction. For an undirected graph with at least two nodes and connectivity defined by positive-weight links, $\lambda_2(L)$ is its second-smallest eigenvalue. The double arrow means each side implies the other under those assumptions.

**Illustration.** Two nodes joined by one edge of weight 2 have Laplacian rows $(2,-2)$ and $(-2,2)$. Equal node values are mapped to zero (eigenvalue 0); opposite node values $(1,-1)$ are mapped to $(4,-4)$ (eigenvalue 4). The second eigenvalue is positive, and the nodes are connected. With no positive-weight link both eigenvalues are zero.

**Use and limits.** This is an exact structural criterion in the stated graph setting, not a blanket resilience or safety test. Link units, weights, direction, common-cause loss and capacity constraints require separate treatment.

<a id="axis-06--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

![Contrasting star, hierarchy, mesh and modular network topologies.](../img/axes/07-network-topologies.png)

*Figure 7. Illustrative network topologies. Different structural layers may have different topologies; graph edges alone establish neither actual flows nor decision rights.*

**Caveats.** “Centralized,” “distributed,” and “federated” may refer to computation, data, decision authority, ownership, or physical layout. Always specify the **domain of centralization**. A system can be physically distributed, logically centralized, and institutionally federated simultaneously.

**Analytical implications.** Use architecture models and interface control documents for engineered systems; graph/network measures for connectivity; fault trees or dependency graphs for failure propagation; process maps or organizational network analysis for enterprises.

An architecture should capture **elements, their assigned functions, interface specifications, and organizing principles**. A topology diagram shows who is connected; it does not necessarily say what crosses the interface, how authority is assigned, or which quality attributes the structure supports. Three different network layers may coexist: physical resource flows, informational communication, and organizational decision rights. Treating these as one graph can conceal dependencies or suggest links that do not exist.

**Modularity** concerns the possibility of changing or replacing a part without unacceptable redesign elsewhere. It depends on interface stability, semantic compatibility, coupling intensity, timing, and configuration governance—not simply on the presence of boxes in a diagram. **Redundancy** also requires more than multiple components: duplicated modules sharing the same power supply or software defect may fail together. **Distributed** computation does not entail distributed authority, and **federated** governance does not require a mesh topology. Always qualify which architectural layer is being described.

Architecture also has an **allocation** dimension. Functions may be assigned to physical components, software services, humans, or combinations of all three. An allocation may be logical before implementation and may change over time. Effective comparison of alternatives thus needs a consistent function and requirement baseline, not merely a choice between pictures.

For directed interactions use an attributed graph $G=(V,E,w,\tau)$ where $\tau(e)$ names the relation type and $w(e)$ provides a meaningful property such as capacity or latency. For a graph of $n$ nodes, the weighted adjacency matrix $W$ has entries $W_{ij}$ representing an explicitly defined directed relation from $i$ to $j$; weights for energy, communication, and authority cannot be freely mixed.

<a id="axis-06--worked-classification"></a>

<a id="axis-06--worked-classifications"></a>

#### Worked classifications

**Worked classification.** A grid-monitoring architecture may have geographically distributed sensors, a centrally aggregated data platform, local protective relays, and multiple regulatory owners. Map the four structures separately; then trace the event path from fault detection to relay action and operator awareness, recording latency and common-cause dependencies.

<a id="axis-06--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A star diagram implies centralized governance. | Topology describes the selected relation layer; decision rights and ownership require separate claims. |
| A loose interface means disruptions cannot propagate strongly. | Specified contract replaceability and actual mission dependence differ (Axis 7). |
| Redundant components necessarily improve mission reliability. | Shared dependencies, actual success logic and failure correlations matter (Axis 12). |

<a id="axis-06--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** architecture viewpoint, element/interface types, functional allocations, organizational rights, relevant graph layers, failure domains, timing requirements, and architecture decision rationale.

<a id="axis-06--references"></a>

#### References

References: \[[R9](#chapter-23--r9), [R12](#chapter-23--r12), [R23](#chapter-23--r23), [R25](#chapter-23--r25)\].

<a id="axis-07"></a>

### Axis 7. Boundary, openness, and environmental coupling


[Facet contracts](#appendix-facet-contracts--axis-7) · [Cross-axis review](#appendix-cross-axis-review--axis-7) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *What lies inside the system, what lies outside, and how strongly do they interact?*

**On this page**

- [Conceptual introduction](#axis-07--conceptual-introduction)
- [Scope and distinctions](#axis-07--scope-and-distinctions)
- [Classification hierarchy](#axis-07--classification-hierarchy)
- [Mathematical foundations](#axis-07--mathematical-foundations)
- [Analytical implications and related axes](#axis-07--analytical-implications-and-related-axes)
- [Worked classifications](#axis-07--worked-classifications)
- [Common misconceptions](#axis-07--common-misconceptions)
- [Minimum classification record](#axis-07--minimum-classification-record)
- [References](#axis-07--references)

**Classification facets:** [7.1 Boundary definition](#axis-07--71-boundary-definition) · [7.2 Exchange with environment](#axis-07--72-exchange-with-environment) · [7.3 Coupling/dependence](#axis-07--73-couplingdependence) · [7.4 Boundary stability](#axis-07--74-boundary-stability)

<a id="axis-07--conceptual-introduction"></a>

#### Conceptual introduction

A boundary is the distinction by which we identify the whole under investigation and distinguish it from its surroundings. The word may suggest a wall, but a system need not have a visible enclosure to have a meaningful boundary. A hospital medication service, an ecosystem, and a software service all have boundaries, even though different criteria determine what belongs to each.

Imagine a reservoir supplying a town. If the system of interest is the reservoir alone, rainfall, inflowing streams, downstream demand, and operating instructions are external influences. If the inquiry concerns the entire water supply service, the pipes, treatment works, operators, and some decision processes may become internal. The reservoir itself has not changed; the question and scope have. The system of interest (SoI) is the identified whole whose behavior, organization, or performance is being studied.

**Boundary, environment, interface, exchange, and coupling are related but distinct.** The boundary establishes membership. The environment comprises relevant things outside that boundary. An interface is a location, mechanism, or agreed arrangement through which internal and external entities interact. An exchange is something crossing the boundary, such as water, heat, electrical power, information, money, or a request. Coupling describes how significantly behavior on one side affects behavior on the other. An interface may exist even when no exchange currently occurs, and a large measured flow does not necessarily mean a system is highly dependent on that particular connection.

For a given inquiry, identify (1) what is inside, (2) what is outside yet relevant, (3) what crosses the boundary and through which interfaces, (4) how disturbances and dependencies propagate, and (5) how membership and interfaces change over time. These questions structure the four subdimensions below.

<a id="axis-07--scope-and-distinctions"></a>

#### Scope and distinctions

System boundaries are foundational in systems engineering: engineers define the SoI boundary to allocate responsibility, specify interfaces, and determine what the design must accommodate. In systems science, boundaries may instead be material, jurisdictional, functional, negotiated, or analytically selected. External systems remain relevant to outcomes even where they are outside an investigator's authority. A single referent may need several compatible boundaries, each recorded as a distinct scoped view. This is consistent with [1.1 Formal definition and criteria for systemhood](#chapter-01--11-formal-definition-and-criteria-for-systemhood) and [Rule 2 in the construction principles](#chapter-02), which require the inquiry and scope to be declared.

Axis 6 describes arrangement, connectivity, and allocation of functions; Axis 7 examines boundary-crossing relationships and dependence. The same topology can support very different degrees of coupling. Axis 5 determines the resolution and time horizon at which exchanges are significant. Axis 10 addresses decision authority and governance, which can shape a boundary but need not coincide with its physical extent.

The Level 2 categories below are distinct aspects, not mutually exclusive system types. In particular, selectivity is compatible with openness, and coupling strength, feedback structure, and dependence asymmetry can coexist. Apply descriptors to a named boundary, operand, interface or relationship, operating regime, and time window as appropriate.

**Cross-axis consistency.** The boundary policy is a property of the scoped view. A sealed process may receive energy and operate under closed-loop temperature regulation; neither label contradicts closure to matter. Describe coupling strength, direction/asymmetry and feedback topology as potentially coexisting properties of a relationship. The ability to reconfigure a boundary (7.4) is not evidence that membership changed during an interval, and changed membership does not automatically change referent identity (11.4). See the [facet contracts for Axis 7](#appendix-facet-contracts--axis-7) and [cross-axis comparisons](#appendix-cross-axis-review--axis-7).

<a id="axis-07--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Boundary and coupling**

<a id="axis-07--71-boundary-definition"></a>

##### 7.1 Boundary definition

This facet asks what criterion establishes membership in the SoI. Boundary choices are consequential: a narrow definition can make the design task manageable but conceal external dependencies or harms; a broad definition can expose those consequences but include more mechanisms than can be modeled credibly. A boundary does not have to be impermeable, static, or physically tangible. Compare plausible alternative boundaries and document what changes in the analysis. A single system may be described through several boundary criteria; do not force them to coincide.

<a id="axis-07--711-physicalmaterial"></a>

###### 7.1.1 Physical/material

**Definition.** Membership defined by a physical/material interface, enclosure or specified spatial region.

A physical boundary is defined by a material interface, an enclosure, a spatial perimeter, or another physically specified region. A cell membrane separates intracellular processes from a surrounding medium; the wall of a pressure vessel distinguishes its contents from the environment. A watershed perimeter identifies a region by how surface runoff drains, rather than by an impermeable wall.

Use this descriptor when material or spatial criteria determine what counts as inside. Identify the actual geometry or inclusion rule, relevant interfaces, and whether the boundary moves. A fence may delimit a factory's physical site without defining the entire enterprise or its supply-chain dependencies.

<a id="axis-07--712-functionallogical"></a>

###### 7.1.2 Functional/logical

**Definition.** Membership defined by function, logical interface contract, or process scope rather than necessarily physical location.

A functional or logical boundary distinguishes activities, responsibilities for a transformation, information structures, or components allocated to a defined function. It is defined by what the system does and the interfaces through which that behavior is supplied or invoked, rather than necessarily where its parts are located.

A payment service may consist of software and data hosted on multiple machines, yet have a coherent logical boundary expressed by its service contract. A laboratory testing workflow can be bounded from receipt of a specimen to delivery of a verified result. Classify using the function, input/output contract, included processes, and known dependencies. An interface specification alone does not establish that physical or organizational boundaries coincide with the functional one.

<a id="axis-07--713-organizationaljurisdictional"></a>

###### 7.1.3 Organizational/jurisdictional

**Definition.** Membership defined by authority, ownership, jurisdiction or responsibility; these criteria may differ.

This boundary distinguishes entities and activities according to authority, ownership, legal jurisdiction, accountability, or responsibility. A municipal water utility may operate pipes crossing several neighborhoods while its authority is limited by licenses, contracts, or administrative jurisdictions. A contractor may maintain equipment inside a factory without belonging to the factory's legal organization.

Use the descriptor when an inclusion rule is institutional or responsibility-based. Record the relevant authority, mandate, and overlapping or disputed responsibilities. Ownership, regulation, and operational control are not interchangeable; the organization drawing a boundary may not control every process that affects it.

<a id="axis-07--714-perceptualanalytical"></a>

###### 7.1.4 Perceptual/analytical

**Definition.** Grouping selected for a named inquiry or model with explicit inclusion/exclusion rationale.

An analytical boundary is selected by an observer to make a particular investigation meaningful. It may group phenomena that do not constitute a single enclosure or formal organization. An urban mobility study might include travelers, transit services, road demand, and traffic signals while treating regional migration as an external influence. A separate study of air quality might include a wider region and different processes.

This descriptor is appropriate when model scope or inquiry relevance determines membership. Record the viewpoint and why omitted mechanisms can be treated externally, aggregated, or neglected. An observer-selected grouping is not proof that a distinct entity exists independently of the inquiry; the analysis must still respect the proposal's systemhood and evidence criteria.

<a id="axis-07--72-exchange-with-environment"></a>

##### 7.2 Exchange with environment

Once a boundary is established, ask what crosses it, in which direction, at what rate, through which mechanisms, and during what interval. The exchanged quantity or category is the **operand**. A system can receive energy while retaining its material contents, or permit authorized information while rejecting other requests. The terms open, closed, isolated, and selectively permeable therefore require an explicit operand and scope. This facet concerns the occurrence and conditions of exchange, not the consequences of losing the exchange (which belong to 7.3 and Axis 12).

<a id="axis-07--721-open"></a>

###### 7.2.1 Open

**Definition.** Exchanges a named relevant operand with the environment; specify boundary, direction and time.

An open system exchanges one or more relevant operands with its environment. A river reach receives and releases water and sediment; an enterprise receives materials, information, payments, and services and delivers products. Such exchanges can be essential to the continued operation of the system.

Classify with direction, operand, boundary, and time window. Openness to heat, for example, says nothing by itself about openness to matter; openness to approved network messages is not equivalent to unrestricted network access. A system may maintain a stable identity despite ongoing exchange of constituents. In thermodynamics, an open system conventionally permits mass transfer across its boundary; the broader taxonomy must state when another meaning is intended.

<a id="axis-07--722-closed-with-respect-to-a-specified-flow"></a>

###### 7.2.2 Closed with respect to a specified flow

**Definition.** Exchange of a specified operand is absent or negligible within the stated interval and tolerance; other exchanges may occur.

Closure means that exchange of a named operand is absent, or negligible for the stated analytical tolerance and interval. A sealed vessel can be modeled as closed with respect to matter while heat crosses the vessel wall. A computational sandbox can be closed to outbound network traffic under an enforced policy while still exchanging electricity and heat.

Specify the category, tolerance, duration, and evidence. In conventional thermodynamics, a closed system permits energy transfer but not mass exchange. In other domains, closure is operand-specific and often approximate. A closed boundary does not imply internal equilibrium, lack of internal interaction, or absence of all environmental influence.

<a id="axis-07--723-approximately-isolated"></a>

###### 7.2.3 Approximately isolated

**Definition.** All named relevant exchanges negligible during a stated interval under a justified approximation.

Approximate isolation is a modeling judgment that all named, relevant exchanges are sufficiently small over a specified interval that neglecting them does not materially alter the conclusions. For a short thermal experiment, a well-insulated and sealed container may be treated as isolated relative to permitted heat and mass error. Over longer periods, small heat leakage can accumulate and invalidate that approximation.

An ideal thermodynamically isolated system exchanges neither matter nor energy. In practical applications, specify the set of operands, interval, estimates of residual exchange, and sensitivity of the conclusion to those residuals. Do not infer isolation because one interface is sealed, or because a measurement of exchange was unavailable. An isolated idealization is distinct from an observed absence of interaction.

<a id="axis-07--724-selectively-permeable"></a>

###### 7.2.4 Selectively permeable

**Definition.** Boundary permits selected operands, directions or conditions of exchange while restricting others.

Selective permeability means the boundary permits some kinds, directions, conditions, or instances of exchange while restricting others. A biological membrane permits particular substances to cross through transport mechanisms. A software gateway may admit authenticated requests under policy and reject other traffic; a filter may allow fluid to pass while retaining particles above a specified size.

State the selection mechanism and the operative limits (for example, size, authorization, direction, rate, or pressure). Selective permeability can coexist with openness and closure relative to different operands. It is not a claim that all unwanted exchanges are prevented: leakage, failure, or policy violations may make observed behavior differ from the intended boundary contract.

![Open, closed and isolated thermodynamic systems compared by matter and energy exchange.](../img/axes/08-boundary-exchanges.png)

*Figure 8. Thermodynamic meanings are specific to matter and energy. Other exchange operands and the boundary and horizon require separate specification.*

**Terminology caution.** Thermodynamic *closed* conventionally means no matter crosses a system boundary, while energy may cross; *isolated* means neither matter nor energy is exchanged. In general systems discourse, “closed” is sometimes used more loosely. **Specify the exchanged quantity and time window** before making the claim; where a balance law is used, also specify the conservation or accounting assumptions.

<a id="axis-07--73-couplingdependence"></a>

##### 7.3 Coupling/dependence

Coupling concerns how a change in one system or constituent influences another. A **perturbation** is a change from an operating condition (a demand surge, sensor error, component outage, or delayed message). Propagation describes how the effects of that change reach other constituents, potentially across a system boundary. Buffering, redundancy, independent capacity, and replacement options can limit propagation. The presence or magnitude of an exchange alone is insufficient to determine dependence: a small indispensable signal may matter more than a large substitutable resource flow.

The existing four descriptors answer different questions. Weak/strong coupling addresses effect strength and localization on a relevant timescale; feedback addresses whether influence forms a loop; asymmetry compares the consequences experienced by the two sides. They need not be mutually exclusive. There is no universal cutoff for weak versus strong coupling; choose an outcome, a disturbance range, a timescale, and a criterion relevant to the inquiry.

<a id="axis-07--731-weakloose-coupling"></a>

###### 7.3.1 Weak/loose coupling

**Definition.** A specified disturbance produces limited or buffered effects on the other side in the stated regime.

Weak coupling means that a specified change on one side produces relatively limited effects on the other, or that resources, interfaces, or control arrangements provide sufficient buffers to preserve partial independence. Two software services connected by a durable message queue may continue operating during a short interruption of the other service. Facilities with independent inventory may absorb a brief supplier delay without interrupting production.

Weak coupling does not mean that a connection is absent. A buffer may only postpone failure, and dependence may become strong over a longer period. Support the label with response measurements, outage tests, interface timing, or reasoned evidence about buffering and substitutability. State which disturbance was considered and what degree of effect counted as limited.

<a id="axis-07--732-strongtight-coupling"></a>

###### 7.3.2 Strong/tight coupling

**Definition.** Substantial influence or dependence for a named variable, direction, perturbation and regime, often with rapid propagation and limited buffering; not inferred from interface design alone.

Strong coupling means that the behavior of one side is substantially affected by the other in the specified regime. Rapid propagation with little buffering is a common instance, such as a tightly synchronized production line whose upstream stoppage quickly halts downstream production. Interconnected electrical networks can require coordinated responses to changes in generation and demand.

Strong coupling can also manifest through delayed but consequential dependence; the term is not restricted to instantaneous interactions. It can support coordination and efficient shared resource use, while introducing vulnerability to cascades. Identify the sensitive variable, response magnitude and timing, constraints on independent operation, and evidence from perturbations or model-based scenarios. Do not assume high message volume or a densely connected diagram establishes tight coupling.

<a id="axis-07--733-feedback-coupled"></a>

###### 7.3.3 Feedback-coupled

**Definition.** Interaction forms a causal loop in which influence eventually returns; strength is a separate characteristic.

Feedback coupling exists when an influence on another part of the system eventually returns to affect the original variable, subsystem, or decision process. A tank's water level affects a level-sensor signal, which changes inlet-valve operation, which in turn changes the water level. Such loops can cross a system boundary: a utility's charges influence user demand, and measured demand may influence subsequent charges.

A loop may oppose a deviation (balancing or negative feedback), reinforce it (reinforcing or positive feedback), or create oscillatory behavior through delays and interactions. The sign of a loop alone does not establish stability. Trace a plausible directed mechanism around the loop and record the delay, expected effect, and supporting evidence. Feedback describes the structure of influence, not necessarily its strength; a weakly coupled loop is possible.

<a id="axis-07--734-asymmetric-dependence"></a>

###### 7.3.4 Asymmetric dependence

**Definition.** Disruption or loss of interaction has unequal consequences for different participants under the same scenario.

Dependence is asymmetric when the consequences of disruption or withdrawal differ substantially between participants. A manufacturer may be highly dependent on a specialized supplier for a particular component, whereas the supplier has many other customers and can absorb the loss of that buyer. Both parties can influence one another, but the practical consequences of losing the relationship are unequal.

State the capability or outcome threatened, the disruption scenario, available alternative paths or suppliers, and recovery horizon for each side. One-way flow does not automatically establish asymmetric dependence, and bidirectional exchange need not be symmetric. Asymmetry can arise from constraints, substitutability, resource concentration, or authority even when measured flows are similar.

![Three independent questions about coupling: response magnitude and buffering, a feedback loop, and unequal consequences of loss.](../img/axes/07-coupling-distinctions.png)

*Pilot Figure 7-A. Coupling strength, feedback structure, and dependence asymmetry are different characteristics of a relationship. The schematic arrows are qualitative, not measured causal effects.*

<a id="axis-07--74-boundary-stability"></a>

##### 7.4 Boundary stability

Boundaries can be fixed for an inquiry or change through operating choices, design, membership turnover, and evolving social practices. This facet asks whether the membership criterion and actual included constituents/interfaces remain adequate over the period being examined. It differs from dynamical stability in Axis 8, which concerns state trajectories or perturbation responses, and from lifecycle/identity continuity in Axis 11, which concerns how a system changes while retaining or changing identity.

<a id="axis-07--741-stable"></a>

###### 7.4.1 Stable

**Definition.** Membership criterion and principal interfaces remain sufficiently constant during the inquiry; state may change.

A stable boundary is one for which the membership criterion, constitution, and principal interfaces remain sufficiently constant for the inquiry. A laboratory instrument may have a fixed set of sensor ports and internal components over a test. An institution may have a stable charter while replacing individual employees; depending on the chosen resolution, roles rather than named people define membership.

Record the reference configuration, interval, and allowed variation. A stable boundary does not imply a constant state or steady operation. Water can flow through a stable reservoir boundary; its level can vary substantially. If a change alters which exchanges or responsibilities count, reassess the classification.

<a id="axis-07--742-reconfigurable"></a>

###### 7.4.2 Reconfigurable

**Definition.** Constituents, roles or interfaces can change through an identifiable policy, design or admission mechanism; this capacity does not prove membership actually changed.

A reconfigurable boundary can change its constituents, roles, or interfaces through identifiable mechanisms. A distributed computing platform may add or remove nodes in response to demand; a logistics network may substitute transport providers through contracts. A configuration policy, admission rule, or planned transition describes how the change is permitted or implemented.

Document the available configurations, triggers and constraints, responsible authority, and effects on dependencies. A change in operating mode alone is not boundary reconfiguration if the membership and interfaces remain unchanged. Distinguish permitted reconfiguration from an observed instance and from a change of referent identity.

<a id="axis-07--743-emergentnegotiated"></a>

###### 7.4.3 Emergent/negotiated

**Definition.** Membership or responsibility evolves through interaction, collective interpretation, bargaining or changing norms.

An emergent or negotiated boundary develops through interactions, collective interpretation, bargaining, or changing norms rather than following only a fixed predefined membership rule. Participation in a loosely organized research community can evolve as contributors, platforms, and expectations change. Regional service partnerships may negotiate who assumes which responsibilities as new needs arise.

Describe which actors participate, how membership or responsibilities become recognized, when alternative boundary accounts coexist, and what evidence supports each view. Negotiated does not mean arbitrary or unenforceable, and emergent does not mean unforeseeable in every respect. Record disputed viewpoints separately rather than coding one interpretation as settled fact.

<a id="axis-07--classification-guidance"></a>

##### Classification guidance

| Facet | What is classified? | Necessary qualification |
|---|---|---|
| 7.1 | Criterion of membership | Inquiry, included/excluded entities, perspective |
| 7.2 | Exchange with the surroundings | Operand, direction, horizon, approximation tolerance |
| 7.3 | Influence structure or dependence | Disturbance, outcome, comparison, regime |
| 7.4 | Boundary persistence or change mechanism | Valid interval, configuration, inclusion rules |

For example, a reservoir can simultaneously have a physical and analytical boundary, be open to water, be selectively permeable at a screened intake, exhibit feedback coupling with its controller, and retain a stable physical boundary while water level varies. Different operand scopes or viewpoints may justify seemingly opposing labels. Within the same operand, boundary, time, and tolerance, do not assert mutually inconsistent factual exchange claims.

<a id="axis-07--mathematical-foundations"></a>

#### Mathematical foundations

The formalisms below concern defined stocks and exchanges, network interfaces, and a descriptive cross-boundary interaction ratio. They are alternative or complementary analytical representations; none alone defines systemhood, demonstrates a causal dependency, or supplies a universal boundary classifier.

<a id="axis-07--discrete-interfaces-stock-and-flow-balance"></a>

##### Discrete interfaces: stock and flow balance

A **stock** is the amount of a specified quantity currently contained inside the system. A **flow** is the amount crossing an interface per unit time. The ordinary-language principle of a stock balance is that the stock increases when additions exceed removals and decreases when removals exceed additions. An internal process can also produce or consume a tracked quantity (such as a chemical species); for a strictly conserved total quantity, internal net creation must be zero if all relevant internal processes are accounted for.

For a conserved or appropriately accounted stock, retain the balance law:

<a id="axis-07--axis-07-formula-01"></a>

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

<a id="axis-07--distributed-interfaces-flux-across-a-surface"></a>

##### Distributed interfaces: flux across a surface

In the preceding example, inflows and outflows could be listed as discrete pipes. A lake exchanging heat over its entire exposed surface or a membrane exchanging substances across its area requires a distributed description. Rather than counting individual pipes, the analyst adds the local contributions from all small pieces of the boundary.

For a defined region $\Omega$ and boundary $\partial\Omega$, the existing general balance law is:

<a id="axis-07--axis-07-formula-02"></a>

$$
\frac{dM}{dt}=\int_{\partial\Omega}\!\phi_{\mathrm{in}}\,dA
-\int_{\partial\Omega}\!\phi_{\mathrm{out}}\,dA+R_{\Omega},
$$

Here $\Omega$ is the region under study and $\partial\Omega$ its boundary. The quantities $\phi_{\mathrm{in}}$ and $\phi_{\mathrm{out}}$ are suitably defined inward and outward flux densities (amount per unit area per unit time). The infinitesimal $dA$ represents a small area element; integration adds the contributions of the entire surface, including spatial differences in flux. $R_{\Omega}$ is the net internal rate of generation or consumption over the region.

**Read it aloud:** add the incoming flux over the whole boundary, subtract the outgoing flux over the whole boundary, and include the net internal source or sink. The result is the rate at which the stock changes inside.

**Worked example.** A fixed membrane patch of 2 square meters admits a substance at a uniform inward flux of 3 grams per square meter per minute and releases none. Its inward contribution is 6 grams/minute. A second 1-square-meter patch releases that substance at 2 grams per square meter per minute; the net contribution across these two patches is then 4 grams/minute, assuming other patches have negligible flux. The integral generalizes this addition to nonuniform fluxes over continuous surfaces.

**Use and limits.** Specify a physically meaningful stock, consistent units and orientation, and a well-defined boundary. The expression assumes incoming/outgoing fluxes are defined consistently over that boundary. If the boundary moves, its motion must enter the flux calculation, for example through velocity relative to the moving surface; a fixed-control-volume balance cannot be used unchanged. Do not confuse flux density with the total flow after integrating over area. In ordinary classical mass accounting the total mass of a reacting mixture is conserved internally, even though a particular chemical species can be generated or consumed. A source term must therefore name the quantity being balanced. See the [equation applicability conditions](#appendix-formalism-inventory--conditions-and-applicability-by-equation) for conditions on the conservation and boundary expressions.

<a id="axis-07--network-interfaces-the-edge-cut"></a>

##### Network interfaces: the edge cut

A network is often represented as a graph of nodes (entities) connected by edges (relationships). For a chosen grouping, some nodes are internal and others external. The crossing edges are useful candidates for defining interfaces and investigating dependencies. The boundary is represented by a set membership rule, not necessarily a physical surface.

For internal nodes $V_S$ and external nodes $V_E$, retain the edge cut:

<a id="axis-07--axis-07-formula-03"></a>

$$
\delta(V_S)=\{(i,j)\in E:\ i\in V_S,\ j\in V_E\ \text{or vice versa}\}.
$$

The expression denotes the set of edges $(i,j)$ in $E$ for which exactly one endpoint lies within the system and the other lies in its environment, under the declared internal/external node partition. The notation $\delta(V_S)$ names this crossing set; the condition after the colon specifies which edges qualify.

**Worked example.** Suppose a water service study includes a pump, filter, and storage tank. A pipe from the pump to the filter is internal. An electricity connection from an external grid to the pump and a water connection from the tank to an external user are crossing edges; both belong to the edge cut. If the study boundary expands to include the users, the user connection may become internal without changing the physical pipes.

**Use and limits.** An edge cut assists interface inventory, exposure assessment, network partitioning, and boundary sensitivity analysis. Specify whether edges are directed or undirected and how distinct edge types are represented; for an undirected graph count each edge once. Crossing edges are candidate interfaces, not proof of active exchange or causation. Important unrecorded dependencies may be absent from the graph.

<a id="axis-07--descriptive-cross-boundary-interaction-ratio"></a>

##### Descriptive cross-boundary interaction ratio

The edge cut identifies the existence of interfaces, but it does not describe the share of modeled interaction associated with those interfaces. If edges can be assigned a common, defensible nonnegative weight, compare the sum of crossing-edge weights with the sum of all internal and crossing-edge weights.

A contextual coupling ratio is:

<a id="axis-07--axis-07-formula-04"></a>

$$
\kappa=\frac{\sum_{(i,j)\in\delta(V_S)}w_{ij}}
{\sum_{(i,j)\in E_S\cup\delta(V_S)}w_{ij}},
$$

Here $E_S$ is the set of internal edges (both endpoints inside), $\delta(V_S)$ is the crossing-edge set, and $w_{ij}$ is the chosen nonnegative weight for an edge (for example, average transfer volume over the same interval). The numerator sums crossing interactions; the denominator sums internal plus crossing interactions of the same measure. With a nonzero denominator and disjoint edge sets, $\kappa$ lies between zero and one.

**Read it aloud:** of all the weighted internal and cross-boundary interactions counted for this scope, what fraction crosses the boundary?

**Worked example.** Suppose internal water transfers have total recorded weight 60 liters/minute and cross-boundary transfers total 40 liters/minute, counting each defined flow once. The ratio is $40/(60+40)=0.4$. If the boundary or represented transfers change, the ratio may change even with unchanged physical behavior. Such internal transfers may be counted more than once along successive links by design; the ratio is a network accounting statistic, not a physical stock balance.

**Use and limits.** This is a descriptive statistic that can highlight relative cross-boundary interaction for a common weight definition. It is not an invariant measure of causal coupling strength: a low-volume control signal may be indispensable and a high-volume supply may be readily replaceable. Do not add energy weights to information weights without a defensible common measure. Weight selection, counting convention, time averaging, and the direction of interaction all matter. Evidence of perturbation response, delay, buffering, and alternatives is still needed to classify 7.3 strength or dependence.

<a id="axis-07--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

| Question | Candidate approach | Related axis |
|---|---|---|
| What roles, assets, and dependencies are inside or outside? | Context diagram, scope alternatives, stakeholder/boundary critique | [Axis 4](#axis-04), [Axis 5](#axis-05) |
| Which entities exchange what, through which interfaces? | Interface inventory; material/energy accounting; edge cuts | [Axis 6](#axis-06) |
| How do disturbances cross the boundary? | Dependency maps, time-domain perturbation tests, cascade and buffer analysis | [Axis 8](#axis-08), [Axis 9](#axis-09) |
| Who can define or modify the interface and who bears excluded effects? | Authority mapping, scenario analysis, stakeholder inquiry | [Axis 10](#axis-10), [Axis 12](#axis-12) |
| Can the exchanges and dependencies be evidenced? | Measurement design, sensitivity tests, comparison of plausible boundary models | [Axis 13](#axis-13) |

Boundary critique should explicitly test externalities (effects on actors or environments outside the SoI) and endogenous responses (influences represented as internal processes whose behavior changes in response to the system). If adding vehicles to a road alters travel demand, a demand model endogenous to the traffic study may be more appropriate than fixed external demand. Where affected populations cannot control the boundary, document who chose it and whose interests or harms were excluded. Tight coupling suggests attention to cascades, buffer capacity, coordinated control, and common-cause failure; it is not intrinsically undesirable.

<a id="axis-07--worked-classifications"></a>

#### Worked classifications

<a id="axis-07--case-medication-delivery-as-a-sociotechnical-service"></a>

##### Case: medication delivery as a sociotechnical service

A narrow boundary around a dispensing machine excludes prescribing, patient identification, clinical policy, and pharmacy supply. For an end-to-end safety inquiry, consider widening the boundary to include prescribing, dispensing, administration, and handoffs while identifying responsible interface parties that remain outside the SoI. The following is a hypothetical classification, not a finding about a specific hospital.

| Facet | Candidate classification in this inquiry | Evidence or qualification |
|---|---|---|
| 7.1 | 7.1.2 functional/logical; 7.1.3 organizational/jurisdictional | Define the medication episode, handoff contracts, departmental and external responsibilities |
| 7.2 | 7.2.1 open; 7.2.4 selectively permeable | Medicines and information cross defined interfaces; authorization and identity checks regulate selected transfers |
| 7.3 | 7.3.2 strong/tight for time-critical handoffs; 7.3.3 feedback where administration results modify orders | Demonstrate timing, alternative capacity, actual causal loop and failure propagation; do not infer from a diagram alone |
| 7.4 | 7.4.1 stable over a defined routine episode; 7.4.2 reconfigurable where staffing or routing policies change constituent roles | Distinguish the episode scope from a longer configuration horizon |

The consequence of choosing the end-to-end boundary is that some risks previously treated as external assumptions become internal design or coordination problems, while external suppliers and authorities remain dependencies to manage. The classification should be recorded for the chosen view, not generalized to every hospital activity.

<a id="axis-07--case-a-managed-reservoir"></a>

##### Case: a managed reservoir

The physical boundary may follow a fixed control volume for water accounting while a resource-management inquiry uses the watershed and an institutional inquiry follows the utility's authority. Water exchange is open; some solid material is selectively retained by screens. A level-control loop introduces feedback coupling. An external electricity supplier may be an asymmetric dependency if loss of supply disables pumping and the supplier can readily absorb the customer's loss. The statements require the named interface, time horizon, and outage evidence. The physical boundary can remain stable while institutional arrangements are negotiated.

<a id="axis-07--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A system boundary must be a physical wall. | Functional, jurisdictional and analytical inclusion rules can define a boundary. |
| Closed means nothing can influence the system. | Closure must name an operand; internal dynamics and other exchanges may remain. |
| A constant stock proves there is no exchange. | Inflow and outflow can balance at a nonzero throughput. |
| Isolation is a permanent property. | Approximate isolation depends on relevant operands, time, and tolerated error. |
| A large proportion of crossing-edge weight establishes strong dependence. | Dependence requires consequence, dynamics, and alternative-path evidence. |
| Weak, strong, feedback and asymmetric are four exclusive types. | Strength, loop structure and direction of dependence can coexist. |
| Boundary stability implies dynamical stability. | Membership/interface persistence and perturbation response are different questions. |

<a id="axis-07--minimum-classification-record"></a>

#### Minimum classification record

For a qualified Axis 7 assertion, record:

- System referent and scoped view; purpose of analysis and alternatives considered.
- Membership criterion and owner/authority, included and excluded entities, configuration and valid time.
- Interfaces and operands, directions, units and rates or qualitative evidence, applicable tolerances.
- Coupling or dependence subject/object, disturbance or loss scenario, affected outcome, response timing, relevant buffering and alternatives.
- Boundary-change rule, trigger, responsible actor (if applicable), observed versus permitted change.
- Evidence, uncertainty, applicability, analyst, and review status; record unresolved or contested claims separately.

This record follows the shared assertion contract.

<a id="axis-07--references"></a>

#### References

Relevant sources: [R3](#chapter-23--r3) (system context and boundary), [R6](#chapter-23--r6) (boundary), [R9](#chapter-23--r9) (systems engineering), [R14](#chapter-23--r14) (soft systems and boundary perspectives). Examples and numerical values are illustrative.

For stock–flow models and fluid continuity, see [S1](#chapter-23--s1) and [S2](#chapter-23--s2).

<a id="axis-08"></a>

### Axis 8. Dynamics and mathematical behavior


[Facet contracts](#appendix-facet-contracts--axis-8) · [Cross-axis review](#appendix-cross-axis-review--axis-8) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *How does the system's state evolve and how should that evolution be represented?*

**On this page**

- [Conceptual introduction](#axis-08--conceptual-introduction)
- [Scope and distinctions](#axis-08--scope-and-distinctions)
- [Classification hierarchy](#axis-08--classification-hierarchy)
- [Mathematical foundations](#axis-08--mathematical-foundations)
- [Analytical implications and related axes](#axis-08--analytical-implications-and-related-axes)
- [Worked classifications](#axis-08--worked-classifications)
- [Common misconceptions](#axis-08--common-misconceptions)
- [Minimum classification record](#axis-08--minimum-classification-record)
- [References](#axis-08--references)

**Classification facets:** [8.1 Time and state evolution](#axis-08--81-time-and-state-evolution) · [8.2 Linearity and nonlinearity](#axis-08--82-linearity-and-nonlinearity) · [8.3 Predictability/uncertainty](#axis-08--83-predictabilityuncertainty) · [8.4 Dynamical regime](#axis-08--84-dynamical-regime) · [8.5 Memory and delay](#axis-08--85-memory-and-delay)

<a id="axis-08--conceptual-introduction"></a>

#### Conceptual introduction

Dynamics concerns change. Knowing the arrangement of a system tells us something about what may happen, but not necessarily how its condition develops over time. Two reservoirs built to the same design may exhibit quite different water levels because of initial storage, inflows, outlet controls, and disturbances. A diagram of a hospital tells us little about how a waiting queue grows as patients arrive at irregular times. Dynamics provides ways of describing the unfolding behavior rather than only the arrangement.

A **state** is a summary of the system's condition sufficient, within the chosen model, to determine its possible future evolution when the relevant inputs, parameters, and uncertainty law are supplied. For a well-mixed tank, water volume and temperature might be useful state variables. A richer inquiry may need chemical concentrations or actuator positions as additional states. A state is not necessarily a directly measured quantity, nor a complete inventory of every detail in the referent. An **input** is an influence supplied to the model (e.g. a valve command or inflow); a **disturbance** is an influence that interferes with expected behavior or has not been deliberately selected; a **parameter** is a value characterizing the modeled mechanism (e.g. a flow coefficient). An **output** is a quantity that the model delivers for observation or analysis. A **trajectory** is the sequence or path of states as time progresses.

Different questions call for different descriptions. One can estimate the average capacity of a railway without modeling each train movement, represent arrivals at stations as distinct events, or model train motion through differential equations. None of these representations is the entire railway. The choices of time resolution, state variables, inputs and validity domain determine what can be inferred.

<a id="axis-08--scope-and-distinctions"></a>

#### Scope and distinctions

Time representation, linearity, uncertainty, event structure, stability, and memory are independent aspects. A deterministic model can be nonlinear, discrete-time, and chaotic at once; a stochastic system description can be linear and stable in a specified probabilistic sense. An aircraft which is nonlinear in a large maneuver may admit a useful local linear approximation near cruise. The adjective must identify the model family and operating regime, not an unqualified essence of the referent.

Axis 6 characterizes arrangement, Axis 7 interaction with the environment, Axis 9 sources of collective complexity/adaptation, Axis 10 decision-making and regulation, Axis 11 change of composition or identity, and Axis 13 the information and uncertainty available to establish claims. Dynamics can inform all of these without replacing their questions. In particular, nonlinear behavior does not imply complexity or chaos, and state stability is not a guarantee of stakeholder-defined safety or resilience.

Some compound Level 3 descriptors join concepts requiring separate qualifications in a rigorous profile (e.g. static/equilibrium, stable/convergent, unstable/transient). The explanations mark these distinctions rather than treating the terms as synonyms or silently splitting the existing controlled vocabulary.

**Cross-axis consistency.** Interpret a deterministic/stochastic/set-valued label as a representation choice; strategic agency is a distinct modeling aspect that can coexist with any of these. Epistemic or scenario uncertainty (13.4) is not necessarily process randomness. Equilibrium is a regime or approximation (not time discretization); an attracting trajectory may have transients or oscillate. Do not infer instability from a transient, or nonstationarity from switching without a specified law and time convention. See the [facet contracts for Axis 8](#appendix-facet-contracts--axis-8) and [cross-axis comparisons](#appendix-cross-axis-review--axis-8).

<a id="axis-08--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Dynamics and mathematical behavior**

<a id="axis-08--81-time-and-state-evolution"></a>

##### 8.1 Time and state evolution

This facet asks how time and change are represented. Time may be omitted for a fixed-view analysis, represented as a continuum, sampled at regular or specified instants, or advanced to the next relevant event. The state space (continuous-valued or discrete-valued states) is a separate question from the representation of time. Many practical models combine descriptions. Select a time/state resolution compatible with the phenomena and intended decisions; an hourly model cannot capture millisecond fluctuations without explicit treatment of their effect.

<a id="axis-08--811-staticequilibrium"></a>

###### 8.1.1 Static/equilibrium

**Definition.** Static representation omits time evolution; equilibrium is a state unchanged under specified dynamics and inputs. Qualify separately.

A static model does not represent the evolution of its variables through time. It may describe a snapshot, a relationship among quantities under fixed conditions, or an operating point. An equilibrium of a dynamical model, in contrast, is a state that remains unchanged under specified constant conditions and in the chosen frame of representation. A constant water level with equal inlet and outlet flows illustrates equilibrium of the level variable, even though water is continually exchanged. A snapshot of a reservoir during a flood is static as a representation, but the real level need not be at equilibrium.

State explicitly whether time is omitted for the purpose of analysis or the model predicts no state change under the declared inputs. If claiming equilibrium, specify the state variables, input conditions, and tolerance. Do not infer absence of activity, equilibrium of unmodeled processes, or stability under perturbation.

<a id="axis-08--812-continuous-time"></a>

###### 8.1.2 Continuous-time

**Definition.** Model specifies evolution on a continuous time domain; state trajectories may include jumps if modeled.

Continuous-time models use a time variable that can take any real-valued instant in the modeling interval. Differential equations often express a state variable's instantaneous rate of change, such as the temperature of a body cooling in a room or fluid pressure evolving over seconds. In an ordinary smooth differential-equation model, the state trajectory varies continuously; continuous-time descriptions can also contain jumps or events if the equations allow them.

Use this descriptor when the model specifies evolution between sample instants; identify the time domain and state representation. A digital computer may approximate continuous-time equations with numerical time steps, without changing the mathematical time domain of the intended model. Continuous time is not synonymous with a continuous-valued state, nor does it imply physical quantities are always smooth.

<a id="axis-08--813-discrete-time"></a>

###### 8.1.3 Discrete-time

**Definition.** State updates at specified time indices (often regularly sampled); underlying process need not be discrete.

A discrete-time description represents state updates at successive time indices, commonly at fixed intervals. A warehouse model might calculate inventory each week from the previous week's inventory plus deliveries minus orders. The model may also use explicitly scheduled unequal update times. Quantities between updates are not necessarily represented and the underlying processes may be continuous.

Document the step size, sampling or update convention, state variables, and mechanisms ignored between updates. A discrete-time model can have real-valued states, such as sampled temperature. If rapid dynamics materially affect the decision, a coarse sampling interval may conceal those changes. Do not confuse regularly sampled updates with event-driven state transitions at arbitrary arrival times.

<a id="axis-08--814-discrete-event"></a>

###### 8.1.4 Discrete-event

**Definition.** Relevant discrete state changes at events such as arrivals or completions; event time may be continuous.

A discrete-event description tracks changes triggered by events such as arrivals, departures, completions, failures, or repairs. Time may be real-valued and the interval between events may vary. For a queue, the number of waiting customers changes at arrivals and service completions; a simulator can advance from one such event to the next instead of evaluating each tiny time step.

Name the event types, scheduling logic, priorities or simultaneous-event treatment, state changes, and timing assumptions. In a pure discrete-event abstraction, the modeled discrete state is held between events (while clocks or event times may advance); a model with substantive continuous dynamics between events belongs to a hybrid description. Events can be scheduled or stochastic. Discrete-event does not imply the underlying people, machines, or time are physically discrete.

<a id="axis-08--815-hybrid"></a>

###### 8.1.5 Hybrid

**Definition.** Combines continuous evolution with discrete mode changes and/or reset events.

A hybrid model combines continuous evolution with discrete modes or transitions that can change the governing equations or update the state. A thermostat-controlled room evolves continuously in temperature while the heater switches between on and off; an elevator moves continuously while its door and dispatch logic change discrete modes. The interaction of the two descriptions is often essential.

Identify the continuous states, discrete modes, conditions triggering transitions (guards), state updates/resets, and behavior at simultaneous or rapidly repeated transitions. A continuously sampled signal alone is not enough to demonstrate that hybrid modeling is needed; the mode changes must matter to the inquiry. Purely discrete event models with no relevant continuous state may be sufficient elsewhere.

![A discrete mode transition with a continuous state trajectory and mode-dependent evolution.](../img/axes/09-hybrid-dynamics.png)

*Figure 9. A stylized hybrid trajectory, not measured data: a continuous state may evolve while a discrete mode changes its governing dynamics.*

<a id="axis-08--82-linearity-and-nonlinearity"></a>

##### 8.2 Linearity and nonlinearity

Linearity concerns the mathematical relationship between changes in inputs and states and their effects. The principle of **superposition** means that for a linear mapping, the response to a sum of contributions is the sum of their individual responses, and scaling an input or state scales its contribution to the response by the same factor. With suitable initial-state and input comparisons, this permits decomposition and combination of responses. A linear model can nonetheless have time-varying coefficients, be interconnected, or contain linear feedback. Nonlinearity changes how effects combine and often requires attention to operating regime, interactions, and thresholds.

<a id="axis-08--821-linearaffine-approximation"></a>

###### 8.2.1 Linear/affine approximation

**Definition.** Linear map obeys superposition; affine includes an offset; local linearization holds only within its stated approximation range.

A linear dynamics or output mapping satisfies superposition under its specified domain. An affine mapping has a linear part plus a constant offset, such as $y=ax+b$; differences about a suitable reference can obey the linear part even when the absolute map does not. Near an operating condition, smooth nonlinear systems may be approximated by such mappings. A small change in a mechanical spring's extension within a linear elastic range may approximately double the incremental force when that extension doubles.

State whether the model is assumed exactly linear, affine, or a local approximation in deviations from a reference. Record the operating neighborhood, error tolerance, and supporting comparisons. Linearity does not imply straight-line trajectories in time: linear dynamic systems can exhibit exponential growth/decay and oscillation. A successful local linear model does not prove global linearity.

<a id="axis-08--822-nonlinear"></a>

###### 8.2.2 Nonlinear

**Definition.** Modeled contributions fail to obey superposition over the stated domain, e.g. saturation or nonlinear interactions.

A nonlinear model does not obey superposition globally over the specified domain. Doubling an input may produce less, more, or qualitatively different effects, and combined influences can interact. A valve may saturate at fully open, a reaction rate may depend on products of concentrations, or a queue's delay may grow sharply as capacity is approached. Saturation, thresholds, nonlinear state-dependent interactions, and nonlinear feedback are common mechanisms. Feedback alone is not sufficient to imply nonlinearity; linear feedback models are possible.

Identify which relationship is nonlinear, the relevant operating range, and how the nonlinearity affects the analysis. Nonlinearity does not establish instability, chaos, or unpredictability: a nonlinear system can have stable equilibria and highly predictable behavior under stated conditions.

<a id="axis-08--823-piecewise-linearnonlinear"></a>

###### 8.2.3 Piecewise linear/nonlinear

**Definition.** Different expressions apply over declared regions or regimes, potentially yielding globally nonlinear behavior.

A piecewise model uses different expressions for different regions of state, input, or operating conditions. For example, an actuator may follow an approximately proportional command within its travel limits and a constant saturated value beyond them. Each region may have simple, locally linear or nonlinear dynamics even when the combined model is nonlinear.

Specify region boundaries, switching rules, applicable equations, and whether continuity or a state reset is required at transitions. Piecewise representation can approximate more complicated mechanisms; it does not establish that the real mechanism is literally discontinuous. If transitions introduce discrete modes alongside substantive continuous evolution, hybrid description may also apply; a piecewise static mapping by itself is not necessarily a hybrid dynamical model.

<a id="axis-08--83-predictabilityuncertainty"></a>

##### 8.3 Predictability/uncertainty

This facet asks how the model represents what can happen next. Distinguish a fixed evolution law under known conditions, variability represented by probabilities, possibilities bounded without probabilities, and behavior contingent on decisions or responses of agents. These alternatives can overlap: a stochastic game includes both probabilistic outcomes and strategic choices. Distinguish the state-evolution mechanism, observation process, inputs, and uncertainty about them; a deterministic model of mechanism can be used with uncertain initial states, parameters, or measurement noise.

<a id="axis-08--831-deterministic-model"></a>

###### 8.3.1 Deterministic model

**Definition.** Well-posed evolution yields the same trajectory for the same complete modeled initial state, inputs and parameters.

Given the same complete modeled initial state, specified inputs, parameter values and relevant conditions, a well-posed deterministic evolution law produces the same trajectory. An idealized pendulum governed by fixed equations, with known initial position and velocity, is an example. Determinism refers to the mathematical mapping, not the analyst's ability to accurately measure or calculate every quantity.

Identify the deterministic part and any uncertain inputs, parameters, or observations. Deterministic models may be hard to forecast because initial conditions are uncertain, the computation is demanding, or the dynamics are sensitive. Do not infer perfect practical predictability or absence of all disturbances.

<a id="axis-08--832-stochastic-model"></a>

###### 8.3.2 Stochastic model

**Definition.** Explicit probability law for specified variability or uncertainty in state, input, transition, parameters or observations.

A stochastic model explicitly represents a quantity or transition by a probability law. For a queue, future passenger arrivals may be modeled by an arrival-process distribution. Conditional on the current queue state, different future arrival sequences and waiting times can occur under the model. Forecasts may report a distribution or event probability rather than a single path.

State where probabilities enter (initial state, process disturbance, transition, parameter or observation), their assumed law, dependencies and empirical basis. A noisy sensor does not imply that the underlying mechanism is stochastic; the observation model may be stochastic while dynamics are deterministic. Conversely, using a deterministic approximation of a variable process does not show the variability is absent.

<a id="axis-08--833-set-valuedinterval-uncertain"></a>

###### 8.3.3 Set-valued/interval-uncertain

**Definition.** Unknown values or possible trajectories represented by admissible sets without requiring probabilities.

A set-valued or interval representation specifies admissible values or trajectories without requiring a probability law. An engineer may only know that a resistance lies between two tolerance limits, or that demand stays within a stated design envelope; each allowed value or input sequence produces possible outcomes. The model can ask whether an output remains acceptable across all admissible conditions.

Record the bounds or set structure, whether values vary over time or are fixed unknowns, dependencies among uncertain quantities, and evidence supporting the bounds. An interval is not a uniform distribution; worst-case and probabilistic statements answer different questions. If the assumed set excludes plausible conditions, a claimed guarantee is not justified outside it.

<a id="axis-08--834-strategicadversarial"></a>

###### 8.3.4 Strategic/adversarial

**Definition.** A model represents agents choosing actions in response to others, incentives, information or opposing goals; strategic assumptions can coexist with deterministic, stochastic or set-valued representations.

Strategic models account for agents that choose actions in response to others, incentives, goals, expectations, or constraints. A market participant may change its decision when prices or competitors' behavior change; a utility's customers may alter consumption in response to tariff forecasts. An adversarial model considers actions chosen to frustrate a goal or exploit weaknesses, as in a defensive analysis of cybersecurity.

Identify decision-makers, available actions, information, objectives (if known or hypothesized), rules, and relevant time/order assumptions. Agent models can be deterministic, stochastic, or set-valued; strategic behavior is not equivalent to random noise. An assumed worst-case opponent strategy is a scenario, not evidence that real actors have adopted it.

<a id="axis-08--84-dynamical-regime"></a>

##### 8.4 Dynamical regime

This facet characterizes how trajectories behave under stated conditions. The key questions include what happens after a perturbation, whether behavior repeats, whether deviations grow, and whether the governing mechanism changes. A **perturbation** is a specified displacement or disturbance from a reference behavior; an **equilibrium** is unchanged under the reference dynamics; an **attractor** is a set or regime toward which appropriate nearby trajectories tend. The terms stable, convergent, transient, and chaotic are technical concepts and should not be used merely as synonyms for predictable, good, changing, or disordered. Classification may vary with initial conditions, perturbation size, model, and horizon.

<a id="axis-08--841-stableconvergent"></a>

###### 8.4.1 Stable/convergent

**Definition.** Stability concerns remaining near a reference under small perturbations; convergence concerns tending toward it. Qualify separately.

In a common dynamical sense (Lyapunov stability), sufficiently small perturbations from an equilibrium remain small for all subsequent time under the stated dynamics. Convergence adds a stronger claim that the perturbed state tends toward the equilibrium or another specified attracting object as time increases. For a damped mechanical oscillator, displacement may decay toward rest. An ideal undamped oscillator can remain close to its equilibrium under small initial perturbations while continuing to oscillate rather than converging.

State which stability notion, reference, perturbation domain, and convergence test are intended; do not treat stable and convergent as synonyms. Local asymptotic stability combines stability and attraction near an equilibrium, not automatic recovery after arbitrary disruption. Stochastic stability notions require their own probabilistic definitions. Neither stability nor convergence automatically establishes correct, safe, or desirable behavior.

<a id="axis-08--842-oscillatorycyclic"></a>

###### 8.4.2 Oscillatory/cyclic

**Definition.** Recurring or oscillatory trajectories; state period, driving mechanism and stability if known.

Oscillatory or cyclic behavior involves recurring variation or repeated trajectories, such as a pendulum's motion, seasonal storage changes, or a repeated operational duty cycle. A periodic trajectory repeats after a fixed interval; real oscillations may be damped, irregular, or externally forced. Cyclic operation can coexist with a well-defined mode structure.

Describe the recurring variables, period or range of timescales, amplitude, driving mechanism if known, and observed duration. Distinguish a recurring pattern from a confirmed autonomous periodic orbit. Oscillation may be desirable, stable, damped, growing, or noise-driven; the observation of repeated variations does not establish instability or chaos.

<a id="axis-08--843-unstabletransient"></a>

###### 8.4.3 Unstable/transient

**Definition.** Instability fails a specified stability property; a transient is an evolving response and can occur in a stable system. Qualify separately.

Instability concerns failure of a stated stability property, for example when arbitrarily small deviations from an equilibrium can leave a prescribed neighborhood. A transient is the evolving part of a response following an initial condition, input change, or disturbance, before a longer-term behavior is reached (if one is reached). A tank whose level returns gradually to its target after a step change has a transient despite being stable; an unstable equilibrium may exhibit deviations that grow. A rapid transient alone does not prove instability.

Use the compound descriptor only with an explicit qualification of **unstable** versus **transient** and the applicable model, reference, conditions and evidence. Short finite observations may reveal growing deviations but do not prove asymptotic instability in every regime. The distinction is a candidate for separate controlled descriptors in a subsequent ontology revision; no new code is assigned in this pilot.

<a id="axis-08--844-chaotic"></a>

###### 8.4.4 Chaotic

**Definition.** Deterministic irregular dynamics with sensitive dependence under a stated formal criterion and regime; noise or sensitivity alone does not establish chaos.

Deterministic chaos refers to a mathematically specified kind of irregular behavior in certain deterministic dynamical systems, commonly involving sensitive dependence on initial conditions within an applicable bounded or recurrent regime. Two very similar initial states can separate rapidly, so forecasts of a particular trajectory become difficult despite a fixed evolution law. The precise definition and diagnostic depend on the dynamical setting; positive perturbation growth alone, especially on a finite interval, does not establish chaos.

State the deterministic model, attractor or relevant invariant dynamics if applicable, diagnostic method, operating regime, and evidence. Weather provides an intuitive setting for limited trajectory forecast horizons; an irregular observed time series by itself could also reflect noise, switching, omitted inputs or measurement error. Do not equate nonlinearity, disorder, complexity or practical unpredictability with proven deterministic chaos.

<a id="axis-08--845-regime-switchingnonstationary"></a>

###### 8.4.5 Regime-switching/nonstationary

**Definition.** Regime switching changes mode rules; nonstationarity changes relevant laws/statistics over time. Qualify separately.

Regime-switching descriptions use different mechanisms or parameters depending on a mode or transition: a power system under normal operation, islanded operation, or restoration may require different equations. Nonstationarity is a statistical or modeling property in which the relevant law (or specified statistics) changes over time; a long-term change in typical demand may invalidate a distribution estimated under an earlier regime.

State whether changes are discrete mode transitions, gradual parameter drift, changes of the observation distribution, or another form of nonstationarity, and document the evidence and transition rules. A stationary stochastic regime-switching model is possible; likewise, a deterministic time-varying system may change without abrupt mode transitions. These are not synonyms. A stable regime does not guarantee stability under repeated switches.

![Illustrative perturbation responses: convergence, bounded oscillation, growing deviation and a transient following change.](../img/axes/08-dynamic-regimes.png)

*Pilot Figure 8-A. Idealized trajectories relative to a reference. The decaying transient in a convergent system is not evidence of instability; bounded oscillation illustrates why stability need not imply convergence. A trajectory sketch illustrates concepts but cannot prove stability over all admissible perturbations.*

<a id="axis-08--85-memory-and-delay"></a>

##### 8.5 Memory and delay

This facet asks whether the state representation contains sufficient information about the past to predict future evolution or whether additional history is required. The issue concerns the *chosen state*, not an absolute assertion about whether the system retains any physical history. A material's damage history, a customer's prior experience, and an in-transit order may all influence behavior beyond immediately measured outputs. Including suitable internal variables can sometimes summarize relevant history and restore a Markov formulation.

<a id="axis-08--851-memorylessmarkov-under-chosen-state"></a>

###### 8.5.1 Memoryless/Markov under chosen state

**Definition.** Conditional future law depends on chosen complete state and inputs, without additional past history.

A Markov model expresses the distribution of future evolution, conditional on the current state and relevant supplied inputs, without additionally conditioning on the full prior state history. For a deterministic model, the current complete modeled state and input law determine future evolution under the model. A vehicle's current position and velocity may suffice for a simple motion law, whereas position alone may not.

State the chosen variables, conditioning information, input assumptions and predictive horizon; assess whether past trajectories provide additional relevant information. Markov does not mean independent outcomes at successive times, nor absence of physical stored history. For a system with memory, an expanded state may include memory variables. The word memoryless here refers to the conditional model property, not necessarily an instantaneous input–output map without dynamics.

<a id="axis-08--852-delayedhistory-dependent"></a>

###### 8.5.2 Delayed/history-dependent

**Definition.** Current representation needs explicit lagged states, inputs, accumulation, hysteresis or other relevant history.

A history-dependent description needs information beyond the currently specified state, such as past states, inputs, accumulated wear, lagged information, hysteresis, or experience. A production order made now may only change deliveries days later; two materials with the same current applied load may respond differently because of prior loading. A delay can lead to overshoot or oscillation when corrective action responds to outdated conditions.

Identify the relevant historical variables, delay duration or distribution, initial history, and how the past influences the present. A fixed transport delay is one mechanism; hysteresis and learning need not be represented by a single fixed delay. Test whether augmenting the state captures enough history, or whether an explicit memory model is needed. Distinguish delay-induced behavior from uncertainty in the timing of future external events.

<a id="axis-08--classification-guidance"></a>

##### Classification guidance

| Dimension | Record the distinction | Compatible descriptions |
|---|---|---|
| Time | Static versus equilibrium; time grid; event or mode structure | Continuous motor state with discrete dispatch events |
| Linearity | Exact linearity, affine part or approximation; regime/error | Locally linear while globally nonlinear with saturation |
| Uncertainty | Mechanism, input, parameter and observation uncertainty separately; strategic behavior if present | Deterministic mechanical law with probabilistic demand |
| Regime | Reference, perturbations, stability definition, horizon, mode changes | Stable periodic oscillation, or stable response containing transients |
| Memory | Chosen state and conditioning information; delay/history mechanism | Markov after augmenting the state with a delay approximation |

Do not infer any of these descriptors from the others. Classify a specified model and operating regime; for empirical assertions about the referent, explain what evidence establishes the modeled property.

<a id="axis-08--mathematical-foundations"></a>

#### Mathematical foundations

The following model families use eight display formalisms. They encode different relationships, not competing universal definitions. Each example illustrates how to read the equations and relate them to classification without requiring their full solution.

<a id="axis-08--continuous-time-state-space-model"></a>

##### Continuous-time state-space model

A state-space representation organizes dynamics into two relationships: one predicts how the internal state changes; another predicts what can be observed or computed from it. For a tank, the first might describe the changing water level under inflow and drainage, and the second might describe the reading delivered by a level sensor.

<a id="axis-08--axis-08-formula-01"></a>

$$
\dot{x}(t)=f\bigl(x(t),u(t),t;\theta\bigr),\qquad y(t)=g\bigl(x(t),u(t),t;\theta\bigr)
$$

Here $x(t)$ is the state (possibly a vector of several variables), $\dot{x}(t)$ its instantaneous rate of change, $u(t)$ the supplied input, $t$ time, and $\theta$ parameters. The function $f$ specifies the evolution law; $g$ maps state, input, time, and parameters to an output $y(t)$. An output can be a subset of state variables or a quantity computed from them.

**Read it aloud:** at this instant, the current state, input, time, and model parameters determine the rate through $f$; the observation or output is separately determined through $g$.

**Worked example.** A tank with a cross-sectional area of 10 square meters receives 3 cubic meters/minute and discharges 1 cubic meter/minute at a particular operating point. If water level is the state, the modeled instantaneous level change is 0.2 meters/minute. A sensor calibrated in centimeters reports the current level multiplied by 100. The rate law and output relation therefore describe different things. If the outlet flow changes with level, the calculated rate will change as the level changes.

**Use and limits.** A solution also requires an initial state and specified input law or trajectory, with assumptions ensuring well-posed evolution. The choice of state must capture the relevant mechanisms and time horizon. An ordinary derivative model does not automatically represent abrupt resets, random transitions, or history dependence; use appropriate extensions when required.

<a id="axis-08--linear-time-invariant-approximation"></a>

##### Linear time-invariant approximation

A linear state-space model specifies the instantaneous rate as a weighted sum of state components and inputs. If the weights do not change with time, it is time-invariant. This makes it possible to separate contributions and apply algebraic and stability methods in the appropriate domain.

<a id="axis-08--axis-08-formula-02"></a>

$$
\dot{x}(t)=Ax(t)+Bu(t),\qquad y(t)=Cx(t)+Du(t)
$$

| Symbol | Interpretation |
|---|---|
| $A$ | Matrix of how current state variables contribute to their rates of change |
| $B$ | Matrix of how input variables contribute to state changes |
| $C$ | Matrix mapping state to measured or reported outputs |
| $D$ | Matrix representing a direct input contribution to the output |

A matrix is an organized array of coefficients: multiplying it by a vector combines the entries using the weights in its rows. For a single-state, single-input example the matrices reduce to numbers.

**Worked example.** Let $x$ denote the temperature deviation from a reference in degrees Celsius and $u$ the net heating input in degrees Celsius/minute. If $A=-0.2$ per minute, $B=1$, $C=1$ and $D=0$, at $x=5$ degrees and $u=0$ the instantaneous temperature deviation changes at -1 degree/minute and the sensor output is 5 degrees. As the deviation shrinks, the cooling contribution shrinks. The local model predicts decay toward zero under zero input, not a straight-line temperature trajectory.

**Use and limits.** The matrices need compatible units and dimensions. Constants may be specified by known physics, estimated, or obtained by local linearization. The absence of a constant offset assumes a suitable reference or an exactly linear model; affine forms require separate treatment. A linear model near an operating point does not establish globally linear physical behavior.

<a id="axis-08--stochastic-discrete-time-transition"></a>

##### Stochastic discrete-time transition

The preceding deterministic examples give a unique next evolution when conditions are fixed. A stochastic transition model represents possible next states and their probabilities, conditional on the information assumed sufficient to characterize the transition.

<a id="axis-08--axis-08-formula-03"></a>

$$
P(x_{t+1}\mid x_t,u_t,\theta)
$$

$P(\cdot\mid\cdot)$ denotes a probability law conditional on the quantities after the vertical bar. $x_t$ is the state at the current step, $u_t$ the known or selected input, and $\theta$ the specified parameters. The expression represents a distribution over possible next-state values $x_{t+1}$, not the probability of a single unspecified event. It may be implemented with probability masses, densities or a transition kernel, depending on the state space.

**Worked example.** In an illustrative one-minute queue model, there are three waiting customers and exactly one completes service during the next minute. Assume the number of arrivals is zero with probability 0.6 or one with probability 0.4. The next queue size is therefore two with probability 0.6 and three with probability 0.4. These probabilities are stipulated, not empirical claims.

**Use and limits.** Probabilities must be normalized and the transition model must reflect relevant history or latent variables. The conditioning expresses a Markov assumption under the chosen state if no additional history matters once that state and inputs are supplied. Unknown parameters or a noisy observation model require distinct uncertainty treatment; the transition law is not a guaranteed outcome.

<a id="axis-08--hybrid-dynamics-with-modes-and-events"></a>

##### Hybrid dynamics with modes and events

A thermostat example has a continuous temperature state and a discrete mode specifying whether heating is on. Each mode changes the rate of warming or cooling. A transition event changes which rule governs the temperature; the room's temperature need not jump when the mode changes.

<a id="axis-08--axis-08-formula-04"></a>

$$
\dot{x}=f_q(x,u),\qquad q^+=\Delta(q,x,u)\ \text{at specified transition events}
$$

$x$ is the continuous state, $q$ the discrete mode, $f_q$ the rate law associated with mode $q$, and $u$ the input. The superscript $+$ denotes the value immediately following an event (not addition). $\Delta$ specifies the mode update using the prior mode, state, and supplied input at the specified events.

**Worked example.** A model uses 'heater off' and 'heater on' modes. While off, room temperature falls toward the surrounding temperature. At a lower threshold, the switch turns on, and the temperature thereafter follows a heating law. At an upper threshold, the heater turns off. The thresholds determine the event times, which are generally unequal. A single rate law with no mode information cannot describe this switching unless the mechanism is otherwise encoded.

**Use and limits.** The model must specify valid flow conditions, guards triggering mode transitions, priority when events coincide, and any instantaneous changes. Hysteresis (separate on/off thresholds) can avoid rapid switching in the idealization. The equations identify a model family, not a proof that the switch is safe or that mode transitions happen at assumed times.

<a id="axis-08--local-linearization-and-the-stability-test"></a>

##### Local linearization and the stability test

Nonlinear equations may be difficult to analyze directly. A **local linearization** approximates changes near a reference point by the slopes of the nonlinear rate law with respect to state and input. This is analogous to approximating a curved road by its tangent over a short segment. The approximation is intended for small deviations, not an entire trajectory that may move far from the reference.

The linearization of a differentiable nonlinear dynamics model $\dot{x}=f(x,u)$ near $(x^\ast,u^\ast)$ is:

<a id="axis-08--axis-08-formula-05"></a>

$$
\delta\dot{x}\approx A\,\delta x+B\,\delta u,\qquad
A=\left.\frac{\partial f}{\partial x}\right|_{(x^\ast,u^\ast)},\quad
B=\left.\frac{\partial f}{\partial u}\right|_{(x^\ast,u^\ast)}.
$$

Here the star denotes the reference values, $\delta x=x-x^\ast$ and $\delta u=u-u^\ast$ are small deviations, and $\approx$ means an approximation. The derivative matrix $\partial f/\partial x$ (a Jacobian) collects how each component of the rate law changes when each state variable changes slightly with other variables held fixed. Similarly $\partial f/\partial u$ measures local sensitivity to inputs. The vertical bars with subscripts mean evaluate those slopes at the reference point. For a fixed operating point with $f(x^\ast,u^\ast)=0$, the constant rate term vanishes; a linearization about a reference trajectory instead accounts for its own evolution.

**Worked example.** If a nonlinear cooling model has zero net change at the reference temperature and local derivative -0.2 per minute, a small +0.5-degree perturbation has an approximate initial rate of -0.1 degrees/minute at unchanged input. A -0.5-degree perturbation has approximate rate +0.1 degrees/minute. Both local responses point back toward the equilibrium. A large excursion may encounter different slopes or a heater constraint; the approximation must then be reassessed.

For an autonomous smooth model linearized around an equilibrium, the **eigenvalues** of $A$ characterize elementary linear modes of perturbation evolution. Intuitively, each mode's real part indicates its exponential growth or decay rate (the imaginary part, if present, relates to oscillation). If all eigenvalues have strictly negative real parts, local asymptotic stability follows under standard smoothness conditions. A positive real part implies instability under the corresponding linearization theorem conditions. Eigenvalues on the imaginary axis or at zero make this test inconclusive for the nonlinear system; further analysis is needed.

**Use and limits.** Establish that the equilibrium exists with the chosen static input, that the derivative is defined, and that small perturbations remain within the region where the approximation is valid. Local eigenvalue conditions do not prove global stability, constraint satisfaction, safe recovery, or arbitrary switching stability. The same model can be accurate near equilibrium and poor during a large disturbance.

<a id="axis-08--explicit-delay-differential-equation"></a>

##### Explicit delay differential equation

A feedback action may be based on a measurement or command from the past rather than the current state. For example, a reservoir operator may open an upstream valve but the additional water takes time to reach a downstream sensor. If a current-state-only model ignores that travel time, it may predict unrealistically prompt correction.

<a id="axis-08--axis-08-formula-06"></a>

$$
\dot{x}(t)=f\bigl(x(t),x(t-\tau),u(t)\bigr),\qquad \tau>0.
$$

Here $x(t-\tau)$ is the state $\tau$ time units earlier; $\tau>0$ is a specified positive delay; $u(t)$ is the current input. The rate law depends on the present state and explicitly on a past state.

**Read it aloud:** the current rate of change depends in part on what the state was a fixed time ago.

**Worked example.** A simplified temperature controller acts on the measured temperature from 30 seconds earlier because of an assumed sensor/communication delay. At the present instant the room may have already warmed past its target; a correction based on the earlier value can continue heating unnecessarily. An explicit-delay model distinguishes this from immediate feedback.

**Use and limits.** Solving the fixed-delay form generally requires an initial history on an interval of length $\tau$, not just an initial value. Real delays may vary or affect inputs rather than states; hysteresis and accumulated wear may require other mechanisms. Delays can alter stability and transients, but do not necessarily cause oscillation or instability.

<a id="axis-08--continuous-stochastic-dynamics"></a>

##### Continuous stochastic dynamics

A continuous-time stochastic differential equation can represent a state driven by a systematic rate and a random fluctuation. A model of an asset's temperature, concentration or position might have a predictable tendency but also unresolved short-timescale disturbances. Rather than stipulating an identical perturbation on every path, the model describes a distribution of trajectories.

<a id="axis-08--axis-08-formula-07"></a>

$$
dx_t=f(x_t,u_t,t)\,dt+G(x_t,t)\,dW_t,
$$

This is an Itô stochastic differential equation. $dx_t$ expresses an infinitesimal stochastic change; $f(x_t,u_t,t)\,dt$ is the drift contribution over an infinitesimal time interval. $G(x_t,t)$ determines the intensity and direction of the random increments, and $W_t$ is a Wiener process (standard Brownian noise of appropriate dimension). In a scalar case, increments over a time interval of length $\Delta t$ have mean zero and variance $\Delta t$, with independent non-overlapping increments; the noise scale therefore grows in proportion to $\sqrt{\Delta t}$, not $\Delta t$.

**Worked example.** In an illustrative short-interval model using a constant scalar drift of 0.2 units/minute and a constant noise intensity of 0.5 units per square root of a minute, the change over one minute has expected value 0.2 units and standard deviation 0.5 units under the stated Wiener model. Different sample paths can be above or below that mean. Over other intervals the drift and noise contributions scale differently.

**Use and limits.** The equation requires a defensible noise process, regularity, units, initial distribution and appropriate interpretation. Wiener-driven fluctuations are an abstraction, not a universal representation of all epistemic uncertainty, strategic responses, or correlated disturbances. A stochastic model can be useful while the assumed diffusion law remains approximate; test it against relevant data and time scales.

<a id="axis-08--hybrid-transition-with-state-reset"></a>

##### Hybrid transition with state reset

Some events change not only a mode but also a modeled continuous state discontinuously. An idealized bouncing ball switches from free flight at contact with the ground, and its vertical velocity immediately after impact differs from the velocity immediately before impact. Position may remain continuous at the instant of impact. A hybrid model can explicitly record which changes occur.

<a id="axis-08--axis-08-formula-08"></a>

$$
(q^+,x^+)=\bigl(\Delta(q,x),\,R_{q\to q^+}(x)\bigr)
\quad\text{when }(q,x)\in\mathcal{G},
$$

$\mathcal{G}$ is the guard set: the state/mode combinations that enable a transition. $\Delta$ specifies the next discrete mode. $R_{q\to q^+}(x)$ specifies the state reset from the old mode to the new one. The superscripts $+$ indicate the post-transition values of the mode and state.

**Worked example.** For an illustrative bouncing ball at ground contact with incoming vertical velocity -4 meters/second and a restitution factor of 0.75, the reset may set the post-impact velocity to +3 meters/second, while vertical position remains at ground level. The next flow trajectory follows the post-impact evolution. The guard must also specify motion toward the ground to avoid treating an upward-moving ball at the same position as a new impact.

**Use and limits.** The model must state guards, resets, admissible continuous flows, event ordering, and behavior if repeated events occur rapidly. Real impacts are not truly instantaneous; the reset is an idealization suited to some scales. For power electronics or autonomous vehicles, omitted guards and resets can invalidate transient predictions even when the continuous-mode equations are correct.

<a id="axis-08--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

| Inquiry | Candidate model or method | Qualification |
|---|---|---|
| Motion and transient control margins | ODE/state-space models, local linearization, nonlinear stability analysis | Specify reference, perturbations and operating envelope; see [Axis 10](#axis-10) |
| Wait times and resource utilization | Discrete-event simulation, queueing or sampled models | Specify service/arrival mechanisms, event timing and input uncertainty |
| Infrastructure accumulation over long horizons | Stock/flow, time-discretized scenarios, decision rules | Choose scale and aggregation, see [Axis 5](#axis-05) and [Axis 7](#axis-07) |
| Mode changes plus physical evolution | Hybrid automata, co-simulation | Document interface timing, guards, resets and numerical accuracy; see [Axis 6](#axis-06) |
| Uncertain dynamics or adaptive actors | Stochastic processes, interval reachability, agent-based or game models | Identify uncertainty and decision assumptions; see [Axis 9](#axis-09), [Axis 13](#axis-13) |

Selecting a model family is not equivalent to certifying its predictive validity. Validate assumptions, parameter values, data adequacy, numerical error, and the range for intended use. System trajectories depend on flows across the chosen boundary, and unmodeled environment changes can invalidate an apparently successful dynamical model.

<a id="axis-08--worked-classifications"></a>

#### Worked classifications

<a id="axis-08--case-automated-elevator"></a>

##### Case: automated elevator

For a service-performance and safety inquiry, define the scope as car, motor, doors, control logic, and passenger arrival interactions. Use motor position and velocity as continuous states, door/dispatch logic as discrete modes, and queue sizes as event-updated variables. Passenger arrivals can be modeled probabilistically for waiting-time assessment. A local linear motor-control model may be useful near a nominal operating point and nonlinear saturation may matter near limits.

| Facet | Defensible candidate | Qualification/evidence needed |
|---|---|---|
| 8.1 | 8.1.2 continuous-time, 8.1.4 discrete-event, 8.1.5 hybrid | Interlocks, arrival/service events and motion law; specify guards/resets. A static capacity estimate is insufficient for timing and safety scenarios. |
| 8.2 | 8.2.1 local linear/affine approximation; 8.2.2 nonlinear (e.g. saturation) | Establish error and validity range of approximation; distinguish plant from controller. |
| 8.3 | 8.3.1 deterministic motion law under specified inputs; 8.3.2 stochastic arrivals | Define uncertainty source and arrival model assumptions. |
| 8.4 | 8.4.1 stability as scoped claim or requirement; 8.4.3 transient qualification after command changes; 8.4.5 mode switching | State-test evidence required for stability; do not label normal acceleration as instability. |
| 8.5 | 8.5.1 Markov under adequate state; alternatively 8.5.2 delay/history-dependent | Include mode, queue and relevant timer state, or explicitly represent communication delay. |

A hybrid/discrete-event co-simulation can capture motion, queues, failures and interlocks, if its equations and failure scenarios are supported. The table is illustrative, not certification of a real elevator.

<a id="axis-08--contrasting-case-sampled-watershed-storage"></a>

##### Contrasting case: sampled watershed storage

An analyst may model water storage with daily discrete-time updates and uncertain rainfall inputs, use a continuous-time description for peak inflow routing, and model operating-rule thresholds as regime switches. Seasonal variation may produce recurring cycles, and drought can shift input distributions. The same referent receives different model descriptors because the inquiries and scales differ. None automatically proves chaos, instability, or poor engineering performance; the relevant evidence must support each distinct assertion.

<a id="axis-08--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| Static modeling means the system is at equilibrium. | A static snapshot can represent a changing system; equilibrium is a property of specified dynamics. |
| Continuous time requires every state variable to be continuous. | Time domain and state space differ; events or jumps can coexist with continuous time. |
| A deterministic model is always predictable. | Unknown initial conditions, sensitivity, parameters, or computational limits can restrict prediction. |
| Feedback necessarily makes a system nonlinear. | Linear feedback systems exist; examine the mathematical relationships. |
| Stable means the state must converge. | Staying near a reference differs from tending toward it. |
| A transient proves instability. | Stable systems may have significant transients after disturbances. |
| Irregular motion proves chaos. | Noise, switching, or omitted inputs can generate irregularity; chaos requires scoped dynamical evidence. |
| Markov means that nothing about the past matters. | The chosen state may encode relevant history; no additional history is needed conditional on that state. |

<a id="axis-08--minimum-classification-record"></a>

#### Minimum classification record

- Referent, inquiry, boundary, relevant resolution and observed configuration.
- State definition, inputs, disturbances, parameters, outputs and initial-state/history assumptions.
- Time domain, step size or event rules, model family, operating envelope.
- Linearity or approximation status, uncertainty sources and representation, strategic assumptions if applicable.
- Reference trajectory/equilibrium, stability notion, disturbance domain, observed or predicted regime, mode transitions and resets.
- Delay/memory description; numerical accuracy, parameter and model uncertainty, validation range, evidence and limitations.

Record separate claims for distinct properties even when they share a controlled compound descriptor. 

<a id="axis-08--references"></a>

#### References

References: [R11](#chapter-23--r11) (analysis), [R12](#chapter-23--r12) (model representations), [R26](#chapter-23--r26) (system dynamics/stock-flow models). The numerical examples are hypothetical; the original equations are retained and qualified rather than replaced.

<a id="axis-09"></a>

### Axis 9. Complexity, emergence, and adaptation


[Facet contracts](#appendix-facet-contracts--axis-9) · [Cross-axis review](#appendix-cross-axis-review--axis-9) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *What makes whole-system behavior difficult to infer from parts, and how do new collective behaviors arise?*

**On this page**

- [Conceptual introduction](#axis-09--conceptual-introduction)
- [Scope and distinctions](#axis-09--scope-and-distinctions)
- [Classification hierarchy](#axis-09--classification-hierarchy)
- [Mathematical foundations](#axis-09--mathematical-foundations)
- [Analytical implications and related axes](#axis-09--analytical-implications-and-related-axes)
- [Worked classifications](#axis-09--worked-classifications)
- [Common misconceptions](#axis-09--common-misconceptions)
- [Minimum classification record](#axis-09--minimum-classification-record)
- [References](#axis-09--references)

**Classification facets:** [9.1 Structural and interaction complexity](#axis-09--91-structural-and-interaction-complexity) · [9.2 Behavioral complexity](#axis-09--92-behavioral-complexity) · [9.3 Adaptive characteristics](#axis-09--93-adaptive-characteristics) · [9.4 Emergence and collective effects](#axis-09--94-emergence-and-collective-effects)

<a id="axis-09--conceptual-introduction"></a>

#### Conceptual introduction

Complexity is multidimensional. It can involve number/diversity of elements, nonlinear coupling, feedback, adaptive agents, uncertainty, and changing structures. A complicated engineered mechanism can be demanding to design yet tractable by decomposition; a smaller adaptive social network may be harder to predict.

Complexity is not simply the number of parts in a system. A machine with many precisely constrained components can be complicated to construct yet its behavior can be explained from a well-specified decomposition. A smaller network of adaptive participants can be difficult to predict because responses alter other responses, interactions accumulate, and system-level outcomes depend on the collective pattern. Complexity concerns why that inference becomes challenging for a stated question.

Emergence describes properties or patterns of the whole that arise through interactions rather than being usefully attributed to each constituent in isolation. A traffic wave can form as successive drivers adjust to nearby vehicles; no one driver needs to reproduce the entire wave. Adaptation concerns change in the parameters, rules or strategies governing responses under experience or selection, rather than any change of state. The four facets separate structural, behavioral, adaptive and collective characteristics and should not be compressed into a single complexity score.

<a id="axis-09--scope-and-distinctions"></a>

#### Scope and distinctions

The classification is contextual to the chosen constituent decomposition, relationship, timescale, state representation and inquiry. Distinguish [Axis 5](#axis-05) (resolution and extent), [Axis 6](#axis-06) (structure), [Axis 8](#axis-08) (formal dynamical behavior), [Axis 11](#axis-11) (change of configuration over time) and [Axis 13](#axis-13) (knowledge limitations). An inability to predict can arise from weak evidence without establishing a particular emergent mechanism. As the existing taxonomy emphasizes, there is no universal scalar measure of complexity; any measure below addresses a specific property.

**Cross-axis consistency.** Use a common structural metric record if a count, graph density or hierarchy has already been described under Axes 5–6. A small network may have richly adaptive behavior, whereas a large regular network may be decomposable. Historical origin (1.1.3/1.3.3), emergence during operation (9.4), learning at an agent (10.2.3), and evolutionary configuration change (11.2) can be linked to a particular mechanism but are not interchangeable. See the [facet contracts for Axis 9](#appendix-facet-contracts--axis-9) and [cross-axis comparisons](#appendix-cross-axis-review--axis-9).

<a id="axis-09--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Complexity and emergence**

<a id="axis-09--91-structural-and-interaction-complexity"></a>

##### 9.1 Structural and interaction complexity

Structural and interaction complexity concerns the number and diversity of relevant constituents, their relationship types, connectivity, loops, distribution and interdependence across scales. These features can complicate decomposition and make indirect effects significant. High component variety and high connectivity are different properties; a sparse network with heterogeneous node types may have substantial component complexity, and a few mutually dependent elements may exhibit significant interaction complexity. State the considered layer, scope and evidence rather than deriving behavior automatically from node or edge counts.

<a id="axis-09--911-low-connectivitylow-variety"></a>

###### 9.1.1 Low-connectivity/low-variety

**Definition.** Relevant connections and/or constituent-type variety are low relative to a named comparison convention; few nodes alone does not establish either.

A simple tank with an inlet and outlet can be represented using a small number of relationships for a water balance; an isolated task group may have only a few significant interfaces. Specify the granularity, type variety and connectivity criterion rather than using a universal size cutoff. Low connectivity need not mean low constituent variety, or vice versa; the compound label requires qualification. A small nonlinear system can be dynamically complex despite a simple structural representation.

<a id="axis-09--912-high-component-complexity"></a>

###### 9.1.2 High-component complexity

**Definition.** Many component types or interfaces must be understood, yet a tractable decomposition or integration model may remain useful.

A mechanical watch contains many precisely fitted parts and relationships. Designing and assembling it requires knowledge of each component and interface, but its nominal operation can often be derived from specified mechanisms. Identify component count, diversity, interface types and what decomposition can explain. The classification concerns structural burden; it does not prove predictability under failure, tight coupling, or emergent behavior. Complexity can change when omitted physical or organizational layers are included.

<a id="axis-09--913-highly-interconnectednetworked"></a>

###### 9.1.3 Highly interconnected/networked

**Definition.** Numerous interacting dependencies, feedback loops or indirect pathways characterize the relevant network.

A supply network may link suppliers, inventory, customer demand and financial commitments; disruptions can have indirect effects through multiple paths. A densely connected graph or a network with consequential feedback loops can make analysis more demanding. Specify the relationship and direction, actual connectivity and salient dependencies. Many edges alone do not demonstrate high causal coupling, loop effects or risk propagation; analyze capacity, buffers, timing and observed mechanisms. Structural paths can also increase redundancy or alternative opportunities.

<a id="axis-09--914-multi-scaleinterdependent"></a>

###### 9.1.4 Multi-scale/interdependent

**Definition.** Important interactions couple processes and outcomes at different levels of organization, extent or time.

In ecosystems local organism interactions can influence population and landscape patterns; aggregate conditions in turn affect local resources. A regional infrastructure failure can alter local equipment loading, which changes the regional response. Identify the scales, aggregation or disaggregation relationships, causal pathways and relevant timescales. A list of nested units alone does not establish multiscale interdependence. Demonstrate why behavior at one scale cannot be adequately assessed without the other for the inquiry.

<a id="axis-09--92-behavioral-complexity"></a>

##### 9.2 Behavioral complexity

Behavioral complexity concerns the difficulty of deriving relevant trajectories, outcomes or collective behavior from a description of elements and interactions. It can depend on nonlinearities, feedback, history, adaptive responses and regime transitions. The labels are relative and not a universal ladder: complicated structures may yield simple output patterns; highly nonlinear mechanisms may be predictable in a stated regime. Record the target behavior, comparison model, time horizon, and evidence supporting claims about decomposition, interactions or transitions.

<a id="axis-09--921-simpleregular"></a>

###### 9.2.1 Simple/regular

**Definition.** Relevant behavior is regular enough to be described or predicted adequately by a comparatively simple representation in the stated regime.

A steady flow through a controlled tank under nearly constant conditions may be explained by a small balance model; a routine repetitive task may follow a schedule adequately for capacity estimates. Specify variables, conditions, prediction accuracy and horizon; regularity in normal operation may fail during disturbances. The label is not an intrinsic claim that the system is trivial, always linear or safe, or that all internal mechanisms have been explained.

<a id="axis-09--922-complicated-but-decomposable"></a>

###### 9.2.2 Complicated but decomposable

**Definition.** Behavior requires detailed constituent or interface analysis yet remains adequately explicable through useful decomposition and integration.

A sophisticated mechanical instrument can depend on many interacting parts, but known component laws, interfaces and boundary conditions may support reliable predictions over a specified range. Identify the decomposition, constituent models and evidence that their integration achieves the intended accuracy. “Complicated” does not mean unimportant or infallible; deviations, hidden coupling or changed conditions may expose mechanisms not captured by decomposition. Model tractability is relative to the question and available methods.

<a id="axis-09--923-complexemergent"></a>

###### 9.2.3 Complex/emergent

**Definition.** Relevant whole-level behavior is strongly conditioned by interactions, history, context or adaptation beyond isolated component descriptions.

In traffic, interactions among drivers and road conditions can form congestion waves which cannot be predicted from a single driver's motion in isolation. Reciprocal adjustments may change the local conditions governing later decisions. Identify the whole-level property, constituent interactions, alternatives and evidence that the cross-constituent mechanism contributes to it. The description may still be approachable by mechanistic models or aggregate regularities; emergent does not mean inherently inexplicable, random or mathematically chaotic.

<a id="axis-09--924-near-criticaltransitioning"></a>

###### 9.2.4 Near critical/transitioning

**Definition.** Behavior is sensitive to approaching or crossing specified thresholds, regime transitions or critical conditions.

A queue near capacity may show rapidly increasing delay when small changes push demand close to service limits; an ecological process may transition between regimes under changing conditions. These illustrate threshold sensitivity but not necessarily a formal critical point, bifurcation or phase transition. Specify the control variable, operating regime, transition evidence and relevant response. If a mathematically defined critical state is asserted, supply an appropriate criterion and model. A sharp change alone does not prove universal tipping behavior or instability.

<a id="axis-09--93-adaptive-characteristics"></a>

##### 9.3 Adaptive characteristics

Adaptation is change in behavior-generating parameters, decision policies, relationships or composition in response to experience, interaction or selection. Ordinary state changes under a fixed rule do not necessarily count as adaptation. A fixed controller may adjust its action to a changing measured input without altering its policy; an adaptive controller adjusts its own parameter estimates or control settings. Specify what changes, what causes the update, the relevant horizon, purpose if any, and evidence of the update mechanism.

<a id="axis-09--931-nonadaptive"></a>

###### 9.3.1 Nonadaptive

**Definition.** Relevant behavior-generating rules or settings remain fixed with respect to experience over the declared scope and horizon.

A nonadaptive thermostat may change its heating command as temperature varies while retaining fixed thresholds and logic. A mechanical linkage responds to forces but may not change its response law under ordinary operation. State the rule being considered, the comparison horizon and whether damage, maintenance or replacement is outside scope. Nonadaptive does not mean static, unregulated or insensitive to inputs; uncertainty over whether settings change should remain an unresolved assertion rather than proof of no adaptation.

<a id="axis-09--932-parameter-adaptive"></a>

###### 9.3.2 Parameter-adaptive

**Definition.** Internal tuning parameters or settings change through a specified operating-feedback or adjustment mechanism.

An adaptive regulator may adjust coefficients based on measured response rather than use fixed gains; a replenishment system might revise reorder parameters as demand estimates change. Specify the adjusted parameter, update rule, experience/input history, constraints and evidence of actual setting changes. A fluctuating command from an unchanged control law is not parameter adaptation. The updated setting does not necessarily improve performance, establish learning, or alter the system's structure.

<a id="axis-09--933-learningagent-adaptive"></a>

###### 9.3.3 Learning/agent-adaptive

**Definition.** Individual or collective agents modify decision policies or strategies on the basis of experience or interaction.

A dispatch policy may learn how to allocate vehicles from past operating outcomes; participants in a market may revise their strategies in response to changing incentives and competitors. Identify the agent, policy or decision rule, information and feedback, update mechanism, and constraints. Distinguish selecting a different action using a fixed pre-existing policy from changing the policy itself. Learning can be maladaptive or context-specific; do not infer increased competence without performance evidence.

<a id="axis-09--934-self-organizingevolutionary"></a>

###### 9.3.4 Self-organizing/evolutionary

**Definition.** System-level structure, membership or rules develop through local interactions, adaptation or selection without necessarily a central blueprint.

A community of interacting organisms may change composition through differential survival and reproduction; a decentralized technology ecosystem may develop new participation patterns as local variants are retained or abandoned. Identify the units, mechanism of variation and retention or self-organizing interaction, and timescale. Self-organization and evolutionary selection are related but not equivalent: an emergent physical pattern need not undergo generational selection. Planned reconfiguration can coexist with local emergence and should be separately documented.

<a id="axis-09--94-emergence-and-collective-effects"></a>

##### 9.4 Emergence and collective effects

Collective effects concern how properties at the level of the whole relate to contributions of constituents and interactions. Additive aggregation, synergistic outcomes, unforeseen behavior and patterned emergence identify different relationships; none is inherently beneficial or harmful. Define the whole-level property and a baseline for isolated or alternative constituent behavior. Examine interaction and observation mechanisms rather than treating emergence as a catch-all for unexplained outcomes.

<a id="axis-09--941-aggregate"></a>

###### 9.4.1 Aggregate

**Definition.** A whole-level property is well approximated by adding or otherwise combining specified constituent contributions under a justified aggregation rule.

Total inventory may be obtained by summing stores across warehouses when counts refer to compatible products and times; total load may be computed from component contributions under consistent accounting. Specify units, overlap, dependencies and the aggregation mapping. Additive totals can conceal local distribution and limits; a sum of individual reliability or welfare scores is not necessarily meaningful. This descriptor concerns a property under a scope, not the absence of emergence in all other properties.

<a id="axis-09--942-synergistic"></a>

###### 9.4.2 Synergistic

**Definition.** Constituent interactions create or enhance a specified capability beyond what the chosen isolated-contribution baseline provides.

A coordinated sensor array can reveal spatial patterns unavailable from an individual sensor; several specialized teams can deliver a service that no team delivers alone. State the capability, reference baseline, interface conditions and evidence of incremental benefit or qualitatively new outcome. Additional components or larger capacity alone need not demonstrate synergy; compare the interaction-dependent contribution against the appropriate alternative. Synergy in one function can coexist with adverse effects elsewhere.

<a id="axis-09--943-unexpectedunintended"></a>

###### 9.4.3 Unexpected/unintended

**Definition.** Interaction, feedback or adaptation produces an outcome not anticipated or intended from a documented perspective.

A policy that improves one local target may induce participants to change behavior in a way that worsens another outcome. The resulting effect may be beneficial, detrimental or neutral. Specify who did not expect or intend it, the reference design or forecast, observed outcome, and plausible interaction mechanism. Unexpectedness is relative to prior expectations; it is neither proof of fundamentally irreducible emergence nor a guarantee that no observer anticipated the effect.

<a id="axis-09--944-pattern-forming"></a>

###### 9.4.4 Pattern-forming

**Definition.** Collective spatial, temporal or organizational regularities arise from local constituent interactions or rules.

Flocking can produce coherent group motion from locally responding agents, and traffic waves can arise from linked speed adjustments. The macro-pattern may be stable even though individual states or members change. Identify the pattern, micro-level interaction mechanism, relevant external forcing and evidence that the pattern is generated or sustained by those interactions. A pattern simply imposed by a central schedule or external periodic signal calls for a different explanation; pattern formation can occur without adaptation or chaos.

<a id="axis-09--classification-guidance"></a>

##### Classification guidance

Use facet-specific descriptions and evidence: a transport network may be highly interconnected (9.1.3), exhibit congestion waves in some regimes (9.2.3, 9.4.4), and use fixed driver-policy approximations (9.3.1) for a particular model. Distinguish additive accounting, synergistic capability and unexpected consequences through explicit outcome baselines. Connectivity or entropy values in the formal treatments below measure specific quantities, not a general complexity ladder or proof of emergence.

<a id="axis-09--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Directed-graph density](#axis-09--directed-graph-density) · [Agent-level updates and macro-patterns](#axis-09--agent-level-updates-and-macro-patterns) · [Policy learning or adaptation](#axis-09--policy-learning-or-adaptation) · [Lyapunov exponent and sensitive dependence](#axis-09--lyapunov-exponent-and-sensitive-dependence) · [Shannon entropy of a distribution](#axis-09--shannon-entropy-of-a-distribution)

<a id="axis-09--directed-graph-density"></a>

##### Directed-graph density

**Intuition.** Density asks what fraction of all possible direct connections is present. It helps compare connection patterns when the graph convention is the same.

For a simple directed graph without self-links, density can be written:

<a id="axis-09--axis-09-formula-01"></a>

$$
\rho=\frac{m}{n(n-1)}
$$

where **m** is the number of directed edges and **n** the number of nodes. This measures one structural property—not system complexity as a whole.

**How to read it.** $n$ is the node count and $m$ the number of directed edges. In a simple loop-free directed graph with $n\ge 2$, each node can point to $n-1$ other nodes, yielding $n(n-1)$ possible directed edges. $\rho$ divides actual by possible and lies between zero and one.

**Illustration.** A 4-node network has $4\times3=12$ possible directed edges. If 6 exist, density is $6/12=0.5$. If arranged differently, the same 6 edges could create a bottleneck or leave a node isolated.

**Use and limits.** Density is a structural descriptor at the chosen node granularity and relation type; undirected graphs, self-loops and multigraphs need different conventions. A high density is not proof of complex dynamics, high coupling strength, or efficient coordination.

<a id="axis-09--agent-level-updates-and-macro-patterns"></a>

##### Agent-level updates and macro-patterns

**Intuition.** Collective patterns can arise because individual agents respond to their surroundings. Rather than specifying the collective pattern directly, an agent model specifies local decisions and then observes the resulting whole.

A simple agent-based model expresses local state and interaction rules:

<a id="axis-09--axis-09-formula-02"></a>

$$
x_i(t+1)=f_i\bigl(x_i(t),\{x_j(t):j\in N_i(t)\},u_i(t),\xi_i(t)\bigr),
$$

with $N_i(t)$ the neighbors of agent $i$ and $\xi_i$ exogenous or stochastic influences. A macro-observable might be an aggregation $M_t=H(x_1(t),\ldots,x_n(t))$. Emergence should be tested by the relationships between the micro-model, macro-observable, and evidence—not asserted because this equation has many agents.

**How to read it.** $x_i(t)$ is agent $i$'s state at time $t$; $N_i(t)$ lists its current neighbors, so the braces collect their states. $u_i(t)$ denotes relevant inputs, $\xi_i(t)$ outside or random influences, and $f_i$ the local update rule. Together they determine the agent's next state. In the inline expression $M_t=H(x_1(t),\ldots,x_n(t))$, $H$ measures a whole-population property.

**Illustration.** Three agents start with values 0, 3 and 6. If each simultaneously updates to the mean of all three values, each next value is 3. Their average stays 3, but their disagreement falls from a range of 6 to zero. More local interaction rules can produce very different patterns. Sequential updates may also differ from simultaneous ones.

**Use and limits.** Specify neighborhood, update schedule, inputs, stochastic assumptions and macro-observable. Use simulation or analysis to test whether the local rules explain observations, not as evidence of emergence just because many agents are represented.

<a id="axis-09--policy-learning-or-adaptation"></a>

##### Policy learning or adaptation

**Intuition.** An agent changing an action in response to a new input is not necessarily learning. Learning changes the rule or policy by which it selects future actions.

If agents learn, their policy may update as:

<a id="axis-09--axis-09-formula-03"></a>

$$
\pi_{i,t+1}=\mathcal{U}\bigl(\pi_{i,t},\,\mathcal{D}_{i,0:t}\bigr),
$$

where $\mathcal{D}_{i,0:t}$ is information or experience available to the agent. The update rule, exploration behavior, and organizational constraints determine whether the resulting dynamics are learning, adaptation, strategic response, or drift.

**How to read it.** $\pi_{i,t}$ is the policy (a mapping from information to choices) of agent $i$ at time $t$; $\mathcal D_{i,0:t}$ is its experience or data up to then. $\mathcal U$ is an update rule, returning a new policy. The data history may be summarized if the summary preserves what the learner needs.

**Illustration.** Suppose a dispatch agent estimates travel time as 10 minutes and observes 14 minutes. A simple learner assigns weight 0.25 to that observation: the updated estimate becomes $0.75(10)+0.25(14)=11$ minutes. If the estimate is part of route-choice policy, the same inputs can now yield a different action. Merely choosing another route under unchanged rules is not the same claim.

**Use and limits.** This is an abstract learning form. Specify what changes, the feedback and update rule, and whether the change improves a defined outcome. Learning need not produce improvement; selection, exploration, external rule changes and random drift may be different mechanisms.

<a id="axis-09--lyapunov-exponent-and-sensitive-dependence"></a>

##### Lyapunov exponent and sensitive dependence

**Intuition.** Two initially almost identical trajectories can become different. The question is whether infinitesimal errors grow or shrink at an average exponential rate in the modeled dynamics.

For a deterministic differentiable dynamical system where the limit exists, a largest Lyapunov exponent describes asymptotic growth of infinitesimal perturbations:

<a id="axis-09--axis-09-formula-04"></a>

$$
\lambda_{\max}=\lim_{t\to\infty}\frac{1}{t}
\log\!\left(\frac{\|\delta x(t)\|}{\|\delta x(0)\|}\right).
$$

A positive exponent is evidence of sensitive dependence in the modeled regime, not a universal criterion for social complexity, and estimation from finite noisy data is difficult.

**How to read it.** $\delta x(0)$ is a nonzero infinitesimal starting perturbation and $\delta x(t)$ its evolution under the tangent dynamics; double bars denote a chosen norm, or size. The ratio is dimensionless. The logarithm (natural log in the usual rate convention) turns multiplicative growth into additive growth; dividing by elapsed time gives a rate. The limit represents long-time behavior. For the largest exponent, use a perturbation direction capturing maximal asymptotic growth, not an arbitrary invariant direction that may probe a smaller exponent.

**Illustration.** If a hypothetical tangent perturbation grows exactly as $\lVert\delta x(t)\rVert=\lVert\delta x(0)\rVert e^{0.2t}$ with time in seconds, the log ratio is $0.2t$, so the exponent is $0.2$ per second. Its small-signal doubling time is about $0.693/0.2=3.47$ seconds.

**Use and limits.** This estimates asymptotic infinitesimal sensitivity under specified differentiable dynamics and conditions where the limit exists. Finite perturbations can saturate, cross regimes, or leave the domain. Positive divergence alone need not establish chaos (for example unbounded unstable growth); do not infer organizational chaos from everyday unpredictability.

<a id="axis-09--shannon-entropy-of-a-distribution"></a>

##### Shannon entropy of a distribution

**Intuition.** If possible outcomes have similar probabilities, knowing the outcome beforehand is harder than when one outcome is nearly certain. Entropy quantifies that uncertainty for a specified alphabet and distribution.

For a discrete distribution of specified states, Shannon entropy is:

<a id="axis-09--axis-09-formula-05"></a>

$$
H(X)=-\sum_{k}p_k\log p_k.
$$

This measures uncertainty in **that distribution** given the chosen state alphabet. It is not, by itself, a complete complexity measure; maximal randomness can have high entropy without meaningful organized structure.

**How to read it.** $X$ is a discrete random variable with states indexed by $k$ and probabilities $p_k$ that sum to one. Each term $-p_k\log p_k$ weights the state's surprise by its chance of occurrence; their sum is expected surprise. Adopt the convention $0\log 0=0$. Logarithm base 2 measures bits; natural logarithms measure nats.

**Illustration.** A fair binary signal has probabilities $0.5,0.5$. In bits, each log is $-1$, and entropy is $-0.5(-1)-0.5(-1)=1$. If it always produces the same value, entropy is 0. A perfectly random signal may thus have high entropy without meaningful functional organization.

**Use and limits.** Specify state partition, sampling and estimated probability distribution; compare only compatible entropy conventions. Entropy is not a universal measure of structural organization, emergence or forecastability across all timescales; sequential dependence may require a model of entropy rate.

<a id="axis-09--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

**Caveats.** “Simple → complicated → complex → chaotic” should not be used as an inevitable maturity ladder. **Chaos** has a precise meaning in dynamical systems and should not be equated with organizational disorder. The Cynefin framework, when used, classifies decision situations/context rather than serving as a universal physical taxonomy. **Emergence** is not evidence of magic or irreducibility in every sense; it often reflects differences in level of description.

**Optional diagnostics.** Network density, degree distribution, coupling strength, feedback loop structure, entropy-like measures, sensitivity, and adaptation rates can illuminate particular sources of complexity. There is **no universal scalar complexity score** accepted for every type of system.

**Analytical implications.** Start with causal-loop and interaction maps, network analysis, sensitivity testing, and mechanisms. For adaptive populations, use agent-based simulation or evolutionary/game-theoretic approaches; for critical transitions, use stress scenarios and nonlinear stability analysis. Avoid relying solely on average-case forecasts.

A high part count is not sufficient evidence of complex behavior. An engineered clock may be structurally intricate but comparatively predictable when component dynamics and tolerances are known. A small group of competing agents can be behaviorally complex if actions change one another's incentives, information, and beliefs. Complexity should be characterized along **structural** (heterogeneity, connectivity, modularity), **dynamical** (feedback, nonlinearity, instability, path dependence), **adaptive** (learning and selection), and **epistemic** (limits of data, inference, and forecast) dimensions.

![Local pedestrian interactions producing a group-scale pattern, without requiring each individual to have the group pattern.](../img/axes/10-emergence.png)

*Figure 10. Schematic micro-to-macro explanation of an emergent pattern. The mechanism and evidence must be specified, and a macro-pattern alone is not proof of adaptation or chaos.*

**Emergence** is especially easy to misuse. It means that a pattern or capability of a whole is meaningfully described at a higher level than the micro-interactions from which it arises; it does not automatically mean that lower-level mechanisms are unknowable. Traffic waves can emerge from locally interacting drivers, and an organization's norms can emerge from repeated decisions without central specification. The important question is whether a macro-level model captures a robust regularity that explains or predicts something not readily visible from the description of one isolated element.

**Adaptation** needs a defined unit of learning: controller parameters, individual agent policies, population frequencies, organizational rules, or structure. A self-adjusting thermostat is parameter-adaptive under a narrow definition, but does not entail evolving institutions. Near a critical transition, small disturbances can cause large changes, but not every nonlinear threshold is a mathematically proven phase transition.

<a id="axis-09--worked-classification"></a>

<a id="axis-09--worked-classifications"></a>

#### Worked classifications

**Worked classification.** A large warehouse with fixed routing rules may be complicated but decomposable. Adding adaptive congestion-aware robots and strategic external suppliers creates co-evolving behavior; an agent-based or network model may then reveal bottlenecks or unexpected cycles that an average-throughput model misses.

<a id="axis-09--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A system is complex because its node count or graph density is large. | Counts and topology are structural diagnostics; behavioral mechanisms and conditions need separate evidence. |
| A surprising output or irregular path proves emergence or chaos. | Specify the macro-pattern, micro-interactions, anticipating observer and appropriate dynamical criterion. |
| Changing actions in response to new observations proves learning. | A fixed policy may choose different actions. Adaptation requires evidence of change to the policy, parameter, structure or population mechanism. |

<a id="axis-09--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** which complexity dimension is asserted, spatial and temporal scale, proposed emergence mechanism, evidence of adaptation, observed macro-pattern, sensitivity to initial conditions or policies, and limits of prediction.

<a id="axis-09--references"></a>

#### References

References: \[[R7](#chapter-23--r7), [R11](#chapter-23--r11), [R12](#chapter-23--r12)\].

---

<a id="axis-10"></a>

### Axis 10. Control, agency, autonomy, and governance


[Facet contracts](#appendix-facet-contracts--axis-10) · [Cross-axis review](#appendix-cross-axis-review--axis-10) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *Who or what regulates the system, makes decisions, sets objectives, and holds authority?*

**On this page**

- [Conceptual introduction](#axis-10--conceptual-introduction)
- [Scope and distinctions](#axis-10--scope-and-distinctions)
- [Classification hierarchy](#axis-10--classification-hierarchy)
- [Mathematical foundations](#axis-10--mathematical-foundations)
- [Analytical implications and related axes](#axis-10--analytical-implications-and-related-axes)
- [Worked classifications](#axis-10--worked-classifications)
- [Common misconceptions](#axis-10--common-misconceptions)
- [Minimum classification record](#axis-10--minimum-classification-record)
- [References](#axis-10--references)

**Classification facets:** [10.1 Control structure](#axis-10--101-control-structure) · [10.2 Decision agency](#axis-10--102-decision-agency) · [10.3 Operational autonomy](#axis-10--103-operational-autonomy) · [10.4 Governance and institutional authority](#axis-10--104-governance-and-institutional-authority)

<a id="axis-10--conceptual-introduction"></a>

#### Conceptual introduction

Four separate concepts often get conflated here: **control mechanism** (how behavior is regulated), **agency** (capacity for action or choice), **autonomy** (degree of independent operation within bounds), and **governance** (legitimate authority, accountability, and rule-making). They should be separate subfields in a machine-readable taxonomy.

A system can regulate its own condition without having decision authority over its operating environment. A heating controller changes an action based on room temperature; a person or supervisory system may select the target; an owner or regulator determines which actions are permitted and who is accountable. All can influence behavior, but in different senses. Control is the mechanism by which actions influence a variable or process. Agency concerns selecting or initiating actions. Operational autonomy concerns which tasks may proceed without direct intervention, under what conditions. Governance concerns recognized authority, responsibility, accountability and rules.

This distinction applies beyond automation: natural feedback can regulate biological variables without a human-like agent, and institutional rules can coordinate people without a technical controller. A decentralized decision process may use centrally managed computing, while a bounded autonomous device can be under strict institutional supervision. A descriptive capability claim does not authorize action or establish legitimacy.

<a id="axis-10--scope-and-distinctions"></a>

#### Scope and distinctions

Specify the control target, controller or decision unit, task, operating domain, time horizon, human involvement and authority relationship. Distinguish open-loop control from openness of the system itself [Axis 7](#axis-07); feedback structure and dynamical stability [Axis 8](#axis-08); allocation [Axis 6](#axis-06); adaptive changes [Axis 9](#axis-09); consequences and accountability [Axis 12](#axis-12). The four facets should remain separate assertions; no global autonomy or governance rating follows simply from a controller diagram.

**Cross-axis consistency.** A passive physical response is not a choice by an agent (10.2.1). Operational autonomy must name a task and mode: approval, supervision and bounded execution can coexist across aspects of one task. Governance is an actual allocation of recognized decision rights, not simply a distribution of processors (6.3) or an SoS coordination mode (4.4). Observability and ability to steer a state under specified constraints are distinct; permission to act establishes neither. See the [facet contracts for Axis 10](#appendix-facet-contracts--axis-10) and [cross-axis comparisons](#appendix-cross-axis-review--axis-10).

<a id="axis-10--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Control, agency, autonomy, and governance**

<a id="axis-10--101-control-structure"></a>

##### 10.1 Control structure

Control structure describes how a named state, output, process or action is influenced or regulated. A control action can be predetermined, adjusted through measured effects, or coordinated through multiple controllers. A natural regulatory mechanism may not have a single identifiable designer or person-like controller. Identify the regulated variable, measurements, input/actuation, reference or constraints when relevant, timescale and evidence. Unlike a governance chart, a control law describes or specifies an influence mechanism.

<a id="axis-10--1011-uncontrolledunregulated-for-the-selected-variable"></a>

###### 10.1.1 Uncontrolled/unregulated for the selected variable

**Definition.** No relevant regulation mechanism is identified for a named variable in the stated model or operating context.

A passive reservoir without a level regulator may experience level changes from inflow and outflow; a particular laboratory setup may leave room humidity unregulated while regulating temperature. Identify the target variable, scope and whether evidence establishes absence of regulation or regulation has simply not been identified. Passive physical constraints can influence behavior without a controller. Unregulated for one variable does not imply absence of regulation of other variables, instability or an undesirable outcome; do not turn missing evidence into proof of no control.

<a id="axis-10--1012-open-loop"></a>

###### 10.1.2 Open-loop

**Definition.** Control actions are determined without adjusting them from measured outcomes of the specified controlled variable.

A fixed-time irrigation program opens a valve on schedule, irrespective of measured soil moisture, even if it uses forecast or scheduled inputs. This is open-loop for soil moisture; a low-level valve position mechanism may nevertheless use feedback. Specify target, action policy, inputs and absence of the relevant feedback signal, rather than the absence of all sensing. Open-loop control can be appropriate in predictable conditions but disturbance performance depends on the model and operating environment.

<a id="axis-10--1013-closed-loopfeedback"></a>

###### 10.1.3 Closed-loop/feedback

**Definition.** Measurements of a target variable or relevant state influence subsequent control action through a feedback loop.

A thermostat measures temperature relative to a target and changes heating, which then affects temperature. A level controller similarly changes flow in response to measured level. Identify measurement, comparison/reference (where applicable), decision policy, actuator, controlled process and return path; document timing, uncertainty and evidence of actual loop behavior. Feedback can regulate or destabilize, and positive/negative loop sign alone does not establish stability. A closed-loop controller need not enclose the whole system or exercise governance authority.

<a id="axis-10--1014-supervisoryhierarchical"></a>

###### 10.1.4 Supervisory/hierarchical

**Definition.** Multiple control levels coordinate or supervise lower-level control processes, typically with different responsibilities or timescales.

A factory supervisor assigns production setpoints while local machine controllers regulate motion rapidly; a vehicle guidance planner may supply references to a stabilization controller. Describe each level's controlled variables, command/feedback interfaces, response rates and authority to override or constrain lower levels. Supervisory control includes technical coordination and is not the same as a legal reporting hierarchy. Local loops may continue independently during loss of supervision if their design permits it; establish actual fallback behavior.

<a id="axis-10--1015-distributedcooperative"></a>

###### 10.1.5 Distributed/cooperative

**Definition.** Interacting local controllers realize regulation through distributed or cooperative action rather than dependence on a single operating controller.

Several building-zone controllers can adjust local conditions while coordinating shared capacity or exchanging information. Identify local laws, information flow, interaction constraints, coordination objectives and any central coordinator. A distributed implementation can still be centrally governed or receive common references, and independently acting controllers are not necessarily cooperative. Assess whether interaction leads to intended system-level behavior under relevant disturbances; separate the technical allocation from organizational rights.

<a id="axis-10--102-decision-agency"></a>

##### 10.2 Decision agency

Agency concerns a decision unit's capacity and mechanisms for selecting actions, not necessarily consciousness, intention or legal personhood. An actor may respond according to fixed rules, reason over a model and goals, learn a policy, or act strategically alongside other agents. These characteristics can coexist within an arrangement and vary by task. Distinguish the ability to select an action from authority to enact it, and from evidence of effective performance.

<a id="axis-10--1021-passivereactive"></a>

###### 10.2.1 Passive/reactive

**Definition.** Behavior is passive or selected by predetermined condition–response rules without the specified deliberative or learning process; passive response alone is not agency.

A passive check valve permits flow under a pressure relation; a fixed thermostat reacts to a measured threshold. Passive physical response and rule-based reactive agency are distinct concepts within this broad descriptor. Identify the mechanism and whether a decision unit exists; do not assign human-like intentions to passive constituents. A reactive controller may be highly responsive or perform complex fixed logic, but performing a predetermined policy is not necessarily learning that policy.

<a id="axis-10--1022-deliberativeplanning"></a>

###### 10.2.2 Deliberative/planning

**Definition.** A decision process evaluates possible actions against represented goals, conditions or models and selects a plan.

A route-planning component may compare feasible routes under speed, closure and destination constraints; a maintenance planner may select work orders from predicted needs. Identify represented goals, information, alternatives, model assumptions and criteria, and distinguish actual planning from merely following a stored plan. Deliberation does not imply consciousness, correct foresight, learning or permission to execute. A deliberative agent can also use reactive control for subordinate tasks.

<a id="axis-10--1023-learningadaptive-agent"></a>

###### 10.2.3 Learning/adaptive agent

**Definition.** An acting unit changes its decision policy or strategy using experience or feedback.

An adaptive dispatch system may revise priority policies based on operating outcomes; a learning agent may update a model or policy from new observations. Specify what internal decision rule changes, available information, update method, constraints and evaluation evidence. Recomputing an action using an unchanged policy is not learning. Changes may degrade outcomes under shifted conditions; do not infer safe or generally superior performance. Understanding the update rule and monitoring its consequences are separate from authority to deploy it.

<a id="axis-10--1024-multi-agentstrategic"></a>

###### 10.2.4 Multi-agent/strategic

**Definition.** Several decision-making units interact, with actions influenced by one another's choices, incentives or anticipated behavior.

Peer organizations may negotiate shared resources; competing suppliers may respond to prices and other participants' strategies. Identify agents and their possible actions, available information, objectives where supportable, interaction rules and constraints. Multiple software processes do not automatically qualify as strategically independent actors, and agency does not imply adversarial behavior. Cooperative, competitive or mixed interactions can coexist; use evidence of reciprocal influence or distinguish assumed strategic scenarios from observed decisions.

<a id="axis-10--103-operational-autonomy"></a>

##### 10.3 Operational autonomy

Operational autonomy describes the extent to which particular tasks can be executed without direct human intervention or approval within stated conditions and authority. The inquiry is about task-specific allocation of action and supervision: different tasks in one system may use different arrangements, and operating conditions can require transitions. Record the operating domain, authorized actions, supervision, intervention and fallback mechanisms, and observed or required performance. These are not a universal linear scale of intelligence or safety.

<a id="axis-10--1031-human-operated"></a>

###### 10.3.1 Human-operated

**Definition.** Completion of the named task requires direct human action or control during its execution.

A manually operated crane may require a person to select and command lifting actions throughout the task, though powered mechanisms assist implementation. Identify what the human does, any automated subfunctions, required attention and response timing. Human operation does not mean all mechanical or informational processes are manual. It also does not imply full authority, absence of safety constraints, or error-free performance; responsibility and assurance must be separately established.

<a id="axis-10--1032-human-in-the-loop"></a>

###### 10.3.2 Human-in-the-loop

**Definition.** A system performs specified processing or action selection but requires human participation or approval at defined decision points.

A scheduling system may propose an allocation that a human must approve before dispatch. A human may also supply an indispensable decision input. Specify which tasks require approval, whether prior approval or action-specific approval is needed, what information is provided, and what occurs if approval is withheld or delayed. A human merely capable of intervening is not necessarily in the decision loop for each action. Nominal approval does not establish meaningful oversight or adequate time to evaluate the decision.

<a id="axis-10--1033-human-on-the-loopsupervised"></a>

###### 10.3.3 Human-on-the-loop/supervised

**Definition.** A system acts within a defined scope while a human monitors the activity and can intervene or override under specified conditions.

Supervisory control of a treatment process may allow routine automatic regulation while an operator watches indicators and handles exceptions. Identify the independently executed tasks, monitoring responsibility, information, intervention windows, authority, and fallback behavior. Distinguish actual operational monitoring from assumptions that a human could somehow intervene. Human supervision is not continuous action approval, and its effectiveness requires interface, workload, training and timing evidence.

<a id="axis-10--1034-bounded-autonomous"></a>

###### 10.3.4 Bounded autonomous

**Definition.** Authorized tasks are executed without real-time human approval within a stated operational design domain and constraints.

An automated warehouse vehicle may navigate prescribed aisles and stop or request assistance when conditions exceed those it is designed to handle. Define the task, environment and limits, which decisions/actions are authorized, and how it detects boundary conditions or enters an alternative mode. Bounded autonomy does not imply absence of institutional oversight, independent ownership, learning or unlimited competence. Evidence of valid operation in the stated domain is essential; outside-domain operation is a separate claim.

<a id="axis-10--1035-unrestricted-autonomy-claim-requiring-qualification"></a>

###### 10.3.5 Unrestricted autonomy (claim requiring qualification)

**Definition.** A proposed claim of unrestricted autonomy requires explicit qualification and cannot establish unlimited competence or authority.

“Unrestricted” may mistakenly collapse technical capability, absence of real-time supervision, permissible actions and legitimate authority. A system can appear to act without human contact across an observed test interval while still depending on assumptions about environments, tasks, resources and permissions. Retain this existing descriptor as a flag for scrutiny, identify the claimed task/conditions, evidence and omitted constraints, and qualify or reject an unsupported assertion. Do not treat the label as established proof that any real system has unlimited competence or action rights.

<a id="axis-10--104-governance-and-institutional-authority"></a>

##### 10.4 Governance and institutional authority

Governance concerns recognized or exercised authority, rules, accountability, oversight and coordination in an arrangement. Formal ownership, legal authority and actual influence can differ. Identify which decisions are governed, actors, sources of rights, jurisdiction, agreements and evidence of practice; where rights are invalid, disputed or unresolved retain the relevant viewpoint and status. These labels characterize the organization of authority, not a mathematical control law.

<a id="axis-10--1041-single-authorityowner"></a>

###### 10.4.1 Single authority/owner

**Definition.** One identified entity holds primary authority or ownership in the stated decision domain.

A utility may be the primary owner of a processing plant and hold decisions about asset replacement under applicable rules. Regulatory authorities and managers may nevertheless influence or constrain operation. Specify the actual legal/recognized or exercised decision rights, scope and exceptions; ownership of assets is not identical to authority over all relevant actions or outcomes. Primary authority does not require that one entity personally operates or monitors every element.

<a id="axis-10--1042-hierarchical-delegation"></a>

###### 10.4.2 Hierarchical delegation

**Definition.** Authority and responsibilities are allocated through a hierarchical delegation arrangement.

A firm's governing body authorizes management, which delegates decisions within budgets or safety rules to operational units. Identify who delegates what rights, to whom, under which constraints, and who can review or revoke a decision. Hierarchical delegation may coexist with decentralized operational decision-making or local feedback. A reporting chart alone does not prove effective decision authority or compliance; distinguish formal delegation from actual behavior.

<a id="axis-10--1043-federatednegotiated"></a>

###### 10.4.3 Federated/negotiated

**Definition.** Separate authorities or owners coordinate through negotiated agreements or recognized shared mechanisms while retaining scoped decision rights.

Independent municipal utilities may agree on mutual-aid procedures and standards without transferring all operating authority. Identify participating authorities, negotiated rights, commitments, areas of retained jurisdiction and dispute mechanisms. A federation may have joint coordinating functions, and agreements may be binding within their domain. Distinguish governance arrangements from mere distributed technical processing or geographic separation.

<a id="axis-10--1044-collaborativevoluntary"></a>

###### 10.4.4 Collaborative/voluntary

**Definition.** Coordinated objectives or practices emerge through voluntary collaboration under the stated governance conditions.

Participants in a professional standards initiative may jointly discuss proposals and align practices because they choose to cooperate, even if they retain the right to withdraw. Record participating entities, coordination rules, incentives and limits of enforceability. Voluntary is not synonymous with no rules or no influence; participants may face pressures or contractual commitments for some activities. If significant binding obligations or overarching authority exist, qualify the actual governance domain.

<a id="axis-10--1045-polycentricdisputed"></a>

###### 10.4.5 Polycentric/disputed

**Definition.** Multiple partially overlapping authority centers and/or disputed jurisdictions; polycentric organization alone does not establish disagreement.

Multiple local, regional and sectoral entities may hold authority over a shared resource or service, resulting in coordination, conflicting mandates or negotiation. Polycentric governance may work cooperatively without dispute; disputed authority requires evidence of unresolved or contested claims. Identify actors, specific decision domains, legal or recognized rights, actual practice and disagreement. Record alternative viewpoints and relations rather than equating multiple centers with organizational failure. The two concepts warrant separate qualification under the existing compound label.

<a id="axis-10--classification-guidance"></a>

##### Classification guidance

A district energy system may use local feedback loops (10.1.3), supervisory scheduling (10.1.4), bounded automation (10.3.4) in nominal conditions, human supervision (10.3.3) for specified exceptions and hierarchical/federated governance (10.4.2 or 10.4.3) under defined authority relationships. Those descriptions are not a single global autonomy rating. Qualify “unrestricted” claims and keep policy, actual performance, permission and accountability distinct.

<a id="axis-10--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Control as a policy over observations](#axis-10--control-as-a-policy-over-observations) · [Closed-loop error correction and dynamics](#axis-10--closed-loop-error-correction-and-dynamics) · [Authorization within a domain of delegation](#axis-10--authorization-within-a-domain-of-delegation) · [Decision rights as a governance relation](#axis-10--decision-rights-as-a-governance-relation)

<a id="axis-10--control-as-a-policy-over-observations"></a>

##### Control as a policy over observations

**Intuition.** A controller chooses what to do based on what it has observed, what outcome is desired, and the rules or limits under which it operates. The policy is the rule for choosing action, not the action itself.

**Feedback formalism.** A control law may use observations to determine an action:

<a id="axis-10--axis-10-formula-01"></a>

$$
 u_t=\pi(y_{0:t},r_{0:t},\mathcal{K})
$$

where **r** is a reference or target, and **K** represents knowledge, rules, or constraints. Classical control is a special case; social or institutional control may be rule-based, incentive-mediated, or negotiated rather than a simple actuator loop.

**How to read it.** $u_t$ denotes the action at time $t$; $y_{0:t}$ is the observed output history from the start through that time, and $r_{0:t}$ the corresponding target history. $\mathcal K$ represents available knowledge, rules and constraints. $\pi$ is the policy mapping that information to an action. A policy may depend on just the latest measurement or on an internal memory of earlier ones.

**Illustration.** A room controller observes 18 degrees with a 20-degree target and a maximum permitted heat setting. It may choose “heat on”; on reaching the target it may turn it off, using a dead band or time history to avoid rapid switching. The resulting action is determined by the particular policy, not the equation alone.

**Use and limits.** This abstract policy form supports analysis of technical or organizational decision mechanisms. It does not establish effective regulation, authority, autonomy, legal legitimacy or intentionality. Specify sensing, actions, constraints, information access, decision timing and evidence.

<a id="axis-10--closed-loop-error-correction-and-dynamics"></a>

##### Closed-loop error correction and dynamics

**Intuition.** Feedback regulation compares what is happening with what is wanted, adjusts an input, and observes the response. The process repeats; effects of delays, disturbances and excessive correction can determine whether it succeeds.

For a classical feedback-controlled plant, one illustrative relation is:

<a id="axis-10--axis-10-formula-02"></a>

$$
e(t)=r(t)-y(t),\qquad u(t)=K\bigl(e_{[0,t]}\bigr),\qquad
\dot{x}=f(x,u,d),
$$

where $K$ is a possibly dynamic controller, $r$ is a target, $y$ is measured output, and $d$ represents disturbances. This identifies a control loop, not a moral or legal actor. For a linear plant $\dot{x}=Ax+Bu$, state-feedback $u=-Kx$ yields closed-loop matrix $A-BK$; pole placement and stability claims require appropriate controllability or stabilizability assumptions.

**How to read it.** $r(t)$ is the reference, $y(t)$ measured output in compatible units, and $e(t)$ their difference. $K$ maps the error history $e_{[0,t]}$ to actuator input $u(t)$; $\dot x$ is the rate of change of the plant state, and $f$ gives that rate under state $x$, action $u$ and disturbance $d$. Neither positivity nor magnitude of correction is automatic; the controller must use the appropriate sign and units.

**Illustration.** With a 20-degree target and 18-degree reading, error is 2 degrees. A simple proportional controller of gain 3 actuator units per degree commands 6 actuator units, subject to limits. After the plant responds, the error changes. In the inline linear model $\dot x=Ax+Bu$, $A$ describes intrinsic evolution, $B$ how action enters, and $u=-Kx$ substitutes into the dynamics to give $\dot x=(A-BK)x$. In a scalar example with $A=-1$, $B=1$, $K=2$ in compatible scaled units, the coefficient is $-3$ instead of $-1$, so the modeled perturbation decays faster.

**Use and limits.** This is a family of closed-loop models; stable feedback requires system-specific analysis. Linearized results may be local, and state feedback requires access to state or a suitable estimator; saturation, delays and disturbances can change conclusions. A loop is not in itself an autonomous or accountable institutional actor.

<a id="axis-10--authorization-within-a-domain-of-delegation"></a>

##### Authorization within a domain of delegation

**Intuition.** An automated or human actor may be authorized to act within a defined scope without further permission. Being capable of acting and being permitted to act are different properties.

An authorization predicate can be defined by task $a$, actor or controller $i$, and situation $z$:

<a id="axis-10--axis-10-formula-03"></a>

$$
\mathrm{Permitted}(i,a,z)=1
\quad\Longleftrightarrow\quad z\in\mathcal{D}_i\ \land\ a\in\mathcal{A}_i(z),
$$

where $\mathcal{D}_i$ is the declared operating domain and $\mathcal{A}_i(z)$ an authority-granted action set. This is a **normative rule model**, not proof that software will comply; runtime enforcement and audit evidence are separate concerns.

**How to read it.** $i$ identifies the actor/controller, $a$ the proposed action, and $z$ the situation. $\mathcal D_i$ lists situations within the assigned domain; $\mathcal A_i(z)$ lists allowed actions in that situation. The symbol $\land$ means both conditions are required, and $\Longleftrightarrow$ says the modeled permission is true exactly when both hold. The 1 represents the permitted case under this rule.

**Illustration.** An industrial vehicle may be authorized to move in its marked service zone at limited speeds. If it is in that zone and the proposed action is within the approved action set, the predicate gives 1. An out-of-zone move is not permitted even if technically achievable. A required emergency stop can be modeled by an independently specified rule.

**Use and limits.** This is a formal model of declared authorization, not evidence of compliance, safety, enforcement or legal validity. Record the origin and precedence of rules, domain boundaries, override paths, and what happens when the situation is uncertain or policies conflict.

<a id="axis-10--decision-rights-as-a-governance-relation"></a>

##### Decision rights as a governance relation

**Intuition.** Governance asks who may propose, approve, reject or override particular decisions, and under what circumstances. A relation can capture these rights without confusing them with physical control or ownership.

For institutional governance, a rights-assignment relation may be represented as:

<a id="axis-10--axis-10-formula-04"></a>

$$
G\subseteq\mathcal{A}\times\mathcal{D}\times\mathcal{R}\times\mathcal{C},
$$

where $\mathcal{A}$ denotes actors, $\mathcal{D}$ decisions, $\mathcal{R}$ rights such as propose/approve/veto, and $\mathcal{C}$ contexts. Such relations describe formal allocation of decision rights but may not represent informal power, incentives, or compliance. Those require additional evidence and often separate behavioral models.

**How to read it.** $\mathcal A$ is the actor set, $\mathcal D$ decisions, $\mathcal R$ rights and $\mathcal C$ contexts. Their Cartesian product contains every possible ordered four-part combination. $G$ is the subset of recognized rights assignments, each identifying an actor, a decision, a particular right and a context.

**Illustration.** A maintenance planner may have (planner, equipment replacement, propose, routine operations), while a supervisor has (supervisor, equipment replacement, approve, routine operations). An emergency controller may have different rights under a declared emergency. Representing an approval right does not establish that approval actually occurred.

**Use and limits.** Analyze responsibility, overlap, missing decision owners, escalation and accountability. Where a rule requires multiple approvals, a hierarchy of permissions, or temporal conditions, express that additional logic rather than assume membership in the relation is sufficient. Informal influence and real behavior require separate evidence.

<a id="axis-10--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

![Technical feedback loop contrasted with operator command and institutional governance.](../img/axes/11-control-and-governance.png)

*Figure 11. Regulation of a variable, operational command and authority over rules are distinct semantic relations. A controller need not be an institutional agent.*

**Caveats.** A thermostat is a closed-loop controller but not thereby a social actor. A highly autonomous robot may remain owned and governed centrally. A distributed algorithm can still be subject to a single organization's authority. Never infer ethical or legal legitimacy from functional autonomy.

**Analytical implications.** Use feedback and stability analysis for physical control; human factors and supervisory-control studies for mixed-initiative operations; decision theory and multi-agent models for strategic agency; governance mapping, institutional analysis, and accountability analysis for enterprises and SoS.

A system can have feedback without agency, agency without operational independence, autonomy without ownership, or authority without effective control. **Control** concerns mechanisms that influence state or output; **agency** concerns entities capable of selecting actions; **autonomy** concerns the extent of action permitted or feasible without external approval; **governance** concerns rights, rules, accountability, and legitimate decision processes. They have different evidence requirements and should never be compressed into one categorical variable.

For example, a commercial drone may stabilize itself with classical feedback, plan a route using onboard algorithms, require a remote operator to authorize takeoff, and be governed by an organizational safety management system and aviation regulation. Its control is closed loop, its planning is partly autonomous, its operational authority is bounded, and its governance is multi-layered. Calling it merely “autonomous” obscures the safety case.

**Operational design domain (ODD)** or a comparable **scope of delegation** is essential. An automated action may be authorized for specific weather, locations, patients, or financial amounts but prohibited elsewhere. Mode confusion and human handoff failures often arise at the boundary of this delegation. Governance analysis must also distinguish legal authority, effective influence, delegated responsibility, oversight, and ownership; contractual ownership does not entail real-time control.

<a id="axis-10--worked-classification"></a>

<a id="axis-10--worked-classifications"></a>

#### Worked classifications

**Worked classification.** In a regional power outage, protective relays execute millisecond closed-loop safety actions, grid operators coordinate restoration, independent utilities retain asset authority, and government agencies impose emergency requirements. One must model control loops and inter-organizational decision rights separately to understand delayed or conflicting actions.

<a id="axis-10--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| Feedback implies a stable system. | A loop may amplify or damp disturbances; investigate the actual dynamics, delays, regime and criterion. |
| An autonomous robot is an independent legal authority. | Capacity to execute a task, permitted scope, approval, oversight and decision rights differ. |
| Distributed computation implies distributed decision authority. | Many processors may enact centrally defined rules; name the allocation domain and actual authority. |

<a id="axis-10--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** controlled variables, feedback and decision mechanisms, actor capabilities, delegation scope, override and fallback paths, authority/ownership, accountability, and evidence of safe handoffs.

<a id="axis-10--references"></a>

#### References

References: \[[R4](#chapter-23--r4), [R9](#chapter-23--r9), [R17](#chapter-23--r17), [R23](#chapter-23--r23)\].

<a id="axis-11"></a>

### Axis 11. Evolution, change, and lifecycle


[Facet contracts](#appendix-facet-contracts--axis-11) · [Cross-axis review](#appendix-cross-axis-review--axis-11) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *How does the system develop, adapt, age, transform, or end?*

**On this page**

- [Conceptual introduction](#axis-11--conceptual-introduction)
- [Scope and distinctions](#axis-11--scope-and-distinctions)
- [Classification hierarchy](#axis-11--classification-hierarchy)
- [Mathematical foundations](#axis-11--mathematical-foundations)
- [Analytical implications and related axes](#axis-11--analytical-implications-and-related-axes)
- [Worked classifications](#axis-11--worked-classifications)
- [Common misconceptions](#axis-11--common-misconceptions)
- [Minimum classification record](#axis-11--minimum-classification-record)
- [References](#axis-11--references)

**Classification facets:** [11.1 Lifecycle position (especially engineered systems)](#axis-11--111-lifecycle-position-especially-engineered-systems) · [11.2 Mode of change](#axis-11--112-mode-of-change) · [11.3 Change organization](#axis-11--113-change-organization) · [11.4 Temporal continuity](#axis-11--114-temporal-continuity)

<a id="axis-11--conceptual-introduction"></a>

#### Conceptual introduction

**Lifecycle phase** and **mode of evolution** are different notions. Engineered systems often have identifiable acquisition/development/operation/retirement processes, but an ecosystem or market need not possess a single formal lifecycle. ISO/IEC/IEEE 15288 addresses system lifecycle processes for engineered systems; NASA and INCOSE likewise emphasize lifecycle-oriented engineering \[[R8](#chapter-23--r8)–[R10](#chapter-23--r10)\].

Systems have histories. A state variable such as water level can change while the reservoir's structure remains fixed, while an equipment replacement or a new operating rule can change the configuration that determines future behavior. At longer scales a system may be developed, maintained, reorganized, degraded, retired or reconstructed. Axis 11 asks what is changing, how, under whose coordination if any, and how the identity of the system is maintained or ended.

Lifecycle is a way of organizing the activities and decisions by which an engineered system is conceived, realized, operated, supported and withdrawn. Evolution of a natural, organizational or technical system can also be described by configurations across time without assuming that it follows a formal managed lifecycle. Lifecycle stages may overlap, repeat, and differ between constituents. Identity is not identical to a frozen configuration: a service or organization may persist while its physical assets and membership change.

<a id="axis-11--scope-and-distinctions"></a>

#### Scope and distinctions

Distinguish formation history [Axis 1](#axis-01) from changes after that formation, boundary stability [Axis 7](#axis-07) from continuity of referent identity, state dynamics [Axis 8](#axis-08) from change of the governing configuration, and adaptive mechanisms [Axis 9](#axis-09) from the mode and organization of change. For each claim identify the relevant referent, configuration/version, valid time and horizon; distinguish intended transitions or approved configurations from changes actually observed.

**Cross-axis consistency.** Distinguish changed state under unchanged dynamics (8), adjusted policies or population mechanisms (9), changed membership or boundary rules (7.4), and revised configuration/identity (11). A new model estimate changes knowledge (13) even if no real configuration changes. Track subject/baseline, valid time, record time and scenario/model time; shared evidence of change can substantiate multiple qualified claims without making them synonyms. See the [facet contracts for Axis 11](#appendix-facet-contracts--axis-11) and [cross-axis comparisons](#appendix-cross-axis-review--axis-11).

<a id="axis-11--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Evolution and lifecycle**

<a id="axis-11--111-lifecycle-position-especially-engineered-systems"></a>

##### 11.1 Lifecycle position (especially engineered systems)

Lifecycle position describes where a named system or configuration stands within the activities of definition, realization, utilization, support and withdrawal. These activities often occur concurrently; the categories below group possible positions rather than imposing a universal sequential lifecycle model. Identify the system or version, applicable lifecycle framework, decision gate or activity and evidence. Natural systems can be described through biological or ecological histories, but need not be assigned an engineered stage when it is inapplicable.

<a id="axis-11--1111-conceptneed-exploration"></a>

###### 11.1.1 Concept/need exploration

**Definition.** Focuses on framing a need, understanding parties and outcomes, and exploring candidate concepts.

A regional transport initiative may compare ways to improve access before committing to a particular infrastructure design; engineering teams may investigate feasible alternatives and stakeholder needs. Record the opportunity or problem framing, alternatives, intended beneficiaries and evidence of investigation. This phase is not proof that a defined or realized product exists. Concept exploration may recur during service operation when needs or constraints change, and the resulting concept can be treated as a separately scoped work product.

<a id="axis-11--1112-definitiondevelopment"></a>

###### 11.1.2 Definition/development

**Definition.** Develops a selected concept through definition, architecture, requirements, detailed design and/or realization.

A water-treatment project may refine capacity requirements, evaluate interfaces, design equipment and construct testable elements. Development includes activities before full operational integration and may be iterative or overlap with later stages. Specify the version, design or build status, decisions, requirements and evidence. A completed specification does not establish that the implementation has been built or meets those requirements; design, realized configuration and observed performance require separate assertions.

<a id="axis-11--1113-integrationverificationtransition"></a>

###### 11.1.3 Integration/verification/transition

**Definition.** Focuses on bringing constituents together, verifying requirements, assessing acceptance or intended-use readiness, and transitioning into use.

A new rail service may integrate signals, vehicles, infrastructure and operating procedures, perform defined tests and arrange handover before regular delivery. Integration establishes relationships; verification checks specified requirements; validation and acceptance address intended use and agreed criteria under applicable conditions. Record the tested configuration, test conditions, evidence, responsible acceptance or transition parties and unresolved results. Deployment does not automatically imply that all claims are verified, validated or accepted.

<a id="axis-11--1114-operationsupport"></a>

###### 11.1.4 Operation/support

**Definition.** Delivers the operational capability while performing support, monitoring, maintenance and permitted changes.

An electric utility operates infrastructure, dispatches resources, maintains equipment and responds to failures. A software service may continue operation while releases are tested and deployed; constituents can simultaneously occupy other lifecycle stages. Identify the delivered capability, configuration, operating period, support roles, maintenance and upgrade activities. “In operation” does not imply constant availability, validated performance or that development has ended. Distinguish intended support policies from observed supportability and results.

<a id="axis-11--1115-retirementdisposalrepurposing"></a>

###### 11.1.5 Retirement/disposal/repurposing

**Definition.** Withdraws or decommissions a specified capability, disposes of assets, or transitions assets to a new use.

A retired pump may be removed, refurbished for another service, recycled or disposed of; an old software platform may be disconnected while historic records remain accessible. Identify the retired baseline and functional scope, transition conditions, downstream dependencies, retained assets and any continuing obligations. Retirement of a function or configuration is not necessarily destruction of all constituent material or termination of the broader organizational identity. Repurposing may establish a new product or service context.

<a id="axis-11--112-mode-of-change"></a>

##### 11.2 Mode of change

Mode of change characterizes how a stated configuration, structure, rules or population evolve relative to the chosen horizon. It differs from concerning which lifecycle activity is underway. A system in operation may undergo gradual tuning, radical restructuring, selection or degradation simultaneously at different constituent levels. Identify the changing attributes, comparison baseline, magnitude or mechanism, time interval and evidence rather than treating stability and change as timeless properties.

<a id="axis-11--1121-stableslow-changing"></a>

###### 11.2.1 Stable/slow-changing

**Definition.** The relevant composition, organization or governing rules change comparatively little during the stated horizon.

A fixed manufacturing installation may retain its equipment layout and control logic throughout a study even as production rates change. Specify the relevant attributes, duration, reference baseline and a tolerance for what counts as immaterial change. Stability here refers to persistence or slow change of configuration/rules, not necessarily to equilibrium or Lyapunov stability of state dynamics. A different timescale or resolution may expose additional changes and justify a different classification.

<a id="axis-11--1122-incrementaladaptive"></a>

###### 11.2.2 Incremental/adaptive

**Definition.** Configuration or governing settings change through relatively gradual adjustments, maintenance, learning or replacements under a stated criterion.

A service may introduce modest workflow improvements, a set of devices receive component updates, or a controller revise gains over time. Record which parts or rules change and the rate or magnitude relative to the baseline. Incremental change need not be adaptive (a scheduled replacement may follow no feedback), and adaptation need not be incremental (a policy can change abruptly). State the update mechanism and distinguish observed improvement from an intended improvement objective.

<a id="axis-11--1123-transformationalrearchitecting"></a>

###### 11.2.3 Transformational/rearchitecting

**Definition.** A consequential structural, functional or institutional redesign or transition alters the organization or regime of the system.

A facility may replace an integral production architecture with modular cells, or a public service may be reorganized across jurisdictions and responsibilities. The system's identity may persist or be redefined; specify the criterion and the relevant discontinuities. Major change is relative to what matters for the inquiry, not only cost or number of changed parts. Identify the pre/post configurations, interventions or transition mechanism, consequences and evidence rather than labeling every routine update transformational.

<a id="axis-11--1124-evolutionaryselection-driven"></a>

###### 11.2.4 Evolutionary/selection-driven

**Definition.** Variants arise and are differentially retained or reproduced through a specified selection mechanism across time.

A population of organisms changes through variation, inheritance and differential reproduction; a population of independently adopted technical standards may change through variation, selection pressure and retention in a qualified analogy. Identify the population, unit of variation, source of variation, selection/reproduction or retention mechanism and timescale. A system merely changing or aging over time does not establish evolutionary selection. Distinguish genuine mechanism claims from a metaphorical use of “evolution.”

<a id="axis-11--1125-degradingaging"></a>

###### 11.2.5 Degrading/aging

**Definition.** Condition or usefulness declines through wear, deterioration, damage, obsolescence or related time-associated mechanisms.

A bearing may wear and degrade performance; a software version may become unsupported or incompatible despite unchanged executable behavior. Degradation of physical condition and obsolescence relative to changing external needs are distinct. Identify the affected characteristic, mechanism, usage/environment, baseline and evidence of decline. Age alone does not prove degradation or a particular failure rate; maintenance or design changes may restore or extend capability, and the rate model must be supported separately.

<a id="axis-11--113-change-organization"></a>

##### 11.3 Change organization

Change organization describes how changes are initiated, authorized, coordinated and tracked. Planned configuration control, frequent delivery, decentralized emergence and reciprocal change can occur separately or together. The focus is not whether change is good or incremental, but how its production and coordination are governed or emerge. Distinguish declared change processes from actual practice, especially when undocumented changes or interactions cross system boundaries.

<a id="axis-11--1131-plannedbaseline-controlled"></a>

###### 11.3.1 Planned/baseline-controlled

**Definition.** Change is managed against identified baselines using defined approval, recording, implementation and evaluation processes.

An equipment design release may be revised only after a change request, impact analysis, approval and verification; an organization's procedure may also have controlled versions. Identify configuration items, version identifiers, authority, evidence and applicable release/implementation dates. A baseline is a controlled description, not guaranteed proof that field reality matches it. Planned change can be rapid or transformational; configuration control does not necessarily prevent unauthorized or unplanned changes.

<a id="axis-11--1132-continuous-deliveryadaptation"></a>

###### 11.3.2 Continuous delivery/adaptation

**Definition.** The arrangement supports frequent deployment of changes or routine operational adaptation within a defined delivery process.

A software service may deploy successive tested releases while operating; an infrastructure controller may periodically adjust operating settings. Distinguish the release organization from a claim that the system learns or that all updates are beneficial. Specify cadence or triggers, authorization, deployment scope, rollback or fallback if applicable, monitoring and compatibility evidence. Continuous delivery can coexist with baseline control and does not imply mathematically continuous change or absence of formal review.

<a id="axis-11--1133-uncoordinatedemergent"></a>

###### 11.3.3 Uncoordinated/emergent

**Definition.** Local changes accumulate or interact without comprehensive centralized orchestration of the whole-level outcome.

Teams may independently adopt tool changes that alter interdepartmental handoffs; participants in a network may create new connections and roles through use. Identify local actors, rules, dependencies, constraints and evidence of the emergent whole-level pattern. Uncoordinated does not mean no coordination exists at any local scale, and emergent does not establish that the result is unintended by every actor. Record planned changes at their own level alongside the broader emergent outcome.

<a id="axis-11--1134-co-evolution"></a>

###### 11.3.4 Co-evolution

**Definition.** Multiple interacting systems change reciprocally, such that changes in one alter conditions shaping changes in another.

A new transport technology can alter user behavior, causing policy or infrastructure changes that then influence subsequent technology adoption. A reciprocal mechanism must be supported; simple chronological parallel change or one-way adaptation is not sufficient for co-evolution. Identify the interacting referents, change pathways, relevant delay, and evidence over time; alternative causal explanations may remain. Reciprocal development can occur through intentional intervention, selection or negotiated practice rather than requiring one specific evolutionary algorithm.

<a id="axis-11--114-temporal-continuity"></a>

##### 11.4 Temporal continuity

Temporal continuity concerns the persistence or termination of the identified system despite changes in constituents, configuration or activity. The key issue is the identity criterion: what fact would justify saying that the same system persists across time rather than a new one having appeared? Physical serial identifier, legal continuity, stable mission, historical lineage or a documented service contract may be relevant depending on scope. Duration alone does not establish identity continuity.

<a id="axis-11--1141-ephemeral"></a>

###### 11.4.1 Ephemeral

**Definition.** The organized arrangement exists for a limited event or interval under a stated assembly and dissolution criterion.

A temporary coordination team may form for an event and disband afterward; an itinerant sensor deployment may exist for a short campaign. Record the identifying event, membership and boundary, beginning/end or dissolution rule, and any persistent constituent systems. Ephemeral does not imply low importance, instability or lack of consequences after dissolution. Individual constituents or supporting institutions may persist far longer than the temporary organized whole.

<a id="axis-11--1142-persistent"></a>

###### 11.4.2 Persistent

**Definition.** The same identified system persists across a comparatively long interval under a stated identity-continuity rule.

A hospital authority or water service may remain the same institutional or service referent while changing operating conditions and replacing assets. Identify the relevant criterion of continuity, the observed interval and evidence of persisted identity. Persistent does not mean unchanged configuration, eternal existence or uninterrupted service; downtime and reorganizations can occur while identity persists. Different inquiries may use different continuity criteria that must be stated.

<a id="axis-11--1143-reconstituting"></a>

###### 11.4.3 Reconstituting

**Definition.** Constituents, membership or configuration change while a higher-level identity is maintained according to a specified continuity criterion.

An ongoing research community can persist through turnover of members; a utility may replace nearly all equipment over time while continuing its recognized service role. Record what is preserved (e.g. legal identity, mission, lineage, contract or recognized relationships), what changes, change events and stakeholders' interpretations. Reconstitution and mere persistence can overlap; if continuity itself is disputed or criteria change, preserve alternative claims. Replacement alone neither proves nor disproves persistent identity.

<a id="axis-11--classification-guidance"></a>

##### Classification guidance

For a service using an upgraded platform, the operating service can remain in 11.1.4 while a new release is in 11.1.2 or 11.1.3 and an old version in 11.1.5. The service may change incrementally (11.2.2), use baseline-controlled continuous delivery (11.3.1, 11.3.2) and reconstitute its assets while preserving identity (11.4.3). Assign assertions to versions and valid times. Never overwrite historical claims simply because the configuration has changed.

<a id="axis-11--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Time-dependent configuration and baselines](#axis-11--time-dependent-configuration-and-baselines) · [Survival reliability from a hazard rate](#axis-11--survival-reliability-from-a-hazard-rate) · [Discounted expected lifecycle cost](#axis-11--discounted-expected-lifecycle-cost)

<a id="axis-11--time-dependent-configuration-and-baselines"></a>

##### Time-dependent configuration and baselines

**Intuition.** A system can remain recognizably the same service or institution even when its parts and rules change. Configuration records describe particular arrangements over time, while identity records explain what is treated as continuing.

Represent a time-dependent configuration as:

<a id="axis-11--axis-11-formula-01"></a>

$$
C(t)=\bigl(E(t),R(t),\theta(t),b(t)\bigr),
$$

where $E(t)$ is the element set, $R(t)$ the current relationships, $\theta(t)$ element/rule attributes, and $b(t)$ the system boundary. A released baseline $C^{(v)}$ is a controlled **snapshot**, which need not equal the live configuration if undocumented changes occur. Model migration events with $C^{(v+1)}=T(C^{(v)},e_v)$, retaining a trace to the change rationale and evidence.

**How to read it.** $C(t)$ is a collection of four descriptions at time $t$: elements $E(t)$, relationships $R(t)$, attributes or rules $\theta(t)$, and boundary $b(t)$. Parentheses group the components into an ordered tuple. In the inline version-transition expression, superscripts $(v)$ and $(v+1)$ label baseline versions; $T$ applies the change event $e_v$ to an earlier configuration.

**Illustration.** A service baseline v1 has two servers and one API interface. Baseline v2 replaces one server and introduces revised authorization rules. It may retain the same persistent service ID. A change effective on Monday but entered in the registry on Wednesday requires separate valid-time and record-time fields; a release label is not proof of what was actually deployed.

**Use and limits.** Use configuration and event records for traceability, impact analysis and verification of the correct baseline. Identity continuity is a scoped decision, not a theorem implied by $C(t)$. Document undocumented changes, boundary revisions and evidence provenance.

<a id="axis-11--survival-reliability-from-a-hazard-rate"></a>

##### Survival reliability from a hazard rate

**Intuition.** Reliability asks for the probability an item has not yet failed by a mission time. The instantaneous failure tendency among items that have survived can vary with age or condition.

For components whose time-to-failure admits a hazard function $h(t)$, survival reliability is:

<a id="axis-11--axis-11-formula-02"></a>

$$
R(t)=\Pr(T>t)=\exp\!\left(-\int_0^t h(s)\,ds\right).
$$

Aging is represented only if $h$ varies with time or relevant condition; a constant-hazard model does **not** imply wear-out. Maintenance and repairable-system availability require a different model of restoration and repeated failures.

**How to read it.** $T$ is time to the defined failure; $R(t)=\Pr(T>t)$ is the probability of surviving beyond $t$. $h(s)$ is the instantaneous hazard rate at age $s$, conditional on survival to that age, with inverse-time units. Integrating from 0 to $t$ accumulates the hazard into a dimensionless quantity. The exponential of its negative converts cumulative hazard into survival probability under the continuous model.

**Illustration.** Suppose the time to first failure has constant hazard 0.01 per year. After 10 years the integral is $0.01\times10=0.1$; $R(10)=e^{-0.1}\approx0.905$. That is a modeled survival probability, not a prediction that an individual component will fail at a particular age.

**Use and limits.** This relation assumes a time-to-failure distribution admitting the stated hazard representation, initialized with survival at time zero. A constant hazard does not prove aging, and changing environment or heterogeneous populations may alter inferred hazard. Repeated repair/restoration calls for availability or recurrent-event models ([Axis 12](#axis-12)).

<a id="axis-11--discounted-expected-lifecycle-cost"></a>

##### Discounted expected lifecycle cost

**Intuition.** An initial purchase is only part of a design alternative's cost. Operating, maintenance, replacement and retirement costs occur later; an economic comparison needs a consistent method for expressing them at a common date.

For lifecycle economic analysis, a discounted expected cost over a specified horizon can be expressed as:

<a id="axis-11--axis-11-formula-03"></a>

$$
\mathrm{LCC}(a)=C_0(a)+\sum_{t=1}^{T}
\frac{\mathbb{E}[C_t(a)]}{(1+r)^t},
$$

where $a$ is an alternative, $r$ is a justified discount rate, and $C_t$ includes appropriately defined lifecycle costs. The expression does not incorporate all nonmonetary harms; environmental and distributional consequences may need separate objectives or constraints.

**How to read it.** $a$ indexes the alternative; $C_0(a)$ is immediate cost; $C_t(a)$ is cost in future period $t$, and $\mathbb E$ gives the probability-weighted mean under a stated model. $T$ is the horizon in periods, and $r$ the discount rate per period. The factor $(1+r)^{-t}$ converts period-$t$ expected monetary cost to present-value terms. Terms use one reference date, currency and real/nominal convention.

**Illustration.** A stipulated asset costs 1,000 now and has expected cost 200 at each of the next two year-ends. At an illustrative 10% annual discount rate the total is $1000+200/1.1+200/1.1^2\approx1347.11$ monetary units, versus 1,400 undiscounted.

**Use and limits.** This engineering accounting model permits comparison under common boundaries, horizons, discount assumptions and cost uncertainty. Explore sensitivity to rate and cost estimates; include any residual value consistently. It does not capture every societal or environmental harm, and the illustration is not a recommendation for a real discount rate or economic decision.

<a id="axis-11--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

**Caveats.** An operational system often has components in different lifecycle phases simultaneously. “Retired” refers to a particular function or baseline, not necessarily disappearance of all material. In social or ecological systems, phases should be defined cautiously and empirically.

**Analytical implications.** Systems engineering uses lifecycle plans, configuration management, technology readiness, obsolescence analysis, requirements traceability, and maintenance optimization. Systems science uses path dependence, evolutionary modeling, regime transitions, adaptive cycles, and longitudinal network analysis.

A lifecycle description identifies the activities and decisions through which a system is conceived, realized, operated, modified, supported, and retired. An **evolutionary description** explains how its structure or behavior changes, including unplanned adaptation, replacement, selection, aging, and path dependence. The distinction matters because an infrastructure network may be continuously operational while individual devices are being designed, installed, maintained, and decommissioned at the same time.

![A persistent system identifier linked to successive configuration baselines, with separate valid and record times.](../img/axes/12-identity-and-time.png)

*Figure 12. Changes in configuration and claim-entry date are not necessarily changes of referent identity. Intervals are illustrative.*

Versioning and identity require explicit rules. If every server in a cloud service is replaced, is it the same service? Often yes under a continuity rule based on mission, institutional identity, contract, or public interface. If an organization is reorganized after a merger, different stakeholders may reasonably apply different continuity criteria. Engineers should therefore track **persistent identity**, **configuration baseline**, **membership**, **relationships**, and **valid time** separately. Historical provenance is essential for failure analysis and requirements traceability.

Aging and obsolescence are also different. Physical degradation changes performance or failure rate; technology obsolescence concerns supportability or availability of replacements even when an item functions perfectly. **Path dependence** occurs when history matters beyond present measured quantities; regulations, installed base, skills, and switching costs may make a technically attractive migration infeasible.

<a id="axis-11--worked-classification"></a>

<a id="axis-11--worked-classifications"></a>

#### Worked classifications

**Worked classification.** A hospital clinical platform can be in “operation” for users while individual modules undergo iterative releases and legacy interfaces approach retirement. An outage investigation may require the exact deployed configuration at the event time, not merely the design that passed earlier acceptance tests.

<a id="axis-11--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| A new version is automatically a new system. | A changed configuration can retain persistent referent identity; name the continuity criterion. |
| Changing state is evidence of a changing configuration. | State evolution can happen under fixed governing rules and components (Axis 8). |
| A component with a constant hazard rate necessarily wears out. | Constant hazard does not establish deterioration with age; inspect the mechanism and appropriate survival or repair model. |

<a id="axis-11--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** persistent IDs, life-phase for the SoI and key constituents, baseline versions, configuration changes, effective dates, support and end-of-life status, degradation mechanisms, and identity-continuity rules.

<a id="axis-11--references"></a>

#### References

References: \[[R8](#chapter-23--r8), [R9](#chapter-23--r9), [R10](#chapter-23--r10), [R21](#chapter-23--r21)\].

<a id="axis-12"></a>

### Axis 12. Criticality, value, assurance, and consequences


[Facet contracts](#appendix-facet-contracts--axis-12) · [Cross-axis review](#appendix-cross-axis-review--axis-12) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *What matters about performance or failure, who is affected, and what evidence is necessary?*

**On this page**

- [Conceptual introduction](#axis-12--conceptual-introduction)
- [Scope and distinctions](#axis-12--scope-and-distinctions)
- [Classification hierarchy](#axis-12--classification-hierarchy)
- [Mathematical foundations](#axis-12--mathematical-foundations)
- [Analytical implications and related axes](#axis-12--analytical-implications-and-related-axes)
- [Worked classifications](#axis-12--worked-classifications)
- [Common misconceptions](#axis-12--common-misconceptions)
- [Minimum classification record](#axis-12--minimum-classification-record)
- [References](#axis-12--references)

**Classification facets:** [12.1 Consequence domain](#axis-12--121-consequence-domain) · [12.2 Quality and assurance objective](#axis-12--122-quality-and-assurance-objective) · [12.3 Evidence and assurance needs](#axis-12--123-evidence-and-assurance-needs) · [12.4 Value and stakeholder plurality](#axis-12--124-value-and-stakeholder-plurality)

<a id="axis-12--conceptual-introduction"></a>

#### Conceptual introduction

These classifications are **conditional on mission, use, regulation, stakeholders, and failure consequences**. A particular component can be noncritical in a laboratory but safety-critical once embedded in an aircraft or medical device. “Criticality” is not identical to “reliability,” and neither is a universal intrinsic type.

Criticality asks what can be lost, harmed or compromised if a system or capability fails or performs inadequately in a specified scenario. A water-quality sensor on a training bench may have limited consequences, while the same device deployed in a safety-related process can become consequential for people depending on that service. The hardware alone does not establish criticality; function, use, hazard, dependencies, stakeholders and acceptance criteria matter.

Quality and assurance objectives describe properties people require or use to judge a system, such as availability, safety, resilience and fairness. Assurance is justified confidence in a specified claim through an appropriate argument and evidence, not merely a high score, a successful test or a formal document. A component can be reliable but unsafe when it reliably performs a hazardous behavior; a rapidly repaired service can be frequently interrupted yet have high availability. The labels distinguish consequence, desired quality, strength of supporting evidence, and which values or trade-offs are involved.

<a id="axis-12--scope-and-distinctions"></a>

#### Scope and distinctions

Value and criticality are conditional on stakeholder, decision, configuration, mission, use conditions and applicable requirements. Assess failure or misuse scenarios, severity, uncertainty and evidence, rather than treating the descriptors as universal severity ranks or inherent classifications of devices. Distinguish [Axis 3](#axis-03) (function and capability), [Axis 7](#axis-07) (dependencies and excluded effects), [Axis 10](#axis-10) (authority and accountability), and [Axis 13](#axis-13) (knowledge and model validity). Compliance, safety, security and acceptable residual risk require scope-specific substantiation; this taxonomy is not itself a certification or prescriptive regulatory standard.

**Cross-axis consistency.** A consequence domain (12.1) identifies what is at stake, not a universal severity level. 12.2 quality objectives are not observed quality; 12.3 evidence obligations, achieved verification, argument and continuing review must distinguish required from demonstrated. A validated forecast model (13.5) can support an assurance argument but cannot by itself establish system validation or safe deployment. Record claim, intended use, criterion, evidence and affected stakeholders separately. See the [facet contracts for Axis 12](#appendix-facet-contracts--axis-12) and [cross-axis comparisons](#appendix-cross-axis-review--axis-12).

<a id="axis-12--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Criticality, value, and assurance**

<a id="axis-12--121-consequence-domain"></a>

##### 12.1 Consequence domain

Consequence domain identifies the type of outcome that may be materially affected by failure, degradation, misuse or inadequate performance of a defined capability. More than one domain may be critical for the same scenario. The relevant severity thresholds and definitions of unacceptable outcomes depend on the decision context, stakeholders, governing requirements and time horizon. State the failure condition, exposed parties, consequence, and basis for criticality; failure likelihood and consequence severity are different dimensions.

<a id="axis-12--1211-safety-critical"></a>

###### 12.1.1 Safety-critical

**Definition.** Failure or inappropriate behavior in a stated use scenario can create unacceptable injury or harm to people.

A braking function in passenger transport may be safety-critical because a failure could cause loss of controlled motion and harm occupants or bystanders. Identify hazards, exposed people, circumstances, dependencies, and applicable criteria for unacceptable harm. Safety criticality describes the consequence of a scenario, not an observation that the system is currently unsafe, or an estimate of its reliability. Protection may lower residual risk while the function remains safety-critical. Do not infer acceptability from a successful nominal test alone.

<a id="axis-12--1212-security-critical"></a>

###### 12.1.2 Security-critical

**Definition.** Compromise of confidentiality, integrity, availability or other relevant security properties can have consequential effects.

Unauthorized disclosure of sensitive service data, tampering with control commands, or disruption of a critical information service illustrates distinct security concerns. Identify assets, threat scenarios, access/control boundaries and affected outcomes; specify the property and criteria. Security criticality is not synonymous with vulnerability, evidence of an actual attack, or the presence of confidential data alone. Security compromises can also generate safety, mission, economic or privacy consequences under particular conditions.

<a id="axis-12--1213-mission-service-critical"></a>

###### 12.1.3 Mission-/service-critical

**Definition.** Loss or degradation of the named capability can jeopardize essential mission or service outcomes in a defined operating context.

A dispatch function may be mission-critical during a time-sensitive response even where failure causes no immediate physical harm; a critical municipal service may require continued delivery through disturbances. Define the mission, beneficiary, required capability, time window, minimum acceptable service level, alternatives and failure consequences. The same component can be replaceable or noncritical in a different context. Importance or frequent use alone is not evidence that mission failure would result.

<a id="axis-12--1214-environment-society-critical"></a>

###### 12.1.4 Environment-/society-critical

**Definition.** Failure or inadequate performance can cause material environmental, societal or systemic harm for named affected groups or ecosystems.

A wastewater service interruption may adversely affect a receiving ecosystem or public welfare; a failure of interconnected infrastructure can have consequences beyond direct users. Assess pathways, affected populations, spatial and temporal scope, ecological or social objectives and applicable criteria. Environmental harm and societal harm are distinct and may overlap; avoid reducing all impacts to monetary loss or a single aggregate score. A boundary that excludes affected communities does not remove their potential consequences.

<a id="axis-12--1215-financial-reputation-critical"></a>

###### 12.1.5 Financial-/reputation-critical

**Definition.** Failure or inappropriate performance can cause significant economic, legal or reputational consequences for specified stakeholders.

An incorrect settlement or accounting process may produce losses, disputes, contractual consequences or erosion of trust. State whose losses or reputation matter, the transaction or event, threshold, time horizon, and evidence. Cost, legal exposure and reputation can be related but are not interchangeable; for instance, modest direct costs may coexist with major trust consequences. Criticality is a scoped evaluation, not proof that losses will occur or that financial consequences automatically take precedence over other harms.

<a id="axis-12--122-quality-and-assurance-objective"></a>

##### 12.2 Quality and assurance objective

Quality and assurance objectives identify desired, measured or evaluated characteristics of system behavior and impacts. Define what is expected, under which conditions, how it is evaluated and why it matters. The existing compound labels join related properties; they do not establish equivalence. A quality objective is distinct from an achieved attribute; a program can pursue resilience, for example, without demonstrating it. Several objectives may coexist, require different types of evidence, and conflict under constrained resources.

<a id="axis-12--1221-reliabilityavailability"></a>

###### 12.2.1 Reliability/availability

**Definition.** Reliability concerns successful function over a stated mission interval; availability concerns readiness or proportion/probability of time available under stated conditions.

Consider two repairable services. One fails frequently but is restored quickly; another fails less frequently but takes much longer to restore. Their mission reliabilities and long-run availabilities can differ in ordering depending on failure and restoration processes. Specify function, failure definition, mission duration or demand, operating/maintenance conditions and whether the measure is reliability, availability or both. High availability does not establish high uninterrupted reliability, correct behavior, safety or resilience. Distinguish requirements, predicted metrics and observed evidence.

<a id="axis-12--1222-maintainabilitysupportability"></a>

###### 12.2.2 Maintainability/supportability

**Definition.** Maintainability concerns ability to restore required function; supportability concerns feasibility of sustaining operation through support resources and arrangements.

A modular pump that can be diagnosed and replaced using available spares may be easier to maintain; a fleet's support system may require trained staff, documentation, tools, supply chains and repair facilities. Record relevant maintenance task, failure condition, time criteria and support resources, and whether the assessment concerns repair ease, actual restoration time, or availability of support. Easy repair alone does not guarantee spare parts or safe access, and supportability does not by itself establish reliable operation.

<a id="axis-12--1223-resiliencerecoverability"></a>

###### 12.2.3 Resilience/recoverability

**Definition.** Resilience concerns absorbing, adapting to and recovering from disruptions; recoverability emphasizes the restoration of specified capability after disruption.

A data service may maintain partial function during a network fault, reroute workloads, and restore normal service once capacity returns. Define the disturbance scenarios, pre-disturbance and minimum service levels, recovery target, horizon, adaptations and collateral impacts. A system may recover quickly but have little absorption capacity; a system may absorb a disturbance without needing restoration. Do not infer resilience from redundancy, spare capacity, reliability or availability alone; assess actual performance under specified disruptions and dependencies.

<a id="axis-12--1224-safetysecurityprivacy"></a>

###### 12.2.4 Safety/security/privacy

**Definition.** Targets protection from specified safety hazards, security threats or privacy-related misuse or inappropriate processing.

A service may need to prevent harmful physical outcomes, protect access and data integrity, and respect privacy constraints on collection or use of personal information. These quality objectives overlap but differ: a properly authorized disclosure can still raise a privacy issue, and safety can be affected by failures without malicious action. Specify protected parties/assets, threat or hazard scenarios, required outcomes and acceptance criteria. Evidence for one property does not establish others; actual tests and risk assessments depend on scope and applicable requirements.

<a id="axis-12--1225-sustainabilityequityhuman-welfare"></a>

###### 12.2.5 Sustainability/equity/human welfare

**Definition.** Targets lifecycle sustainability, distributional equity and/or human welfare using explicitly defined measures and stakeholder perspectives.

A mobility service may seek lower lifecycle impacts, equitable access and safe, usable journeys. The objectives and affected populations can differ, and resource use or emissions estimates need explicit units and boundaries. Define the aspect, relevant recipients and distribution over time and groups, acceptance criteria and evidence. Sustainability, equity and welfare are not synonyms or a universal scalar score; a positive aggregate outcome may conceal unequal burdens or trade-offs. State whose values and applicable constraints govern the evaluation.

<a id="axis-12--123-evidence-and-assurance-needs"></a>

##### 12.3 Evidence and assurance needs

Evidence and assurance needs concern the level and type of justified support required for a named system claim and use, relative to consequences of error, evidence availability and applicable acceptance processes. More documentation does not automatically yield stronger evidence. Verification evaluates conformity to requirements; validation evaluates adequacy for intended use; an assurance argument connects explicit claims to evidence and assumptions. Continual monitoring can support updating that argument but does not establish adequacy automatically. Identify evidence standards without implying that the taxonomy itself supplies legal or sector-specific requirements.

<a id="axis-12--1231-low-formality-evidence"></a>

###### 12.3.1 Low-formality evidence

**Definition.** Limited-consequence exploratory use may justify proportionate, informal or provisional evidence explicitly scoped to its purpose.

A conceptual workshop might rely on preliminary observations and documented assumptions to compare nonconsequential alternatives before committing to design. State the claim, exploratory intent, limitations, consequences of error and what evidence would be required before higher-consequence reliance. Low formality does not mean absent evidence, permission to invent facts, or suitability for every later use. Record material unknowns; raise the evidence standard if use or consequences change.

<a id="axis-12--1232-verified-requirementstest-evidence"></a>

###### 12.3.2 Verified requirements/test evidence

**Definition.** Claims of requirement conformity are supported through traceable evaluation against specified acceptance criteria.

An equipment requirement may state that a function works under defined conditions and tolerances; a relevant test, inspection, analysis or demonstration provides evidence for that claim within tested/modelled scope. Identify the requirement and tested configuration, method, data, criterion, result, assumptions and limitations. Verification may use non-test evidence as appropriate. A passed test against a poorly specified requirement does not demonstrate fitness for intended use or coverage of every failure scenario.

<a id="axis-12--1233-high-assurance-argument"></a>

###### 12.3.3 High-assurance argument

**Definition.** A consequential claim requires a structured high-assurance justification, supported by relevant evidence, assumptions and appropriate review.

For a safety- or security-related function, an assurance argument may connect scoped claims about hazards or threats, requirements and mitigation to test results, analysis, operational evidence and independent review where required. State what is claimed, subject/configuration, intended use, acceptance criteria, key assumptions, residual uncertainty and responsibilities. An impressive argument structure or formal certification label does not guarantee its premises are supported or its use remains in scope. Applicable evidence demands must be established separately.

<a id="axis-12--1234-continual-assurance"></a>

###### 12.3.4 Continual assurance

**Definition.** Confidence is maintained or reassessed through ongoing operational monitoring, evidence collection and update of claims as conditions or configurations change.

A service that changes software or faces evolving environments may track failure indicators, incidents, requirements coverage and assumptions, and trigger reassessment after significant changes. Document monitoring scope, evidence provenance, thresholds or review triggers, responsibility and revalidation decisions. Ongoing assurance may supplement verified requirements or high-assurance arguments; it is not proof that prior deficiencies are resolved or every operational risk is monitored. Distinguish a planned monitoring process from evidence of its operation and effectiveness.

<a id="axis-12--124-value-and-stakeholder-plurality"></a>

##### 12.4 Value and stakeholder plurality

Value and stakeholder plurality concerns which outcomes are sought, whose values are recognized, how multiple objectives are compared and how benefits or harms are distributed. Purposes (Axis 3) are related to but not identical with criteria for evaluating alternatives. Some objectives are metrics to improve, some requirements or legal obligations constrain permissible choices, and some stakeholder expectations may be contested. State the decision, parties, criteria and governance process without assuming every value can be reduced to a common unit.

<a id="axis-12--1241-single-dominant-objective"></a>

###### 12.4.1 Single dominant objective

**Definition.** One identified outcome or criterion is the dominant documented priority for the stated decision, without necessarily exhausting all constraints.

An exploratory maintenance choice might prioritize minimizing interruption duration while still requiring cost and safety constraints to be met. Identify the decision, authority, metric definition, admissible alternatives and binding requirements. A dominant objective can be analytically convenient, but does not establish a single goal for the entire system or uniform stakeholder preferences. State what has been omitted, and revisit the decision scope when material external consequences or conflicts emerge.

<a id="axis-12--1242-multiobjective-trade-offs"></a>

###### 12.4.2 Multiobjective trade-offs

**Definition.** Alternatives are evaluated with respect to multiple potentially complementary or competing objectives and explicit constraints.

A transit design may compare cost, journey time, reliability, accessibility and environmental impact. Pareto reasoning can identify alternatives that cannot improve one specified objective without worsening another, within a defined feasible set. It does not choose which trade-off is desirable. Specify objectives, units, value direction, constraints and decision authority; any weighting or aggregation represents assumptions and value judgments. Multiple objectives need not conflict in every feasible choice.

<a id="axis-12--1243-conflicting-stakeholder-values"></a>

###### 12.4.3 Conflicting stakeholder values

**Definition.** Stakeholders hold competing accounts of acceptable outcomes, priorities, rights or trade-offs for the named decision.

Residents, operators and regulators may evaluate a proposed service expansion differently because they experience different benefits, burdens or obligations. Identify perspectives, evidence for expressed preferences, affected interests, jurisdiction and unresolved disagreements. A mathematically optimal result under one weighting does not settle disagreement or establish legitimate authority. Distinguish factual disagreement over outcomes from normative disagreement over how those outcomes should be valued.

<a id="axis-12--1244-distributionallong-horizon-effects"></a>

###### 12.4.4 Distributional/long-horizon effects

**Definition.** Consequences vary by affected population, place or time, including distributional impacts and long-term effects.

A transport project might improve average travel time while reducing accessibility for particular neighborhoods, or shift environmental burdens into future years. Document beneficiaries and affected groups, spatial/temporal boundary, relevant measures and heterogeneity, weighting or thresholds and uncertainty. Aggregate metrics can hide concentrated harms and unequal benefits. Long-horizon and distributional impacts can coexist but are distinct; assess temporal and group variation explicitly rather than assuming a uniform outcome.

<a id="axis-12--classification-guidance"></a>

##### Classification guidance

For a medication delivery service, safety, mission and security-critical scenarios (12.1.1, 12.1.3, 12.1.2) can coexist. Reliability and availability targets (12.2.1) are different from safety requirements (12.2.4); evidence may combine traceable verification, structured assurance and ongoing monitoring (12.3). Stakeholders may have competing or distributional objectives (12.4). Record scenario, exposed parties, outcome thresholds, claim and evidence scope; do not derive acceptance from a calculated expected loss or Pareto position alone.

<a id="axis-12--mathematical-foundations"></a>

#### Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](#appendix-mathematics-reading-guide).

**Formalisms:** [Probability-weighted expected loss](#axis-12--probability-weighted-expected-loss) · [Pareto trade-offs under constraints](#axis-12--pareto-trade-offs-under-constraints) · [Scenario definition and avoiding double counting](#axis-12--scenario-definition-and-avoiding-double-counting) · [Series reliability for required components](#axis-12--series-reliability-for-required-components) · [Parallel reliability for independent redundancy](#axis-12--parallel-reliability-for-independent-redundancy) · [Long-run availability of a repairable system](#axis-12--long-run-availability-of-a-repairable-system) · [Conditional value at risk and tail loss](#axis-12--conditional-value-at-risk-and-tail-loss)

<a id="axis-12--probability-weighted-expected-loss"></a>

##### Probability-weighted expected loss

**Intuition.** A rare severe outcome and a frequent minor outcome both matter. Expected loss combines how likely each scenario is with how large the loss would be under it.

**Risk formalism.** When probabilities and losses are defensible, a simplified expected-loss expression is:

<a id="axis-12--axis-12-formula-01"></a>

$$
\mathbb{E}[L]=\sum_{k=1}^{K}P(H_k)\,\mathbb{E}[L\mid H_k]
$$

where **Hₖ** are mutually exclusive and collectively exhaustive scenarios/events under the chosen model. Real risk analysis may need dependencies, tail effects, uncertainty in probabilities, ambiguous outcomes, and ethical/legal constraints. **Expected loss is not an adequate stand-alone safety criterion**, especially for catastrophic outcomes.

**How to read it.** $L$ is the defined nonnegative loss quantity; $H_k$ is scenario $k$ of $K$ scenarios. $P(H_k)$ gives its probability, while $\mathbb E[L\mid H_k]$ gives average loss if that scenario occurs. Multiplying and adding across a partition gives the overall expected loss in the same units as $L$. Expectations describe a distribution, not an observed loss for every event.

**Illustration.** Suppose a notional component mission has 98% chance of no loss and 2% chance of loss of 1,000 units. Its expected loss is $0.98(0)+0.02(1000)=20$ units. Neither scenario actually incurs 20 units.

**Use and limits.** This is the law of total expectation under a well-defined, exhaustive, mutually exclusive partition (and finite expected loss). A low mean can conceal catastrophic tails. It is useful for specified trade analysis but not sufficient as an acceptance criterion; separately specify constraints, severity distributions, stakeholders, and probability uncertainty.

<a id="axis-12--pareto-trade-offs-under-constraints"></a>

##### Pareto trade-offs under constraints

**Intuition.** A design can be cheaper but less reliable; one objective cannot automatically stand in for the other. Separate the objectives to trade from the conditions every admissible alternative must satisfy.

For engineering trade-offs, a vector of evaluation objectives may be written:

<a id="axis-12--axis-12-formula-02"></a>

$$
\min_{d\in\mathcal{D}}\Bigl(f_1(d),\ldots,f_p(d)\Bigr)
\quad\text{subject to}\quad
h_j(d)\leq 0
$$

where **d** is a design or policy alternative. A Pareto-efficient solution cannot improve one objective without worsening at least one other objective, given the feasible set and stated objective directions. Real engineering decisions additionally involve stakeholder legitimacy and nonnegotiable constraints.

**How to read it.** $d$ denotes a design/policy in candidate set $\mathcal D$. Functions $f_1,\ldots,f_p$ are the objectives, here all to minimize; $h_j(d)\leq0$ expresses each constraint. Pareto efficiency means no other feasible alternative is as good in all objectives and better in at least one, as introduced in [Axis 3](#axis-03).

**Illustration.** Compare feasible designs A=(cost 100, modeled lost-service hours 5) and B=(cost 150, lost-service hours 2); neither dominates the other. C=(cost 170, hours 5) is dominated. If a binding accessibility requirement rules out A, its lower cost does not make it feasible. No weighted sum is implied.

**Use and limits.** A Pareto set makes trade-offs visible, but it cannot decide acceptable risk, whose costs count, or which constraints may be relaxed. Establish nonnegotiable criteria first; support objective estimates with evidence and involve responsible decision makers.

<a id="axis-12--scenario-definition-and-avoiding-double-counting"></a>

##### Scenario definition and avoiding double counting

**Intuition.** Expected-loss arithmetic only works if each possible outcome is allocated to the appropriate scenario exactly once in the partition. Overlapping hazard labels are useful descriptively but cannot always be added as separate probability branches.

For mutually exclusive and exhaustive scenarios $H_k$ with credible probabilities, expected loss is:

<a id="axis-12--axis-12-formula-03"></a>

$$
\mathbb{E}[L]=\sum_{k=1}^{K}\Pr(H_k)\,\mathbb{E}[L\mid H_k].
$$

If scenario sets overlap, summing their risks this way double counts loss; scenario definition and joint-event handling matter. When probability models are not defensible, use scenarios, bounds, stress testing, and qualitative evidence instead.

**How to read it.** The notation $\Pr$ here is the same probability operation written $P$ above. $\mathbb E[L\mid H_k]$ is the mean loss conditional on each scenario; summing its probability-weighted contribution gives the unconditional mean. The repeated formula is retained because it also motivates scenario-model discipline.

**Illustration.** Suppose a hypothetical loss of 100 units occurs whenever event A or B happens. Assume A occurs with probability 0.10, B with probability 0.10, and both together with probability 0.05. The disjoint partitions A only, B only, both, neither have probabilities 0.05, 0.05, 0.05, 0.85. Expected loss is $100(0.05+0.05+0.05)=15$, not $100(0.10+0.10)=20$. This assumes one loss of 100 even when both occur.

**Use and limits.** Build joint or conditional scenario branches for dependencies, specify consequent losses including interactions, and check probability consistency. With poorly supported probabilities, use scenarios or bounds rather than treating a numerical output as precise evidence.

<a id="axis-12--series-reliability-for-required-components"></a>

##### Series reliability for required components

**Intuition.** If a mission needs every component to remain functional, one failed component can end the mission. The reliability of the entire chain depends on the joint chance that all required components survive.

For a **nonrepairable** independent series system whose entire mission requires all $n$ components to survive time $t$:

<a id="axis-12--axis-12-formula-04"></a>

$$
R_{\mathrm{series}}(t)=\prod_{i=1}^{n}R_i(t).
$$

**How to read it.** $R_i(t)$ is component $i$'s probability of surviving the mission to time $t$; $n$ counts the required components. The product symbol $\prod$ means multiply the reliability factors. With independent survival events and the stated nonrepairable series success logic, the result $R_{\mathrm{series}}(t)$ is the chance that all survive.

**Illustration.** Two required components with mission reliabilities 0.90 and 0.80 give $0.90\times0.80=0.72$ under independence. Thus system reliability is lower than either individual value, despite both components having fairly high individual reliabilities.

**Use and limits.** Use for a precisely defined mission and all-required logic; failure dependence, switching, restoration or more complex fault logic requires another model. Independence is an assumption about survival events, not a conclusion derived from components being physically separate.

<a id="axis-12--parallel-reliability-for-independent-redundancy"></a>

##### Parallel reliability for independent redundancy

**Intuition.** If either of two paths can perform the mission, failure occurs only when every acceptable path fails. Redundancy can improve reliability when the alternatives do not fail together.

For independent redundant parallel paths with success if any path functions:

<a id="axis-12--axis-12-formula-05"></a>

$$
R_{\mathrm{parallel}}(t)=1-\prod_{i=1}^{n}\bigl(1-R_i(t)\bigr).
$$

Independence and the fault logic are crucial; common-cause failures can invalidate both simple expressions.

**How to read it.** $1-R_i(t)$ is probability that path $i$ has not survived through $t$. Multiplying those failure probabilities gives the chance that all paths fail if their survival events are independent. Subtracting from one gives the chance at least one survives, which is the nonrepairable parallel success logic.

**Illustration.** Two alternative paths with mission reliabilities 0.90 and 0.80 yield $1-(0.10)(0.20)=0.98$ under independence. If both paths instead rely on a shared failed supply, 0.98 can be an overestimate; verify shared dependencies rather than assuming redundancy.

**Use and limits.** A block diagram must represent complete paths and actual success conditions, not merely redundant-looking components. Load sharing, common-cause failure, imperfect switching and standby operation change the calculation. Availability and restoration are distinct from this mission survival calculation.

<a id="axis-12--long-run-availability-of-a-repairable-system"></a>

##### Long-run availability of a repairable system

**Intuition.** An item can fail during operation yet be available most of the time if restoration is rapid. Availability measures readiness or uptime, not the probability of never failing during a mission.

For a two-state repairable process with constant failure and restoration rates, steady-state availability is:

<a id="axis-12--axis-12-formula-06"></a>

$$
A_{\infty}=\frac{\mu}{\lambda+\mu}
=\frac{\mathrm{MTBF}}{\mathrm{MTBF}+\mathrm{MTTR}},
$$

under consistent renewal/repair assumptions. Real operations may require scheduled downtime, dependencies, spare-parts delays, and nonconstant hazards.

**How to read it.** $A_\infty$ is steady-state availability. In the two-state continuous-time model, $\lambda$ is the failure transition rate while operating and $\mu$ the repair/restoration rate while down, both in inverse-time units. With exponential up/down durations their reciprocals are mean uptime and mean downtime. The formula uses MTBF to mean mean *operating* time to failure between restorations and MTTR mean time to restore. If a convention defines MTBF to include repair time, the printed MTBF ratio must instead be interpreted using mean uptime. A long-run alternating-renewal uptime fraction also takes the latter ratio under appropriate finite-mean regenerative assumptions.

**Illustration.** An illustrative repairable process has mean operating time 100 hours and mean restoration time 5 hours. The steady availability is $100/(100+5)\approx0.9524$, or 95.24%. A mission requiring uninterrupted operation for a particular interval needs a separate reliability estimate.

**Use and limits.** The rates form assumes the specified two-state constant-rate model and steady state; actual operational availability can include scheduled downtime, logistics, partial capacity and nonstationary behavior. Define up/down states, clock convention and what readiness means for the mission. As a check, a full failure-to-failure cycle of 105 hours that includes 5 hours of repair has 100 operating hours; its uptime fraction is 100/105, not 105/110. Specify the time convention in the evidence record. See the [equation applicability conditions](#appendix-formalism-inventory--conditions-and-applicability-by-equation).

<a id="axis-12--conditional-value-at-risk-and-tail-loss"></a>

##### Conditional value at risk and tail loss

**Intuition.** Expected loss averages common and rare outcomes; decision makers may also need to know how severe losses become in the worst portion of a specified distribution. CVaR emphasizes that upper tail.

A tail-risk objective for loss $L$ is conditional value at risk:

<a id="axis-12--axis-12-formula-07"></a>

$$
\mathrm{CVaR}_{\alpha}(L)
=\inf_{\eta\in\mathbb{R}}
\left[\eta+\frac{1}{1-\alpha}\mathbb{E}(L-\eta)_+\right],\qquad 0<\alpha<1.
$$

Here $(z)_+=\max(z,0)$. CVaR describes a chosen loss distribution's tail; it does not solve unknown scenario probabilities or ethical disagreements about whose losses count.

**How to read it.** $L$ denotes a loss (larger is worse); $\alpha$ is a level between 0 and 1, so the upper-tail fraction is $1-\alpha$. $\eta$ is a trial loss threshold in the same units as $L$. The positive part $(L-\eta)_+$ counts only the loss above it. The expectation averages those excesses over the distribution; dividing by the tail fraction and adding $\eta$ gives a candidate value. The infimum selects the lowest value of that expression. For an integrable distribution this corresponds to the mean of the worst $1-\alpha$ probability mass, allocating fractional mass at a tied quantile where needed.

**Illustration.** Take loss 0 with probability 0.90, loss 100 with probability 0.08, and loss 1,000 with probability 0.02. At $\alpha=0.90$, the worst 10% comprises the 100 and 1,000 losses: $(0.08(100)+0.02(1000))/0.10=280$ units. The ordinary mean is 28. Substituting $\eta=0$ or $100$ into the threshold expression yields 280, illustrating that minimizers need not be unique.

**Use and limits.** This is a risk functional of a specified integrable loss distribution, not a guarantee or an ethical aggregation rule. Choose the confidence level and distribution transparently, test sensitivity to poorly known tail probabilities, and keep nonnegotiable safety and stakeholder consequences separate.

<a id="axis-12--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

**Caveats.** A “risk score” is not universally transferable between projects. Security threats are purposeful and adaptive in ways that random failure models may not capture. The same system may simultaneously be safety-, mission-, environment-, and security-critical.

**Analytical implications.** Hazard analysis, FMEA/FMECA, fault trees, STPA, probabilistic risk assessment, assurance cases, reliability block diagrams, resilience stress tests, lifecycle assessment, multi-criteria decision analysis, and economic analysis.

Criticality concerns the **consequences of failure in a particular mission and context**. It is not interchangeable with reliability (how consistently a function is performed), availability (time or probability of readiness), safety (freedom from unacceptable harm), security (protection against relevant threats), resilience (absorbing, adapting, and recovering), or assurance (structured justification supported by evidence). High reliability does not automatically imply safety, as a reliably harmful behavior can be unacceptable. A safety argument must specify hazards, assumptions, mitigations, operating domain, and evidence.

A system can be safety-, mission-, security-, and environment-critical simultaneously. Criticality should be tied to a *hazard–scenario–stakeholder–consequence* record instead of a single vague score. For uncertain futures, expected loss may be insufficient: rare catastrophic failures and unequal exposure warrant tail-risk, worst-case, or equity-sensitive analysis. A formal assurance case should separate claims, argument structure, and supporting evidence, with configuration and validity dates.

![Requirements and intended-use claims linked to verification and validation evidence and an assurance assessment.](../img/axes/13-assurance.png)

*Figure 13. Verification addresses specified requirements; validation addresses fitness for intended use. Assurance assesses the justification for scoped claims from evidence and criteria.*

**Verification** asks whether an implementation meets its specified requirements; **validation** asks whether the selected solution is appropriate for its intended use; **assurance** asks whether justified confidence has been established for specified claims. Passing tests is evidence but does not guarantee safety in every environment. Human, institutional, and environmental harms may also resist reduction to a single numeric utility.

<a id="axis-12--worked-classification"></a>

<a id="axis-12--worked-classifications"></a>

#### Worked classifications

**Worked classification.** A smart medication pump may have strong uptime statistics but still be safety-critical due to dose-selection errors, cybersecurity exposures, and alarm/handoff hazards. Assurance should connect those scenarios to requirements, mitigations, verification tests, field observations, and residual-risk decisions.

<a id="axis-12--common-misconceptions"></a>

#### Common misconceptions

| Misconception | Clarification |
|---|---|
| High reliability is proof of safety. | Reliable performance of a harmful function is unacceptable; assess scenario, harm, requirements and evidence. |
| A lower expected loss always makes an alternative acceptable. | Mean loss can hide severe tails, unequal exposure, nonnegotiable constraints and uncertainty. |
| Successful model validation establishes system assurance. | Model adequacy is conditional on its use/domain/version; system claims need relevant requirements, argument and supporting evidence. |

<a id="axis-12--minimum-classification-record"></a>

#### Minimum classification record

**Record at minimum:** operational context, stakeholder and consequence types, failure/hazard scenarios, uncertainty representation, explicit acceptance criteria, assurance claims, evidence and reviewers, and residual risks.

<a id="axis-12--references"></a>

#### References

References: \[[R9](#chapter-23--r9), [R10](#chapter-23--r10), [R16](#chapter-23--r16), [R24](#chapter-23--r24)\].

For general-distribution CVaR, including the probability-atom qualification, see [S4](#chapter-23--s4). For hazard rates and reliability models, see [M2](#chapter-23--m2).

<a id="axis-13"></a>

### Axis 13. Observability, modelability, identifiability, and uncertainty


[Facet contracts](#appendix-facet-contracts--axis-13) · [Cross-axis review](#appendix-cross-axis-review--axis-13) · [Mathematics reading guide](#appendix-mathematics-reading-guide)


**Question:** *What can we know about the system, how reliably, and with which analytical tools?*

**On this page**

- [Conceptual introduction](#axis-13--conceptual-introduction)
- [Scope and distinctions](#axis-13--scope-and-distinctions)
- [Classification hierarchy](#axis-13--classification-hierarchy)
- [Mathematical foundations](#axis-13--mathematical-foundations)
- [Analytical implications and related axes](#axis-13--analytical-implications-and-related-axes)
- [Worked classifications](#axis-13--worked-classifications)
- [Common misconceptions](#axis-13--common-misconceptions)
- [Minimum classification record](#axis-13--minimum-classification-record)
- [References](#axis-13--references)

**Classification facets:** [13.1 Access to states and mechanisms](#axis-13--131-access-to-states-and-mechanisms) · [13.2 Parameter and causal identification](#axis-13--132-parameter-and-causal-identification) · [13.3 Modeling suitability](#axis-13--133-modeling-suitability) · [13.4 Uncertainty source](#axis-13--134-uncertainty-source) · [13.5 Validation and evidence maturity](#axis-13--135-validation-and-evidence-maturity)

<a id="axis-13--conceptual-introduction"></a>

#### Conceptual introduction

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

<a id="axis-13--scope-and-distinctions"></a>

#### Scope and distinctions

Axis 13 is relational and inquiry-specific: the knowledge position depends on the referent, selected state/parameter definitions, instruments, data access, experiments, and available model families. An unobservable state in one instrumentation configuration can become observable after a sensor is added. A model calibrated on one period may have inadequate validity in another. No classification should attribute lack of knowledge intrinsically to every observer of the referent.

Axis 8 describes the dynamics and uncertainty representation of a particular mathematical model; Axis 13 asks what can be inferred about it and the referent, which information supports it, and its limits of validity. Axis 9 concerns sources of behavioral complexity, not the amount of uncertainty in a particular observer's knowledge. Axis 12 deals with consequences, criteria and assurance: a valid prediction of one variable is not proof that a system is safe or acceptable. Modelability and uncertainty can support but cannot replace assurance.

In control theory, observability has formal definitions under stated models; qualitative social or institutional inquiry may instead use notions of accessibility, evidence credibility, stakeholder perspective and explanatory adequacy. The taxonomy accommodates those differences without claiming that a linear algebra criterion applies directly to every enterprise, community or natural phenomenon.

**Cross-axis consistency.** Direct measurement, formal state observability and parameter/causal identification have distinct targets and criteria. A deterministic model (8.3.1) may have epistemic uncertainty because its parameters or structure are unknown. 13.2.2 requires explicit practical precision/results; it is not proof of successful practical identification. Model calibration, validation and monitoring concern a specific model version/use; they are not equivalent to the system assurance claim (12.3). Model-form uncertainty should be separated from parameter uncertainty even when both are recorded under 13.4.2. See the [facet contracts for Axis 13](#appendix-facet-contracts--axis-13) and [cross-axis comparisons](#appendix-cross-axis-review--axis-13).

<a id="axis-13--classification-hierarchy"></a>

#### Classification hierarchy

**Level 1: Observability, modelability, and uncertainty**

<a id="axis-13--131-access-to-states-and-mechanisms"></a>

##### 13.1 Access to states and mechanisms

This facet asks how quantities or conditions of interest become known. A direct measurement targets the quantity through an instrument or observation procedure; an indirect inference combines proxies with a model or reasoning. A hidden or latent state is not necessarily unobservable: it may leave distinguishable traces in the observations. Structural unobservability refers more strongly to an inability of the selected idealized model and observation scheme to distinguish certain states, even without ordinary measurement noise. Specify the target state, available signals, model, inputs, admissible states, timescale, and accuracy needed.

<a id="axis-13--1311-directly-measurable"></a>

###### 13.1.1 Directly measurable

**Definition.** A named target quantity can be measured directly by a defined sensing or collection procedure with stated units or coding convention, resolution and uncertainty; actual observations are a separate record.

A directly measurable quantity can be observed through a sensing or data-collection procedure intended to measure that target quantity, with specified resolution and accuracy. A tank's level may be measured by a level gauge; a service's handled transactions may be counted from recorded events. Such observations still depend on instrument calibration, sampling rules, coverage, and definitions.

Record the quantity, units, device or method, calibration, timing, and uncertainty. Direct does not mean exact or theory-free: a thermometer relies on a measurement model and a transaction register may omit events. Directly measuring selected states does not establish that every relevant state or mechanism of the system is known.

<a id="axis-13--1312-indirectly-observableinferable"></a>

###### 13.1.2 Indirectly observable/inferable

**Definition.** A state can be inferred from observations and a suitable model under specified input, horizon and accuracy conditions.

An indirectly observable quantity is not measured directly but leaves information in available observations such that it can be inferred under appropriate assumptions. A moving object's velocity may be inferred from successive position measurements if the motion model and sampling times are understood. A hidden tank state may be estimated by combining measured flows with known dynamics.

Specify the inference model, inputs, measurements, horizon, and attainable estimation accuracy. Under a formal observability claim, demonstrate that alternative candidate states can be distinguished under the defined model and information. A numerical estimate or a plausible proxy alone does not establish unique reconstruction; poor conditioning and noisy data may limit practical estimation even if structural observability holds.

<a id="axis-13--1313-partially-observablelatent"></a>

###### 13.1.3 Partially observable/latent

**Definition.** Relevant state components are hidden or incompletely known; latent variables may still be indirectly inferable.

A partially observed system has relevant state information that is missing from immediate measurements or cannot be fully reconstructed with the current evidence. A **latent** state is a variable not directly observed, such as internal wear or unreported demand. It may nonetheless be indirectly inferable under suitable assumptions. A queue length counted at one entrance does not necessarily reveal waiting times in other parts of the service.

Identify which state components are measured, hidden, constrained indirectly, or unresolved, and report what evidence supports any inference. Distinguish missing measurements, latent variables, and formal lack of observability: a hidden variable can be completely inferable, while another hidden component may remain indistinguishable under all available outputs.

<a id="axis-13--1314-structurally-unobservable-under-selected-modelsensors"></a>

###### 13.1.4 Structurally unobservable under selected model/sensors

**Definition.** Distinct admissible states produce indistinguishable ideal output histories under the selected model, sensors and admissible input/observation conditions.

Structural unobservability arises when distinct admissible internal states produce indistinguishable ideal output histories under the specified model and available observation/input conditions. Imagine two independent tanks whose only sensor reports their total water content, and whose individual changes cannot be distinguished by the defined inputs or dynamics. Different allocations between tanks can have the same observed total, however accurately it is measured.

State the model, state alternatives, sensors, and allowed input experiments; support the claim with an appropriate observability analysis or explicit indistinguishable alternatives. More precise repetitions of the same uninformative measurement may not solve structural unobservability. New sensor types, differently informative inputs, or a justified change of state definition may help. Do not confuse structural unobservability with poor calibration, short data records, or high noise.

<a id="axis-13--132-parameter-and-causal-identification"></a>

##### 13.2 Parameter and causal identification

This facet asks whether competing explanations can be distinguished from the supplied evidence. Even if the state trajectory can be inferred, parameters describing its mechanism may remain uncertain. **Structural identifiability** asks whether ideal information from the allowed experiments is, in principle, sufficient to distinguish parameters of a specified model. **Practical identifiability** asks whether the actual finite, noisy or limited observations constrain the quantities to useful precision. **Causal identification** asks whether an effect of changing one condition can be distinguished from rival influences under defensible design and assumptions. These are related but different inference problems, and no single test establishes all of them.

<a id="axis-13--1321-identifiable"></a>

###### 13.2.1 Identifiable

**Definition.** Admissible model parameter or structure alternatives have distinguishable ideal observation laws under a stated experiment class.

A parameter or model distinction is identifiable relative to a stated model and experiment class if different admissible values or structures yield distinguishable ideal observational laws. For example, if a proportional relation has a single unknown coefficient and a known nonzero input, an ideal measured response may distinguish that coefficient. In more complicated settings, the whole collection of outputs and experiment conditions may be needed.

Specify the quantity of interest, parameter domain, competing models if any, experiment class, identification criterion, and assumptions. Global structural identifiability concerns uniqueness throughout the stated domain; local results only establish distinctions in a neighborhood. Evidence of identifiability does not prove the specified model is physically correct, causally valid, or accurately estimated from finite data.

<a id="axis-13--1322-weaklypractically-identifiable"></a>

###### 13.2.2 Weakly/practically identifiable

**Definition.** In-principle distinction may hold but attainable parameter precision is weak with actual data; qualify structural vs practical.

This existing descriptor refers to an unknown quantity that may be distinguishable in principle but is weakly constrained in practice. Differences between predicted outcomes for rival parameter values may be very small relative to measurement noise, sampling limitations, input conditions, or sample size. A temperature sensor might in principle reveal cooling rates from the decay curve, but measurements clustered over an overly short interval may provide little information about the rate.

Assess attainable precision using suitable methods such as confidence regions, posterior distributions, profile likelihoods, or sensitivity to data and experiment conditions. Report which parameter or combination is weakly informed and what precision matters for the decision. Structural and practical identifiability are distinct: more informative observations can improve practical identifiability, while repeating a structurally uninformative experiment cannot establish unique parameters. The label does not assert successful practical identification; retain the measured uncertainty and evidence.

<a id="axis-13--1323-non-identifiableconfounded"></a>

###### 13.2.3 Non-identifiable/confounded

**Definition.** Non-identifiability concerns observational equivalence under a stated model and experiment; causal confounding concerns rival influences that obscure causal interpretation of associations. Qualify separately.

Non-identifiability means multiple parameter values, structures, or explanations cannot be distinguished by the admissible evidence under stated assumptions. If a measured output is determined only by the sum of two unknown coefficients, observing the sum does not reveal how it is divided between them. **Confounding**, in causal inference, refers to effects of other factors that obscure or bias interpretation of an observed association as a causal effect. For example, a relationship between road maintenance spending and subsequent failures may be affected by prior road condition, because damaged roads receive more maintenance and may also fail more often.

Record the observationally equivalent alternatives, the specified model, and the mechanism or assumptions behind any claimed confounding. Non-identifiability of parameters need not arise from causal confounding, and confounding must be analyzed in a specific causal model rather than inferred from correlation alone. The two concerns share the original compound code here but should be qualified separately.

<a id="axis-13--1324-intervention-dependent"></a>

###### 13.2.4 Intervention-dependent

**Definition.** The current evidence/design cannot distinguish a claimed effect or mechanism without an intervention, additional informative variation or stronger defensible assumptions.

This descriptor applies when distinguishing an effect, parameter or mechanism requires an intervention, independent variation, or another specifically informative design beyond the currently admissible passive observations and assumptions. An active pressure test might change a valve condition to distinguish leak mechanisms that lead to similar ordinary pressure readings. An organizational study might require a suitable policy change or quasi-experimental comparison to evaluate a causal hypothesis.

State what cannot be distinguished, what variation would be informative, whether it is feasible and ethical, and the assumptions connecting that variation to a causal or parametric result. Deliberate randomization is not required in every causal inference problem; observational identification may be possible under defensible design and assumptions. An intervention may also remain uninformative if it is uncontrolled, too small, or redundant with previous evidence.

<a id="axis-13--133-modeling-suitability"></a>

##### 13.3 Modeling suitability

Models represent selected aspects of a system for a purpose. A useful model can be a mechanistic equation, a data-driven predictor, a network representation, or a structured qualitative account of stakeholder experience. Greater detail does not automatically mean greater usefulness: unnecessary variables may be poorly identified or create unwarranted precision. Suitability depends on the question, available evidence, prediction or explanation requirements, regime, and cost of error. Multiple model families can be valid for different purposes within the same inquiry; the descriptor is a claim about adequacy or feasibility for a named use, not a general ranking of intellectual value.

<a id="axis-13--1331-mechanisticformal-modelable"></a>

###### 13.3.1 Mechanistic/formal modelable

**Definition.** Mechanistic or formal structure supports the stated analytical use under scoped assumptions and evidence.

A mechanistic model represents hypothesized or established mechanisms linking state, inputs and outcomes, often using structural equations, balances, logic or dynamics. For a bounded water tank, known geometry and conservation accounting may support a differential-equation model; a protocol may be modeled through formal rules. The model's mechanism and parameters must be credible for the intended questions.

State the mechanism, model abstraction, parameters, boundary conditions, evidence base, and use. Formal does not guarantee mechanistic or empirical truth: a mathematically precise rule can encode an inaccurate hypothesis. Mechanistic models can be capable of explanation, prediction, control design or scenario analysis only within their tested or justified validity domains.

<a id="axis-13--1332-empiricalstatistical-modelable"></a>

###### 13.3.2 Empirical/statistical modelable

**Definition.** Data-derived patterns support a stated predictive/descriptive use without requiring complete mechanism knowledge.

An empirical or statistical model learns or summarizes relationships in observed data without requiring a complete mechanistic explanation. A service operator might forecast daily demand from historical observations, day-of-week effects and known events. The model may predict well within a stable population even when detailed individual decision processes are not understood.

Identify target variables, training data, model family, validation method, operating population, and limits under changed conditions. Correlation or predictive success does not guarantee that interventions based on the predictor will have the forecasted causal effect. Empirical and mechanistic approaches can be combined; model suitability depends on intended use, not a presumption that one approach always supersedes the other.

<a id="axis-13--1333-qualitativesoft-systems-modelable"></a>

###### 13.3.3 Qualitative/soft-systems modelable

**Definition.** Structured qualitative or stakeholder-perspective representations support a named explanatory/inquiry purpose.

A qualitative or soft-systems representation helps investigate meanings, stakeholder perspectives, relationships, boundary choices, and causal hypotheses using structured descriptions rather than necessarily numeric predictions. A study of an organizational service might use process maps, rich pictures, interviews, alternative purpose statements, and a jointly reviewed problem framing to reveal conflicting requirements.

Specify whose perspectives are included, the evidence and interpretation process, the question, assumptions, and how conclusions will be checked or challenged. Qualitative models can be rigorous, traceable and useful for decisions even without numerical prediction. They should not be treated as arbitrary opinion, nor used as a substitute for quantitative performance evidence when the decision explicitly requires it.

<a id="axis-13--1334-model-limitedopen-world"></a>

###### 13.3.4 Model-limited/open-world

**Definition.** Incomplete or changing conditions limit requested model adequacy; local or qualitative models may remain useful.

A modeling inquiry is limited when important mechanisms, boundaries, actors, information, or conditions are not sufficiently stable or knowable to support the requested general predictions. An evolving market or a newly formed coordination network may admit local descriptions but not credible long-range general forecasting under a fixed mechanism. The environment may introduce previously unmodeled constraints or actors.

State the prediction horizon or question for which adequacy fails, sources of model limitations, and possible bounded scenarios or qualitative representations. This is not a claim that the system cannot be modeled at all. Here open-world denotes an inquiry open to changing or incomplete relevant conditions; it should not be confused with the formal open-world assumption in the ontology, which concerns what follows from absence of a fact.

<a id="axis-13--134-uncertainty-source"></a>

##### 13.4 Uncertainty source

Uncertainty can originate in variability represented by a model, limits of knowledge about its state or structure, disagreement over future scenarios and probabilities, or agents' ability to react strategically to a forecast. The same observed variation may support several interpretations depending on model resolution and evidence. Distinguish the source from the chosen representation: a probability distribution, interval, scenario, expert account, or qualitative description may be suitable for different uncertainty sources. Do not invent probabilities simply to make a calculation possible. Record assumptions, units, horizon, information position, and consequences of uncertainty for the decision.

<a id="axis-13--1341-aleatoryvariability"></a>

###### 13.4.1 Aleatory/variability

**Definition.** Variation modeled as stochastic or irreducible at the chosen resolution; specify law and assumptions.

Aleatory uncertainty denotes variability treated as stochastic or irreducible at the adopted level of modeling. A service may experience variable arrival times; even if their distribution is accurately estimated, the exact timing of the next arrival remains uncertain under that description. This is distinct from not knowing the arrival-rate parameter.

Specify the variable, sampling frame, probability law or empirical variability, and any known dependencies. The designation is relative to chosen resolution and model: additional information about a process may explain some apparent variability. A probability model is an assumption supported to varying degrees; describing uncertainty as aleatory does not establish independence or stationary probabilities.

<a id="axis-13--1342-epistemicknowledge-limited"></a>

###### 13.4.2 Epistemic/knowledge-limited

**Definition.** Limits of knowledge of states, parameters, mechanisms, measurements or model form; distinguish uncertainty within a model from uncertainty about model structure.

Epistemic uncertainty arises from incomplete knowledge about quantities, initial states, mechanisms, parameter values, measurement errors, or model structure. For an uninspected pipe, analysts may lack reliable knowledge of its roughness or damage; new inspection or controlled testing may reduce relevant uncertainty.

Record what is unknown, plausible alternatives or intervals, evidence quality, and feasible information-gathering actions. Some epistemic limits may be practically difficult or impossible to remove given the model or observation design. A probability distribution can express epistemic beliefs under stated assumptions, but a numerical probability is not obligatory. Model-form uncertainty (which equations or mechanisms are suitable) should not silently be combined with uncertainty about parameters within one model.

<a id="axis-13--1343-scenariodeep-uncertainty"></a>

###### 13.4.3 Scenario/deep uncertainty

**Definition.** Plausible future scenarios, probabilities or model/outcome assumptions cannot be credibly specified or agreed.

Deep or scenario uncertainty arises when plausible futures, relevant models, outcomes, or the probabilities of scenarios cannot be credibly specified or agreed for the inquiry. Long-term infrastructure planning may depend on alternative development, policy and technology trajectories without enough evidence to assign reliable probabilities to all alternatives.

Document scenario narratives and drivers, plausibility constraints, disputed assumptions, decision horizon, and outcomes across scenarios. Evaluate robustness or sensitivity rather than treating invented likelihoods as established frequencies. Scenario analysis can also be used when probabilities are known; using scenarios alone does not demonstrate deep uncertainty. Explicitly state where disagreement or knowledge limits prevent a defensible conventional probability law.

<a id="axis-13--1344-strategicreflexive-uncertainty"></a>

###### 13.4.4 Strategic/reflexive uncertainty

**Definition.** Agent choices and responses to forecasts, policies or other agents influence the outcomes.

Strategic uncertainty arises when outcomes depend on agents' choices and responses to one another. Reflexivity emphasizes that publishing a forecast, changing a rule, or making a measurement can itself alter the behavior being predicted. A traffic forecast recommending an alternative road may divert enough drivers to change actual congestion patterns.

Record relevant actors, their possible information and responses, assumptions about incentives and authority, and feedback to the measurement or model. Historical behavior may be unreliable if the policy or forecast changes incentives. Address these mechanisms using scenario analysis, strategic models, or participatory inquiry where appropriate. Strategic uncertainty can coexist with aleatory variation and epistemic uncertainty; it is not simply random error.

<a id="axis-13--135-validation-and-evidence-maturity"></a>

##### 13.5 Validation and evidence maturity

Evidence maturity concerns the relationship between a model, its purpose, and the available evidence that the representation is adequate for that purpose. Conceptual plausibility, calibration, validation, and continuing monitoring answer different questions. They are related but not an automatic, irreversible maturity ladder: a monitored model may be poorly validated, and a previously validated model may lose adequacy when its intended-use domain or configuration changes. Document the model version, use, acceptance criteria, data provenance, and evidence independent of data used to choose the model where feasible.

<a id="axis-13--1351-conceptual-hypothesis"></a>

###### 13.5.1 Conceptual hypothesis

**Definition.** Plausible or provisional model with limited use-specific evidence.

A conceptual hypothesis expresses a provisional model of relevant entities, relationships, mechanisms, or stakeholder accounts, with limited empirical testing. A team may propose that inspection delays contribute to equipment downtime before collecting operational records capable of distinguishing the proposed mechanism from rival explanations.

Use this descriptor when a representation is being formulated or explored rather than certified for the intended use. Record rationale, evidence available and missing, alternative hypotheses, necessary tests, and uncertainty. A coherent diagram or detailed mathematical model can remain a hypothesis; formal precision does not by itself establish validity.

<a id="axis-13--1352-calibrated-against-observations"></a>

###### 13.5.2 Calibrated against observations

**Definition.** Specified model quantities adjusted to fit selected observations; not independent validation.

Calibration adjusts model parameters, initial states, measurement coefficients or other specified choices to improve agreement with selected observations. A cooling model may fit a heat-loss coefficient so the simulated temperature curve agrees with an observed test. A fit can be good even when parameters are poorly identifiable or different model structures reproduce those same observations.

Document the fitted quantities, data selection, fitting objective, estimation method, residuals, uncertainty, configuration and time range. Distinguish calibration of an instrument from calibration of a system model. Do not infer prediction quality on new data, causal identification or suitability for a consequential use merely from agreement with calibration data.

<a id="axis-13--1353-validated-for-a-defined-use"></a>

###### 13.5.3 Validated for a defined use

**Definition.** Evidence supports adequacy for a named use, configuration, regime and acceptance criteria.

Validation establishes scoped evidence that a model is adequate for its intended application, according to explicit acceptance criteria and relevant conditions. A model for daily reservoir scheduling may be validated against held-out operating periods and agreed errors in daily storage predictions, while remaining unsuitable for second-by-second pressure transients. Validation is not a declaration of universal correctness.

State the intended decision or claim, configuration and regime, reference observations or other credible evidence, evaluation criteria and limitations. Separate tests used to tune the model from evidence evaluating its adequacy wherever feasible, and account for departures from the target population or conditions. Verification of implementation correctness supports but does not establish empirical validity. The level of confidence needed depends on the consequences of error (Axis 12).

<a id="axis-13--1354-continuously-updatedmonitored"></a>

###### 13.5.4 Continuously updated/monitored

**Definition.** Performance, uncertainty or drift are tracked and/or model updates made under explicit review and revalidation rules; monitoring or updating alone is not validation.

An updated or monitored model has an explicit process for tracking its predictions, uncertainty, calibration or validity as new observations arrive or conditions change. A forecast service may compare predicted demand with realized demand, flag drift, and trigger re-evaluation or recalibration. Updates may also alter model structure or parameter values.

Document which metrics are monitored, sampling and review cadence, drift or failure thresholds, update authority, evidence provenance, and criteria for revalidation after change. Monitoring and updating are distinct activities: one may monitor a fixed model without updating it. A model is not newly validated simply because its predictions are monitored or its parameters are frequently retrained.

<a id="axis-13--classification-guidance"></a>

##### Classification guidance

| Distinction | What is actually asserted? | What does not follow? |
|---|---|---|
| Direct vs. indirect access | The measurement/inference route to the stated state | Perfect accuracy, complete knowledge |
| Structural observability vs. identifiability | Uniqueness of states vs. model parameters under defined information | That a model is causally correct or practically well conditioned |
| Structural vs. practical identification | In-principle uniqueness vs. attainable precision | Good fit alone establishes either |
| Modelability vs. validation | Suitability of an abstraction vs. evidential support for its use | More detail or calibration guarantees better decisions |
| Source of uncertainty vs. representation | Why knowledge or outcomes are uncertain vs. how the uncertainty is encoded | A chosen probability law exhausts the uncertainty |
| Monitoring vs. validation | Evidence tracking versus demonstrated scoped adequacy | Monitoring repairs model-form error automatically |

![State observability, parameter identifiability and model predictive validity answer different questions from the same measurements.](../img/axes/14-knowledge-and-models.png)

*Figure 14. Different knowledge limitations call for different tests and interventions; none alone establishes causal truth.*

<a id="axis-13--mathematical-foundations"></a>

#### Mathematical foundations

The following six mathematical formalisms describe ways to formalize particular knowledge questions. Formal analysis is useful only where its defined model, measurement assumptions, experiments, and mathematical prerequisites are credible. The examples below use small hypothetical numbers for illustration; they are not estimates for actual systems.

<a id="axis-13--linear-system-observability"></a>

##### Linear-system observability

Imagine that a sensor measures vehicle position but not velocity. If constant velocity is assumed over the observation interval, position measured again one second later supplies information about both initial position and velocity. In another system, a sensor may always report the same sum of two states; measurements at multiple times may convey only the same combination, leaving the individual components indistinguishable.

For the linear time-invariant state-space model of [Axis 8](#axis-08), the baseline classical observability condition is:

<a id="axis-13--axis-13-formula-01"></a>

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

![Two ideal two-state observation histories: measured position at two times reveals constant velocity; repeated total-only measurements cannot distinguish two tank allocations.](../img/axes/13-observability.png)

*Pilot Figure 13-A. Repeated measurement can provide new independent information when dynamics reveal a hidden variable. Repetition of the same unchanging combination does not resolve structurally indistinguishable states. These examples assume the stated ideal measurement and input conditions.*

**Use and limits.** Full rank establishes structural observability of the specified LTI model with known inputs and ideal output history under its assumptions. The result does not imply accurate inference with finite, noisy, poorly sampled observations or an ill-conditioned observability problem. For continuous-time systems observed only at particular sample instants, examine the corresponding sampled model. The criterion does not generalize as a universal numerical test for societies, ecosystems or organizations. It is distinct from parameter identifiability.

<a id="axis-13--bayesian-updating-of-uncertainty"></a>

##### Bayesian updating of uncertainty

When evidence arrives, beliefs about unknown parameters or alternative explanations can be revised. Bayesian inference expresses this process by combining a probability law representing prior knowledge with a statistical model of how the evidence would be produced under each possible unknown value. Evidence favoring one explanation over another can shift their relative probabilities, without guaranteeing either is true.

<a id="axis-13--axis-13-formula-02"></a>

$$
 p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}
$$

Here $\theta$ is an uncertain parameter or hypothesis, $D$ is observed evidence, $p(\theta)$ is the prior distribution, $p(D\mid\theta)$ is the likelihood (the probability mass or density of that observation under a specified $\theta$), and $p(\theta\mid D)$ is the posterior distribution after conditioning on the evidence. $p(D)$ is the marginal probability mass or density of the evidence, obtained by summing or integrating likelihood times prior across the admissible values of $\theta$; it normalizes the posterior. The notation covers discrete or continuous cases with appropriate measure conventions.

**Read it aloud:** weight each previous possibility by how compatible the observed evidence is with that possibility, then normalize those weights into an updated probability distribution.

**Worked example.** An illustrative water network alarm analysis has two exclusive possibilities in a defined period: leak or no leak. Assume a prior leak probability of 0.10, an alarm probability of 0.80 if a leak occurs, and 0.20 if there is no leak. The joint weight for leak and alarm is $0.10\times0.80=0.08$; for no leak and alarm it is $0.90\times0.20=0.18$. The total alarm probability is 0.26. The posterior leak probability after an alarm is $0.08/0.26\approx0.308$, or about 31%. The alarm raises the modeled probability substantially without establishing certainty. All inputs are hypothetical.

**Use and limits.** Bayesian updating requires a specified and appropriate prior and likelihood, and positive marginal evidence support at the observed data. The result depends on assumptions about measurement errors, selection, model structure, and dependencies. A narrow posterior does not establish a correct model or causal relation. Where the probability law is disputed or unjustified, intervals, scenarios, qualitative evidence or sensitivity to alternative priors/likelihoods may be more appropriate.

<a id="axis-13--measurement-model-from-state-to-observed-value"></a>

##### Measurement model: from state to observed value

A measured signal may depend on both the true modeled state and instrument behavior. A water level gauge may translate a physical level into an electrical or recorded value, and the reading can differ from the expected signal because of calibration errors, noise, or other discrepancies. This relationship should be explicit rather than equating the reading with the entire internal condition.

<a id="axis-13--axis-13-formula-03"></a>

$$
y_t=h(x_t,\theta,u_t)+v_t,
$$

$x_t$ is the modeled state at time $t$, $\theta$ represents relevant parameters (for example, calibration coefficients), $u_t$ known or supplied inputs, and $h$ the measurement mapping to the expected or ideal measured coordinates. $v_t$ is an additive discrepancy term with compatible units. It may represent modeled random error, systematic discrepancies, or other residuals under specified assumptions; the equation alone does not assert that it has mean zero, is independent, or follows a Gaussian distribution. $y_t$ is the resulting observed output.

**Worked example.** Suppose a level sensor's ideal reading in meters is the actual level plus a known 0.05-meter calibration offset, encoded by $h$. A 2-meter level gives an ideal reading of 2.05 meters. If the additive measurement discrepancy at that instant is -0.01 meters, the observed value is 2.04 meters. A sensor reading of 2.04 meters alone cannot establish the exact state and error separately.

**Use and limits.** State the target, instrument response, sampling, resolution, bias/noise assumptions, and data provenance. Not all measurements admit a useful additive-error description; saturation, censoring, missingness or multiplicative effects may require alternatives. Inferring the state also requires the appropriate dynamics and inputs across the observation horizon. The existence of a sensor or a fitted model does not guarantee formal observability or adequate estimation precision.

<a id="axis-13--structural-identifiability-distinguishable-explanations"></a>

##### Structural identifiability: distinguishable explanations

To identify a model parameter, available experiments must produce observations that differ between admissible parameter values. One may know an output law precisely without uniquely knowing the mechanisms it aggregates. Global structural identifiability expresses this as a one-to-one relationship between admissible parameter values and their observational signatures under the stipulated experiment design or experiment class.

<a id="axis-13--axis-13-formula-04"></a>

$$
p(y_{0:T}\mid\theta_1,u_{0:T})
=p(y_{0:T}\mid\theta_2,u_{0:T})
\quad\Longrightarrow\quad \theta_1=\theta_2,
$$

The data history is $y_{0:T}$, the input history is $u_{0:T}$, and $\theta_1,\theta_2$ are two admissible candidate parameter vectors. The equality of the two conditional observation laws is interpreted as equality of the full probability law (not agreement at just one observed value). The implication arrow means that, if both candidate values produce the same observational law under the identification assumptions, then their values must coincide. In a fixed experiment this is injectivity for that experiment; when considering a class of admissible experiments, require distinguishability through the collection of permitted experiments (identical laws across the entire class imply equality), not necessarily uniqueness from every single experiment. Specify initial states, nuisance parameters, uncertainties and any equivalence conventions.

**Read it aloud:** if two candidate parameter values cannot be told apart by all the ideal evidence available in the stipulated experiment or experiment class, they must actually be the same for global structural identifiability.

**Worked example.** Suppose the ideal measured output at every input with a known scalar multiplier depends only on the sum of two unknown coefficients. Values $(2,3)$ and $(1,4)$ both yield a total of 5 and give identical results under that class of experiments. The total may be identifiable while its individual contributions are not. A new informative measurement or experiment that separately constrains one contribution can change the situation.

**Use and limits.** This criterion concerns structural uniqueness in a specified model and parameter domain. Practical identification may remain weak due to noise, sparse data, insensitive parameters, or poor experiment design. More data of an uninformative kind may not solve structural non-identifiability. Establishing that model parameters are uniquely determined is not the same as identifying causal effects between real-world variables under alternative interventions; causal identification additionally needs defensible causal assumptions and design.

<a id="axis-13--fisher-information-local-informativeness-of-evidence"></a>

##### Fisher information: local informativeness of evidence

Even when parameters are distinguishable in principle, some observations may be much more informative about them than others. If a small change in a parameter produces a noticeable change in the predicted distribution of data, observations can help discriminate nearby values. If the predicted distributions barely change, estimation is likely difficult. The Fisher information matrix formalizes this local statistical sensitivity for appropriate differentiable probability models.

<a id="axis-13--axis-13-formula-05"></a>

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

<a id="axis-13--first-order-uncertainty-propagation"></a>

##### First-order uncertainty propagation

An inferred output inherits some uncertainty from the uncertain inputs or states used to compute it. A small measurement error in a tank level, for example, can cause uncertainty in the estimated water volume. If the output is locally insensitive to a state variable, small uncertainties in that variable have little first-order effect; if it is highly sensitive, the effect may be amplified. Dependencies between state errors also matter.

<a id="axis-13--axis-13-formula-06"></a>

$$
\Sigma_z\approx J_g\,\Sigma_x\,J_g^{\top},
\qquad J_g=\left.\frac{\partial g}{\partial x}\right|_{\hat{x}}.
$$

$z=g(x)$ is a differentiable mapping from state $x$ to output $z$; $\hat{x}$ is the reference estimate at which it is approximated. $\Sigma_x$ is a covariance matrix describing uncertainties in the state (diagonal entries are variances and off-diagonal entries describe joint variation between state components). $J_g$ is the Jacobian, the matrix of local partial derivatives of each output component with respect to each state component. $\Sigma_z$ is the approximate covariance matrix of the output, and $J_g^{\top}$ is the transpose of the sensitivity matrix. The approximation sign signals that this treatment truncates the local expansion at first order.

**Read it aloud:** use the output's local sensitivity to each uncertain state variable, together with the magnitude and dependencies of those uncertainties, to estimate the uncertainty of the calculated output.

**Worked example.** Suppose water volume in a fixed-area tank is measured as $z=2x$ in cubic meters, where the water level $x$ is in meters and the area is 2 square meters. The sensitivity is 2 square meters. If the level's standard deviation is 0.10 meters, its variance is 0.01 square meters. The estimated volume variance is $2\times0.01\times2=0.04$ in squared cubic-meter units, giving an output standard deviation of 0.20 cubic meters. In this simple linear mapping with no additional uncertainty, the covariance relationship is exact. For nonlinear mappings the first-order approximation is generally local. If errors in different states are correlated, the off-diagonal covariance terms can amplify or reduce output variation.

**Use and limits.** Specify the state uncertainty representation, units, reference point and differentiability of the mapping. Large uncertainty, discontinuities, multimodal distributions or strong curvature may need Monte Carlo simulation, interval analysis or other models. Parameter and model-form uncertainty, independent measurement errors or future disturbances must be represented explicitly if they matter: propagating a state covariance alone does not include them. It does not establish that the covariance estimates or the model are correct.

<a id="axis-13--analytical-implications-and-related-axes"></a>

#### Analytical implications and related axes

| Information concern | Candidate response | Related axis |
|---|---|---|
| Relevant state is inaccessible or unobservable | Assess sensors/measurement maps; change instrumentation or model state; design informative input tests | [Axis 6](#axis-06), [Axis 8](#axis-08) |
| Certain parameters remain unresolved | Sensitivity analysis, structural/practical identifiability tests, experiment design | [Axis 8](#axis-08) |
| Rival causal explanations remain viable | Clarify mechanism and assumptions; seek suitable observational/interventional evidence or qualified alternatives | [Axis 1](#axis-01), [Axis 9](#axis-09) |
| Model disagreement or unreliable forecasts | Compare models, scenarios, error diagnostics and validation evidence; check distribution shift | [Axis 11](#axis-11) |
| Uncertainty affects a consequential decision | Calibrate uncertainty, test sensitivity and robustness, establish acceptance criteria and evidence | [Axis 12](#axis-12) |

Evidence maturity should be linked to the decision. A rough causal map may be adequate to reveal stakeholder disagreements; a consequential engineering control law may require quantified uncertainty, verification of assumptions, and independent test coverage. More detail is not automatically more trustworthy. For deep uncertainty or contested meanings, qualitative systems mapping and participatory scenarios are legitimate, clearly labeled approaches.

<a id="axis-13--worked-classifications"></a>

#### Worked classifications

<a id="axis-13--case-water-distribution-network-and-suspected-leakage"></a>

##### Case: water distribution network and suspected leakage

Suppose a utility records pressures and known valve commands but lacks direct observations of flow at several branches. Some pressure response data are compatible with multiple leak locations and pipe resistance settings. The aim is to identify where inspection is likely to be productive, not to certify public safety or prove a unique cause without corroboration.

| Facet | Candidate classification in the hypothetical inquiry | Evidence or next step |
|---|---|---|
| 13.1 | 13.1.1 pressure directly measured; 13.1.2 or 13.1.3 other states indirectly inferred or unresolved | Specify measurement accuracy and locations; test whether alternative hidden states produce distinct histories. 13.1.4 only if indistinguishability under the model/sensors is demonstrated. |
| 13.2 | 13.2.2 weakly constrained parameters; 13.2.3 rival leak/resistance hypotheses if observationally equivalent; 13.2.4 if active test is justified and needed | Compare predictions of competing explanations; assess informative pressure/flow measurements or controlled test variation subject to operational constraints. |
| 13.3 | 13.3.1 mechanistic network model; 13.3.2 empirical anomaly detection | Define intended inspection prioritization and required accuracy; distinguish detection from explanation. |
| 13.4 | 13.4.1 modeled demand variability; 13.4.2 unknown leakage, sensor biases or mechanisms | State probability or bounds assumptions separately; examine model-form alternatives. |
| 13.5 | 13.5.2 if fit to historical pressure data; 13.5.3 only with appropriate independent use-specific evidence; 13.5.4 when ongoing monitoring is specified | Compare estimates with independent inspection/measurements and track model performance as conditions change. |

The analysis may recommend better observation design when states are unresolved, a more informative experiment when parameters cannot be separated, or a change of model when predictions fail. Report which decision is supported and which alternatives remain observationally equivalent. Numerous sensors do not automatically make the exact leak location identifiable.

<a id="axis-13--contrasting-case-organizational-service-improvement"></a>

##### Contrasting case: organizational service improvement

An analyst may directly observe registered tasks and completion times but infer unrecorded workload and staff coordination from interviews and process records. An empirical forecasting model can be useful for routine demand while a participatory qualitative model exposes disputed service priorities. Limited historical data and policy changes can create epistemic and reflexive uncertainty. Calibration of the demand predictor does not establish that reducing a measured activity would causally improve service quality. The two model families can coexist, each with a scoped use and different validation criteria.

<a id="axis-13--common-misconceptions"></a>

#### Common misconceptions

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

<a id="axis-13--minimum-classification-record"></a>

#### Minimum classification record

- Referent and scoped decision/inquiry; associated model, configuration, operating and validation domains.
- Distinct states, parameters, structures and causal effects of interest; measurement devices, observed outputs, sampling and observation horizons.
- Inputs and admissible experiments; observable or indistinguishable alternatives; structural and practical identification methods and attained precision where applicable.
- Model family, intended use, evidence adequacy, omitted mechanisms, input and measurement assumptions.
- Uncertainty sources and representations (variability, knowledge, scenarios, strategic response), provenance, and unresolved alternatives.
- Calibration data, evaluation criteria, validation evidence and its independence/limitations; monitoring, update/revalidation triggers and decision consequences.
- Qualified assertion status, reviewers, dates and evidence references.

Maintain different claims for access to state, parameter identification, causal identification, use-specific model validity, and evidence maturity. No universal numerical threshold for adequacy or modelability is implied by these descriptors.

<a id="axis-13--references"></a>

#### References

References: [R11](#chapter-23--r11) (system analysis), [R12](#chapter-23--r12) (models and viewpoints), [R22](#chapter-23--r22) (sensors and observations), [R27](#chapter-23--r27) (measurement uncertainty and propagation). The examples are illustrative calculations or conceptual cases; formal results apply under the locally stated assumptions.

For first-order uncertainty propagation, see [S3](#chapter-23--s3). For feedback and observability, see [M1](#chapter-23--m1).

<a id="part-3"></a>

## Part III — Applying the taxonomy in systems engineering and analysis



This part turns the vocabulary into a practical classification workflow, links questions to methods, and demonstrates scoped profiles in natural, technical, institutional and mixed systems. Begin with the procedure; use cases to test the meaning of candidate assignments, not as empirical assessments.

<a id="part-3--contents"></a>

### Contents

- [14. An operational classification procedure](#chapter-14)
  - [14.1 Classification is a function of system *and context*](#chapter-14--141-classification-is-a-function-of-system-and-context)
  - [14.2 Minimum classification record](#chapter-14--142-minimum-classification-record)
- [15. Crosswalk: system questions, characteristics, and methods](#chapter-15)
  - [15.1 Use more than one method when the system crosses domains](#chapter-15--151-use-more-than-one-method-when-the-system-crosses-domains)
  - [15.2 The engineering lifecycle crosswalk](#chapter-15--152-the-engineering-lifecycle-crosswalk)
- [16. Case studies: applying all 13 axes](#chapter-16)
  - [Case A — Natural watershed under drought and land-use change](#chapter-16--case-a--natural-watershed-under-drought-and-land-use-change)
  - [Case B — Aircraft flight-control system in a larger aircraft](#chapter-16--case-b--aircraft-flight-control-system-in-a-larger-aircraft)
  - [Case C — Hospital medication delivery as a sociotechnical service](#chapter-16--case-c--hospital-medication-delivery-as-a-sociotechnical-service)
  - [Case D — Regional electric power system as a cyber-physical SoS candidate](#chapter-16--case-d--regional-electric-power-system-as-a-cyber-physical-sos-candidate)
- [17. Additional cross-domain examples](#chapter-17)
- [Source-informed case profiles](#appendix-source-informed-cases)
- [Method-selection exercises](#appendix-method-exercises)
- [Evaluating classification agreement](#appendix-classification-validation)

<a id="chapter-14"></a>

### 14. An operational classification procedure



**On this page**

- [14.1 Classification is a function of system *and context*](#chapter-14--141-classification-is-a-function-of-system-and-context)
- [14.2 Minimum classification record](#chapter-14--142-minimum-classification-record)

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

![Classification workflow beginning with the inquiry and system boundary and returning from review to scope.](../img/application/15-classification-workflow.png)

*Figure 15. Classification is iterative: define the inquiry and scope; profile the layers; select methods; challenge claims and document provenance.*

**Semantic review checkpoint.** Before committing a profile, use the [facet contracts](#appendix-facet-contracts) to identify assertion subject and local selection rules, and the [cross-axis review](#appendix-cross-axis-review) to check overlapping claims. From step 8 distinguish genuine contradiction from changed model, operand, task, boundary or time. Maintain separate applicability, polarity, modality, review status, evidence and provenance; an unassigned value is not false. See the [worked profile and consistency tests](#appendix-consistency-tests).

<a id="chapter-14--141-classification-is-a-function-of-system-and-context"></a>

#### 14.1 Classification is a function of system *and context*

One can represent the resulting set of labels as:

<a id="chapter-14--section-14-formula-01"></a>

$$
\mathcal{C}(S,q,b,t,e)=\{c_1,c_2,\ldots,c_k\}
$$

where **S** is the referent system, **q** the inquiry, **b** the boundary/viewpoint, **t** the time or lifecycle condition, **e** the available evidence, and **C** a set of qualified classification assertions. Grouping these assertions by axis yields $\mathcal P(s,q)$ in [Section 3.1](#chapter-03--31-from-systemhood-to-classification-and-analysis); the apparent functional notation describes the produced profile, not an inevitable or uniquely determined truth. Competing assessments can be retained. Classifications need not be permanent or independent of study context.

<a id="chapter-14--142-minimum-classification-record"></a>

#### 14.2 Minimum classification record

A recommended practical record looks like this:

| Field | Purpose |
|---|---|
| System name and unique ID | Stable reference for the selected SoI |
| Inquiry/decision | Explains why a system is being classified |
| Boundary and exclusions | Prevents silent scope changes |
| Context and environment | Documents interactions and external conditions |
| Primary functions/outcomes | Connects taxonomy to stakeholder and scientific questions |
| Axis/subdimension/value | Stores one or many controlled labels |
| Assertion target and modality | Distinguishes referent, relation, model, scenario, requirement and evidence-backed assessment |
| Applicability, polarity and review status | Distinguishes missing/unassessed values, not applicable, explicit negative, contested and superseded claims |
| Evidence and confidence | Separates observed data, model results, interpretations and requirements; confidence has a specified meaning |
| Operating regime and timeframe | Defines when the classification applies |
| Analytical methods selected | Links classification to planned work |
| Owner/reviewer/version | Makes the profile maintainable |

For a formal knowledge base, classification should be encoded as **claims with provenance**, rather than unqualified attributes detached from their evidence.

<a id="chapter-15"></a>

### 15. Crosswalk: system questions, characteristics, and methods



**On this page**

- [15.1 Use more than one method when the system crosses domains](#chapter-15--151-use-more-than-one-method-when-the-system-crosses-domains)
- [15.2 The engineering lifecycle crosswalk](#chapter-15--152-the-engineering-lifecycle-crosswalk)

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

<a id="chapter-15--151-use-more-than-one-method-when-the-system-crosses-domains"></a>

#### 15.1 Use more than one method when the system crosses domains

Many high-consequence systems need complementary models. A regional power grid might combine electrical power-flow models, control-theoretic frequency models, stochastic component reliability models, cyber threat models, and institutional coordination models. These representations answer **different questions**. Joining them requires explicit interface variables and assumptions, not just placing their outputs in the same report.

<a id="chapter-15--152-the-engineering-lifecycle-crosswalk"></a>

#### 15.2 The engineering lifecycle crosswalk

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

<a id="chapter-16"></a>

### 16. Case studies: applying all 13 axes



**On this page**

- [Case A — Natural watershed under drought and land-use change](#chapter-16--case-a--natural-watershed-under-drought-and-land-use-change)
- [Case B — Aircraft flight-control system in a larger aircraft](#chapter-16--case-b--aircraft-flight-control-system-in-a-larger-aircraft)
- [Case C — Hospital medication delivery as a sociotechnical service](#chapter-16--case-c--hospital-medication-delivery-as-a-sociotechnical-service)
- [Case D — Regional electric power system as a cyber-physical SoS candidate](#chapter-16--case-d--regional-electric-power-system-as-a-cyber-physical-sos-candidate)

The examples below describe **particular systems of interest and inquiries**, not universal labels for every system bearing the same name. They demonstrate why a faceted profile is more informative than a single classification. The descriptions are hypothetical and do not establish actual evidence; cross-axis claims may concern distinct views, model versions or roles. See the [consistency tests](#appendix-consistency-tests) for fixed-scope examples and negative inference tests.

<a id="chapter-16--case-a--natural-watershed-under-drought-and-land-use-change"></a>

#### Case A — Natural watershed under drought and land-use change

**Inquiry:** Estimate water availability and flood/drought effects under alternative land-management and climate scenarios. **SoI:** watershed hydrological-ecological processes. **Boundary:** catchment draining to a specified outlet. Declare the inclusion of each reservoir or abstraction in each separate view; for a hydrological-only view, external management organizations and their decisions are context relationships, not constitutive parts.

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
| 10. Control/governance | Natural regulation where evidenced; distributed water-management authority in a separately named governance view, or external influence in the hydrological-only view |
| 11. Evolution | Erosion, ecological succession, infrastructure and land-use change |
| 12. Assurance/value | Flood safety, water security, ecological condition, agriculture, distributional water rights |
| 13. Knowledge limits | Sparse measurements, scenario uncertainty, structural model uncertainty |

**Candidate methods:** hydrological mass balance, distributed catchment models, GIS/spatial analysis, climate scenarios, ecological and social impact assessment, multiobjective planning. **Major failure mode:** treating the hydrological catchment boundary as if it also enclosed all relevant economic, jurisdictional, or ecological consequences.

<a id="chapter-16--case-b--aircraft-flight-control-system-in-a-larger-aircraft"></a>

#### Case B — Aircraft flight-control system in a larger aircraft

**Inquiry:** Demonstrate commanded stability and acceptable safety under specified flight and failure conditions. **SoI:** flight-control subsystem; the aircraft, crew, maintenance systems, and atmospheric environment remain important to context.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Intentionally engineered product |
| 2. Composition | Cyber-physical: sensors, computers, actuation and control surfaces within the subsystem boundary; crew interact externally in this view (include them only in a broader sociotechnical view) |
| 3. Function | Sense, compute, control/regulate aircraft motion |
| 4. Engineering context | Product subsystem within aircraft product; supported by service/enterprise lifecycle systems |
| 5. Scale | Fast control dynamics; lifecycle spans years and many aircraft |
| 6. Architecture | Redundant, hierarchical and distributed components; explicit interfaces |
| 7. Boundary/coupling | Strong feedback coupling to aerodynamic plant; external weather and pilot inputs |
| 8. Dynamics | Continuous flight dynamics, discrete mode transitions, nonlinear behavior; local linear models may be used |
| 9. Complexity | Complicated integrated engineering; nonlinear coupling and hypothesized emergent failure interactions require mechanism and scenario evidence |
| 10. Control/governance | Closed-loop automated control plus human and supervisory authority |
| 11. Evolution | Certification baseline, upgrades, maintenance, retirement |
| 12. Assurance/value | Safety-critical, high availability and fault-tolerance obligations |
| 13. Knowledge limits | Sensor/state-estimation constraints, model fidelity, rare-failure evidence |

**Candidate methods:** requirements traceability, architecture and interface models, control and stability analysis, hybrid-mode analysis, fault trees, FMEA, scenario simulation, verification and validation, assurance argument. **Major failure mode:** showing nominal control stability while neglecting mode confusion, common-cause failures, or interaction between automation and human operators.

<a id="chapter-16--case-c--hospital-medication-delivery-as-a-sociotechnical-service"></a>

#### Case C — Hospital medication delivery as a sociotechnical service

**Inquiry:** Reduce medication errors without degrading access or increasing staff workload unacceptably. **SoI:** end-to-end medication ordering, verification, dispensing, administration, and monitoring within a hospital.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Deliberately designed institutional workflow with historical/evolving practices |
| 2. Composition | People, professional roles, software, physical medications, devices, procedures |
| 3. Function | Transform clinical orders into safe treatment delivery; coordinate information and resources |
| 4. Engineering context | Human-intensive service within an enterprise; embedded products and external services |
| 5. Scale | Individual actions, ward workflows, hospital-wide operations; minutes to months |
| 6. Architecture | Layered decisions, interdepartmental handoffs, digital records, local autonomy |
| 7. Boundary/coupling | Interfaces and dependencies on labs, suppliers, pharmacy and patients; regulations constrain practice. Strength of coupling requires specified response and evidence. |
| 8. Dynamics | Discrete-event and queueing behavior; feedback through monitoring and escalations |
| 9. Complexity | Variable demand, shifting priorities, human adaptation, workarounds |
| 10. Control/governance | Clinician judgment, institutional protocols, professional and regulatory oversight |
| 11. Evolution | Changes in staffing, software, guidelines, clinical practice, patient mix |
| 12. Assurance/value | Patient safety, privacy, care quality, timeliness, workforce wellbeing, cost |
| 13. Knowledge limits | Incomplete error reporting, qualitative context, workflow variability |

**Candidate methods:** process mapping, service blueprinting, human factors, discrete-event simulation, hazard analysis, causal analysis, participatory systems mapping, safety monitoring. **Major failure mode:** assuming a technically correct software workflow necessarily yields safe practice in the presence of time pressure, local workarounds, and conflicting incentives.

<a id="chapter-16--case-d--regional-electric-power-system-as-a-cyber-physical-sos"></a>

<a id="chapter-16--case-d--regional-electric-power-system-as-a-cyber-physical-sos-candidate"></a>

#### Case D — Regional electric power system as a cyber-physical SoS candidate

**Inquiry:** Improve reliability and decarbonization while retaining affordable service and resilience to outages. **SoI:** a selected region’s generation, transmission, distribution, grid operations, and market/coordination arrangements. Whether it is formally an **SoS** depends on the independence of its participating systems and chosen SoI boundary.

| Axis | Illustrative profile |
|---|---|
| 1. Origin | Designed infrastructure co-evolving with demand, markets, and regulation |
| 2. Composition | Electrical, mechanical, computational, human, economic, institutional |
| 3. Function | Transform/generate, transport, store, exchange, and regulate energy |
| 4. Engineering context | Service and enterprise contexts; a possible SoS coordination mode (directed, acknowledged, collaborative or virtual) depends on demonstrated constituent independence and coordination. Federated allocation/governance is a separate 6.3/10.4 description. |
| 5. Scale | Devices to continental networks; subsecond to multidecade phenomena |
| 6. Architecture | Interconnected network, mixed central/decentral dispatch, multiple administrative domains |
| 7. Boundary/coupling | Physical network coupling (strength qualified by modeled/measured perturbation, regime and direction); fuel, weather, cyber, and financial dependencies |
| 8. Dynamics | Differential-algebraic dynamics, discrete switching, stochastic demand and renewables |
| 9. Complexity | Cascades, constraints, multi-actor adaptation, time-scale interaction |
| 10. Control/governance | Automatic local control, supervisory dispatch, multiple owners and regulators |
| 11. Evolution | Asset aging, grid expansion, changing generation mix, software upgrades |
| 12. Assurance/value | Reliability, safety, security, affordability, emissions, resilience |
| 13. Knowledge limits | Forecast and model error, hidden dependencies, rare compound events |

**Candidate methods:** power-flow and transient stability models, network reliability, market and optimization models, cyber-physical risk analysis, scenario planning, co-simulation, resilience testing. **Major failure mode:** separately optimizing generation, markets, and reliability without representing the mechanisms that couple them.

<a id="chapter-17"></a>

### 17. Additional cross-domain examples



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

<a id="part-4"></a>

## Part IV — Formal ontology and implementation guidance



This part connects the navigational hierarchy to typed relations, evidence and qualified assertions. The semantic review spells out the facet contracts and conditions of valid comparison. The research-grade roadmap is a separate future development path, not a claim that implementation or inter-rater testing is complete.

<a id="part-4--contents"></a>

### Contents

- [18. A browsing hierarchy to complement the 13 axes](#chapter-18)
- [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19)
  - [19.1 What the ontology must represent: entities, kinds, roles, and assertions](#chapter-19--191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions)
  - [19.2 Key ontological distinctions and category errors](#chapter-19--192-key-ontological-distinctions-and-category-errors)
  - [19.3 A richer relation vocabulary, grouped by semantic family](#chapter-19--193-a-richer-relation-vocabulary-grouped-by-semantic-family)
  - [19.4 Relation properties and legitimate inference](#chapter-19--194-relation-properties-and-legitimate-inference)
  - [19.5 Relations that are naturally n-ary](#chapter-19--195-relations-that-are-naturally-n-ary)
  - [19.6 Boundaries, time, identity, and competing viewpoints](#chapter-19--196-boundaries-time-identity-and-competing-viewpoints)
  - [19.7 Formalize uncertainty, truth status, and provenance separately](#chapter-19--197-formalize-uncertainty-truth-status-and-provenance-separately)
  - [19.8 How classification assertions connect to the 13 axes](#chapter-19--198-how-classification-assertions-connect-to-the-13-axes)
  - [19.9 YAML implementation contract: structure and field semantics](#chapter-19--199-yaml-implementation-contract-structure-and-field-semantics)
  - [19.10 Validation strategy: syntax, structure, semantics, and assurance](#chapter-19--1910-validation-strategy-syntax-structure-semantics-and-assurance)
  - [19.11 Competency questions: what the ontology should let us answer](#chapter-19--1911-competency-questions-what-the-ontology-should-let-us-answer)
  - [19.12 Alignment with established modeling and knowledge standards](#chapter-19--1912-alignment-with-established-modeling-and-knowledge-standards)
- [Semantic consistency and application](#appendix-semantic-consistency)
  - [Facet contracts](#appendix-facet-contracts)
  - [Cross-axis comparisons](#appendix-cross-axis-review)
  - [Compound descriptors and scope](#appendix-compound-descriptors)
  - [Consistency tests](#appendix-consistency-tests)
- [20. Where the framework may still need more dimensions](#chapter-20)
- [21. Research, validation and practical integration](#chapter-21)

<a id="chapter-18"></a>

### 18. A browsing hierarchy to complement the 13 axes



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

<a id="chapter-19"></a>

### 19. Ontological relations, distinctions, and a machine-readable systems knowledge model



**On this page**

- [19.1 What the ontology must represent: entities, kinds, roles, and assertions](#chapter-19--191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions)
- [19.2 Key ontological distinctions and category errors](#chapter-19--192-key-ontological-distinctions-and-category-errors)
- [19.3 A richer relation vocabulary, grouped by semantic family](#chapter-19--193-a-richer-relation-vocabulary-grouped-by-semantic-family)
  - [A. Type systems, vocabulary, and identity](#chapter-19--a-type-systems-vocabulary-and-identity)
  - [B. Constitution, aggregation, membership, and space](#chapter-19--b-constitution-aggregation-membership-and-space)
  - [C. Interaction, interface, flows, and coupling](#chapter-19--c-interaction-interface-flows-and-coupling)
  - [D. Function, capability, behavior, and allocation](#chapter-19--d-function-capability-behavior-and-allocation)
  - [E. Institutions, authority, agency, and rights](#chapter-19--e-institutions-authority-agency-and-rights)
  - [F. Dependencies, mechanisms, and causality](#chapter-19--f-dependencies-mechanisms-and-causality)
  - [G. Models, semantics, provenance, and lifecycle](#chapter-19--g-models-semantics-provenance-and-lifecycle)
  - [H. Requirements, risks, and assurance traceability](#chapter-19--h-requirements-risks-and-assurance-traceability)
- [19.4 Relation properties and legitimate inference](#chapter-19--194-relation-properties-and-legitimate-inference)
- [19.5 Relations that are naturally n-ary](#chapter-19--195-relations-that-are-naturally-n-ary)
- [19.6 Boundaries, time, identity, and competing viewpoints](#chapter-19--196-boundaries-time-identity-and-competing-viewpoints)
- [19.7 Formalize uncertainty, truth status, and provenance separately](#chapter-19--197-formalize-uncertainty-truth-status-and-provenance-separately)
- [19.8 How classification assertions connect to the 13 axes](#chapter-19--198-how-classification-assertions-connect-to-the-13-axes)
- [19.9 YAML implementation contract: structure and field semantics](#chapter-19--199-yaml-implementation-contract-structure-and-field-semantics)
- [19.10 Validation strategy: syntax, structure, semantics, and assurance](#chapter-19--1910-validation-strategy-syntax-structure-semantics-and-assurance)
- [19.11 Competency questions: what the ontology should let us answer](#chapter-19--1911-competency-questions-what-the-ontology-should-let-us-answer)
- [19.12 Alignment with established modeling and knowledge standards](#chapter-19--1912-alignment-with-established-modeling-and-knowledge-standards)

The 13 axes classify systems; an **ontology** additionally describes what kinds of things exist *in the model*, how those things relate, and which inferences are permitted. This difference is fundamental. Two systems may both be sociotechnical, distributed, dynamic, and mission-critical while having radically different constituent relationships, contractual responsibilities, control loops, hazards, and dependencies. The graph of relationships gives a classification its explanatory and engineering value.

This section supplies an **proposed ontology profile** suitable for adaptation to systems-science studies, systems analysis, architecture repositories, and MBSE. It is **not** an official INCOSE/ISO/OMG ontology or an exact serialization of SysML v2. It intentionally distinguishes *ontological claims about a referent* from *analytical assumptions, classifications, requirements, and evidence-backed judgments*. Formal alignments with SysML v2, OWL, SKOS, PROV-O, and SHACL would require additional mappings, not simply changing file extensions \[[R17](#chapter-23--r17)–[R22](#chapter-23--r22)\].

**Master relationship table.** The table begins with foundational system relations, followed by a broader set of typed relations. It is intentionally written in ordinary systems-engineering language: the first column gives a human-readable relation; [Section 19.3](#chapter-19--193-a-richer-relation-vocabulary-grouped-by-semantic-family) specifies the more precise candidate predicate names, operand types, and inference caveats. None of these labels is automatically a normative OWL/SysML property. The table is a reference catalog, not a claim that every edge belongs in every model.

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

1. **`is-a` describes a subtype, not membership of an individual in a class.** Read `LithiumIonBattery is-a Battery` as class specialization (`specializes` or `subclass_of`); read `BatteryUnit17 instance-of LithiumIonBattery` as class instantiation (`instance_of`). Taxonomic inference is valid only when the class membership conditions really establish inclusion. OWL distinguishes subclass axioms from class assertions \[[R17](#chapter-23--r17)\].
2. **Parthood, membership, containment, and constituency are distinct relations.** Use `structural_part_of` for a defined whole–part relation, `member_of` for organizational/collection membership, `contained_in` for containment, and `constituent_system_of` when system-of-systems independence matters. These relations have different logical and temporal rules.
3. **Interaction, connection, interface, and flow are distinct.** `connects_to` establishes connectivity, `has_interface` identifies an interaction surface or contract, `exchanges_with` records exchange, and directed flows need source, target, operand, and operating conditions. `interacts-with` is a useful human-readable umbrella but too broad to support strong inferences by itself.
4. **Role, function, capability, performance, and purpose are distinct.** `has_role_in` is scoped to a context, `performs` concerns a function, `provides_capability` concerns a conditional ability, and measured performance needs observations and acceptance criteria. A normative purpose cannot be inferred solely from behavior.
5. **Dependencies, constraints, influences, and causes require separate predicates.** `depends_on` identifies a directed reliance, `constrains` limits admissible states or designs, `affects` notes influence, and `causes` requires substantive causal justification. Neither an observed correlation nor dependency alone proves causation.
6. **Authority is not technical control.** `owned_by`, `operated_by`, `controlled_by`, `commanded_by`, `governed_by`, and `regulated_by` differ in rights, responsibilities, and mechanisms. A relation may be true only during a particular contract or emergency declaration.
7. **Models, specifications, evidence, and realized systems are different referents.** `models` / `modeled_by`, `specifies`, `supported_by`, `verifies`, and `validates` should not be collapsed into a generic `describes` predicate.
8. **Temporal and contextual qualifications are usually necessary.** Scope, viewpoint, valid time, source, status, and uncertainty belong to each relationship claim as appropriate; absence of a link in an open-world graph does not imply the opposite claim. A given predicate is not symmetric, transitive, or causal by default \[[R17](#chapter-23--r17)–[R21](#chapter-23--r21)\].

For classes $A$ and $B$ and individual $x$, the intended `is-a` / `instance-of` semantics can be expressed as:

<a id="chapter-19--section-19-formula-01"></a>

$$
A \sqsubseteq B \quad\Longrightarrow\quad \forall x\,(x\in A \Rightarrow x\in B)
$$

Neither parthood nor operational dependence entails class specialization or causation:

<a id="chapter-19--section-19-formula-02"></a>

$$
\mathrm{partOf}(x,y,c,t) \not\Rightarrow \mathrm{isA}(x,y)
$$

<a id="chapter-19--section-19-formula-03"></a>

$$
\mathrm{dependsOn}(x,y,c,t) \not\Rightarrow \mathrm{causes}(y,x,c,t)
$$

**Relationship registry versus implementation coverage.** The master table is the human-facing *candidate vocabulary*. [Section 19.3](#chapter-19--193-a-richer-relation-vocabulary-grouped-by-semantic-family) defines detailed semantics for many of its rows; an implementation may select a **core subset**, plus a human-label-to-predicate mapping so that familiar labels such as `is-a` remain discoverable. Creating a production ontology requires normalizing labels, defining domains/ranges and qualification rules, and making any additional predicates explicit in the machine vocabulary.

<a id="chapter-19--191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions"></a>

#### 19.1 What the ontology must represent: entities, kinds, roles, and assertions

The core ontology should distinguish a referent identifier $s$, its scoped description $\mathcal S^0_{s,q}$, and the assertions about both. An admissible description identifies elements, typed organizing relationships or constraints, and a membership policy; the ontology records and qualifies those commitments rather than assuming every asserted description is correct. A `SystemView` record may link the referent, context, boundary policy, element references, organizing relation/constraint references, and evidence. Classification assertions link that same referent and context to the profile in [Section 3.1](#chapter-03--31-from-systemhood-to-classification-and-analysis).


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

A useful top-level typing inventory distinguishes **enduring referents** (people, equipment, institutions), **occurrents** (events, processes, activities), **abstract structures** (formal systems, mathematical objects), **information artifacts** (plans, models, requirements, evidence), and **contexts** (viewpoints, scenarios, boundaries). These categories need not be globally disjoint. Under [Section 1.1](#chapter-01--11-formal-definition-and-criteria-for-systemhood), `System` is a broad kind of organized whole whose instances may occupy more than one such category; it is not restricted to enduring physical objects. This is a pragmatic separation, not a claim that all philosophical ontologies adopt exactly these labels. In particular, a software service can be represented both as a deployed operational system and as a specification or implementation artifact: the relationship between these representations must be made explicit.

An ontology graph can be expressed as:

<a id="chapter-19--section-19-formula-04"></a>

$$
\mathcal K=(\mathcal C,\mathcal I,\mathcal P,\mathcal A,\mathcal Q,\mathcal V)
$$

where **$\mathcal C$** is the set of classes and defined concepts; **$\mathcal I$** contains identified individuals; **$\mathcal P$** is the predicate vocabulary; **$\mathcal A$** is the set of contextual assertions; **$\mathcal Q$** is the set of constraints and reasoning rules; and **$\mathcal V$** is the set of controlled vocabularies, including the thirteen axes. These symbols describe an information model, not a physical system's dynamics.

For a particular relation claim, use a first-class assertion object:

<a id="chapter-19--section-19-formula-05"></a>

$$
 a_i=(s_i,p_i,o_i,c_i,[t_i^-,t_i^+),m_i,e_i,\sigma_i)
$$

where **$s_i$** and **$o_i$** are its subject and object, **$p_i$** the typed predicate, **$c_i$** the context/viewpoint, **$[t_i^-,t_i^+)$** its valid-time interval, **$m_i$** the epistemic modality (observed, specified, inferred, hypothesized, required), **$e_i$** the evidence/provenance references, and **$\sigma_i$** the assertion's review status (asserted, provisional, contested, rejected, superseded). Context and time qualifiers may be absent only when the predicate's meaning truly supports an unqualified claim.

This *reified assertion* design makes contradictory stakeholder accounts representable without silently choosing one as truth. It also supports evidence updates, temporal reasoning, and configuration changes.

![A classified-as claim links a particular entity to a taxon and carries contextual qualifiers and evidence.](../img/ontology/16-ontology-assertion.png)

*Figure 16. A qualified assertion is a first-class object, not an unqualified type edge; it can remain provisional or contested.*

<a id="chapter-19--192-key-ontological-distinctions-and-category-errors"></a>

#### 19.2 Key ontological distinctions and category errors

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

**Important nuance on “is-a.”** Some modeling platforms use `is-a` informally for both *subclass of* (class-to-class) and *instance of* (individual-to-class). A rigorous profile should use separate predicates: `specializes` or `subclass_of` for the former, and `instance_of` for the latter. A controlled-vocabulary `broader` relation is a navigational concept relation and is **not automatically equivalent** to formal subclassing: SKOS explicitly provides its own semantics for concept hierarchies and mappings \[[R18](#chapter-23--r18)\].

**Important nuance on system-of-interest roles.** Use `System` for the broad kind of identifiable organized whole, `system_of_interest` for a contextual role, and `structural_part_of`, `functional_subsystem_of` and `constituent_system_of` for scoped relationships with distinct criteria. Inside/outside status is determined by the declared boundary rather than by these type names. A power grid can be external to a hospital's medication process in one study and be the SoI in another. Preserve its stable identity while qualifying each role by context.

<a id="chapter-19--193-a-richer-relation-vocabulary-grouped-by-semantic-family"></a>

#### 19.3 A richer relation vocabulary, grouped by semantic family

The following is a **candidate relation catalog**, not a claim that every predicate is standardized. Domain and range describe *recommended operand categories*. Some predicates are binary for ease of navigation but ought to be represented as contextual assertions when conditions matter. A relation should not be regarded as universally transitive, symmetric, or causal unless that is justified explicitly.

<a id="chapter-19--a-type-systems-vocabulary-and-identity"></a>

##### A. Type systems, vocabulary, and identity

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

<a id="chapter-19--b-constitution-aggregation-membership-and-space"></a>

##### B. Constitution, aggregation, membership, and space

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

<a id="chapter-19--c-interaction-interface-flows-and-coupling"></a>

##### C. Interaction, interface, flows, and coupling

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

<a id="chapter-19--d-function-capability-behavior-and-allocation"></a>

##### D. Function, capability, behavior, and allocation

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

<a id="chapter-19--e-institutions-authority-agency-and-rights"></a>

##### E. Institutions, authority, agency, and rights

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

<a id="chapter-19--f-dependencies-mechanisms-and-causality"></a>

##### F. Dependencies, mechanisms, and causality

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

<a id="chapter-19--g-models-semantics-provenance-and-lifecycle"></a>

##### G. Models, semantics, provenance, and lifecycle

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

<a id="chapter-19--h-requirements-risks-and-assurance-traceability"></a>

##### H. Requirements, risks, and assurance traceability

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

<a id="chapter-19--194-relation-properties-and-legitimate-inference"></a>

#### 19.4 Relation properties and legitimate inference

Each predicate should be documented with at least: **domain**, **range**, **definition**, **direction**, **inverse (if any)**, **temporal/context requirements**, **evidence rule**, and explicit **inference permissions**. When meaningful, also declare whether it is reflexive, irreflexive, symmetric, asymmetric, transitive, or functional. These terms have formal meanings in OWL 2 \[[R17](#chapter-23--r17)\], but the local profile below must not be mistaken for automatically valid OWL axioms.

For a **strict, consistently scoped structural parthood** predicate $P(x,y)$ (read “$x$ is a proper structural part of $y$”), a useful constraint set is:

<a id="chapter-19--section-19-formula-06"></a>

$$
\forall x\;\neg P(x,x)
$$

<a id="chapter-19--section-19-formula-07"></a>

$$
\forall x,y,z\;\bigl(P(x,y)\land P(y,z)\bigr)\Rightarrow P(x,z)
$$

These express irreflexivity and transitivity for that specially defined relation. They **do not** imply that *member-of*, *contained-in*, *participates-in*, or *functional allocation* is transitive. Moreover, the inference is valid only when the links share compatible configuration, decomposition semantics, context, and time intervals. In engineering data, an apparently cyclic part graph may indicate an illegal decomposition, a bidirectional dependency mistaken for parthood, or two conflicting viewpoints.

For a graph slice at context $c$ and time $t$, a contextual relation can be written:

<a id="chapter-19--section-19-formula-08"></a>

$$
P_{c,t}(x,y)\land P_{c,t}(y,z)\Rightarrow P_{c,t}(x,z)
$$

**Do not** infer $P_{c_1,t_1}(x,z)$ from links defined in incompatible contexts or non-overlapping times. If a component changes assemblies, its structural containment is an **interval-valued assertion**, not an eternal fact.

Similarly, `depends_on` should generally **not** be treated as unrestricted transitive. If function A depends on B, and B depends on C, there may be a mediated dependency, but alternative paths, spare capacity, redundancy, and operating modes can defeat the naive implication that A fails when C fails. Model dependency as a conditional, typed statement:

<a id="chapter-19--section-19-formula-09"></a>

$$
D(A,B\mid c,\omega,m)
$$

where **$c$** is context, **$\omega$** an operating scenario, and **$m$** a dependency mechanism. A hazard pathway requires analysis of these conditions, not merely graph reachability.

`controlled_by` and `governed_by` are also **not inverses**: one concerns regulation or command over operational variables; the other concerns authority and rules. `owned_by` does not imply either. Likewise, realization (`implemented_by`, or its explicitly defined inverse where needed), `satisfies`, `verifies`, and `validates` form different traceability claims and should never be collapsed into one generic `traces_to` edge for reasoning.

**Cross-axis inference guardrails.** Use the [pairwise review](#appendix-cross-axis-review--high-priority-reconciliation-rules) when related descriptors are both present. A common observation or dependency may support multiple assertions without supplying independent evidence. A sent item need not be received; an available operating mode need not be active or permitted; a decision right need not be exercised; a proposed implementation does not establish conformance. Model source, target, operand, direction, mission, mode, baseline and evidence explicitly. Incompatible semantic scope prevents chaining or equivalence, not merely lowers confidence.

<a id="chapter-19--195-relations-that-are-naturally-n-ary"></a>

#### 19.5 Relations that are naturally n-ary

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

<a id="chapter-19--section-19-formula-10"></a>

$$
 f=(s,p_s,t,p_t,q,\mu,\ell,\kappa,\omega)
$$

where **$s,t$** are source and target, **$p_s,p_t$** ports, **$q$** the operand (matter, energy, information, value, etc.), **$\mu$** measures or rate, **$\ell$** latency, **$\kappa$** the applicable contract/protocol, and **$\omega$** conditions or operating mode. Some fields may be unknown without making the entire record unusable.

<a id="chapter-19--196-boundaries-time-identity-and-competing-viewpoints"></a>

#### 19.6 Boundaries, time, identity, and competing viewpoints

A system boundary is neither a universal geometric box nor a timeless membership list. Define a **boundary policy**: which elements and interactions count as part of the system *for the current inquiry*. Possible policies include physical enclosure, operational responsibility, causal relevance, jurisdiction, network reachability, or an analytic convention.

**Three independent temporal notions** should be available in a mature implementation:

1. **Valid time:** when a claim is intended to be true of the world or model referent.
2. **Transaction/record time:** when a claim entered or changed in the repository.
3. **Model or scenario time:** when a modeled event occurs inside an analysis scenario (which may concern hypothetical or future conditions).

These are not interchangeable. A simulation of a 2030 disruption conducted in 2026 is neither an observation from 2030 nor a 2030-valid real-world architectural assertion. OWL-Time provides established constructs for instants, intervals, and temporal relations \[[R21](#chapter-23--r21)\].

**Identity criteria** should accompany long-lived system entities. An airline, watershed, or regional dispatch enterprise may remain “the same system” despite replacing many parts; a particular deployed server instance may cease to exist when replaced. Choosing an identity criterion clarifies whether `supersedes` means a new baseline of the same system, a successor system, or merely a changed model.

**Multiple viewpoints** are legitimate, particularly in human activity systems. For example, an ambulance service may be treated as (a) an operational dispatch resource, (b) a legally independent operator, or (c) a healthcare service provider. Rather than enforcing one rigid hierarchy, attach role, scope, and assertions to a declared viewpoint. Conflicting classifications can remain **contested** until investigated.

<a id="chapter-19--197-formalize-uncertainty-truth-status-and-provenance-separately"></a>

#### 19.7 Formalize uncertainty, truth status, and provenance separately

An observation, a stated requirement, an analyst hypothesis, and a verified finding need different epistemic treatment. Recommended assertion fields are:

- **Polarity:** positive or explicitly negative (not to be inferred from absence).
- **Modality:** observed, inferred, specified, required, or hypothesized.
- **Review status:** asserted, provisional, contested, rejected, or superseded.
- **Applicability:** applicable, not applicable, or undetermined.
- **Evidence:** stable identifiers for supporting and challenging material.
- **Confidence and limitations:** confidence level or probability only with a defined interpretation and assessment method.
- **Provenance:** originating source/activity/agent, reviewer, dates, and transformations.

If a confidence number is included, it must not be treated as a universal truth probability merely because it falls between zero and one. Expert confidence scales, model-based posterior probabilities, and measured frequencies are different objects. PROV-O supplies useful standard concepts for entities, activities, agents, derivation, generation, and attribution \[[R19](#chapter-23--r19)\]. SOSA/SSN is a relevant extension for the distinction between sensors, observations, observable properties, and results \[[R22](#chapter-23--r22)\].

A repository should generally adopt an **open-world posture** for real-world knowledge: absence of a relation is not proof of its negation. A specific closed dataset (e.g., an approved equipment bill of materials) can apply closed-world validation *within declared completeness bounds*. Local integrity checks and ontological reasoning therefore have different jobs.

**Disposition examples.** For an applicable but unassessed facet, do not assert a class or explicit negation; mark the value as undetermined/unassigned with the missing evidence or assessment task if known. For an inapplicable facet, record the reason under the declared inquiry rather than a negative classification. For a contradicted claim, preserve the assertion and the counterevidence; negative polarity is not the same as rejected review status. If two claims conflict only because they refer to different baselines, models, tasks or operands, preserve both scopes rather than marking disagreement. If scopes match and evidence truly conflicts, flag for adjudication. For 4.5.4, treat the retained legacy descriptor as a status bridge only; capture the actual applicability/assignment dimensions.

<a id="chapter-19--198-how-classification-assertions-connect-to-the-13-axes"></a>

#### 19.8 How classification assertions connect to the 13 axes

Store each axis assignment as a **typed classification assertion**, rather than as a single undifferentiated string on a system node. A system can have multiple compatible taxa within an axis and multiple, possibly conflicting, assignments across viewpoints. A classification record should link (a) system identity and scoped view, (b) axis and subdimension identifiers, (c) controlled taxon code when assigned, (d) viewpoint/context and any representation concerned, (e) polarity, modality, applicability and review status, (f) valid time and configuration, and (g) evidence and provenance.

A useful logical relation is:

<a id="chapter-19--section-19-formula-11"></a>

$$
\mathrm{Classifies}(s,a,k,c,e,\sigma)
$$

where **$s$** is a system, **$a\in\{1,\ldots,13\}$** an axis, **$k$** a taxon, **$c$** the context, **$e$** the evidence basis, and **$\sigma$** the structured epistemic qualifiers, including review status (the displayed relation abbreviates the fuller shared assertion contract). A missing value should **not** be silently converted into `false`, `not applicable`, or a default class.

**Target and comparison.** The system anchors the profile, but the proposition may concern a particular relation (e.g. coupling), scoped representation (model class), capability or assessment. Use the context/linked objects to name the actual target, model/configuration version and criterion. The [facet contracts](#appendix-facet-contracts) define each family’s target, permissible coexistence and local conditions for comparison. No universal exactly-one rule or closed-world inference is implied. A schema can materialize these distinctions with explicitly qualified fields; a schema check is not empirical validation.

**Axis-specific constraints worth encoding:**

- **[Axis 1](#axis-01):** origin mechanism is not identical to present-day composition.
- **[Axis 2](#axis-02):** multiple substrates are permitted; an abstraction layer must be named.
- **[Axis 3](#axis-03):** distinguish observed function, intended purpose, and capability assurance.
- **[Axis 4](#axis-04):** system-of-systems labels require evidence of constituent independence and applicable governance form; natural systems may be not applicable.
- **[Axis 5](#axis-05):** scale values require organizational/spatial/temporal dimensions and level of resolution.
- **[Axis 6](#axis-06):** specify whether centralization refers to data, computation, control, decision rights, or ownership.
- **[Axis 7](#axis-07):** “open/closed” must name exchange operand and timescale, not just a generic adjective.
- **[Axis 8](#axis-08):** mathematical behavior claims apply to a model and regime; a discrete-event model is not the whole ontology of the real-world referent.
- **[Axis 9](#axis-09):** emergence and adaptation claims should state evidence/mechanism; *complicated* is not a synonym for *complex*.
- **[Axis 10](#axis-10):** control, agency, autonomy, and governance are separate subfields; autonomy needs task and operating domain.
- **[Axis 11](#axis-11):** distinguish lifecycle stage from change mechanism, configuration history, and persistence of identity.
- **[Axis 12](#axis-12):** criticality claims require stated consequences, stakeholder values, and assurance basis.
- **[Axis 13](#axis-13):** observability/identifiability depend on instrumentation, models, and data; uncertainty needs a declared source and representation.

<a id="chapter-19--199-yaml-implementation-contract-structure-and-field-semantics"></a>

#### 19.9 YAML implementation contract: structure and field semantics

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



<a id="chapter-19--1910-validation-strategy-syntax-structure-semantics-and-assurance"></a>

#### 19.10 Validation strategy: syntax, structure, semantics, and assurance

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

**Validation is not logical entailment.** OWL 2 can define vocabulary semantics and infer consequences under its logic \[[R17](#chapter-23--r17)\]; SHACL can check shapes and graph constraints \[[R20](#chapter-23--r20)\]. Neither, by itself, proves a safety case or confirms that a model accurately represents reality. The YAML `validation_rules` are human-readable intended checks, **not SHACL code**; implementing them requires a validator or conversion to a formal schema and shape language.

A compact example of a traceability completeness query is:

<a id="chapter-19--section-19-formula-12"></a>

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

**Semantic acceptance examples.** The [consistency tests](#appendix-consistency-tests) supply scoped synthetic cases for relation direction, type/role, aggregation/SoS, interface/coupling, model/referent, control/authority, time/identity and status. Treat an unresolved or unsupported inference as an evidence task, not automatically a negative class. They are documented desk checks, not executable reasoner rules or empirical validation. Implementation-specific checks and code migrations require separate owner review.

<a id="chapter-19--1911-competency-questions-what-the-ontology-should-let-us-answer"></a>

#### 19.11 Competency questions: what the ontology should let us answer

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

<a id="chapter-19--1912-alignment-with-established-modeling-and-knowledge-standards"></a>

#### 19.12 Alignment with established modeling and knowledge standards

A custom YAML profile is useful as a neutral interchange or implementation sketch; long-term interoperability calls for explicit transformations into established standards and ontologies. The following are **candidate alignments**, not claims of drop-in equivalence:

| Established resource | Potential role | Caution |
|---|---|---|
| **SysML v2 / KerML** \[[R23](#chapter-23--r23)\] | Architecture definitions/usages, parts, ports, connections, allocations, actions, requirements, verification cases | Map terms to the actual metamodel; this YAML is not SysML v2 syntax |
| **OWL 2** \[[R17](#chapter-23--r17)\] | Class/property semantics, inverses, disjointness, and selected reasoning | Incorrect transitivity or identity axioms create false deductions |
| **SKOS** \[[R18](#chapter-23--r18)\] | Facet concepts, definitions, hierarchy/navigation, vocabulary mappings | `skos:broader` is not automatically formal `subClassOf` |
| **PROV-O** \[[R19](#chapter-23--r19)\] | Evidence lineage, agents, activities, attribution and derivation | Attribution does not establish factual truth |
| **SHACL** \[[R20](#chapter-23--r20)\] | Cardinality, required links, type and value constraints on graph data | Shape conformance is not proof of adequacy or safety |
| **OWL-Time** \[[R21](#chapter-23--r21)\] | Valid-time intervals, events, temporal relations | Distinguish real and simulated time axes |
| **SOSA/SSN** \[[R22](#chapter-23--r22)\] | Sensors, observable properties, observations, actuations and results | An observed value requires feature-of-interest and time/context |
| **ISO/IEC/IEEE 15288** \[[R8](#chapter-23--r8)\] | Lifecycle and governance of engineering processes | The standard is not itself a universal ontology schema |

**Suggested development pattern:** begin with the domain-neutral ontology and controlled axes; implement the core graph and evidence model; validate with several cross-domain exemplars; then create explicit mappings for SysML v2 and RDF/OWL ecosystems. Preserve the original assertion IDs so model transformations, exports, and successive refinements remain auditable.

---

<a id="chapter-20"></a>

### 20. Where the framework may still need more dimensions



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

**Related semantic review.** See the [compound-descriptor guide](#appendix-compound-descriptors) for compound meanings and coverage distinctions in the vocabulary. Recommendations do not create new axes, codes or schema fields until approved.

**Recommended policy:** Keep 13 top-level umbrellas for navigation, but allow finer **subfacets** when a use case demands them. Do not defend the number 13 at the expense of a more coherent ontology.

<a id="chapter-21"></a>

### 21. Research, validation and practical integration



A useful classification framework must remain understandable, semantically consistent, evidence-driven and appropriate to its intended application. These are complementary validation activities, not claims that a particular taxonomy is universally valid or certified.

- **Vocabulary and scope:** Test whether stable descriptors, examples, counterexamples and contextual selection rules can distinguish the intended phenomena. Consult the [facet contracts](#appendix-facet-contracts) and [cross-axis distinctions](#appendix-cross-axis-review).
- **Ontology semantics:** Distinguish subtype, part-of, interacts-with, operates-in, controlled-by, governed-by and modeled-by; specify typing, scope, qualifiers and permitted inferences. Test both intended entailments and non-entailments.
- **Representative corpus:** Assemble diverse, well-documented technical, natural, ecological, institutional, informational and hybrid systems. Include multiple scoped views of the same system, ambiguous cases and unknowns. See the [source-informed examples](#appendix-source-informed-cases).
- **Independent classification:** Give analysts the same evidence and inquiry; record label, scope, rationale and uncertainty independently, then examine disagreements. The [agreement protocol](#appendix-classification-validation) provides a study design.
- **Method selection:** Link analytical questions to suitable models, evidence requirements, assumptions and failure modes. Examine decision usefulness, not just code agreement. See the [method-selection crosswalk](#chapter-15) and [exercises](#appendix-method-exercises).
- **MBSE and knowledge-graph integration:** Implement typed data, relations, requirement and evidence traces, viewpoints, configuration and change control. Verify transformations and inference rules in the chosen tools; see [Chapter 19](#chapter-19).
- **Use-specific validation:** Classifications and mathematical models require adequate evidence for their intended purpose. A conceptual profile, a passing structural check, or a shared vocabulary alone does not establish physical truth, predictive performance, empirical generality or assurance.

<a id="part-5"></a>

## Part V — Foundations and references



This part explains the intellectual lineage, provides the bibliography, defines recurring ambiguous terms, and summarizes the framework. The references identify conceptual precedents and supporting results; they do not constitute a certification of current standards or empirical claims.

<a id="part-5--contents"></a>

### Contents

- [22. Intellectual lineage: what is borrowed and what is proposed](#chapter-22)
- [23. Source bibliography and further reading](#chapter-23)
- [24. Glossary of potentially ambiguous terms](#chapter-24)
- [25. Closing synthesis](#chapter-25)

<a id="chapter-22"></a>

### 22. Intellectual lineage: what is borrowed and what is proposed



This document integrates several overlapping intellectual traditions:

- **General systems theory and systems science** provide the ambition to identify structures and patterns that recur across different domains. Kenneth Boulding's 1956 hierarchy is an influential historical example; it is not used here as a rigid evolutionary ladder \[[R13](#chapter-23--r13)\].
- **Soft systems and human activity systems** highlight problem framing, stakeholder worldviews, purposeful activity, and the fact that a system boundary can be constructed for inquiry. Checkland's writings are a useful counterbalance to purely technical taxonomies \[[R14](#chapter-23--r14)\].
- **Functional classification** by Magee and de Weck motivates the process × operand representation, while their broader discussion demonstrates that origin, boundaries, dynamics, and ownership offer complementary classifications \[[R5](#chapter-23--r5), [R7](#chapter-23--r7)\].
- **SEBoK** provides integrated systems-science and systems-engineering knowledge and four major overlapping engineered-system contexts: product, service, enterprise, and SoS \[[R1](#chapter-23--r1)–[R4](#chapter-23--r4)\].
- **INCOSE, ISO/IEC/IEEE, and NASA practice** inform the engineering emphasis on lifecycle, requirements, architecture, integration, verification/validation, risk, and assurance \[[R8](#chapter-23--r8)–[R10](#chapter-23--r10), [R15](#chapter-23--r15)\].
- **Modeling and analysis disciplines** inform the treatment of mathematical dynamics, systems analysis, simulation, model purpose, uncertainty, and method selection \[[R11](#chapter-23--r11), [R12](#chapter-23--r12), [R16](#chapter-23--r16)\].

**Distinctive contributions of this framework:** the proposed minimal definition and scoped formal criterion, twelve construction principles, the grouping into three layers and 13 umbrellas; many of the Level 2–3 divisions; the relationship between classification, evidence, and method selection; and the proposed machine-readable profile and quality checks. These should be treated as hypotheses for further development, not received doctrine.

<a id="chapter-23"></a>

### 23. Source bibliography and further reading



Sources are presented as ordinary Markdown links. Official pages and primary works are preferred where available. A standard's public landing page does not necessarily provide its full normative text.

**Primary systems-engineering and systems-science resources**

- <a id="chapter-23--r1"></a>**[R1]** SEBoK, [Systems Science](https://sebokwiki.org/wiki/Systems_Science) and [Foundations of Systems Engineering](https://sebokwiki.org/wiki/Foundations_of_Systems_Engineering). Cross-domain theory and systems-engineering foundations.
- <a id="chapter-23--r2"></a>**[R2]** SEBoK, [Engineered Systems](https://sebokwiki.org/wiki/Engineered_Systems), [Applications of Systems Engineering](https://sebokwiki.org/wiki/Applications_of_Systems_Engineering), and [Structure of the SEBoK](https://sebokwiki.org/wiki/Structure_of_the_SEBoK). Product/service/enterprise/SoS contexts.
- <a id="chapter-23--r3"></a>**[R3]** SEBoK, [Engineered System Context](https://sebokwiki.org/wiki/Engineered_System_Context), [System Context](https://sebokwiki.org/wiki/System_Context_%28glossary%29), and [Introduction to Systems Engineering Fundamentals](https://sebokwiki.org/wiki/Introduction_to_System_Fundamentals). Context, boundaries, and SoI.
- <a id="chapter-23--r4"></a>**[R4]** SEBoK, [Systems of Systems](https://sebokwiki.org/wiki/Systems_of_Systems_%28SoS%29) and [SoS glossary definition](https://sebokwiki.org/wiki/System_of_Systems_%28SoS%29_%28glossary%29). Operational and managerial independence; directed, acknowledged, collaborative, and virtual SoS types.
- <a id="chapter-23--r5"></a>**[R5]** Magee, C. L. and de Weck, O. L. (2004), [Complex System Classification](https://dspace.mit.edu/entities/publication/1e99585f-cd4d-41b7-ae96-0cb60e54f5f2), MIT repository. Foundational functional process × operand classification.
- <a id="chapter-23--r6"></a>**[R6]** SEBoK, [System Boundary glossary](https://sebokwiki.org/wiki/System_Boundary_%28glossary%29). Boundary as a meaningful observer distinction.
- <a id="chapter-23--r7"></a>**[R7]** SEBoK, [Complex System Classification](https://sebokwiki.org/wiki/Complex_System_Classification) and [Emergence and Complexity](https://sebokwiki.org/wiki/Emergence_and_Complexity). Perspectives on classification and emergent behavior.

**Standards, lifecycle, and engineering practice**

- <a id="chapter-23--r8"></a>**[R8]** ISO/IEC/IEEE, [15288:2023 — System life cycle processes](https://www.iso.org/standard/81702.html). Normative systems lifecycle process standard (landing page).
- <a id="chapter-23--r9"></a>**[R9]** NASA, [Systems Engineering Handbook](https://www.nasa.gov/reference/systems-engineering-handbook/). Lifecycle engineering, systems integration, design and management.
- <a id="chapter-23--r10"></a>**[R10]** INCOSE (2023), [*Systems Engineering Handbook*, Fifth Edition](https://www.incose.org/resource/incose-systems-engineering-handbook-a-guide-for-system-life-cycle-processes-and-activities-5th-edition/). Systems engineering processes and activities.
- <a id="chapter-23--r11"></a>**[R11]** SEBoK, [System Analysis](https://sebokwiki.org/wiki/System_Analysis) and [Analysis and Selection between Alternative Solutions](https://sebokwiki.org/wiki/Systems_Analysis_Approach). Trade studies, comparisons, and evaluation of alternatives.
- <a id="chapter-23--r12"></a>**[R12]** SEBoK, [Representing Systems with Models](https://sebokwiki.org/wiki/Representing_Systems_with_Models), [System Modeling Concepts](https://sebokwiki.org/wiki/System_Modeling_Concepts), and [Types of Models](https://sebokwiki.org/wiki/Types_of_Models). Model types, viewpoints, and purpose.
- <a id="chapter-23--r15"></a>**[R15]** ISO/IEC/IEEE, [29148:2018 — Requirements engineering](https://www.iso.org/standard/72089.html). Requirements processes and related engineering practice (landing page).
- <a id="chapter-23--r16"></a>**[R16]** SEBoK, [Model-Based Systems Engineering (MBSE)](https://sebokwiki.org/wiki/Model-Based_Systems_Engineering_%28MBSE%29), [Risk Management](https://sebokwiki.org/wiki/Risk_Management), and [Systems Engineering and Other Disciplines](https://sebokwiki.org/wiki/Systems_Engineering_and_Other_Disciplines).

**Formal ontologies, semantic interoperability, and systems modeling**

- <a id="chapter-23--r17"></a>**[R17]** W3C, [OWL 2 Web Ontology Language: Structural Specification](https://www.w3.org/TR/owl2-syntax/). Classes, properties, transitivity, inverses, property restrictions and formal ontology constructs.
- <a id="chapter-23--r18"></a>**[R18]** W3C, [SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/skos-reference/). Controlled concept schemes, broader/narrower relations, and vocabulary mappings.
- <a id="chapter-23--r19"></a>**[R19]** W3C, [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/). Provenance entities, activities, agents, attribution, generation, and derivation.
- <a id="chapter-23--r20"></a>**[R20]** W3C, [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/). Graph-shape and constraint validation; distinct from proving physical or operational claims.
- <a id="chapter-23--r21"></a>**[R21]** W3C/OGC, [Time Ontology in OWL](https://www.w3.org/TR/owl-time/). Temporal instants, intervals, duration, and interval relations.
- <a id="chapter-23--r22"></a>**[R22]** W3C/OGC, [Semantic Sensor Network Ontology (SSN/SOSA)](https://www.w3.org/TR/vocab-ssn/). Sensor, observation, observable-property, and result representations.
- <a id="chapter-23--r23"></a>**[R23]** OMG, [Systems Modeling Language (SysML) 2.0 Specification](https://www.omg.org/spec/SysML/2.0). Definition/usage modeling, parts, ports, interfaces, actions, allocations, requirements, and verification cases; an alignment target rather than a native serialization for the taxonomy.

**Historical and theoretical perspectives**

- <a id="chapter-23--r13"></a>**[R13]** Boulding, K. E. (1956), [“General Systems Theory—The Skeleton of Science”](https://pubsonline.informs.org/doi/abs/10.1287/mnsc.2.3.197), *Management Science*, 2(3), 197–208. Historical hierarchical treatment of systems and generality.
- <a id="chapter-23--r14"></a>**[R14]** Checkland, P. (1981), *Systems Thinking, Systems Practice*. See also the SEBoK's [Systems Analysis Approach](https://sebokwiki.org/wiki/Systems_Analysis_Approach) for discussion of soft systems and problem situations. The Checkland tradition emphasizes human activity, models of purposeful activity, and multiple stakeholder worldviews.


**Mathematical and analytical references**

- <a id="chapter-23--r24"></a>**[R24]** NIST, [*SP 800-30 Rev. 1: Guide for Conducting Risk Assessments*](https://csrc.nist.gov/pubs/sp/800/30/r1/final). Domain-specific risk-assessment framework; its risk guidance does not define the proposed 13-axis taxonomy.
- <a id="chapter-23--r25"></a>**[R25]** NetworkX, [*Algebraic Connectivity*](https://networkx.org/documentation/stable/reference/generated/networkx.linalg.algebraicconnectivity.algebraic_connectivity.html). Second-smallest Laplacian eigenvalue for connectedness of undirected graphs under applicable assumptions.
- <a id="chapter-23--r26"></a>**[R26]** TU Wien, [*Modelling and Simulation Cookbook: System Dynamics and Stock–Flow Models*](https://modelling-and-simulation-cookbook-5355d2.git-pages.tuwien.ac.at/notebooks/system-dynamics/system-dynamics-stockflow/). Relationship between stock-flow representations and executable differential-equation models.
- <a id="chapter-23--r27"></a>**[R27]** NIST, [*Simple Guide for Evaluating and Expressing the Uncertainty of NIST Measurement Results*](https://www.nist.gov/publications/simple-guide-evaluating-and-expressing-uncertainty-nist-measurement-results). Measurement models, error propagation, probability, and limits of uncertainty evaluation.

<a id="chapter-23--supplementary-mathematical-and-conceptual-references"></a>

#### Supplementary mathematical and conceptual references

- <a id="chapter-23--m1"></a>**[M1]** Åström and Murray, [*Feedback Systems*, second edition](https://fbswiki.org/wiki/index.php/FBS); [Output Feedback chapter](https://www.cds.caltech.edu/~murray/books/AM08/pdf/am08-outputfbk_10Sep12.pdf). State-space, feedback and observability.
- <a id="chapter-23--m2"></a>**[M2]** NIST/SEMATECH e-Handbook, [hazard rate](https://www.itl.nist.gov/div898/handbook/apr/section1/apr123.htm), [series model](https://itl.nist.gov/div898/handbook/apr/section1/apr182.htm), [parallel model](https://itl.nist.gov/div898/handbook/apr/section1/apr183.htm). Continuous lifetime and independent-component reliability under specified assumptions.
- <a id="chapter-23--m3"></a>**[M3]** Rockafellar and Uryasev, [*Optimization of Conditional Value-at-Risk*](https://sites.math.washington.edu/~rtr/papers/rtr179-CVaR1.pdf). Tail-risk optimization; see also S4 for general loss distributions.
- <a id="chapter-23--m4"></a>**[M4]** [NetworkX algebraic connectivity documentation](https://networkx.org/documentation/stable/reference/generated/networkx.linalg.algebraicconnectivity.algebraic_connectivity.html). Positive Laplacian eigenvalue for applicable undirected graphs.
- <a id="chapter-23--s1"></a>**[S1]** MIT OpenCourseWare, [*System Project Management*, Lecture 06](https://ocw.mit.edu/courses/esd-36-system-project-management-fall-2012/800ceb204ef03177b61e1288533446c1_MITESD_36F12_Lec06.pdf#page=32), accumulation dynamics; [*Introduction to Engineering Systems*, Lecture 4](https://ocw.mit.edu/courses/esd-00-introduction-to-engineering-systems-spring-2011/7271d52202426478111d17535e41ad8e_MITESD_00S11_lec04.pdf#page=2), stock decay. Stock–flow accounting and rate-to-state dynamics.
- <a id="chapter-23--s2"></a>**[S2]** OpenStax, [*University Physics*, §14.5 Fluid Dynamics](https://openstax.org/books/university-physics-volume-1/pages/14-5-fluid-dynamics). Mass continuity in steady pipe flow under stated assumptions, not a general moving-boundary derivation.
- <a id="chapter-23--s3"></a>**[S3]** NIST, [TN 1297, Appendix A, A.3](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-appendix-law-propagation-uncertainty). First-order uncertainty propagation with covariance and sensitivity coefficients; R27 (TN 1900) provides additional measurement-model guidance.
- <a id="chapter-23--s4"></a>**[S4]** Rockafellar and Uryasev, [*Conditional Value-at-Risk for General Loss Distributions*](https://sites.math.washington.edu/~rtr/papers/rtr187-CVaR2.pdf), manuscript dated 28 November 2001, Theorem 10 and formulas (28), (39). Variational CVaR and general/discrete loss distributions.
- <a id="chapter-23--s5"></a>**[S5]** Magee and de Weck, [public symposium-paper draft hosted by MIT](https://web.mit.edu/cmagee/www/documents/10-magee_deweck-complex_system_classification_2002.pdf), §§V and VII. Functional-classification lineage and expanded process × operand matrix. This draft is not asserted to be identical to the definitive conference publication (R5).
- <a id="chapter-23--s6"></a>**[S6]** SEBoK, [Soft Systems Methodology glossary](https://sebokwiki.org/wiki/Soft_Systems_Methodology_%28glossary%29), attribution to Checkland (1999). Participant-guided problem structuring; secondary source, not the original 1981 book.

<a id="chapter-23--scope-of-the-references"></a>

#### Scope of the references

The systems-science sources establish conceptual precedents, not the completeness or empirical truth of this thirteen-axis scheme. Public summaries of standards do not establish clause-level conformity. OWL, SKOS, PROV-O, SHACL, OWL-Time, SSN/SOSA and SysML describe possible implementation targets, not tested interchange mappings. Mathematical references support particular models or results under stated assumptions; they do not establish real-world model adequacy without evidence. The full texts of certain standards, the definitive 2004 Magee/de Weck paper, Checkland's 1981 edition and the R26 notebook were not independently verified here. For stock-flow methods, S1 and S2 provide accessible supplementary support. See the [formalism inventory](#appendix-formalism-inventory--conditions-and-applicability-by-equation) for equation-specific conditions.

<a id="chapter-24"></a>

### 24. Glossary of potentially ambiguous terms



| Term | Meaning in this document |
|---|---|
| **System** | Identifiable organized whole constituted by elements and relationships or constraints, under a scoped representation ([Section 1.1](#chapter-01--11-formal-definition-and-criteria-for-systemhood)) |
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
| **Facet contract** | A definition of the assertion target, selection/cardinality convention, qualifiers and evidence needed for a facet; not a claim that a label is true |
| **Conceptual distinction** | Two claims answer meaningfully different questions even if empirically associated; does not imply statistical independence |
| **Operational independence** | A constituent's ability to perform meaningful functionality outside a stated joint arrangement |
| **Managerial independence** | A constituent's capacity to make relevant management/lifecycle decisions under its own decision rights; distinct from technical autonomy |
| **Function / operand** | Contribution or transformation, and the particular quantity/object it acts on; bind them in a qualified function assertion |
| **Capability** | conditional ability to perform a specified function under an operating domain; neither requirement nor achieved performance |
| **Performance** | Observed or predicted degree of achievement under stated metric and conditions |
| **Control / agency / authority** | Mechanism influencing a variable; capacity to select action; recognized right to make a decision, respectively |
| **Controllability / reachability** | Model-specific ability to steer a specified state or reach a target under stated model, inputs, horizon and constraints; not inferred from observability |
| **Coupling** | Specified interaction dependence or perturbation response between entities/variables in a regime; not simply interface integration |
| **Configuration** | Versioned constituent, relationship, rule/attribute and boundary arrangement; not identical to state, persistent identity or record date |
| **Model-form uncertainty** | Uncertainty about selected mechanisms, structures or approximations, distinct from imprecision of parameters within one model |
| **Verification / validation** | Evidence-based checking of specified requirements versus fitness for specified intended use; distinguish model, component and system targets |
| **Applicability / polarity / modality / review status** | Whether a question makes sense in scope; positive or explicit negative proposition; observation, inference, requirement, hypothesis or other type of claim; its review disposition. Separate dimensions, not one ordinal code list |
| **Validity interval / record time / model time** | When a claim applies; when a record is entered or revised; time within a modeled or hypothetical scenario |
| **Semantic migration** | Versioned change to vocabulary definitions or identifiers, with explicit mapping and source evidence; compound legacy labels do not automatically map to every proposed replacement |

<a id="chapter-25"></a>

### 25. Closing synthesis



The **best unifying principle is not “everything belongs in one branch,” but “an identifiable organized whole can be described through a declared boundary, contextual relationships, and disciplined facets appropriate to an inquiry.”** The minimal system definition supports the ontology, the twelve construction principles constrain assertions, and the thirteen axes supply the multidimensional profile; none replaces evidence or purpose-specific modeling.

The proposed operational chain is:

**Define the system of interest and context → Identify origin, composition, and functions → Characterize structure and dynamics → Evaluate criticality and knowledge limits → Select and validate analytical/engineering methods → Reassess as the system evolves.**

The 13 axes provide broad coverage, but the most important safeguards are conceptual: **do not conflate a system with its model, part-whole relations with type relations, distributed architecture with decentralized governance, nonlinear dynamics with chaos, or uncertainty with risk**. Used with explicit assumptions and provenance, the taxonomy can function as a reference vocabulary, a systems-analysis checklist, and a starting point for a formal ontology or MBSE knowledge base.

<a id="supporting-guides"></a>

## Supporting guides and examples

<a id="appendix-mathematics-reading-guide"></a>

### Reading the mathematics without advanced mathematical training


Mathematics in this taxonomy expresses particular relationships precisely. It supports a classification or analysis; it is not the test of whether a reader understands what a system is. You can first read the intuition, interpretation and worked example in any axis, then return to the equation. Use this short guide when an unfamiliar symbol or operation interrupts your understanding.

<a id="appendix-mathematics-reading-guide--first-ask-what-kind-of-statement-you-are-reading"></a>

#### First ask what kind of statement you are reading

| Kind of formalism | What it tells you | Example in the taxonomy |
|---|---|---|
| Representation or definition | What information is included and how it is arranged | [Constituent type sets](#axis-02--multiple-constituent-types) |
| Bookkeeping or balance relation | How quantities must be accounted for under specified conventions | [Conserved-resource balance](#axis-03--conservation-and-resource-balance) |
| Dynamical model | How a state or output is predicted to evolve, subject to the model and initial conditions | [Control-loop dynamics](#axis-10--closed-loop-error-correction-and-dynamics) |
| Criterion or theorem | What conclusion follows if the specified mathematical assumptions hold | [Graph connectivity](#axis-06--graph-connectivity-through-the-laplacian) |
| Requirement | What should hold to satisfy a specified criterion; not a claim that it already holds | [Statistical capability](#axis-03--conditional-statistical-capability) |
| Diagnostic or statistic | A measurement of one specified attribute of a representation or distribution | [Graph density](#axis-09--directed-graph-density) |
| Optimization or normative rule | What alternatives are compared or permitted under stated objectives and constraints | [Delegation rule](#axis-10--authorization-within-a-domain-of-delegation) |

Always ask whether the statement concerns the real system, a scoped model of it, an observable, an intended requirement or an assertion supported by evidence.

<a id="appendix-mathematics-reading-guide--a-compact-notation-reference"></a>

#### A compact notation reference

| Expression or symbol | Read it as | Small example |
|---|---|---|
| $x$, $x_i$, $x_t$ | A quantity, indexed member or time-specific value | $x_2$ might be stock in store 2; $x_t$ stock at time $t$. |
| $(a,b,c)$, $\{a,b,c\}$ | An ordered tuple, or a set whose order is immaterial | (source, destination, time) is a tuple; kinds assigned to one element may form a set. |
| $\in$, $\subseteq$, $\mathcal P(K)$ | Belongs to, is a subset of, collection of all subsets | If $K$ contains physical and digital, its power set has four subsets including the empty subset. |
| $A\times B$ | All ordered combinations from two sets (when $A,B$ are sets) | Two actors and three rights admit six actor/right pairs before actual assignments are selected. |
| $f(x,u)$, $f:A\to B$ | Apply a rule to inputs; a mapping from one domain to another | $f(x,u)=x+u$ returns 7 when $x=4,u=3$. |
| $\sum$, $\prod$ | Add all indexed terms; multiply all indexed terms | $2+3+4=9$; $2\times3\times4=24$. |
| $x_{t+1}$, $\dot x$, $\Delta x$ | Next state; instantaneous time derivative (rate); finite change | A stock rises from 10 to 13 in 1 hour: the change is 3 and the average rate 3/hour. |
| $\int_a^b f(s)\,ds$ | Accumulate a possibly varying quantity over an interval | A constant 4 litres/min over 3 minutes accumulates 12 litres. |
| $X=Hx$ | Matrix applied to a vector | Weights $(1,1)$ applied to stocks $(3,5)$ give total 8. |
| $\lVert x\rVert$ | Size of a vector according to a chosen norm | Ordinary Euclidean length of $(3,4)$ is 5. |
| $\Pr(H)$, $\Pr(A\mid B)$ | Probability of an event; probability of A given B | In comparable conditions where B occurred 20 times and A also occurred 5 times, the empirical conditional fraction is 0.25. |
| $\mathbb E[X]$ | Expected value: probability-weighted average | Equal probabilities of 0 and 10 give an expectation of 5, even if neither outcome is 5. |
| $\log$, $\exp$ | Logarithm (exponent needed for a given base); exponential | The natural log of $e^2$ is 2; $\exp(2)=e^2$. |
| $\lim_{t\to\infty}$ | Behavior approached as time increases without bound | A decaying state may approach zero without ever exactly reaching it at finite time. |
| $\approx$, $\ll$ | Approximately equal; much smaller than | The tolerance or scales must be justified, not inferred from these signs. |
| $\land$, $\Longleftrightarrow$ | Both conditions; if and only if | A permission can require being inside a scope and selecting an allowed action. |
| $\min$, $\inf$ | Smallest attained value; greatest lower bound | Positive numbers have infimum zero but no smallest positive member. |
| $\frac{a}{b}$ | Divide $a$ by $b$ | 6 out of 12 possibilities gives 0.5, provided the denominator is nonzero. |

The same letter can mean different things in different equations. For instance, $R$ may denote a relation set, a reference-related quantity or reliability; $D$ may denote a design structure matrix, a disturbance or a relation; $K$ may denote a vocabulary or a controller. Follow the local symbol definitions, not a presumed global dictionary. Subscripts can denote time, constituents, relation type, or other indices. They do not automatically denote multiplication.

<a id="appendix-mathematics-reading-guide--a-practical-reading-sequence"></a>

#### A practical reading sequence

1. State the question in ordinary language: what is being represented, predicted, tested, counted or optimized?
2. Identify which quantities are known, chosen, measured, uncertain or computed; check their units, time and system boundary.
3. Read the mathematical operations as action verbs: collect, add rates, multiply probabilities, average, compare, or select.
4. Follow the small example; alter a value and see what changes, while holding the stipulated assumptions fixed.
5. Ask whether the necessary assumptions hold for the actual inquiry. Look for evidence, model error, failed conditions, and excluded outcomes.
6. Revisit the classification hierarchy. A formalism may inform a claim but typically does not define an exclusive classification or a universal threshold.

A reader who can explain why a formula is used and where it stops being reliable has understood an important part of its meaning, even before implementing it numerically. Refer to the [formalism inventory](#appendix-formalism-inventory) for the exact preserved expressions.

<a id="appendix-formalism-inventory"></a>

### Formalism inventory



This inventory locates the 85 display-math blocks (paired `$$` delimiters), including repeated expressions. All 59 axis displays link to expanded mathematical explanations. The other 26 occur in the foundational, application and ontology chapters. Each of the 85 entries also has a direct link to the precise display block as well as its surrounding explanatory section. Inline mathematics is discussed in context. The locators preserve block order and identifying fragments. Illustrative arithmetic does not constitute empirical model validation.

**Total:** 85 displayed equation blocks, including 59 in the thirteen axes.

<a id="appendix-formalism-inventory--distribution"></a>

#### Distribution

| Source chapter | Blocks |
|---|---:|
| [1. What counts as a system?](#chapter-01) | 9 |
| [2. Rules for constructing the taxonomy](#chapter-02) | 3 |
| [3. Formal foundations of the taxonomy and three layers](#chapter-03) | 1 |
| [Axis 1. Origin and genesis](#axis-01) | 3 |
| [Axis 2. Composition, substrate, and constitutive elements](#axis-02) | 4 |
| [Axis 3. Function, purpose, and capability](#axis-03) | 4 |
| [Axis 4. Engineering context and system-of-interest role](#axis-04) | 3 |
| [Axis 5. Scale, aggregation, and level of resolution](#axis-05) | 4 |
| [Axis 6. Architecture, topology, and organization](#axis-06) | 4 |
| [Axis 7. Boundary, openness, and environmental coupling](#axis-07) | 4 |
| [Axis 8. Dynamics and mathematical behavior](#axis-08) | 8 |
| [Axis 9. Complexity, emergence, and adaptation](#axis-09) | 5 |
| [Axis 10. Control, agency, autonomy, and governance](#axis-10) | 4 |
| [Axis 11. Evolution, change, and lifecycle](#axis-11) | 3 |
| [Axis 12. Criticality, value, assurance, and consequences](#axis-12) | 7 |
| [Axis 13. Observability, modelability, identifiability, and uncertainty](#axis-13) | 6 |
| [14. An operational classification procedure](#chapter-14) | 1 |
| [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19) | 12 |

<a id="appendix-formalism-inventory--block-by-block-locator"></a>

#### Block-by-block locator

The ordinal refers to display blocks in their chapter order. Each identifying TeX fragment points to the complete equation.

<a id="appendix-formalism-inventory--1-what-counts-as-a-systempart-1-foundations01-systemhoodmd"></a>

##### [1. What counts as a system?](#chapter-01)

- **Section 1 / block 01** — [Minimal formal representation](#chapter-01--minimal-formal-representation) · [Exact display](#chapter-01--section-01-formula-01): `\boxed{\mathcal S^0_{s,q}=(E_{s,q},R_{s,q},B_{s,q})}.`
- **Section 1 / block 02** — [Minimal formal representation](#chapter-01--minimal-formal-representation) · [Exact display](#chapter-01--section-01-formula-02): `E_B=\{e\in U_q\mid B(e)=1\}.`
- **Section 1 / block 03** — [Minimal formal representation](#chapter-01--minimal-formal-representation) · [Exact display](#chapter-01--section-01-formula-03): `\begin{aligned}`
- **Section 1 / block 04** — [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation) · [Exact display](#chapter-01--section-01-formula-04): `\mathcal{S}^{\mathrm{ext}}_{s,q}=\bigl(E,R,B,D,\Phi,X,U,Y,F,G,K,H,C,T\bigr)`
- **Section 1 / block 05** — [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation) · [Exact display](#chapter-01--section-01-formula-05): `x_{t+1}=F(x_t,u_t,w_t;k_t,h_t,\theta),\qquad`
- **Section 1 / block 06** — [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation) · [Exact display](#chapter-01--section-01-formula-06): `h_{t+1}=\mathrm{append}(h_t,\eta_{t+1},x_{t+1})`
- **Section 1 / block 07** — [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation) · [Exact display](#chapter-01--section-01-formula-07): `z_i^{(k)}(t+1)-z_i^{(k)}(t)`
- **Section 1 / block 08** — [1.3 Extended formal representation](#chapter-01--13-extended-formal-representation) · [Exact display](#chapter-01--section-01-formula-08): `e_i\in E(\mathcal S^{\mathrm{ext}}_{s,q}),\qquad D(e_i)=\mathcal S^0_{e_i,q^{\prime}}`
- **Section 1 / block 09** — [1.4 A relational or network representation](#chapter-01--14-a-relational-or-network-representation) · [Exact display](#chapter-01--section-01-formula-09): `\mathcal{G}=(V,E_g,\tau_V,\tau_E)`

<a id="appendix-formalism-inventory--2-rules-for-constructing-the-taxonomypart-1-foundations02-taxonomy-constructionmd"></a>

##### [2. Rules for constructing the taxonomy](#chapter-02)

- **Section 2 / block 01** — [2.1 Ontological and semantic principles](#chapter-02--21-ontological-and-semantic-principles) · [Exact display](#chapter-02--section-02-formula-01): `A_i\cap A_j=\varnothing\quad(i\ne j),`
- **Section 2 / block 02** — [2.1 Ontological and semantic principles](#chapter-02--21-ontological-and-semantic-principles) · [Exact display](#chapter-02--section-02-formula-02): `A\subseteq B\quad\Longrightarrow\quad`
- **Section 2 / block 03** — [2.4 Shared assertion contract](#chapter-02--24-shared-assertion-contract) · [Exact display](#chapter-02--section-02-formula-03): `a=\bigl(s,\alpha,k,q,b,\omega,\tau,E,\sigma,p\bigr),`

<a id="appendix-formalism-inventory--3-formal-foundations-of-the-taxonomy-and-three-layerspart-1-foundations03-formal-foundationsmd"></a>

##### [3. Formal foundations of the taxonomy and three layers](#chapter-03)

- **Section 3 / block 01** — [3.1 From systemhood to classification and analysis](#chapter-03--31-from-systemhood-to-classification-and-analysis) · [Exact display](#chapter-03--section-03-formula-01): `\mathcal P(s,q)=\langle A_1(s,q),\ldots,A_{13}(s,q)\rangle,`

<a id="appendix-formalism-inventory--axis-1-origin-and-genesispart-2-axeslayer-a-identity01-origin-and-genesismd"></a>

##### [Axis 1. Origin and genesis](#axis-01)

- **Axis 1 / block 01** — [History-indexed configuration](#axis-01--history-indexed-configuration) · [Exact display](#axis-01--axis-01-formula-01): `S(t)=\Phi\!\left(S(t_0),\,\{e_k\}_{t_0<t_k\le t},\,U_{[t_0,t]},\,E_{[t_0,t]}\right),`
- **Axis 1 / block 02** — [Event-by-event transition](#axis-01--event-by-event-transition) · [Exact display](#axis-01--axis-01-formula-02): `C_{k+1}=T(C_k,e_k;\theta_k),`
- **Axis 1 / block 03** — [Causal contribution of an intervention](#axis-01--causal-contribution-of-an-intervention) · [Exact display](#axis-01--axis-01-formula-03): `\Delta Y=Y\bigl(\mathrm{do}(U=u_1)\bigr)-Y\bigl(\mathrm{do}(U=u_0)\bigr).`

<a id="appendix-formalism-inventory--axis-2-composition-substrate-and-constitutive-elementspart-2-axeslayer-a-identity02-composition-and-substratemd"></a>

##### [Axis 2. Composition, substrate, and constitutive elements](#axis-02)

- **Axis 2 / block 01** — [Multiple constituent types](#axis-02--multiple-constituent-types) · [Exact display](#axis-02--axis-02-formula-01): `\tau:E\longrightarrow\mathcal{P}(K),\qquad \tau(e_i)\subseteq K.`
- **Axis 2 / block 02** — [Typed attributed multigraph](#axis-02--typed-attributed-multigraph) · [Exact display](#axis-02--axis-02-formula-02): `G=(V,\{R_k\}_{k\in K_R},\tau,\alpha),`
- **Axis 2 / block 03** — [Physical and computational dynamics](#axis-02--physical-and-computational-dynamics) · [Exact display](#axis-02--axis-02-formula-03): `\dot{x}_{p}=f_p(x_p,x_c,u_p,d_p),\qquad`
- **Axis 2 / block 04** — [Measured composition share](#axis-02--measured-composition-share) · [Exact display](#axis-02--axis-02-formula-04): `w_k=\frac{\sum_{i:\,k\in\tau(e_i)}m_i}{\sum_{i\in E}m_i},`

<a id="appendix-formalism-inventory--axis-3-function-purpose-and-capabilitypart-2-axeslayer-a-identity03-function-purpose-capabilitymd"></a>

##### [Axis 3. Function, purpose, and capability](#axis-03)

- **Axis 3 / block 01** — [Input–state–output capability model](#axis-03--inputstateoutput-capability-model) · [Exact display](#axis-03--axis-03-formula-01): `(x_{t+1},y_t)=F(x_t,u_t,d_t;\theta),\qquad (x_t,u_t,d_t)\in\mathcal{D},`
- **Axis 3 / block 02** — [Conservation and resource balance](#axis-03--conservation-and-resource-balance) · [Exact display](#axis-03--axis-03-formula-02): `\dot{z}=Bq+r,`
- **Axis 3 / block 03** — [Conditional statistical capability](#axis-03--conditional-statistical-capability) · [Exact display](#axis-03--axis-03-formula-03): `\Pr\!\left(Q\ge q_{\min}\mid D\in\mathcal{D},\,c\right)\ge 1-\varepsilon,`
- **Axis 3 / block 04** — [Several competing objectives](#axis-03--several-competing-objectives) · [Exact display](#axis-03--axis-03-formula-04): `\min_{a\in\mathcal{A}}\;\bigl(J_1(a),J_2(a),\ldots,J_m(a)\bigr)`

<a id="appendix-formalism-inventory--axis-4-engineering-context-and-system-of-interest-rolepart-2-axeslayer-a-identity04-engineering-contextmd"></a>

##### [Axis 4. Engineering context and system-of-interest role](#axis-04)

- **Axis 4 / block 01** — [Engineering context as a scoped label set](#axis-04--engineering-context-as-a-scoped-label-set) · [Exact display](#axis-04--axis-04-formula-01): `\Gamma(S,q,t)\subseteq\{\text{product},\text{service},\text{enterprise},\text{SoS}\},`
- **Axis 4 / block 02** — [Operational and managerial independence](#axis-04--operational-and-managerial-independence) · [Exact display](#axis-04--axis-04-formula-02): `I_{\mathrm{op}}(c\mid q),\quad I_{\mathrm{mgmt}}(c\mid q),\qquad c\in C(S).`
- **Axis 4 / block 03** — [Context-specific capability dependency](#axis-04--context-specific-capability-dependency) · [Exact display](#axis-04--axis-04-formula-03): `D\subseteq\mathcal{C}\times\mathcal{S}\times\mathcal{K},`

<a id="appendix-formalism-inventory--axis-5-scale-aggregation-and-level-of-resolutionpart-2-axeslayer-b-characteristics05-scale-and-aggregationmd"></a>

##### [Axis 5. Scale, aggregation, and level of resolution](#axis-05)

- **Axis 5 / block 01** — [Mapping fine to coarse state](#axis-05--mapping-fine-to-coarse-state) · [Exact display](#axis-05--axis-05-formula-01): `X=Hx,\qquad m<n,`
- **Axis 5 / block 02** — [Whether aggregated dynamics close](#axis-05--whether-aggregated-dynamics-close) · [Exact display](#axis-05--axis-05-formula-02): `Hf(x,u)\approx F(Hx,u)`
- **Axis 5 / block 03** — [Fast and slow timescales](#axis-05--fast-and-slow-timescales) · [Exact display](#axis-05--axis-05-formula-03): `\varepsilon\dot{x}_{f}=f(x_f,x_s,u),\qquad`
- **Axis 5 / block 04** — [Spatial and temporal aggregation of observations](#axis-05--spatial-and-temporal-aggregation-of-observations) · [Exact display](#axis-05--axis-05-formula-04): `Y_{\ell,\tau}(t)=\mathcal{A}_{\ell,\tau}\bigl(x(\cdot,\cdot)\bigr),`

<a id="appendix-formalism-inventory--axis-6-architecture-topology-and-organizationpart-2-axeslayer-b-characteristics06-architecture-and-topologymd"></a>

##### [Axis 6. Architecture, topology, and organization](#axis-06)

- **Axis 6 / block 01** — [Binary adjacency matrix](#axis-06--binary-adjacency-matrix) · [Exact display](#axis-06--axis-06-formula-01): `A_{ij}=\begin{cases}`
- **Axis 6 / block 02** — [Network incidence and node balance](#axis-06--network-incidence-and-node-balance) · [Exact display](#axis-06--axis-06-formula-02): `\dot{x}=Bq+s,`
- **Axis 6 / block 03** — [Design structure matrix](#axis-06--design-structure-matrix) · [Exact display](#axis-06--axis-06-formula-03): `D_{ij}=\begin{cases}`
- **Axis 6 / block 04** — [Graph connectivity through the Laplacian](#axis-06--graph-connectivity-through-the-laplacian) · [Exact display](#axis-06--axis-06-formula-04): `\lambda_2(L)>0\quad\Longleftrightarrow\quad G\text{ is connected},`

<a id="appendix-formalism-inventory--axis-7-boundary-openness-and-environmental-couplingpart-2-axeslayer-b-characteristics07-boundary-and-couplingmd"></a>

##### [Axis 7. Boundary, openness, and environmental coupling](#axis-07)

- **Axis 7 / block 01** — [Discrete interfaces: stock and flow balance](#axis-07--discrete-interfaces-stock-and-flow-balance) · [Exact display](#axis-07--axis-07-formula-01): `\frac{dM}{dt}=\sum_i \dot{m}_{i,\mathrm{in}}-\sum_j \dot{m}_{j,\mathrm{out}}+r_M`
- **Axis 7 / block 02** — [Distributed interfaces: flux across a surface](#axis-07--distributed-interfaces-flux-across-a-surface) · [Exact display](#axis-07--axis-07-formula-02): `\frac{dM}{dt}=\int_{\partial\Omega}\!\phi_{\mathrm{in}}\,dA`
- **Axis 7 / block 03** — [Network interfaces: the edge cut](#axis-07--network-interfaces-the-edge-cut) · [Exact display](#axis-07--axis-07-formula-03): `\delta(V_S)=\{(i,j)\in E:\ i\in V_S,\ j\in V_E\ \text{or vice versa}\}.`
- **Axis 7 / block 04** — [Descriptive cross-boundary interaction ratio](#axis-07--descriptive-cross-boundary-interaction-ratio) · [Exact display](#axis-07--axis-07-formula-04): `\kappa=\frac{\sum_{(i,j)\in\delta(V_S)}w_{ij}}`

<a id="appendix-formalism-inventory--axis-8-dynamics-and-mathematical-behaviorpart-2-axeslayer-b-characteristics08-dynamics-and-behaviormd"></a>

##### [Axis 8. Dynamics and mathematical behavior](#axis-08)

- **Axis 8 / block 01** — [Continuous-time state-space model](#axis-08--continuous-time-state-space-model) · [Exact display](#axis-08--axis-08-formula-01): `\dot{x}(t)=f\bigl(x(t),u(t),t;\theta\bigr),\qquad y(t)=g\bigl(x(t),u(t),t;\theta\bigr)`
- **Axis 8 / block 02** — [Linear time-invariant approximation](#axis-08--linear-time-invariant-approximation) · [Exact display](#axis-08--axis-08-formula-02): `\dot{x}(t)=Ax(t)+Bu(t),\qquad y(t)=Cx(t)+Du(t)`
- **Axis 8 / block 03** — [Stochastic discrete-time transition](#axis-08--stochastic-discrete-time-transition) · [Exact display](#axis-08--axis-08-formula-03): `P(x_{t+1}\mid x_t,u_t,\theta)`
- **Axis 8 / block 04** — [Hybrid dynamics with modes and events](#axis-08--hybrid-dynamics-with-modes-and-events) · [Exact display](#axis-08--axis-08-formula-04): `\dot{x}=f_q(x,u),\qquad q^+=\Delta(q,x,u)\ \text{at specified transition events}`
- **Axis 8 / block 05** — [Local linearization and the stability test](#axis-08--local-linearization-and-the-stability-test) · [Exact display](#axis-08--axis-08-formula-05): `\delta\dot{x}\approx A\,\delta x+B\,\delta u,\qquad`
- **Axis 8 / block 06** — [Explicit delay differential equation](#axis-08--explicit-delay-differential-equation) · [Exact display](#axis-08--axis-08-formula-06): `\dot{x}(t)=f\bigl(x(t),x(t-\tau),u(t)\bigr),\qquad \tau>0.`
- **Axis 8 / block 07** — [Continuous stochastic dynamics](#axis-08--continuous-stochastic-dynamics) · [Exact display](#axis-08--axis-08-formula-07): `dx_t=f(x_t,u_t,t)\,dt+G(x_t,t)\,dW_t,`
- **Axis 8 / block 08** — [Hybrid transition with state reset](#axis-08--hybrid-transition-with-state-reset) · [Exact display](#axis-08--axis-08-formula-08): `(q^+,x^+)=\bigl(\Delta(q,x),\,R_{q\to q^+}(x)\bigr)`

<a id="appendix-formalism-inventory--axis-9-complexity-emergence-and-adaptationpart-2-axeslayer-b-characteristics09-complexity-and-emergencemd"></a>

##### [Axis 9. Complexity, emergence, and adaptation](#axis-09)

- **Axis 9 / block 01** — [Directed-graph density](#axis-09--directed-graph-density) · [Exact display](#axis-09--axis-09-formula-01): `\rho=\frac{m}{n(n-1)}`
- **Axis 9 / block 02** — [Agent-level updates and macro-patterns](#axis-09--agent-level-updates-and-macro-patterns) · [Exact display](#axis-09--axis-09-formula-02): `x_i(t+1)=f_i\bigl(x_i(t),\{x_j(t):j\in N_i(t)\},u_i(t),\xi_i(t)\bigr),`
- **Axis 9 / block 03** — [Policy learning or adaptation](#axis-09--policy-learning-or-adaptation) · [Exact display](#axis-09--axis-09-formula-03): `\pi_{i,t+1}=\mathcal{U}\bigl(\pi_{i,t},\,\mathcal{D}_{i,0:t}\bigr),`
- **Axis 9 / block 04** — [Lyapunov exponent and sensitive dependence](#axis-09--lyapunov-exponent-and-sensitive-dependence) · [Exact display](#axis-09--axis-09-formula-04): `\lambda_{\max}=\lim_{t\to\infty}\frac{1}{t}`
- **Axis 9 / block 05** — [Shannon entropy of a distribution](#axis-09--shannon-entropy-of-a-distribution) · [Exact display](#axis-09--axis-09-formula-05): `H(X)=-\sum_{k}p_k\log p_k.`

<a id="appendix-formalism-inventory--axis-10-control-agency-autonomy-and-governancepart-2-axeslayer-b-characteristics10-control-and-governancemd"></a>

##### [Axis 10. Control, agency, autonomy, and governance](#axis-10)

- **Axis 10 / block 01** — [Control as a policy over observations](#axis-10--control-as-a-policy-over-observations) · [Exact display](#axis-10--axis-10-formula-01): `u_t=\pi(y_{0:t},r_{0:t},\mathcal{K})`
- **Axis 10 / block 02** — [Closed-loop error correction and dynamics](#axis-10--closed-loop-error-correction-and-dynamics) · [Exact display](#axis-10--axis-10-formula-02): `e(t)=r(t)-y(t),\qquad u(t)=K\bigl(e_{[0,t]}\bigr),\qquad`
- **Axis 10 / block 03** — [Authorization within a domain of delegation](#axis-10--authorization-within-a-domain-of-delegation) · [Exact display](#axis-10--axis-10-formula-03): `\mathrm{Permitted}(i,a,z)=1`
- **Axis 10 / block 04** — [Decision rights as a governance relation](#axis-10--decision-rights-as-a-governance-relation) · [Exact display](#axis-10--axis-10-formula-04): `G\subseteq\mathcal{A}\times\mathcal{D}\times\mathcal{R}\times\mathcal{C},`

<a id="appendix-formalism-inventory--axis-11-evolution-change-and-lifecyclepart-2-axeslayer-b-characteristics11-evolution-and-lifecyclemd"></a>

##### [Axis 11. Evolution, change, and lifecycle](#axis-11)

- **Axis 11 / block 01** — [Time-dependent configuration and baselines](#axis-11--time-dependent-configuration-and-baselines) · [Exact display](#axis-11--axis-11-formula-01): `C(t)=\bigl(E(t),R(t),\theta(t),b(t)\bigr),`
- **Axis 11 / block 02** — [Survival reliability from a hazard rate](#axis-11--survival-reliability-from-a-hazard-rate) · [Exact display](#axis-11--axis-11-formula-02): `R(t)=\Pr(T>t)=\exp\!\left(-\int_0^t h(s)\,ds\right).`
- **Axis 11 / block 03** — [Discounted expected lifecycle cost](#axis-11--discounted-expected-lifecycle-cost) · [Exact display](#axis-11--axis-11-formula-03): `\mathrm{LCC}(a)=C_0(a)+\sum_{t=1}^{T}`

<a id="appendix-formalism-inventory--axis-12-criticality-value-assurance-and-consequencespart-2-axeslayer-c-assessment12-criticality-and-assurancemd"></a>

##### [Axis 12. Criticality, value, assurance, and consequences](#axis-12)

- **Axis 12 / block 01** — [Probability-weighted expected loss](#axis-12--probability-weighted-expected-loss) · [Exact display](#axis-12--axis-12-formula-01): `\mathbb{E}[L]=\sum_{k=1}^{K}P(H_k)\,\mathbb{E}[L\mid H_k]`
- **Axis 12 / block 02** — [Pareto trade-offs under constraints](#axis-12--pareto-trade-offs-under-constraints) · [Exact display](#axis-12--axis-12-formula-02): `\min_{d\in\mathcal{D}}\Bigl(f_1(d),\ldots,f_p(d)\Bigr)`
- **Axis 12 / block 03** — [Scenario definition and avoiding double counting](#axis-12--scenario-definition-and-avoiding-double-counting) · [Exact display](#axis-12--axis-12-formula-03): `\mathbb{E}[L]=\sum_{k=1}^{K}\Pr(H_k)\,\mathbb{E}[L\mid H_k].`
- **Axis 12 / block 04** — [Series reliability for required components](#axis-12--series-reliability-for-required-components) · [Exact display](#axis-12--axis-12-formula-04): `R_{\mathrm{series}}(t)=\prod_{i=1}^{n}R_i(t).`
- **Axis 12 / block 05** — [Parallel reliability for independent redundancy](#axis-12--parallel-reliability-for-independent-redundancy) · [Exact display](#axis-12--axis-12-formula-05): `R_{\mathrm{parallel}}(t)=1-\prod_{i=1}^{n}\bigl(1-R_i(t)\bigr).`
- **Axis 12 / block 06** — [Long-run availability of a repairable system](#axis-12--long-run-availability-of-a-repairable-system) · [Exact display](#axis-12--axis-12-formula-06): `A_{\infty}=\frac{\mu}{\lambda+\mu}`
- **Axis 12 / block 07** — [Conditional value at risk and tail loss](#axis-12--conditional-value-at-risk-and-tail-loss) · [Exact display](#axis-12--axis-12-formula-07): `\mathrm{CVaR}_{\alpha}(L)`

<a id="appendix-formalism-inventory--axis-13-observability-modelability-identifiability-and-uncertaintypart-2-axeslayer-c-assessment13-observability-and-uncertaintymd"></a>

##### [Axis 13. Observability, modelability, identifiability, and uncertainty](#axis-13)

- **Axis 13 / block 01** — [Linear-system observability](#axis-13--linear-system-observability) · [Exact display](#axis-13--axis-13-formula-01): `\mathcal{O}=`
- **Axis 13 / block 02** — [Bayesian updating of uncertainty](#axis-13--bayesian-updating-of-uncertainty) · [Exact display](#axis-13--axis-13-formula-02): `p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}`
- **Axis 13 / block 03** — [Measurement model: from state to observed value](#axis-13--measurement-model-from-state-to-observed-value) · [Exact display](#axis-13--axis-13-formula-03): `y_t=h(x_t,\theta,u_t)+v_t,`
- **Axis 13 / block 04** — [Structural identifiability: distinguishable explanations](#axis-13--structural-identifiability-distinguishable-explanations) · [Exact display](#axis-13--axis-13-formula-04): `p(y_{0:T}\mid\theta_1,u_{0:T})`
- **Axis 13 / block 05** — [Fisher information: local informativeness of evidence](#axis-13--fisher-information-local-informativeness-of-evidence) · [Exact display](#axis-13--axis-13-formula-05): `\mathcal{I}(\theta)=`
- **Axis 13 / block 06** — [First-order uncertainty propagation](#axis-13--first-order-uncertainty-propagation) · [Exact display](#axis-13--axis-13-formula-06): `\Sigma_z\approx J_g\,\Sigma_x\,J_g^{\top},`

<a id="appendix-formalism-inventory--14-an-operational-classification-procedurepart-3-application14-classification-proceduremd"></a>

##### [14. An operational classification procedure](#chapter-14)

- **Section 14 / block 01** — [14.1 Classification is a function of system *and context*](#chapter-14--141-classification-is-a-function-of-system-and-context) · [Exact display](#chapter-14--section-14-formula-01): `\mathcal{C}(S,q,b,t,e)=\{c_1,c_2,\ldots,c_k\}`

<a id="appendix-formalism-inventory--19-ontological-relations-distinctions-and-a-machine-readable-systems-knowledge-modelpart-4-ontology19-ontology-and-implementationmd"></a>

##### [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19)

- **Section 19 / block 01** — [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19) · [Exact display](#chapter-19--section-19-formula-01): `A \sqsubseteq B \quad\Longrightarrow\quad \forall x\,(x\in A \Rightarrow x\in B)`
- **Section 19 / block 02** — [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19) · [Exact display](#chapter-19--section-19-formula-02): `\mathrm{partOf}(x,y,c,t) \not\Rightarrow \mathrm{isA}(x,y)`
- **Section 19 / block 03** — [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](#chapter-19) · [Exact display](#chapter-19--section-19-formula-03): `\mathrm{dependsOn}(x,y,c,t) \not\Rightarrow \mathrm{causes}(y,x,c,t)`
- **Section 19 / block 04** — [19.1 What the ontology must represent: entities, kinds, roles, and assertions](#chapter-19--191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions) · [Exact display](#chapter-19--section-19-formula-04): `\mathcal K=(\mathcal C,\mathcal I,\mathcal P,\mathcal A,\mathcal Q,\mathcal V)`
- **Section 19 / block 05** — [19.1 What the ontology must represent: entities, kinds, roles, and assertions](#chapter-19--191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions) · [Exact display](#chapter-19--section-19-formula-05): `a_i=(s_i,p_i,o_i,c_i,[t_i^-,t_i^+),m_i,e_i,\sigma_i)`
- **Section 19 / block 06** — [19.4 Relation properties and legitimate inference](#chapter-19--194-relation-properties-and-legitimate-inference) · [Exact display](#chapter-19--section-19-formula-06): `\forall x\;\neg P(x,x)`
- **Section 19 / block 07** — [19.4 Relation properties and legitimate inference](#chapter-19--194-relation-properties-and-legitimate-inference) · [Exact display](#chapter-19--section-19-formula-07): `\forall x,y,z\;\bigl(P(x,y)\land P(y,z)\bigr)\Rightarrow P(x,z)`
- **Section 19 / block 08** — [19.4 Relation properties and legitimate inference](#chapter-19--194-relation-properties-and-legitimate-inference) · [Exact display](#chapter-19--section-19-formula-08): `P_{c,t}(x,y)\land P_{c,t}(y,z)\Rightarrow P_{c,t}(x,z)`
- **Section 19 / block 09** — [19.4 Relation properties and legitimate inference](#chapter-19--194-relation-properties-and-legitimate-inference) · [Exact display](#chapter-19--section-19-formula-09): `D(A,B\mid c,\omega,m)`
- **Section 19 / block 10** — [19.5 Relations that are naturally n-ary](#chapter-19--195-relations-that-are-naturally-n-ary) · [Exact display](#chapter-19--section-19-formula-10): `f=(s,p_s,t,p_t,q,\mu,\ell,\kappa,\omega)`
- **Section 19 / block 11** — [19.8 How classification assertions connect to the 13 axes](#chapter-19--198-how-classification-assertions-connect-to-the-13-axes) · [Exact display](#chapter-19--section-19-formula-11): `\mathrm{Classifies}(s,a,k,c,e,\sigma)`
- **Section 19 / block 12** — [19.10 Validation strategy: syntax, structure, semantics, and assurance](#chapter-19--1910-validation-strategy-syntax-structure-semantics-and-assurance) · [Exact display](#chapter-19--section-19-formula-12): `\forall r\in\mathcal R_{\mathrm{critical}},\quad`


<a id="appendix-formalism-inventory--conditions-and-applicability-by-equation"></a>

#### Conditions and applicability by equation

<a id="appendix-formalism-inventory--section-1"></a>

##### Section 1

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [section-01-formula-01](#chapter-01--section-01-formula-01) | Representation | Nonempty element set, chosen relation set, named boundary and inquiry; organization is stipulated rather than universally measured. |
| [section-01-formula-02](#chapter-01--section-01-formula-02) | Definition | Universe and two-valued membership rule fixed; fuzzy, nested and contested boundaries require extensions. |
| [section-01-formula-03](#chapter-01--section-01-formula-03) | Proposed criterion | Organized is an undecomposed predicate; the equivalence stipulates admissibility, not a discovered necessary-and-sufficient law of nature. |
| [section-01-formula-04](#chapter-01--section-01-formula-04) | Representation | Optional fields can be absent or inapplicable; a tuple without field semantics or referential integrity is not a machine schema. |
| [section-01-formula-05](#chapter-01--section-01-formula-05) | Model pattern | Discrete state/output map needs time step, inputs, disturbance/noise laws, history and configuration; stochastic maps need a specified interpretation. |
| [section-01-formula-06](#chapter-01--section-01-formula-06) | Model pattern | History append needs initial history, event ordering and retention; avoid assuming an entire history is necessary for every model. |
| [section-01-formula-07](#chapter-01--section-01-formula-07) | Balance | Flows are interval amounts (not rates without multiplying by step); compatible units, consistent signs and no double counting; source term qualified. |
| [section-01-formula-08](#chapter-01--section-01-formula-08) | Representation | Decomposition is inquiry-dependent; define mapping domain and recursive stopping criterion; no automatic true physical hierarchy. |
| [section-01-formula-09](#chapter-01--section-01-formula-09) | Representation | Define vertex/edge types, endpoints, graph direction and multiplicity; graph alone omits dynamics and meaning. |

<a id="appendix-formalism-inventory--section-2"></a>

##### Section 2

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [section-02-formula-01](#chapter-02--section-02-formula-01) | Definition | Pairwise disjoint and collectively exhaustive sets over stated universe; not a default property of all taxonomy facets. |
| [section-02-formula-02](#chapter-02--section-02-formula-02) | Logical implication | A and B denote classes and predicates consistently; subset inclusion is not composition or interaction. |
| [section-02-formula-03](#chapter-02--section-02-formula-03) | Representation | Independent epistemic qualifiers, validity, evidence and provenance needed; tuple does not decide how missing fields are serialized. |

<a id="appendix-formalism-inventory--section-3"></a>

##### Section 3

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [section-03-formula-01](#chapter-03--section-03-formula-01) | Representation | 13-set profile is a convenience projection; it loses conflicting/multiple claims, context and provenance unless stored separately. |

<a id="appendix-formalism-inventory--axis-1"></a>

##### Axis 1

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-01-formula-01](#axis-01--axis-01-formula-01) | Model pattern | Specify event ordering, state, actions, environmental exposure and initial condition; representation does not explain causality. |
| [axis-01-formula-02](#axis-01--axis-01-formula-02) | Model pattern | Event/configuration switching needs defined transition and admissible configurations; time-indexed parameter changes may be unobserved. |
| [axis-01-formula-03](#axis-01--axis-01-formula-03) | Causal estimand | Intervention model and comparator required; stochastic contrasts need expected/distributional or unit-specific interpretation; no causal identification from chronology. |

<a id="appendix-formalism-inventory--axis-2"></a>

##### Axis 2

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-02-formula-01](#axis-02--axis-02-formula-01) | Definition | Multi-tag mapping permits overlaps and empty sets; specify kind registry, constituent scope and version. |
| [axis-02-formula-02](#axis-02--axis-02-formula-02) | Representation | Each relation type has declared endpoint types, possible multiplicity and direction; structural graph not automatically physical causal network. |
| [axis-02-formula-03](#axis-02--axis-02-formula-03) | Model pattern | Continuous plant and sampled software need an explicit sample/hold, synchronization and reset/communication semantics. |
| [axis-02-formula-04](#axis-02--axis-02-formula-04) | Accounting ratio | Nonnegative additive measure, positive total, consistent units and non-overlapping counted objects; tags may overlap so shares can sum above one. |

<a id="appendix-formalism-inventory--axis-3"></a>

##### Axis 3

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-03-formula-01](#axis-03--axis-03-formula-01) | Model pattern | Specify feasible domain, time step, outcome and disturbance; a mapping is not the purpose or proof of capacity. |
| [axis-03-formula-02](#axis-03--axis-03-formula-02) | Balance | Signed incidence convention, oriented conserved flow and source terms; correct unit dimensions and storage needed. |
| [axis-03-formula-03](#axis-03--axis-03-formula-03) | Criterion | Define conditional event, positive probability or valid conditional distribution, demand domain, time, outcome units and epsilon range; average performance need not meet it. |
| [axis-03-formula-04](#axis-03--axis-03-formula-04) | Optimization pattern | Vector minimization denotes Pareto choices, not unique minimum; specify feasibility, preference and constraints; no universal weights. |

<a id="appendix-formalism-inventory--axis-4"></a>

##### Axis 4

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-04-formula-01](#axis-04--axis-04-formula-01) | Representation | Classification selects possibly multiple roles under a question/time; role list is not exhaustive taxonomy hierarchy. |
| [axis-04-formula-02](#axis-04--axis-04-formula-02) | Diagnostic quantities | Independence indicators lack universal measurement/threshold; define constituent's useful standalone operation and managerial decision rights separately (R4). |
| [axis-04-formula-03](#axis-04--axis-04-formula-03) | Relation | Define capability semantics, endpoint domains and dependency context; membership of relation is not causal proof. |

<a id="appendix-formalism-inventory--axis-5"></a>

##### Axis 5

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-05-formula-01](#axis-05--axis-05-formula-01) | Model pattern | H must have compatible dimensions; m<n does not by itself ensure independent aggregate variables or a useful reduction. |
| [axis-05-formula-02](#axis-05--axis-05-formula-02) | Approximation | Closure is a test, not identity; require same projected derivative for equivalent states and inputs (within error); unresolved variables may matter. |
| [axis-05-formula-03](#axis-05--axis-05-formula-03) | Model pattern | Dimensionless small parameter after scaling, separated time scales and regularity; singular perturbation reduction requires additional stability/initial-layer conditions. |
| [axis-05-formula-04](#axis-05--axis-05-formula-04) | Representation | Specify observation kernel, window, sampling, boundary effects and units; aggregation need not preserve nonlinear dynamics. |

<a id="appendix-formalism-inventory--axis-6"></a>

##### Axis 6

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-06-formula-01](#axis-06--axis-06-formula-01) | Definition | Binary directed relation with specified row/column convention; self loops and parallel edges treated explicitly. |
| [axis-06-formula-02](#axis-06--axis-06-formula-02) | Balance | Incidence convention plus compatible rates, storage/source terms; conservation follows only for genuinely conserved quantities and appropriate closed internal edges. |
| [axis-06-formula-03](#axis-06--axis-06-formula-03) | Definition | DSM directed dependency convention and interface criterion; a 1 is not necessarily an observed physical link or strength. |
| [axis-06-formula-04](#axis-06--axis-06-formula-04) | Criterion | Undirected graph with at least two vertices and positive edge weights on represented edges, usual Laplacian; zero weights complicate connectivity (R25/M4). No resilience inference. |

<a id="appendix-formalism-inventory--axis-7"></a>

##### Axis 7

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-07-formula-01](#axis-07--axis-07-formula-01) | Balance | Fixed or properly moving control volume; choose stock units, flow rates and source meaning; total mass has no ordinary internal production in classical closed chemistry. |
| [axis-07-formula-02](#axis-07--axis-07-formula-02) | Balance | Flux normal/sign convention and area units; moving/deforming boundary needs relative flux or Reynolds transport correction; avoid counting in/out twice. |
| [axis-07-formula-03](#axis-07--axis-07-formula-03) | Definition | V_S and external vertices partition graph or are defined disjoint sets; count directed/undirected cut edges according to graph convention. |
| [axis-07-formula-04](#axis-07--axis-07-formula-04) | Accounting ratio | Nonnegative commensurate weights, nonzero denominator and consistent edge multiplicity; ratio describes shares, not response sensitivity or propagation time. |

<a id="appendix-formalism-inventory--axis-8"></a>

##### Axis 8

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-08-formula-01](#axis-08--axis-08-formula-01) | Model pattern | State sufficient under the model; differentiability/existence and input regularity separately needed; state-space convenience is not universal. |
| [axis-08-formula-02](#axis-08--axis-08-formula-02) | Model pattern | A,B,C,D fixed with compatible dimensions and time units; valid domain and equilibrium/affine offset may be needed (M1). |
| [axis-08-formula-03](#axis-08--axis-08-formula-03) | Model pattern | Conditional transition law needs normalized kernel, state sufficiency and time convention; arbitrary past dependence may break Markov condition. |
| [axis-08-formula-04](#axis-08--axis-08-formula-04) | Model pattern | Guard/event, priority, validity domain and continuous state reset specified separately if needed; no unique execution implied. |
| [axis-08-formula-05](#axis-08--axis-08-formula-05) | Approximation | Differentiable dynamics, nominal fixed equilibrium/input for equilibrium analysis; asymptotic stability if strictly negative real-part eigenvalues, imaginary-axis cases inconclusive (M1). |
| [axis-08-formula-06](#axis-08--axis-08-formula-06) | Model pattern | Require initial history on [-tau,0], delay convention, inputs and well-posedness; no finite-dimensional Markov assumption. |
| [axis-08-formula-07](#axis-08--axis-08-formula-07) | Model pattern | Specify Itô or Stratonovich convention, Wiener dimension, adapted inputs, drift/diffusion units and regularity; not all random processes are Brownian. |
| [axis-08-formula-08](#axis-08--axis-08-formula-08) | Model pattern | Guard, reset, mode domains, simultaneity and Zeno/termination semantics; no guarantee of unique or stable hybrid trajectory. |

<a id="appendix-formalism-inventory--axis-9"></a>

##### Axis 9

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-09-formula-01](#axis-09--axis-09-formula-01) | Definition | Simple loop-free directed graph, n>=2; use another denominator for undirected graph or different convention. |
| [axis-09-formula-02](#axis-09--axis-09-formula-02) | Model pattern | Specify update ordering, neighbor set, initial conditions, noise and macro observable; local updates alone do not establish emergence. |
| [axis-09-formula-03](#axis-09--axis-09-formula-03) | Model pattern | Specify policy, data, update rule and exploration/selection; changing action under fixed policy is not learning, and learning need not improve. |
| [axis-09-formula-04](#axis-09--axis-09-formula-04) | Criterion | Tangent dynamics and maximal direction/growth, existing long-time limit; finite perturbation saturation and unbounded instability invalidate an automatic chaos inference. |
| [axis-09-formula-05](#axis-09--axis-09-formula-05) | Metric | Discrete normalized probabilities, 0 log 0=0, base and alphabet declared; comparing entropies needs compatible definitions; not total system complexity. |

<a id="appendix-formalism-inventory--axis-10"></a>

##### Axis 10

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-10-formula-01](#axis-10--axis-10-formula-01) | Model pattern | Causal policy uses available histories; specify information, constraints, actuator and timing; not evidence of agency or autonomy. |
| [axis-10-formula-02](#axis-10--axis-10-formula-02) | Model pattern | Reference and measured output commensurate; dynamics, feedback sign, controller and stability assumptions (M1); feedback alone does not guarantee good regulation. |
| [axis-10-formula-03](#axis-10--axis-10-formula-03) | Proposed rule | Simplified authorization test needs domain, task, contextual constraints and default/exception/override policy; do not infer actual execution or legal permission. |
| [axis-10-formula-04](#axis-10--axis-10-formula-04) | Relation | Specify actors, decisions, rights, contexts and mandates; relation does not encode all conflicting obligations or causal influence. |

<a id="appendix-formalism-inventory--axis-11"></a>

##### Axis 11

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-11-formula-01](#axis-11--axis-11-formula-01) | Representation | Baseline identity, version and valid time specified; distinguish lifecycle stage, evolution and reference configuration. |
| [axis-11-formula-02](#axis-11--axis-11-formula-02) | Identity | Absolutely continuous nonnegative lifetime, initial survival 1 and ordinary hazard where survival positive; mass at zero/discrete jumps needs different treatment (M2). |
| [axis-11-formula-03](#axis-11--axis-11-formula-03) | Accounting model | Consistent real/nominal cost and discount basis, horizon and r>-1; expected value is not risk-tail analysis; specify treatment of residual value. |

<a id="appendix-formalism-inventory--axis-12"></a>

##### Axis 12

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-12-formula-01](#axis-12--axis-12-formula-01) | Identity | Mutually exclusive exhaustive positive-probability scenario partition (or zero terms treated appropriately), finite expectation; overlapping hazards cannot be summed as a partition. |
| [axis-12-formula-02](#axis-12--axis-12-formula-02) | Optimization pattern | Feasible set and Pareto criterion, constraints, units and stakeholder preferences; no automatic scalar minimum or trade-off weights. |
| [axis-12-formula-03](#axis-12--axis-12-formula-03) | Identity (repeat) | Same partition and integrability requirements as block 01; multiple scenario pathways need joint or conditional accounting, not duplicate probability. |
| [axis-12-formula-04](#axis-12--axis-12-formula-04) | Identity | Independent component survival events, first-failure system success logic, common time and configuration; common causes invalidate product (M2). |
| [axis-12-formula-05](#axis-12--axis-12-formula-05) | Identity | Independent failure events, any survivor sufficient, nonrepair first-failure horizon; capacity/load-sharing, switching and common-cause failures may invalidate formula (M2). |
| [axis-12-formula-06](#axis-12--axis-12-formula-06) | Identity | Two-state stationary constant-rate repair/failure model, positive rates; MTBF interpreted here as mean operating time between failures, not total cycle duration; renewal generalization needs assumptions. |
| [axis-12-formula-07](#axis-12--axis-12-formula-07) | Optimization identity | Real integrable loss, alpha in (0,1); variational tail-risk definition handles atoms, unlike naive conditioning on L>=VaR; S4, general-loss derivation. |

<a id="appendix-formalism-inventory--axis-13"></a>

##### Axis 13

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [axis-13-formula-01](#axis-13--axis-13-formula-01) | Criterion | Finite-dimensional LTI pair, known inputs and full column rank n; exact structural recoverability does not imply numerically well-conditioned/noisy estimation (M1). |
| [axis-13-formula-02](#axis-13--axis-13-formula-02) | Identity | Common density/mass convention, proper prior/likelihood, positive finite evidence; interpret posterior conditional on model and observed data. |
| [axis-13-formula-03](#axis-13--axis-13-formula-03) | Model pattern | Specified measurement operator, additive error model, time and units; bias, censoring, nonadditive noise and correlations require treatment. |
| [axis-13-formula-04](#axis-13--axis-13-formula-04) | Criterion | Equality means entire observational laws for fixed experiment or collection over admissible inputs, initial/nuisance parameters controlled or included; global injectivity. |
| [axis-13-formula-05](#axis-13--axis-13-formula-05) | Definition | Differentiable log likelihood with square-integrable score under model; support/regularity matter for alternative Hessian identities or information bounds; singularity may be local. |
| [axis-13-formula-06](#axis-13--axis-13-formula-06) | Approximation | Differentiable transform, finite covariance and local linear regime near nominal point; cross-correlations retained, strong nonlinearity needs higher-order/sampling approaches. |

<a id="appendix-formalism-inventory--section-14"></a>

##### Section 14

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [section-14-formula-01](#chapter-14--section-14-formula-01) | Representation | Profile as set of recorded labels conceals claim target, polarity and evidence; qualified assertions remain authoritative. |

<a id="appendix-formalism-inventory--section-19"></a>

##### Section 19

| Display | Type | Conditions and interpretive limits |
|---|---|---|
| [section-19-formula-01](#chapter-19--section-19-formula-01) | Logical implication | Class inclusion is extensional under given interpretation; instance membership and subtype must stay apart. |
| [section-19-formula-02](#chapter-19--section-19-formula-02) | Non-entailment | Part-whole assertion alone does not establish subtype; instances and classes require different typing, context and relation semantics. |
| [section-19-formula-03](#chapter-19--section-19-formula-03) | Non-entailment | Dependence is not sufficient for a causal claim; specify causal model, intervention or independent evidence. |
| [section-19-formula-04](#chapter-19--section-19-formula-04) | Representation | Knowledge-model tuple is conceptual; define registry, assertion typing, identity, provenance and inference rules separately. |
| [section-19-formula-05](#chapter-19--section-19-formula-05) | Representation | Half-open interval requires defined endpoints/time system, optional unknown endpoint convention and coherent provenance; not every claim has complete time bounds. |
| [section-19-formula-06](#chapter-19--section-19-formula-06) | Definition | Irreflexivity valid only for a declared binary relation (or fixed scope); not a generic condition for all part-whole meanings. |
| [section-19-formula-07](#chapter-19--section-19-formula-07) | Definition | Transitivity holds for declared relation with valid endpoint types, not for interaction or direct adjacency. |
| [section-19-formula-08](#chapter-19--section-19-formula-08) | Conditional rule | Only declared transitive relation with compatible context/time and relation meaning; co-validity and scope must be established before chaining. |
| [section-19-formula-09](#chapter-19--section-19-formula-09) | Representation | Dependence measure must specify method, operands, direction, condition, time and units; cannot infer dependence strength from notation alone. |
| [section-19-formula-10](#chapter-19--section-19-formula-10) | Representation | N-ary flow includes source/target ports, quantity, units, direction, context and mode; enforce compatible endpoints and distinguish values from assertions. |
| [section-19-formula-11](#chapter-19--section-19-formula-11) | Representation | Classification assertion requires a stable code, scope, epistemic qualifiers, evidence and provenance; do not overload class membership in OWL. |
| [section-19-formula-12](#chapter-19--section-19-formula-12) | Trace criterion | Existence of linked verification evidence only checks trace structure; validity, independence, adequacy and coverage need separate review. |

<a id="appendix-semantic-consistency"></a>

### Semantic consistency and cross-axis distinctions


<a id="appendix-semantic-consistency--purpose"></a>

#### Purpose

The taxonomy's breadth is intentional: a natural process, computer program, enterprise, or engineered asset may be examined simultaneously through several questions. Its strength is not forcing every system into one category. Its danger is conflating claims that use similar words but speak about different entities, properties, contexts or types of evidence. The following contracts and examples help distinguish such claims.

The 54 facet contracts, 78 pairwise comparisons, compound-descriptor guide and illustrative consistency cases specify the interpretation of the vocabulary. These are conceptual distinctions and hypothetical examples, not independent empirical validation or exhaustive formal ontology verification.

| Resource | Use |
|---|---|
| [Facet contracts](#appendix-facet-contracts) | Before classifying: determine the subject, selection logic and evidence needed for any Level 2 facet. |
| [Cross-axis review](#appendix-cross-axis-review) | When two descriptions sound similar: find the pair, compare their scope, and avoid accepting false entailments. |
| [Compound descriptors](#appendix-compound-descriptors) | When a label combines independent properties: qualify the actual meanings separately. |
| [Consistency tests](#appendix-consistency-tests) | When applying or revising the framework: check positive examples, counterexamples, status and scope. |
| [Section 19 — ontology](#chapter-19) | When representing claims as structured data: preserve types, relation meanings, temporal context and evidence. |

<a id="appendix-semantic-consistency--practical-application"></a>

#### Practical application

1. Identify the referent and inquiry using the [classification procedure](#chapter-14). Name the boundary, viewpoint, baseline, and scenario or operating regime.
2. Use the [condensed reference](../condensed.md) to locate candidate descriptors and read their detailed axis chapters. Use the relevant contract to determine exactly what target and discriminator are needed.
3. Distinguish model, system, relation, requirement, and evidence. A system identifier anchors a profile, but the actual subject of a classification claim may be a selected relation, functional claim, model version, regime or assessment; identify it in the qualifiers.
4. Spell out the actual proposition. For example, “controller uses feedback from sampled level to vary pump action during mode M” is much more informative than merely “closed.”
5. Apply the pairwise review if the descriptor partially overlaps another. Reuse shared evidence and reference the existing property/claim rather than making duplicate independent observations. Do not infer a stronger property unless the meaning and scope license the implication.
6. Record the result with polarity, modality, applicability and review status; retain unknowns and competing viewpoints instead of completing rows with invented facts. If a compound code cannot express the necessary distinction, use explicit qualifiers and consult the compound-descriptor guide.
7. Choose analytical methods by question, assumptions, and evidence rather than mechanically selecting them by labels. Reassess claims when the system, model, evidence or question changes.

<a id="appendix-facet-contracts"></a>

### Facet contracts — What may be asserted, and under what scope


The 13 axes are navigation umbrellas, not thirteen independent measurements. [Rule 3](#chapter-02--21-ontological-and-semantic-principles) calls for declaring a facet's exclusivity, exhaustiveness, cardinality and conditions of application. This register operationalizes that requirement for **all 54 existing Level 2 facets**. It is a conservative local interpretation guide, not a machine-readable schema, OWL axiom set, exhaustive set of possible values, or replacement for the 212 detailed descriptions.

<a id="appendix-facet-contracts--how-to-use-a-contract"></a>

#### How to use a contract

A facet answers a question about a specific target: entity, relation, system view, formation episode, mathematical model, scenario, requirement or assessment. Identify that target before assigning codes. For example, “open” concerns an exchange across a stated boundary; “open-loop” concerns a controller's use of feedback. Their apparent similarity does not place them in one partition.

| Selection notation | Intended cardinality of positive recorded labels | Scope and inference |
|---|---|---|
| **M — Multi-label** | 0..many for a valid inquiry/target | Several codes may coexist. An empty assignment is unrecorded, not automatically negation or inapplicability. Contrasts stated in the row still matter. |
| **C — Conditional selection** | 0..many across aspects, regimes, models, times or viewpoints; 0..1 only *for the locally defined mutually exclusive distinction* if a matching criterion supplies one | A local decision convention may define exclusive categories (e.g. extent bands). Scope and assumptions must match before incompatibility is asserted. These compound facets are not globally exclusive. |

No Level 2 facet here is treated as **universally exhaustive** or as requiring exactly one positive selection for every system. An application can declare a complete, locally validated list or exactly-one requirement under explicit criteria and scope; that is dataset completeness, not ontology-level proof of completeness. A record of nonapplicability or uncertainty is metadata, not a count of positive taxon assignments. A legacy compound status code (4.5.4) must not be interpreted as a kind.

**Comparability check:** Before comparing two labels, establish matching subject (referent, relation or model), same interpreted facet/meaning and version, same variable/operand/task, named boundary and viewpoint, compatible operating conditions, time and baseline, and the same classification/measurement criterion. Then compare the assertions' polarity, modality, applicability and review status. Keep conflicting evidence traceable; do not automatically resolve empirical disagreement by editing vocabulary.

**Important:** “M” does not mean all values are simultaneously compatible. For example, positive and explicitly negative claims about the same specified exchange with matching definitions may conflict. “C” does not mean every label in that facet is a mutually exclusive sibling. 8.4 oscillation and stability may coexist, and a locally stable transient may also occur. Qualify the precise condition whose values genuinely exclude each other.

<a id="appendix-facet-contracts--contents"></a>

#### Contents

- [Axis 1. Origin and genesis](#appendix-facet-contracts--axis-1)
- [Axis 2. Composition, substrate, and constitutive elements](#appendix-facet-contracts--axis-2)
- [Axis 3. Function, purpose, and capability](#appendix-facet-contracts--axis-3)
- [Axis 4. Engineering context and system-of-interest role](#appendix-facet-contracts--axis-4)
- [Axis 5. Scale, aggregation, and level of resolution](#appendix-facet-contracts--axis-5)
- [Axis 6. Architecture, topology, and organization](#appendix-facet-contracts--axis-6)
- [Axis 7. Boundary, openness, and environmental coupling](#appendix-facet-contracts--axis-7)
- [Axis 8. Dynamics and mathematical behavior](#appendix-facet-contracts--axis-8)
- [Axis 9. Complexity, emergence, and adaptation](#appendix-facet-contracts--axis-9)
- [Axis 10. Control, agency, autonomy, and governance](#appendix-facet-contracts--axis-10)
- [Axis 11. Evolution, change, and lifecycle](#appendix-facet-contracts--axis-11)
- [Axis 12. Criticality, value, assurance, and consequences](#appendix-facet-contracts--axis-12)
- [Axis 13. Observability, modelability, identifiability, and uncertainty](#appendix-facet-contracts--axis-13)

<a id="appendix-facet-contracts--axis-1"></a>

#### Axis 1

**Origin and genesis.** [Expanded chapter](#axis-01) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-1)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [1.1 Naturally generated](#axis-01--11-naturally-generated) | Formation episode or constituent; genesis mechanism | M; physical, biological and collective processes may coexist. No natural-versus-human binary. | Episode, constituent, initial organization, mechanism and historical evidence. |
| [1.2 Intentionally designed](#axis-01--12-intentionally-designed) | Formation episode; intentional design process and resulting artifact or arrangement | M; an engineered artifact may also embody a designed formal or institutional arrangement. Do not infer intent from order. | Designing actor, intended specification, time, scope and provenance. |
| [1.3 Co-evolved or hybrid](#axis-01--13-co-evolved-or-hybrid) | Formation trajectory; multiple interacting genesis mechanisms | M; mixed origin and reciprocal co-evolution require separate justification. Human modification need not constitute co-evolution. | Initial origin, intervention, feedback between processes, period and evidence of reciprocal change if claimed. |

<a id="appendix-facet-contracts--axis-2"></a>

#### Axis 2

**Composition, substrate, and constitutive elements.** [Expanded chapter](#axis-02) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-2)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [2.1 Predominantly physical / material](#axis-02--21-predominantly-physical--material) | Constitutive medium and relevant physical mechanisms | M; physical kinds overlap with biological and computational realization. Predominance is declared, not exhaustive. | Element resolution, material mechanism, measure of predominance if used, boundary. |
| [2.2 Predominantly living or ecological](#axis-02--22-predominantly-living-or-ecological) | Constitutive living entities or ecological interactions | M; molecular, organismal and ecological levels may coexist; do not infer a single scale. | Living constituent, role, biological level and organizing interaction; evidence of constitution. |
| [2.3 Predominantly computational or informational](#axis-02--23-predominantly-computational-or-informational) | Informational/formal entity or computational implementation | M; distinguish an abstract artifact, data and executing system. Model-of is not subtype-of. | Referent identity, abstraction level, implementation relationship and constitutive information. |
| [2.4 Predominantly human or institutional](#axis-02--24-predominantly-human-or-institutional) | People, enacted roles, organizations, institutions and processes | M; do not confuse people, roles, relations, and processes; predominance requires a declared criterion. | Participants, roles, norms, process boundary and evidence of actual enactment. |
| [2.5 Hybrid composition](#axis-02--25-hybrid-composition) | Whole or subsystem with material cross-domain integration | M; multiple hybrid descriptors may hold; mere proximity or implementation in hardware is not sufficient. | Domains, interaction mechanism, allocated contributions, interfaces and relevance to inquiry. |

<a id="appendix-facet-contracts--axis-3"></a>

#### Axis 3

**Function, purpose, and capability.** [Expanded chapter](#axis-03) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-3)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [3.1 Primary process/function](#axis-03--31-primary-processfunction) | Function occurrence, specified function or contribution | M; primary does not mean exactly one; multiple functions may be allocated to a single element. | Function verb, input/output, operand, realization or specification, conditions, evidence. |
| [3.2 Principal operand or object of function](#axis-03--32-principal-operand-or-object-of-function) | Operand of a particular function | M; bind each operand to the particular function; do not construct every verb–operand combination automatically. | Function ID, affected quantity or object, semantics, units if applicable. |
| [3.3 Purpose attribution](#axis-03--33-purpose-attribution) | Purpose attribution by actor or explicit analytical stance | M; intended, de facto, multiple/contested can coexist across claims. Nonassignment is a stance, not negation of all purpose. | Attributing actor/viewpoint, intended or attributed end, evidence of disagreement; applicability and uncertainty separate. |

<a id="appendix-facet-contracts--axis-4"></a>

#### Axis 4

**Engineering context and system-of-interest role.** [Expanded chapter](#axis-04) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-4)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [4.1 Product-system context](#axis-04--41-product-system-context) | Product-context role of referent | M; standalone, embedded, software-intensive, platform lenses may overlap. | Delivered artifact/baseline, stakeholder, integration scope and delivery relationship. |
| [4.2 Service-system context](#axis-04--42-service-system-context) | Service-context role of referent | M; transaction, continuous delivery and human intensity are distinct properties. | Beneficiary, performed service, horizon and delivery/interaction model. |
| [4.3 Enterprise-system context](#axis-04--43-enterprise-system-context) | Enterprise-context role of referent | M; single organization versus extended scope locally contrasting only with the same declared boundary and membership convention. | Institutional boundary, actors, collective outcomes, authority and responsibility. |
| [4.4 System-of-systems (SoS) context](#axis-04--44-system-of-systems-sos-context) | Coordination arrangement of an independently justified SoS | C; assess constituent operational and managerial independence first. Modes can vary by mission, decision and time; no global exactly-one rule. | Constituent systems and independence evidence, coordination/authority, wider capability, mode/time. |
| [4.5 Other positions relative to the SoI](#axis-04--45-other-positions-relative-to-the-soi) | Relation of referent to a named SoI | M; subsystem, enabling and external roles can coexist under different scopes; 4.5.4 is a status bridge, not a kind. | Named SoI, viewpoint, relation semantics, inclusion rule, valid time; distinguish applicability from unassigned. |

<a id="appendix-facet-contracts--axis-5"></a>

#### Axis 5

**Scale, aggregation, and level of resolution.** [Expanded chapter](#axis-05) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-5)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [5.1 Structural/organizational aggregation](#axis-05--51-structuralorganizational-aggregation) | Relative decomposition/aggregation level | M; compare against a named whole or scale. 5.1.4 is multi-system aggregation, not a sufficient SoS test. | Whole, constituent set, decomposition or aggregation operation, reference level; SoS evidence from 4.4 separately. |
| [5.2 Spatial extent](#axis-05--52-spatial-extent) | Physical extent of a phenomenon or representation | C; relative bands may overlap unless a local scheme supplies nonoverlapping cutoffs and units. | Dimension, region, extent/unit, reference scale and declared band rule. |
| [5.3 Temporal scale](#axis-05--53-temporal-scale) | Characteristic process times or analytical horizon | M; fast response, operational horizon and strategic horizon can be different scales of one system. | Process, units, sampling interval, characteristic time versus horizon; comparison basis. |
| [5.4 Multiplicity and density](#axis-05--54-multiplicity-and-density) | Constituent count, nesting, and explicitly measured density | M; few/large counts locally contrasting if defined by the same threshold; nesting is independent of count and density. | Counted population, resolution, edge semantics/denominator if density, levels and mappings. |

<a id="appendix-facet-contracts--axis-6"></a>

#### Axis 6

**Architecture, topology, and organization.** [Expanded chapter](#axis-06) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-6)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [6.1 Decomposition and modularity](#axis-06--61-decomposition-and-modularity) | Structural or functional decomposition | M; layering and hierarchy may coexist with modularity; integral versus modular only relative to a declared interface/change criterion. | View, element/functions, decomposed interfaces, change/replacement constraints, evidence. |
| [6.2 Connectivity/topology](#axis-06--62-connectivitytopology) | Graph or relation-layer topology | M; separate defined graph layers/subgraphs. Local descriptors can overlap (a star is a tree under appropriate graph assumptions). | Node/edge semantics, direction, weights, layer, completeness, version. |
| [6.3 Functional and decision allocation](#axis-06--63-functional-and-decision-allocation) | Location/assignment of function, data, computation or decision authority | M; distinguish domain and decision; federated may include centralized shared functions and distributed execution. | Allocation relation, resource/decision, local vs shared responsibilities, evidence of agreements where federated. |
| [6.4 Interface and integration pattern](#axis-06--64-interface-and-integration-pattern) | Interface architecture and integration arrangement | M; tight/loose locally contrasting only for specified property and criterion; service contracts and events can coexist. | Interface contract, implementation, timing/synchronization, substitution/change scope, interoperability evidence. |

<a id="appendix-facet-contracts--axis-7"></a>

#### Axis 7

**Boundary, openness, and environmental coupling.** [Expanded chapter](#axis-07) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-7)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [7.1 Boundary definition](#axis-07--71-boundary-definition) | Boundary policy of scoped view | M; physical, functional, institutional and analytical boundaries may differ or overlap. | Inside/outside entities, policy, purpose, interface, alternative view, version. |
| [7.2 Exchange with environment](#axis-07--72-exchange-with-environment) | Exchange across specified boundary and operand | M; same-flow, same-window open versus closed only contradictory under the same nonoverlapping threshold; selectivity includes mixed exchange permissions. | Operand, direction, rate/threshold, horizon, conservation semantics, actual exchange evidence. |
| [7.3 Coupling/dependence](#axis-07--73-couplingdependence) | Relationship and response/dependence of entities/variables | M; weak/strong locally contrast for same direction, target, perturbation, regime and criterion; feedback/asymmetry are independent. | Source/target variable, perturbation, magnitude/delay, mechanism, operating conditions and buffering. |
| [7.4 Boundary stability](#axis-07--74-boundary-stability) | Change of membership or boundary policy | M; stable within interval can coexist with capacity to reconfigure; negotiated is a mechanism, not an observed rate of change. | Boundary version, membership rule, time, actual changes vs permitted changes, authority or evidence. |

<a id="appendix-facet-contracts--axis-8"></a>

#### Axis 8

**Dynamics and mathematical behavior.** [Expanded chapter](#axis-08) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-8)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [8.1 Time and state evolution](#axis-08--81-time-and-state-evolution) | Dynamical representation and modeled time/state domain | M; static/equilibrium is a regime or modeling reduction, not a clock type; hybrid/discrete-event/discrete-time may overlap by model convention. | Model/version, state, time convention, event and sampling rules, regime and level. |
| [8.2 Linearity and nonlinearity](#axis-08--82-linearity-and-nonlinearity) | Mathematical state/input/output relationship in a model | C; exact linear versus nonlinear requires same map/domain; an affine or local approximation may coexist with global nonlinearity and pieces. | Equation or mechanism, domain, variables, operating point, approximation error/tolerance. |
| [8.3 Predictability/uncertainty](#axis-08--83-predictabilityuncertainty) | Model treatment of variability/choice and predictive assumptions | M; deterministic, stochastic, set-valued components and strategic agency can coexist. No ranking of intrinsic predictability. | Model/version, random variables, bounded sets, decision model, observations and scope. |
| [8.4 Dynamical regime](#axis-08--84-dynamical-regime) | Behavior of specified trajectory/equilibrium/regime in model | M; stable limit cycles exist; transient is not unstable; switching and nonstationarity not equivalent. Do not treat as exclusive stages. | State, target trajectory/equilibrium, perturbations, horizon, stability definition, regime evidence. |
| [8.5 Memory and delay](#axis-08--85-memory-and-delay) | Sufficiency of chosen state and history/delay mechanism | C; Markov sufficiency relative to state and model, history may be encoded by augmenting states; physical delay may remain. | State, conditional information, delay/history, model/version and conditions. |

<a id="appendix-facet-contracts--axis-9"></a>

#### Axis 9

**Complexity, emergence, and adaptation.** [Expanded chapter](#axis-09) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-9)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [9.1 Structural and interaction complexity](#axis-09--91-structural-and-interaction-complexity) | Structure and variety/connectivity of representation | M; node count, variety, edge density and cross-scale interaction are independently qualified. No universal threshold. | Elements, graph layer, variety metric, coupling measure, scale, comparison baseline. |
| [9.2 Behavioral complexity](#axis-09--92-behavioral-complexity) | Behavioral mechanism and decomposition/predictive difficulty | M; do not impose a simple-to-chaotic sequence. Thresholds, emergence and decomposability require separate tests. | Observable, mechanism, interaction scale, criterion of decomposition, evidence of transition/criticality. |
| [9.3 Adaptive characteristics](#axis-09--93-adaptive-characteristics) | Adaptation of parameter, policy, structure, population or rules | M; nonadaptive contrasts with a specified established adaptation mechanism in same scope; levels and mechanisms may coexist. | Unit of change, baseline policy/structure, update/selection mechanism, experience, time and evidence. |
| [9.4 Emergence and collective effects](#axis-09--94-emergence-and-collective-effects) | Whole-level observable/effect, relative to micro-level reference | M; aggregate, synergistic, unexpected and pattern-forming effects need distinct bases; unexpected does not entail unintended. | Macro-observable, micro-mechanism, aggregation/counterfactual baseline, anticipating/intending actor and evidence. |

<a id="appendix-facet-contracts--axis-10"></a>

#### Axis 10

**Control, agency, autonomy, and governance.** [Expanded chapter](#axis-10) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-10)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [10.1 Control structure](#axis-10--101-control-structure) | Control loop for a specified variable/task | M; nested loops may be open/closed at different levels; unregulated is a scoped negative mechanism claim, not unknown. | Plant, target, actuator, sensor feedback, controller, timing, evidence; distinguish absence of identified loop. |
| [10.2 Decision agency](#axis-10--102-decision-agency) | Actor/decision unit and action-selection mechanism | M; passive mechanism is not agency; reactive, planning, learning and multi-agent interaction can coexist at distinct levels or modes. | Decision unit, action set, policy, decision information, interactions and evidence of policy update where claimed. |
| [10.3 Operational autonomy](#axis-10--103-operational-autonomy) | Operational task autonomy and human involvement | C; compare within fixed task, domain, mode and dimension of supervision; levels may coexist for different tasks. Unrestricted is qualified claim only. | Task, mode/domain, ability, permission, approvals, supervision, fallback/override and evidence. |
| [10.4 Governance and institutional authority](#axis-10--104-governance-and-institutional-authority) | Rights, authority, decision responsibility and governance arrangement | M; owner vs authority and polycentric vs disputed are separate; hierarchical and federated scopes may coexist. | Actors, decision types, mandate/rights, accountability, effective influence, conflict and time. |

<a id="appendix-facet-contracts--axis-11"></a>

#### Axis 11

**Evolution, change, and lifecycle.** [Expanded chapter](#axis-11) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-11)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [11.1 Lifecycle position (especially engineered systems)](#axis-11--111-lifecycle-position-especially-engineered-systems) | Lifecycle activity of referent or baseline | M; stages overlap, repeat and differ by constituent. N/A for studies without relevant lifecycle scheme. | Subject and baseline, process or phase definition, valid time, planned vs actual activity. |
| [11.2 Mode of change](#axis-11--112-mode-of-change) | Rate/mechanism of configuration evolution, degradation or selection | M; rate, structural magnitude, adaptation/selection and deterioration can coexist; stable here is not state stability. | Configuration variables, period, mechanism, change magnitude and evidence; continuity criterion. |
| [11.3 Change organization](#axis-11--113-change-organization) | Organization and reciprocal mechanisms of change | M; planned changes may interact with uncoordinated changes; co-evolution requires reciprocal change, not merely contemporaneity. | Change decisions, baseline, authority/process, interacting systems, sequence and reciprocal evidence. |
| [11.4 Temporal continuity](#axis-11--114-temporal-continuity) | Referent identity and persistence over time | C; ephemeral/persistent only meaningful at specified duration and identity criterion; reconstituting can coexist with persistence. | Identity rule, referent versus baseline, observation horizon, discontinuity/reconstitution evidence. |

<a id="appendix-facet-contracts--axis-12"></a>

#### Axis 12

**Criticality, value, assurance, and consequences.** [Expanded chapter](#axis-12) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-12)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [12.1 Consequence domain](#axis-12--121-consequence-domain) | Consequence of scenario for exposed capability/stakeholder | M; multiple domains simultaneously. Criticality is not a universal severity rank or measured reliability. | Mission, scenario, consequence type/severity, exposure, stakeholder, evidence and criteria. |
| [12.2 Quality and assurance objective](#axis-12--122-quality-and-assurance-objective) | Desired quality/assessment objective or achieved property (record modality) | M; compound qualities are distinct metrics; never infer attained quality from an objective label. | Quality dimension, operational definition, measure, threshold, mission, uncertainty and evidence if assessing achievement. |
| [12.3 Evidence and assurance needs](#axis-12--123-evidence-and-assurance-needs) | Evidence obligation or recorded assurance practice for scoped claim | M; level of formality, verification, argument and continuing review are not an ordinal scale. Need vs evidence attained separate. | Claim/requirement, consequence, demanded standard, tested baseline, result, argument and review responsibility. |
| [12.4 Value and stakeholder plurality](#axis-12--124-value-and-stakeholder-plurality) | Value structure of decision, affected stakeholders and horizon | M; common single objective can coexist with distributional issues, multiobjective analysis and disputed values at other decision levels. | Decision alternatives, objective directions, constraints, affected groups, value attribution and disagreement. |

<a id="appendix-facet-contracts--axis-13"></a>

#### Axis 13

**Observability, modelability, identifiability, and uncertainty.** [Expanded chapter](#axis-13) · [Cross-axis comparisons](#appendix-cross-axis-review--axis-13)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [13.1 Access to states and mechanisms](#axis-13--131-access-to-states-and-mechanisms) | State/quantity in model and available measurement configuration | M; direct/indirect routes can coexist; partial observation of vector may coexist with unobservability of particular state combination. | State/output/input definitions, instrumentation, model, observation horizon, structural vs practical criterion. |
| [13.2 Parameter and causal identification](#axis-13--132-parameter-and-causal-identification) | Parameter, model distinction or causal estimand, experiment/model | C; structural unique vs nonunique only within same domain and experiment class; weak practical precision and intervention requirements are separate. | Estimand, alternatives, data and intervention design, structural/local/global criterion, practical uncertainty and assumptions. |
| [13.3 Modeling suitability](#axis-13--133-modeling-suitability) | Representation choice and adequacy for purpose | M; mechanistic, statistical and qualitative models can be complementary; model limited does not mean no model at all. | Model family/version, use, abstraction, domain, available evidence, omitted mechanisms. |
| [13.4 Uncertainty source](#axis-13--134-uncertainty-source) | Source of uncertainty for claim and inquiry | M; variability, knowledge, unknown futures, strategic responses can coexist; distinguish model-form from parameter uncertainty within epistemic. | Quantity/claim, source, representation, assumptions, scenario, evidence, information action. |
| [13.5 Validation and evidence maturity](#axis-13--135-validation-and-evidence-maturity) | Evidence about a specific model version and intended use | M; hypothesis, calibration, validation and monitoring are not guaranteed successive stages; different uses/evidence can coexist. | Model/referent, version, use/domain, calibration and independent assessment data, monitoring and revalidation. |

The full definitions and mathematical treatment remain authoritative. Use the [compound-descriptor guide](#appendix-compound-descriptors) to qualify related distinctions; do not infer additional controlled codes from these contracts.

<a id="appendix-cross-axis-review"></a>

### Cross-axis review — Distinguishing related questions


<a id="appendix-cross-axis-review--assessment"></a>

#### Assessment

**Retain all thirteen umbrellas.** There is no convincing semantic reason in this desk review to collapse an entire axis into another. The most consequential problems occur at subfacet and claim level: duplicate descriptions of the same fact, compound labels, insufficient scope and model–referent confusion. This is a conceptual judgment against proposed use cases, not proof that the taxonomy is complete, mathematically independent, empirically uncorrelated or optimal.

Three ideas are often compressed into “orthogonality”:

- **Conceptual distinction:** two questions ask different things even if the answers tend to be related. A stable interface is not observed failure response.
- **Logical dependence:** one property may follow from another under a truly explicit definition and matched scope. For instance, a qualifying engineering SoS is a multi-system arrangement under the same decomposition, but being a multi-system arrangement is insufficient to establish SoS status.
- **Statistical association:** measured profiles may show correlation, conditional dependence or practical redundancy in a particular corpus. Conceptual distinction does not prove statistical independence, and this review did not use a measured corpus.

A fourth concern is **operational usefulness**: two terms can be distinct but unnecessary as separate recurring classifications. If the same evidence, definition and question are reused, link to the same qualified claim or property instead of counting it twice as independent corroboration. An architectural allocation can support a governance description where rights are actually specified; an allocation of computation alone does not prove authority.

**How to read the review:** Each pair is evaluated exactly once. H identifies a high-priority semantic collision or recurring risk of invalid inference; M identifies a plausible shared model, qualifier or evidence dependency; L identifies more clearly distinct questions (not evidence of independence). The ratings are qualitative interpretive guidance: **30 H, 42 M, 6 L, totaling 78 unique pairs**. No numerical distance, correlation or orthogonality score is implied. Read across a row to see what to keep separate and why.

<a id="appendix-cross-axis-review--pairwise-map"></a>

#### Pairwise map

Numbers identify the axes, as named in the sections below. H/M/L are defined above. Diagonal entries are self-comparisons, and lower-triangle entries repeat the upper triangle. Select a row's axis number to jump to relevant paired distinctions.

| Axis | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [1](#appendix-cross-axis-review--axis-1) | — | L | M | M | L | M | M | L | H | M | H | L | M |
| [2](#appendix-cross-axis-review--axis-2) | — | — | H | M | M | M | M | M | M | M | M | L | H |
| [3](#appendix-cross-axis-review--axis-3) | — | — | — | H | M | M | H | M | M | H | M | H | M |
| [4](#appendix-cross-axis-review--axis-4) | — | — | — | — | H | H | M | L | M | H | M | M | M |
| [5](#appendix-cross-axis-review--axis-5) | — | — | — | — | — | H | M | H | H | M | H | M | M |
| [6](#appendix-cross-axis-review--axis-6) | — | — | — | — | — | — | H | M | H | H | M | M | M |
| [7](#appendix-cross-axis-review--axis-7) | — | — | — | — | — | — | — | H | M | H | H | M | M |
| [8](#appendix-cross-axis-review--axis-8) | — | — | — | — | — | — | — | — | H | H | H | M | H |
| [9](#appendix-cross-axis-review--axis-9) | — | — | — | — | — | — | — | — | — | H | H | M | H |
| [10](#appendix-cross-axis-review--axis-10) | — | — | — | — | — | — | — | — | — | — | M | M | H |
| [11](#appendix-cross-axis-review--axis-11) | — | — | — | — | — | — | — | — | — | — | — | M | M |
| [12](#appendix-cross-axis-review--axis-12) | — | — | — | — | — | — | — | — | — | — | — | — | H |
| [13](#appendix-cross-axis-review--axis-13) | — | — | — | — | — | — | — | — | — | — | — | — | — |

<a id="appendix-cross-axis-review--axis-1"></a>

#### Axis 1

**Origin and genesis.** [Expanded chapter](#axis-01) · [Facet contracts](#appendix-facet-contracts--axis-1)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 1–2 | L | Formation history versus what constitutes the system now | A designed watershed intervention can retain natural processes; present substrate cannot reconstruct its origin. |
| 1–3 | M | Intentional formation versus current function/purpose | An originally designed asset can acquire de facto uses; record design intent as history and current purpose as actor attribution. |
| 1–4 | M | Genesis versus engineered-system role | A naturally formed resource may enable an engineered service without becoming an intentionally designed artifact. |
| 1–5 | L | Formation mechanism versus scale/resolution | A deliberately assembled device or spontaneously formed network can occur at many levels; scope formation to the episode and entity. |
| 1–6 | M | Origin of organization versus current organization | A designed mesh and a spontaneously formed mesh may have the same topology; architecture does not identify genesis. |
| 1–7 | M | Formation of boundary versus present exchange or boundary policy | An initially designed enclosure may later be negotiated, reconfigured or open; historical intent does not establish current closure. |
| 1–8 | L | Historical causation versus present dynamical representation | A designed process may be modeled stochastically, a natural process deterministically; origin does not select equations. |
| 1–9 | H | Emergence as formation (1.1.3/1.3.3) versus collective effects and adaptation (9.3/9.4) | An engineered system may exhibit emergent patterns after deployment; distinguish historical organization from a macro-observable in operation. |
| 1–10 | M | Designer/formation actor versus current controller or authority | The original designer need not own or regulate the present system; historical design cannot establish current decision rights. |
| 1–11 | H | Genesis episode versus subsequent change and identity continuity (11.2–11.4) | Record a release or reorganization against persistent ID and baseline; it is not automatically a new origin. |
| 1–12 | L | Formation history versus evaluated consequence | Natural, designed and co-evolved systems may all have consequential failures; scenario evidence determines criticality. |
| 1–13 | M | Historical mechanism versus confidence/identification | Incomplete history creates epistemic uncertainty; do not turn low confidence into a genesis class. |

<a id="appendix-cross-axis-review--axis-2"></a>

#### Axis 2

**Composition, substrate, and constitutive elements.** [Expanded chapter](#axis-02) · [Facet contracts](#appendix-facet-contracts--axis-2)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 2–3 | H | What realizes the system versus the affected operand or function (3.1/3.2) | An information-organizing software service handles financial commitments; informational substrate does not imply information is the only operand. |
| 2–4 | M | Constituent kinds versus product/service/enterprise/SoS role | Cyber-physical composition may be found in a product or service; prove constituent independence separately for SoS status. |
| 2–5 | M | Biological/material/institutional kind versus level of aggregation | Cellular and organismal terms have scale implications but a living constituent type is not a measurement of spatial extent. |
| 2–6 | M | Constitution versus arrangement of interfaces | The same components can be arranged in star or mesh topology; graph node roles are not automatically constituent kinds. |
| 2–7 | M | Constitutive entity versus external interacting entity | A supplier may be outside a service boundary; exchange with a supplier does not make it a part or hybrid constituent. |
| 2–8 | M | Substrate versus mathematical representation | A digital controller may represent continuous dynamics; physical implementation is not a proof of a continuous-time model. |
| 2–9 | M | Constituent heterogeneity versus structural/interaction complexity | A hybrid device may be decomposable; diverse types do not establish a behavior mechanism or emergence. |
| 2–10 | M | Constituent humans or algorithms versus control/agency/rights | Hardware alone does not establish control, a human constituent does not automatically have permission, and an algorithm need not learn. |
| 2–11 | M | Kinds of current components versus their changing configurations | Replacement may preserve constituent kind while altering baseline; neither fact establishes new referent identity. |
| 2–12 | L | Substrate versus consequence/quality | A software representation can be used in a high-consequence context; criticality depends on scenario, not software as a substance. |
| 2–13 | H | Model as a constitutive information artifact versus model of a referent | A digital twin is computational; its target need not be. Distinguish model ID and modeled-by relation. |

<a id="appendix-cross-axis-review--axis-3"></a>

#### Axis 3

**Function, purpose, and capability.** [Expanded chapter](#axis-03) · [Facet contracts](#appendix-facet-contracts--axis-3)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 3–4 | H | Function/capability and beneficiary versus service or product context | A pump transports fluid; that does not make the pump itself a service. Link delivered capability and role under named boundary. |
| 3–5 | M | Function/operand versus level of description | A whole service and a component may have different contribution verbs; aggregation of outputs needs an explicit mapping. |
| 3–6 | M | What is performed versus which element performs it and interface arrangement | Allocation is many-to-many; same functional requirement may be implemented with alternative architectures. |
| 3–7 | H | Operand of function versus flow crossing selected boundary | Internal matter transformation does not imply open matter exchange; record exchange direction and boundary separately. |
| 3–8 | M | Intended/observed contribution versus mathematical behavior | A controller function does not establish stability; specify output and test the dynamical model of it. |
| 3–9 | M | Function/capability versus contribution emerging from interaction | Collective capability may not be intended or decomposable; compare against named isolated-contribution baseline. |
| 3–10 | H | Control/regulate or coordinate as function versus control mechanism/agency/governance | A target function describes what is needed; feedback loop, permission and implementation require separate claims. |
| 3–11 | M | Purpose and capability versus stage or evolving version | Old purpose can persist while capabilities and realization change; use valid-time and baseline. |
| 3–12 | H | Conditional capability/observed performance versus required quality, value and assurance | A system may deliver a specified output even if unacceptable harm occurs; distinguish measure, criterion, attainment and acceptance. |
| 3–13 | M | Capability claim versus evidence/measurement/model fit | Unmeasured capability is not absence of capability; an observation must be linked to its model or criterion. |

<a id="appendix-cross-axis-review--axis-4"></a>

#### Axis 4

**Engineering context and system-of-interest role.** [Expanded chapter](#axis-04) · [Facet contracts](#appendix-facet-contracts--axis-4)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 4–5 | H | SoS context versus multi-system aggregate (5.1.4) | A large integrated system or interacting ecological collection is not automatically SoS; do not double count an actual SoS claim. |
| 4–6 | H | Engineering role/SoS coordination versus architecture of allocation | A federated architecture might lack operationally independent constituents; SoS coordination needs direct evidence, not topology. |
| 4–7 | M | SoI role and independence versus boundary/exchange/dependence | An independent SoS constituent can be strongly operationally coupled in a mission; role and dependency can differ by boundary. |
| 4–8 | L | Engineering context versus model class | Products, services and enterprises can use hybrid or discrete-event models; selecting a class is not a behavioral model. |
| 4–9 | M | SoS or enterprise arrangement versus collective pattern | Independently managed systems may show simple interaction; emergence does not itself qualify SoS. |
| 4–10 | H | SoS coordination (4.4) versus governance and autonomy (10.3/10.4) | Federated governance and acknowledged SoS are not synonyms; authorization, independence and coordination are distinct. |
| 4–11 | M | Delivery context/role versus lifecycle and persistence | A product may be retired while a service continues; preserve different subjects and baseline histories. |
| 4–12 | M | Stakeholder delivery context versus objectives and consequences | Service role identifies beneficiary, not consequence severity or assurance sufficiency; assess intended use. |
| 4–13 | M | Engineering context versus evidence supporting that label | Lack of constituent independence evidence makes SoS provisional or unassigned, not automatically false or not applicable. |

<a id="appendix-cross-axis-review--axis-5"></a>

#### Axis 5

**Scale, aggregation, and level of resolution.** [Expanded chapter](#axis-05) · [Facet contracts](#appendix-facet-contracts--axis-5)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 5–6 | H | Aggregation/nesting versus topology and modularity (6.1/6.2) | Hierarchical decomposition need not be radial communication; high node count need not mean connected graph. |
| 5–7 | M | Model extent/resolution versus included membership and crossing flows | Changing boundary or resolution can change a cross-boundary ratio without changing the physical system. |
| 5–8 | H | Characteristic process time or horizon versus representation time/regime (8.1/8.4) | Fast processes can be continuous or event-based; sampling discrete does not establish event-driven physical behavior. |
| 5–9 | H | Count, density, nesting versus structural/behavioral complexity | Large regular networks can be decomposable; compare density only for same graph convention; no universal complexity score. |
| 5–10 | M | Geographic distribution versus distribution of control and decision authority | A global service can be centrally authorized; local devices can be cooperative. |
| 5–11 | H | Time horizon and scale (5.3) versus temporal continuity and configuration evolution | Strategic analysis horizon is not lifetime; compare operating interval with configuration changes separately. |
| 5–12 | M | Aggregation versus distribution of risk/benefits | Mean regional outcome may hide isolated failures or unfair burdens; retain affected group and granular measures. |
| 5–13 | M | Resolution and sampling versus inferability and uncertainty | Coarse data may hide mechanisms; poor resolution does not by itself prove structural unobservability. |

<a id="appendix-cross-axis-review--axis-6"></a>

#### Axis 6

**Architecture, topology, and organization.** [Expanded chapter](#axis-06) · [Facet contracts](#appendix-facet-contracts--axis-6)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 6–7 | H | Connectivity/interface integration versus flux, dependence and response | A stable API can be operationally indispensable; a high-capacity path may carry no exchange. Need separate evidence. |
| 6–8 | M | Topology versus modeled trajectory and dynamics | A graph may constrain possible interactions but does not specify flow laws, inputs, delays or stability. |
| 6–9 | H | Structural network property versus complexity mechanism | Density and topology are observables; high density need not produce emergent behavior. Reuse one measured graph statistic. |
| 6–10 | H | Functional/decision allocation versus mechanism, task autonomy and governance | Distributed execution is consistent with central authority, and federated organization may use a common controller. |
| 6–11 | M | Decomposition/architecture versus change event or lifecycle | A modular design supports potential replacement; an actual release or rearchitecture requires versioned history. |
| 6–12 | M | Redundant topology versus reliability, resilience and assurance | Duplicated modules sharing one supply may fail together; evaluate success logic and dependencies. |
| 6–13 | M | Network representation versus knowledge of graph and model inference | Missing recorded link is unknown, not confirmed absence unless completeness explicitly justified. |

<a id="appendix-cross-axis-review--axis-7"></a>

#### Axis 7

**Boundary, openness, and environmental coupling.** [Expanded chapter](#axis-07) · [Facet contracts](#appendix-facet-contracts--axis-7)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 7–8 | H | Feedback coupling (7.3.3) versus dynamical regime/model (8.4) | A feedback loop may stabilize, oscillate or amplify; strength and sign are not a stability guarantee. |
| 7–9 | M | Interaction/perturbation dependence versus macro-pattern/adaptation | Coupling can support collective behavior, but a mechanism and macro-observable need evidence. |
| 7–10 | H | Boundary openness/coupling versus open/closed-loop control | A material-closed system can have feedback control; a boundary-open process may use an open-loop action. |
| 7–11 | H | Boundary membership stability (7.4) versus configuration evolution and identity (11.2/11.4) | A persistent service can change membership; a reconfigurable interface may remain unchanged over the observed interval. |
| 7–12 | M | Exposure and dependence versus consequence and failure outcome | Crossing flow or dependency is not proof of harm; trace alternatives and scenario-conditioned consequences. |
| 7–13 | M | Actual exchange or causal influence versus observability/evidence | Undetected leakage is not zero exchange; state a measurement threshold and uncertainty. |

<a id="appendix-cross-axis-review--axis-8"></a>

#### Axis 8

**Dynamics and mathematical behavior.** [Expanded chapter](#axis-08) · [Facet contracts](#appendix-facet-contracts--axis-8)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 8–9 | H | Formal behavior regimes versus structural/behavioral complexity, emergence and adaptation | Chaotic dynamics need not be high-component or adaptive; a deterministic agent model may still produce collective patterns. |
| 8–10 | H | Mathematical response versus control structure and agency | A closed loop can be unstable; a stable open-loop plant does not show feedback. Test mechanisms and trajectories separately. |
| 8–11 | H | State evolution under rules versus configuration or rule evolution | Changing inventory is not automatically lifecycle change. Time-varying parameters can be modeled in Axis 8 while their origin/change process belongs to 11. |
| 8–12 | M | Dynamical behavior versus acceptable system quality or risk | Local stability may fail an operational requirement; transient excursions and exposure require separate evaluation. |
| 8–13 | H | Predictive/model treatment (8.3) versus uncertainty origin and inferability (13.1–13.4) | A deterministic model may have unknown parameters; a stochastic model may be identifiable. Distinguish representation from knowledge. |

<a id="appendix-cross-axis-review--axis-9"></a>

#### Axis 9

**Complexity, emergence, and adaptation.** [Expanded chapter](#axis-09) · [Facet contracts](#appendix-facet-contracts--axis-9)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 9–10 | H | Adaptation and collective mechanism versus agency and policy update at decision unit | A population can evolve by selection without deliberative agents; a learning agent may adapt within fixed authority. |
| 9–11 | H | Adaptation/self-organization and emergence versus temporal configuration change/organization | Ordinary aging or replacement is not learning; feedback or selection may alter configuration and warrant both qualified claims. |
| 9–12 | M | Interaction complexity or near-threshold behavior versus criticality/quality | Mathematical critical transitions and mission criticality are different uses of critical; consequences need separate evidence. |
| 9–13 | H | Complexity mechanism versus analytical difficulty/knowledge limits | Poor data can impair prediction of simple dynamics; unpredictable observations alone do not demonstrate emergence or chaos. |

<a id="appendix-cross-axis-review--axis-10"></a>

#### Axis 10

**Control, agency, autonomy, and governance.** [Expanded chapter](#axis-10) · [Facet contracts](#appendix-facet-contracts--axis-10)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 10–11 | M | Decision rights/control policy versus authority or configuration changes over time | A policy iteration changes rules, not necessarily ownership or referent identity; model the change record. |
| 10–12 | M | Authorization/accountability versus evaluation and acceptance | Permission to act does not prove safety or competence. Identify responsible reviewer and criteria. |
| 10–13 | H | Control/agency/autonomy versus observability and controllability/knowledge | Observability does not establish controllability, and automated operation does not guarantee knowable or safe states. |

<a id="appendix-cross-axis-review--axis-11"></a>

#### Axis 11

**Evolution, change, and lifecycle.** [Expanded chapter](#axis-11) · [Facet contracts](#appendix-facet-contracts--axis-11)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 11–12 | M | Lifecycle/aging/change versus long-horizon consequences and sustained assurance | Age alone does not fix hazard; reassess assurance when baseline or use changes. |
| 11–13 | M | Referent history versus model version/evidence maturity | Recalibration can change knowledge without changing system configuration; retain both IDs and valid/record/model times. |

<a id="appendix-cross-axis-review--axis-12"></a>

#### Axis 12

**Criticality, value, assurance, and consequences.** [Expanded chapter](#axis-12) · [Facet contracts](#appendix-facet-contracts--axis-12)

| Pair | Priority | Distinct claims | Boundary rule or counterexample |
|---|---|---|---|
| 12–13 | H | System claim assurance/quality needs versus model suitability, calibration, validation and uncertainty | A validated predictive model supports only its scoped use, not automatic system safety; monitoring one does not establish continual assurance of the other. |

<a id="appendix-cross-axis-review--axis-13"></a>

#### Axis 13

**Observability, modelability, identifiability, and uncertainty.** [Expanded chapter](#axis-13) · [Facet contracts](#appendix-facet-contracts--axis-13)

Axis 13 comparisons occur in the rows above; it is paired with each of Axes 1–12.


<a id="appendix-cross-axis-review--high-priority-reconciliation-rules"></a>

#### High-priority reconciliation rules

These are operational reading rules for the current vocabulary; their examples are worked further in the [consistency tests](#appendix-consistency-tests).

| Rule | Preserve this boundary | Practical resolution |
|---|---|---|
| R5-01 | Axis 1 genesis, Axis 9 collective/adaptive mechanisms, Axis 11 later change | Use formation episode, mechanism and subsequent baseline/history as different claim subjects. |
| R5-02 | Axis 2 constitution, Axis 3 operand, Axis 13 representation | Name constituent/implementation/referent; name function and its operand separately; a model does not inherit its referent's kind. |
| R5-03 | Axis 4 engineering SoS, Axis 5 scale, Axis 6 allocation, Axis 10 governance | Require operational and managerial independence for 4.4 claims; treat aggregation, federation, decision rights and coordination mode as separately qualified evidence. |
| R5-04 | Axis 5 count/scale, Axis 6 graph topology, Axis 9 complexity | Record counts, graph convention and measured diagnostics once; reuse the record rather than count it twice. Supply mechanism evidence for behavior. |
| R5-05 | Axis 6 interface arrangement and Axis 7 exchange/coupling | Differentiate designed connection, contract, exchange, response and dependence. Coupling strength/feedback/asymmetry are separate. |
| R5-06 | Axis 7 boundary closure, Axis 8 formal dynamics, Axis 10 feedback control | Openness concerns a crossing operand; closed-loop concerns action from feedback; stability concerns trajectory/equilibrium under stated model. |
| R5-07 | Axis 5 characteristic time, Axis 8 state/regime, Axis 11 lifecycle and configuration | State change need not alter governing configuration; time step, response duration, analysis horizon and persistence are separate. |
| R5-08 | Axis 8 deterministic/stochastic strategy, Axis 9 emergence, Axis 13 uncertainty | Specify representation; distinguish inferred behavior and its mechanism from uncertainty source, identifiability and confidence. |
| R5-09 | Axis 10 control, agency, autonomy, governance and Axis 13 knowledge | State sensing/control ability, permission, actual decision and ownership separately; observability is not controllability. |
| R5-10 | Axis 3 capability/performance, Axis 12 consequence/quality/assurance, Axis 13 model evidence | Record function, conditions, metric, normative criterion and observed result as separate claims. Model validation cannot automatically transfer to system acceptance. |
| R5-11 | Axis 7 changing boundary, Axis 11 identity, Axis 13 model/evidence revisions | Scope and record identity continuity, version, valid time, record time and scenario time. Reclassification may reflect changed evidence rather than changed referent. |
| R5-12 | Applicability, truth, modalities and evidence across all axes | Do not equate absence, explicit negation, not applicable, unknown, unassessed, contested, requirement, and actual evidence. Keep them separate in the assertion contract. |

<a id="appendix-cross-axis-review--scope-collisions-versus-real-contradictions"></a>

#### Scope collisions versus real contradictions

A test for comparison should match the intended proposition before looking for conflict: same subject and relation target, same criterion and vocabulary version, same boundary, operand, task or model variables, same scenario/mode, and compatible effective times/configuration. Then distinguish the proposition's polarity from its modality and review status. “A material-closed tank receives energy” is compatible; “the same water flow is above and below the same non-overlapping threshold in the same measured interval” is a candidate empirical conflict. “The system shall deliver at least 8 units/hour” and “the observed delivery was 6” are not logical contradiction between identical propositions; they express a potential requirement nonconformance if the baseline and conditions match.

A contradiction flag is not a decision about which evidence is true. Preserve both source records, check ambiguity and measurement error, and refer unresolved disagreement to the accountable reviewer. Reject only unsupported entailments or invalid record structure, not an independent well-supported claim. Use the [facet contracts](#appendix-facet-contracts) for local comparisons rather than imposing exactly-one on the entire taxonomy.

<a id="appendix-compound-descriptors"></a>

### Compound descriptors and scope


Many descriptors group related properties that are not logically interchangeable. Use the code as a navigation label and qualify the actual assertion with its subject, condition, scale, evidence and criterion. Do not assign unlisted meanings or treat code siblings as exhaustive alternatives.

<a id="appendix-compound-descriptors--distinguishing-compound-labels"></a>

#### Distinguishing compound labels

| Codes | Distinctions | How to record the claim |
|---|---|---|
| 1.1.2 | Biological development and evolutionary selection occur at potentially different units and times. Separate mechanism qualifiers rather than implying one process. | identify developmental episode, population/generation or both. |
| 1.3.1–1.3.3; 11.3.4 | Mixed genesis and reciprocal co-evolution are not equivalent; distinguish human modification, emergence during evolution, and reciprocal changes. | Keep historical and configuration-change claims separate, with evidence of reciprocal mechanisms for co-evolution. |
| 2.1–2.5 | Predominance, substrate, kind, domain and realization are not one scale. Use constituent-kind tags and separate realization and predominance criteria rather than forcing exclusive branches. | Record viewpoint and selected measure; do not sum overlapping shares as disjoint percentages. |
| 2.2.1–2.2.3; 5.1 | Biological types, molecular/organism/ecological organization and spatial scale partly overlap; distinguish biological mechanism from level. | separately specify structural level, scope and extent. |
| 2.3.1–2.3.3 | Abstract formal object, information artifact and executing computational system are distinct referents. Model/implementation are relationships, not kinds inherited across referents. | Name referent and implementation/model IDs; assign substrate only to actual target. |
| 3.3.1–3.3.4 | Intended/de facto attribution, number of purposes, conflict and explicit nonassignment are separate dimensions. | Record purpose claims per actor; 3.3.4 denotes deliberate analytical nonassignment, not lack of evidence or global absence. |
| 4.1.1; 4.1.2–4.1.3 | Standalone versus embedded is relative placement; software intensity and platform integration describe different features. | Keep context tags; state embedding relation, relevant software role and product baseline. |
| 4.2.1–4.2.3 | Delivery pattern (transactional/continuous) and human intensity can vary independently. | Multi-label by service and delivery process; quantify or justify human intensity. |
| 4.4; 6.3.4; 10.4.3–10.4.5 | SoS coordination modes, federation and decision rights have related but non-equivalent criteria. | Assess operational and managerial independence; separately describe arrangement, authority and coordination modes. |
| 4.5.4 | “Not applicable/not yet assigned” conflates applicability judgment and completion/knowledge status. Represent the meanings separately in assertion metadata. | Use the code as a navigation/status bridge only; record the actual status dimensions. Never infer a kind of system. |
| 5.1.4; 4.4 | Multi-system aggregate/ecosystem at a structural level is broader than engineering SoS. Structural aggregation does not establish a specific engineering SoS arrangement. | No implication from 5.1.4 to 4.4. Link the SoS assertion and reuse evidence if both apply. |
| 5.2.1–5.2.3; 5.3.1–5.3.3 | Relative spatial groupings and time horizons mix descriptive bands with study context. Use dimensional measures and reference scales. | No universal numeric boundaries; identify quantity/unit, threshold if local, process vs study horizon. |
| 5.4.1–5.4.3; 9.1.1–9.1.4 | Count, density, variety and nesting are not the same metric. Density is mentioned in the facet title but has no discrete leaf. | Store raw measures, graph convention and levels; use 9.1 descriptors for analysis of structural complexity rather than a second independent score. |
| 6.1.2–6.1.4; 6.2.2/6.2.4 | Modularity, layering and nesting are independent; a star is a special tree in a graph-theoretic convention. | Keep multiple compatible topology tags only under defined graph and semantics; avoid treating them as mutually exclusive. |
| 6.3.1–6.3.4; 10.4 | Centralization, decentralization, distributed implementation and federation describe domain-specific allocation and coordination. | Always name the domain/decision; governance records give actual rights. No universal centralization score. |
| 6.4.1–6.4.2; 7.3.1–7.3.2 | Interface integration versus realized perturbation dependence are distinct; qualifiers needed for dimensions such as timing, change and failure. | 6.4 describes interface design, 7.3 observed or modeled response. Do not infer one from the other. |
| 6.4.3–6.4.4 | Service contracts and event-driven interaction can coexist and neither alone establishes semantic interoperability. | Record contract, event mechanism and tested interchange independently. |
| 7.2.1–7.2.4 | Openness and closure are quantity/time-relative; selectivity is a boundary policy/manifestation, isolation needs multiple named quantities. | Use operand, direction, threshold/time and evidence; selective/open/closed descriptions may coexist across operands. |
| 7.3.1–7.3.4 | Coupling strength, feedback structure and directional asymmetry are independent relational properties. | Define target variable, perturbation and direction; retain different relation properties in one linked analysis. |
| 7.4.1–7.4.3; 11.4 | Observed stability, reconfiguration potential and negotiated policy are different; identity can persist despite changes. | Record observed membership, allowed transitions and actual boundary policy separately. |
| 8.1.1–8.1.5 | Static/equilibrium and modeled time convention are not same question; discrete-time and discrete-event differ, hybrid combines formalisms. | Distinguish modeled evolution, equilibrium assumptions and update/event timing. |
| 8.2.1–8.2.3 | Linear, affine, approximation quality and piecewise organization are distinct. | Name state/input/output map, local or global claim, operating range and approximation error. |
| 8.3.1–8.3.4; 13.4 | Deterministic/stochastic/set-valued representation versus strategic/adversarial decision setting and actual source of uncertainty. | Treat agency/strategy as qualified model assumption and uncertainty source separately; not mutually exclusive values. |
| 8.4.1–8.4.5 | Stability, trajectory pattern, transients, chaos, switching and stationarity are different notions. Most urgent splits: 8.4.3 unstable/transient and 8.4.5 switching/nonstationary. | Scope stability to target and perturbation; record a transient without asserting instability; record switching without asserting statistical nonstationarity. |
| 8.5.1–8.5.2 | State sufficiency (Markov property) and physical delays/history are model-relative, not absolute opposites. | Retain chosen state and conditional information; an augmented state can encode relevant history. |
| 9.1.1–9.1.4 | Count, diversity, density, coupling and cross-scale interaction jointly called structural complexity. | Keep distinct measures/thresholds rather than collapsing to scalar score; see SR-13. |
| 9.2.1–9.2.4 | Regularity, decomposition difficulty, emergence and proximity to a critical transition are not a single ranking. | State analytical difficulty and mechanism, use transition evidence; no simple-to-chaotic ladder. |
| 9.3.3–9.3.4; 10.2.3; 11.2.4 | Learning, adaptation, selection and self-organization differ in unit and mechanism. | Identify policy/parameter/population/structure and update process; cross-reference but do not double count same mechanism. |
| 9.4.1–9.4.4 | Aggregation, synergy, anticipation/intent and emergent patterns require separate tests. Unexpected is observer-relative; unintended is actor-relative. | State baseline for synergy, who expected/intended what, and mechanism for pattern. |
| 10.2.1–10.2.4 | Passive mechanism vs reactive agency; individual decision mechanism vs multi-agent interaction. | Identify actor (if one exists), action-selection rule, population and interaction. Do not create an agent merely from a physical response. |
| 10.3.1–10.3.5 | Human involvement, bounded executable competence, permitted operations, intervention and authority are separate dimensions. “Unrestricted” is not a validated universal end state. | Task/domain, mode, competence, permission, fallback and supervision required; 10.3.5 remains a qualified proposed claim. |
| 10.4.1–10.4.5 | Ownership/title vs decision authority; single vs multiple decision centers; actual practice vs legitimacy; polycentric need not be disputed. | Separate rights, actors, context and conflict assertions. Do not infer ownership from regulation. |
| 11.1.1–11.1.5 | Lifecycle activity families can overlap; no universal linear process or single label for all constituent activities. | State baseline and actual/planned activity, process scheme and interval; permit coexistence. |
| 11.2.1–11.2.5; 11.3.1–11.3.4 | Rate/magnitude, structural change, degradation, selection, change management and reciprocal co-evolution are different features. | Name change event, affected variables, actor/process, time and causal mechanism. |
| 11.4.1–11.4.3 | Duration and identity continuity/reconstitution are separate. | Declare identity criterion and observation horizon. A new baseline need not be new referent. |
| 12.1.4–12.1.5 | Environment, society, finances and reputation need separate consequence dimensions when affected parties or measures differ. | Record scenario and consequence separately; preserve aggregate labels for navigation. |
| 12.2.1–12.2.5 | Reliability vs availability, maintainability vs supportability, resilience vs recoverability, safety vs security vs privacy, sustainability vs equity vs welfare: compound qualities neither entail each other nor share one metric. | explicitly name quality(s), requirement and observed metric as separate claims. |
| 12.3.1–12.3.4; 13.5 | Evidence formality, requirement verification, argument structure, monitoring, and evidence achieved versus requested are different. | Identify subject and modality; record verification result, scoped assurance argument and monitoring individually. |
| 12.4.1–12.4.4 | Number of model objectives, stakeholder agreement/dispute, distribution of impact and time horizon are separate. | Single dominant objective can coexist with disagreement and distributional effects; preserve stakeholder claims and constraints. |
| 13.1.1–13.1.4 | Direct access vs state reconstructibility, partial access and precision are distinct. Structural observability needs model/sensor design; non-measurement alone is insufficient. | Name target state or combination, measurement path, structural criterion and practical estimation evidence. |
| 13.2.1–13.2.4 | Structural uniqueness (global/local), practical precision, causal identifiability/confounding, and intervention requirements are not alternative grades of one parameter. “Weakly/practically identifiable” needs explicit practical result. | Record estimand, criterion, experiment and uncertainty; do not translate weak practical information into structural non-identifiability. |
| 13.3.1–13.3.4 | Model form, model availability and adequacy for a particular use are distinct (one referent can have several useful model types). | Record model-referent links, scope and validity limitations. |
| 13.4.1–13.4.4 | Source of uncertainty differs from representation; model structural uncertainty needs explicit qualification, not silent substitution with parameter uncertainty. | Use epistemic source qualifier plus model-form alternative/scenario if relevant; strategic and aleatory sources may coexist. |
| 13.5.1–13.5.4 | Conceptual hypothesis, calibration, scoped validation, ongoing monitoring and updates do not form an unconditional maturity ladder. | Distinguish observed practice from proposed process, validation of a specified version/use from monitoring or updating. |

<a id="appendix-compound-descriptors--related-dimensions-and-measurements"></a>

#### Related dimensions and measurements

| Gap | Related section | Classification guidance |
|---|---|---|
| Capability has no dedicated standalone Level 2 value set despite Axis 3 title | Axis 3 mathematical capability, Section 19.5 capability claim, Axis 12 objectives | Use conditional verb–operand capability claim, metric, domain, evidence; consider a dedicated facet only if repeated classification tasks require its own descriptor set. |
| Resolution and density named, but not fully enumerated | Axis 5 scale, Axis 9 structural diagnostics | Record units, counts, density and aggregation mappings as measured properties. Avoid coarse forced ordinal labels. |
| Controllability/reachability vs operational autonomy | Axis 10 control, Axis 13 knowledge, Section 20 | Treat reachability of states as a model-specific analytical claim with inputs, constraints and horizon; do not infer it from observability or authority. |
| Model-form uncertainty | Axis 13 epistemic uncertainty, Section 20 | Distinguish alternative model structures/approximations from unknown parameter values and scenario uncertainty. Preserve source and representation. |
| Consequence severity and acceptance | Axis 12 consequence domain/quality, Section 19 hazard assessment | Keep consequence domain labels, report magnitude, thresholds and affected groups separately; do not assign a universal severity ladder. |
| Information semantics, interoperability, rights and responsibility | Axes 2, 6, 7, 10 and relation vocabulary | Use the typed interfaces, semantic contract and rights assertions. Review specialized extensions if these are recurring blocked queries. |

<a id="appendix-consistency-tests"></a>

### Cross-axis consistency tests


<a id="appendix-consistency-tests--purpose-and-method"></a>

#### Purpose and method

The following deliberately small hypothetical examples test whether the expanded vocabulary and ontology support the intended distinctions. Treat the given facts as true *only within the example*: these are not empirical descriptions of deployed systems and do not establish scientific or safety conclusions. Each case identifies one or more allowable scoped assertions, an inference that should fail or remain undetermined, and a reason. They are **editorial acceptance examples**, not an implemented reasoner, proof of empirical independence or inter-rater test.

For a real classification record, use the [shared assertion contract (Section 2.4)](#chapter-02--24-shared-assertion-contract). The same numerical code can occur in multiple qualified records with different subjects, boundaries, data, regimes or times. A code is a vocabulary reference, not a statement of fact without those qualifications.

<a id="appendix-consistency-tests--worked-profile-one-referent-thirteen-questions"></a>

#### Worked profile: one referent, thirteen questions

**Stipulated system S-TANK:** a fictional laboratory water circulation bench comprising a pump, tank, pipes, level sensor, sampled controller and rigid containing tray. A documented engineering design was assembled as baseline v1. The pump circulates water; externally supplied electric power drives the loop. For a one-hour normal laboratory trial, no measured water enters or leaves (unmeasured losses remain possible within a stated tolerance). A supervisory operator enables tests and can stop them; a controller adjusts pump operation against a target level every second. It uses fixed parameters and an identified feedback circuit. The bench has a small declared physical extent, multiple replaceable modules with specified connectors, and relatively few parts at module resolution. The measured level varies through time but v1 remains unchanged. It is used for a low-consequence conceptual test with no operational deployment. An equation-based model estimates a hidden flow rate; the level sensor directly measures level within its stated precision, but model parameters have not yet been independently identified or validated.

**Scope:** S-TANK hardware and embedded controller, normal one-hour trial, baseline v1; electrical source and operator are external interacting entities, not structural parts. Inquiry: compare modeled and measured level response; this is not commercial product certification or an unattended deployment claim. All classifications below inherit that context. No assumption is made about any unmentioned property.

| Axis | Candidate assertion (code) | Why this fits the stipulated facts; limits |
|---|---|---|
| 1 | 1.2.1 Engineered artifact | Designed and assembled per an identified specification; no inference of predictable behavior. |
| 2 | 2.5.1 Cyber-physical | Sensor, digital controller and physical fluid process are constitutively coupled. Operator remains external in this boundary; do not automatically tag sociotechnical composition on the basis of presence. |
| 3 | 3.1.2 Transport/distribute; 3.1.5 Control/regulate; 3.2.1 Matter/material | The circulation path transports water, the controller regulates level. Associate the operand with each function; additional information-processing claims require their own function records. |
| 4 | 4.1.1 Standalone/embedded product | If studying the bench as a designed standalone artifact. This does not make it a commercial product or SoS. If no product-context inquiry is intended, retain context as unassigned rather than force this label. |
| 5 | 5.2.1 Micro/local; 5.4.1 Few components/agents | Local at laboratory reference scale; count threshold only meaningful under module-level convention. Record actual dimensions and count in a real study. |
| 6 | 6.1.2 Modular | Replaceable modules/contract evidence given specifically for defined replacements; no claim of operational independence. |
| 7 | 7.2.1 Open (electric energy, inlet, one hour); 7.2.2 Closed with respect to specified flow (water, approximately within measurement tolerance) | Different operands. This is not isolation and no exact zero leakage is asserted. |
| 8 | 8.1.5 Hybrid (model describing continuously evolving water state with sampled controller updates) | Only if that hybrid representation is explicitly selected, not from a digital device alone. No stability or stochastic label follows. |
| 9 | 9.3.1 Nonadaptive (controller parameters in trial) | Fixed parameters under the stated baseline and interval; no claim that unexamined mechanisms cannot adapt. |
| 10 | 10.1.3 Closed-loop/feedback; 10.3.4 Bounded autonomous (control task within enabled test domain) | Target, sensing and corrective action shown; specify operator enable/stop and operating bounds. The feedback loop is not proof of full autonomy or competent/safe performance. |
| 11 | 11.1.4 Operation/support; 11.2.1 Stable/slow-changing (configuration v1 in trial) | Operation during trial; fixed configuration differs from changing water level. |
| 12 | 12.3.1 Low-formality evidence (required for stipulated limited-consequence conceptual test) | Modality required/proposed, not evidence of verified requirements or safe deployment. Any actual physical hazard needs its own assessment. |
| 13 | 13.1.1 Directly measurable (level); 13.3.1 Mechanistic/formal modelable (selected level-response model); 13.5.1 Conceptual hypothesis (unvalidated model) | Flow estimate is an inference; do not assign structural observability or identifiability without appropriate criteria. No validation result is stipulated. |

If a second inquiry examines **the laboratory service including the operator**, the broader service view can include the operator, approval workflow and equipment; 2.5.2 sociotechnical and 4.2.3 human-intensive service may be appropriate only if the expanded boundary and operation substantiate them. The same bench is a supporting entity within that service. Do not overwrite the bench's previous composition or identity. If a new sensor is added solely to a *hypothetical model*, its observability may change in the model without any change in the deployed bench; a physically added sensor instead creates a new baseline and supports a new measurement configuration. These are different claims, not conflicting descriptions of one unchanged condition.

<a id="appendix-consistency-tests--targeted-test-cases"></a>

#### Targeted test cases

<a id="appendix-consistency-tests--ct-01--origin-substrate-and-emergence"></a>

##### CT-01 — Origin, substrate and emergence

**Given:** A deliberately designed fleet of delivery robots uses fixed local routing rules. Traffic clumping emerges from their interactions during a trial; policy parameters do not change. The equipment and code remain as designed.

**Accept:** 1.2.1 for formation; 2.5.1 for interacting computational and physical elements; 9.4.4 for a documented pattern with mechanism evidence; 9.3.1 scoped to fixed routing policies.

**Reject as an entailment:** 1.1.3 for origin of the fleet merely because traffic clumps emerge. Do not infer 9.3.3 learning from agents changing their actions under fixed rules. A pattern could support an emergence claim even though no agent learns.

<a id="appendix-consistency-tests--ct-02--system-of-systems-and-independently-governed-constituents"></a>

##### CT-02 — System-of-systems and independently governed constituents

**Given:** An integrated aircraft has many tightly coordinated subsystems, none with separate managerial authority. In a different fictional regional network, three agencies each operate useful local services outside the joint mission, manage their own budgets and lifecycle, and voluntarily agree on common dispatch coordination without centralized direction. Record these as separate referents.

**Accept:** 5.1.3 for integrated aircraft; 5.1.4 for the higher-level agency arrangement; 4.4.3 for the independently justified collaborative SoS; 10.4.4 for voluntary governance where applicable.

**Reject as an entailment:** 4.4.x from part count, scale, layered structure or geographical distribution. Nor does collaborative necessarily mean virtual, federated architecture or lack of formal rules. The same SoS evidence can support its aggregation record without creating two independent votes for SoS status.

<a id="appendix-consistency-tests--ct-03--designed-architecture-versus-actual-coupling"></a>

##### CT-03 — Designed architecture versus actual coupling

**Given:** A message-based dispatch service provides an alternative component through a stable contract (clients can replace a provider at a planned interface). A particular deployment has no live alternative and depends on the service for operation; an interruption halts requests immediately.

**Accept:** 6.4.2 for change/substitution at the defined interface; 7.3.2 for service-outage dependence of current clients in the specified mission. A directed dependency and measured response substantiate the latter.

**Reject as an entailment:** Loose integration therefore weak operational dependence (7.3.1). A connection, interface and dependency are separate relations. Do not infer a hazard outcome solely from the dependency without alternatives, scenario and affected stakeholder.

<a id="appendix-consistency-tests--ct-04--boundary-closure-versus-feedback"></a>

##### CT-04 — Boundary closure versus feedback

**Given:** A fixed tank is sealed with respect to matter exchange to a specified threshold during a test. It exchanges heat and electrical energy; its heater uses measured temperature to adjust power.

**Accept:** 7.2.2 for matter during test; 7.2.1 for energy; 10.1.3 for feedback on temperature; 7.3.3 if the investigated coupling loop crosses the declared boundary.

**Reject as an entailment:** 7.2.3 approximately isolated for all quantities or 10.1.2 open-loop because energy crosses the boundary. Closure, isolation and loop structure are different questions. A below-detection reading does not prove exact zero flow.

<a id="appendix-consistency-tests--ct-05--aggregation-density-and-behavior"></a>

##### CT-05 — Aggregation, density and behavior

**Given:** Two loop-free directed graphs each have four nodes and six edges; they differ in arrangements (one is a bidirectional path through all four nodes; the other connects each ordered pair among three nodes and isolates the fourth). The density by the stated convention is 6/12=0.5 for both. No dynamics are supplied.

**Accept:** 5.4 count and measured density property, 6.2 topology only for documented graph layers; 9.1 structural descriptors only relative to declared comparison criteria.

**Reject as an entailment:** Same density therefore same topology, connectivity, complexity or resilience. A numeric diagnostic is not a score for all facets. No 9.2 behavioral label follows from the graph property alone.

<a id="appendix-consistency-tests--ct-06--determinism-does-not-entail-certainty"></a>

##### CT-06 — Determinism does not entail certainty

**Given:** A deterministic equation predicts a response given a parameter and initial state. The parameter is unknown and measurement noise makes several values plausible; no distribution for the physical process is postulated.

**Accept:** 8.3.1 for the equation-based representation; 13.4.2 for knowledge-limited parameter uncertainty; 13.2.2 only if evidence establishes weak practical precision for the stated identifiable distinction.

**Reject as an entailment:** Deterministic model therefore exact prediction, or parameter uncertainty therefore stochastic *process*. If a probabilistic estimate of the parameter is introduced, say what randomness represents. 13.2.3 structural non-identifiability requires a separate criterion.

<a id="appendix-consistency-tests--ct-07--stable-dynamics-transients-and-configuration"></a>

##### CT-07 — Stable dynamics, transients and configuration

**Given:** A simple modeled response obeys x(t)=x(0) exp(-t) in scaled time; after an initial deviation it decays toward equilibrium. No configuration changes occur during the test.

**Accept:** 8.4.1 scoped to the stated model and equilibrium; the transient component of 8.4.3 may describe the nonsteady response if explicitly qualified; 11.2.1 configuration stable over the interval.

**Reject as an entailment:** A transient proves instability; a changing state proves a changing configuration; a stable linearized model proves actual global safety. The stability claim is about the modeled system in its defined regime.

<a id="appendix-consistency-tests--ct-08--state-observation-and-parameter-identification"></a>

##### CT-08 — State observation and parameter identification

**Given:** A device measures position directly within resolution at known times. A motion model can infer velocity over the available interval. It constrains acceleration to force divided by mass; both force and mass are unknown, and experiments do not vary or measure either independently.

**Accept:** 13.1.1 for position; 13.1.2 for inferred velocity under stated assumptions; 13.2.3 for the unidentifiable force–mass pair under this idealized evidence model. An observed state and a parameter or causal estimand have different targets.

**Reject as an entailment:** State observability establishes unique mass/force identification, causal validation or controllability. A new sufficiently informative experiment could change the identification status without changing the referent itself.

<a id="appendix-consistency-tests--ct-09--automation-authority-and-domain"></a>

##### CT-09 — Automation, authority and domain

**Given:** A robotic inspection service has automatic navigation inside a marked zone, a supervisor who authorizes each inspection and can intervene, and a centrally held operating policy. Route execution is distributed across local processors.

**Accept:** 6.3.3 for computation; 6.3.1 or 10.4.1 for the actually centralized decision domain; 10.3.2 for task approval and 10.3.4 for bounded route execution, with different task qualifiers. Record supervision separately when demonstrated.

**Reject as an entailment:** Distributed computing therefore federated governance; automatic navigation therefore unrestricted autonomy; permission therefore competent or safe execution. Do not treat different task modes as a contradiction.

<a id="appendix-consistency-tests--ct-10--identity-versus-membership-valid-time-versus-record-time"></a>

##### CT-10 — Identity versus membership, valid time versus record time

**Given:** A service is defined by continuity of its contractual mission. One server is installed as a strict structural part of assembly A during interval I1 and moves to assembly B during disjoint interval I2. A record of the move is entered later. The service retains its persistent identifier.

**Accept:** 11.4.2 under stipulated continuity rule; 7.4.2 if the boundary permits this reconfiguration and membership changes within relevant scope; two interval-qualified structural part assertions. Track accepted configuration change separately from data-entry time.

**Reject as an entailment:** Different baseline means new referent, or both historical server placements must be current. Do not chain part-of assertions over non-overlapping times. Valid time is not record time.

<a id="appendix-consistency-tests--ct-11--reliability-redundancy-and-criticality"></a>

##### CT-11 — Reliability, redundancy and criticality

**Given:** Two components are claimed to be alternate paths; both rely on the same supply. A safety-related mission requires continued service. Evidence of component survival exists but shared supply failure has not been analyzed.

**Accept:** Separate 12.1.1 safety-critical assessment scoped to identified consequences (if those are established) and 12.2.1 reliability/availability objective. Record common dependency, shared failure exposure and uncertainty; analyze actual success logic.

**Reject as an entailment:** Redundancy alone proves independent parallel reliability or acceptable safety; verified component tests demonstrate system-level validation. Common-cause evidence is missing; residual claim remains unresolved.

<a id="appendix-consistency-tests--ct-12--validation-of-a-model-versus-assurance-of-service"></a>

##### CT-12 — Validation of a model versus assurance of service

**Given:** A demand forecast model is calibrated on one dataset, evaluated against a stipulated independent dataset for one-week nominal demand, and accepted for that forecast use. The service uses a separate control system and faces unassessed rare failures.

**Accept:** 13.5.2 on calibration data and 13.5.3 for the model's specified one-week nominal forecast use; 12.3.3 may express a required assurance argument for a distinct consequential service claim. Record which model result is supporting evidence.

**Reject as an entailment:** Forecast validation proves safety, legal compliance, requirement verification or adequate rare-failure evidence for the whole service. A model update can invalidate prior evidence for the new version; monitoring alone does not revalidate.

<a id="appendix-consistency-tests--ct-13--status-and-competing-viewpoints"></a>

##### CT-13 — Status and competing viewpoints

**Given:** A natural watershed is studied solely for hydrological flow, with no engineering-context relevance under that inquiry. Later, an analyst describes a planned management service but lacks sufficient independence evidence for an SoS claim. Two stakeholders offer incompatible interpretations of authority during the same period.

**Accept:** Axis 4 applicability not applicable in the first view; in the second, applicable but value undetermined for SoS. If using 4.5.4 as legacy label, retain the distinct status fields. Preserve conflicting claims with sources and contest/review status; use a common question and interval for comparison.

**Reject as an entailment:** Missing SoS code means “not a SoS”; not applicable means “false”; selecting one stakeholder's assertion with no justification resolves conflict. A positive claim and its explicit negation in compatible scope need adjudication, not silent overwrite.

<a id="appendix-consistency-tests--ct-14--strategic-behavior-uncertainty-and-adaptive-change"></a>

##### CT-14 — Strategic behavior, uncertainty and adaptive change

**Given:** Two organizations choose from fixed known sets of actions in response to each other's current choices. A model treats their actions deterministically given known rules, while analysts lack credible forecasts of future preferences. No learning mechanism is specified.

**Accept:** 8.3.4 strategic model and 8.3.1 deterministic rule if the model warrants both; 10.2.4 multi-agent decision setting; 13.4.4 strategic/reflexive uncertainty if the responses matter, and 13.4.2 for missing preference information.

**Reject as an entailment:** All strategic uncertainty is random fluctuation; any multi-agent system learns (9.3.3); multiple actors automatically create federated governance (10.4.3). Record the game/model, objectives, information assumptions and evidence.

<a id="appendix-consistency-tests--ct-15--model-and-referent-as-different-systems"></a>

##### CT-15 — Model and referent as different systems

**Given:** A simulation of a forest is implemented as digital software on a server. It uses a deterministic aggregate model and is unvalidated for predicting individual trees. The forest's living populations and ecological relations are documented separately.

**Accept:** 2.3.1 for executing simulator and 2.2.3 for documented multi-species forest; a model–referent relation with intended use, resolution and validity limits; 8.3.1 for simulation representation, 13.3.4 for the inadequacy of that model for the tree-level use only if assessed.

**Reject as an entailment:** The forest is a digital/software-executed system because its model runs in software; model precision or code execution verifies forest behavior. The simulator itself may be an independently scoped system.

<a id="appendix-consistency-tests--how-to-use-these-as-regression-checks"></a>

#### How to use these as regression checks

When a description, code split or proposed inference rule is revised, apply these cases to the changed meanings. Check three outputs separately: whether the assertion is well-formed, whether a conclusion is licensed by the declared meaning, and whether real evidence supports the conclusion. A rejected implication should not automatically reject the target classification: it may be independently established. The expected results follow the vocabulary definitions and facet contracts under the stipulated conditions. For actual validation, give only the stipulated facts and classification rules to independent readers; compare their asserted code, subject, scope, status, justification and unresolved questions with the expected outcomes. Record disagreement and revise ambiguous instructions rather than optimizing for agreement alone.

A practical outcome is not a numerical score of “taxonomy accuracy.” Instead, note which distinctions were correctly applied, which unsupported inferences were avoided, whether missing evidence was retained and whether a decision or competency question became easier to answer.

<a id="appendix-source-informed-cases"></a>

### Source-informed case profiles


<a id="appendix-source-informed-cases--design-and-interpretation"></a>

#### Design and interpretation

This pilot is an independently reproducible **single-analyst desk exercise**, not an independently rated dataset or measured field study. It samples eight source packets, with twelve scoped viewpoints (four paired viewpoints of the same referent). Every view considers all thirteen axes: 156 review cells. The selection is purposive, not random or representative; it tests heterogeneity rather than measuring prevalence. Public descriptions or specification excerpts were retrieved on 2026-12-29, not archived measurements.

Codes in each cell link to the canonical descriptions. Claim bases are deliberately separated: **D** means a fact or intentional specification described explicitly by the retrieved source, interpreted through the taxonomy; **I** means a provisional analyst interpretation from the described facts; **M** means a stipulated modeling viewpoint or candidate, not an observed fact; **U** means insufficient information, not an assertion of absence; **N** means not applicable to that particular question and boundary, not universal absence. D/I/M are provisional positive labels in the pilot, not ground truth. Multiple codes in one cell may need distinct target and relation scope in production. Do not infer unlisted leaf codes are false. Where no code is warranted, U or NA is a status rather than a taxon. A published report is evidence, not automatic empirical proof.

The [CSV fixture](../part-3-application/data/case-claims.csv) contains all 156 cells, scope, source IDs, and rationales. The [source register](../part-3-application/data/case-sources.csv) makes those source IDs resolvable. Readers can use these compact entries as a review key; hide the key from independent raters in the study. 

<a id="appendix-source-informed-cases--evidence-packets"></a>

#### Evidence packets

| Packet | Public locator | What was used |
|---|---|---|
| P1 | [USGS, Watersheds and Drainage Basins](https://www.usgs.gov/water-science-school/science/watersheds-and-drainage-basins) | Explains outlet-defined drainage, precipitation, runoff, storage and upstream influences. |
| P2 | [NASA, International Space Station Frequently Asked Questions](https://www.nasa.gov/international-space-station-frequently-asked-questions/) | Describes international crews, facilities, communication, partner operations, and long-running crewed platform. |
| P3 | [IETF, RFC 9293 — Transmission Control Protocol](https://datatracker.ietf.org/doc/rfc9293/) | Specifies byte streams, segment exchanges, acknowledgments, retransmission, port and connection concepts. |
| P4 | [USGS, Landsat 9](https://www.usgs.gov/landsat-missions/landsat-9) | Describes satellite OLI/TIRS instruments and observing visible/infrared and thermal radiation. |
| P5 | [NPS, Yellowstone Wolf Management](https://home.nps.gov/yell/learn/management/wolf.htm) | Explains reintroduction and ecological interactions with multiple other drivers. |
| P6 | [NOAA Tides & Currents, water-level station selection](https://www.tidesandcurrents.noaa.gov/stations.html?type=Water+Levels) | Lists active/historic stations with water-level data updated every six minutes. |
| P7 | [ICANN, Organization Employee Practices and Resources](https://www.icann.org/employee-practices-resources-en) | Distinguishes Board, organizational executive role and voluntary community participation. |
| P8 | [EIA, Electricity delivery to consumers](https://www.eia.gov/energyexplained/electricity/delivery-to-consumers.php) | Describes interconnected delivery networks, multiple paths and balancing authorities' supply/demand role. |

<a id="appendix-source-informed-cases--scoped-reference-profiles"></a>

#### Scoped reference profiles

<a id="appendix-source-informed-cases--p01--watershed-generic-outlet-defined-basin"></a>

##### P01 — Watershed, generic outlet-defined basin

**Domain:** natural physical. **Evidence:** P1. **Inquiry:** What carries precipitation to the outlet?

**Boundary:** Topographic drainage area and water pathways to one stipulated outlet; exclude governance.

**Scope:** Rainfall/runoff event; generic representation, not a specific observational interval.

**Important missing evidence:** 4.5 engineering role not assigned; water-balance candidates need actual site fluxes and storage.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.1.1 Physical self-organization](#axis-01--111-physical-self-organization) | I | Landform and gravity organize a physical drainage system; particular basin genesis not established. |
| 2 | [2.1.3 Chemical/thermal/fluid](#axis-02--213-chemicalthermalfluid) | I | Water and physical land processes are the focal substrate. |
| 3 | [3.1.2 Transport/distribute](#axis-03--312-transportdistribute); [3.2.1 Matter/material](#axis-03--321-mattermaterial) | I | Water movement to the outlet is a descriptive process acting on matter, not an intention. |
| 4 | Not applicable | N | No engineering role requested for the natural drainage inquiry. |
| 5 | [5.1.3 Integrated system](#axis-05--513-integrated-system) | I | Treat the full chosen drainage area as the integrated unit, not a single channel. |
| 6 | Unknown | U | No site graph, component or interface model supplied. |
| 7 | [7.1.4 Perceptual/analytical](#axis-07--714-perceptualanalytical); [7.2.1 Open](#axis-07--721-open) | I | Drainage area drawn for outlet inquiry; precipitation and runoff cross the scoped water balance. |
| 8 | [8.1.2 Continuous-time](#axis-08--812-continuous-time) | M | Candidate continuous stock/flow approximation of runoff between events; not a calibrated model. |
| 9 | Unknown | U | No mechanism or metric tested for complexity or adaptation. |
| 10 | Not applicable | N | No controller, selected regulatory action or institutional authority in this physical-only inquiry. |
| 11 | Unknown | U | No site history or baseline supplied. |
| 12 | Unknown | U | No stakeholder consequence or assurance requirement specified. |
| 13 | [13.3.1 Mechanistic/formal modelable](#axis-13--1331-mechanisticformal-modelable) | M | A conservation model is a candidate; actual data/model adequacy unknown. |

<a id="appendix-source-informed-cases--p02--watershed--outlet-monitor-viewpoint"></a>

##### P02 — Watershed — outlet monitor viewpoint

**Domain:** measurement/model. **Evidence:** P1. **Inquiry:** What can a single outlet monitoring site tell us about runoff?

**Boundary:** Outlet observation and upstream drainage contribution; do not equate observed flow with all storage.

**Scope:** Same conceptual rainfall event; upstream conditions unspecified.

**Important missing evidence:** Need precipitation, storage and distributed observations to constrain unobserved dynamics.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | Unknown | U | Origin of a particular monitoring installation not documented. |
| 2 | [2.3.2 Information/knowledge-organizing](#axis-02--232-informationknowledge-organizing) | I | Focus is records of streamflow observations, not the water body as a whole. |
| 3 | [3.1.3 Store/buffer](#axis-03--313-storebuffer); [3.2.3 Information](#axis-03--323-information) | M | Storing an observation series is a proposed capability under this inquiry, not measured performance. |
| 4 | [4.5.2 Enabling/support system](#axis-04--452-enablingsupport-system) | M | Observation process is treated as enabling the basin analysis, not the basin itself. |
| 5 | [5.2.1 Micro/local](#axis-05--521-microlocal) | I | Outlet observation is local relative to the basin-level inquiry. |
| 6 | Unknown | U | No sensor network topology supplied. |
| 7 | [7.1.2 Functional/logical](#axis-07--712-functionallogical) | I | Boundary of selected measurement process distinguishes observation from upstream environment. |
| 8 | [8.1.3 Discrete-time](#axis-08--813-discrete-time) | M | A sampled streamflow series is a discrete-time representation; sampling period not specified. |
| 9 | Unknown | U | Does not follow from basin-scale complexity. |
| 10 | Unknown | U | Monitoring is not evidence of feedback control. |
| 11 | Unknown | U | Specific station lifecycle not supplied. |
| 12 | Unknown | U | No measurement use or performance threshold set. |
| 13 | [13.1.1 Directly measurable](#axis-13--1311-directly-measurable); [13.1.3 Partially observable/latent](#axis-13--1313-partially-observablelatent) | I | Outlet flow is the measurement target; upstream storage is not fully observed by that single output. Directness here means a reported measurement result, not proof of a specific sensor method. |

<a id="appendix-source-informed-cases--p03--international-space-station--orbital-platform"></a>

##### P03 — International Space Station — orbital platform

**Domain:** engineered physical. **Evidence:** P2. **Inquiry:** What is the orbital research platform?

**Boundary:** On-orbit modules, integrated hardware and onboard laboratory; exclude ground partner organizations.

**Scope:** Operational period described by NASA; no configuration snapshot.

**Important missing evidence:** Do not infer unrestricted autonomy, reliability, or formal SoS subtype.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](#axis-01--121-engineered-artifact) | D | NASA identifies the built orbital research platform. |
| 2 | [2.5.4 Multi-domain hybrid](#axis-02--254-multi-domain-hybrid) | I | Hardware, human crews and information/communications participate in the platform. |
| 3 | [3.1.6 Coordinate/integrate](#axis-03--316-coordinateintegrate); [3.3.1 Intended/explicit](#axis-03--331-intendedexplicit) | I | Integrated research capability with explicit scientific purpose. |
| 4 | [4.1.3 Integrated product platform](#axis-04--413-integrated-product-platform) | I | Treat orbital platform as integrated product platform relative to research capability. |
| 5 | [5.1.3 Integrated system](#axis-05--513-integrated-system) | I | Whole orbital platform is the focal integrated unit. |
| 6 | [6.1.2 Modular](#axis-06--612-modular) | I | Construction through multiple elements/modules supports a modular structural view, not loose operational coupling. |
| 7 | [7.1.1 Physical/material](#axis-07--711-physicalmaterial); [7.2.1 Open](#axis-07--721-open) | I | Physical platform boundary; crew/vehicle and communications exchanges. |
| 8 | Unknown | U | No dynamic model or regime selected. |
| 9 | Unknown | U | NASA's generic complexity description does not establish a quantitative class. |
| 10 | Unknown | U | Specific tasks, supervision and autonomy delegation not established. |
| 11 | [11.1.4 Operation/support](#axis-11--1114-operationsupport) | D | NASA describes continuous crewed operation and operations. |
| 12 | Unknown | U | No particular hazard analysis, mission threshold or assurance evidence reviewed. |
| 13 | Unknown | U | No specified sensor/output and state observability analysis. |

<a id="appendix-source-informed-cases--p04--international-space-station--international-program"></a>

##### P04 — International Space Station — international program

**Domain:** sociotechnical. **Evidence:** P2. **Inquiry:** How is the program's collaboration organized?

**Boundary:** Partner program, flight crews, operations, launch and training facilities, communication and scientific community.

**Scope:** Program organization described by NASA, not a dated rights matrix.

**Important missing evidence:** Constituent operational/managerial independence must be independently checked before SoS subtype.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.2 Designed institutional arrangement](#axis-01--122-designed-institutional-arrangement) | I | Intentional international program arrangement, distinct from hardware manufacture. |
| 2 | [2.5.2 Sociotechnical](#axis-02--252-sociotechnical) | I | People, organizations and technical infrastructure form the program view. |
| 3 | [3.1.6 Coordinate/integrate](#axis-03--316-coordinateintegrate); [3.2.3 Information](#axis-03--323-information) | I | Program coordination and communications are explicitly in scope. |
| 4 | [4.3.2 Extended enterprise](#axis-04--432-extended-enterprise) | I | Extended enterprise viewpoint fits distributed partner activity; not proof of SoS. |
| 5 | [5.2.3 National/global/planetary](#axis-05--523-nationalglobalplanetary) | D | Globally distributed facilities and international partners establish extent under this boundary. |
| 6 | [6.4.4 Heterogeneous interoperating](#axis-06--644-heterogeneous-interoperating) | I | Different facilities and activities participate in an integrated program; detailed interoperability not tested. |
| 7 | [7.1.3 Organizational/jurisdictional](#axis-07--713-organizationaljurisdictional) | I | Organizational program scope distinct from exterior of orbital hardware. |
| 8 | Unknown | U | No operational or organizational dynamics model selected. |
| 9 | Unknown | U | Interdependence described, but testable complexity mechanism/scale absent. |
| 10 | Unknown | U | International collaboration alone is insufficient for a named governance subtype. |
| 11 | [11.1.4 Operation/support](#axis-11--1114-operationsupport) | D | Program described as operating. |
| 12 | Unknown | U | No evaluated mission or stakeholder risk criterion supplied. |
| 13 | [13.3.3 Qualitative/soft-systems modelable](#axis-13--1333-qualitativesoft-systems-modelable) | M | Qualitative stakeholder/relationship analysis is a plausible approach, not validated. |

<a id="appendix-source-informed-cases--p05--tcp--normative-protocol-specification"></a>

##### P05 — TCP — normative protocol specification

**Domain:** formal/information. **Evidence:** P3. **Inquiry:** Which abstract communication rules are defined?

**Boundary:** RFC 9293 state and service rules, not a specific host implementation or global internet.

**Scope:** RFC 9293 (2022), documented specification.

**Important missing evidence:** Protocol defines intended behavior; actual network reliability and latency not established.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.3 Designed abstract/formal system](#axis-01--123-designed-abstractformal-system) | D | RFC is a deliberately specified formal protocol. |
| 2 | [2.3.3 Formal/conceptual](#axis-02--233-formalconceptual) | I | Focal object is the abstract normative specification, not physical computers. |
| 3 | [3.1.2 Transport/distribute](#axis-03--312-transportdistribute); [3.2.3 Information](#axis-03--323-information); [3.3.1 Intended/explicit](#axis-03--331-intendedexplicit) | D | Protocol specifies intended byte-stream transport. |
| 4 | [4.5.2 Enabling/support system](#axis-04--452-enablingsupport-system) | M | Treat protocol as an enabling formal system for an application architecture, not an entire product. |
| 5 | [5.1.2 Assembly/module/subsystem](#axis-05--512-assemblymodulesubsystem) | I | Scope is one protocol layer within the communication stack. |
| 6 | [6.1.3 Layered/stratified](#axis-06--613-layeredstratified) | I | Stack perspective separates transport from underlying IP and higher applications. |
| 7 | [7.1.2 Functional/logical](#axis-07--712-functionallogical) | I | Service and protocol interfaces define logical scope. |
| 8 | [8.1.4 Discrete-event](#axis-08--814-discrete-event) | I | Selected state-machine specification reacts to segment and timer events. |
| 9 | Unknown | U | Specification alone does not establish complexity or emergent effects. |
| 10 | [10.1.3 Closed-loop/feedback](#axis-10--1013-closed-loopfeedback) | I | Acknowledgments/retransmission provide feedback for the specified transport task; not governance. |
| 11 | Unknown | U | Current implementation lifecycle not established by a reference specification. |
| 12 | [12.2.1 Reliability/availability](#axis-12--1221-reliabilityavailability) | I | Reliability of delivery is an explicit quality concern; no numeric guarantee. |
| 13 | [13.3.1 Mechanistic/formal modelable](#axis-13--1331-mechanisticformal-modelable) | I | State-machine and formal service descriptions supply formal modelability, not validated implementation. |

<a id="appendix-source-informed-cases--p06--tcp--two-endpoint-connection"></a>

##### P06 — TCP — two endpoint connection

**Domain:** computational operational. **Evidence:** P3. **Inquiry:** What exchanges cross a modeled TCP connection boundary?

**Boundary:** Two modeled endpoints and their transport state; exclude underlying routers and applications.

**Scope:** Nominal connection scenario in RFC; no measured trace.

**Important missing evidence:** Need implementation, loss/timing trace and environment to estimate behavior.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.3 Designed abstract/formal system](#axis-01--123-designed-abstractformal-system) | I | Protocol rules are designed; no claim about particular implementing artifact history. |
| 2 | [2.3.1 Digital/software-executed](#axis-02--231-digitalsoftware-executed) | M | Assume software-executed endpoints in this scenario, not a claim about all implementations. |
| 3 | [3.1.2 Transport/distribute](#axis-03--312-transportdistribute); [3.2.3 Information](#axis-03--323-information) | I | Byte-stream data movement across endpoints is focal operation. |
| 4 | [4.5.1 Constituent/subsystem](#axis-04--451-constituentsubsystem) | M | Connection is considered a constituent of a stipulated application communication service. |
| 5 | Unknown | U | Two modeled endpoints establish a count, not a physical geographic extent; no operational geographic scale supplied. |
| 6 | Unknown | U | Underlying network graph excluded; not a mesh/star assertion. |
| 7 | [7.1.2 Functional/logical](#axis-07--712-functionallogical); [7.2.1 Open](#axis-07--721-open); [7.3.3 Feedback-coupled](#axis-07--733-feedback-coupled) | I | Logical endpoint interface; segments and acknowledgments exchanged with environment and feedback affects transmission. |
| 8 | [8.1.4 Discrete-event](#axis-08--814-discrete-event) | M | Discrete-event model of state, segment and timer transitions. |
| 9 | Unknown | U | No measured system or complexity criterion. |
| 10 | [10.1.3 Closed-loop/feedback](#axis-10--1013-closed-loopfeedback) | I | ACK and retransmission decisions respond to feedback for transport. |
| 11 | Unknown | U | No instance lifetime or baseline. |
| 12 | [12.2.1 Reliability/availability](#axis-12--1221-reliabilityavailability) | I | Correct/reliable delivery is the studied quality concern, not observed service reliability. |
| 13 | [13.5.1 Conceptual hypothesis](#axis-13--1351-conceptual-hypothesis) | M | Illustrative connection model only; no calibration or validation data. |

<a id="appendix-source-informed-cases--p07--landsat-9--orbital-imaging-satellite"></a>

##### P07 — Landsat 9 — orbital imaging satellite

**Domain:** engineered sensing. **Evidence:** P4. **Inquiry:** What is the imaging capability and its observation boundary?

**Boundary:** Satellite and OLI/TIRS instruments; terrestrial surface observed externally.

**Scope:** USGS mission description, nominal imaging, not telemetry snapshot.

**Important missing evidence:** Imaging does not imply full satellite state observability or validated environmental model.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](#axis-01--121-engineered-artifact) | D | Satellite and instruments are engineered artifacts. |
| 2 | [2.5.1 Cyber-physical](#axis-02--251-cyber-physical) | I | Orbital platform and its sensing/digital data processing form physical/information system view. |
| 3 | [3.1.1 Transform/process](#axis-03--311-transformprocess); [3.2.3 Information](#axis-03--323-information) | I | Transform sensed radiation into informational observations. |
| 4 | [4.1.3 Integrated product platform](#axis-04--413-integrated-product-platform) | I | Treat hardware and imaging instruments as one mission platform. |
| 5 | [5.1.3 Integrated system](#axis-05--513-integrated-system) | I | Selected whole satellite integrates instruments. |
| 6 | [6.1.2 Modular](#axis-06--612-modular) | I | Distinct OLI and TIRS instrument modules; details of interfaces unavailable. |
| 7 | [7.1.1 Physical/material](#axis-07--711-physicalmaterial); [7.2.1 Open](#axis-07--721-open) | I | Physical platform receives radiative energy from external target; focal energy flow. |
| 8 | Unknown | U | No selected dynamic model or operating regime defined. |
| 9 | Unknown | U | No complexity or adaptation metric. |
| 10 | Unknown | U | Mission autonomy and human oversight not established by instrument overview. |
| 11 | [11.1.4 Operation/support](#axis-11--1114-operationsupport) | I | Mission description discusses collecting observations; specific baseline not reviewed. |
| 12 | Unknown | U | No quantified mission consequence or quality requirements review. |
| 13 | [13.1.1 Directly measurable](#axis-13--1311-directly-measurable); [13.1.2 Indirectly observable/inferable](#axis-13--1312-indirectly-observableinferable) | I | Radiometric signals measured by instruments; surface/environmental properties can be inferred with models, not necessarily uniquely. |

<a id="appendix-source-informed-cases--p08--yellowstone-wolfelk-interaction"></a>

##### P08 — Yellowstone wolf–elk interaction

**Domain:** ecological. **Evidence:** P5. **Inquiry:** Which interaction and intervention evidence supports ecological analysis?

**Boundary:** Wolf and prey populations and linked ecological processes; not park authority as a controller.

**Scope:** Post-reintroduction ecological history described by NPS; multiple conditions.

**Important missing evidence:** Population change cannot be attributed only to wolves; avoid definitive chaos/causation.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.3.1 Human-modified natural system](#axis-01--131-human-modified-natural-system) | D | NPS describes human reintroduction into natural ecological community. |
| 2 | [2.2.3 Ecological/multi-species](#axis-02--223-ecologicalmulti-species) | I | Multiple interacting species are focal constituents. |
| 3 | [3.2.5 Living agents and welfare](#axis-03--325-living-agents-and-welfare); [3.3.4 No assigned teleological purpose](#axis-03--334-no-assigned-teleological-purpose) | I | Living populations are focal operands; descriptive dynamics do not assign a system-level designed goal. |
| 4 | Not applicable | N | No engineering role selected for ecological view. |
| 5 | [5.1.4 System of systems/ecosystem](#axis-05--514-system-of-systemsecosystem) | I | Multi-population ecological view, not an engineered SoS claim. |
| 6 | [6.2.5 Multilayer/multiplex](#axis-06--625-multilayermultiplex) | M | A multilayer food-web model is a candidate if trophic/control layers are defined; not observed topology. |
| 7 | [7.1.4 Perceptual/analytical](#axis-07--714-perceptualanalytical) | I | Selected ecological scope is analytical; management jurisdiction is not assumed to be ecological boundary. |
| 8 | Unknown | U | No population model fit, time discretization or nonlinear regime demonstrated. |
| 9 | [9.2.3 Complex/emergent](#axis-09--923-complexemergent) | M | Interaction-dependent collective ecological response is a candidate for investigation; source describes multiple drivers but emergence or a complexity metric is not demonstrated. |
| 10 | Not applicable | N | Focal ecological relation is not a designed controller task; management actor excluded. |
| 11 | [11.2.4 Evolutionary/selection-driven](#axis-11--1124-evolutionaryselection-driven) | M | Evolutionary/selection-driven change is a possible long-horizon inquiry, not established for this particular interval. |
| 12 | Unknown | U | No specific ecological decision threshold or consequence assessment supplied. |
| 13 | [13.4.2 Epistemic/knowledge-limited](#axis-13--1342-epistemicknowledge-limited) | I | Multiple drivers and limited causal separation imply knowledge limitations under the question. |

<a id="appendix-source-informed-cases--p09--noaa-water-level-station-network"></a>

##### P09 — NOAA water-level station network

**Domain:** observational service. **Evidence:** P6. **Inquiry:** What does the published data service provide?

**Boundary:** Active/historic station selection and water-level publication; not coastal water itself.

**Scope:** Public service description; stated update interval, not verified data quality.

**Important missing evidence:** Publishing cadence does not establish sampling or sensor accuracy.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](#axis-01--121-engineered-artifact) | I | Monitoring infrastructure is intentionally established; particular station history unknown. |
| 2 | [2.3.2 Information/knowledge-organizing](#axis-02--232-informationknowledge-organizing) | I | Focal data service organizes and supplies station observations. |
| 3 | [3.1.2 Transport/distribute](#axis-03--312-transportdistribute); [3.2.3 Information](#axis-03--323-information) | D | Published water-level information distributed to users. |
| 4 | [4.2.2 Continuous operational service](#axis-04--422-continuous-operational-service) | I | Recurring operational data service; no service-level guarantee inferred. |
| 5 | [5.2.3 National/global/planetary](#axis-05--523-nationalglobalplanetary) | I | Multi-region US coverage in listing. |
| 6 | Unknown | U | No data network topology or implementation provided. |
| 7 | [7.1.2 Functional/logical](#axis-07--712-functionallogical); [7.2.1 Open](#axis-07--721-open) | I | Service boundary and published information exchange. |
| 8 | [8.1.3 Discrete-time](#axis-08--813-discrete-time) | I | Six-minute publication cadence describes discrete-time output representation, not physical tides. |
| 9 | Unknown | U | No structural complexity measure. |
| 10 | Unknown | U | Publishing service not evidence of feedback control. |
| 11 | [11.1.4 Operation/support](#axis-11--1114-operationsupport) | D | Site lists active/historical stations and a recurring publication service. |
| 12 | Unknown | U | No stakeholder decision consequence or availability data. |
| 13 | [13.1.1 Directly measurable](#axis-13--1311-directly-measurable) | D | Water level is the named reported observation; no accuracy guarantee or whole-ocean observability. |

<a id="appendix-source-informed-cases--p10--icann--organization-board-and-community"></a>

##### P10 — ICANN — organization, Board and community

**Domain:** institutional. **Evidence:** P7. **Inquiry:** How are roles and responsibilities differentiated?

**Boundary:** Board, organization and participating community; not technical DNS packet routing.

**Scope:** Public organizational description; no legal adjudication or dated mandate interpretation.

**Important missing evidence:** Need bylaws/decision-specific evidence before stronger governance assertions.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.2 Designed institutional arrangement](#axis-01--122-designed-institutional-arrangement) | I | Institutionally established arrangement with differentiated roles. |
| 2 | [2.4.3 Institutional/cultural](#axis-02--243-institutionalcultural); [2.4.2 Organizational/process-centered](#axis-02--242-organizationalprocess-centered) | I | Institutional roles and organizational processes are primary substrate. |
| 3 | [3.1.6 Coordinate/integrate](#axis-03--316-coordinateintegrate); [3.2.4 Value/rights/commitments](#axis-03--324-valuerightscommitments) | I | Coordination and allocation of decision rights in program organization. |
| 4 | [4.3.3 Institutional/sectoral enterprise](#axis-04--433-institutionalsectoral-enterprise) | I | Institutional governance enterprise viewpoint. |
| 5 | Unknown | U | No agreed geographic or component resolution in the source excerpt. |
| 6 | Unknown | U | Organizational roles do not imply a communication topology. |
| 7 | [7.1.3 Organizational/jurisdictional](#axis-07--713-organizationaljurisdictional) | I | Organizational and responsibility boundary between role groups. |
| 8 | Unknown | U | No formal dynamical model. |
| 9 | Unknown | U | No demonstrated adaptation/complexity mechanism. |
| 10 | [10.4.2 Hierarchical delegation](#axis-10--1042-hierarchical-delegation); [10.4.4 Collaborative/voluntary](#axis-10--1044-collaborativevoluntary) | I | CEO accountability/Board strategy and plans suggest role-specific delegation; community participation described as generally voluntary. These are different relation scopes. |
| 11 | Unknown | U | No lifecycle baseline or change history assessed. |
| 12 | Unknown | U | No stakeholder criterion and loss scenario evaluated. |
| 13 | [13.3.3 Qualitative/soft-systems modelable](#axis-13--1333-qualitativesoft-systems-modelable) | M | Qualitative rights/stakeholder mapping suitable candidate, without legal assurance. |

<a id="appendix-source-informed-cases--p11--electricity-grid--interconnected-power-network"></a>

##### P11 — Electricity grid — interconnected power network

**Domain:** physical infrastructure. **Evidence:** P8. **Inquiry:** What is the network's physical delivery role?

**Boundary:** Generating and transmission/distribution paths supplying demand; not regulatory bodies.

**Scope:** EIA generic US interconnected-grid overview; no live grid state.

**Important missing evidence:** No dispatch, safety, capacity or disruption calculation; not a specific network graph.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](#axis-01--121-engineered-artifact) | I | Engineered electricity infrastructure. |
| 2 | [2.1.2 Electrical/electromagnetic](#axis-02--212-electricalelectromagnetic) | D | Electricity generation/delivery infrastructure is focal. |
| 3 | [3.1.2 Transport/distribute](#axis-03--312-transportdistribute); [3.2.2 Energy](#axis-03--322-energy) | D | Network delivers electricity, an energy operand. |
| 4 | [4.1.3 Integrated product platform](#axis-04--413-integrated-product-platform) | I | Integrated technical platform viewpoint within infrastructure. |
| 5 | [5.1.4 System of systems/ecosystem](#axis-05--514-system-of-systemsecosystem) | I | Multiple interconnected networks; ecosystem-level extent, not proof of a governance SoS subtype. |
| 6 | [6.2.3 Mesh/peer-to-peer](#axis-06--623-meshpeer-to-peer) | I | Multiple paths for power to flow support a mesh-like network interpretation at interconnection scale, without exact topology. |
| 7 | [7.1.4 Perceptual/analytical](#axis-07--714-perceptualanalytical); [7.2.1 Open](#axis-07--721-open) | I | Selected grid extent is analytical; energy supplied to consumers across boundary. |
| 8 | [8.1.2 Continuous-time](#axis-08--812-continuous-time) | M | Continuous electrical dynamics are a candidate depending on time scale; no actual model provided. |
| 9 | [9.1.3 Highly interconnected/networked](#axis-09--913-highly-interconnectednetworked) | I | Multiple networks and paths establish networked structure, not quantified connectivity. |
| 10 | Unknown | U | No particular physical controller loop specified in this view. |
| 11 | [11.1.4 Operation/support](#axis-11--1114-operationsupport) | I | Description is of operating delivery infrastructure. |
| 12 | [12.2.1 Reliability/availability](#axis-12--1221-reliabilityavailability) | I | EIA describes reliability as a quality concern; actual availability unknown. |
| 13 | [13.3.1 Mechanistic/formal modelable](#axis-13--1331-mechanisticformal-modelable) | M | Network-flow or circuit-based model is a candidate; no parameters or validation. |

<a id="appendix-source-informed-cases--p12--electricity-grid--balancing-authority-function"></a>

##### P12 — Electricity grid — balancing authority function

**Domain:** organizational control. **Evidence:** P8. **Inquiry:** How is supply/demand balancing coordinated?

**Boundary:** Balancing authority's role, demand/generation/transfer inputs; not entire physical network.

**Scope:** Generic operating responsibility described by EIA, no specific control algorithm.

**Important missing evidence:** Responsibility is not proof of a feedback implementation, topology, or performance.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.2 Designed institutional arrangement](#axis-01--122-designed-institutional-arrangement) | I | Deliberate organizational arrangement for balancing responsibility. |
| 2 | [2.5.2 Sociotechnical](#axis-02--252-sociotechnical) | I | Coordination of human organizations and physical grid operations. |
| 3 | [3.1.5 Control/regulate](#axis-03--315-controlregulate); [3.2.2 Energy](#axis-03--322-energy) | D | Balancing energy supply and demand is stated responsibility. |
| 4 | [4.2.2 Continuous operational service](#axis-04--422-continuous-operational-service) | I | Ongoing coordination service as an engineering-context role. |
| 5 | [5.2.2 Facility/community/regional](#axis-05--522-facilitycommunityregional) | I | Balancing authority has a defined part of larger power system; exact extent unspecified. |
| 6 | Unknown | U | No central/decentral decision algorithm documented. |
| 7 | [7.1.3 Organizational/jurisdictional](#axis-07--713-organizationaljurisdictional) | I | Authority has organizational scope. Energy transfer across a separate physical grid boundary is not a claim about this organizational boundary. |
| 8 | Unknown | U | No specific dynamic representation supplied. |
| 9 | Unknown | U | No complexity or learning evidence. |
| 10 | Unknown | U | Balancing responsibility is established, but actual supervisory control architecture and feedback mechanisms are not specified. |
| 11 | [11.1.4 Operation/support](#axis-11--1114-operationsupport) | D | EIA describes current operating task generically. |
| 12 | [12.1.3 Mission-/service-critical](#axis-12--1213-mission-service-critical); [12.2.1 Reliability/availability](#axis-12--1221-reliabilityavailability) | I | Supply continuity and reliability motivate service-critical inquiry; quantitative risk not assessed. |
| 13 | [13.3.1 Mechanistic/formal modelable](#axis-13--1331-mechanisticformal-modelable) | M | Power balance modeling appropriate candidate, requiring telemetry and network assumptions. |

<a id="appendix-source-informed-cases--paired-viewpoint-findings"></a>

#### Paired viewpoint findings

- **P01/P02:** drainage water and its measurement record have different boundaries, operands and modelability; recording outlet flow does not make upstream storage directly observable.
- **P03/P04:** the same ISS label names an orbital platform or an international enterprise. Composition, engineering role, boundary and authority differ. Neither profile proves a particular SoS governance subtype.
- **P05/P06:** a protocol specification is a designed formal object; an executing connection is a stipulated operational witness. Intended transport reliability does not establish measured performance.
- **P11/P12:** physical electricity topology and organizational balancing responsibilities differ. Operational coordination is not a graph topology or a fully characterized control loop.

These are differences in stated inquiries, not errors to erase. Use matched-question agreement only within one packet. The records expose both gaps and multi-label coexistence; the next study should assess whether other reviewers reach similar conclusions with the same evidence.

<a id="appendix-source-informed-cases--pilot-limitations"></a>

#### Pilot limitations

US-centric public evidence and English-language documentation dominate; there are no internal design artifacts, sensor logs, independently rated labels, calibrated uncertainty or actual system-model comparisons. Domains with financial, medical, mathematical-only, informal social and purely microscopic systems need additional packets. A larger representative corpus of 50–100 distinct systems could test coverage and reproducibility. Further field classification must obtain authorization and evidence appropriate to each system.

<a id="appendix-method-exercises"></a>

### Method-selection exercises


<a id="appendix-method-exercises--method-decision-experiments"></a>

#### Method decision experiments

These small analytical examples illustrate method selection. Each question is paired with a model choice, an illustrative test, and missing input needed for a real analysis. Numbers below are fictional, deliberately chosen to make the discriminating principle calculable. None is a measured performance result for a source-informed case.

<a id="appendix-method-exercises--ms-01--boundary-and-conserved-quantity"></a>

##### MS-01 — Boundary and conserved quantity

**Question:** If a chosen water stock receives 6 units/min, loses 2 units/min and has no internal production, what happens over two minutes? Could the same statement apply to a mobile boundary?

**Profile connection:** P01, Axes 3 and 7. Record matter transport and open exchange across the defined volume. Use a stock–flow balance, not a graph topology metric.

**Check:** Starting stock 10 units, net rate is 4 units/min, final stock 18 units under constant flows. A crossing-edge share of 2/(2+6) = 0.25 is a separate network descriptor, not the stock's derivative or a measure of how quickly disturbances propagate.

**Failure test:** If the boundary moves, use flow relative to its motion. If the stock is a chemical species, identify the actual source term; total mass and a species' mass need not have the same source. Need boundary, fluxes, measurement interval, storage and uncertainty before applying to a real basin.

<a id="appendix-method-exercises--ms-02--connectivity-and-model-reduction"></a>

##### MS-02 — Connectivity and model reduction

**Question:** Do equally dense graphs necessarily have equal connectivity? Can an aggregate conceal internal state?

**Profile connection:** P11 motivates topology questions; Axis 6 and Axis 9 separate connectivity pattern from complexity, and Axis 5 requires a test for model closure.

**Check:** Two simple directed four-node graphs each have six edges, density 0.5. One is a bidirectional path with all four nodes reachable; one is a bidirectional triangle with an isolated fourth node. For an undirected two-node graph with edge weight 3, Laplacian eigenvalues are 0 and 6. On the aggregation side, microstate A=(1,0) and B=(0,1) both have total 1. Under rates −x1 and −2x2 the totals initially change at −1 and −2. The total alone is not a closed dynamic state.

**Failure test:** Same density is not proof of the same connectivity, coupling, resilience or capacity. A coarse quantity can be useful for accounting while being inadequate for prediction. Need actual edges, directions, weights, failure model, loads and a tested closure condition for a particular grid or other network. No actual grid or outage is modeled.

<a id="appendix-method-exercises--ms-03--reliability-tail-risk-and-availability"></a>

##### MS-03 — Reliability, tail risk and availability

**Question:** Does an additional path necessarily make delivery reliable enough? Are average loss and tail loss interchangeable?

**Profile connection:** P05/P06 and P11 motivate reliability as a concern (Axis 12); Axis 7 dependencies and common causes govern the choice of model.

**Check:** Two fictional components each survive a specified mission with probability 0.9. Under independent failures, required-series success is 0.81, at-least-one success is 0.99. If failures are perfectly shared, at-least-one success is only 0.9. For a separate repairable example, 100 h uptime and 5 h downtime imply long-run availability 100/105 under the stated renewal convention; no mission reliability follows without lifetime distribution. For a distinct loss example with 95% mass at zero and 5% at 100, average loss 5 differs from CVaR at 90%, which is 50.

**Failure test:** A product formula is not justified when shared supply, switching, load-sharing or repair dynamics matter. Need actual success logic, horizon, dependencies, distributions and consequence definition. The values are not TCP or grid reliability estimates.

<a id="appendix-method-exercises--ms-04--measurement-identification-and-uncertainty"></a>

##### MS-04 — Measurement, identification and uncertainty

**Question:** Can knowing a variable establish which parameters caused it?

**Profile connection:** P02, P07 and P09 distinguish measurement process from measured system; Axis 13 separates state and parameter recovery.

**Check:** Take two hypothetical state components, position and velocity, with position derivative equal to velocity. A noiseless position sensor produces an observability matrix with rows (1,0) and (0,1), rank two. If dynamics instead give zero derivative, the same sensor supplies no velocity information in that model. In a different model, a response depends on (a+b)u; parameter pairs (2,3) and (1,4) agree for all u and cannot be individually identified from these observations. For a separate linear sum with input variances 4 and 9 and covariance 2, output variance is 17, not 13.

**Failure test:** Rank is not numerical conditioning, inferable does not imply reliable identification, and calibrated parameters do not establish causality. Need actual measurement model, noise, sampling, interventions where justified and an intended-use validation criterion.

<a id="appendix-classification-validation"></a>

### Evaluating classification agreement


<a id="appendix-classification-validation--study-objectives"></a>

#### Study objectives

Evaluate whether the descriptors are understandable, discriminating and useful when analysts classify the same system under a matched context. Agreement is not truth or completeness; expert adjudication and evidence review are distinct. This document specifies a study that still requires independent human participants. No agreement result, rater count, measured completion time or statistical reliability coefficient has been fabricated.

**Unit of analysis:** a single view, facet, assertion target and scope, with a source packet, defined vocabulary and inquiry. The thirteen axes are browsing umbrellas; scoring at the facet or leaf level is more informative than scoring entire umbrellas. A single source packet may yield multiple views; data from its views are correlated.

<a id="appendix-classification-validation--recruitment-and-preparation"></a>

#### Recruitment and preparation

- Recruit at least three independent raters for a small feasibility study: preferably a systems engineering practitioner, a domain specialist, and a systems-science/ontology reviewer, with balanced cross-domain coverage as far as feasible. For expansion, use more reviewers, rotating assigned packets and at least two reviewers per view; predefine how overlaps will be analyzed.
- Record prior expertise and familiarity with the taxonomy, training time and consent. Use anonymized rater IDs; do not collect private operational information without permission.
- Freeze the vocabulary definitions and evidence packet (download permitted public documentation or record version and access date). Build a small common training set not part of the scored pilot. Train reviewers to locate canonical definitions, distinguish models from referents and mark unknown/NA.
- Give **only the [review packets](#appendix-review-packets), the canonical taxonomy, facet contracts and [blank response sheet](../part-3-application/data/rater-response-template.csv)**; do not reveal the provisional answer key or other reviewers' choices.
- Each reviewer completes the classification without discussion, records source location, target, model/assumption basis, rationale and effort. Do not force a positive label. Use separate rows for distinct claims, even if codes share an axis.
- Predefine which evidence is in scope. If a rater requires clarification, log it rather than making a private scope change. If the entire question is changed, create a new view ID and exclude that comparison from the matched-view calculation.

<a id="appendix-classification-validation--response-contract"></a>

#### Response contract

For each view and axis, record one or more rows if any facet is investigated. The template starts with a row per view/axis and blank columns for the volunteer; duplicate rows for different targets or claims.

| Field | Meaning |
|---|---|
| view_id, axis, facet | Stable view and taxonomy identifiers. If no specific facet is investigated, explain the axis-level status. |
| subject_target, scope | Referent/model/relationship or other target, operand/task, boundary, time, configuration, comparison criterion. |
| code | One stable Level 3 code per assertion (positive or explicitly negative); leave empty for unknown, not applicable or not reviewed. |
| disposition | positive, negative, unknown, not_applicable, not_reviewed or contested. A missing code is not a negative claim. |
| modality | observed/reported, inferred, stipulated_model, intended_requirement, predicted or other specified. |
| evidence_locator, rationale | URL and passage/section, source packet or model premise, and reasoning. An inference is explicit. |
| review_status, rater_id | Independent, clarification requested or other declared status; use pseudonymous identifier. |
| effort_minutes, clarity | Optional session time and 1–5 conceptual clarity rating, with specific confusion note. Treat survey responses separately from truth. |

A response row may omit a code if it records a status; do not use the compound status code 4.5.4 as a universal null. A conditional or negative claim should give the same scope as a positive counterpart. Interpret scope and polarity before comparing. Raters may challenge a label, ask for additional sources, or suggest a new descriptor; keep original decisions.

<a id="appendix-classification-validation--analysis-plan"></a>

#### Analysis plan

1. **Completeness and exclusions.** Report the number of assigned, completed and missing comparisons. Separate scope mismatch, NA, unknown and not-reviewed. Do not convert blanks to false. Report status agreement independently, including disagreements between applicable and NA.
2. **Scope match.** Standardize explicit scope signatures (subject, target, question, boundary, regime/time and criterion) with a second reviewer before calculating label overlap. If a difference is meaningful, report it as a scope disagreement, not label disagreement.
3. **Multi-label overlap.** For two raters with assessed applicable sets A and B, use Jaccard overlap = size of intersection divided by size of union. If both sets are empty, report status separately; omit the undefined overlap from the assessed-set average. If one reviewed applicable set is empty and the other nonempty, assign zero only when both genuinely assessed the same candidate universe (not unknown/NA/nonreviewed).
4. **Leaf agreement.** Compare each relevant descriptor on a predefined candidate universe. For fully assessed binary decisions, present the 2×2 table and observed agreement. Optional Cohen kappa for two raters: (observed agreement − expected agreement from marginal rates) / (1 − expected agreement). Do not use kappa when expected agreement is one. If candidates are selected post hoc from positive labels, disclose resulting selection bias. Sparse rare labels can yield high agreement dominated by negatives: report positive agreement as well as counts.
5. **Scores with multiple raters.** Report pairwise overlaps by view and facet with number of valid pairs. If using a multi-rater coefficient, predefine how missingness and unequal rater counts are handled. Do not pool multiple correlated viewpoints as though independent.
6. **Uncertainty.** Report numerator, denominator, exclusions, response distributions and intervals where defensible. For expanded sample, estimate uncertainty at the referent/source-packet level rather than treating individual cells as independent replications.
7. **Qualitative review.** Group disagreements by unclear vocabulary, differing evidence, scope mismatch, unsupported inference, multi-label ambiguity, overlapping descriptors, missing descriptor, and genuine disagreement. Log representative anonymized comments.
8. **Utility and burden.** Ask whether each positive claim changed a model choice, clarifying question, requirements, comparison, evidence plan or assurance decision. Track effort, difficult facets and redundant coding. Analyze before setting a target threshold.

<a id="appendix-classification-validation--transparent-scoring-illustration"></a>

##### Transparent scoring illustration

Synthetic two-rater example only: A selects 7.2.1 and 7.2.4, B selects 7.2.1 and 7.3.3 under a fixed matched review that considers these three candidate descriptors. Intersection size is 1 and union size is 3; Jaccard overlap = 1/3. This is not a pilot result. If one rater considers a physical water boundary and the other considers a software service boundary, the sets are not comparable in the first place. If both select no codes because information is missing, report unknown/unknown instead of perfect label agreement.

For a synthetic assessed binary descriptor with 4 both-positive, 1 A-positive/B-negative, 2 A-negative/B-positive and 3 both-negative decisions, observed agreement is 7/10. Marginals are A positive 5/10, B positive 6/10. Expected agreement = 0.5; kappa = 0.4. This is an arithmetic illustration only; the accompanying script checks it.

<a id="appendix-classification-validation--adjudication-and-revision"></a>

#### Adjudication and revision

An adjudicator reviews matched records after independent submissions are locked. Preserve original decisions, evidence and rationale. Classify each disagreement as resolvable with additional evidence, semantic ambiguity, different viewpoint, or legitimate unresolved dispute. For ambiguity, propose a concrete definition change or example with a stable issue ID and test case. Do not silently rewrite controlled identifiers or retroactively recode earlier raters. Re-run a holdout set after revision; repeated exposure can improve agreement independently of better text.

<a id="appendix-classification-validation--candidate-acceptance-gates"></a>

##### Candidate acceptance gates

These are proposed research criteria, chosen for feasibility, not established standards. Before a formal study agree on targets and document the cost of errors by domain. Require traceable scope and rationale for all consequential positive claims, no unreviewed critical ambiguity in safety-related use, and sufficient assessed comparisons to make statistics interpretable. A low overlap in a facet triggers interpretation work, not automatic deletion. A high overlap does not prove correct real-world claims.

Expand to the roadmap's 50–100 distinct, well-documented systems (not merely viewpoints) only after fixing packet and rater workflow. Reserve a disjoint set for confirmation; report representativeness, remaining coverage gaps, time burden and actual study results.

<a id="appendix-review-packets"></a>

### Independent review case packets


These briefs identify the focal system, inquiry, boundary and scope. They intentionally omit the provisional answer key and classifications. Consult the cited public description, not the pilot corpus, and record missing evidence. In a real study, freeze the cited excerpts before distributing the packet. Do not introduce new evidence without recording it.

<a id="appendix-review-packets--p01--watershed-generic-outlet-defined-basin"></a>

#### P01 — Watershed, generic outlet-defined basin

**Inquiry:** What carries precipitation to the outlet?

**Boundary:** Topographic drainage area and water pathways to one stipulated outlet; exclude governance.

**Scope:** Rainfall/runoff event; generic representation, not a specific observational interval.

**Evidence packet:** [USGS, Watersheds and Drainage Basins](https://www.usgs.gov/water-science-school/science/watersheds-and-drainage-basins).

<a id="appendix-review-packets--p02--watershed--outlet-monitor-viewpoint"></a>

#### P02 — Watershed — outlet monitor viewpoint

**Inquiry:** What can a single outlet monitoring site tell us about runoff?

**Boundary:** Outlet observation and upstream drainage contribution; do not equate observed flow with all storage.

**Scope:** Same conceptual rainfall event; upstream conditions unspecified.

**Evidence packet:** [USGS, Watersheds and Drainage Basins](https://www.usgs.gov/water-science-school/science/watersheds-and-drainage-basins).

<a id="appendix-review-packets--p03--international-space-station--orbital-platform"></a>

#### P03 — International Space Station — orbital platform

**Inquiry:** What is the orbital research platform?

**Boundary:** On-orbit modules, integrated hardware and onboard laboratory; exclude ground partner organizations.

**Scope:** Operational period described by NASA; no configuration snapshot.

**Evidence packet:** [NASA, International Space Station Frequently Asked Questions](https://www.nasa.gov/international-space-station-frequently-asked-questions/).

<a id="appendix-review-packets--p04--international-space-station--international-program"></a>

#### P04 — International Space Station — international program

**Inquiry:** How is the program's collaboration organized?

**Boundary:** Partner program, flight crews, operations, launch and training facilities, communication and scientific community.

**Scope:** Program organization described by NASA, not a dated rights matrix.

**Evidence packet:** [NASA, International Space Station Frequently Asked Questions](https://www.nasa.gov/international-space-station-frequently-asked-questions/).

<a id="appendix-review-packets--p05--tcp--normative-protocol-specification"></a>

#### P05 — TCP — normative protocol specification

**Inquiry:** Which abstract communication rules are defined?

**Boundary:** RFC 9293 state and service rules, not a specific host implementation or global internet.

**Scope:** RFC 9293 (2022), documented specification.

**Evidence packet:** [IETF, RFC 9293 — Transmission Control Protocol](https://datatracker.ietf.org/doc/rfc9293/).

<a id="appendix-review-packets--p06--tcp--two-endpoint-connection"></a>

#### P06 — TCP — two endpoint connection

**Inquiry:** What exchanges cross a modeled TCP connection boundary?

**Boundary:** Two modeled endpoints and their transport state; exclude underlying routers and applications.

**Scope:** Nominal connection scenario in RFC; no measured trace.

**Evidence packet:** [IETF, RFC 9293 — Transmission Control Protocol](https://datatracker.ietf.org/doc/rfc9293/).

<a id="appendix-review-packets--p07--landsat-9--orbital-imaging-satellite"></a>

#### P07 — Landsat 9 — orbital imaging satellite

**Inquiry:** What is the imaging capability and its observation boundary?

**Boundary:** Satellite and OLI/TIRS instruments; terrestrial surface observed externally.

**Scope:** USGS mission description, nominal imaging, not telemetry snapshot.

**Evidence packet:** [USGS, Landsat 9](https://www.usgs.gov/landsat-missions/landsat-9).

<a id="appendix-review-packets--p08--yellowstone-wolfelk-interaction"></a>

#### P08 — Yellowstone wolf–elk interaction

**Inquiry:** Which interaction and intervention evidence supports ecological analysis?

**Boundary:** Wolf and prey populations and linked ecological processes; not park authority as a controller.

**Scope:** Post-reintroduction ecological history described by NPS; multiple conditions.

**Evidence packet:** [NPS, Yellowstone Wolf Management](https://home.nps.gov/yell/learn/management/wolf.htm).

<a id="appendix-review-packets--p09--noaa-water-level-station-network"></a>

#### P09 — NOAA water-level station network

**Inquiry:** What does the published data service provide?

**Boundary:** Active/historic station selection and water-level publication; not coastal water itself.

**Scope:** Public service description; stated update interval, not verified data quality.

**Evidence packet:** [NOAA Tides & Currents, water-level station selection](https://www.tidesandcurrents.noaa.gov/stations.html?type=Water+Levels).

<a id="appendix-review-packets--p10--icann--organization-board-and-community"></a>

#### P10 — ICANN — organization, Board and community

**Inquiry:** How are roles and responsibilities differentiated?

**Boundary:** Board, organization and participating community; not technical DNS packet routing.

**Scope:** Public organizational description; no legal adjudication or dated mandate interpretation.

**Evidence packet:** [ICANN, Organization Employee Practices and Resources](https://www.icann.org/employee-practices-resources-en).

<a id="appendix-review-packets--p11--electricity-grid--interconnected-power-network"></a>

#### P11 — Electricity grid — interconnected power network

**Inquiry:** What is the network's physical delivery role?

**Boundary:** Generating and transmission/distribution paths supplying demand; not regulatory bodies.

**Scope:** EIA generic US interconnected-grid overview; no live grid state.

**Evidence packet:** [EIA, Electricity delivery to consumers](https://www.eia.gov/energyexplained/electricity/delivery-to-consumers.php).

<a id="appendix-review-packets--p12--electricity-grid--balancing-authority-function"></a>

#### P12 — Electricity grid — balancing authority function

**Inquiry:** How is supply/demand balancing coordinated?

**Boundary:** Balancing authority's role, demand/generation/transfer inputs; not entire physical network.

**Scope:** Generic operating responsibility described by EIA, no specific control algorithm.

**Evidence packet:** [EIA, Electricity delivery to consumers](https://www.eia.gov/energyexplained/electricity/delivery-to-consumers.php).

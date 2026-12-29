# Axis 2. Composition, substrate, and constitutive elements

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](01-origin-and-genesis.md) · [Next →](03-function-purpose-capability.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-2) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-2) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *What types of entities and mechanisms constitute the system?*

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

**Classification facets:** [2.1 Predominantly physical / material](#21-predominantly-physical--material) · [2.2 Predominantly living or ecological](#22-predominantly-living-or-ecological) · [2.3 Predominantly computational or informational](#23-predominantly-computational-or-informational) · [2.4 Predominantly human or institutional](#24-predominantly-human-or-institutional) · [2.5 Hybrid composition](#25-hybrid-composition)

## Conceptual introduction

Composition concerns what is *in* the system, not how it is arranged ([Axis 6](../layer-b-characteristics/06-architecture-and-topology.md)) or what it accomplishes ([Axis 3](03-function-purpose-capability.md)). A mixed composition is often the defining feature of modern sociotechnical and cyber-physical systems.

Composition asks what kinds of entities, processes and relations constitute the system at the resolution of the inquiry. A railway can be described through steel tracks, electrical infrastructure and vehicles; a service representation instead emphasizes people, schedules, contracts and information. Neither description is automatically more fundamental for every purpose. The material realization of an information system is important for energy consumption, while its symbolic rules are more important for determining whether a message conforms to a protocol.

A substrate is the medium or class of mechanism through which relevant system behavior is realized. It is different from the system's architectural arrangement, intended function, or origin. The labels below identify predominance in the declared scope, not a claim of ontological purity: a digital application is physically implemented, a biological organism also operates through electrical and chemical processes, and an institution is enacted by people and records.

## Scope and distinctions

Specify which aspects are constitutive for the question rather than merely present in the surroundings. Hybrid descriptors require evidence that multiple domains are meaningfully involved in realizing system behavior, not simply that people or computers happen to be nearby. Distinguish individual entities from roles, records, processes or rules; use separate ontology predicates for the relations among them. See [Axis 3](03-function-purpose-capability.md), [Axis 6](../layer-b-characteristics/06-architecture-and-topology.md) and [Axis 7](../layer-b-characteristics/07-boundary-and-coupling.md).

**Cross-axis consistency.** The software running a watershed model is computational; the watershed it represents is not thereby software. Similarly, a human may be an external service operator without being a constitutive part of a narrowly bounded device. Maintain separate model–referent, realization and participation/constitution assertions. An operand in Axis 3 describes what a function acts on, not necessarily what constitutes the system. See the [facet contracts for Axis 2](../../part-4-ontology/semantics/facet-contracts.md#axis-2) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-2).

## Classification hierarchy

**Level 1: Composition and substrate**

### 2.1 Predominantly physical / material

This facet emphasizes material structure and physical processes, such as motion, forces, electrical fields, reactions, heat transfer and fluid flow. These mechanisms often call for dimensionally consistent descriptions and conservation/accounting laws. A physical constituent may be living or controlled by software, and these classifications can coexist; predominance depends on the inquiry and the mechanism being modeled.

#### 2.1.1 Mechanical/structural

**Definition.** Physical structures and mechanisms are characterized principally by geometry, forces, motion, or material load-bearing relations.

A gearbox is organized by gears, shafts, bearings, and load transmission; a bridge is organized by structural members and the paths through which they carry load. These are different mechanical roles within the same broad constituent category. Specify the relevant mechanical or structural components, constraints and interactions. A document describing a bridge is not itself load-bearing, and electrical control can be a separate constituent mechanism even when it drives mechanical motion.

#### 2.1.2 Electrical/electromagnetic

**Definition.** Electrical or electromagnetic processes and structures are central to the system's constitution.

A circuit contains components linked through electrical interactions; a power network connects sources, converters, lines and loads; a radio system uses electromagnetic transmission. The physical substrate includes not only wires but also applicable fields, media and devices. Record the physical electrical constituents and significant interactions, and distinguish electrical energy transfer from symbolic information conveyed by signals. A representation of an electrical network is not itself the physical network.

#### 2.1.3 Chemical/thermal/fluid

**Definition.** Chemical reactions, heat transfer, fluid motion or related material processes constitute the relevant mechanisms.

A chemical reactor transforms species through reactions, a heat exchanger transfers energy between streams, and an atmospheric region exhibits fluid circulation. These domains overlap: reaction rates may depend on temperature and mixing, and flow can transport both chemicals and heat. Identify the relevant material phases, reactions, flows, energy exchanges and operating conditions rather than treating the compound label as a claim that all three mechanisms are present.

### 2.2 Predominantly living or ecological

Living and ecological systems are constituted by biological entities, physiological processes, populations or interactions among organisms and their environment. They obey physical constraints while exhibiting organization at distinct biological levels. A biological model can focus on mechanisms within a cell, competition within a population, or interactions among multiple species; the same system may need qualified labels at several scales.

#### 2.2.1 Molecular/cellular/physiological

**Definition.** Cellular, molecular or physiological processes form the principal biological realization of the system.

A metabolic pathway contains chemical species and reactions coupled by regulatory mechanisms; an organ system integrates tissues, cells and physiological processes. The category is relative to the chosen biological unit: the whole organism may be outside a cell-level inquiry. Record the molecular, cellular or physiological constituents, their roles and the relevant level of organization. A nonliving chemical reactor may imitate aspects of metabolism without being a living cell; do not classify solely by superficial analogy.

#### 2.2.2 Organism/population

**Definition.** Organisms or populations of living organisms are the principal constituents.

A microbial culture can be studied as a changing population; an ant colony as a coordinated set of organisms; an individual organism as an organized living entity. Population membership does not necessarily imply deliberate cooperation or common ownership. Identify the individual or population boundary, relevant species, membership rule and scale; distinguish organism-level state variables from population-level statistics. A sample of organisms in a laboratory may be part of an engineered system but retains its living composition at that level.

#### 2.2.3 Ecological/multi-species

**Definition.** Interactions among multiple species and their environment are central to the identified ecological system.

A food web organizes species through trophic relationships; a microbiome involves interacting microbial populations and host conditions; an ecosystem includes living and relevant nonliving material processes. Identify the species or functional groups, environment and interaction relationships at the chosen spatial/temporal scope. Multiple species in the same container do not by themselves establish the ecological interactions of interest; feedback with the environment and constituent interdependence require evidence.

### 2.3 Predominantly computational or informational

This facet emphasizes symbol manipulation, executable software, representation, knowledge organization, or rule-defined abstract objects. The same software artifact may be classified differently as a running computation, as source code, or as a formal specification. State the level being studied and whether the physical implementation matters to the question. Avoid conflating the abstract object with the hardware or the human institution in which it is used.

#### 2.3.1 Digital/software-executed

**Definition.** Executable digital operations, programs and data structures constitute the system at the computational abstraction level.

An operating system coordinates computing resources; a distributed program processes messages through execution on nodes; an application realizes tasks through instructions and stored states. These activities require physical hardware, but the program logic can often be studied independently of a specific machine. Identify the executable components, data and execution environment that realize the computation. A nonexecuted algorithm specification is a formal object rather than evidence of a running digital system.

#### 2.3.2 Information/knowledge-organizing

**Definition.** Information structures, semantic relationships or knowledge-management arrangements principally constitute the system of interest.

A catalog organizes records and retrieval relationships; an ontology defines domain concepts and typed relations; institutional records maintain representations of events, entities and commitments. Here the focus is on the structure and semantic interpretation of information, not necessarily the algorithms that process it. Specify represented entities, meanings, relationships, provenance and access mechanisms as relevant. A data collection is not automatically an organized knowledge system; the organizing relations must be identified.

#### 2.3.3 Formal/conceptual

**Definition.** A rule-, axiom- or relation-defined abstract object is studied independently of a particular implementation.

A mathematical group is specified by a set and an operation subject to axioms; a logical calculus uses symbols and inference rules. These abstract relations determine its formal properties. Distinguish the abstract system from a computer program implementing operations or a document describing the axioms. State which elements and rules identify the formal object and avoid attributing material properties, energy exchange or actual execution to the abstract referent unless an implementation is separately scoped.

### 2.4 Predominantly human or institutional

Human and institutional systems are organized through agents, roles, activities, norms, authority and shared practices. Physical people, organizational processes and institutional rules are related but ontologically different constituents. The classification should make their relevant contribution explicit rather than reducing them to mere components of a machine or treating a legal entity as identical to its facilities.

#### 2.4.1 Individual/team-centered

**Definition.** Individuals, teams and coordinated interpersonal activity are the constitutionally salient entities and relations.

A project team coordinates tasks through communications, responsibilities and mutual adjustment; a clinical handoff depends on human decisions and interactions. Specify participants, roles, relationships and inclusion criteria rather than simply counting the people present. A person can fulfill several roles, and roles can persist after individuals change. Technical aids may play important hybrid roles, but human presence alone does not establish that an entire technical system should be primarily classified as human-centered.

#### 2.4.2 Organizational/process-centered

**Definition.** Organizational roles, units, workflows and decision processes constitute the principal arrangement being studied.

A government department, enterprise procurement process or hospital operations unit maintains roles, activities, responsibilities and resource allocation over time. The organization may persist while its personnel and buildings change. Record whether the referent is a legal entity, particular process, organizational unit or collaboration, and how roles and processes relate to it. An organizational chart records certain relationships but may omit actual operational and informal interactions.

#### 2.4.3 Institutional/cultural

**Definition.** Recognized rules, institutions, norms and cultural relationships constitute the salient organizing mechanisms.

Legal arrangements define rights and duties; political systems allocate authority; economic and cultural arrangements depend on recognized practices and expectations. Such rules can constrain or enable actions even when individual participants change. Specify relevant actors, norms, authority, acceptance and contested meanings. Distinguish a written rule or idealized institutional model from observed social practice; the existence of a rule does not establish universal compliance or a single shared interpretation.

### 2.5 Hybrid composition

Hybrid classification indicates that mechanisms or constituents from different domains jointly realize significant system behavior. It is more informative to identify the interacting domains and their interfaces than to assign a hybrid label alone. Several hybrid descriptors may coexist; for example, an automated hospital infrastructure can be both cyber-physical and sociotechnical. The principal criterion is meaningful interdependence at the selected scope, not mere colocated objects.

#### 2.5.1 Cyber-physical

**Definition.** Computational sensing, decision/communication mechanisms and physical processes are coupled to realize behavior, often through feedback.

A smart manufacturing cell uses sensors to measure physical motion, computation to generate commands, and actuators to alter the process. The changed physical state can then affect subsequent sensed information or decisions. Identify the measured physical variables, computational elements, communication paths and actuation/interactions. A static spreadsheet describing machinery is not by itself a cyber-physical system; the information and physical process must be relevantly coupled in the actual or specified arrangement.

#### 2.5.2 Sociotechnical

**Definition.** Human, organizational and technical constituents jointly realize system performance through interacting roles, rules and mechanisms.

Air traffic coordination depends on communication equipment, data, procedures, operators, and institutional responsibilities. Technical reliability alone cannot determine outcomes when human decisions and coordination are significant. Record which actors, practices, authority relationships and technical components are constitutive, their interfaces, and evidence of joint contribution. The presence of a user near a machine does not necessarily establish a sociotechnical classification for a narrowly scoped internal component; it may be appropriate for the broader service.

#### 2.5.3 Bioengineered/ecotechnical

**Definition.** Biological or ecological processes are intentionally integrated with technical interventions.

A bioreactor combines living organisms with engineered vessels, sensing and regulation; an engineered wetland uses ecological processes shaped by deliberate design to perform treatment. The technical arrangement affects biological activity and may rely on that activity for its function. Identify both biological mechanisms and relevant technical interventions; distinguish actual interactions from intended design. A naturally occurring ecosystem located next to infrastructure is not automatically bioengineered or ecotechnical.

#### 2.5.4 Multi-domain hybrid

**Definition.** Constitutive behavior spans several meaningful material, biological, informational, technical, human or institutional domains.

A smart-city mobility service can depend on physical transport assets, networked computation, users, operators, organizations and governance. The broad label is useful where more than one specific hybrid mechanism matters. Name the domains and interactions rather than using it as an unrestricted catch-all; assess whether narrower classifications also convey important properties. A broad inventory spanning several domains alone does not establish strong coupling, integration or common governance.

### Classification guidance

Record the constituency and abstraction level for each label. An automated warehouse may be mechanical/structural for its conveyor, digital/software-executed for its routing program, cyber-physical for the connected sensing/actuation mechanism, and sociotechnical for the operation including staff and rules. Do not simply count parts of different types or infer a hybrid category from one incidental component. If predominance is needed, state a defensible criterion such as relevance to the inquiry, not an invented universal percentage.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Multiple constituent types](#multiple-constituent-types) · [Typed attributed multigraph](#typed-attributed-multigraph) · [Physical and computational dynamics](#physical-and-computational-dynamics) · [Measured composition share](#measured-composition-share)

### Multiple constituent types

**Intuition.** A constituent can be described in several valid ways without requiring us to choose exactly one kind. For example, a sensor assembly may have both physical and information-processing aspects, provided the labels refer to the same scoped entity and their meanings are clear.

Let the element set be $E$ and let $K$ be a controlled vocabulary of constituent kinds. Because some elements may have multiple roles, use a typed relation rather than forcing an exclusive partition:

<a id="axis-02-formula-01"></a>

$$
\tau:E\longrightarrow\mathcal{P}(K),\qquad \tau(e_i)\subseteq K.
$$

**How to read it.** $E$ is the set of constituents; $e_i$ is one of them. $K$ is the vocabulary of kinds. $\mathcal P(K)$ means the power set: the collection of all subsets of $K$, including the empty set. The arrow says the typing function $\tau$ returns a subset of kinds for each element, and $\subseteq$ allows any such subset. It does not return a numerical amount.

**Illustration.** With vocabulary physical, digital and human, a particular embedded sensing device might receive the first two tags at a chosen resolution; an operator might receive human. Recording a role such as “approver” is a separate assertion unless that role is explicitly part of the typing vocabulary.

**Use and limits.** A multi-valued type assignment handles overlap without treating a hierarchy as a partition. An empty assigned set might mean no supported tags have been recorded, not that the constituent has no nature. Enforce restrictions in the vocabulary and evidence record, not by assuming each tag is mutually exclusive.

### Typed attributed multigraph

**Intuition.** Drawing a line between two components tells us very little until we say what the line means. A useful mixed-system representation can preserve different relations between the same pair and also record relevant properties of each object or relation.

A more operational representation is a *typed attributed multigraph*:

<a id="axis-02-formula-02"></a>

$$
G=(V,\{R_k\}_{k\in K_R},\tau,\alpha),
$$

where $V$ holds identifiable elements, $R_k$ are different relation families (e.g., power, data, responsibility, physical contact), $\tau$ assigns types, and $\alpha$ stores attributes including location, mass, owner, operating mode, or interface standard. Distinguishing relation types avoids collapsing all links into an undefined “connection.” This mathematical object is a **model** of composition and interactions, not a proof that everything in the world can be reduced to a graph.

**How to read it.** $G$ names the graph model; $V$ is its vertex or element set; $K_R$ indexes relation kinds, and $R_k$ collects relations of kind $k$. $\tau$ supplies types; $\alpha$ assigns attributes, meaning recorded properties. A multigraph can retain multiple edges (or distinguish multiple relation instances) rather than merging their meanings. The parentheses assemble the ingredients of a representation; they do not express multiplication.

**Illustration.** Between a warehouse robot and its dock, a graph may record a physical charging connection, a data exchange, and a distinct maintenance dependency. Attributes could include charging capacity and message latency, each with its own units. Removing the data link need not remove the physical connection.

**Use and limits.** Choose node granularity, edge direction, relation semantics and evidence before applying graph analysis. A graph is a representation of a selected constitution and interaction layer, not a complete ontology or proof of actual causal influence. More expressive relations can require reification or other representation choices.

### Physical and computational dynamics

**Intuition.** A digital controller changes its internal decisions at particular update times while the physical process may evolve between updates. A coupled model must explain how measurements reach computation and how decisions affect physical behavior.

For physical–computational coupling, a two-domain dynamical model can take the form:

<a id="axis-02-formula-03"></a>

$$
\dot{x}_{p}=f_p(x_p,x_c,u_p,d_p),\qquad
x_{c,k+1}=f_c(x_{c,k},y_{p,k},u_{c,k}),
$$

with $x_p$ continuous physical states and $x_c$ sampled computational/controller states. The interface must specify sampling, timing, sensor noise, actuation, and unit conversion. A hybrid model is justified only where those cross-domain mechanisms affect the answer.

**How to read it.** $\dot x_p$ is the rate of change of the physical state $x_p$ (units of state per time). $x_c$ represents controller state; $f_p$ expresses the physical evolution influenced by controller state, physical input $u_p$ and disturbance $d_p$. $x_{c,k+1}$ is the controller state at the next update; $f_c$ computes it from the current state $x_{c,k}$, sampled physical output $y_{p,k}$ and controller input $u_{c,k}$. Continuous time and the update index $k$ require an explicit timing interface.

**Illustration.** In a hypothetical tank, a pump adds 3 litres per minute and a drain removes 2. While the pump is on, the level's volume increases by 1 litre per minute. A controller reading 9 litres at a sampling instant may switch the pump on until a later reading passes its threshold. The tank evolves between readings; the code updates only at those readings.

**Use and limits.** This is a family of hybrid modeling forms, not a complete simulation. Specify sensor and actuator mappings, hold behavior, delays, thresholds and operating region. Continuous and digital models alone may omit the interface at which failures occur.

### Measured composition share

**Intuition.** To say a system is “60% digital” or “mostly mechanical” is meaningful only if we say what we are counting. A share based on mass is different from a share based on acquisition cost or staff effort.

A *composition share* is only legitimate when the counted resource is explicit, for example:

<a id="axis-02-formula-04"></a>

$$
w_k=\frac{\sum_{i:\,k\in\tau(e_i)}m_i}{\sum_{i\in E}m_i},
$$

where $m_i$ is a well-defined nonnegative measure such as mass or cost. With overlapping type tags, shares may sum to more than one unless an exclusive allocation rule is used. This is not a general measure of how “biological” or “social” a system is.

**How to read it.** The denominator adds the selected measure $m_i$ over the constituent set $E$. The numerator adds that same measure only for elements carrying kind $k$ in $\tau(e_i)$. The colon in the sum denotes “for indices satisfying the condition.” $w_k$ is a dimensionless fraction if numerator and denominator use the same units and the total is positive. The use of $i\in E$ in the denominator is shorthand for indexing the elements of $E$.

**Illustration.** An assembly consists of a mechanical frame costing 600 units, a combined sensing/compute module costing 300, and other equipment costing 100. If the module is tagged both physical and digital, its cost contributes to both of those tag totals; the digital share is $300/1000=0.30$. Summing all overlapping shares can count costs twice.

**Use and limits.** Specify an additive, consistently measured resource and period, avoid nested double-counting of elements, and state how shared resources are attributed. This is a resource-accounting ratio, not an intrinsic measure of a system's domain.

## Analytical implications and related axes

**Caveats.** All software has a physical implementation, but calling software “digital” is a useful abstraction. Composition tags are selected at the relevant descriptive resolution, rather than claiming mutually exclusive physical substances.

**Analytical implications.** Composition informs physical fidelity requirements, applicable conservation laws, interface types, validation evidence, and disciplinary expertise. Mixed systems may need coupled simulation, human factors analysis, and explicit interfaces between models.

A composition profile should describe *what constitutes a system at a chosen resolution*, while making clear whether the elements are physical objects, information structures, roles, or representations. Consider a hospital medication service: staff, facilities, drug inventory, clinical software, regulations, patient data, and handoff routines all matter, but they do **not** occupy the same ontological category. A human clinician is an individual and may enact several roles; a drug database is information instantiated in infrastructure; a regulation is a normative constraint; a workflow is a process rather than a component in the same sense as a syringe pump.

Three distinct questions should be recorded: **(i) membership/constitution:** which elements participate or form part of the system; **(ii) substrate:** by which physical or informational mechanisms the elements are realized; and **(iii) interaction mechanism:** how different substrates influence each other. This prevents the mistaken inference that a software-defined system has no physical realization, or that every information flow is automatically a material flow. Composition is often heterogeneous and context-dependent; percentages of “technical” and “social” components are rarely meaningful until a measurement denominator is chosen.

**Cyber-physical** and **sociotechnical** should be treated as overlapping descriptors. An automated medical device may be cyber-physical because computation and sensing regulate a physical process, and sociotechnical because human operators, protocols, and organizational decisions affect its safe use. Similarly, a biological control mechanism inside an engineered bioreactor is bioengineered without ceasing to obey biological dynamics.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** For an autonomous warehouse, distinguish mechanical assets, power distribution, sensor/compute infrastructure, personnel, operational policies, and external transportation systems. Then model the interfaces connecting them: power and commands to vehicles, radio communications, human approvals, and inventory records. The choice of coupled simulation follows the *cross-domain mechanisms*, not merely the presence of diverse parts.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| An algorithm is physical because it runs on hardware, so digital is not a useful descriptor. | Distinguish the abstract artifact, executing process and physical realization; classify the relevant referent at the stated resolution. |
| A system with humans and computers nearby is necessarily sociotechnical. | The constituents must participate meaningfully in the scoped behavior; external interaction is not constitution. |
| The percentage shares of all constituent kinds must total 100%. | Overlapping types may double count a chosen measure; name an additive denominator and allocation rule. |

## Minimum classification record

**Record at minimum:** element kinds, role-versus-type distinctions, representation/physical-realization links, interface types, lifecycle configuration, and boundaries for each composition claim.

## References

References: \[[R3](../../part-5-references/23-bibliography.md#r3), [R12](../../part-5-references/23-bibliography.md#r12), [R17](../../part-5-references/23-bibliography.md#r17), [R23](../../part-5-references/23-bibliography.md#r23)\].

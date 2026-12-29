# Axis 6. Architecture, topology, and organization

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](05-scale-and-aggregation.md) · [Next →](07-boundary-and-coupling.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-6) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-6) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *How are constituent elements arranged, connected, and allocated functions or responsibilities?*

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

**Classification facets:** [6.1 Decomposition and modularity](#61-decomposition-and-modularity) · [6.2 Connectivity/topology](#62-connectivitytopology) · [6.3 Functional and decision allocation](#63-functional-and-decision-allocation) · [6.4 Interface and integration pattern](#64-interface-and-integration-pattern)

## Conceptual introduction

This axis addresses structural relationships. It includes physical geometry, logical topology, function allocation, information and authority flows, and modular boundaries. **Architecture need not coincide with physical placement**: a geographically distributed network can have centralized logical control.

Architecture describes the significant elements of a system, their organization, relationships, interfaces and allocation of functions or decision roles. Topology is a more specific notion: where adjacency or connectivity matters, topology describes which elements are connected under a chosen representation, independently of some details such as physical distance. A railway network, an organizational reporting structure and a data service can have different kinds of relationships even when their diagrams appear graphically alike.

A modular product can be physically compact; a geographically distributed digital service can be governed centrally. Architecture therefore requires stating which layer is being described (physical placement, data, computation, functional allocation, authority, or their combination). Structure influences potential paths of material, energy, information or action, but the presence of a path does not establish actual flow, causal effect or decision rights.

## Scope and distinctions

Architecture differs from the nature of constituents [Axis 2](../layer-a-identity/02-composition-and-substrate.md), the level of decomposition [Axis 5](05-scale-and-aggregation.md), interaction strength and exchange [Axis 7](07-boundary-and-coupling.md), and regulation/authority [Axis 10](10-control-and-governance.md). The classifications below may overlap: a system can be layered, modular and hierarchical, and its physical network may be radial while its information network is a mesh. Specify node/edge semantics, viewpoint, direction, layer and scope.

**Cross-axis consistency.** For 6.3, name the domain: computation, data, functional allocation or decision authority. One service can execute in distributed fashion under a single authority. In 6.4 distinguish the designed integration contract (e.g., replaceability at an interface) from the observed or modeled consequence of an interruption (7.3); a loose message-based interface can be indispensable during a mission. Graph properties are not evidence of actual flow, dependence or authority without corresponding claims. See the [facet contracts for Axis 6](../../part-4-ontology/semantics/facet-contracts.md#axis-6) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-6).

## Classification hierarchy

**Level 1: Architecture and organization**

### 6.1 Decomposition and modularity

Decomposition partitions or organizes a system into significant groupings, while modularity concerns the independence of development, change, replacement or reasoning made possible by internal organization and interfaces. Layering and hierarchy are organizing arrangements, not guaranteed signs of replaceability or low coupling. Identify the relevant decomposition, what functions and dependencies are localized, and how interfaces are specified or tested.

#### 6.1.1 Monolithic/integral

**Definition.** Functions are realized in an integral arrangement with substantial shared constituent mechanisms or internal dependencies.

A compact integrated machine may allocate several functions to the same tightly integrated hardware; a software process may share internal state rather than expose independently deployable modules. Such integration can reduce mass or coordination overhead, but a change may require broader redesign or retesting. Specify which functions share mechanisms, interface boundaries and effects of change. Monolithic/integral is relative to decomposition: even an integral assembly contains elements, and one physical casing does not necessarily prove monolithic software design.

#### 6.1.2 Modular

**Definition.** Functions or constituents are grouped into units with defined interfaces and meaningful independence for specified changes or uses.

Modular avionics can use standardized electrical and data interfaces to enable replacement of qualified units; software modules can be changed under maintained contracts. The label is about a degree of separability, not the mere presence of named boxes. Identify interfaces, allocated functions and tolerated change; demonstrate actual compatibility and independent testing or replacement where claimed. Modular systems may still be strongly coupled by shared resources, tight timing or common failure mechanisms.

#### 6.1.3 Layered/stratified

**Definition.** Elements or functions are arranged into distinct functional or abstraction strata with specified inter-layer relationships.

A communication stack separates lower-level transmission from higher-level messaging; an organizational or control architecture may separate strategic and operational functions. Layers can constrain how functions depend on neighboring or lower strata, enabling reasoning at different abstraction levels. State what makes each stratum distinct and what crosses it. Layered is not necessarily a parent–child physical decomposition, and cross-layer optimization, exceptions and feedback may create dependencies.

#### 6.1.4 Hierarchical/nested

**Definition.** Elements or decision responsibilities are organized through nested parent–child, containment or supervisory relationships.

A product decomposition contains assemblies and subassemblies; a reporting structure allocates supervision across organizational levels. The relationships may be physical part-of, functional decomposition or authority; they must not be conflated. Record nodes, relation type, levels and whether multiple parents or cross-links are allowed. A hierarchy need not be a strict rooted tree across all interfaces; communication and secondary dependencies may create additional networks.

### 6.2 Connectivity/topology

Connectivity describes pathways in a graph representation. A node is a chosen element; an edge is a specified relationship such as a material link, data channel or dependency. A topology label is meaningful only for that relation, direction, scope and resolution. Physical layout and logical topology can differ. The labels concern structural pathways, not measured flow, available capacity or proven fault tolerance.

#### 6.2.1 Linear/serial

**Definition.** Relevant nodes or processing stages are connected in a predominant sequence.

A simple pipeline or assembly line routes material through successive stages. A serial data process may pass results from one stage to the next. Identify sequence, flow/dependency direction and exceptions such as bypasses, parallel steps or feedback. Serial topology can create dependencies on upstream stages but bottlenecks and interruption consequences require rate, buffer and operating evidence. Do not apply the term merely because no parallel links appear in an incomplete diagram.

#### 6.2.2 Hub-and-spoke/star

**Definition.** Peripheral nodes are linked mainly through one or more identified central exchange or coordination hubs.

A hub-and-spoke dispatch architecture routes communications through a center; a transfer network relies on a central interchange. Define the hub and relevant link types, and whether peripheral nodes can also interact directly. A central node can simplify coordination but may create concentration of dependency; availability, redundancy and capacity must be assessed separately. Topological centrality does not prove centralized legal authority or ownership.

#### 6.2.3 Mesh/peer-to-peer

**Definition.** Nodes have multiple alternative or peer-to-peer relationships rather than relying exclusively on a single hub.

A mesh communication network may offer several paths between nodes; peers in a data system can exchange information directly. A mesh need not be fully connected; peer-to-peer can describe the interaction role even when not every pair communicates. Record actual and permissible links, direction and path availability. Multiple paths are potential alternatives, not a guarantee of resilience if they share power, software, routing constraints or other common dependencies.

#### 6.2.4 Tree/radial

**Definition.** The specified graph has a branching, tree-like or radial connectivity pattern, without loops for the stipulated tree representation.

A radial distribution feeder branches from a source toward downstream loads; a strict rooted tree has unique paths under the corresponding undirected representation. Specify edge set, direction, actual switch configuration and what is excluded. A physical network can contain additional normally open links that change the active topology when switched. Tree-like organization at one layer does not imply a loop-free graph across all auxiliary information or control relationships.

#### 6.2.5 Multilayer/multiplex

**Definition.** Several relation-specific networks overlap or interact across a common or linked set of entities.

A transport system has physical movement corridors, communication links, and organizational authority relations; each layer is meaningful in its own terms. A multiplex graph can represent different relation types among the same nodes, while a multilayer graph can also represent layers with distinct node sets and inter-layer connections. Specify layer and edge semantics and mappings. Collapsing layers may misrepresent available paths or combine incomparable weights; overlay does not itself establish causal coupling.

### 6.3 Functional and decision allocation

Functional and decision allocation concerns where computation, activities, information, and authority are situated and how they are distributed. Centralization is always centralization *of something*. Physical placement, execution allocation, data control, and institutional decision rights can differ. Record the specified domain and scope, identify who can act or decide, and use overlapping labels when distinct allocation dimensions justify them.

#### 6.3.1 Centralized

**Definition.** A specified function, decision right, data resource or processing responsibility is concentrated in a stated center.

A centrally scheduled railway may have one coordinating timetable authority while infrastructure and drivers are geographically dispersed. A data system may use a central store despite distributed user interfaces. Identify what is centralized, the center, scope and exceptions or delegated responsibilities. Centralized topology may be relevant but is not sufficient evidence of governance or functional concentration. Concentration effects on efficiency and dependency require separate assessment.

#### 6.3.2 Decentralized

**Definition.** Decision authority or operational responsibilities are allocated among several relatively independent loci with defined scopes.

Local water utilities may independently manage local asset decisions while coordinating certain regional objectives; autonomous departments may have delegated decision domains. Specify the decisions or activities allocated locally, accountability and constraints from common authority. Delegation can be conditional and partially centralized. Decentralized authority does not necessarily imply distributed execution or a mesh topology; one centrally hosted software platform may support locally made decisions.

#### 6.3.3 Distributed

**Definition.** Realization of a specified function, computation or activity is spread across multiple nodes or locations.

A distributed computation executes subtasks on networked machines; a service's delivery can be geographically distributed across facilities. The distinctive claim is about allocation of work or implementation, not governance. State the function, participating nodes, coordination and evidence of distributed realization. A central authority may own or direct all nodes. Simply having multiple locations does not establish that a relevant function is distributed rather than replicated or performed at one center.

#### 6.3.4 Federated

**Definition.** Semi-independent domains interoperate through agreed interfaces, standards or coordination arrangements while retaining defined local authority.

Federated data repositories may remain under local management while sharing access conventions and aggregate queries; independently governed organizations may cooperate through agreements. Identify the domains, retained authority or responsibility, common standards and coordination mechanisms. Federation is stronger than arbitrary distribution because domain boundaries and compatibility agreements matter. It can include a shared coordinator without making it a unitary centrally managed system.

### 6.4 Interface and integration pattern

Integration patterns describe how constituents interact and are assembled or operated together through interfaces. They concern contract stability, synchronization, dependencies, substitutability and interoperability. Specify the interfaces and mechanisms rather than inferring integration merely from topology or the fact that two products are purchased together. Integration properties can differ from coupling outcomes under disturbances (Axis 7).

#### 6.4.1 Tightly integrated

**Definition.** The interface or integration arrangement involves significant interdependencies, synchronized interaction or shared realization constraints. Such organization need not be deliberately designed. Realized perturbation dependence is assessed separately under Axis 7.

A tightly coordinated robotic assembly line may require precise timing among controllers and machines; an integrated process module may share sensors, resources or configuration state. Identify constraints, interface timing, shared dependencies and coordination requirements. Tight integration can enhance performance and coordination while complicating independent updates or fault containment. Its consequences depend on actual perturbation response and buffering, not solely on the number of interface connections.

#### 6.4.2 Loosely integrated

**Definition.** Constituents interact through sufficiently stable interfaces that retain specified forms of partial operational or implementation independence.

A message-based service may accept requests through a defined contract and allow clients to continue temporarily while the provider updates independently. A modular device can rely on standard mechanical and electrical interfaces. Specify which changes or interruptions can be accommodated, compatibility constraints, buffering and evidence of independence. Loose integration does not imply absence of reliance on a critical service, and independence may only persist within a limited interval.

#### 6.4.3 Service-oriented/event-driven

**Definition.** Interactions are organized through published service contracts and/or event notifications with defined semantics.

A service-oriented arrangement exposes operations through interfaces; an event-driven arrangement reacts to notifications as state changes occur. These patterns may coexist but are different: a request–response service need not be asynchronous, and an event may be processed within an integral application. Identify contract or event semantics, coupling, delivery/order guarantees, and participants. Published interfaces do not inherently ensure low dependency, correct interoperability or decentralized governance.

#### 6.4.4 Heterogeneous interoperating

**Definition.** Constituents with differing technologies, domains, ownership or semantics interact through mechanisms that establish relevant interoperability.

A regional health-information exchange may coordinate different record schemas, organizations and communication systems through translation and agreements. Identify which differences matter, protocol/data mappings, semantic alignment, rights, and evidence of successful interactions under intended conditions. Coexistence or physical connection alone is not interoperability; incorrect interpretation may defeat a technically successful transmission. Heterogeneous interoperability can be tightly or loosely integrated and needs explicit evaluation.

### Classification guidance

For a regional grid-monitoring arrangement, record the physical network, data pathways, computation allocation and governance as separate structural views. A radial feeder (6.2.4), mesh information network (6.2.3), distributed measurement functions (6.3.3), centralized aggregation (6.3.1), and federated asset responsibilities (6.3.4) may coexist without contradiction. Avoid deriving authority, interaction strength or resilience from a diagram alone. The following graph and matrix representations are models of named relations, not complete descriptions of every layer.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Binary adjacency matrix](#binary-adjacency-matrix) · [Network incidence and node balance](#network-incidence-and-node-balance) · [Design structure matrix](#design-structure-matrix) · [Graph connectivity through the Laplacian](#graph-connectivity-through-the-laplacian)

### Binary adjacency matrix

**Intuition.** A network diagram can be turned into a table of which nodes connect to which. This makes the intended direction and meaning of a connection explicit for computation.

A simple adjacency representation is:

<a id="axis-06-formula-01"></a>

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

### Network incidence and node balance

**Intuition.** Whereas adjacency asks which nodes connect, incidence associates each particular link with its source and destination. For a flow network this shows where a transfer removes stock and where it adds stock.

Define an incidence matrix $B\in\{-1,0,1\}^{n\times m}$ with one $-1$ at a directed edge's source and one $+1$ at its target. Then network flows $q$ contribute to node balances as:

<a id="axis-06-formula-02"></a>

$$
\dot{x}=Bq+s,
$$

where $s$ captures boundary exchange and local generation/consumption. This form is powerful for conserved quantities but is not a valid conservation law for every governance or causal relation.

**How to read it.** $x$ is the vector of stored node quantities; $q$ contains edge rates and $s$ net local or boundary source/sink rates. $B$ has one column per modeled directed edge and rows for nodes. Each ordinary edge has a negative entry at the source and a positive entry at the target; multiplying by $q$ sums those signed rates. $\dot x$ is the resulting rate, using consistent units.

**Illustration.** Three tanks form A→B→C, carrying 5 and 2 litres/minute respectively. With no external exchanges, A loses 5, B gains $5-2=3$, and C gains 2 litres/minute. The net change is zero. A boundary input of 1 to C makes total change 1.

**Use and limits.** This is a network balance for an appropriately conserved or accounted quantity, analogous to [Axis 3](../layer-a-identity/03-function-purpose-capability.md). Capacity, constitutive flow laws and initial stocks are additional conditions; a signed incidence matrix alone cannot predict actual rates or represent all social dependencies.

### Design structure matrix

**Intuition.** Architectural coupling is not always a physical connection. A design structure matrix can record which element requires another element's interface, making redesign or coordination dependencies visible.

A simple *engineering coupling inventory* uses a design structure matrix $D$:

<a id="axis-06-formula-03"></a>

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

### Graph connectivity through the Laplacian

**Intuition.** In a symmetric network, it is possible to ask whether every node can reach every other by some path. The Laplacian translates that question into a property of a matrix.

For an **undirected** nonnegative weighted connectivity graph, $L=D_{\mathrm{deg}}-W$ is its Laplacian. Its second-smallest eigenvalue $\lambda_2(L)$ is positive when the graph is connected:

<a id="axis-06-formula-04"></a>

$$
\lambda_2(L)>0\quad\Longleftrightarrow\quad G\text{ is connected},
$$

under these assumptions. This is a structural connectivity indicator, **not** a general measure of operational resilience: capacities, loads, direction, and dependencies may dominate failure outcomes. \[[R25](../../part-5-references/23-bibliography.md#r25)\]

**How to read it.** $W$ is the symmetric matrix of weights of links; $D_{\mathrm{deg}}$ is a diagonal matrix containing each node's sum of incident weights. $L=D_{\mathrm{deg}}-W$ is the graph Laplacian. An eigenvalue is a scaling factor for a special direction that the matrix maps into that same direction. For an undirected graph with at least two nodes and connectivity defined by positive-weight links, $\lambda_2(L)$ is its second-smallest eigenvalue. The double arrow means each side implies the other under those assumptions.

**Illustration.** Two nodes joined by one edge of weight 2 have Laplacian rows $(2,-2)$ and $(-2,2)$. Equal node values are mapped to zero (eigenvalue 0); opposite node values $(1,-1)$ are mapped to $(4,-4)$ (eigenvalue 4). The second eigenvalue is positive, and the nodes are connected. With no positive-weight link both eigenvalues are zero.

**Use and limits.** This is an exact structural criterion in the stated graph setting, not a blanket resilience or safety test. Link units, weights, direction, common-cause loss and capacity constraints require separate treatment.

## Analytical implications and related axes

![Contrasting star, hierarchy, mesh and modular network topologies.](../../img/axes/07-network-topologies.png)

*Figure 7. Illustrative network topologies. Different structural layers may have different topologies; graph edges alone establish neither actual flows nor decision rights.*

**Caveats.** “Centralized,” “distributed,” and “federated” may refer to computation, data, decision authority, ownership, or physical layout. Always specify the **domain of centralization**. A system can be physically distributed, logically centralized, and institutionally federated simultaneously.

**Analytical implications.** Use architecture models and interface control documents for engineered systems; graph/network measures for connectivity; fault trees or dependency graphs for failure propagation; process maps or organizational network analysis for enterprises.

An architecture should capture **elements, their assigned functions, interface specifications, and organizing principles**. A topology diagram shows who is connected; it does not necessarily say what crosses the interface, how authority is assigned, or which quality attributes the structure supports. Three different network layers may coexist: physical resource flows, informational communication, and organizational decision rights. Treating these as one graph can conceal dependencies or suggest links that do not exist.

**Modularity** concerns the possibility of changing or replacing a part without unacceptable redesign elsewhere. It depends on interface stability, semantic compatibility, coupling intensity, timing, and configuration governance—not simply on the presence of boxes in a diagram. **Redundancy** also requires more than multiple components: duplicated modules sharing the same power supply or software defect may fail together. **Distributed** computation does not entail distributed authority, and **federated** governance does not require a mesh topology. Always qualify which architectural layer is being described.

Architecture also has an **allocation** dimension. Functions may be assigned to physical components, software services, humans, or combinations of all three. An allocation may be logical before implementation and may change over time. Effective comparison of alternatives thus needs a consistent function and requirement baseline, not merely a choice between pictures.

For directed interactions use an attributed graph $G=(V,E,w,\tau)$ where $\tau(e)$ names the relation type and $w(e)$ provides a meaningful property such as capacity or latency. For a graph of $n$ nodes, the weighted adjacency matrix $W$ has entries $W_{ij}$ representing an explicitly defined directed relation from $i$ to $j$; weights for energy, communication, and authority cannot be freely mixed.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** A grid-monitoring architecture may have geographically distributed sensors, a centrally aggregated data platform, local protective relays, and multiple regulatory owners. Map the four structures separately; then trace the event path from fault detection to relay action and operator awareness, recording latency and common-cause dependencies.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A star diagram implies centralized governance. | Topology describes the selected relation layer; decision rights and ownership require separate claims. |
| A loose interface means disruptions cannot propagate strongly. | Specified contract replaceability and actual mission dependence differ (Axis 7). |
| Redundant components necessarily improve mission reliability. | Shared dependencies, actual success logic and failure correlations matter (Axis 12). |

## Minimum classification record

**Record at minimum:** architecture viewpoint, element/interface types, functional allocations, organizational rights, relevant graph layers, failure domains, timing requirements, and architecture decision rationale.

## References

References: \[[R9](../../part-5-references/23-bibliography.md#r9), [R12](../../part-5-references/23-bibliography.md#r12), [R23](../../part-5-references/23-bibliography.md#r23), [R25](../../part-5-references/23-bibliography.md#r25)\].

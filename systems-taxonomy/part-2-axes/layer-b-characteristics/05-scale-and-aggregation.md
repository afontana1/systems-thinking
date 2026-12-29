# Axis 5. Scale, aggregation, and level of resolution

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](../layer-a-identity/04-engineering-context.md) · [Next →](06-architecture-and-topology.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-5) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-5) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *At what level of organization, extent, and timescale is the system being considered?*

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

**Classification facets:** [5.1 Structural/organizational aggregation](#51-structuralorganizational-aggregation) · [5.2 Spatial extent](#52-spatial-extent) · [5.3 Temporal scale](#53-temporal-scale) · [5.4 Multiplicity and density](#54-multiplicity-and-density)

## Conceptual introduction

“Scale” is not a single ladder. At minimum distinguish **structural aggregation**, **spatial extent**, **temporal horizon**, and **population/network scale**. A small physical device can be deeply complex; a geographically large system can be centrally managed and behaviorally simple under some questions.

Scale answers several questions rather than placing systems on a single ladder from small to large. A cell, an organism and a region can each be regarded as a whole at different levels of decomposition and may occupy very different spatial areas, timescales and populations. An individual pump can be analyzed as a system of interacting mechanical and electrical components, as a subsystem within a station, or as one of many devices aggregated in a regional service.

Resolution is the amount of detail retained in the description. Aggregation combines finer constituents, variables or relationships into coarser ones, such as replacing records for individual customers by average monthly demand. The simplification may capture a total well while hiding peak demand, bottlenecks or local failures. Hence the appropriate scale is the scale needed to answer the inquiry with adequate accuracy; scale influences but does not determine complexity or controllability.

## Scope and distinctions

Structural/organizational aggregation, geographic extent, temporal horizon and multiplicity require distinct qualifiers. Count of nodes is not density of edges; a structurally small system may have highly interconnected parts. Coarse-graining or aggregating a representation does not physically combine its referents. Relate level and boundary selection to [Axis 4](../layer-a-identity/04-engineering-context.md), [Axis 6](06-architecture-and-topology.md) and [Axis 8](08-dynamics-and-behavior.md); see [Axis 9](09-complexity-and-emergence.md) for cross-scale behavioral complexity.

**Cross-axis consistency.** Record actual spatial extent, reference level, process timescale, study horizon, counts and density convention separately. Density is a quantitative property rather than an explicit Level 3 category here. A complex graph does not measure physical area, and multiscale structure does not automatically establish cross-scale behavioral complexity (9.1.4), hierarchy of command (10.1.4), or engineering SoS (4.4). See the [facet contracts for Axis 5](../../part-4-ontology/semantics/facet-contracts.md#axis-5) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-5).

## Classification hierarchy

**Level 1: Scale and aggregation**

### 5.1 Structural/organizational aggregation

Structural or organizational aggregation identifies what is treated as an element and what is treated as a whole relative to a stated system boundary and decomposition. Each element could itself be a system under another inquiry. A decomposition may concern physical parts, functional modules or organizational membership; distinguish these relations rather than treating hierarchy as automatic ontological subclasshood. A high level of aggregation does not itself establish independently managed constituents.

#### 5.1.1 Part or element

**Definition.** An entity is treated as an individual part, constituent or elemental unit at the selected level of analysis.

A circuit analysis may represent a resistor by a resistance value; a workflow analysis may represent an individual worker through a defined role; a tissue model may track individual cells. An elemental abstraction ignores internal details unless they affect the inquiry. Identify the parent scope, chosen granularity, kind of relation and omitted internal mechanisms. Element does not mean indivisible in reality, or that a person has the same ontology as a physical part.

#### 5.1.2 Assembly/module/subsystem

**Definition.** A grouping of constituents is treated as an assembly, module or subsystem within a broader defined arrangement.

A flight-control module groups sensing, computation and interfaces; an organ contains interacting tissues; a project team coordinates activities within an organization. A grouping may be based on structure, function or responsibility. State the parent, internal constituent roles, interface and grouping criterion. An assembly need not be replaceable like a deliberately modular design; a subsystem can be studied as a system in its own right and need not possess independent management.

#### 5.1.3 Integrated system

**Definition.** A specified collection of interacting constituents is analyzed as an integrated system with whole-level behavior.

An aircraft, organism or operating business unit can be examined through a coordinated whole with distinct relationships and capabilities. Integration is relative to the chosen scope and does not imply a rigid physical enclosure or uniform central control. Record the internal and external boundaries, organizing relationships, relevant whole-level behavior and interface dependencies. Independent constituent system status is a separate assessment; integrated system is not a claim that it is at the highest possible level.

#### 5.1.4 System of systems/ecosystem

**Definition.** A higher-level arrangement comprises interacting constituent systems (which may form an ecosystem); this alone does not establish engineering SoS status, which requires evidence of operational and managerial independence under 4.4.

Regional infrastructures, market networks and ecological communities can have whole-level interactions among constituent organizations, services or populations. Distinguish an ecological or broader multi-system aggregate from an engineering SoS, which requires evidence of operational and managerial independence under Axis 4. Record the participating systems and relation types, coordination or interaction mechanism, and chosen scale. Mere large size, geography or number of subsystems is insufficient for SoS classification.

### 5.2 Spatial extent

Spatial extent identifies the physical domain or distribution of relevant phenomena, as measured by distance, area, volume, geographic coverage or spatial resolution. The category thresholds are relative to the inquiry: a room is local in a regional analysis but large compared to a nanoscale investigation. Logical networks and remotely distributed services can have a different physical extent than their functional scope. Name the region, units and inclusion rule.

#### 5.2.1 Micro/local

**Definition.** Spatial inquiry concerns a microscopic or comparatively local region at the stated reference scale.

A molecular motor is microscopic; a sensor cluster within a room is local relative to a campus monitoring system. These are different absolute sizes under a relative grouping. Identify length, area or domain and the comparison scale; specify whether the measurements or model resolve local features or only aggregates. A local event may create regional effects; local spatial extent does not imply weak environmental coupling or small complexity.

#### 5.2.2 Facility/community/regional

**Definition.** Spatial inquiry concerns a facility, community or region whose coverage matters to the analysis.

A factory encompasses multiple production areas; a municipal network serves neighborhoods and crosses facility boundaries. Name the actual geographic or facility extent, population served and granularity. Community may refer to a spatial or social scope; make the intended sense explicit. This broad descriptor is not an assertion that all facilities and regions have similar dimensions, or that every asset inside the area belongs to the system.

#### 5.2.3 National/global/planetary

**Definition.** Spatial inquiry spans national, global or planetary extents relative to the stated system and scale.

A global logistics network crosses countries; a climate model may cover the planet. A distributed service can operate nationally despite having only a small number of physical sites. Record the geographic coverage, exclusions, spatial resolution, and whether extent describes the assets, participants, impacts or modeled domain. National, global and planetary are distinct ranges; the compound label is a broad grouping, not a precise scale or proof of worldwide integration.

### 5.3 Temporal scale

Temporal scale concerns the characteristic duration of processes, the observation or planning horizon, and measurement/update intervals. These are not the same: a ten-year monitoring program may sample millisecond phenomena. What counts as fast is relative to slower mechanisms and the required response. Identify the duration and units rather than interpreting these examples as fixed thresholds.

#### 5.3.1 Fast/transient

**Definition.** Emphasizes short-duration or rapid changes and transient behavior relative to the processes under study.

Flight stabilization may need millisecond-to-second responses, while a river flood's rapid onset may occur over hours relative to seasonal change. A transient is a changing response to a condition or disturbance, not necessarily an instability. Define the event/process duration, sampling interval, relevant fastest mechanism and acceptable approximation. A transient analysis can occur within a system with a long operational life, and not every fast process is a transient.

#### 5.3.2 Operational

**Definition.** Emphasizes the time horizon of delivery, scheduling, replenishment, service operation or routine management.

Warehouse restocking may operate over days or weeks, service queues over minutes, and seasonal resource operations over months. Identify the decision cadence, throughput or state variable, and operational window rather than applying a universal duration. The inquiry may aggregate fast events while tracking slower operational states. An operational timescale does not imply stable state, stationary statistics, or a lack of strategic decisions.

#### 5.3.3 Strategic/evolutionary

**Definition.** Emphasizes long-horizon strategic, evolutionary, institutional or lifecycle changes relative to routine operation.

Infrastructure investment can affect capacities over years; ecological and institutional evolution can span generations. Record the decision or process horizon, persistence of mechanisms, uncertainty and relevant interaction with shorter scales. A long-range inquiry may require scenarios rather than a precise trajectory. Do not infer evolutionary selection merely from duration, or confuse long horizon with a formal lifecycle position (Axis 11).

### 5.4 Multiplicity and density

Multiplicity concerns the number and variety of constituents or agents at the selected resolution; density concerns how concentrated they or their links are relative to a defined area, volume, or possible connections. A large sparse network may have many agents but low link density. Nesting is another distinction: significant mechanisms may span nested levels independently of population size. The existing descriptors group these related aspects; state separately what is counted, how links or concentration are defined and which scale relations matter.

#### 5.4.1 Few components/agents

**Definition.** A relatively small, bounded constituent or agent population can be described individually at the chosen resolution.

An appliance has a manageable set of components for a particular interface study; a small coordination team can be modeled through named roles and relationships. State the counting unit, inclusion rule and reason individual description is appropriate. Few components do not imply few possible states, simple interactions, or low connection density. The same artifact may contain many lower-level components if represented at a finer scale.

#### 5.4.2 Large population

**Definition.** The inquiry involves a comparatively numerous population of constituent units or agents, whose heterogeneity or distribution may matter.

A city contains many households, and an ecological study may include numerous interacting organisms. Aggregated statistics, sampling or agent-based descriptions can support analysis, but averages may hide important variability or rare cases. Specify population size, units, sampling, heterogeneity and actual links or spatial density separately. There is no universal threshold for a “large” system, and large multiplicity does not establish tight coupling or complexity.

#### 5.4.3 Multi-scale/nested

**Definition.** Relevant mechanisms occur at multiple nested or interacting structural, spatial or temporal scales.

Organ-level physiology depends on cellular processes and contributes to organism-level behavior; a power service connects rapid equipment dynamics to daily demand and long-term infrastructure planning. Describe levels, aggregation or observation mappings and how cross-level interactions influence outcomes. A hierarchy of names alone does not establish multiscale coupling. Retain fine-scale mechanisms where coarse-graining would erase interactions needed for the decision.

### Classification guidance

Use numeric extent, time units and counts when available, with the chosen resolution and comparison basis. For a municipal network, component-level valve response, neighborhood service over days and regional investment over decades are distinct inquiries. A regional large population can be modeled at a coarse-grained level with nested local mechanisms; density and structural complexity remain independently qualified. The formulas below characterize aggregation and timescale relations for appropriate models, not universal thresholds for assigning labels.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Mapping fine to coarse state](#mapping-fine-to-coarse-state) · [Whether aggregated dynamics close](#whether-aggregated-dynamics-close) · [Fast and slow timescales](#fast-and-slow-timescales) · [Spatial and temporal aggregation of observations](#spatial-and-temporal-aggregation-of-observations)

### Mapping fine to coarse state

**Intuition.** A useful description of a large system often combines many local measurements into a smaller number of quantities. The simplification is a deliberate modeling choice, not a change to the actual system.

A formal aggregation operator maps fine-scale state $x\in\mathbb{R}^n$ to coarse state $X\in\mathbb{R}^m$:

<a id="axis-05-formula-01"></a>

$$
X=Hx,\qquad m<n,
$$

where $H$ might sum inventory across facilities or average temperature over cells.

**How to read it.** $x$ is a vector (ordered list) of $n$ fine-scale states and $X$ a list of $m$ aggregate states, with fewer aggregate variables than fine ones. The notation $\mathbb R^n$ means $n$ real-valued quantities. $H$ is an $m$-by-$n$ matrix of weights; multiplying it by $x$ forms weighted sums of the fine states.

**Illustration.** Three warehouses hold 10, 20 and 30 units. Let $x=(10,20,30)$ and $H=(1,1,1)$. The aggregate inventory is $X=60$ units; using weights $(1/3,1/3,1/3)$ gives mean inventory 20 instead. These answer different questions. The total cannot uniquely reveal which warehouse holds what.

**Use and limits.** This is a linear aggregation model. Meaningful quantities, units, and weights must be justified; some mappings are nonlinear. Aggregation can discard distribution, location and timing information, which matters for the next expression.

### Whether aggregated dynamics close

**Intuition.** A total can be easy to calculate but hard to predict on its own. To make a usable coarse model, ask whether systems with the same aggregate state tend to change in the same aggregate way.

An adequate reduced dynamical model $\dot X=F(X,u)$ requires, at minimum, that evolution of the aggregated state be approximately expressible without inaccessible fine-scale detail:

<a id="axis-05-formula-02"></a>

$$
Hf(x,u)\approx F(Hx,u)
$$

for the operating region and accuracy tolerance that matter. If distinct microstates with identical $Hx$ lead to radically different $Hf(x,u)$, that aggregated representation does not close and may need additional states or memory terms.

**How to read it.** In a continuous model $\dot x=f(x,u)$, $f$ is the fine-scale rate of change given state and input $u$. $Hf(x,u)$ combines those rates, while $F(Hx,u)$ predicts the aggregate rate directly from the coarse state and input. The approximate equality means the two routes should agree within a justified tolerance. For constant linear $H$, differentiating $X=Hx$ gives $\dot X=H\dot x$.

**Illustration.** Consider two buildings with 20 units of stored energy in total. If the first loses 10% per hour and the second 1% per hour, state $(20,0)$ initially loses 2 units/hour while $(0,20)$ loses 0.2. Equal totals lead to different changes. A total-only model cannot represent both accurately under the same inputs.

**Use and limits.** This is a closure test for a reduced model, not an automatic consequence of aggregation. Test prediction error across relevant microstates and perturbations, retain additional states or history if necessary, and specify the tolerance in relation to the decision.

### Fast and slow timescales

**Intuition.** Some processes settle rapidly compared with others. If the fast process settles predictably, analysts may approximate it as near equilibrium while investigating the slow process.

For interacting fast and slow processes, singular perturbation notation can clarify timescale separation:

<a id="axis-05-formula-03"></a>

$$
\varepsilon\dot{x}_{f}=f(x_f,x_s,u),\qquad
\dot{x}_{s}=g(x_f,x_s,u),\qquad 0<\varepsilon\ll 1.
$$

Only under suitable stability and regularity conditions can the fast subsystem be approximated by a quasi-steady relation $f(x_f,x_s,u)=0$. “Fast” and “slow” refer to **characteristic process times**, not universal clock intervals.

**How to read it.** $x_f$ and $x_s$ describe fast and slow state variables; dots denote rates of change. The functions $f$ and $g$ determine those rates given the two states and inputs $u$. After consistent nondimensionalization, $\varepsilon$ is a small positive time-scale ratio. Dividing the first relation by $\varepsilon$ magnifies the fast rate relative to its scaled right-hand side; $\ll$ means “much smaller than,” not a universal numeric threshold.

**Illustration.** For a simplified local model, suppose $\varepsilon=0.01$ and $f=x_s-x_f$. With $x_s$ temporarily fixed at 1 and $x_f=0$, the initial scaled fast rate is $100$, declining as $x_f$ approaches 1. The slow state might evolve on a characteristic time of 1 scaled unit rather than 0.01.

**Use and limits.** Singularity of the limit matters: simply dropping the fast derivative can miss initial transients, instability or switching. A quasi-steady approximation requires an appropriate attracting fast equilibrium and regularity over the regime of interest. Do not apply timescale tags just because one measured event is shorter.

### Spatial and temporal aggregation of observations

**Intuition.** A reported quantity depends on the area and interval over which it was collected. An hourly regional mean can answer a different question from a minute-by-minute measurement at a single site.

Scale-dependent observables may be defined as:

<a id="axis-05-formula-04"></a>

$$
Y_{\ell,\tau}(t)=\mathcal{A}_{\ell,\tau}\bigl(x(\cdot,\cdot)\bigr),
$$

where $\mathcal{A}_{\ell,\tau}$ is a stated spatial–temporal averaging, sampling, or coarse-graining operator at scales $\ell$ and $\tau$. A claim of invariance across scales should be tested; it is not automatically implied by applying this notation.

**How to read it.** $x(\cdot,\cdot)$ stands for a field of fine-scale values across position and time. $\ell$ is the spatial scale and $\tau$ the temporal scale; $\mathcal A_{\ell,\tau}$ is the named operation (mean, maximum, sampling or another rule) over those scales. $Y_{\ell,\tau}(t)$ is the resulting observable associated with time $t$.

**Illustration.** At a site four equally spaced temperature readings are 20, 20, 20 and 40 degrees. Their equal-weight mean is 25 degrees, while their maximum is 40. Averaging is useful for some energy estimates but may hide a temperature threshold crossing. A spatial average over equally sized cells has the same kind of limitation.

**Use and limits.** State window boundaries, sample coverage, weighting and units. Changes in scale or statistic can alter conclusions; comparison across scales requires an explicit correspondence and evidence that relevant variations have not been hidden.

## Analytical implications and related axes

**Scale caution.** “System → subsystem → component → part” is a *decomposition convention*, not an ontological ranking of importance. Moreover, SoS status requires independence, not simply a high number of elements. Choose units, resolution, time horizon, and aggregation logic explicitly.

**Analytical implications.** Finite-element or mechanistic modeling often suits fine-scale physics; network, continuum, aggregate stock-flow, or agent-based approaches may suit larger populations. Multi-scale coupling may need co-simulation, homogenization, or hierarchy of models. Aggregation can conceal critical local effects.

Scale has at least four analytically different meanings: **extent** (distance, geography, time), **granularity** (resolution of observation and model), **aggregation** (how elements are grouped into wholes), and **multiplicity** (how many elements or agents participate). A regional grid can be physically expansive yet modeled as one equivalent generator; the same grid can be represented as thousands of buses for stability analysis or as millions of households in a demand-response model. None of these views invalidates the others; they answer different questions.

A useful distinction is **mereological decomposition** versus **population membership**. A gearbox is a structural part of a machine; a hospital is a member of a regional healthcare network but need not be a physical part owned by that network. Increasing aggregation does not by itself produce a system of systems. Likewise, “micro,” “meso,” and “macro” are always relative to the chosen process and observable. A neuron is micro for a brain-network study but macro relative to molecular mechanisms.

The central engineering risk is **aggregation error**. Summing components can remove interactions, rare local vulnerabilities, timing differences, or distributional effects that matter to the decision. A mean occupancy level can conceal overloaded wards; a total network capacity can conceal a critical bottleneck. The right resolution is the coarsest one that preserves the outcomes and failure mechanisms relevant to the inquiry.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** To study wildfire effects on a water utility, one may couple hillslope runoff over minutes, reservoir storage over seasons, and infrastructure investment over decades. The precipitation model, water quality model, operations model, and capital planning model have different spatial and temporal grids. Explicit mapping operators and uncertainty propagation are needed at their interfaces.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A geographically larger system is necessarily more complex. | Physical extent, count, density, interaction complexity and behavior are different quantities. |
| Two aggregate states with equal totals must evolve alike. | Different fine-scale states can produce different aggregate rates; test closure of the reduced model. |
| A short sample interval means the process itself is discrete-time. | Sampling, characteristic timescale, modeling time domain and study horizon are distinct (Axis 8). |

## Minimum classification record

**Record at minimum:** physical extent and units, horizon, sampling interval, component population, level of decomposition, aggregation operator, important unresolved mechanisms, and tests showing that the chosen resolution is decision-adequate.

## References

References: \[[R3](../../part-5-references/23-bibliography.md#r3), [R11](../../part-5-references/23-bibliography.md#r11), [R12](../../part-5-references/23-bibliography.md#r12)\].

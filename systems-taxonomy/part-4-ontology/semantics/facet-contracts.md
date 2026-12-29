# Facet contracts — What may be asserted, and under what scope

[Home](../../systems-taxonomy.md) · [Semantic review](intro.md) · [Compound descriptors](compound-descriptors.md) · [Consistency tests](consistency-tests.md) · [Cross-axis review](cross-axis-review.md)

The 13 axes are navigation umbrellas, not thirteen independent measurements. [Rule 3](../../part-1-foundations/02-taxonomy-construction.md#21-ontological-and-semantic-principles) calls for declaring a facet's exclusivity, exhaustiveness, cardinality and conditions of application. This register operationalizes that requirement for **all 54 existing Level 2 facets**. It is a conservative local interpretation guide, not a machine-readable schema, OWL axiom set, exhaustive set of possible values, or replacement for the 212 detailed descriptions.

## How to use a contract

A facet answers a question about a specific target: entity, relation, system view, formation episode, mathematical model, scenario, requirement or assessment. Identify that target before assigning codes. For example, “open” concerns an exchange across a stated boundary; “open-loop” concerns a controller's use of feedback. Their apparent similarity does not place them in one partition.

| Selection notation | Intended cardinality of positive recorded labels | Scope and inference |
|---|---|---|
| **M — Multi-label** | 0..many for a valid inquiry/target | Several codes may coexist. An empty assignment is unrecorded, not automatically negation or inapplicability. Contrasts stated in the row still matter. |
| **C — Conditional selection** | 0..many across aspects, regimes, models, times or viewpoints; 0..1 only *for the locally defined mutually exclusive distinction* if a matching criterion supplies one | A local decision convention may define exclusive categories (e.g. extent bands). Scope and assumptions must match before incompatibility is asserted. These compound facets are not globally exclusive. |

No Level 2 facet here is treated as **universally exhaustive** or as requiring exactly one positive selection for every system. An application can declare a complete, locally validated list or exactly-one requirement under explicit criteria and scope; that is dataset completeness, not ontology-level proof of completeness. A record of nonapplicability or uncertainty is metadata, not a count of positive taxon assignments. A legacy compound status code (4.5.4) must not be interpreted as a kind.

**Comparability check:** Before comparing two labels, establish matching subject (referent, relation or model), same interpreted facet/meaning and version, same variable/operand/task, named boundary and viewpoint, compatible operating conditions, time and baseline, and the same classification/measurement criterion. Then compare the assertions' polarity, modality, applicability and review status. Keep conflicting evidence traceable; do not automatically resolve empirical disagreement by editing vocabulary.

**Important:** “M” does not mean all values are simultaneously compatible. For example, positive and explicitly negative claims about the same specified exchange with matching definitions may conflict. “C” does not mean every label in that facet is a mutually exclusive sibling. 8.4 oscillation and stability may coexist, and a locally stable transient may also occur. Qualify the precise condition whose values genuinely exclude each other.

## Contents

- [Axis 1. Origin and genesis](#axis-1)
- [Axis 2. Composition, substrate, and constitutive elements](#axis-2)
- [Axis 3. Function, purpose, and capability](#axis-3)
- [Axis 4. Engineering context and system-of-interest role](#axis-4)
- [Axis 5. Scale, aggregation, and level of resolution](#axis-5)
- [Axis 6. Architecture, topology, and organization](#axis-6)
- [Axis 7. Boundary, openness, and environmental coupling](#axis-7)
- [Axis 8. Dynamics and mathematical behavior](#axis-8)
- [Axis 9. Complexity, emergence, and adaptation](#axis-9)
- [Axis 10. Control, agency, autonomy, and governance](#axis-10)
- [Axis 11. Evolution, change, and lifecycle](#axis-11)
- [Axis 12. Criticality, value, assurance, and consequences](#axis-12)
- [Axis 13. Observability, modelability, identifiability, and uncertainty](#axis-13)

## Axis 1

**Origin and genesis.** [Expanded chapter](../../part-2-axes/layer-a-identity/01-origin-and-genesis.md) · [Cross-axis comparisons](cross-axis-review.md#axis-1)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [1.1 Naturally generated](../../part-2-axes/layer-a-identity/01-origin-and-genesis.md#11-naturally-generated) | Formation episode or constituent; genesis mechanism | M; physical, biological and collective processes may coexist. No natural-versus-human binary. | Episode, constituent, initial organization, mechanism and historical evidence. |
| [1.2 Intentionally designed](../../part-2-axes/layer-a-identity/01-origin-and-genesis.md#12-intentionally-designed) | Formation episode; intentional design process and resulting artifact or arrangement | M; an engineered artifact may also embody a designed formal or institutional arrangement. Do not infer intent from order. | Designing actor, intended specification, time, scope and provenance. |
| [1.3 Co-evolved or hybrid](../../part-2-axes/layer-a-identity/01-origin-and-genesis.md#13-co-evolved-or-hybrid) | Formation trajectory; multiple interacting genesis mechanisms | M; mixed origin and reciprocal co-evolution require separate justification. Human modification need not constitute co-evolution. | Initial origin, intervention, feedback between processes, period and evidence of reciprocal change if claimed. |

## Axis 2

**Composition, substrate, and constitutive elements.** [Expanded chapter](../../part-2-axes/layer-a-identity/02-composition-and-substrate.md) · [Cross-axis comparisons](cross-axis-review.md#axis-2)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [2.1 Predominantly physical / material](../../part-2-axes/layer-a-identity/02-composition-and-substrate.md#21-predominantly-physical--material) | Constitutive medium and relevant physical mechanisms | M; physical kinds overlap with biological and computational realization. Predominance is declared, not exhaustive. | Element resolution, material mechanism, measure of predominance if used, boundary. |
| [2.2 Predominantly living or ecological](../../part-2-axes/layer-a-identity/02-composition-and-substrate.md#22-predominantly-living-or-ecological) | Constitutive living entities or ecological interactions | M; molecular, organismal and ecological levels may coexist; do not infer a single scale. | Living constituent, role, biological level and organizing interaction; evidence of constitution. |
| [2.3 Predominantly computational or informational](../../part-2-axes/layer-a-identity/02-composition-and-substrate.md#23-predominantly-computational-or-informational) | Informational/formal entity or computational implementation | M; distinguish an abstract artifact, data and executing system. Model-of is not subtype-of. | Referent identity, abstraction level, implementation relationship and constitutive information. |
| [2.4 Predominantly human or institutional](../../part-2-axes/layer-a-identity/02-composition-and-substrate.md#24-predominantly-human-or-institutional) | People, enacted roles, organizations, institutions and processes | M; do not confuse people, roles, relations, and processes; predominance requires a declared criterion. | Participants, roles, norms, process boundary and evidence of actual enactment. |
| [2.5 Hybrid composition](../../part-2-axes/layer-a-identity/02-composition-and-substrate.md#25-hybrid-composition) | Whole or subsystem with material cross-domain integration | M; multiple hybrid descriptors may hold; mere proximity or implementation in hardware is not sufficient. | Domains, interaction mechanism, allocated contributions, interfaces and relevance to inquiry. |

## Axis 3

**Function, purpose, and capability.** [Expanded chapter](../../part-2-axes/layer-a-identity/03-function-purpose-capability.md) · [Cross-axis comparisons](cross-axis-review.md#axis-3)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [3.1 Primary process/function](../../part-2-axes/layer-a-identity/03-function-purpose-capability.md#31-primary-processfunction) | Function occurrence, specified function or contribution | M; primary does not mean exactly one; multiple functions may be allocated to a single element. | Function verb, input/output, operand, realization or specification, conditions, evidence. |
| [3.2 Principal operand or object of function](../../part-2-axes/layer-a-identity/03-function-purpose-capability.md#32-principal-operand-or-object-of-function) | Operand of a particular function | M; bind each operand to the particular function; do not construct every verb–operand combination automatically. | Function ID, affected quantity or object, semantics, units if applicable. |
| [3.3 Purpose attribution](../../part-2-axes/layer-a-identity/03-function-purpose-capability.md#33-purpose-attribution) | Purpose attribution by actor or explicit analytical stance | M; intended, de facto, multiple/contested can coexist across claims. Nonassignment is a stance, not negation of all purpose. | Attributing actor/viewpoint, intended or attributed end, evidence of disagreement; applicability and uncertainty separate. |

## Axis 4

**Engineering context and system-of-interest role.** [Expanded chapter](../../part-2-axes/layer-a-identity/04-engineering-context.md) · [Cross-axis comparisons](cross-axis-review.md#axis-4)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [4.1 Product-system context](../../part-2-axes/layer-a-identity/04-engineering-context.md#41-product-system-context) | Product-context role of referent | M; standalone, embedded, software-intensive, platform lenses may overlap. | Delivered artifact/baseline, stakeholder, integration scope and delivery relationship. |
| [4.2 Service-system context](../../part-2-axes/layer-a-identity/04-engineering-context.md#42-service-system-context) | Service-context role of referent | M; transaction, continuous delivery and human intensity are distinct properties. | Beneficiary, performed service, horizon and delivery/interaction model. |
| [4.3 Enterprise-system context](../../part-2-axes/layer-a-identity/04-engineering-context.md#43-enterprise-system-context) | Enterprise-context role of referent | M; single organization versus extended scope locally contrasting only with the same declared boundary and membership convention. | Institutional boundary, actors, collective outcomes, authority and responsibility. |
| [4.4 System-of-systems (SoS) context](../../part-2-axes/layer-a-identity/04-engineering-context.md#44-system-of-systems-sos-context) | Coordination arrangement of an independently justified SoS | C; assess constituent operational and managerial independence first. Modes can vary by mission, decision and time; no global exactly-one rule. | Constituent systems and independence evidence, coordination/authority, wider capability, mode/time. |
| [4.5 Other positions relative to the SoI](../../part-2-axes/layer-a-identity/04-engineering-context.md#45-other-positions-relative-to-the-soi) | Relation of referent to a named SoI | M; subsystem, enabling and external roles can coexist under different scopes; 4.5.4 is a status bridge, not a kind. | Named SoI, viewpoint, relation semantics, inclusion rule, valid time; distinguish applicability from unassigned. |

## Axis 5

**Scale, aggregation, and level of resolution.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md) · [Cross-axis comparisons](cross-axis-review.md#axis-5)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [5.1 Structural/organizational aggregation](../../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#51-structuralorganizational-aggregation) | Relative decomposition/aggregation level | M; compare against a named whole or scale. 5.1.4 is multi-system aggregation, not a sufficient SoS test. | Whole, constituent set, decomposition or aggregation operation, reference level; SoS evidence from 4.4 separately. |
| [5.2 Spatial extent](../../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#52-spatial-extent) | Physical extent of a phenomenon or representation | C; relative bands may overlap unless a local scheme supplies nonoverlapping cutoffs and units. | Dimension, region, extent/unit, reference scale and declared band rule. |
| [5.3 Temporal scale](../../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#53-temporal-scale) | Characteristic process times or analytical horizon | M; fast response, operational horizon and strategic horizon can be different scales of one system. | Process, units, sampling interval, characteristic time versus horizon; comparison basis. |
| [5.4 Multiplicity and density](../../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#54-multiplicity-and-density) | Constituent count, nesting, and explicitly measured density | M; few/large counts locally contrasting if defined by the same threshold; nesting is independent of count and density. | Counted population, resolution, edge semantics/denominator if density, levels and mappings. |

## Axis 6

**Architecture, topology, and organization.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md) · [Cross-axis comparisons](cross-axis-review.md#axis-6)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [6.1 Decomposition and modularity](../../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#61-decomposition-and-modularity) | Structural or functional decomposition | M; layering and hierarchy may coexist with modularity; integral versus modular only relative to a declared interface/change criterion. | View, element/functions, decomposed interfaces, change/replacement constraints, evidence. |
| [6.2 Connectivity/topology](../../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#62-connectivitytopology) | Graph or relation-layer topology | M; separate defined graph layers/subgraphs. Local descriptors can overlap (a star is a tree under appropriate graph assumptions). | Node/edge semantics, direction, weights, layer, completeness, version. |
| [6.3 Functional and decision allocation](../../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#63-functional-and-decision-allocation) | Location/assignment of function, data, computation or decision authority | M; distinguish domain and decision; federated may include centralized shared functions and distributed execution. | Allocation relation, resource/decision, local vs shared responsibilities, evidence of agreements where federated. |
| [6.4 Interface and integration pattern](../../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#64-interface-and-integration-pattern) | Interface architecture and integration arrangement | M; tight/loose locally contrasting only for specified property and criterion; service contracts and events can coexist. | Interface contract, implementation, timing/synchronization, substitution/change scope, interoperability evidence. |

## Axis 7

**Boundary, openness, and environmental coupling.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md) · [Cross-axis comparisons](cross-axis-review.md#axis-7)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [7.1 Boundary definition](../../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#71-boundary-definition) | Boundary policy of scoped view | M; physical, functional, institutional and analytical boundaries may differ or overlap. | Inside/outside entities, policy, purpose, interface, alternative view, version. |
| [7.2 Exchange with environment](../../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#72-exchange-with-environment) | Exchange across specified boundary and operand | M; same-flow, same-window open versus closed only contradictory under the same nonoverlapping threshold; selectivity includes mixed exchange permissions. | Operand, direction, rate/threshold, horizon, conservation semantics, actual exchange evidence. |
| [7.3 Coupling/dependence](../../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#73-couplingdependence) | Relationship and response/dependence of entities/variables | M; weak/strong locally contrast for same direction, target, perturbation, regime and criterion; feedback/asymmetry are independent. | Source/target variable, perturbation, magnitude/delay, mechanism, operating conditions and buffering. |
| [7.4 Boundary stability](../../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#74-boundary-stability) | Change of membership or boundary policy | M; stable within interval can coexist with capacity to reconfigure; negotiated is a mechanism, not an observed rate of change. | Boundary version, membership rule, time, actual changes vs permitted changes, authority or evidence. |

## Axis 8

**Dynamics and mathematical behavior.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md) · [Cross-axis comparisons](cross-axis-review.md#axis-8)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [8.1 Time and state evolution](../../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#81-time-and-state-evolution) | Dynamical representation and modeled time/state domain | M; static/equilibrium is a regime or modeling reduction, not a clock type; hybrid/discrete-event/discrete-time may overlap by model convention. | Model/version, state, time convention, event and sampling rules, regime and level. |
| [8.2 Linearity and nonlinearity](../../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#82-linearity-and-nonlinearity) | Mathematical state/input/output relationship in a model | C; exact linear versus nonlinear requires same map/domain; an affine or local approximation may coexist with global nonlinearity and pieces. | Equation or mechanism, domain, variables, operating point, approximation error/tolerance. |
| [8.3 Predictability/uncertainty](../../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#83-predictabilityuncertainty) | Model treatment of variability/choice and predictive assumptions | M; deterministic, stochastic, set-valued components and strategic agency can coexist. No ranking of intrinsic predictability. | Model/version, random variables, bounded sets, decision model, observations and scope. |
| [8.4 Dynamical regime](../../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#84-dynamical-regime) | Behavior of specified trajectory/equilibrium/regime in model | M; stable limit cycles exist; transient is not unstable; switching and nonstationarity not equivalent. Do not treat as exclusive stages. | State, target trajectory/equilibrium, perturbations, horizon, stability definition, regime evidence. |
| [8.5 Memory and delay](../../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#85-memory-and-delay) | Sufficiency of chosen state and history/delay mechanism | C; Markov sufficiency relative to state and model, history may be encoded by augmenting states; physical delay may remain. | State, conditional information, delay/history, model/version and conditions. |

## Axis 9

**Complexity, emergence, and adaptation.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md) · [Cross-axis comparisons](cross-axis-review.md#axis-9)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [9.1 Structural and interaction complexity](../../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#91-structural-and-interaction-complexity) | Structure and variety/connectivity of representation | M; node count, variety, edge density and cross-scale interaction are independently qualified. No universal threshold. | Elements, graph layer, variety metric, coupling measure, scale, comparison baseline. |
| [9.2 Behavioral complexity](../../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#92-behavioral-complexity) | Behavioral mechanism and decomposition/predictive difficulty | M; do not impose a simple-to-chaotic sequence. Thresholds, emergence and decomposability require separate tests. | Observable, mechanism, interaction scale, criterion of decomposition, evidence of transition/criticality. |
| [9.3 Adaptive characteristics](../../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#93-adaptive-characteristics) | Adaptation of parameter, policy, structure, population or rules | M; nonadaptive contrasts with a specified established adaptation mechanism in same scope; levels and mechanisms may coexist. | Unit of change, baseline policy/structure, update/selection mechanism, experience, time and evidence. |
| [9.4 Emergence and collective effects](../../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#94-emergence-and-collective-effects) | Whole-level observable/effect, relative to micro-level reference | M; aggregate, synergistic, unexpected and pattern-forming effects need distinct bases; unexpected does not entail unintended. | Macro-observable, micro-mechanism, aggregation/counterfactual baseline, anticipating/intending actor and evidence. |

## Axis 10

**Control, agency, autonomy, and governance.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/10-control-and-governance.md) · [Cross-axis comparisons](cross-axis-review.md#axis-10)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [10.1 Control structure](../../part-2-axes/layer-b-characteristics/10-control-and-governance.md#101-control-structure) | Control loop for a specified variable/task | M; nested loops may be open/closed at different levels; unregulated is a scoped negative mechanism claim, not unknown. | Plant, target, actuator, sensor feedback, controller, timing, evidence; distinguish absence of identified loop. |
| [10.2 Decision agency](../../part-2-axes/layer-b-characteristics/10-control-and-governance.md#102-decision-agency) | Actor/decision unit and action-selection mechanism | M; passive mechanism is not agency; reactive, planning, learning and multi-agent interaction can coexist at distinct levels or modes. | Decision unit, action set, policy, decision information, interactions and evidence of policy update where claimed. |
| [10.3 Operational autonomy](../../part-2-axes/layer-b-characteristics/10-control-and-governance.md#103-operational-autonomy) | Operational task autonomy and human involvement | C; compare within fixed task, domain, mode and dimension of supervision; levels may coexist for different tasks. Unrestricted is qualified claim only. | Task, mode/domain, ability, permission, approvals, supervision, fallback/override and evidence. |
| [10.4 Governance and institutional authority](../../part-2-axes/layer-b-characteristics/10-control-and-governance.md#104-governance-and-institutional-authority) | Rights, authority, decision responsibility and governance arrangement | M; owner vs authority and polycentric vs disputed are separate; hierarchical and federated scopes may coexist. | Actors, decision types, mandate/rights, accountability, effective influence, conflict and time. |

## Axis 11

**Evolution, change, and lifecycle.** [Expanded chapter](../../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md) · [Cross-axis comparisons](cross-axis-review.md#axis-11)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [11.1 Lifecycle position (especially engineered systems)](../../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#111-lifecycle-position-especially-engineered-systems) | Lifecycle activity of referent or baseline | M; stages overlap, repeat and differ by constituent. N/A for studies without relevant lifecycle scheme. | Subject and baseline, process or phase definition, valid time, planned vs actual activity. |
| [11.2 Mode of change](../../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#112-mode-of-change) | Rate/mechanism of configuration evolution, degradation or selection | M; rate, structural magnitude, adaptation/selection and deterioration can coexist; stable here is not state stability. | Configuration variables, period, mechanism, change magnitude and evidence; continuity criterion. |
| [11.3 Change organization](../../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#113-change-organization) | Organization and reciprocal mechanisms of change | M; planned changes may interact with uncoordinated changes; co-evolution requires reciprocal change, not merely contemporaneity. | Change decisions, baseline, authority/process, interacting systems, sequence and reciprocal evidence. |
| [11.4 Temporal continuity](../../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#114-temporal-continuity) | Referent identity and persistence over time | C; ephemeral/persistent only meaningful at specified duration and identity criterion; reconstituting can coexist with persistence. | Identity rule, referent versus baseline, observation horizon, discontinuity/reconstitution evidence. |

## Axis 12

**Criticality, value, assurance, and consequences.** [Expanded chapter](../../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md) · [Cross-axis comparisons](cross-axis-review.md#axis-12)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [12.1 Consequence domain](../../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#121-consequence-domain) | Consequence of scenario for exposed capability/stakeholder | M; multiple domains simultaneously. Criticality is not a universal severity rank or measured reliability. | Mission, scenario, consequence type/severity, exposure, stakeholder, evidence and criteria. |
| [12.2 Quality and assurance objective](../../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#122-quality-and-assurance-objective) | Desired quality/assessment objective or achieved property (record modality) | M; compound qualities are distinct metrics; never infer attained quality from an objective label. | Quality dimension, operational definition, measure, threshold, mission, uncertainty and evidence if assessing achievement. |
| [12.3 Evidence and assurance needs](../../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#123-evidence-and-assurance-needs) | Evidence obligation or recorded assurance practice for scoped claim | M; level of formality, verification, argument and continuing review are not an ordinal scale. Need vs evidence attained separate. | Claim/requirement, consequence, demanded standard, tested baseline, result, argument and review responsibility. |
| [12.4 Value and stakeholder plurality](../../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#124-value-and-stakeholder-plurality) | Value structure of decision, affected stakeholders and horizon | M; common single objective can coexist with distributional issues, multiobjective analysis and disputed values at other decision levels. | Decision alternatives, objective directions, constraints, affected groups, value attribution and disagreement. |

## Axis 13

**Observability, modelability, identifiability, and uncertainty.** [Expanded chapter](../../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md) · [Cross-axis comparisons](cross-axis-review.md#axis-13)

| Facet | What the assertion is about | Selection and distinction | Minimum discriminator/evidence |
|---|---|---|---|
| [13.1 Access to states and mechanisms](../../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#131-access-to-states-and-mechanisms) | State/quantity in model and available measurement configuration | M; direct/indirect routes can coexist; partial observation of vector may coexist with unobservability of particular state combination. | State/output/input definitions, instrumentation, model, observation horizon, structural vs practical criterion. |
| [13.2 Parameter and causal identification](../../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#132-parameter-and-causal-identification) | Parameter, model distinction or causal estimand, experiment/model | C; structural unique vs nonunique only within same domain and experiment class; weak practical precision and intervention requirements are separate. | Estimand, alternatives, data and intervention design, structural/local/global criterion, practical uncertainty and assumptions. |
| [13.3 Modeling suitability](../../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#133-modeling-suitability) | Representation choice and adequacy for purpose | M; mechanistic, statistical and qualitative models can be complementary; model limited does not mean no model at all. | Model family/version, use, abstraction, domain, available evidence, omitted mechanisms. |
| [13.4 Uncertainty source](../../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#134-uncertainty-source) | Source of uncertainty for claim and inquiry | M; variability, knowledge, unknown futures, strategic responses can coexist; distinguish model-form from parameter uncertainty within epistemic. | Quantity/claim, source, representation, assumptions, scenario, evidence, information action. |
| [13.5 Validation and evidence maturity](../../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#135-validation-and-evidence-maturity) | Evidence about a specific model version and intended use | M; hypothesis, calibration, validation and monitoring are not guaranteed successive stages; different uses/evidence can coexist. | Model/referent, version, use/domain, calibration and independent assessment data, monitoring and revalidation. |

The full definitions and mathematical treatment remain authoritative. Use the [compound-descriptor guide](compound-descriptors.md) to qualify related distinctions; do not infer additional controlled codes from these contracts.

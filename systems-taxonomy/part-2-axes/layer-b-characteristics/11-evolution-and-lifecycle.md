# Axis 11. Evolution, change, and lifecycle

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](10-control-and-governance.md) · [Next →](../layer-c-assessment/12-criticality-and-assurance.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-11) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-11) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *How does the system develop, adapt, age, transform, or end?*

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

**Classification facets:** [11.1 Lifecycle position (especially engineered systems)](#111-lifecycle-position-especially-engineered-systems) · [11.2 Mode of change](#112-mode-of-change) · [11.3 Change organization](#113-change-organization) · [11.4 Temporal continuity](#114-temporal-continuity)

## Conceptual introduction

**Lifecycle phase** and **mode of evolution** are different notions. Engineered systems often have identifiable acquisition/development/operation/retirement processes, but an ecosystem or market need not possess a single formal lifecycle. ISO/IEC/IEEE 15288 addresses system lifecycle processes for engineered systems; NASA and INCOSE likewise emphasize lifecycle-oriented engineering \[[R8](../../part-5-references/23-bibliography.md#r8)–[R10](../../part-5-references/23-bibliography.md#r10)\].

Systems have histories. A state variable such as water level can change while the reservoir's structure remains fixed, while an equipment replacement or a new operating rule can change the configuration that determines future behavior. At longer scales a system may be developed, maintained, reorganized, degraded, retired or reconstructed. Axis 11 asks what is changing, how, under whose coordination if any, and how the identity of the system is maintained or ended.

Lifecycle is a way of organizing the activities and decisions by which an engineered system is conceived, realized, operated, supported and withdrawn. Evolution of a natural, organizational or technical system can also be described by configurations across time without assuming that it follows a formal managed lifecycle. Lifecycle stages may overlap, repeat, and differ between constituents. Identity is not identical to a frozen configuration: a service or organization may persist while its physical assets and membership change.

## Scope and distinctions

Distinguish formation history [Axis 1](../layer-a-identity/01-origin-and-genesis.md) from changes after that formation, boundary stability [Axis 7](07-boundary-and-coupling.md) from continuity of referent identity, state dynamics [Axis 8](08-dynamics-and-behavior.md) from change of the governing configuration, and adaptive mechanisms [Axis 9](09-complexity-and-emergence.md) from the mode and organization of change. For each claim identify the relevant referent, configuration/version, valid time and horizon; distinguish intended transitions or approved configurations from changes actually observed.

**Cross-axis consistency.** Distinguish changed state under unchanged dynamics (8), adjusted policies or population mechanisms (9), changed membership or boundary rules (7.4), and revised configuration/identity (11). A new model estimate changes knowledge (13) even if no real configuration changes. Track subject/baseline, valid time, record time and scenario/model time; shared evidence of change can substantiate multiple qualified claims without making them synonyms. See the [facet contracts for Axis 11](../../part-4-ontology/semantics/facet-contracts.md#axis-11) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-11).

## Classification hierarchy

**Level 1: Evolution and lifecycle**

### 11.1 Lifecycle position (especially engineered systems)

Lifecycle position describes where a named system or configuration stands within the activities of definition, realization, utilization, support and withdrawal. These activities often occur concurrently; the categories below group possible positions rather than imposing a universal sequential lifecycle model. Identify the system or version, applicable lifecycle framework, decision gate or activity and evidence. Natural systems can be described through biological or ecological histories, but need not be assigned an engineered stage when it is inapplicable.

#### 11.1.1 Concept/need exploration

**Definition.** Focuses on framing a need, understanding parties and outcomes, and exploring candidate concepts.

A regional transport initiative may compare ways to improve access before committing to a particular infrastructure design; engineering teams may investigate feasible alternatives and stakeholder needs. Record the opportunity or problem framing, alternatives, intended beneficiaries and evidence of investigation. This phase is not proof that a defined or realized product exists. Concept exploration may recur during service operation when needs or constraints change, and the resulting concept can be treated as a separately scoped work product.

#### 11.1.2 Definition/development

**Definition.** Develops a selected concept through definition, architecture, requirements, detailed design and/or realization.

A water-treatment project may refine capacity requirements, evaluate interfaces, design equipment and construct testable elements. Development includes activities before full operational integration and may be iterative or overlap with later stages. Specify the version, design or build status, decisions, requirements and evidence. A completed specification does not establish that the implementation has been built or meets those requirements; design, realized configuration and observed performance require separate assertions.

#### 11.1.3 Integration/verification/transition

**Definition.** Focuses on bringing constituents together, verifying requirements, assessing acceptance or intended-use readiness, and transitioning into use.

A new rail service may integrate signals, vehicles, infrastructure and operating procedures, perform defined tests and arrange handover before regular delivery. Integration establishes relationships; verification checks specified requirements; validation and acceptance address intended use and agreed criteria under applicable conditions. Record the tested configuration, test conditions, evidence, responsible acceptance or transition parties and unresolved results. Deployment does not automatically imply that all claims are verified, validated or accepted.

#### 11.1.4 Operation/support

**Definition.** Delivers the operational capability while performing support, monitoring, maintenance and permitted changes.

An electric utility operates infrastructure, dispatches resources, maintains equipment and responds to failures. A software service may continue operation while releases are tested and deployed; constituents can simultaneously occupy other lifecycle stages. Identify the delivered capability, configuration, operating period, support roles, maintenance and upgrade activities. “In operation” does not imply constant availability, validated performance or that development has ended. Distinguish intended support policies from observed supportability and results.

#### 11.1.5 Retirement/disposal/repurposing

**Definition.** Withdraws or decommissions a specified capability, disposes of assets, or transitions assets to a new use.

A retired pump may be removed, refurbished for another service, recycled or disposed of; an old software platform may be disconnected while historic records remain accessible. Identify the retired baseline and functional scope, transition conditions, downstream dependencies, retained assets and any continuing obligations. Retirement of a function or configuration is not necessarily destruction of all constituent material or termination of the broader organizational identity. Repurposing may establish a new product or service context.

### 11.2 Mode of change

Mode of change characterizes how a stated configuration, structure, rules or population evolve relative to the chosen horizon. It differs from concerning which lifecycle activity is underway. A system in operation may undergo gradual tuning, radical restructuring, selection or degradation simultaneously at different constituent levels. Identify the changing attributes, comparison baseline, magnitude or mechanism, time interval and evidence rather than treating stability and change as timeless properties.

#### 11.2.1 Stable/slow-changing

**Definition.** The relevant composition, organization or governing rules change comparatively little during the stated horizon.

A fixed manufacturing installation may retain its equipment layout and control logic throughout a study even as production rates change. Specify the relevant attributes, duration, reference baseline and a tolerance for what counts as immaterial change. Stability here refers to persistence or slow change of configuration/rules, not necessarily to equilibrium or Lyapunov stability of state dynamics. A different timescale or resolution may expose additional changes and justify a different classification.

#### 11.2.2 Incremental/adaptive

**Definition.** Configuration or governing settings change through relatively gradual adjustments, maintenance, learning or replacements under a stated criterion.

A service may introduce modest workflow improvements, a set of devices receive component updates, or a controller revise gains over time. Record which parts or rules change and the rate or magnitude relative to the baseline. Incremental change need not be adaptive (a scheduled replacement may follow no feedback), and adaptation need not be incremental (a policy can change abruptly). State the update mechanism and distinguish observed improvement from an intended improvement objective.

#### 11.2.3 Transformational/rearchitecting

**Definition.** A consequential structural, functional or institutional redesign or transition alters the organization or regime of the system.

A facility may replace an integral production architecture with modular cells, or a public service may be reorganized across jurisdictions and responsibilities. The system's identity may persist or be redefined; specify the criterion and the relevant discontinuities. Major change is relative to what matters for the inquiry, not only cost or number of changed parts. Identify the pre/post configurations, interventions or transition mechanism, consequences and evidence rather than labeling every routine update transformational.

#### 11.2.4 Evolutionary/selection-driven

**Definition.** Variants arise and are differentially retained or reproduced through a specified selection mechanism across time.

A population of organisms changes through variation, inheritance and differential reproduction; a population of independently adopted technical standards may change through variation, selection pressure and retention in a qualified analogy. Identify the population, unit of variation, source of variation, selection/reproduction or retention mechanism and timescale. A system merely changing or aging over time does not establish evolutionary selection. Distinguish genuine mechanism claims from a metaphorical use of “evolution.”

#### 11.2.5 Degrading/aging

**Definition.** Condition or usefulness declines through wear, deterioration, damage, obsolescence or related time-associated mechanisms.

A bearing may wear and degrade performance; a software version may become unsupported or incompatible despite unchanged executable behavior. Degradation of physical condition and obsolescence relative to changing external needs are distinct. Identify the affected characteristic, mechanism, usage/environment, baseline and evidence of decline. Age alone does not prove degradation or a particular failure rate; maintenance or design changes may restore or extend capability, and the rate model must be supported separately.

### 11.3 Change organization

Change organization describes how changes are initiated, authorized, coordinated and tracked. Planned configuration control, frequent delivery, decentralized emergence and reciprocal change can occur separately or together. The focus is not whether change is good or incremental, but how its production and coordination are governed or emerge. Distinguish declared change processes from actual practice, especially when undocumented changes or interactions cross system boundaries.

#### 11.3.1 Planned/baseline-controlled

**Definition.** Change is managed against identified baselines using defined approval, recording, implementation and evaluation processes.

An equipment design release may be revised only after a change request, impact analysis, approval and verification; an organization's procedure may also have controlled versions. Identify configuration items, version identifiers, authority, evidence and applicable release/implementation dates. A baseline is a controlled description, not guaranteed proof that field reality matches it. Planned change can be rapid or transformational; configuration control does not necessarily prevent unauthorized or unplanned changes.

#### 11.3.2 Continuous delivery/adaptation

**Definition.** The arrangement supports frequent deployment of changes or routine operational adaptation within a defined delivery process.

A software service may deploy successive tested releases while operating; an infrastructure controller may periodically adjust operating settings. Distinguish the release organization from a claim that the system learns or that all updates are beneficial. Specify cadence or triggers, authorization, deployment scope, rollback or fallback if applicable, monitoring and compatibility evidence. Continuous delivery can coexist with baseline control and does not imply mathematically continuous change or absence of formal review.

#### 11.3.3 Uncoordinated/emergent

**Definition.** Local changes accumulate or interact without comprehensive centralized orchestration of the whole-level outcome.

Teams may independently adopt tool changes that alter interdepartmental handoffs; participants in a network may create new connections and roles through use. Identify local actors, rules, dependencies, constraints and evidence of the emergent whole-level pattern. Uncoordinated does not mean no coordination exists at any local scale, and emergent does not establish that the result is unintended by every actor. Record planned changes at their own level alongside the broader emergent outcome.

#### 11.3.4 Co-evolution

**Definition.** Multiple interacting systems change reciprocally, such that changes in one alter conditions shaping changes in another.

A new transport technology can alter user behavior, causing policy or infrastructure changes that then influence subsequent technology adoption. A reciprocal mechanism must be supported; simple chronological parallel change or one-way adaptation is not sufficient for co-evolution. Identify the interacting referents, change pathways, relevant delay, and evidence over time; alternative causal explanations may remain. Reciprocal development can occur through intentional intervention, selection or negotiated practice rather than requiring one specific evolutionary algorithm.

### 11.4 Temporal continuity

Temporal continuity concerns the persistence or termination of the identified system despite changes in constituents, configuration or activity. The key issue is the identity criterion: what fact would justify saying that the same system persists across time rather than a new one having appeared? Physical serial identifier, legal continuity, stable mission, historical lineage or a documented service contract may be relevant depending on scope. Duration alone does not establish identity continuity.

#### 11.4.1 Ephemeral

**Definition.** The organized arrangement exists for a limited event or interval under a stated assembly and dissolution criterion.

A temporary coordination team may form for an event and disband afterward; an itinerant sensor deployment may exist for a short campaign. Record the identifying event, membership and boundary, beginning/end or dissolution rule, and any persistent constituent systems. Ephemeral does not imply low importance, instability or lack of consequences after dissolution. Individual constituents or supporting institutions may persist far longer than the temporary organized whole.

#### 11.4.2 Persistent

**Definition.** The same identified system persists across a comparatively long interval under a stated identity-continuity rule.

A hospital authority or water service may remain the same institutional or service referent while changing operating conditions and replacing assets. Identify the relevant criterion of continuity, the observed interval and evidence of persisted identity. Persistent does not mean unchanged configuration, eternal existence or uninterrupted service; downtime and reorganizations can occur while identity persists. Different inquiries may use different continuity criteria that must be stated.

#### 11.4.3 Reconstituting

**Definition.** Constituents, membership or configuration change while a higher-level identity is maintained according to a specified continuity criterion.

An ongoing research community can persist through turnover of members; a utility may replace nearly all equipment over time while continuing its recognized service role. Record what is preserved (e.g. legal identity, mission, lineage, contract or recognized relationships), what changes, change events and stakeholders' interpretations. Reconstitution and mere persistence can overlap; if continuity itself is disputed or criteria change, preserve alternative claims. Replacement alone neither proves nor disproves persistent identity.

### Classification guidance

For a service using an upgraded platform, the operating service can remain in 11.1.4 while a new release is in 11.1.2 or 11.1.3 and an old version in 11.1.5. The service may change incrementally (11.2.2), use baseline-controlled continuous delivery (11.3.1, 11.3.2) and reconstitute its assets while preserving identity (11.4.3). Assign assertions to versions and valid times. Never overwrite historical claims simply because the configuration has changed.

## Mathematical foundations

These expressions provide analytical tools for the axis; they are not prerequisites for assigning supported qualitative descriptions. The examples use stipulated values, not empirical observations. Symbols are local to each formulation. For unfamiliar notation, see the [mathematics reading guide](../../reading-the-mathematics.md).

**Formalisms:** [Time-dependent configuration and baselines](#time-dependent-configuration-and-baselines) · [Survival reliability from a hazard rate](#survival-reliability-from-a-hazard-rate) · [Discounted expected lifecycle cost](#discounted-expected-lifecycle-cost)

### Time-dependent configuration and baselines

**Intuition.** A system can remain recognizably the same service or institution even when its parts and rules change. Configuration records describe particular arrangements over time, while identity records explain what is treated as continuing.

Represent a time-dependent configuration as:

<a id="axis-11-formula-01"></a>

$$
C(t)=\bigl(E(t),R(t),\theta(t),b(t)\bigr),
$$

where $E(t)$ is the element set, $R(t)$ the current relationships, $\theta(t)$ element/rule attributes, and $b(t)$ the system boundary. A released baseline $C^{(v)}$ is a controlled **snapshot**, which need not equal the live configuration if undocumented changes occur. Model migration events with $C^{(v+1)}=T(C^{(v)},e_v)$, retaining a trace to the change rationale and evidence.

**How to read it.** $C(t)$ is a collection of four descriptions at time $t$: elements $E(t)$, relationships $R(t)$, attributes or rules $\theta(t)$, and boundary $b(t)$. Parentheses group the components into an ordered tuple. In the inline version-transition expression, superscripts $(v)$ and $(v+1)$ label baseline versions; $T$ applies the change event $e_v$ to an earlier configuration.

**Illustration.** A service baseline v1 has two servers and one API interface. Baseline v2 replaces one server and introduces revised authorization rules. It may retain the same persistent service ID. A change effective on Monday but entered in the registry on Wednesday requires separate valid-time and record-time fields; a release label is not proof of what was actually deployed.

**Use and limits.** Use configuration and event records for traceability, impact analysis and verification of the correct baseline. Identity continuity is a scoped decision, not a theorem implied by $C(t)$. Document undocumented changes, boundary revisions and evidence provenance.

### Survival reliability from a hazard rate

**Intuition.** Reliability asks for the probability an item has not yet failed by a mission time. The instantaneous failure tendency among items that have survived can vary with age or condition.

For components whose time-to-failure admits a hazard function $h(t)$, survival reliability is:

<a id="axis-11-formula-02"></a>

$$
R(t)=\Pr(T>t)=\exp\!\left(-\int_0^t h(s)\,ds\right).
$$

Aging is represented only if $h$ varies with time or relevant condition; a constant-hazard model does **not** imply wear-out. Maintenance and repairable-system availability require a different model of restoration and repeated failures.

**How to read it.** $T$ is time to the defined failure; $R(t)=\Pr(T>t)$ is the probability of surviving beyond $t$. $h(s)$ is the instantaneous hazard rate at age $s$, conditional on survival to that age, with inverse-time units. Integrating from 0 to $t$ accumulates the hazard into a dimensionless quantity. The exponential of its negative converts cumulative hazard into survival probability under the continuous model.

**Illustration.** Suppose the time to first failure has constant hazard 0.01 per year. After 10 years the integral is $0.01\times10=0.1$; $R(10)=e^{-0.1}\approx0.905$. That is a modeled survival probability, not a prediction that an individual component will fail at a particular age.

**Use and limits.** This relation assumes a time-to-failure distribution admitting the stated hazard representation, initialized with survival at time zero. A constant hazard does not prove aging, and changing environment or heterogeneous populations may alter inferred hazard. Repeated repair/restoration calls for availability or recurrent-event models ([Axis 12](../layer-c-assessment/12-criticality-and-assurance.md)).

### Discounted expected lifecycle cost

**Intuition.** An initial purchase is only part of a design alternative's cost. Operating, maintenance, replacement and retirement costs occur later; an economic comparison needs a consistent method for expressing them at a common date.

For lifecycle economic analysis, a discounted expected cost over a specified horizon can be expressed as:

<a id="axis-11-formula-03"></a>

$$
\mathrm{LCC}(a)=C_0(a)+\sum_{t=1}^{T}
\frac{\mathbb{E}[C_t(a)]}{(1+r)^t},
$$

where $a$ is an alternative, $r$ is a justified discount rate, and $C_t$ includes appropriately defined lifecycle costs. The expression does not incorporate all nonmonetary harms; environmental and distributional consequences may need separate objectives or constraints.

**How to read it.** $a$ indexes the alternative; $C_0(a)$ is immediate cost; $C_t(a)$ is cost in future period $t$, and $\mathbb E$ gives the probability-weighted mean under a stated model. $T$ is the horizon in periods, and $r$ the discount rate per period. The factor $(1+r)^{-t}$ converts period-$t$ expected monetary cost to present-value terms. Terms use one reference date, currency and real/nominal convention.

**Illustration.** A stipulated asset costs 1,000 now and has expected cost 200 at each of the next two year-ends. At an illustrative 10% annual discount rate the total is $1000+200/1.1+200/1.1^2\approx1347.11$ monetary units, versus 1,400 undiscounted.

**Use and limits.** This engineering accounting model permits comparison under common boundaries, horizons, discount assumptions and cost uncertainty. Explore sensitivity to rate and cost estimates; include any residual value consistently. It does not capture every societal or environmental harm, and the illustration is not a recommendation for a real discount rate or economic decision.

## Analytical implications and related axes

**Caveats.** An operational system often has components in different lifecycle phases simultaneously. “Retired” refers to a particular function or baseline, not necessarily disappearance of all material. In social or ecological systems, phases should be defined cautiously and empirically.

**Analytical implications.** Systems engineering uses lifecycle plans, configuration management, technology readiness, obsolescence analysis, requirements traceability, and maintenance optimization. Systems science uses path dependence, evolutionary modeling, regime transitions, adaptive cycles, and longitudinal network analysis.

A lifecycle description identifies the activities and decisions through which a system is conceived, realized, operated, modified, supported, and retired. An **evolutionary description** explains how its structure or behavior changes, including unplanned adaptation, replacement, selection, aging, and path dependence. The distinction matters because an infrastructure network may be continuously operational while individual devices are being designed, installed, maintained, and decommissioned at the same time.

![A persistent system identifier linked to successive configuration baselines, with separate valid and record times.](../../img/axes/12-identity-and-time.png)

*Figure 12. Changes in configuration and claim-entry date are not necessarily changes of referent identity. Intervals are illustrative.*

Versioning and identity require explicit rules. If every server in a cloud service is replaced, is it the same service? Often yes under a continuity rule based on mission, institutional identity, contract, or public interface. If an organization is reorganized after a merger, different stakeholders may reasonably apply different continuity criteria. Engineers should therefore track **persistent identity**, **configuration baseline**, **membership**, **relationships**, and **valid time** separately. Historical provenance is essential for failure analysis and requirements traceability.

Aging and obsolescence are also different. Physical degradation changes performance or failure rate; technology obsolescence concerns supportability or availability of replacements even when an item functions perfectly. **Path dependence** occurs when history matters beyond present measured quantities; regulations, installed base, skills, and switching costs may make a technically attractive migration infeasible.

<a id="worked-classification"></a>

## Worked classifications

**Worked classification.** A hospital clinical platform can be in “operation” for users while individual modules undergo iterative releases and legacy interfaces approach retirement. An outage investigation may require the exact deployed configuration at the event time, not merely the design that passed earlier acceptance tests.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| A new version is automatically a new system. | A changed configuration can retain persistent referent identity; name the continuity criterion. |
| Changing state is evidence of a changing configuration. | State evolution can happen under fixed governing rules and components (Axis 8). |
| A component with a constant hazard rate necessarily wears out. | Constant hazard does not establish deterioration with age; inspect the mechanism and appropriate survival or repair model. |

## Minimum classification record

**Record at minimum:** persistent IDs, life-phase for the SoI and key constituents, baseline versions, configuration changes, effective dates, support and end-of-life status, degradation mechanisms, and identity-continuity rules.

## References

References: \[[R8](../../part-5-references/23-bibliography.md#r8), [R9](../../part-5-references/23-bibliography.md#r9), [R10](../../part-5-references/23-bibliography.md#r10), [R21](../../part-5-references/23-bibliography.md#r21)\].

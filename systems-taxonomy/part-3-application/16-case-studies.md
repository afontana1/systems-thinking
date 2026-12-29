# 16. Case studies: applying all 13 axes

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part III](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [← Previous](15-method-selection.md) · [Next →](17-cross-domain-examples.md)

---

**On this page**

- [Case A — Natural watershed under drought and land-use change](#case-a--natural-watershed-under-drought-and-land-use-change)
- [Case B — Aircraft flight-control system in a larger aircraft](#case-b--aircraft-flight-control-system-in-a-larger-aircraft)
- [Case C — Hospital medication delivery as a sociotechnical service](#case-c--hospital-medication-delivery-as-a-sociotechnical-service)
- [Case D — Regional electric power system as a cyber-physical SoS candidate](#case-d--regional-electric-power-system-as-a-cyber-physical-sos-candidate)

The examples below describe **particular systems of interest and inquiries**, not universal labels for every system bearing the same name. They demonstrate why a faceted profile is more informative than a single classification. The descriptions are hypothetical and do not establish actual evidence; cross-axis claims may concern distinct views, model versions or roles. See the [consistency tests](../part-4-ontology/semantics/consistency-tests.md) for fixed-scope examples and negative inference tests.

## Case A — Natural watershed under drought and land-use change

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

## Case B — Aircraft flight-control system in a larger aircraft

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

## Case C — Hospital medication delivery as a sociotechnical service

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

<a id="case-d--regional-electric-power-system-as-a-cyber-physical-sos"></a>

## Case D — Regional electric power system as a cyber-physical SoS candidate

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

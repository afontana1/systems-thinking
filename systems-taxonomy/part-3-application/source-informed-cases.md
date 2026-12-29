# Source-informed case profiles

[Home](../systems-taxonomy.md) · [Part III](intro.md) · [Rater protocol](classification-validation.md) · [Method exercises](method-exercises.md)

## Design and interpretation

This pilot is an independently reproducible **single-analyst desk exercise**, not an independently rated dataset or measured field study. It samples eight source packets, with twelve scoped viewpoints (four paired viewpoints of the same referent). Every view considers all thirteen axes: 156 review cells. The selection is purposive, not random or representative; it tests heterogeneity rather than measuring prevalence. Public descriptions or specification excerpts were retrieved on 2026-12-29, not archived measurements.

Codes in each cell link to the canonical descriptions. Claim bases are deliberately separated: **D** means a fact or intentional specification described explicitly by the retrieved source, interpreted through the taxonomy; **I** means a provisional analyst interpretation from the described facts; **M** means a stipulated modeling viewpoint or candidate, not an observed fact; **U** means insufficient information, not an assertion of absence; **N** means not applicable to that particular question and boundary, not universal absence. D/I/M are provisional positive labels in the pilot, not ground truth. Multiple codes in one cell may need distinct target and relation scope in production. Do not infer unlisted leaf codes are false. Where no code is warranted, U or NA is a status rather than a taxon. A published report is evidence, not automatic empirical proof.

The [CSV fixture](data/case-claims.csv) contains all 156 cells, scope, source IDs, and rationales. The [source register](data/case-sources.csv) makes those source IDs resolvable. Readers can use these compact entries as a review key; hide the key from independent raters in the study. 

## Evidence packets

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

## Scoped reference profiles

### P01 — Watershed, generic outlet-defined basin

**Domain:** natural physical. **Evidence:** P1. **Inquiry:** What carries precipitation to the outlet?

**Boundary:** Topographic drainage area and water pathways to one stipulated outlet; exclude governance.

**Scope:** Rainfall/runoff event; generic representation, not a specific observational interval.

**Important missing evidence:** 4.5 engineering role not assigned; water-balance candidates need actual site fluxes and storage.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.1.1 Physical self-organization](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#111-physical-self-organization) | I | Landform and gravity organize a physical drainage system; particular basin genesis not established. |
| 2 | [2.1.3 Chemical/thermal/fluid](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#213-chemicalthermalfluid) | I | Water and physical land processes are the focal substrate. |
| 3 | [3.1.2 Transport/distribute](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#312-transportdistribute); [3.2.1 Matter/material](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#321-mattermaterial) | I | Water movement to the outlet is a descriptive process acting on matter, not an intention. |
| 4 | Not applicable | N | No engineering role requested for the natural drainage inquiry. |
| 5 | [5.1.3 Integrated system](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#513-integrated-system) | I | Treat the full chosen drainage area as the integrated unit, not a single channel. |
| 6 | Unknown | U | No site graph, component or interface model supplied. |
| 7 | [7.1.4 Perceptual/analytical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#714-perceptualanalytical); [7.2.1 Open](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open) | I | Drainage area drawn for outlet inquiry; precipitation and runoff cross the scoped water balance. |
| 8 | [8.1.2 Continuous-time](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#812-continuous-time) | M | Candidate continuous stock/flow approximation of runoff between events; not a calibrated model. |
| 9 | Unknown | U | No mechanism or metric tested for complexity or adaptation. |
| 10 | Not applicable | N | No controller, selected regulatory action or institutional authority in this physical-only inquiry. |
| 11 | Unknown | U | No site history or baseline supplied. |
| 12 | Unknown | U | No stakeholder consequence or assurance requirement specified. |
| 13 | [13.3.1 Mechanistic/formal modelable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1331-mechanisticformal-modelable) | M | A conservation model is a candidate; actual data/model adequacy unknown. |

### P02 — Watershed — outlet monitor viewpoint

**Domain:** measurement/model. **Evidence:** P1. **Inquiry:** What can a single outlet monitoring site tell us about runoff?

**Boundary:** Outlet observation and upstream drainage contribution; do not equate observed flow with all storage.

**Scope:** Same conceptual rainfall event; upstream conditions unspecified.

**Important missing evidence:** Need precipitation, storage and distributed observations to constrain unobserved dynamics.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | Unknown | U | Origin of a particular monitoring installation not documented. |
| 2 | [2.3.2 Information/knowledge-organizing](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#232-informationknowledge-organizing) | I | Focus is records of streamflow observations, not the water body as a whole. |
| 3 | [3.1.3 Store/buffer](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#313-storebuffer); [3.2.3 Information](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#323-information) | M | Storing an observation series is a proposed capability under this inquiry, not measured performance. |
| 4 | [4.5.2 Enabling/support system](../part-2-axes/layer-a-identity/04-engineering-context.md#452-enablingsupport-system) | M | Observation process is treated as enabling the basin analysis, not the basin itself. |
| 5 | [5.2.1 Micro/local](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#521-microlocal) | I | Outlet observation is local relative to the basin-level inquiry. |
| 6 | Unknown | U | No sensor network topology supplied. |
| 7 | [7.1.2 Functional/logical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#712-functionallogical) | I | Boundary of selected measurement process distinguishes observation from upstream environment. |
| 8 | [8.1.3 Discrete-time](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#813-discrete-time) | M | A sampled streamflow series is a discrete-time representation; sampling period not specified. |
| 9 | Unknown | U | Does not follow from basin-scale complexity. |
| 10 | Unknown | U | Monitoring is not evidence of feedback control. |
| 11 | Unknown | U | Specific station lifecycle not supplied. |
| 12 | Unknown | U | No measurement use or performance threshold set. |
| 13 | [13.1.1 Directly measurable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1311-directly-measurable); [13.1.3 Partially observable/latent](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1313-partially-observablelatent) | I | Outlet flow is the measurement target; upstream storage is not fully observed by that single output. Directness here means a reported measurement result, not proof of a specific sensor method. |

### P03 — International Space Station — orbital platform

**Domain:** engineered physical. **Evidence:** P2. **Inquiry:** What is the orbital research platform?

**Boundary:** On-orbit modules, integrated hardware and onboard laboratory; exclude ground partner organizations.

**Scope:** Operational period described by NASA; no configuration snapshot.

**Important missing evidence:** Do not infer unrestricted autonomy, reliability, or formal SoS subtype.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#121-engineered-artifact) | D | NASA identifies the built orbital research platform. |
| 2 | [2.5.4 Multi-domain hybrid](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#254-multi-domain-hybrid) | I | Hardware, human crews and information/communications participate in the platform. |
| 3 | [3.1.6 Coordinate/integrate](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#316-coordinateintegrate); [3.3.1 Intended/explicit](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#331-intendedexplicit) | I | Integrated research capability with explicit scientific purpose. |
| 4 | [4.1.3 Integrated product platform](../part-2-axes/layer-a-identity/04-engineering-context.md#413-integrated-product-platform) | I | Treat orbital platform as integrated product platform relative to research capability. |
| 5 | [5.1.3 Integrated system](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#513-integrated-system) | I | Whole orbital platform is the focal integrated unit. |
| 6 | [6.1.2 Modular](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#612-modular) | I | Construction through multiple elements/modules supports a modular structural view, not loose operational coupling. |
| 7 | [7.1.1 Physical/material](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#711-physicalmaterial); [7.2.1 Open](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open) | I | Physical platform boundary; crew/vehicle and communications exchanges. |
| 8 | Unknown | U | No dynamic model or regime selected. |
| 9 | Unknown | U | NASA's generic complexity description does not establish a quantitative class. |
| 10 | Unknown | U | Specific tasks, supervision and autonomy delegation not established. |
| 11 | [11.1.4 Operation/support](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1114-operationsupport) | D | NASA describes continuous crewed operation and operations. |
| 12 | Unknown | U | No particular hazard analysis, mission threshold or assurance evidence reviewed. |
| 13 | Unknown | U | No specified sensor/output and state observability analysis. |

### P04 — International Space Station — international program

**Domain:** sociotechnical. **Evidence:** P2. **Inquiry:** How is the program's collaboration organized?

**Boundary:** Partner program, flight crews, operations, launch and training facilities, communication and scientific community.

**Scope:** Program organization described by NASA, not a dated rights matrix.

**Important missing evidence:** Constituent operational/managerial independence must be independently checked before SoS subtype.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.2 Designed institutional arrangement](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#122-designed-institutional-arrangement) | I | Intentional international program arrangement, distinct from hardware manufacture. |
| 2 | [2.5.2 Sociotechnical](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#252-sociotechnical) | I | People, organizations and technical infrastructure form the program view. |
| 3 | [3.1.6 Coordinate/integrate](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#316-coordinateintegrate); [3.2.3 Information](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#323-information) | I | Program coordination and communications are explicitly in scope. |
| 4 | [4.3.2 Extended enterprise](../part-2-axes/layer-a-identity/04-engineering-context.md#432-extended-enterprise) | I | Extended enterprise viewpoint fits distributed partner activity; not proof of SoS. |
| 5 | [5.2.3 National/global/planetary](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#523-nationalglobalplanetary) | D | Globally distributed facilities and international partners establish extent under this boundary. |
| 6 | [6.4.4 Heterogeneous interoperating](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#644-heterogeneous-interoperating) | I | Different facilities and activities participate in an integrated program; detailed interoperability not tested. |
| 7 | [7.1.3 Organizational/jurisdictional](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#713-organizationaljurisdictional) | I | Organizational program scope distinct from exterior of orbital hardware. |
| 8 | Unknown | U | No operational or organizational dynamics model selected. |
| 9 | Unknown | U | Interdependence described, but testable complexity mechanism/scale absent. |
| 10 | Unknown | U | International collaboration alone is insufficient for a named governance subtype. |
| 11 | [11.1.4 Operation/support](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1114-operationsupport) | D | Program described as operating. |
| 12 | Unknown | U | No evaluated mission or stakeholder risk criterion supplied. |
| 13 | [13.3.3 Qualitative/soft-systems modelable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1333-qualitativesoft-systems-modelable) | M | Qualitative stakeholder/relationship analysis is a plausible approach, not validated. |

### P05 — TCP — normative protocol specification

**Domain:** formal/information. **Evidence:** P3. **Inquiry:** Which abstract communication rules are defined?

**Boundary:** RFC 9293 state and service rules, not a specific host implementation or global internet.

**Scope:** RFC 9293 (2022), documented specification.

**Important missing evidence:** Protocol defines intended behavior; actual network reliability and latency not established.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.3 Designed abstract/formal system](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#123-designed-abstractformal-system) | D | RFC is a deliberately specified formal protocol. |
| 2 | [2.3.3 Formal/conceptual](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#233-formalconceptual) | I | Focal object is the abstract normative specification, not physical computers. |
| 3 | [3.1.2 Transport/distribute](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#312-transportdistribute); [3.2.3 Information](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#323-information); [3.3.1 Intended/explicit](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#331-intendedexplicit) | D | Protocol specifies intended byte-stream transport. |
| 4 | [4.5.2 Enabling/support system](../part-2-axes/layer-a-identity/04-engineering-context.md#452-enablingsupport-system) | M | Treat protocol as an enabling formal system for an application architecture, not an entire product. |
| 5 | [5.1.2 Assembly/module/subsystem](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#512-assemblymodulesubsystem) | I | Scope is one protocol layer within the communication stack. |
| 6 | [6.1.3 Layered/stratified](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#613-layeredstratified) | I | Stack perspective separates transport from underlying IP and higher applications. |
| 7 | [7.1.2 Functional/logical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#712-functionallogical) | I | Service and protocol interfaces define logical scope. |
| 8 | [8.1.4 Discrete-event](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#814-discrete-event) | I | Selected state-machine specification reacts to segment and timer events. |
| 9 | Unknown | U | Specification alone does not establish complexity or emergent effects. |
| 10 | [10.1.3 Closed-loop/feedback](../part-2-axes/layer-b-characteristics/10-control-and-governance.md#1013-closed-loopfeedback) | I | Acknowledgments/retransmission provide feedback for the specified transport task; not governance. |
| 11 | Unknown | U | Current implementation lifecycle not established by a reference specification. |
| 12 | [12.2.1 Reliability/availability](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#1221-reliabilityavailability) | I | Reliability of delivery is an explicit quality concern; no numeric guarantee. |
| 13 | [13.3.1 Mechanistic/formal modelable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1331-mechanisticformal-modelable) | I | State-machine and formal service descriptions supply formal modelability, not validated implementation. |

### P06 — TCP — two endpoint connection

**Domain:** computational operational. **Evidence:** P3. **Inquiry:** What exchanges cross a modeled TCP connection boundary?

**Boundary:** Two modeled endpoints and their transport state; exclude underlying routers and applications.

**Scope:** Nominal connection scenario in RFC; no measured trace.

**Important missing evidence:** Need implementation, loss/timing trace and environment to estimate behavior.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.3 Designed abstract/formal system](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#123-designed-abstractformal-system) | I | Protocol rules are designed; no claim about particular implementing artifact history. |
| 2 | [2.3.1 Digital/software-executed](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#231-digitalsoftware-executed) | M | Assume software-executed endpoints in this scenario, not a claim about all implementations. |
| 3 | [3.1.2 Transport/distribute](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#312-transportdistribute); [3.2.3 Information](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#323-information) | I | Byte-stream data movement across endpoints is focal operation. |
| 4 | [4.5.1 Constituent/subsystem](../part-2-axes/layer-a-identity/04-engineering-context.md#451-constituentsubsystem) | M | Connection is considered a constituent of a stipulated application communication service. |
| 5 | Unknown | U | Two modeled endpoints establish a count, not a physical geographic extent; no operational geographic scale supplied. |
| 6 | Unknown | U | Underlying network graph excluded; not a mesh/star assertion. |
| 7 | [7.1.2 Functional/logical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#712-functionallogical); [7.2.1 Open](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open); [7.3.3 Feedback-coupled](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#733-feedback-coupled) | I | Logical endpoint interface; segments and acknowledgments exchanged with environment and feedback affects transmission. |
| 8 | [8.1.4 Discrete-event](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#814-discrete-event) | M | Discrete-event model of state, segment and timer transitions. |
| 9 | Unknown | U | No measured system or complexity criterion. |
| 10 | [10.1.3 Closed-loop/feedback](../part-2-axes/layer-b-characteristics/10-control-and-governance.md#1013-closed-loopfeedback) | I | ACK and retransmission decisions respond to feedback for transport. |
| 11 | Unknown | U | No instance lifetime or baseline. |
| 12 | [12.2.1 Reliability/availability](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#1221-reliabilityavailability) | I | Correct/reliable delivery is the studied quality concern, not observed service reliability. |
| 13 | [13.5.1 Conceptual hypothesis](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1351-conceptual-hypothesis) | M | Illustrative connection model only; no calibration or validation data. |

### P07 — Landsat 9 — orbital imaging satellite

**Domain:** engineered sensing. **Evidence:** P4. **Inquiry:** What is the imaging capability and its observation boundary?

**Boundary:** Satellite and OLI/TIRS instruments; terrestrial surface observed externally.

**Scope:** USGS mission description, nominal imaging, not telemetry snapshot.

**Important missing evidence:** Imaging does not imply full satellite state observability or validated environmental model.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#121-engineered-artifact) | D | Satellite and instruments are engineered artifacts. |
| 2 | [2.5.1 Cyber-physical](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#251-cyber-physical) | I | Orbital platform and its sensing/digital data processing form physical/information system view. |
| 3 | [3.1.1 Transform/process](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#311-transformprocess); [3.2.3 Information](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#323-information) | I | Transform sensed radiation into informational observations. |
| 4 | [4.1.3 Integrated product platform](../part-2-axes/layer-a-identity/04-engineering-context.md#413-integrated-product-platform) | I | Treat hardware and imaging instruments as one mission platform. |
| 5 | [5.1.3 Integrated system](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#513-integrated-system) | I | Selected whole satellite integrates instruments. |
| 6 | [6.1.2 Modular](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#612-modular) | I | Distinct OLI and TIRS instrument modules; details of interfaces unavailable. |
| 7 | [7.1.1 Physical/material](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#711-physicalmaterial); [7.2.1 Open](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open) | I | Physical platform receives radiative energy from external target; focal energy flow. |
| 8 | Unknown | U | No selected dynamic model or operating regime defined. |
| 9 | Unknown | U | No complexity or adaptation metric. |
| 10 | Unknown | U | Mission autonomy and human oversight not established by instrument overview. |
| 11 | [11.1.4 Operation/support](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1114-operationsupport) | I | Mission description discusses collecting observations; specific baseline not reviewed. |
| 12 | Unknown | U | No quantified mission consequence or quality requirements review. |
| 13 | [13.1.1 Directly measurable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1311-directly-measurable); [13.1.2 Indirectly observable/inferable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1312-indirectly-observableinferable) | I | Radiometric signals measured by instruments; surface/environmental properties can be inferred with models, not necessarily uniquely. |

### P08 — Yellowstone wolf–elk interaction

**Domain:** ecological. **Evidence:** P5. **Inquiry:** Which interaction and intervention evidence supports ecological analysis?

**Boundary:** Wolf and prey populations and linked ecological processes; not park authority as a controller.

**Scope:** Post-reintroduction ecological history described by NPS; multiple conditions.

**Important missing evidence:** Population change cannot be attributed only to wolves; avoid definitive chaos/causation.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.3.1 Human-modified natural system](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#131-human-modified-natural-system) | D | NPS describes human reintroduction into natural ecological community. |
| 2 | [2.2.3 Ecological/multi-species](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#223-ecologicalmulti-species) | I | Multiple interacting species are focal constituents. |
| 3 | [3.2.5 Living agents and welfare](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#325-living-agents-and-welfare); [3.3.4 No assigned teleological purpose](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#334-no-assigned-teleological-purpose) | I | Living populations are focal operands; descriptive dynamics do not assign a system-level designed goal. |
| 4 | Not applicable | N | No engineering role selected for ecological view. |
| 5 | [5.1.4 System of systems/ecosystem](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#514-system-of-systemsecosystem) | I | Multi-population ecological view, not an engineered SoS claim. |
| 6 | [6.2.5 Multilayer/multiplex](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#625-multilayermultiplex) | M | A multilayer food-web model is a candidate if trophic/control layers are defined; not observed topology. |
| 7 | [7.1.4 Perceptual/analytical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#714-perceptualanalytical) | I | Selected ecological scope is analytical; management jurisdiction is not assumed to be ecological boundary. |
| 8 | Unknown | U | No population model fit, time discretization or nonlinear regime demonstrated. |
| 9 | [9.2.3 Complex/emergent](../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#923-complexemergent) | M | Interaction-dependent collective ecological response is a candidate for investigation; source describes multiple drivers but emergence or a complexity metric is not demonstrated. |
| 10 | Not applicable | N | Focal ecological relation is not a designed controller task; management actor excluded. |
| 11 | [11.2.4 Evolutionary/selection-driven](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1124-evolutionaryselection-driven) | M | Evolutionary/selection-driven change is a possible long-horizon inquiry, not established for this particular interval. |
| 12 | Unknown | U | No specific ecological decision threshold or consequence assessment supplied. |
| 13 | [13.4.2 Epistemic/knowledge-limited](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1342-epistemicknowledge-limited) | I | Multiple drivers and limited causal separation imply knowledge limitations under the question. |

### P09 — NOAA water-level station network

**Domain:** observational service. **Evidence:** P6. **Inquiry:** What does the published data service provide?

**Boundary:** Active/historic station selection and water-level publication; not coastal water itself.

**Scope:** Public service description; stated update interval, not verified data quality.

**Important missing evidence:** Publishing cadence does not establish sampling or sensor accuracy.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#121-engineered-artifact) | I | Monitoring infrastructure is intentionally established; particular station history unknown. |
| 2 | [2.3.2 Information/knowledge-organizing](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#232-informationknowledge-organizing) | I | Focal data service organizes and supplies station observations. |
| 3 | [3.1.2 Transport/distribute](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#312-transportdistribute); [3.2.3 Information](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#323-information) | D | Published water-level information distributed to users. |
| 4 | [4.2.2 Continuous operational service](../part-2-axes/layer-a-identity/04-engineering-context.md#422-continuous-operational-service) | I | Recurring operational data service; no service-level guarantee inferred. |
| 5 | [5.2.3 National/global/planetary](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#523-nationalglobalplanetary) | I | Multi-region US coverage in listing. |
| 6 | Unknown | U | No data network topology or implementation provided. |
| 7 | [7.1.2 Functional/logical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#712-functionallogical); [7.2.1 Open](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open) | I | Service boundary and published information exchange. |
| 8 | [8.1.3 Discrete-time](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#813-discrete-time) | I | Six-minute publication cadence describes discrete-time output representation, not physical tides. |
| 9 | Unknown | U | No structural complexity measure. |
| 10 | Unknown | U | Publishing service not evidence of feedback control. |
| 11 | [11.1.4 Operation/support](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1114-operationsupport) | D | Site lists active/historical stations and a recurring publication service. |
| 12 | Unknown | U | No stakeholder decision consequence or availability data. |
| 13 | [13.1.1 Directly measurable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1311-directly-measurable) | D | Water level is the named reported observation; no accuracy guarantee or whole-ocean observability. |

### P10 — ICANN — organization, Board and community

**Domain:** institutional. **Evidence:** P7. **Inquiry:** How are roles and responsibilities differentiated?

**Boundary:** Board, organization and participating community; not technical DNS packet routing.

**Scope:** Public organizational description; no legal adjudication or dated mandate interpretation.

**Important missing evidence:** Need bylaws/decision-specific evidence before stronger governance assertions.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.2 Designed institutional arrangement](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#122-designed-institutional-arrangement) | I | Institutionally established arrangement with differentiated roles. |
| 2 | [2.4.3 Institutional/cultural](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#243-institutionalcultural); [2.4.2 Organizational/process-centered](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#242-organizationalprocess-centered) | I | Institutional roles and organizational processes are primary substrate. |
| 3 | [3.1.6 Coordinate/integrate](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#316-coordinateintegrate); [3.2.4 Value/rights/commitments](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#324-valuerightscommitments) | I | Coordination and allocation of decision rights in program organization. |
| 4 | [4.3.3 Institutional/sectoral enterprise](../part-2-axes/layer-a-identity/04-engineering-context.md#433-institutionalsectoral-enterprise) | I | Institutional governance enterprise viewpoint. |
| 5 | Unknown | U | No agreed geographic or component resolution in the source excerpt. |
| 6 | Unknown | U | Organizational roles do not imply a communication topology. |
| 7 | [7.1.3 Organizational/jurisdictional](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#713-organizationaljurisdictional) | I | Organizational and responsibility boundary between role groups. |
| 8 | Unknown | U | No formal dynamical model. |
| 9 | Unknown | U | No demonstrated adaptation/complexity mechanism. |
| 10 | [10.4.2 Hierarchical delegation](../part-2-axes/layer-b-characteristics/10-control-and-governance.md#1042-hierarchical-delegation); [10.4.4 Collaborative/voluntary](../part-2-axes/layer-b-characteristics/10-control-and-governance.md#1044-collaborativevoluntary) | I | CEO accountability/Board strategy and plans suggest role-specific delegation; community participation described as generally voluntary. These are different relation scopes. |
| 11 | Unknown | U | No lifecycle baseline or change history assessed. |
| 12 | Unknown | U | No stakeholder criterion and loss scenario evaluated. |
| 13 | [13.3.3 Qualitative/soft-systems modelable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1333-qualitativesoft-systems-modelable) | M | Qualitative rights/stakeholder mapping suitable candidate, without legal assurance. |

### P11 — Electricity grid — interconnected power network

**Domain:** physical infrastructure. **Evidence:** P8. **Inquiry:** What is the network's physical delivery role?

**Boundary:** Generating and transmission/distribution paths supplying demand; not regulatory bodies.

**Scope:** EIA generic US interconnected-grid overview; no live grid state.

**Important missing evidence:** No dispatch, safety, capacity or disruption calculation; not a specific network graph.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.1 Engineered artifact](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#121-engineered-artifact) | I | Engineered electricity infrastructure. |
| 2 | [2.1.2 Electrical/electromagnetic](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#212-electricalelectromagnetic) | D | Electricity generation/delivery infrastructure is focal. |
| 3 | [3.1.2 Transport/distribute](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#312-transportdistribute); [3.2.2 Energy](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#322-energy) | D | Network delivers electricity, an energy operand. |
| 4 | [4.1.3 Integrated product platform](../part-2-axes/layer-a-identity/04-engineering-context.md#413-integrated-product-platform) | I | Integrated technical platform viewpoint within infrastructure. |
| 5 | [5.1.4 System of systems/ecosystem](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#514-system-of-systemsecosystem) | I | Multiple interconnected networks; ecosystem-level extent, not proof of a governance SoS subtype. |
| 6 | [6.2.3 Mesh/peer-to-peer](../part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#623-meshpeer-to-peer) | I | Multiple paths for power to flow support a mesh-like network interpretation at interconnection scale, without exact topology. |
| 7 | [7.1.4 Perceptual/analytical](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#714-perceptualanalytical); [7.2.1 Open](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open) | I | Selected grid extent is analytical; energy supplied to consumers across boundary. |
| 8 | [8.1.2 Continuous-time](../part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#812-continuous-time) | M | Continuous electrical dynamics are a candidate depending on time scale; no actual model provided. |
| 9 | [9.1.3 Highly interconnected/networked](../part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#913-highly-interconnectednetworked) | I | Multiple networks and paths establish networked structure, not quantified connectivity. |
| 10 | Unknown | U | No particular physical controller loop specified in this view. |
| 11 | [11.1.4 Operation/support](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1114-operationsupport) | I | Description is of operating delivery infrastructure. |
| 12 | [12.2.1 Reliability/availability](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#1221-reliabilityavailability) | I | EIA describes reliability as a quality concern; actual availability unknown. |
| 13 | [13.3.1 Mechanistic/formal modelable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1331-mechanisticformal-modelable) | M | Network-flow or circuit-based model is a candidate; no parameters or validation. |

### P12 — Electricity grid — balancing authority function

**Domain:** organizational control. **Evidence:** P8. **Inquiry:** How is supply/demand balancing coordinated?

**Boundary:** Balancing authority's role, demand/generation/transfer inputs; not entire physical network.

**Scope:** Generic operating responsibility described by EIA, no specific control algorithm.

**Important missing evidence:** Responsibility is not proof of a feedback implementation, topology, or performance.

| Axis | Recorded codes/status | Basis | Rationale |
|---:|---|---|---|
| 1 | [1.2.2 Designed institutional arrangement](../part-2-axes/layer-a-identity/01-origin-and-genesis.md#122-designed-institutional-arrangement) | I | Deliberate organizational arrangement for balancing responsibility. |
| 2 | [2.5.2 Sociotechnical](../part-2-axes/layer-a-identity/02-composition-and-substrate.md#252-sociotechnical) | I | Coordination of human organizations and physical grid operations. |
| 3 | [3.1.5 Control/regulate](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#315-controlregulate); [3.2.2 Energy](../part-2-axes/layer-a-identity/03-function-purpose-capability.md#322-energy) | D | Balancing energy supply and demand is stated responsibility. |
| 4 | [4.2.2 Continuous operational service](../part-2-axes/layer-a-identity/04-engineering-context.md#422-continuous-operational-service) | I | Ongoing coordination service as an engineering-context role. |
| 5 | [5.2.2 Facility/community/regional](../part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md#522-facilitycommunityregional) | I | Balancing authority has a defined part of larger power system; exact extent unspecified. |
| 6 | Unknown | U | No central/decentral decision algorithm documented. |
| 7 | [7.1.3 Organizational/jurisdictional](../part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#713-organizationaljurisdictional) | I | Authority has organizational scope. Energy transfer across a separate physical grid boundary is not a claim about this organizational boundary. |
| 8 | Unknown | U | No specific dynamic representation supplied. |
| 9 | Unknown | U | No complexity or learning evidence. |
| 10 | Unknown | U | Balancing responsibility is established, but actual supervisory control architecture and feedback mechanisms are not specified. |
| 11 | [11.1.4 Operation/support](../part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md#1114-operationsupport) | D | EIA describes current operating task generically. |
| 12 | [12.1.3 Mission-/service-critical](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#1213-mission-service-critical); [12.2.1 Reliability/availability](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md#1221-reliabilityavailability) | I | Supply continuity and reliability motivate service-critical inquiry; quantitative risk not assessed. |
| 13 | [13.3.1 Mechanistic/formal modelable](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1331-mechanisticformal-modelable) | M | Power balance modeling appropriate candidate, requiring telemetry and network assumptions. |

## Paired viewpoint findings

- **P01/P02:** drainage water and its measurement record have different boundaries, operands and modelability; recording outlet flow does not make upstream storage directly observable.
- **P03/P04:** the same ISS label names an orbital platform or an international enterprise. Composition, engineering role, boundary and authority differ. Neither profile proves a particular SoS governance subtype.
- **P05/P06:** a protocol specification is a designed formal object; an executing connection is a stipulated operational witness. Intended transport reliability does not establish measured performance.
- **P11/P12:** physical electricity topology and organizational balancing responsibilities differ. Operational coordination is not a graph topology or a fully characterized control loop.

These are differences in stated inquiries, not errors to erase. Use matched-question agreement only within one packet. The records expose both gaps and multi-label coexistence; the next study should assess whether other reviewers reach similar conclusions with the same evidence.

## Pilot limitations

US-centric public evidence and English-language documentation dominate; there are no internal design artifacts, sensor logs, independently rated labels, calibrated uncertainty or actual system-model comparisons. Domains with financial, medical, mathematical-only, informal social and purely microscopic systems need additional packets. A larger representative corpus of 50–100 distinct systems could test coverage and reproducibility. Further field classification must obtain authorization and evidence appropriate to each system.

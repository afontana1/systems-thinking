# Cross-axis consistency tests

[Home](../../systems-taxonomy.md) · [Semantic review](intro.md) · [Facet contracts](facet-contracts.md) · [Cross-axis review](cross-axis-review.md) · [Compound descriptors](compound-descriptors.md)

## Purpose and method

The following deliberately small hypothetical examples test whether the expanded vocabulary and ontology support the intended distinctions. Treat the given facts as true *only within the example*: these are not empirical descriptions of deployed systems and do not establish scientific or safety conclusions. Each case identifies one or more allowable scoped assertions, an inference that should fail or remain undetermined, and a reason. They are **editorial acceptance examples**, not an implemented reasoner, proof of empirical independence or inter-rater test.

For a real classification record, use the [shared assertion contract (Section 2.4)](../../part-1-foundations/02-taxonomy-construction.md#24-shared-assertion-contract). The same numerical code can occur in multiple qualified records with different subjects, boundaries, data, regimes or times. A code is a vocabulary reference, not a statement of fact without those qualifications.

## Worked profile: one referent, thirteen questions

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

## Targeted test cases

### CT-01 — Origin, substrate and emergence

**Given:** A deliberately designed fleet of delivery robots uses fixed local routing rules. Traffic clumping emerges from their interactions during a trial; policy parameters do not change. The equipment and code remain as designed.

**Accept:** 1.2.1 for formation; 2.5.1 for interacting computational and physical elements; 9.4.4 for a documented pattern with mechanism evidence; 9.3.1 scoped to fixed routing policies.

**Reject as an entailment:** 1.1.3 for origin of the fleet merely because traffic clumps emerge. Do not infer 9.3.3 learning from agents changing their actions under fixed rules. A pattern could support an emergence claim even though no agent learns.

### CT-02 — System-of-systems and independently governed constituents

**Given:** An integrated aircraft has many tightly coordinated subsystems, none with separate managerial authority. In a different fictional regional network, three agencies each operate useful local services outside the joint mission, manage their own budgets and lifecycle, and voluntarily agree on common dispatch coordination without centralized direction. Record these as separate referents.

**Accept:** 5.1.3 for integrated aircraft; 5.1.4 for the higher-level agency arrangement; 4.4.3 for the independently justified collaborative SoS; 10.4.4 for voluntary governance where applicable.

**Reject as an entailment:** 4.4.x from part count, scale, layered structure or geographical distribution. Nor does collaborative necessarily mean virtual, federated architecture or lack of formal rules. The same SoS evidence can support its aggregation record without creating two independent votes for SoS status.

### CT-03 — Designed architecture versus actual coupling

**Given:** A message-based dispatch service provides an alternative component through a stable contract (clients can replace a provider at a planned interface). A particular deployment has no live alternative and depends on the service for operation; an interruption halts requests immediately.

**Accept:** 6.4.2 for change/substitution at the defined interface; 7.3.2 for service-outage dependence of current clients in the specified mission. A directed dependency and measured response substantiate the latter.

**Reject as an entailment:** Loose integration therefore weak operational dependence (7.3.1). A connection, interface and dependency are separate relations. Do not infer a hazard outcome solely from the dependency without alternatives, scenario and affected stakeholder.

### CT-04 — Boundary closure versus feedback

**Given:** A fixed tank is sealed with respect to matter exchange to a specified threshold during a test. It exchanges heat and electrical energy; its heater uses measured temperature to adjust power.

**Accept:** 7.2.2 for matter during test; 7.2.1 for energy; 10.1.3 for feedback on temperature; 7.3.3 if the investigated coupling loop crosses the declared boundary.

**Reject as an entailment:** 7.2.3 approximately isolated for all quantities or 10.1.2 open-loop because energy crosses the boundary. Closure, isolation and loop structure are different questions. A below-detection reading does not prove exact zero flow.

### CT-05 — Aggregation, density and behavior

**Given:** Two loop-free directed graphs each have four nodes and six edges; they differ in arrangements (one is a bidirectional path through all four nodes; the other connects each ordered pair among three nodes and isolates the fourth). The density by the stated convention is 6/12=0.5 for both. No dynamics are supplied.

**Accept:** 5.4 count and measured density property, 6.2 topology only for documented graph layers; 9.1 structural descriptors only relative to declared comparison criteria.

**Reject as an entailment:** Same density therefore same topology, connectivity, complexity or resilience. A numeric diagnostic is not a score for all facets. No 9.2 behavioral label follows from the graph property alone.

### CT-06 — Determinism does not entail certainty

**Given:** A deterministic equation predicts a response given a parameter and initial state. The parameter is unknown and measurement noise makes several values plausible; no distribution for the physical process is postulated.

**Accept:** 8.3.1 for the equation-based representation; 13.4.2 for knowledge-limited parameter uncertainty; 13.2.2 only if evidence establishes weak practical precision for the stated identifiable distinction.

**Reject as an entailment:** Deterministic model therefore exact prediction, or parameter uncertainty therefore stochastic *process*. If a probabilistic estimate of the parameter is introduced, say what randomness represents. 13.2.3 structural non-identifiability requires a separate criterion.

### CT-07 — Stable dynamics, transients and configuration

**Given:** A simple modeled response obeys x(t)=x(0) exp(-t) in scaled time; after an initial deviation it decays toward equilibrium. No configuration changes occur during the test.

**Accept:** 8.4.1 scoped to the stated model and equilibrium; the transient component of 8.4.3 may describe the nonsteady response if explicitly qualified; 11.2.1 configuration stable over the interval.

**Reject as an entailment:** A transient proves instability; a changing state proves a changing configuration; a stable linearized model proves actual global safety. The stability claim is about the modeled system in its defined regime.

### CT-08 — State observation and parameter identification

**Given:** A device measures position directly within resolution at known times. A motion model can infer velocity over the available interval. It constrains acceleration to force divided by mass; both force and mass are unknown, and experiments do not vary or measure either independently.

**Accept:** 13.1.1 for position; 13.1.2 for inferred velocity under stated assumptions; 13.2.3 for the unidentifiable force–mass pair under this idealized evidence model. An observed state and a parameter or causal estimand have different targets.

**Reject as an entailment:** State observability establishes unique mass/force identification, causal validation or controllability. A new sufficiently informative experiment could change the identification status without changing the referent itself.

### CT-09 — Automation, authority and domain

**Given:** A robotic inspection service has automatic navigation inside a marked zone, a supervisor who authorizes each inspection and can intervene, and a centrally held operating policy. Route execution is distributed across local processors.

**Accept:** 6.3.3 for computation; 6.3.1 or 10.4.1 for the actually centralized decision domain; 10.3.2 for task approval and 10.3.4 for bounded route execution, with different task qualifiers. Record supervision separately when demonstrated.

**Reject as an entailment:** Distributed computing therefore federated governance; automatic navigation therefore unrestricted autonomy; permission therefore competent or safe execution. Do not treat different task modes as a contradiction.

### CT-10 — Identity versus membership, valid time versus record time

**Given:** A service is defined by continuity of its contractual mission. One server is installed as a strict structural part of assembly A during interval I1 and moves to assembly B during disjoint interval I2. A record of the move is entered later. The service retains its persistent identifier.

**Accept:** 11.4.2 under stipulated continuity rule; 7.4.2 if the boundary permits this reconfiguration and membership changes within relevant scope; two interval-qualified structural part assertions. Track accepted configuration change separately from data-entry time.

**Reject as an entailment:** Different baseline means new referent, or both historical server placements must be current. Do not chain part-of assertions over non-overlapping times. Valid time is not record time.

### CT-11 — Reliability, redundancy and criticality

**Given:** Two components are claimed to be alternate paths; both rely on the same supply. A safety-related mission requires continued service. Evidence of component survival exists but shared supply failure has not been analyzed.

**Accept:** Separate 12.1.1 safety-critical assessment scoped to identified consequences (if those are established) and 12.2.1 reliability/availability objective. Record common dependency, shared failure exposure and uncertainty; analyze actual success logic.

**Reject as an entailment:** Redundancy alone proves independent parallel reliability or acceptable safety; verified component tests demonstrate system-level validation. Common-cause evidence is missing; residual claim remains unresolved.

### CT-12 — Validation of a model versus assurance of service

**Given:** A demand forecast model is calibrated on one dataset, evaluated against a stipulated independent dataset for one-week nominal demand, and accepted for that forecast use. The service uses a separate control system and faces unassessed rare failures.

**Accept:** 13.5.2 on calibration data and 13.5.3 for the model's specified one-week nominal forecast use; 12.3.3 may express a required assurance argument for a distinct consequential service claim. Record which model result is supporting evidence.

**Reject as an entailment:** Forecast validation proves safety, legal compliance, requirement verification or adequate rare-failure evidence for the whole service. A model update can invalidate prior evidence for the new version; monitoring alone does not revalidate.

### CT-13 — Status and competing viewpoints

**Given:** A natural watershed is studied solely for hydrological flow, with no engineering-context relevance under that inquiry. Later, an analyst describes a planned management service but lacks sufficient independence evidence for an SoS claim. Two stakeholders offer incompatible interpretations of authority during the same period.

**Accept:** Axis 4 applicability not applicable in the first view; in the second, applicable but value undetermined for SoS. If using 4.5.4 as legacy label, retain the distinct status fields. Preserve conflicting claims with sources and contest/review status; use a common question and interval for comparison.

**Reject as an entailment:** Missing SoS code means “not a SoS”; not applicable means “false”; selecting one stakeholder's assertion with no justification resolves conflict. A positive claim and its explicit negation in compatible scope need adjudication, not silent overwrite.

### CT-14 — Strategic behavior, uncertainty and adaptive change

**Given:** Two organizations choose from fixed known sets of actions in response to each other's current choices. A model treats their actions deterministically given known rules, while analysts lack credible forecasts of future preferences. No learning mechanism is specified.

**Accept:** 8.3.4 strategic model and 8.3.1 deterministic rule if the model warrants both; 10.2.4 multi-agent decision setting; 13.4.4 strategic/reflexive uncertainty if the responses matter, and 13.4.2 for missing preference information.

**Reject as an entailment:** All strategic uncertainty is random fluctuation; any multi-agent system learns (9.3.3); multiple actors automatically create federated governance (10.4.3). Record the game/model, objectives, information assumptions and evidence.

### CT-15 — Model and referent as different systems

**Given:** A simulation of a forest is implemented as digital software on a server. It uses a deterministic aggregate model and is unvalidated for predicting individual trees. The forest's living populations and ecological relations are documented separately.

**Accept:** 2.3.1 for executing simulator and 2.2.3 for documented multi-species forest; a model–referent relation with intended use, resolution and validity limits; 8.3.1 for simulation representation, 13.3.4 for the inadequacy of that model for the tree-level use only if assessed.

**Reject as an entailment:** The forest is a digital/software-executed system because its model runs in software; model precision or code execution verifies forest behavior. The simulator itself may be an independently scoped system.

## How to use these as regression checks

When a description, code split or proposed inference rule is revised, apply these cases to the changed meanings. Check three outputs separately: whether the assertion is well-formed, whether a conclusion is licensed by the declared meaning, and whether real evidence supports the conclusion. A rejected implication should not automatically reject the target classification: it may be independently established. The expected results follow the vocabulary definitions and facet contracts under the stipulated conditions. For actual validation, give only the stipulated facts and classification rules to independent readers; compare their asserted code, subject, scope, status, justification and unresolved questions with the expected outcomes. Record disagreement and revise ambiguous instructions rather than optimizing for agreement alone.

A practical outcome is not a numerical score of “taxonomy accuracy.” Instead, note which distinctions were correctly applied, which unsupported inferences were avoided, whether missing evidence was retained and whether a decision or competency question became easier to answer.

# 2. Rules for constructing the taxonomy

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part I](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [← Previous](01-systemhood.md) · [Next →](03-formal-foundations.md)

---

**On this page**

- [2.1 Ontological and semantic principles](#21-ontological-and-semantic-principles)
- [2.2 Epistemic and representational principles](#22-epistemic-and-representational-principles)
- [2.3 Methodological principles](#23-methodological-principles)
- [2.4 Shared assertion contract](#24-shared-assertion-contract)

The taxonomy serves three complementary tasks: **recognizing comparable kinds of systems**, **describing particular systems**, and **supporting scientific or engineering judgments**. These tasks are not interchangeable. A classification rule specifies how a claim is formed or interpreted; it does not establish its truth. The twelve foundational principles are organized into three complementary groups: ontological and semantic, epistemic and representational, and methodological. These are proposed design principles informed by systems science, systems engineering, and ontology practice, rather than verbatim normative requirements of any standard \[[R1](../part-5-references/23-bibliography.md#r1)–[R3](../part-5-references/23-bibliography.md#r3), [R17](../part-5-references/23-bibliography.md#r17)–[R20](../part-5-references/23-bibliography.md#r20)\].

![Twelve construction principles arranged into ontological and semantic, epistemic and representational, and methodological groups.](../img/foundations/02-construction-principles.png)

*Figure 2. Construction principles clarify what is meant, how claims are supported, and how the vocabulary is tested and maintained.*

## 2.1 Ontological and semantic principles

**Rule 1 — Ontological distinction.** Distinguish an entity, its kind, role, attributes, relationships, and judgments about it.

- A **class** has defining membership conditions; an **individual** has an identity criterion; a **role** expresses contextual participation; an **attribute** characterizes an entity or relationship. “Aircraft” is a class, an identified airframe is an individual, “lead aircraft” is a mission role, and engine count is a configuration-dependent property. Roles may change or coexist without a change of individual identity. Use distinct type, role, and property assertions ([Section 19](../part-4-ontology/19-ontology-and-implementation.md#19-ontological-relations-distinctions-and-a-machine-readable-systems-knowledge-model)).
- Separate descriptive and evaluative statements. “Distributed,” “nonlinear,” and “stochastic” characterize a structure or behavior under stated assumptions; “safe enough,” “acceptable,” and “efficient enough” require criteria, context, and often stakeholder values. A measured failure rate is not a demonstration of compliance with a safety requirement.
- Separately represent observations, model-based inferences, stakeholder interpretations, hypotheses, requirements, prescriptions, preferences, and decisions. A routing policy currently in use differs from a claim that the authority is legitimate, a requirement for continuity of service, and a judgment that the architecture is preferable. For an evaluation, record its criterion, threshold, scenario, pertinent stakeholders, and decision authority. Contested norms need not be encoded as natural facts \[[R11](../part-5-references/23-bibliography.md#r11), [R14](../part-5-references/23-bibliography.md#r14)–[R17](../part-5-references/23-bibliography.md#r17), [R24](../part-5-references/23-bibliography.md#r24)\].

**Rule 2 — Context and scale.** Declare the inquiry, referent, boundary, viewpoint, level of resolution, and basis for aggregation before assigning labels.

- Specify the scientific explanation or decision sought, SoI identity, included and excluded entities, stakeholders, horizon, and environmental context. A city can be analyzed as a habitat, transportation network, jurisdiction, or energy system; alternative boundary interpretations should be retained until their consequences are understood. Perspective does not make all claims equally valid \[[R3](../part-5-references/23-bibliography.md#r3), [R6](../part-5-references/23-bibliography.md#r6), [R14](../part-5-references/23-bibliography.md#r14)\].
- Distinguish kind from level of organization. A flight controller is a system in its own right and a subsystem in an aircraft study. Size, number of constituents, budget, and geographical reach are not sufficient for system-of-systems status; assess meaningful operational and managerial independence where the SoS classification is proposed \[[R4](../part-5-references/23-bibliography.md#r4)\].
- State the aggregation operation, dimensional scale, and unresolved mechanisms whenever drawing conclusions across levels. A redundant assembly may be more available than its components, and averages may conceal local vulnerability. Neither upward inference from parts to a whole nor downward inference from a whole to its parts is automatically justified. Document coarse-graining assumptions and losses of resolution.

**Rule 3 — Faceted classification.** Permit multiple labels and declare each subfacet's exclusivity, exhaustiveness, and cardinality.

- A hospital may be a service, enterprise, sociotechnical system, and constituent of a larger arrangement; a cyber-physical model may have continuous dynamics and discrete events. Preserve compatible secondary labels. Distinguish intended overlap, permissible overlap, and overlap arising from unclear definitions.
- For a declared classification universe $U$, disjointness and exhaustiveness are different conditions:

<a id="section-02-formula-01"></a>

$$
A_i\cap A_j=\varnothing\quad(i\ne j),
\qquad
\bigcup_i A_i=U.
$$

Neither condition follows from sibling indentation or applies universally to the thirteen umbrellas. Declare whether the value set is exhaustive, disjoint, overlapping, or conditional in the relevant scope; specify zero-or-one, exactly one, many, or other cardinality constraints. If a particular application needs a primary label, state the selection rule and retain additional labels. Use separate subdimensions when a compound label would obscure independent properties.

**Operational interpretation.** Every existing Level 2 family now has a [facet contract](../part-4-ontology/semantics/facet-contracts.md): assertion target, local selection logic, conditions of comparison and discriminator/evidence requirements. None is assumed globally exhaustive or forced exactly-one. Local partitions need an explicit domain, matching scope and nonoverlapping criterion; a compound label can encode different dimensions. Use the [pairwise review](../part-4-ontology/semantics/cross-axis-review.md) to separate shared evidence from true semantic equivalence and the [compound-descriptor guide](../part-4-ontology/semantics/compound-descriptors.md) to version any future changes.

**Rule 4 — Hierarchy and inheritance.** Use genuine type hierarchies locally and grant inference only to explicitly defined semantic relations.

- Level 1 is an umbrella axis, Level 2 a family of distinctions, and Level 3 a taxon, value, or more specific descriptor. A browsing hierarchy is not automatically a logical class hierarchy; its broader concepts, functions, parts, and operating regimes must not all be treated as subclass edges.
- Distinguish `specializes` / `subclass_of`, `instance_of`, `structural_part_of`, `member_of`, `participates_in`, and other qualified relations. A turbine specializes a rotating-machine class; turbine T17 instantiates the turbine class; its rotor is a structural part; a technician belongs to a team and participates in a repair. Only the first is subclasshood. SoS constituents are not automatically tightly integrated subsystems.
- For genuine extensional class inclusion, the justified inference is

<a id="section-02-formula-02"></a>

$$
A\subseteq B\quad\Longrightarrow\quad
\forall x\,(A(x)\Rightarrow B(x)).
$$

The converse does not follow. A typical property of a parent class does not become a universal restriction of every child unless justified. An unverified design assumption or prototype performance expectation is not a hard inherited fact. Scope and time qualifications must be compatible before inferring compositional relations across levels \[[R17](../part-5-references/23-bibliography.md#r17), [R18](../part-5-references/23-bibliography.md#r18)\].

**Rule 5 — Relational semantics.** Give each relation a semantic contract and require evidence appropriate to the inference.

- Specify definition, subject domain, object range, direction, inverse if any, required context and valid time, evidence, cardinality and permitted logical consequences. When relevant, declare symmetry, asymmetry, transitivity, reflexivity, or functionality. A connection is not necessarily an exchange; ownership does not entail governance; operational dependency does not automatically establish causality. A n-ary relation must retain all participants and qualifiers needed for interpretation (Section 19.3–19.5).
- Distinguish association, connectivity, influence, dependence, and causation. A directed graph edge or correlation does not demonstrate a causal effect. Support a stronger causal assertion with a plausible mechanism, appropriate temporal ordering, and where feasible intervention, counterfactual analysis, or other defensible identification strategy. Consider confounding, selection effects, alternative paths, and the operating conditions in which the dependency applies. A hospital may depend on grid power in nominal operation but retain service for a bounded interval on backup generation.
- Use the weaker relation when evidence does not support the stronger one. A semantic contract defines allowable inferences; it does not supply empirical evidence that the relation holds.

**Rule 6 — Domain neutrality.** Do not impose human intention, a designer, centralized control, ownership, or a universal objective on every system.

- Distinguish intended purpose, attributed function, observed effect, capability, and measured performance. A river transports sediment without having been designed as a transportation service; biological function may be interpreted as causal role or evolutionary contribution; a social institution may embody conflicting purposes.
- Allow plural, absent, contested, unknown, and inapplicable purposes, governance and agency in the appropriate context. For engineered systems, distinguish the design intention, actual operation, and emergent use. Treat natural regulation and technical feedback separately from social agency and institutional authority.

## 2.2 Epistemic and representational principles

**Rule 7 — Model–referent separation.** Distinguish a real, conceptual, or specified referent from the artifact or abstraction used to represent it.

- Record the referent and model identifiers, intended use, model family, resolution, assumptions, selected and omitted mechanisms, calibration and validity domain. A deterministic simulation can describe a stochastic process under assumptions; a graph omits some dynamics; a linearization can approximate a nonlinear process locally. These are representation choices, not proofs about the referent.
- A simulation of an ecosystem can itself be a computational system, but its substrate, state and validity properties do not thereby transfer to the ecosystem. Design specifications also differ from their implemented configurations. Justify any inference from model results to the referent with evidence and stated applicability \[[R12](../part-5-references/23-bibliography.md#r12)\].

**Rule 8 — Epistemic integrity.** Preserve unknowns, explicit negation, applicability, knowledge-world assumptions, and uncertainty as different aspects of an assertion.

- Distinguish established, provisional, unknown (insufficient information), undetermined (not yet resolved), not applicable (meaningless for the scope), contested, and rejected or superseded claims. These are convenient human-facing outcomes, not necessarily one mutually exclusive enumeration: store **polarity**, **modality**, **applicability**, **evidence**, **review status**, and **limitations** as distinct fields. A missing label does not mean false. Do not manufacture a value to complete a profile. Where possible, document why a claim is unresolved and what would resolve it.
- State the knowledge-world policy for each relevant predicate and context. Under open-world reasoning, an absent ownership assertion is not proof of nonownership. A deliberately complete asset register can enforce a mandatory owner field without thereby establishing ownership of every worldly asset. Distinguish semantic consistency, closed-dataset completeness or shape validation, and empirical verification \[[R17](../part-5-references/23-bibliography.md#r17), [R20](../part-5-references/23-bibliography.md#r20)\].
- Distinguish aleatory variability, epistemic uncertainty, and uncertainty in model structure or approximation. Use probability distributions, intervals, scenarios, bounded estimates, qualitative evidence, or other suitable representations only where justified. If a probability of a classification claim is meaningful, it may be modeled as $P(K\mid E,\mathcal I)$, where $K$ is the claim, $E$ is its evidence, and $\mathcal I$ are the assumptions; no numerical confidence is mandatory. Expert confidence, empirical frequency, and model-based posterior probability are not interchangeable. Truth status, evidence strength, uncertainty, and decision consequence remain separate \[[R27](../part-5-references/23-bibliography.md#r27)\].

**Rule 9 — Evidential rigor.** Operationalize important terms, preserve measurements and units, and attach provenance to individual assertions.

- Define labels so competent analysts can usually apply them consistently under the same viewpoint and evidence. “Distributed” must identify what is distributed; “autonomous” the task, operating domain, delegation and fallback; “open” the exchanged operand and horizon; “complex” the relevant mechanism or observation. Use examples, counterexamples, measurement conventions, or a documented expert interpretation protocol. Do not invent universal thresholds for inherently contextual properties.
- Record the quantity, units, sampling interval, spatial resolution, measurement/calibration or estimation model, aggregation, uncertainty, and any classification threshold. “High reliability” without mission duration, a failure definition, duty cycle, and evidence has limited meaning. Bounded estimates, elicitation, and qualitative observations are acceptable when honestly distinguished from direct measurements.
- Attach the responsible analyst or agent, source/evidence identifiers, originating activity or method, rationale, record date, applicability, and review status to each consequential claim. Separate observed data, stakeholder statements, model-derived results, and design assumptions. Trace later changes in evidence to dependent claims, conclusions, requirements, and decisions \[[R19](../part-5-references/23-bibliography.md#r19), [R27](../part-5-references/23-bibliography.md#r27)\].

**Rule 10 — Temporal and configurational validity.** Qualify claims by valid-time interval, operating conditions, system identity, and configuration.

- Maintain stable identifiers for systems, configurations, models, interfaces, assertions, and vocabulary terms. State the identity continuity criterion (e.g., serial asset identity, legal continuity, or continuity of a service). Preserve successive configurations and classification histories rather than overwriting past claims; version ontology semantics separately from referent configurations. Document migrations for split, merged, deprecated, or redefined terms.
- Differentiate **valid time**, **record/transaction time**, and **model or scenario time**. Distinguish an observed historical baseline from a planned change or simulated future. Review affected classifications after configuration changes, lifecycle transitions, and material environmental changes.
- Qualify stability, controllability, robustness, adaptation, capacity, autonomy and related behavioral claims by the input range, disturbances, initial conditions, operating mode, environmental regime, and performance criterion as applicable. Separate observed, predicted, specified, and desired behavior. Stability near one equilibrium, for example, does not warrant global stability; supervision needs can differ between nominal and degraded operation.

## 2.3 Methodological principles

**Rule 11 — Parsimony and utility.** Balance coverage, meaningful discrimination, and the practical consequences of classification.

- Introduce a global axis or subtype when it asks a recurring and distinct question, is definable and assessable, and improves comparison, explanation, communication, engineering decisions, or method selection. Avoid synonyms, redundant axes, arbitrary thresholds, and detail irrelevant to the inquiry. Prefer controlled domain extensions when a distinction applies chiefly to one specialty.
- Connect classifications to explicit scientific and engineering uses: boundaries, model choice, missing evidence, interfaces, requirements, alternative evaluation, assurance, and consequences. Do not mechanically associate one label with one analytical technique. Ask what the label licenses, what it does not establish, and what analysis or action changes because it is known. The thirteen umbrellas are a navigation decision, not a canonical count or proof of coverage.

**Rule 12 — Validation and refinement.** Test the vocabulary, inferential rules, and classification practice against diverse examples and review the results.

- Include ordinary, difficult, borderline and negative examples, spanning natural, technical, social, formal, and mixed systems: managed forest, digital twin, autonomous vehicle in fallback, informal economy, federated hospital service, formal mathematical structure, and evolving SoS. Use examples that should not satisfy a proposed label despite superficial similarities.
- Ask independent reviewers to classify the same well-described referents under the same evidence and scope. Investigate disagreement, ambiguity, semantic contradictions, classification burden, and inadequate discrimination; recognize genuine competing viewpoints. Agreement is evidence of usability, not truth.
- Evaluate coverage, reproducibility, interpretability, traceability, logical consistency, utility, and maintenance cost. Use competency questions and the layered validation strategy of Section 19.10–19.11 and maintain a versioned vocabulary and review process (Sections 20–21).

## 2.4 Shared assertion contract

The principles are implemented most coherently as qualified assertions, not bare labels. For example, a classification record may take the conceptual form

<a id="section-02-formula-03"></a>

$$
a=\bigl(s,\alpha,k,q,b,\omega,\tau,E,\sigma,p\bigr),
$$

identifying the system, axis/subdimension, assigned class or value, inquiry, boundary/viewpoint, regime, validity interval, evidence, structured epistemic qualifiers, and provenance. A practical implementation can store related fields as separate linked objects; `σ` should distinguish polarity, modality, applicability and review status (Rule 8), and provenance can include record time (Rule 10). The tuple does not require every attribute to be applicable.

For example, “the regional emergency coordination network is collaborative” needs the identified network, constituent organizations, period, scenario, governance criterion, and basis of evidence. It can change to directed coordination under formally invoked emergency authority without losing constituent independence. Similarly, “the treatment process is closed” needs a named boundary, exchange operand, and time window; approximate closure to matter is compatible with energy exchange.

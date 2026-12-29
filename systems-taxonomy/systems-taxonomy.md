# A Unified Taxonomy of Systems

[Condensed reference](condensed.md) · [Thirteen axes](part-2-axes/intro.md) · [Mathematics reading guide](reading-the-mathematics.md) · [Glossary](part-5-references/24-glossary.md)

A system can be examined from several complementary perspectives. This taxonomy provides a structured vocabulary, contextual classification methods, formal representations and intuitive explanations for systems science, systems engineering and analysis. The modular chapters provide the detailed reference; the condensed document provides a compact vocabulary lookup.

## Executive summary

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


## How to use the taxonomy

| If you want to… | Read in this order |
|---|---|
| Understand what the taxonomy is | [What counts as a system?](part-1-foundations/01-systemhood.md) → [Three layers](part-1-foundations/03-formal-foundations.md#32-three-layers-and-their-proper-interpretation) → [The thirteen axes](part-2-axes/intro.md) |
| Look up a descriptor quickly | [Condensed reference](condensed.md) → click the relevant Level 2 or Level 3 entry → read its examples, scope and limits |
| Classify a real system for an inquiry | [Classification procedure](part-3-application/14-classification-procedure.md) → [Facet contracts](part-4-ontology/semantics/facet-contracts.md) → [Case studies](part-3-application/16-case-studies.md) → [Method-selection crosswalk](part-3-application/15-method-selection.md) |
| Understand a mathematical expression | [Mathematics reading guide](reading-the-mathematics.md)  → the equation's mathematical section and example |
| Resolve overlapping terminology | [Cross-axis review](part-4-ontology/semantics/cross-axis-review.md) → [Glossary](part-5-references/24-glossary.md) → [Consistency tests](part-4-ontology/semantics/consistency-tests.md) |
| Develop a knowledge model or MBSE implementation | [Assertion contract](part-1-foundations/02-taxonomy-construction.md#24-shared-assertion-contract) → [Ontology](part-4-ontology/19-ontology-and-implementation.md) → [Facet contracts](part-4-ontology/semantics/facet-contracts.md) → [Research and validation](part-4-ontology/21-development-roadmap.md) |
| Read the complete reference in sequence | The five modular parts listed in the [contents](#contents), or the [archived comprehensive reference](archive/complete-reference.md) (single Markdown reading edition) |

## Understand the hierarchy

There are three levels of navigation, organized under three conceptual layers.

- **Layer A — Identity** (Axes 1–4): What is the system, how did it arise, what constitutes it, what does it do, and in which context is it studied?
- **Layer B — Characteristics** (Axes 5–11): At what scales is it organized, how does it interact, behave, adapt, and change, and how is it controlled or governed?
- **Layer C — Assessment** (Axes 12–13): What outcomes matter and what can be established with available evidence and appropriate models?

Within an axis, **Level 1** is the main analytical question; **Level 2** groups related distinctions (a facet); **Level 3** is a more specific descriptor with a stable code. The indentation is for navigation. It is not proof of subclass inheritance, exhaustiveness or mutual exclusivity. For instance, 7.2 concerns exchange with the environment; 7.2.1 is open and 7.2.2 is closed with respect to a specified flow. Those can both be appropriate for different quantities.

![The thirteen axes grouped into three analytical layers.](img/foundations/04-axis-map.png)

## From a question to a qualified classification

Suppose you want to understand a laboratory tank's behavior when its pump is switched on. First identify the **system of interest** (the tank, pump and water; explicitly say whether the controller and power supply belong inside). Name the **inquiry** (water-level response), **time horizon** (one trial), **model** (if one is used), and **evidence** (readings, component records, or stipulated assumptions).

1. **Composition:** If the sensor and embedded controller are inside the boundary and causally interact with the physical water process, consider [2.5.1 Cyber-physical](part-2-axes/layer-a-identity/02-composition-and-substrate.md#251-cyber-physical). Do not infer that a separate operator belongs inside merely because an operator uses it.
2. **Exchange:** If water actually crosses the stated boundary, [7.2.1 Open](part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md#721-open) is appropriate for observed water exchange in that interval. Electrical exchange is a separate claim. If a water flow is unknown, do not label it closed.
3. **Control:** If measurement of level adjusts the pump action, consider [10.1.3 Closed-loop/feedback](part-2-axes/layer-b-characteristics/10-control-and-governance.md#1013-closed-loopfeedback). This is control-loop structure, not proof that the level actually converges.
4. **Dynamics:** If there is a continuous fluid model and sampled controller update, consider [8.1.5 Hybrid](part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md#815-hybrid) for that particular representation.
5. **Knowledge:** If a calibrated gauge measures level, it may support [13.1.1 Directly measurable](part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md#1311-directly-measurable) for level. An unmeasured leak rate remains a separate knowledge question.

This is a partial illustrative profile rather than a complete set of labels. It does not establish any real tank's design or performance. A complete worked profile and negative-inference cases are in [consistency tests](part-4-ontology/semantics/consistency-tests.md).

## Read one axis without getting lost in the mathematics

Each detailed chapter has the following sequence.

| Section | What to look for |
|---|---|
| Conceptual introduction | What question is being asked and why it matters |
| Scope and distinctions | The claim's subject, boundary, regime, and concepts not to confuse |
| Classification hierarchy | Canonical concise definitions followed by explanatory paragraphs, examples and evidence guidance |
| Mathematical foundations | Intuitive motivation, formal expression, notation/interpretation, worked example and use/limits |
| Analytical implications and related axes | Which analyses or decisions the description can support |
| Worked classifications | Illustrative applications with scoped distinctions |
| Common misconceptions | Typical invalid interpretations or inferences |
| Minimum classification record | Information needed to justify and maintain a claim |
| References | Intellectual and technical source references |

You may initially skip the mathematical derivation and read the interpretation and example. When making a quantitative claim, return to the expression, assumptions and required evidence. Equation entries in the inventory identify both the explanatory section and exact display.

## Record the result and revisit it

Start with the [minimum classification record](part-3-application/14-classification-procedure.md#142-minimum-classification-record). The taxonomy is evidence-driven and context-dependent: an unassigned code is not a negative claim, and a proposed requirement is not an achieved property. Do not fill every row simply to obtain a complete-looking profile.

---

## Contents

### [Part I — Conceptual foundations](part-1-foundations/intro.md)

- [1. What counts as a system?](part-1-foundations/01-systemhood.md)
  - [1.1 Formal definition and criteria for systemhood](part-1-foundations/01-systemhood.md#11-formal-definition-and-criteria-for-systemhood)
  - [1.2 Complementary views and working vocabulary](part-1-foundations/01-systemhood.md#12-complementary-views-and-working-vocabulary)
  - [1.3 Extended formal representation](part-1-foundations/01-systemhood.md#13-extended-formal-representation)
  - [1.4 A relational or network representation](part-1-foundations/01-systemhood.md#14-a-relational-or-network-representation)
- [2. Rules for constructing the taxonomy](part-1-foundations/02-taxonomy-construction.md)
  - [2.1 Ontological and semantic principles](part-1-foundations/02-taxonomy-construction.md#21-ontological-and-semantic-principles)
  - [2.2 Epistemic and representational principles](part-1-foundations/02-taxonomy-construction.md#22-epistemic-and-representational-principles)
  - [2.3 Methodological principles](part-1-foundations/02-taxonomy-construction.md#23-methodological-principles)
  - [2.4 Shared assertion contract](part-1-foundations/02-taxonomy-construction.md#24-shared-assertion-contract)
- [3. Formal foundations of the taxonomy and three layers](part-1-foundations/03-formal-foundations.md)
  - [3.1 From systemhood to classification and analysis](part-1-foundations/03-formal-foundations.md#31-from-systemhood-to-classification-and-analysis)
  - [3.2 Three layers and their proper interpretation](part-1-foundations/03-formal-foundations.md#32-three-layers-and-their-proper-interpretation)

### [Part II — The 13-axis taxonomy, Level 1 → Level 2 → Level 3](part-2-axes/intro.md)

**[Layer A — System identity](part-2-axes/intro.md#layer-a--system-identity)**

- [Axis 1. Origin and genesis](part-2-axes/layer-a-identity/01-origin-and-genesis.md)
- [Axis 2. Composition, substrate, and constitutive elements](part-2-axes/layer-a-identity/02-composition-and-substrate.md)
- [Axis 3. Function, purpose, and capability](part-2-axes/layer-a-identity/03-function-purpose-capability.md)
- [Axis 4. Engineering context and system-of-interest role](part-2-axes/layer-a-identity/04-engineering-context.md)

**[Layer B — Structure, behavior, and organization](part-2-axes/intro.md#layer-b--structure-behavior-and-organization)**

- [Axis 5. Scale, aggregation, and level of resolution](part-2-axes/layer-b-characteristics/05-scale-and-aggregation.md)
- [Axis 6. Architecture, topology, and organization](part-2-axes/layer-b-characteristics/06-architecture-and-topology.md)
- [Axis 7. Boundary, openness, and environmental coupling](part-2-axes/layer-b-characteristics/07-boundary-and-coupling.md)
- [Axis 8. Dynamics and mathematical behavior](part-2-axes/layer-b-characteristics/08-dynamics-and-behavior.md)
- [Axis 9. Complexity, emergence, and adaptation](part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md)
- [Axis 10. Control, agency, autonomy, and governance](part-2-axes/layer-b-characteristics/10-control-and-governance.md)
- [Axis 11. Evolution, change, and lifecycle](part-2-axes/layer-b-characteristics/11-evolution-and-lifecycle.md)

**[Layer C — Engineering and analytical assessment](part-2-axes/intro.md#layer-c--engineering-and-analytical-assessment)**

- [Axis 12. Criticality, value, assurance, and consequences](part-2-axes/layer-c-assessment/12-criticality-and-assurance.md)
- [Axis 13. Observability, modelability, identifiability, and uncertainty](part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md)

### [Part III — Applying the taxonomy in systems engineering and analysis](part-3-application/intro.md)

- [14. An operational classification procedure](part-3-application/14-classification-procedure.md)
- [15. Crosswalk: system questions, characteristics, and methods](part-3-application/15-method-selection.md)
- [16. Case studies: applying all 13 axes](part-3-application/16-case-studies.md)
- [17. Additional cross-domain examples](part-3-application/17-cross-domain-examples.md)
- [Source-informed case profiles](part-3-application/source-informed-cases.md)
- [Method-selection exercises](part-3-application/method-exercises.md)
- [Evaluating classification agreement](part-3-application/classification-validation.md)

### [Part IV — Formal ontology and implementation guidance](part-4-ontology/intro.md)

- [18. A browsing hierarchy to complement the 13 axes](part-4-ontology/18-browsing-hierarchy.md)
- [19. Ontological relations, distinctions, and a machine-readable systems knowledge model](part-4-ontology/19-ontology-and-implementation.md)
- [Semantic consistency and interpretation](part-4-ontology/semantics/intro.md)
  - [Facet contracts](part-4-ontology/semantics/facet-contracts.md)
  - [Cross-axis comparisons](part-4-ontology/semantics/cross-axis-review.md)
  - [Compound descriptors and scope](part-4-ontology/semantics/compound-descriptors.md)
  - [Consistency tests](part-4-ontology/semantics/consistency-tests.md)
- [20. Where the framework may still need more dimensions](part-4-ontology/20-candidate-dimensions.md)
- [21. Research, validation and practical integration](part-4-ontology/21-development-roadmap.md)

### [Part V — Foundations and references](part-5-references/intro.md)

- [22. Intellectual lineage: what is borrowed and what is proposed](part-5-references/22-intellectual-lineage.md)
- [23. Source bibliography and further reading](part-5-references/23-bibliography.md)
- [24. Glossary of potentially ambiguous terms](part-5-references/24-glossary.md)
- [25. Closing synthesis](part-5-references/25-closing-synthesis.md)

### Supporting references

- [Mathematics reading guide](reading-the-mathematics.md)
- [Archived comprehensive reference](archive/complete-reference.md)

# 14. An operational classification procedure

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part III](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [← Previous](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md) · [Next →](15-method-selection.md)

---

**On this page**

- [14.1 Classification is a function of system *and context*](#141-classification-is-a-function-of-system-and-context)
- [14.2 Minimum classification record](#142-minimum-classification-record)

To classify an actual system, do **not** begin by choosing 13 labels in isolation. Begin with the question and system boundary. A repeatable sequence is:

1. **Declare the inquiry:** What decision, scientific explanation, engineering change, or assurance claim must be supported? Include stakeholders and horizon.
2. **Identify the system of interest:** Name the entity or activity being treated as a system. Describe its boundary and neighboring systems.
3. **Select viewpoints and resolution:** Choose functional, physical, logical, organizational, informational, behavioral, or other views relevant to the inquiry.
4. **Profile identity (Axes 1–4):** Record genesis, constitutive elements, functions, and engineering context, allowing multiple labels and nonapplicability.
5. **Profile organization and behavior (Axes 5–11):** Specify scale, topology, boundary interactions, dynamics, complexity, authority, and evolution. State operating regime and model assumptions.
6. **Profile analytical obligations (Axes 12–13):** Identify consequence severity, performance and assurance criteria, data quality, uncertainty, and model limits.
7. **Choose methods:** Match questions, system attributes, evidence, required confidence, constraints, and stakeholder needs to one or more complementary methods.
8. **Challenge the classification:** Test alternative boundaries, historical changes, unexpected stakeholders, and failure/edge cases.
9. **Record provenance:** Document reasons, data sources, responsible analysts, confidence, review dates, and model versions.
10. **Iterate:** Revise the profile as the system and inquiry evolve.

![Classification workflow beginning with the inquiry and system boundary and returning from review to scope.](../img/application/15-classification-workflow.png)

*Figure 15. Classification is iterative: define the inquiry and scope; profile the layers; select methods; challenge claims and document provenance.*

**Semantic review checkpoint.** Before committing a profile, use the [facet contracts](../part-4-ontology/semantics/facet-contracts.md) to identify assertion subject and local selection rules, and the [cross-axis review](../part-4-ontology/semantics/cross-axis-review.md) to check overlapping claims. From step 8 distinguish genuine contradiction from changed model, operand, task, boundary or time. Maintain separate applicability, polarity, modality, review status, evidence and provenance; an unassigned value is not false. See the [worked profile and consistency tests](../part-4-ontology/semantics/consistency-tests.md).

## 14.1 Classification is a function of system *and context*

One can represent the resulting set of labels as:

<a id="section-14-formula-01"></a>

$$
\mathcal{C}(S,q,b,t,e)=\{c_1,c_2,\ldots,c_k\}
$$

where **S** is the referent system, **q** the inquiry, **b** the boundary/viewpoint, **t** the time or lifecycle condition, **e** the available evidence, and **C** a set of qualified classification assertions. Grouping these assertions by axis yields $\mathcal P(s,q)$ in [Section 3.1](../part-1-foundations/03-formal-foundations.md#31-from-systemhood-to-classification-and-analysis); the apparent functional notation describes the produced profile, not an inevitable or uniquely determined truth. Competing assessments can be retained. Classifications need not be permanent or independent of study context.

## 14.2 Minimum classification record

A recommended practical record looks like this:

| Field | Purpose |
|---|---|
| System name and unique ID | Stable reference for the selected SoI |
| Inquiry/decision | Explains why a system is being classified |
| Boundary and exclusions | Prevents silent scope changes |
| Context and environment | Documents interactions and external conditions |
| Primary functions/outcomes | Connects taxonomy to stakeholder and scientific questions |
| Axis/subdimension/value | Stores one or many controlled labels |
| Assertion target and modality | Distinguishes referent, relation, model, scenario, requirement and evidence-backed assessment |
| Applicability, polarity and review status | Distinguishes missing/unassessed values, not applicable, explicit negative, contested and superseded claims |
| Evidence and confidence | Separates observed data, model results, interpretations and requirements; confidence has a specified meaning |
| Operating regime and timeframe | Defines when the classification applies |
| Analytical methods selected | Links classification to planned work |
| Owner/reviewer/version | Makes the profile maintainable |

For a formal knowledge base, classification should be encoded as **claims with provenance**, rather than unqualified attributes detached from their evidence.

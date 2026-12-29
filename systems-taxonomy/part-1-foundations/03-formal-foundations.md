# 3. Formal foundations of the taxonomy and three layers

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part I](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [← Previous](02-taxonomy-construction.md) · [Next →](../part-2-axes/layer-a-identity/01-origin-and-genesis.md)

---

**On this page**

- [3.1 From systemhood to classification and analysis](#31-from-systemhood-to-classification-and-analysis)
- [3.2 Three layers and their proper interpretation](#32-three-layers-and-their-proper-interpretation)

## 3.1 From systemhood to classification and analysis

The minimal system definition provides a common starting point; the ontology supplies typed entities, properties, predicates, axioms, and constraints; the taxonomy supplies a controlled, multi-label vocabulary of distinctions; and analytical models represent selected system phenomena for specific uses. These are complementary levels of specification, not a claim that all facets or empirical truths follow logically from the minimal core.

| Component | Formal role | Question answered |
|---|---|---|
| Definition | System kind and admissible scoped view $\mathcal S^0_{s,q}$ | What qualifies as a system or as a meaningful system description? |
| Ontology | Typed vocabulary, relations, contextual assertions and constraints $\mathcal K$ ([Section 19.1](../part-4-ontology/19-ontology-and-implementation.md#191-what-the-ontology-must-represent-entities-kinds-roles-and-assertions)) | What can be asserted, and what follows from explicitly defined semantics? |
| Taxonomy | Thirteen typed umbrella axes with subfacets and taxon values | In what respects does this system resemble or differ from others? |
| Modeling and analysis | Purpose-specific representational commitments and methods | How can behavior, structure, consequences, and alternative designs be explained or assessed? |

![Relationship among the system referent, formal definition, ontology, taxonomy, qualified profile, and analytical models.](../img/foundations/03-formal-framework.png)

*Figure 3. The referent remains distinct from its scoped representations, claims, and models. Evidence and analysis may revise the profile; an ontology or a model does not manufacture empirical facts.*

For an identified referent $s$ and inquiry context $q$, define the profile

<a id="section-03-formula-01"></a>

$$
\mathcal P(s,q)=\langle A_1(s,q),\ldots,A_{13}(s,q)\rangle,
\qquad
A_i(s,q)\subseteq\mathcal A_i,
$$

where $\mathcal A_i$ is the collection of admissible qualified assertion records belonging to axis $i$ and $A_i(s,q)$ is the set recorded for that system and context. Each assertion identifies its subdimension, controlled value (or absence of an assigned value if unresolved or inapplicable), context, applicability, time, evidence, provenance and status. The field-level cardinality constraints of Rule 3 apply to subfacets, not indiscriminately to the whole axis. An empty set of recorded assertions says nothing by itself about truth or applicability.

The profile is not the referent's state and is not the system definition. Its values can be revised with new evidence even when the referent does not change. Many classifications cannot be inferred from $E,R,B$ alone: genesis ([Axis 1](../part-2-axes/layer-a-identity/01-origin-and-genesis.md)) can depend on historical evidence, consequence and criticality ([Axis 12](../part-2-axes/layer-c-assessment/12-criticality-and-assurance.md)) on stakeholder expectations and scenarios, and observability ([Axis 13](../part-2-axes/layer-c-assessment/13-observability-and-uncertainty.md)) on a specific measurement model. Classification therefore combines the core description with appropriate supplemental ontology commitments, evidence, and analysis ([Section 14](../part-3-application/14-classification-procedure.md#14-an-operational-classification-procedure)).

A profile assertion is anchored to the system but may be about its scoped view, relationship, function, model, scenario or an assessment target. Identify that subject within the context and qualifiers; the profile expression represents these qualified claims. Conceptual distinction between questions is not mathematical/statistical independence; [pairwise comparison](../part-4-ontology/semantics/cross-axis-review.md) documents where shared records, separate qualifiers and explicit inference conditions are needed.

## 3.2 Three layers and their proper interpretation

![All thirteen axes grouped into the three layers.](../img/foundations/04-axis-map.png)

*Figure 4. Thirteen umbrella axes, grouped by the questions they answer. The groupings support navigation, not mutual exclusivity or mathematical independence.*

**Layer A: Identity** tends to be relatively stable within the chosen system boundary, although functions and composition can evolve. **Layer B: Characteristics** captures organization and behavior, often dependent on operating conditions. **Layer C: Assessment** is explicitly dependent on analytical objective, environment, regulatory obligations, stakeholder values, and available knowledge.

The structure follows the systems-science/engineering distinction in the SEBoK: systems science provides cross-domain principles; systems engineering applies systems approaches to engineered systems and their wider context \[[R1](../part-5-references/23-bibliography.md#r1), [R2](../part-5-references/23-bibliography.md#r2), [R3](../part-5-references/23-bibliography.md#r3)\].

---

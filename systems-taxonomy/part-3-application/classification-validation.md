# Evaluating classification agreement

[Home](../systems-taxonomy.md) · [Part III](intro.md) · [Pilot corpus](source-informed-cases.md) · [Method exercises](method-exercises.md)

## Study objectives

Evaluate whether the descriptors are understandable, discriminating and useful when analysts classify the same system under a matched context. Agreement is not truth or completeness; expert adjudication and evidence review are distinct. This document specifies a study that still requires independent human participants. No agreement result, rater count, measured completion time or statistical reliability coefficient has been fabricated.

**Unit of analysis:** a single view, facet, assertion target and scope, with a source packet, defined vocabulary and inquiry. The thirteen axes are browsing umbrellas; scoring at the facet or leaf level is more informative than scoring entire umbrellas. A single source packet may yield multiple views; data from its views are correlated.

## Recruitment and preparation

- Recruit at least three independent raters for a small feasibility study: preferably a systems engineering practitioner, a domain specialist, and a systems-science/ontology reviewer, with balanced cross-domain coverage as far as feasible. For expansion, use more reviewers, rotating assigned packets and at least two reviewers per view; predefine how overlaps will be analyzed.
- Record prior expertise and familiarity with the taxonomy, training time and consent. Use anonymized rater IDs; do not collect private operational information without permission.
- Freeze the vocabulary definitions and evidence packet (download permitted public documentation or record version and access date). Build a small common training set not part of the scored pilot. Train reviewers to locate canonical definitions, distinguish models from referents and mark unknown/NA.
- Give **only the [review packets](review-packets.md), the canonical taxonomy, facet contracts and [blank response sheet](data/rater-response-template.csv)**; do not reveal the provisional answer key or other reviewers' choices.
- Each reviewer completes the classification without discussion, records source location, target, model/assumption basis, rationale and effort. Do not force a positive label. Use separate rows for distinct claims, even if codes share an axis.
- Predefine which evidence is in scope. If a rater requires clarification, log it rather than making a private scope change. If the entire question is changed, create a new view ID and exclude that comparison from the matched-view calculation.

## Response contract

For each view and axis, record one or more rows if any facet is investigated. The template starts with a row per view/axis and blank columns for the volunteer; duplicate rows for different targets or claims.

| Field | Meaning |
|---|---|
| view_id, axis, facet | Stable view and taxonomy identifiers. If no specific facet is investigated, explain the axis-level status. |
| subject_target, scope | Referent/model/relationship or other target, operand/task, boundary, time, configuration, comparison criterion. |
| code | One stable Level 3 code per assertion (positive or explicitly negative); leave empty for unknown, not applicable or not reviewed. |
| disposition | positive, negative, unknown, not_applicable, not_reviewed or contested. A missing code is not a negative claim. |
| modality | observed/reported, inferred, stipulated_model, intended_requirement, predicted or other specified. |
| evidence_locator, rationale | URL and passage/section, source packet or model premise, and reasoning. An inference is explicit. |
| review_status, rater_id | Independent, clarification requested or other declared status; use pseudonymous identifier. |
| effort_minutes, clarity | Optional session time and 1–5 conceptual clarity rating, with specific confusion note. Treat survey responses separately from truth. |

A response row may omit a code if it records a status; do not use the compound status code 4.5.4 as a universal null. A conditional or negative claim should give the same scope as a positive counterpart. Interpret scope and polarity before comparing. Raters may challenge a label, ask for additional sources, or suggest a new descriptor; keep original decisions.

## Analysis plan

1. **Completeness and exclusions.** Report the number of assigned, completed and missing comparisons. Separate scope mismatch, NA, unknown and not-reviewed. Do not convert blanks to false. Report status agreement independently, including disagreements between applicable and NA.
2. **Scope match.** Standardize explicit scope signatures (subject, target, question, boundary, regime/time and criterion) with a second reviewer before calculating label overlap. If a difference is meaningful, report it as a scope disagreement, not label disagreement.
3. **Multi-label overlap.** For two raters with assessed applicable sets A and B, use Jaccard overlap = size of intersection divided by size of union. If both sets are empty, report status separately; omit the undefined overlap from the assessed-set average. If one reviewed applicable set is empty and the other nonempty, assign zero only when both genuinely assessed the same candidate universe (not unknown/NA/nonreviewed).
4. **Leaf agreement.** Compare each relevant descriptor on a predefined candidate universe. For fully assessed binary decisions, present the 2×2 table and observed agreement. Optional Cohen kappa for two raters: (observed agreement − expected agreement from marginal rates) / (1 − expected agreement). Do not use kappa when expected agreement is one. If candidates are selected post hoc from positive labels, disclose resulting selection bias. Sparse rare labels can yield high agreement dominated by negatives: report positive agreement as well as counts.
5. **Scores with multiple raters.** Report pairwise overlaps by view and facet with number of valid pairs. If using a multi-rater coefficient, predefine how missingness and unequal rater counts are handled. Do not pool multiple correlated viewpoints as though independent.
6. **Uncertainty.** Report numerator, denominator, exclusions, response distributions and intervals where defensible. For expanded sample, estimate uncertainty at the referent/source-packet level rather than treating individual cells as independent replications.
7. **Qualitative review.** Group disagreements by unclear vocabulary, differing evidence, scope mismatch, unsupported inference, multi-label ambiguity, overlapping descriptors, missing descriptor, and genuine disagreement. Log representative anonymized comments.
8. **Utility and burden.** Ask whether each positive claim changed a model choice, clarifying question, requirements, comparison, evidence plan or assurance decision. Track effort, difficult facets and redundant coding. Analyze before setting a target threshold.

### Transparent scoring illustration

Synthetic two-rater example only: A selects 7.2.1 and 7.2.4, B selects 7.2.1 and 7.3.3 under a fixed matched review that considers these three candidate descriptors. Intersection size is 1 and union size is 3; Jaccard overlap = 1/3. This is not a pilot result. If one rater considers a physical water boundary and the other considers a software service boundary, the sets are not comparable in the first place. If both select no codes because information is missing, report unknown/unknown instead of perfect label agreement.

For a synthetic assessed binary descriptor with 4 both-positive, 1 A-positive/B-negative, 2 A-negative/B-positive and 3 both-negative decisions, observed agreement is 7/10. Marginals are A positive 5/10, B positive 6/10. Expected agreement = 0.5; kappa = 0.4. This is an arithmetic illustration only; the accompanying script checks it.

## Adjudication and revision

An adjudicator reviews matched records after independent submissions are locked. Preserve original decisions, evidence and rationale. Classify each disagreement as resolvable with additional evidence, semantic ambiguity, different viewpoint, or legitimate unresolved dispute. For ambiguity, propose a concrete definition change or example with a stable issue ID and test case. Do not silently rewrite controlled identifiers or retroactively recode earlier raters. Re-run a holdout set after revision; repeated exposure can improve agreement independently of better text.

### Candidate acceptance gates

These are proposed research criteria, chosen for feasibility, not established standards. Before a formal study agree on targets and document the cost of errors by domain. Require traceable scope and rationale for all consequential positive claims, no unreviewed critical ambiguity in safety-related use, and sufficient assessed comparisons to make statistics interpretable. A low overlap in a facet triggers interpretation work, not automatic deletion. A high overlap does not prove correct real-world claims.

Expand to the roadmap's 50–100 distinct, well-documented systems (not merely viewpoints) only after fixing packet and rater workflow. Reserve a disjoint set for confirmation; report representativeness, remaining coverage gaps, time burden and actual study results.


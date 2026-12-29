# 15. Crosswalk: system questions, characteristics, and methods

[Home](../systems-taxonomy.md) · [Condensed reference](../condensed.md) · [Part III](intro.md) · [Bibliography](../part-5-references/23-bibliography.md) · [Glossary](../part-5-references/24-glossary.md) · [← Previous](14-classification-procedure.md) · [Next →](16-case-studies.md)

---

**On this page**

- [15.1 Use more than one method when the system crosses domains](#151-use-more-than-one-method-when-the-system-crosses-domains)
- [15.2 The engineering lifecycle crosswalk](#152-the-engineering-lifecycle-crosswalk)

The classification helps select methods but cannot replace problem formulation. The table is a **decision aid**, not a deterministic algorithm.

| Analytical/engineering question | Relevant axes | Candidate methods | What to verify before using them |
|---|---|---|---|
| What are the elements, interfaces, and responsibilities? | 2, 4, 5, 6, 7 | System context diagrams, MBSE, interface analysis, N² diagrams, dependency maps | Boundary, ownership, semantics of interfaces |
| What functions are required, and how are they allocated? | 3, 4, 6, 12 | Functional decomposition, architecture trade studies, requirements analysis | Stakeholder intent and validation criteria |
| How does behavior unfold over time? | 7, 8, 11, 13 | Differential equations, hybrid simulation, time-series modeling, system dynamics | State definitions, timescales, calibration |
| How do queues, events, or resource constraints affect capacity? | 3, 5, 8, 12 | Discrete-event simulation, queueing theory, scheduling, operations research | Arrival/service assumptions, demand variation |
| What effects arise from network structure? | 5, 6, 7, 9 | Graph theory, network science, flow optimization | Node/edge definitions, capacity, direction, interdependence |
| How do agents adapt or compete? | 1, 9, 10, 11 | Agent-based modeling, game theory, evolutionary methods | Behavioral rules, incentives, empirical validation |
| Can we maintain or steer a desired state? | 7, 8, 10, 13 | Feedback control, estimation, optimization, robust/MPC control | Controllability, observability, actuator limits, uncertainty |
| What might fail, cascade, or cause harm? | 6, 7, 9, 12 | Hazard analysis, STPA, FMEA, FTA, common-cause analysis, stress testing | Hazard definitions, dependencies, scenario coverage |
| Which design or policy alternative should we select? | 3, 11, 12, 13 | Multi-criteria decision analysis, trade studies, cost-benefit analysis, robust optimization | Feasibility, stakeholder values, distributional effects |
| Are system predictions credible? | 8, 13 | Verification, validation, calibration, sensitivity analysis, uncertainty quantification | Model purpose, data independence, extrapolation limits |
| What are the governance and coordination failure modes? | 4, 6, 10, 11, 12 | Enterprise architecture, institutional analysis, organizational network analysis, responsibility matrices | Decision rights, incentives, legitimacy |
| How does intervention alter a wider system? | 1, 7, 9, 10, 11, 12 | Causal diagrams, system dynamics, agent-based models, scenarios, participatory methods | Externalities, feedback, reflexivity, counterfactual assumptions |
| How should performance be measured and assured? | 3, 8, 12, 13 | Requirements traceability, reliability engineering, assurance cases, operational monitoring | Mission conditions, thresholds, evidence strength |

## 15.1 Use more than one method when the system crosses domains

Many high-consequence systems need complementary models. A regional power grid might combine electrical power-flow models, control-theoretic frequency models, stochastic component reliability models, cyber threat models, and institutional coordination models. These representations answer **different questions**. Joining them requires explicit interface variables and assumptions, not just placing their outputs in the same report.

## 15.2 The engineering lifecycle crosswalk

| Engineering activity | Primary questions | Especially relevant axes |
|---|---|---|
| Need/problem framing | What value, capability, or problem exists in context? | 1, 3, 4, 7, 12 |
| Requirements and concept definition | What must be true, for whom, and under what conditions? | 3, 4, 7, 12, 13 |
| Architecture synthesis | What elements, functions, and interfaces are required? | 2, 5, 6, 10 |
| Detailed analysis and design | Will the proposed dynamics and interactions meet objectives? | 6, 7, 8, 9, 13 |
| Integration and verification | Does the realized design conform to specified requirements? | 4, 6, 8, 12, 13 |
| Validation and acceptance | Does the resulting system meet stakeholder needs in its intended environment? | 3, 7, 12, 13 |
| Operations and sustainment | Can capability be maintained and adapted at acceptable cost/risk? | 8, 10, 11, 12 |
| Retirement and transition | What consequences, obligations, and replacements remain? | 7, 11, 12 |

**Verification** asks whether a product or system meets its specified requirements; **validation** asks whether it serves its intended use and needs in context. Depending on the standard and project, detailed definitions may differ; retain the project’s governing definition in assurance plans.

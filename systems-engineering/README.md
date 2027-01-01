# Systems Engineering Knowledge Repository

A subject-based catalogue of systems engineering resources for self-directed learning and reference. It brings together systems science, engineering processes, analytical methods, modeling techniques, technical specialties, and related disciplines.

Resources are grouped by the subject they teach, rather than by format. A link has one primary home; internal cross-references connect topics that overlap. The sequence is a learning-oriented guide, not a prescribed or strictly sequential engineering lifecycle.

## Contents

| Knowledge area | Scope |
| --- | --- |
| [Getting Started](#getting-started) | Overview, handbooks, standards, introductory courses |
| [Systems Science and Theoretical Foundations](#systems-science-and-theoretical-foundations) | Systems thinking, complexity, sociotechnical systems |
| [Systems Engineering Management and Lifecycle](#systems-engineering-management-and-lifecycle) | Lifecycle models, technical planning and control |
| [Mission Analysis and Requirements Engineering](#mission-analysis-and-requirements-engineering) | Problem framing, needs, requirements and acceptance |
| [Systems Architecture and Design](#systems-architecture-and-design) | Structure, views, functions, interfaces and design methods |
| [Systems Modeling, Simulation and MBSE](#systems-modeling-simulation-and-mbse) | Languages, representations, modeling methods |
| [Decision Analysis, Trade Studies and Risk](#decision-analysis-trade-studies-and-risk) | Alternatives, decisions, uncertainty and risk |
| [Integration, Verification, Validation and Testing](#integration-verification-validation-and-testing) | Integration and evaluation against requirements and intended use |
| [Specialty Engineering and System Quality](#specialty-engineering-and-system-quality) | System quality, reliability, safety, security, resilience, sustainability |
| [Operations and Sustainment](#operations-and-sustainment) | Deployment, operation, maintenance and service life |
| [Enterprise and Organizational Systems](#enterprise-and-organizational-systems) | Enterprise architecture and processes |
| [Applied Systems Engineering and Related Disciplines](#applied-systems-engineering-and-related-disciplines) | Domain-specific guides and neighboring disciplines |
| [Professional and Research Resources](#professional-and-research-resources) | Societies, research centers, journals and communities |
| [Areas for Future Expansion](#areas-for-future-expansion) | Potential additions to underrepresented subjects |

---

## Getting Started

Start here for broad introductions to the discipline, core reference works, standards, and introductory courses.

### Introductions

- [Systems engineering — Wikipedia topic index](https://en.wikipedia.org/wiki/Category:Systems_engineering)
- [Systems Engineering Overview](https://sebokwiki.org/wiki/Systems_Engineering_Overview)
- [A Journey Through the Systems Landscape](https://sebokwiki.org/wiki/A_Journey_Through_the_Systems_Landscape)

### Bodies of Knowledge and Handbooks

- [Guide to the Systems Engineering Body of Knowledge (SEBoK)](https://sebokwiki.org/wiki/Guide_to_the_Systems_Engineering_Body_of_Knowledge_(SEBoK))
- [INCOSE Systems Engineering Handbook](https://sebokwiki.org/wiki/INCOSE_Systems_Engineering_Handbook)
- [NASA Systems Engineering Handbook](https://www.nasa.gov/reference/systems-engineering-handbook/)

### Standards

- [Systems Engineering Standards (SEBoK)](https://sebokwiki.org/wiki/Systems_Engineering_Standards)
- [Application of Systems Engineering Standards](https://sebokwiki.org/wiki/Application_of_Systems_Engineering_Standards)
- [INCOSE Standards Initiative Group](https://www.incose.org/about-systems-engineering/standards-policies/)
- [Systems Engineering Standards (INCOSE)](https://www.incose.org/about-systems-engineering/se-standards)
- [ISO/IEC 15288](https://en.wikipedia.org/wiki/ISO/IEC_15288)

### Introductory Courses

- [MIT Fundamentals of Systems Engineering](https://ocw.mit.edu/courses/16-842-fundamentals-of-systems-engineering-fall-2015/)
- [Introduction to Engineering Systems](https://ocw.mit.edu/courses/esd-00-introduction-to-engineering-systems-spring-2011/)
- [Systems Engineering Theory and Practice](https://www.youtube.com/playlist?list=PL_bA20lRoKDHuNg1lJkJ75ZEsynNdY_ww)
- [Frameworks and Models in Engineering Systems / Engineering System Design](https://ocw.mit.edu/courses/esd-04j-frameworks-and-models-in-engineering-systems-engineering-system-design-spring-2007/)

> For subject-specific standards, see [Quality Attributes and Models](#quality-attributes-and-models), [Risk Management and Analysis](#risk-management-and-analysis), and [Modeling Languages and Standards](#modeling-languages-and-standards).

## Systems Science and Theoretical Foundations

Concepts for understanding systems and their behavior before applying engineering methods.

### Systems Thinking and the Systems Approach

- [Systems Thinking, Systems Practice](https://sebokwiki.org/wiki/Systems_Thinking,_Systems_Practice)
- [Overview of the Systems Approach](https://sebokwiki.org/wiki/Overview_of_the_Systems_Approach)
- [Applying the Systems Approach](https://sebokwiki.org/wiki/Applying_the_Systems_Approach)

### Complexity and Emergence

- [Complex Adaptive Systems](https://sebokwiki.org/wiki/Complex_Adaptive_System_%28CAS%29_%28glossary%29)
- [Systems of Systems and Complexity](https://sebokwiki.org/wiki/System_of_Systems_and_Complexity)

### Systems of Systems

- [Systems of Systems (SoS)](https://sebokwiki.org/wiki/Systems_of_Systems_(SoS))

### Sociotechnical Systems

- [Sociotechnical System](https://en.wikipedia.org/wiki/Sociotechnical_system)
- [Leeds: Sociotechnical Systems Theory](https://business.leeds.ac.uk/research-stc/doc/socio-technical-systems-theory)

> For organizational applications, see [Enterprise and Organizational Systems](#enterprise-and-organizational-systems); for research groups, see [Sociotechnical Systems Research](#sociotechnical-systems-research).

## Systems Engineering Management and Lifecycle

The frameworks and technical management practices used to plan and coordinate engineering work over a system's life.

### Lifecycle Models and Processes

- [Systems Development Life Cycle](https://en.wikipedia.org/wiki/Systems_development_life_cycle)
- [Cycles and Phases of Systems](https://sebokwiki.org/wiki/Cycles_and_the_Phases_of_Systems)
- [Life Cycle Models](https://sebokwiki.org/wiki/Life_Cycle_Models)
- [Generic Lifecycle Model](https://sebokwiki.org/wiki/Generic_Life_Cycle_Model)
- [Lifecycle Model Selection and Adaptation](https://sebokwiki.org/wiki/Life_Cycle_Model_Selection_and_Adaptation)
- [Adapting the Lifecycle Model](https://sebokwiki.org/wiki/Adapting_the_Life_Cycle_Model)
- [Applying Life Cycle Processes](https://sebokwiki.org/wiki/Applying_Life_Cycle_Processes)
- [Life Cycle Stages](https://sebokwiki.org/wiki/Life_Cycle_Stages)

### Technical Planning

- [Systems Engineering Management Plan (SEMP)](https://www.nasa.gov/reference/appendix-j-semp-content-outline/)

### Technical Control and Governance

- [Configuration Management](https://en.wikipedia.org/wiki/Configuration_management)
- [Technical Performance Measure (TPM)](https://sebokwiki.org/wiki/Technical_Performance_Measure_%28TPM%29_%28glossary%29)

> Risk management and decision management are collected in [Decision Analysis, Trade Studies and Risk](#decision-analysis-trade-studies-and-risk). See [Operations and Sustainment](#operations-and-sustainment) for in-service activities.

## Mission Analysis and Requirements Engineering

Framing the problem, understanding intended use, defining expectations, and maintaining requirements as understanding evolves.

![Mission and problem definition lead through stakeholder needs, system requirements and allocated requirements to acceptance criteria; feedback and iteration connect the activities.](img/se-mission-requirements.svg)

*A conceptual progression from mission definition to measurable acceptance criteria. Feedback and iteration can occur throughout.*

### Mission and Operational Analysis

- [Mission Engineering](https://sebokwiki.org/wiki/Mission_Engineering)
- [Concept of Operations](https://en.wikipedia.org/wiki/Concept_of_operations)
- [System Context Diagram](https://en.wikipedia.org/wiki/System_context_diagram)

### Requirements Definition and Analysis

- [Requirements Engineering](https://en.wikipedia.org/wiki/Requirements_engineering)
- [Types of Requirements](https://en.wikipedia.org/wiki/Requirement#Types_of_requirements)
- [Requirements Analysis](https://en.wikipedia.org/wiki/Requirements_analysis)
- [Non-Functional Requirements](https://en.wikipedia.org/wiki/Non-functional_requirement)
- [Software Requirements](https://en.wikipedia.org/wiki/Category:Software_requirements)
- [Quality Function Deployment](https://en.wikipedia.org/wiki/Quality_function_deployment)

### Requirements Management

- [Requirements Management](https://en.wikipedia.org/wiki/Requirements_management)
- [Requirements Traceability](https://en.wikipedia.org/wiki/Requirements_traceability)

### Acceptance Definition

- [Acceptance Criteria](https://sebokwiki.org/wiki/Acceptance_Criteria_%28glossary%29)

> For views and decomposition, see [Systems Architecture and Design](#systems-architecture-and-design). For evaluating acceptance criteria, see [Acceptance and Operational Testing](#acceptance-and-operational-testing).

## Systems Architecture and Design

The organization of system elements, functions, relationships, interfaces, and design decisions that support the required capabilities.

### Architecture Fundamentals and Views

- [Systems Architecture](https://en.wikipedia.org/wiki/Category:Systems_architecture)
- [Systems Architecture Design Definition](https://sebokwiki.org/wiki/System_Architecture_Design_Definition)
- [View Model](https://en.wikipedia.org/wiki/View_model)
- [Operational View](https://en.wikipedia.org/wiki/Operational_View)

### Functional Architecture

- [Functional Architecture](https://sebokwiki.org/wiki/Functional_Architecture)
- [Function Model](https://en.wikipedia.org/wiki/Function_model)
- [Functional Decomposition](https://en.wikipedia.org/wiki/Functional_decomposition)

### Interface Engineering

- [Interface Control Document](https://en.wikipedia.org/wiki/Interface_control_document)
- [Interoperability](https://en.wikipedia.org/wiki/Interoperability)
- [N2 Chart](https://en.wikipedia.org/wiki/N2_chart)

### Design Methodologies

- [Object-oriented analysis and design](https://en.wikipedia.org/wiki/Object-oriented_analysis_and_design)

> Functional flow, structural and behavioral representations are catalogued under [Systems Modeling, Simulation and MBSE](#systems-modeling-simulation-and-mbse). Enterprise-scale architecture frameworks have their own [section](#enterprise-and-defense-architecture-frameworks).

## Systems Modeling, Simulation and MBSE

Methods for representing, describing and analyzing systems, including model-based systems engineering (MBSE). Architecture describes a system's organization; models are representations used to communicate, reason about and analyze that organization and its behavior.

![Examples of system architecture and complementary representations: structure, behavior and analytical models.](img/se-architecture-modeling.svg)

*Architecture and modeling are complementary: multiple models and views can describe or analyze the same system, and models also support requirements, decisions and verification.*

### Modeling Fundamentals

- [Systems Modeling](https://en.wikipedia.org/wiki/Systems_modeling)
- [Modeling Languages](https://en.wikipedia.org/wiki/Category:Modeling_languages)
- [Object Management Group (OMG) Specification Catalog](https://www.omg.org/spec/)

### Modeling Languages and Standards

| Language, notation or framework | Resources |
| --- | --- |
| SysML | [SysML — OMG specification](https://www.omg.org/spec/SysML) · [SysML — language website](https://sysml.org/) · [Systems Modeling Language — topic index](https://en.wikipedia.org/wiki/Category:Systems_Modeling_Language) |
| UML | [UML — OMG specification](https://www.omg.org/spec/UML) · [UML diagrams — topic index](https://en.wikipedia.org/wiki/Category:Unified_Modeling_Language_diagrams) |
| UAF | [UAF — OMG specification](https://www.omg.org/spec/UAF) |
| IDEF family | [IDEF](https://en.wikipedia.org/wiki/IDEF) · [IDEF0](https://en.wikipedia.org/wiki/IDEF0) · [IDEF1X](https://en.wikipedia.org/wiki/IDEF1X) · [IDEF3](https://en.wikipedia.org/wiki/IDEF3) · [IDEF5](https://en.wikipedia.org/wiki/IDEF5) · [IDEF6](https://en.wikipedia.org/wiki/IDEF6) |
| BPMN | [Business Process Model and Notation (BPMN)](https://en.wikipedia.org/wiki/Business_Process_Model_and_Notation) |

### Structural Modeling

- [Block Definition Diagram](https://en.wikipedia.org/wiki/Block_definition_diagram)
- [Internal Block Diagram](https://en.wikipedia.org/wiki/Internal_block_diagram)
- [Package Diagram](https://en.wikipedia.org/wiki/Package_diagram)

### Behavioral and Interaction Modeling

- [State Diagram](https://en.wikipedia.org/wiki/State_diagram)
- [Use Case](https://en.wikipedia.org/wiki/Use_case)
- [Sequence Diagram](https://en.wikipedia.org/wiki/Sequence_diagram)
- [Activity Diagram](https://en.wikipedia.org/wiki/Activity_diagram)
- [Message Sequence Chart](https://en.wikipedia.org/wiki/Message_sequence_chart)
- [Event Partitioning](https://en.wikipedia.org/wiki/Event_partitioning)

### Functional and Process Modeling Techniques

- [Functional Flow Block Diagram](https://en.wikipedia.org/wiki/Functional_flow_block_diagram)
- [Petri Net](https://en.wikipedia.org/wiki/Petri_net)
- [Flowchart](https://en.wikipedia.org/wiki/Flowchart)

### Architecture Visualization

- [C4 Model](https://c4model.com/)

> See [Research in Modeling and Simulation](#research-in-modeling-and-simulation), [Specialized Communities and Forums](#specialized-communities-and-forums), and [Enterprise Modeling and Process Engineering](#enterprise-modeling-and-process-engineering) for complementary resources.

## Decision Analysis, Trade Studies and Risk

Methods for selecting alternatives, managing uncertainty and understanding decision problems in engineering and organizational contexts.

### Engineering Decision Management

- [Decision Management](https://sebokwiki.org/wiki/Decision_Management)
- [Decision Analysis](https://en.wikipedia.org/wiki/Category:Decision_analysis)
- [Analysis and Selection between Alternative Solutions](https://sebokwiki.org/wiki/Analysis_and_Selection_between_Alternative_Solutions)

### Trade Studies and Evaluation Methods

- [Trade Study](https://en.wikipedia.org/wiki/Trade_study)
- [Decision Matrix Method (Pugh Method)](https://en.wikipedia.org/wiki/Decision-matrix_method)
- [Multiple-Criteria Decision Analysis](https://en.wikipedia.org/wiki/Multiple-criteria_decision_analysis)

### Decision Science

- [Decision theory](https://en.wikipedia.org/wiki/Category:Decision_theory)
- [Game Theory](https://en.wikipedia.org/wiki/Category:Game_theory)

### Uncertainty and Organizational Decision Problems

- [VUCA](https://en.wikipedia.org/wiki/VUCA)
- [Principal–Agent Problem](https://en.wikipedia.org/wiki/Principal%E2%80%93agent_problem)
- [Collective Action Problem](https://en.wikipedia.org/wiki/Collective_action_problem)
- [Asymmetric Risk](https://asymmetryobservations.com/definitions/asymmetry/asymmetrical-riskreward/)

### Risk Management and Analysis

- [Risk Management](https://en.wikipedia.org/wiki/Risk_management)
- [Risk Analysis Methodologies](https://en.wikipedia.org/wiki/Category:Risk_analysis_methodologies)
- [ISO 31000](https://en.wikipedia.org/wiki/ISO_31000)
- [Risk Register](https://en.wikipedia.org/wiki/Risk_register)
- [Enterprise Risk Management](https://en.wikipedia.org/wiki/Enterprise_risk_management)
- [IT Risk Management](https://en.wikipedia.org/wiki/IT_risk_management)

> For engineering-specific failure and hazard analysis, see [Failure Analysis](#failure-analysis) and [System Safety](#system-safety). For related publications and research groups, see [Decision Science and Decision Analysis Research](#decision-science-and-decision-analysis-research).

## Integration, Verification, Validation and Testing

Integrating system elements and evaluating evidence that the realized system conforms to specified requirements and is suitable for intended use.

![Verification evaluates conformance to specified requirements; validation evaluates suitability for intended use; testing, inspection, analysis and demonstration are shared evaluation methods.](img/se-verification-validation.svg)

*Verification and validation are distinct objectives. They may use some of the same evaluation methods, and both can occur throughout the lifecycle.*

### System Integration

- [System Integration Testing](https://en.wikipedia.org/wiki/System_integration_testing)

### Verification and Validation

- [Verification and Validation](https://en.wikipedia.org/wiki/Verification_and_validation)
- [System Verification](https://sebokwiki.org/wiki/System_Verification)
- [System Validation](https://sebokwiki.org/wiki/System_Validation)

### Test Engineering

- [System Testing](https://en.wikipedia.org/wiki/System_testing)
- [Test Engineer](https://en.wikipedia.org/wiki/Test_engineer)
- [Development Testing](https://en.wikipedia.org/wiki/Development_testing)
- [Product Testing](https://en.wikipedia.org/wiki/Category:Product_testing)
- [Hardware Testing](https://en.wikipedia.org/wiki/Category:Hardware_testing)
- [Software Testing](https://en.wikipedia.org/wiki/Category:Software_testing)

### Functional and Regression Testing

- [Functional Testing](https://en.wikipedia.org/wiki/Functional_testing)
- [Regression Testing](https://en.wikipedia.org/wiki/Regression_testing)

### Acceptance and Operational Testing

- [Acceptance Testing](https://en.wikipedia.org/wiki/Acceptance_testing)
- [Operational Acceptance Testing](https://en.wikipedia.org/wiki/Operational_acceptance_testing)
- [Acceptance Test-Driven Development (ATDD)](https://en.wikipedia.org/wiki/Acceptance_test-driven_development)

### Environmental and Stress Testing

- [Environmental Testing](https://en.wikipedia.org/wiki/Category:Environmental_testing)
- [Environmental Stress Screening](https://en.wikipedia.org/wiki/Environmental_stress_screening)
- [Highly Accelerated Life Test (HALT)](https://en.wikipedia.org/wiki/Highly_accelerated_life_test)

> For reliability testing and chaos engineering, see [Reliability, Availability and Maintainability](#reliability-availability-and-maintainability) and [Resilience Engineering](#resilience-engineering).

## Specialty Engineering and System Quality

Cross-cutting disciplines concerned with system attributes, failure, hazards, and assurance across the engineering lifecycle.

### Quality Attributes and Models

- [List of System Quality Attributes](https://en.wikipedia.org/wiki/List_of_system_quality_attributes)
- [Software Quality](https://en.wikipedia.org/wiki/Category:Software_quality)

| Quality-model reference | Context |
| --- | --- |
| [ISO/IEC 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010) | System and software quality models |
| [ISO/IEC 9126](https://en.wikipedia.org/wiki/ISO/IEC_9126) | Earlier software product quality model (historical reference) |

### Reliability, Availability and Maintainability

- [Reliability Engineering](https://en.wikipedia.org/wiki/Category:Reliability_engineering)
- [System Reliability, Availability, and Maintainability (RAM)](https://sebokwiki.org/wiki/System_Reliability,_Availability,_and_Maintainability)
- [Software Reliability Testing](https://en.wikipedia.org/wiki/Software_reliability_testing)

### System Safety

- [Hazard Analysis](https://en.wikipedia.org/wiki/Category:Hazard_analysis)
- [Industrial Safety Engineering](https://youtube.com/playlist?list=PLbRMhDVUMngdXebaRB59KdKwstzuAovua&si=hxUJiE0HnOjhyTUD)

### Failure Analysis

- [Fault Tree Analysis (FTA)](https://en.wikipedia.org/wiki/Fault_tree_analysis)
- [Failure Mode and Effects Analysis (FMEA)](https://en.wikipedia.org/wiki/Failure_mode_and_effects_analysis)
- [Failure Mode, Effects, and Criticality Analysis (FMECA)](https://en.wikipedia.org/wiki/Failure_mode,_effects,_and_criticality_analysis)
- [Failure Modes, Effects, and Diagnostic Analysis (FMEDA)](https://en.wikipedia.org/wiki/Failure_modes,_effects,_and_diagnostic_analysis)

### System Security

- [System Security](https://sebokwiki.org/wiki/System_Security)

### Resilience Engineering

- [System Resilience](https://sebokwiki.org/wiki/System_Resilience)
- [Resilience Modeling](https://sebokwiki.org/wiki/Resilience_Modeling)
- [Resilience Engineering](https://en.wikipedia.org/wiki/Resilience_engineering)
- [Chaos Engineering](https://en.wikipedia.org/wiki/Chaos_engineering)
- [Resilience Engineering Papers](https://github.com/lorin/resilience-engineering)

#### CMU Software Engineering Institute — system resilience series

1. [System Resilience: What Exactly is it?](https://www.sei.cmu.edu/blog/system-resilience-what-exactly-is-it/)
2. [System Resilience Part 2: How System Resilience Relates to Other Quality Attributes](https://www.sei.cmu.edu/blog/system-resilience-part-2-how-system-resilience-relates-to-other-quality-attributes/)
3. [System Resilience Part 3: Engineering System Resilience Requirements](https://www.sei.cmu.edu/blog/system-resilience-part-3-engineering-system-resilience-requirements/)
4. [System Resilience Part 4: Classifying System Resilience Techniques](https://www.sei.cmu.edu/blog/system-resilience-part-4-classifying-system-resilience-techniques/)
5. [System Resilience Part 5: Commonly-Used System Resilience Techniques](https://www.sei.cmu.edu/blog/system-resilience-part-5-commonly-used-system-resilience-techniques/)
6. [System Resilience Part 6: Verification and Validation](https://www.sei.cmu.edu/blog/system-resilience-part-6-verification-and-validation/)
7. [System Resilience Part 7: 16 Guiding Principles for System Resilience](https://www.sei.cmu.edu/blog/system-resilience-part-7-16-guiding-principles-for-system-resilience/)

### Sustainability

- [Life Cycle Assessment (LCA)](https://en.wikipedia.org/wiki/Life-cycle_assessment)

> Failure and hazard analysis inform risk management, but engineering for reliability, safety and resilience is not limited to risk assessment or testing. See [Risk Management and Analysis](#risk-management-and-analysis).

## Operations and Sustainment

Engineering activities associated with transitioning systems into service and keeping them useful throughout their service lives.

### Deployment and Transition

- [Deploying, Using, and Sustaining Systems to Solve Problems](https://sebokwiki.org/wiki/Deploying,_Using,_and_Sustaining_Systems_to_Solve_Problems)
- [System Deployment and Use](https://sebokwiki.org/wiki/System_Deployment_and_Use)

### System Operation

- [System Operation](https://sebokwiki.org/wiki/System_Operation)

### Maintenance and Support

- [System Maintenance](https://sebokwiki.org/wiki/System_Maintenance)

### Service Life Management

- [Service Life Management](https://sebokwiki.org/wiki/Service_Life_Management)
- [Service Life Extension](https://sebokwiki.org/wiki/Service_Life_Extension)

## Enterprise and Organizational Systems

Enterprise-scale architecture, modeling, and organizational processes.

### Enterprise Architecture

- [Handbook on Enterprise Architecture](https://sebokwiki.org/wiki/Handbook_on_Enterprise_Architecture)
- [Enterprise Architecture](https://en.wikipedia.org/wiki/Category:Enterprise_architecture)
- [Enterprise Architecture - Svyatoslav Kotusev](https://kotusev.com/)

### Enterprise and Defense Architecture Frameworks

- [Enterprise Architecture Frameworks — topic index](https://en.wikipedia.org/wiki/Category:Enterprise_architecture_frameworks)
- [The DoDAF Architecture Framework](https://dodcio.defense.gov/DODAF/)
- [MODAF](https://en.wikipedia.org/wiki/MODAF)
- [NATO Architecture Framework](https://en.wikipedia.org/wiki/NATO_Architecture_Framework)

> See [Modeling Languages and Standards](#modeling-languages-and-standards) for UAF.

### Enterprise Modeling and Process Engineering

- [Enterprise Modeling](https://en.wikipedia.org/wiki/Category:Enterprise_modelling)
- [Business Process Modeling](https://en.wikipedia.org/wiki/Category:Business_process_modelling)
- [Process Architecture](https://en.wikipedia.org/wiki/Process_architecture)
- [Process Theory](https://en.wikipedia.org/wiki/Process_theory)
- [Process Modeling](https://en.wikipedia.org/wiki/Process_modeling)
- [Process Description](https://sebokwiki.org/wiki/Process_Description)

> See [Modeling Languages and Standards](#modeling-languages-and-standards) for BPMN and IDEF, and [Functional and Process Modeling Techniques](#functional-and-process-modeling-techniques) for Petri nets and flowcharts.

## Applied Systems Engineering and Related Disciplines

Domain-oriented resources and neighboring engineering disciplines, organized so that specialized material does not obscure the core systems engineering catalogue.

### Aerospace and Space Systems

- [ESMD course: Fundamentals of Lunar and Systems Engineering for Senior Project Teams, with Application to a Lunar Excavator](https://www.eng.auburn.edu/~dbeale/ESMDCourse/index.htm)

### Transportation Systems

- [Systems Engineering for ITS](https://ops.fhwa.dot.gov/seits/index.html)

### Software Systems Engineering

- [Microsoft Engineering Fundamentals Playbook](https://microsoft.github.io/code-with-engineering-playbook/)

### Industrial Engineering

- [Industrial Engineering](https://en.wikipedia.org/wiki/Category:Industrial_engineering)

### Process Engineering

- [Process Engineering](https://en.wikipedia.org/wiki/Category:Process_engineering)

### Risk-Based Engineering

- [Risk-Based Engineering — NPTEL, IIT Bombay](https://youtube.com/playlist?list=PLOzRYVm0a65e_EaQQvpr49Vwc2xfDPMX6&si=p6iAtzR4O8Pj5RdE)

## Professional and Research Resources

Organizations, communities, research laboratories, and publications for discovering further material and following developments in each field.

### Professional Societies and Councils

- [IEEE Systems Council](https://ieeesystemscouncil.org/)

### Systems Engineering Research

- [Systems Engineering Research Center (SERC)](https://sercuarc.org/)
- [MIT Engineering Systems Lab](https://systems.mit.edu/)

### Research in Modeling and Simulation

- [Arizona Center for Integrative Modeling and Simulation (ACIMS)](https://acims.asu.edu/)
- [Lifecycle Modeling Organization](https://www.lifecyclemodeling.org/)

### Enterprise Systems Research

- [Enterprise Integration Laboratory – EIL](https://eil.mie.utoronto.ca/)

### Sociotechnical Systems Research

- [MIT Sociotechnical Systems Research Center](https://ssrc.mit.edu/)
- [Pitt Sociotechnical Systems Research Lab](https://www.engineering.pitt.edu/subsites/Labs/sociotechnical-systems/home/)
- [Microsoft Research Sociotechnical Systems](https://www.microsoft.com/en-us/research/theme/sociotechnical-systems/)

### Reliability and Resilience Research

- [Center for Systems Reliability — Sandia National Laboratories](https://www.sandia.gov/csr/)

### Decision Science and Decision Analysis Research

- [Decision Science Institute](https://decisionsciences.org/)
- [The Decision Lab](https://thedecisionlab.com/)
- [Applied Decision Science](https://www.applieddecisionscience.com/)
- [Decision Research](https://www.decisionresearch.org/)
- [MIT Institute for Data Systems and Society](https://idss.mit.edu/research/)
- [Centre for Brain, Mind and Markets](https://www.unimelb.edu.au/cbmm)
- [The Society for Judgment and Decision Making](https://sjdm.org/)
- [Stanford Decision Analysis Group](https://dara.stanford.edu/)

### Journals and Publications

- [Judgment and Decision Making — journal](https://www.cambridge.org/core/journals/judgment-and-decision-making)

### Specialized Communities and Forums

- [INCOSE Social Systems](https://www.incose.org/communities/working-groups-initiatives/social-systems)
- [SysML Forum](https://sysmlforum.com/)
- [Resilience Engineering Association](https://www.resilience-engineering-association.org/resources/where-do-i-start/)

---

## Areas for Future Expansion

The catalogue can grow without changing its main taxonomy. Potential areas to develop include:

- Systems science: general systems theory, cybernetics, feedback, system dynamics, and emergence.
- Architecture and design: logical and physical architecture, architectural synthesis, and allocation.
- Modeling: MBSE methods, model management, simulation, and digital engineering.
- Integration and evaluation: integration planning, inspection, demonstration, and analytical verification.
- Specialty engineering: human factors, supportability, manufacturability, and system assurance.
- Sustainment: retirement, decommissioning, and disposal.


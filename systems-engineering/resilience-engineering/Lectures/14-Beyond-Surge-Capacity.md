# 14 — Beyond Surge Capacity

[Home](../README.md) · [Lecture index](../Lectures/README.md) · [Concepts](../Concepts/README.md) · [Review](../Review/README.md) · [Flashcards](../Flashcards/README.md) · [Sources](../Sources/README.md)

**Playlist item 14 of 14 · Part 11**  
[Watch the exact playlist video](https://www.youtube.com/watch?v=duNMGTmZ4FA) · Caption endpoint approx. 26:17 · 204 timestamped caption segments visible at retrieval

**Evidence status:** The corresponding YouTube transcript was opened and inspected. Selected caption passages across the lecture were reviewed, with course descriptions, known chapters and relevant research used for cross-checking. These are original explanatory notes, not a transcript or official slide deck. Timestamp links are approximate entry points, not verbatim references.

[← 13](13-Model-Surprise.md) · [Lecture index](README.md) · [Review questions (7)](../Review/14-Beyond-Surge-Capacity.md) · [Flashcards (10)](../Flashcards/14-Beyond-Surge-Capacity.md)

## Central argument

The final lecture uses hospitals' response to the Formosa Fun Coast dust explosion in Taiwan to examine resilience when demand exceeds both nominal staffing and practiced effective surge capacity. The key is not merely possessing reserve assets, but deploying, mobilizing and generating new capability at a pace that can keep up with changing demands, while managing coordination costs and recovery work.

## Key terms and concept notes

[Graceful Extensibility](../Concepts/graceful-extensibility.md) · [Saturation and Migrating Overload](../Concepts/saturation.md) · [Reciprocity, Initiative and Mutual Assistance](../Concepts/reciprocity.md) · [Capacity for Maneuver (CfM)](../Concepts/capacity-for-maneuver.md) · [Synchronization](../Concepts/synchronization.md) · [The Law of Stretched Systems](../Concepts/stretched-systems.md) · [Three Patterns of Adaptive Failure](../Concepts/adaptive-failures.md)

## Visual models for this lecture

These are original, offline SVG study aids rather than reproductions of the slides. Follow the linked concept notes for the expanded mechanisms, qualifications, and worked formalisms.

### Beyond surge: the binding constraint can change

![Beyond surge: the binding constraint can change](img/beyond-surge.svg)

*Compare demand to effective capacity by resource type, not just a total count. Invented nonmedical example. Ratios illustrate bottlenecks; no clinical thresholds or capacity protocol.*

[Deep dive: Beyond-Surge Capacity](../Concepts/beyond-surge.md).

### Saturation: backlog outlasts demand peak

![Saturation: backlog outlasts demand peak](img/saturation.svg)

*When arrivals exceed effective processing, accumulated work remains after the peak. Invented fluid-queue example: 12 versus 10 tasks/h for 3 h; then 8 versus 10 for 3 h.*

[Deep dive: Saturation and Migrating Overload](../Concepts/saturation.md).

### Migrating overload: local relief can displace pressure

![Migrating overload: local relief can displace pressure](img/migrating-overload.svg)

*Trace the constraints on the focal unit and the receiving units through time. Illustrative network, not a rule that redistribution is harmful. Timely reconfiguration can interrupt propagation.*

[Further explanation](../Concepts/saturation.md).

[Explore the full diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Worked modeling lab](../Synthesis/07-Formalism-and-Measurement.md).

## Timestamped rewatch guide

| Rewatch from | Topic |
|---|---|
| [0:00](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=0s) | Introduce extensibility as the capability to handle the next unfamiliar challenge |
| [1:37](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=97s) | Disaster response as an audit of adaptive potential |
| [2:48](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=168s) | Deployment, mobilization and generation of capabilities over time |
| [3:55](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=235s) | Load and response-capacity trajectories |
| [5:24](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=324s) | Nominal versus effective surge capacity |
| [7:27](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=447s) | Stretched systems and routine operation beyond nominal capacity |
| [8:32](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=512s) | Recognition that the surge is not an ordinary peak |
| [10:52](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=652s) | Reconfiguration as effective capacity is exceeded |
| [13:35](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=815s) | Mobilize support within and beyond the organization |
| [15:02](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=902s) | Shared-resource constraints across multiple hospitals |
| [16:41](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=1001s) | Synchronize before saturation; integrate new resources |
| [18:15](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=1095s) | Coordination burden and paradox of assistance |
| [19:06](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=1146s) | Redistribute load and respond across units |
| [20:13](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=1213s) | Cleanup, handover and consequences of improvised arrangements |
| [22:53](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=1373s) | Learning how the system adapts rather than only planning the last event |
| [24:23](https://www.youtube.com/watch?v=duNMGTmZ4FA&t=1463s) | Smaller breakdowns near saturation; ability to perform in unfamiliar conditions |

## Detailed study notes

### 1. Challenge as an audit

An unfamiliar event exposes the difference between how capable the system is believed to be and what it can actually do as demands grow. Woods analyzes the emergency response using a general question: can the system change how it works to meet demands that go beyond its usual ability? The event is an empirical opportunity to examine how adaptation occurs, not a prediction that all events have identical consequences.

The source is not solely a lecture anecdote. Chuang and colleagues published detailed empirical studies of the response; their 2021 open-access paper compares emergency care adaptations across hospitals and discusses preparedness planning. Study the graphs and methods in that paper to understand the data quality and scope.

### 2. Nominal capacity, effective capacity and beyond-surge challenge

Nominal capacity is the officially planned or staffed capacity for an ordinary configuration. Effective capacity is what practitioners actually support through recurring adjustment of work, resources, priorities and collaboration. In a variable emergency department, practiced adaptations can accommodate demands beyond the nominal level.

However, success can normalize this stretched operation. As in Part 7, the additional functioning may be hard to see, and the gained margin can be consumed. The further unusual demand grows beyond even practiced effective capacity, the more the system must reorganize its work and recruit support. A count of patients alone cannot capture the necessary skills, complexity of tasks, time, space, equipment and coordination required; effective capacity is context-dependent.

### 3. Load versus response: keep pace

A useful process model compares a trajectory of demands with a trajectory of available effective response. A sharp rise or long duration of demand can widen a gap. Response must be altered during the event, not merely compared with an old static capacity number. If growing resource requirements outpace the ability to develop and use new capacity, the unit risks losing control. This is the decompensation pattern.

At the beginning of a challenge, the unit may not know whether a familiar escalation will become a much larger event. Anticipation concerns detecting signs of acceleration, requesting useful information, and taking proportionate preparatory action before all uncertainty is resolved. The lecture stresses tempo, not a guarantee of prediction.

### 4. Deploy, mobilize, generate

A useful distinction in Woods's case framing is between using available resources, bringing additional resources or expertise into action, and creating new effective response arrangements by changing relationships, activities and priorities. The last two can involve units outside the immediate setting. Simply listing personnel, space or equipment is not an adequate model of what can be used in time under actual conditions.

The network may have assets on paper that are inaccessible: other facilities are simultaneously challenged; expertise does not match demand; movement or communications are delayed; roles responsible for a resource have competing goals. The effective response depends on fit, readiness, and the ability to synchronize.

### 5. The paradox of assistance

Help is necessary in a beyond-capacity event but can temporarily increase workload for an already stretched unit. Integrating volunteers or staff unfamiliar with a local configuration requires orientation, assignment, communication and coordination. Accommodating new personnel may consume the attention of precisely the workers who are close to saturation. Extra resources can therefore initially cost maneuver space before adding useful capacity.

The engineering implication is to devise methods that make help easier to fit and coordinate: visibility of role needs, workable communication, practiced escalation relationships, and shared prioritization. These are systems-analysis considerations, not clinical response instructions.

### 6. Redistribution and recovery are themselves work

Some adaptations shift demand among units or transform which goals get prioritized. That changes downstream work and can produce new bottlenecks. Synchronization is necessary to avoid merely transferring saturation. During recovery, improvised arrangements need reconciliation, information handover, cleanup, restoration of resources and attention to deferred activities. The return of the immediately visible load to ordinary levels does not establish that all capacity has recovered.

A complete account therefore traces how the system returns to a sustainable pattern after the peak, including the consequences of sacrifices and ad hoc configurations. Otherwise, learning is prematurely stopped at the visible end of the surge.

### 7. Lessons from the research

The published cross-hospital research contrasts formal preparedness with the adaptations practitioners actually made. Its conclusion is that planning should examine different overload patterns and coordinated adjustment of surge functions, not rely exclusively on a pre-specified scenario. The studies provide empirical support for treating readiness as an adaptive process rather than an inventory.

This is a bounded retrospective study, not a clinical protocol or proof that all improvisation is effective. Specific decisions require their clinical and local context. The course's general lesson is to uncover and strengthen the mechanisms by which a network manages fresh challenges, and to be careful not to optimize solely for ordinary surge magnitude.

### 8. Closing synthesis

All earlier concepts converge here. Finite resources (Part 1) make boundaries unavoidable; interdependent roles (Part 2) share constraints; robust-yet-fragile behavior (Part 2.5) distinguishes familiar peak response from unfamiliar challenge; synchronization (Part 3) enables coordinated adjustments; fluency and stretch (Part 7) show why effective routine work is not accurately represented by nominal capacity; net adaptive value (Part 8) asks what readiness is sustained between events; model surprise (Part 10) explains why rehearsing the last case is insufficient.

The case makes the core distinction tangible: adaptive capacity is a potential to respond; resilient performance is its effective realization under challenge. The next challenge can be different, and preparation should improve the ability to adapt how adaptation occurs.

## Worked application (original illustration)

Synthetic nonclinical analogy: a regional transit operator experiences unexpectedly high travel demand and a concurrent failure of a major connection. Ordinary timetables and practiced peak adjustments no longer meet demand. Dispatchers coordinate other routes, mobilize available vehicles with suitable drivers, and alter service priorities. Extra vehicles without drivers, dispatch capacity and coordination are not immediate capacity. After demand normalizes, deferred maintenance and displaced services still need attention. The analogy is meant to isolate the general adaptive mechanism.

## Common misunderstandings

| Tempting misreading | Better interpretation |
|---|---|
| Nominal capacity is always actual maximum performance. | Regular adaptive work can exceed nominal capacity; it has its own limit and costs. |
| Resources arriving equal instantaneous effective capacity. | Assets must match the demand and be integrated; they can initially increase coordination load. |
| The recovery lag is irrelevant once demand falls. | Deferred work, cleanup and reconfiguration can consume capacity and create further risks. |
| Preparedness means reproducing a plan for the last observed surge. | It should also build readiness to adapt under different duration, timing, composition and network constraints. |

## Connect this lecture

[04 · Synchronization — An Antidote to System Breakdown](../Lectures/04-Synchronization.md) · [11 · Why Do Reliable Systems Fail?](../Lectures/11-Why-Reliable-Systems-Fail.md) · [09 · The Laws of Fluency and Stretched Systems](../Lectures/09-Fluency-and-Stretched-Systems.md) · [05 · The Science and Pragmatics of RE Through the Lens of Complexification](../Lectures/05-Science-Pragmatics-Complexification.md) · [06 · A Resilience Engineering Look at Tradeoffs](../Lectures/06-Tradeoffs.md)

Further synthesis: [Whole-course map](../Synthesis/01-Course-Map.md) · [Diagram atlas](../Synthesis/03-Diagram-Atlas.md) · [Practical workbook](../Synthesis/04-Practice-Workbook.md)

## Review this lecture

1. Close the lecture notes and explain the central argument in your own words.
2. Complete the [review questions and answer key](../Review/14-Beyond-Surge-Capacity.md).
3. Practice the [retrieval cards](../Flashcards/14-Beyond-Surge-Capacity.md) and apply a concept to your own example.

## Source trail

- [Exact lecture video and transcript UI](https://www.youtube.com/watch?v=duNMGTmZ4FA): expand its description and choose **Show transcript**.
- [Chuang, S., Woods, D. D., Ting, H.-W., Cook, R. I., & Hsu, J.-C. (2019). Coping With Mass Casualty: Insights Into a Hospital's Emergency Response and Adaptations After the Formosa Fun Coast Dust Explosion.](../Sources/beyond-surge.md)
- [Chuang, S. et al. (2021). Rethinking preparedness planning in disaster emergency care: lessons from a beyond-surge-capacity event.](../Sources/formosa2021.md)
- [Chuang, S., Chang, K.-S., Woods, D. D., Chen, H.-C., Reynolds, M. E., & Chien, D.-K. (2019). Beyond surge: Coping with mass burn casualty in the closest hospital to the Formosa Fun Coast Dust Explosion.](../Sources/formosa2019.md)
- [Woods, D. D. (2018). The theory of graceful extensibility: basic rules that govern adaptive systems.](../Sources/woods2018.md)
- [Cook, R. & Rasmussen, J. (2005). “Going solid”: a model of system dynamics and consequences for patient safety.](../Sources/going-solid.md)

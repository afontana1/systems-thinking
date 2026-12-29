# Method-selection exercises

[Home](../systems-taxonomy.md) · [Part III](intro.md) · [Method selection](15-method-selection.md) · [Source-informed cases](source-informed-cases.md)

## Method decision experiments

These small analytical examples illustrate method selection. Each question is paired with a model choice, an illustrative test, and missing input needed for a real analysis. Numbers below are fictional, deliberately chosen to make the discriminating principle calculable. None is a measured performance result for a source-informed case.

### MS-01 — Boundary and conserved quantity

**Question:** If a chosen water stock receives 6 units/min, loses 2 units/min and has no internal production, what happens over two minutes? Could the same statement apply to a mobile boundary?

**Profile connection:** P01, Axes 3 and 7. Record matter transport and open exchange across the defined volume. Use a stock–flow balance, not a graph topology metric.

**Check:** Starting stock 10 units, net rate is 4 units/min, final stock 18 units under constant flows. A crossing-edge share of 2/(2+6) = 0.25 is a separate network descriptor, not the stock's derivative or a measure of how quickly disturbances propagate.

**Failure test:** If the boundary moves, use flow relative to its motion. If the stock is a chemical species, identify the actual source term; total mass and a species' mass need not have the same source. Need boundary, fluxes, measurement interval, storage and uncertainty before applying to a real basin.

### MS-02 — Connectivity and model reduction

**Question:** Do equally dense graphs necessarily have equal connectivity? Can an aggregate conceal internal state?

**Profile connection:** P11 motivates topology questions; Axis 6 and Axis 9 separate connectivity pattern from complexity, and Axis 5 requires a test for model closure.

**Check:** Two simple directed four-node graphs each have six edges, density 0.5. One is a bidirectional path with all four nodes reachable; one is a bidirectional triangle with an isolated fourth node. For an undirected two-node graph with edge weight 3, Laplacian eigenvalues are 0 and 6. On the aggregation side, microstate A=(1,0) and B=(0,1) both have total 1. Under rates −x1 and −2x2 the totals initially change at −1 and −2. The total alone is not a closed dynamic state.

**Failure test:** Same density is not proof of the same connectivity, coupling, resilience or capacity. A coarse quantity can be useful for accounting while being inadequate for prediction. Need actual edges, directions, weights, failure model, loads and a tested closure condition for a particular grid or other network. No actual grid or outage is modeled.

### MS-03 — Reliability, tail risk and availability

**Question:** Does an additional path necessarily make delivery reliable enough? Are average loss and tail loss interchangeable?

**Profile connection:** P05/P06 and P11 motivate reliability as a concern (Axis 12); Axis 7 dependencies and common causes govern the choice of model.

**Check:** Two fictional components each survive a specified mission with probability 0.9. Under independent failures, required-series success is 0.81, at-least-one success is 0.99. If failures are perfectly shared, at-least-one success is only 0.9. For a separate repairable example, 100 h uptime and 5 h downtime imply long-run availability 100/105 under the stated renewal convention; no mission reliability follows without lifetime distribution. For a distinct loss example with 95% mass at zero and 5% at 100, average loss 5 differs from CVaR at 90%, which is 50.

**Failure test:** A product formula is not justified when shared supply, switching, load-sharing or repair dynamics matter. Need actual success logic, horizon, dependencies, distributions and consequence definition. The values are not TCP or grid reliability estimates.

### MS-04 — Measurement, identification and uncertainty

**Question:** Can knowing a variable establish which parameters caused it?

**Profile connection:** P02, P07 and P09 distinguish measurement process from measured system; Axis 13 separates state and parameter recovery.

**Check:** Take two hypothetical state components, position and velocity, with position derivative equal to velocity. A noiseless position sensor produces an observability matrix with rows (1,0) and (0,1), rank two. If dynamics instead give zero derivative, the same sensor supplies no velocity information in that model. In a different model, a response depends on (a+b)u; parameter pairs (2,3) and (1,4) agree for all u and cannot be individually identified from these observations. For a separate linear sum with input variances 4 and 9 and covariance 2, output variance is 17, not 13.

**Failure test:** Rank is not numerical conditioning, inferable does not imply reliable identification, and calibrated parameters do not establish causality. Need actual measurement model, noise, sampling, interventions where justified and an intended-use validation criterion.


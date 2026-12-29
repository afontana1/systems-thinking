# Reading the mathematics without advanced mathematical training

[Home](systems-taxonomy.md) · [Condensed reference](condensed.md) · [Part II — Axes](part-2-axes/intro.md)

Mathematics in this taxonomy expresses particular relationships precisely. It supports a classification or analysis; it is not the test of whether a reader understands what a system is. You can first read the intuition, interpretation and worked example in any axis, then return to the equation. Use this short guide when an unfamiliar symbol or operation interrupts your understanding.

## First ask what kind of statement you are reading

| Kind of formalism | What it tells you | Example in the taxonomy |
|---|---|---|
| Representation or definition | What information is included and how it is arranged | [Constituent type sets](part-2-axes/layer-a-identity/02-composition-and-substrate.md#multiple-constituent-types) |
| Bookkeeping or balance relation | How quantities must be accounted for under specified conventions | [Conserved-resource balance](part-2-axes/layer-a-identity/03-function-purpose-capability.md#conservation-and-resource-balance) |
| Dynamical model | How a state or output is predicted to evolve, subject to the model and initial conditions | [Control-loop dynamics](part-2-axes/layer-b-characteristics/10-control-and-governance.md#closed-loop-error-correction-and-dynamics) |
| Criterion or theorem | What conclusion follows if the specified mathematical assumptions hold | [Graph connectivity](part-2-axes/layer-b-characteristics/06-architecture-and-topology.md#graph-connectivity-through-the-laplacian) |
| Requirement | What should hold to satisfy a specified criterion; not a claim that it already holds | [Statistical capability](part-2-axes/layer-a-identity/03-function-purpose-capability.md#conditional-statistical-capability) |
| Diagnostic or statistic | A measurement of one specified attribute of a representation or distribution | [Graph density](part-2-axes/layer-b-characteristics/09-complexity-and-emergence.md#directed-graph-density) |
| Optimization or normative rule | What alternatives are compared or permitted under stated objectives and constraints | [Delegation rule](part-2-axes/layer-b-characteristics/10-control-and-governance.md#authorization-within-a-domain-of-delegation) |

Always ask whether the statement concerns the real system, a scoped model of it, an observable, an intended requirement or an assertion supported by evidence.

## A compact notation reference

| Expression or symbol | Read it as | Small example |
|---|---|---|
| $x$, $x_i$, $x_t$ | A quantity, indexed member or time-specific value | $x_2$ might be stock in store 2; $x_t$ stock at time $t$. |
| $(a,b,c)$, $\{a,b,c\}$ | An ordered tuple, or a set whose order is immaterial | (source, destination, time) is a tuple; kinds assigned to one element may form a set. |
| $\in$, $\subseteq$, $\mathcal P(K)$ | Belongs to, is a subset of, collection of all subsets | If $K$ contains physical and digital, its power set has four subsets including the empty subset. |
| $A\times B$ | All ordered combinations from two sets (when $A,B$ are sets) | Two actors and three rights admit six actor/right pairs before actual assignments are selected. |
| $f(x,u)$, $f:A\to B$ | Apply a rule to inputs; a mapping from one domain to another | $f(x,u)=x+u$ returns 7 when $x=4,u=3$. |
| $\sum$, $\prod$ | Add all indexed terms; multiply all indexed terms | $2+3+4=9$; $2\times3\times4=24$. |
| $x_{t+1}$, $\dot x$, $\Delta x$ | Next state; instantaneous time derivative (rate); finite change | A stock rises from 10 to 13 in 1 hour: the change is 3 and the average rate 3/hour. |
| $\int_a^b f(s)\,ds$ | Accumulate a possibly varying quantity over an interval | A constant 4 litres/min over 3 minutes accumulates 12 litres. |
| $X=Hx$ | Matrix applied to a vector | Weights $(1,1)$ applied to stocks $(3,5)$ give total 8. |
| $\lVert x\rVert$ | Size of a vector according to a chosen norm | Ordinary Euclidean length of $(3,4)$ is 5. |
| $\Pr(H)$, $\Pr(A\mid B)$ | Probability of an event; probability of A given B | In comparable conditions where B occurred 20 times and A also occurred 5 times, the empirical conditional fraction is 0.25. |
| $\mathbb E[X]$ | Expected value: probability-weighted average | Equal probabilities of 0 and 10 give an expectation of 5, even if neither outcome is 5. |
| $\log$, $\exp$ | Logarithm (exponent needed for a given base); exponential | The natural log of $e^2$ is 2; $\exp(2)=e^2$. |
| $\lim_{t\to\infty}$ | Behavior approached as time increases without bound | A decaying state may approach zero without ever exactly reaching it at finite time. |
| $\approx$, $\ll$ | Approximately equal; much smaller than | The tolerance or scales must be justified, not inferred from these signs. |
| $\land$, $\Longleftrightarrow$ | Both conditions; if and only if | A permission can require being inside a scope and selecting an allowed action. |
| $\min$, $\inf$ | Smallest attained value; greatest lower bound | Positive numbers have infimum zero but no smallest positive member. |
| $\frac{a}{b}$ | Divide $a$ by $b$ | 6 out of 12 possibilities gives 0.5, provided the denominator is nonzero. |

The same letter can mean different things in different equations. For instance, $R$ may denote a relation set, a reference-related quantity or reliability; $D$ may denote a design structure matrix, a disturbance or a relation; $K$ may denote a vocabulary or a controller. Follow the local symbol definitions, not a presumed global dictionary. Subscripts can denote time, constituents, relation type, or other indices. They do not automatically denote multiplication.

## A practical reading sequence

1. State the question in ordinary language: what is being represented, predicted, tested, counted or optimized?
2. Identify which quantities are known, chosen, measured, uncertain or computed; check their units, time and system boundary.
3. Read the mathematical operations as action verbs: collect, add rates, multiply probabilities, average, compare, or select.
4. Follow the small example; alter a value and see what changes, while holding the stipulated assumptions fixed.
5. Ask whether the necessary assumptions hold for the actual inquiry. Look for evidence, model error, failed conditions, and excluded outcomes.
6. Revisit the classification hierarchy. A formalism may inform a claim but typically does not define an exclusive classification or a universal threshold.
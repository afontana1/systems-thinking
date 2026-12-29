# Axis 8. Dynamics and mathematical behavior

[Home](../../systems-taxonomy.md) · [Condensed reference](../../condensed.md) · [Part II](../intro.md) · [Bibliography](../../part-5-references/23-bibliography.md) · [Glossary](../../part-5-references/24-glossary.md) · [← Previous](07-boundary-and-coupling.md) · [Next →](09-complexity-and-emergence.md)

[Facet contracts](../../part-4-ontology/semantics/facet-contracts.md#axis-8) · [Cross-axis review](../../part-4-ontology/semantics/cross-axis-review.md#axis-8) · [Mathematics reading guide](../../reading-the-mathematics.md)

---

**Question:** *How does the system's state evolve and how should that evolution be represented?*

**On this page**

- [Conceptual introduction](#conceptual-introduction)
- [Scope and distinctions](#scope-and-distinctions)
- [Classification hierarchy](#classification-hierarchy)
- [Mathematical foundations](#mathematical-foundations)
- [Analytical implications and related axes](#analytical-implications-and-related-axes)
- [Worked classifications](#worked-classifications)
- [Common misconceptions](#common-misconceptions)
- [Minimum classification record](#minimum-classification-record)
- [References](#references)

**Classification facets:** [8.1 Time and state evolution](#81-time-and-state-evolution) · [8.2 Linearity and nonlinearity](#82-linearity-and-nonlinearity) · [8.3 Predictability/uncertainty](#83-predictabilityuncertainty) · [8.4 Dynamical regime](#84-dynamical-regime) · [8.5 Memory and delay](#85-memory-and-delay)

## Conceptual introduction

Dynamics concerns change. Knowing the arrangement of a system tells us something about what may happen, but not necessarily how its condition develops over time. Two reservoirs built to the same design may exhibit quite different water levels because of initial storage, inflows, outlet controls, and disturbances. A diagram of a hospital tells us little about how a waiting queue grows as patients arrive at irregular times. Dynamics provides ways of describing the unfolding behavior rather than only the arrangement.

A **state** is a summary of the system's condition sufficient, within the chosen model, to determine its possible future evolution when the relevant inputs, parameters, and uncertainty law are supplied. For a well-mixed tank, water volume and temperature might be useful state variables. A richer inquiry may need chemical concentrations or actuator positions as additional states. A state is not necessarily a directly measured quantity, nor a complete inventory of every detail in the referent. An **input** is an influence supplied to the model (e.g. a valve command or inflow); a **disturbance** is an influence that interferes with expected behavior or has not been deliberately selected; a **parameter** is a value characterizing the modeled mechanism (e.g. a flow coefficient). An **output** is a quantity that the model delivers for observation or analysis. A **trajectory** is the sequence or path of states as time progresses.

Different questions call for different descriptions. One can estimate the average capacity of a railway without modeling each train movement, represent arrivals at stations as distinct events, or model train motion through differential equations. None of these representations is the entire railway. The choices of time resolution, state variables, inputs and validity domain determine what can be inferred.

## Scope and distinctions

Time representation, linearity, uncertainty, event structure, stability, and memory are independent aspects. A deterministic model can be nonlinear, discrete-time, and chaotic at once; a stochastic system description can be linear and stable in a specified probabilistic sense. An aircraft which is nonlinear in a large maneuver may admit a useful local linear approximation near cruise. The adjective must identify the model family and operating regime, not an unqualified essence of the referent.

Axis 6 characterizes arrangement, Axis 7 interaction with the environment, Axis 9 sources of collective complexity/adaptation, Axis 10 decision-making and regulation, Axis 11 change of composition or identity, and Axis 13 the information and uncertainty available to establish claims. Dynamics can inform all of these without replacing their questions. In particular, nonlinear behavior does not imply complexity or chaos, and state stability is not a guarantee of stakeholder-defined safety or resilience.

Some compound Level 3 descriptors join concepts requiring separate qualifications in a rigorous profile (e.g. static/equilibrium, stable/convergent, unstable/transient). The explanations mark these distinctions rather than treating the terms as synonyms or silently splitting the existing controlled vocabulary.

**Cross-axis consistency.** Interpret a deterministic/stochastic/set-valued label as a representation choice; strategic agency is a distinct modeling aspect that can coexist with any of these. Epistemic or scenario uncertainty (13.4) is not necessarily process randomness. Equilibrium is a regime or approximation (not time discretization); an attracting trajectory may have transients or oscillate. Do not infer instability from a transient, or nonstationarity from switching without a specified law and time convention. See the [facet contracts for Axis 8](../../part-4-ontology/semantics/facet-contracts.md#axis-8) and [cross-axis comparisons](../../part-4-ontology/semantics/cross-axis-review.md#axis-8).

## Classification hierarchy

**Level 1: Dynamics and mathematical behavior**

### 8.1 Time and state evolution

This facet asks how time and change are represented. Time may be omitted for a fixed-view analysis, represented as a continuum, sampled at regular or specified instants, or advanced to the next relevant event. The state space (continuous-valued or discrete-valued states) is a separate question from the representation of time. Many practical models combine descriptions. Select a time/state resolution compatible with the phenomena and intended decisions; an hourly model cannot capture millisecond fluctuations without explicit treatment of their effect.

#### 8.1.1 Static/equilibrium

**Definition.** Static representation omits time evolution; equilibrium is a state unchanged under specified dynamics and inputs. Qualify separately.

A static model does not represent the evolution of its variables through time. It may describe a snapshot, a relationship among quantities under fixed conditions, or an operating point. An equilibrium of a dynamical model, in contrast, is a state that remains unchanged under specified constant conditions and in the chosen frame of representation. A constant water level with equal inlet and outlet flows illustrates equilibrium of the level variable, even though water is continually exchanged. A snapshot of a reservoir during a flood is static as a representation, but the real level need not be at equilibrium.

State explicitly whether time is omitted for the purpose of analysis or the model predicts no state change under the declared inputs. If claiming equilibrium, specify the state variables, input conditions, and tolerance. Do not infer absence of activity, equilibrium of unmodeled processes, or stability under perturbation.

#### 8.1.2 Continuous-time

**Definition.** Model specifies evolution on a continuous time domain; state trajectories may include jumps if modeled.

Continuous-time models use a time variable that can take any real-valued instant in the modeling interval. Differential equations often express a state variable's instantaneous rate of change, such as the temperature of a body cooling in a room or fluid pressure evolving over seconds. In an ordinary smooth differential-equation model, the state trajectory varies continuously; continuous-time descriptions can also contain jumps or events if the equations allow them.

Use this descriptor when the model specifies evolution between sample instants; identify the time domain and state representation. A digital computer may approximate continuous-time equations with numerical time steps, without changing the mathematical time domain of the intended model. Continuous time is not synonymous with a continuous-valued state, nor does it imply physical quantities are always smooth.

#### 8.1.3 Discrete-time

**Definition.** State updates at specified time indices (often regularly sampled); underlying process need not be discrete.

A discrete-time description represents state updates at successive time indices, commonly at fixed intervals. A warehouse model might calculate inventory each week from the previous week's inventory plus deliveries minus orders. The model may also use explicitly scheduled unequal update times. Quantities between updates are not necessarily represented and the underlying processes may be continuous.

Document the step size, sampling or update convention, state variables, and mechanisms ignored between updates. A discrete-time model can have real-valued states, such as sampled temperature. If rapid dynamics materially affect the decision, a coarse sampling interval may conceal those changes. Do not confuse regularly sampled updates with event-driven state transitions at arbitrary arrival times.

#### 8.1.4 Discrete-event

**Definition.** Relevant discrete state changes at events such as arrivals or completions; event time may be continuous.

A discrete-event description tracks changes triggered by events such as arrivals, departures, completions, failures, or repairs. Time may be real-valued and the interval between events may vary. For a queue, the number of waiting customers changes at arrivals and service completions; a simulator can advance from one such event to the next instead of evaluating each tiny time step.

Name the event types, scheduling logic, priorities or simultaneous-event treatment, state changes, and timing assumptions. In a pure discrete-event abstraction, the modeled discrete state is held between events (while clocks or event times may advance); a model with substantive continuous dynamics between events belongs to a hybrid description. Events can be scheduled or stochastic. Discrete-event does not imply the underlying people, machines, or time are physically discrete.

#### 8.1.5 Hybrid

**Definition.** Combines continuous evolution with discrete mode changes and/or reset events.

A hybrid model combines continuous evolution with discrete modes or transitions that can change the governing equations or update the state. A thermostat-controlled room evolves continuously in temperature while the heater switches between on and off; an elevator moves continuously while its door and dispatch logic change discrete modes. The interaction of the two descriptions is often essential.

Identify the continuous states, discrete modes, conditions triggering transitions (guards), state updates/resets, and behavior at simultaneous or rapidly repeated transitions. A continuously sampled signal alone is not enough to demonstrate that hybrid modeling is needed; the mode changes must matter to the inquiry. Purely discrete event models with no relevant continuous state may be sufficient elsewhere.

![A discrete mode transition with a continuous state trajectory and mode-dependent evolution.](../../img/axes/09-hybrid-dynamics.png)

*Figure 9. A stylized hybrid trajectory, not measured data: a continuous state may evolve while a discrete mode changes its governing dynamics.*

### 8.2 Linearity and nonlinearity

Linearity concerns the mathematical relationship between changes in inputs and states and their effects. The principle of **superposition** means that for a linear mapping, the response to a sum of contributions is the sum of their individual responses, and scaling an input or state scales its contribution to the response by the same factor. With suitable initial-state and input comparisons, this permits decomposition and combination of responses. A linear model can nonetheless have time-varying coefficients, be interconnected, or contain linear feedback. Nonlinearity changes how effects combine and often requires attention to operating regime, interactions, and thresholds.

#### 8.2.1 Linear/affine approximation

**Definition.** Linear map obeys superposition; affine includes an offset; local linearization holds only within its stated approximation range.

A linear dynamics or output mapping satisfies superposition under its specified domain. An affine mapping has a linear part plus a constant offset, such as $y=ax+b$; differences about a suitable reference can obey the linear part even when the absolute map does not. Near an operating condition, smooth nonlinear systems may be approximated by such mappings. A small change in a mechanical spring's extension within a linear elastic range may approximately double the incremental force when that extension doubles.

State whether the model is assumed exactly linear, affine, or a local approximation in deviations from a reference. Record the operating neighborhood, error tolerance, and supporting comparisons. Linearity does not imply straight-line trajectories in time: linear dynamic systems can exhibit exponential growth/decay and oscillation. A successful local linear model does not prove global linearity.

#### 8.2.2 Nonlinear

**Definition.** Modeled contributions fail to obey superposition over the stated domain, e.g. saturation or nonlinear interactions.

A nonlinear model does not obey superposition globally over the specified domain. Doubling an input may produce less, more, or qualitatively different effects, and combined influences can interact. A valve may saturate at fully open, a reaction rate may depend on products of concentrations, or a queue's delay may grow sharply as capacity is approached. Saturation, thresholds, nonlinear state-dependent interactions, and nonlinear feedback are common mechanisms. Feedback alone is not sufficient to imply nonlinearity; linear feedback models are possible.

Identify which relationship is nonlinear, the relevant operating range, and how the nonlinearity affects the analysis. Nonlinearity does not establish instability, chaos, or unpredictability: a nonlinear system can have stable equilibria and highly predictable behavior under stated conditions.

#### 8.2.3 Piecewise linear/nonlinear

**Definition.** Different expressions apply over declared regions or regimes, potentially yielding globally nonlinear behavior.

A piecewise model uses different expressions for different regions of state, input, or operating conditions. For example, an actuator may follow an approximately proportional command within its travel limits and a constant saturated value beyond them. Each region may have simple, locally linear or nonlinear dynamics even when the combined model is nonlinear.

Specify region boundaries, switching rules, applicable equations, and whether continuity or a state reset is required at transitions. Piecewise representation can approximate more complicated mechanisms; it does not establish that the real mechanism is literally discontinuous. If transitions introduce discrete modes alongside substantive continuous evolution, hybrid description may also apply; a piecewise static mapping by itself is not necessarily a hybrid dynamical model.

### 8.3 Predictability/uncertainty

This facet asks how the model represents what can happen next. Distinguish a fixed evolution law under known conditions, variability represented by probabilities, possibilities bounded without probabilities, and behavior contingent on decisions or responses of agents. These alternatives can overlap: a stochastic game includes both probabilistic outcomes and strategic choices. Distinguish the state-evolution mechanism, observation process, inputs, and uncertainty about them; a deterministic model of mechanism can be used with uncertain initial states, parameters, or measurement noise.

#### 8.3.1 Deterministic model

**Definition.** Well-posed evolution yields the same trajectory for the same complete modeled initial state, inputs and parameters.

Given the same complete modeled initial state, specified inputs, parameter values and relevant conditions, a well-posed deterministic evolution law produces the same trajectory. An idealized pendulum governed by fixed equations, with known initial position and velocity, is an example. Determinism refers to the mathematical mapping, not the analyst's ability to accurately measure or calculate every quantity.

Identify the deterministic part and any uncertain inputs, parameters, or observations. Deterministic models may be hard to forecast because initial conditions are uncertain, the computation is demanding, or the dynamics are sensitive. Do not infer perfect practical predictability or absence of all disturbances.

#### 8.3.2 Stochastic model

**Definition.** Explicit probability law for specified variability or uncertainty in state, input, transition, parameters or observations.

A stochastic model explicitly represents a quantity or transition by a probability law. For a queue, future passenger arrivals may be modeled by an arrival-process distribution. Conditional on the current queue state, different future arrival sequences and waiting times can occur under the model. Forecasts may report a distribution or event probability rather than a single path.

State where probabilities enter (initial state, process disturbance, transition, parameter or observation), their assumed law, dependencies and empirical basis. A noisy sensor does not imply that the underlying mechanism is stochastic; the observation model may be stochastic while dynamics are deterministic. Conversely, using a deterministic approximation of a variable process does not show the variability is absent.

#### 8.3.3 Set-valued/interval-uncertain

**Definition.** Unknown values or possible trajectories represented by admissible sets without requiring probabilities.

A set-valued or interval representation specifies admissible values or trajectories without requiring a probability law. An engineer may only know that a resistance lies between two tolerance limits, or that demand stays within a stated design envelope; each allowed value or input sequence produces possible outcomes. The model can ask whether an output remains acceptable across all admissible conditions.

Record the bounds or set structure, whether values vary over time or are fixed unknowns, dependencies among uncertain quantities, and evidence supporting the bounds. An interval is not a uniform distribution; worst-case and probabilistic statements answer different questions. If the assumed set excludes plausible conditions, a claimed guarantee is not justified outside it.

#### 8.3.4 Strategic/adversarial

**Definition.** A model represents agents choosing actions in response to others, incentives, information or opposing goals; strategic assumptions can coexist with deterministic, stochastic or set-valued representations.

Strategic models account for agents that choose actions in response to others, incentives, goals, expectations, or constraints. A market participant may change its decision when prices or competitors' behavior change; a utility's customers may alter consumption in response to tariff forecasts. An adversarial model considers actions chosen to frustrate a goal or exploit weaknesses, as in a defensive analysis of cybersecurity.

Identify decision-makers, available actions, information, objectives (if known or hypothesized), rules, and relevant time/order assumptions. Agent models can be deterministic, stochastic, or set-valued; strategic behavior is not equivalent to random noise. An assumed worst-case opponent strategy is a scenario, not evidence that real actors have adopted it.

### 8.4 Dynamical regime

This facet characterizes how trajectories behave under stated conditions. The key questions include what happens after a perturbation, whether behavior repeats, whether deviations grow, and whether the governing mechanism changes. A **perturbation** is a specified displacement or disturbance from a reference behavior; an **equilibrium** is unchanged under the reference dynamics; an **attractor** is a set or regime toward which appropriate nearby trajectories tend. The terms stable, convergent, transient, and chaotic are technical concepts and should not be used merely as synonyms for predictable, good, changing, or disordered. Classification may vary with initial conditions, perturbation size, model, and horizon.

#### 8.4.1 Stable/convergent

**Definition.** Stability concerns remaining near a reference under small perturbations; convergence concerns tending toward it. Qualify separately.

In a common dynamical sense (Lyapunov stability), sufficiently small perturbations from an equilibrium remain small for all subsequent time under the stated dynamics. Convergence adds a stronger claim that the perturbed state tends toward the equilibrium or another specified attracting object as time increases. For a damped mechanical oscillator, displacement may decay toward rest. An ideal undamped oscillator can remain close to its equilibrium under small initial perturbations while continuing to oscillate rather than converging.

State which stability notion, reference, perturbation domain, and convergence test are intended; do not treat stable and convergent as synonyms. Local asymptotic stability combines stability and attraction near an equilibrium, not automatic recovery after arbitrary disruption. Stochastic stability notions require their own probabilistic definitions. Neither stability nor convergence automatically establishes correct, safe, or desirable behavior.

#### 8.4.2 Oscillatory/cyclic

**Definition.** Recurring or oscillatory trajectories; state period, driving mechanism and stability if known.

Oscillatory or cyclic behavior involves recurring variation or repeated trajectories, such as a pendulum's motion, seasonal storage changes, or a repeated operational duty cycle. A periodic trajectory repeats after a fixed interval; real oscillations may be damped, irregular, or externally forced. Cyclic operation can coexist with a well-defined mode structure.

Describe the recurring variables, period or range of timescales, amplitude, driving mechanism if known, and observed duration. Distinguish a recurring pattern from a confirmed autonomous periodic orbit. Oscillation may be desirable, stable, damped, growing, or noise-driven; the observation of repeated variations does not establish instability or chaos.

#### 8.4.3 Unstable/transient

**Definition.** Instability fails a specified stability property; a transient is an evolving response and can occur in a stable system. Qualify separately.

Instability concerns failure of a stated stability property, for example when arbitrarily small deviations from an equilibrium can leave a prescribed neighborhood. A transient is the evolving part of a response following an initial condition, input change, or disturbance, before a longer-term behavior is reached (if one is reached). A tank whose level returns gradually to its target after a step change has a transient despite being stable; an unstable equilibrium may exhibit deviations that grow. A rapid transient alone does not prove instability.

Use the compound descriptor only with an explicit qualification of **unstable** versus **transient** and the applicable model, reference, conditions and evidence. Short finite observations may reveal growing deviations but do not prove asymptotic instability in every regime. The distinction is a candidate for separate controlled descriptors in a subsequent ontology revision; no new code is assigned in this pilot.

#### 8.4.4 Chaotic

**Definition.** Deterministic irregular dynamics with sensitive dependence under a stated formal criterion and regime; noise or sensitivity alone does not establish chaos.

Deterministic chaos refers to a mathematically specified kind of irregular behavior in certain deterministic dynamical systems, commonly involving sensitive dependence on initial conditions within an applicable bounded or recurrent regime. Two very similar initial states can separate rapidly, so forecasts of a particular trajectory become difficult despite a fixed evolution law. The precise definition and diagnostic depend on the dynamical setting; positive perturbation growth alone, especially on a finite interval, does not establish chaos.

State the deterministic model, attractor or relevant invariant dynamics if applicable, diagnostic method, operating regime, and evidence. Weather provides an intuitive setting for limited trajectory forecast horizons; an irregular observed time series by itself could also reflect noise, switching, omitted inputs or measurement error. Do not equate nonlinearity, disorder, complexity or practical unpredictability with proven deterministic chaos.

#### 8.4.5 Regime-switching/nonstationary

**Definition.** Regime switching changes mode rules; nonstationarity changes relevant laws/statistics over time. Qualify separately.

Regime-switching descriptions use different mechanisms or parameters depending on a mode or transition: a power system under normal operation, islanded operation, or restoration may require different equations. Nonstationarity is a statistical or modeling property in which the relevant law (or specified statistics) changes over time; a long-term change in typical demand may invalidate a distribution estimated under an earlier regime.

State whether changes are discrete mode transitions, gradual parameter drift, changes of the observation distribution, or another form of nonstationarity, and document the evidence and transition rules. A stationary stochastic regime-switching model is possible; likewise, a deterministic time-varying system may change without abrupt mode transitions. These are not synonyms. A stable regime does not guarantee stability under repeated switches.

![Illustrative perturbation responses: convergence, bounded oscillation, growing deviation and a transient following change.](../../img/axes/08-dynamic-regimes.png)

*Pilot Figure 8-A. Idealized trajectories relative to a reference. The decaying transient in a convergent system is not evidence of instability; bounded oscillation illustrates why stability need not imply convergence. A trajectory sketch illustrates concepts but cannot prove stability over all admissible perturbations.*

### 8.5 Memory and delay

This facet asks whether the state representation contains sufficient information about the past to predict future evolution or whether additional history is required. The issue concerns the *chosen state*, not an absolute assertion about whether the system retains any physical history. A material's damage history, a customer's prior experience, and an in-transit order may all influence behavior beyond immediately measured outputs. Including suitable internal variables can sometimes summarize relevant history and restore a Markov formulation.

#### 8.5.1 Memoryless/Markov under chosen state

**Definition.** Conditional future law depends on chosen complete state and inputs, without additional past history.

A Markov model expresses the distribution of future evolution, conditional on the current state and relevant supplied inputs, without additionally conditioning on the full prior state history. For a deterministic model, the current complete modeled state and input law determine future evolution under the model. A vehicle's current position and velocity may suffice for a simple motion law, whereas position alone may not.

State the chosen variables, conditioning information, input assumptions and predictive horizon; assess whether past trajectories provide additional relevant information. Markov does not mean independent outcomes at successive times, nor absence of physical stored history. For a system with memory, an expanded state may include memory variables. The word memoryless here refers to the conditional model property, not necessarily an instantaneous input–output map without dynamics.

#### 8.5.2 Delayed/history-dependent

**Definition.** Current representation needs explicit lagged states, inputs, accumulation, hysteresis or other relevant history.

A history-dependent description needs information beyond the currently specified state, such as past states, inputs, accumulated wear, lagged information, hysteresis, or experience. A production order made now may only change deliveries days later; two materials with the same current applied load may respond differently because of prior loading. A delay can lead to overshoot or oscillation when corrective action responds to outdated conditions.

Identify the relevant historical variables, delay duration or distribution, initial history, and how the past influences the present. A fixed transport delay is one mechanism; hysteresis and learning need not be represented by a single fixed delay. Test whether augmenting the state captures enough history, or whether an explicit memory model is needed. Distinguish delay-induced behavior from uncertainty in the timing of future external events.

### Classification guidance

| Dimension | Record the distinction | Compatible descriptions |
|---|---|---|
| Time | Static versus equilibrium; time grid; event or mode structure | Continuous motor state with discrete dispatch events |
| Linearity | Exact linearity, affine part or approximation; regime/error | Locally linear while globally nonlinear with saturation |
| Uncertainty | Mechanism, input, parameter and observation uncertainty separately; strategic behavior if present | Deterministic mechanical law with probabilistic demand |
| Regime | Reference, perturbations, stability definition, horizon, mode changes | Stable periodic oscillation, or stable response containing transients |
| Memory | Chosen state and conditioning information; delay/history mechanism | Markov after augmenting the state with a delay approximation |

Do not infer any of these descriptors from the others. Classify a specified model and operating regime; for empirical assertions about the referent, explain what evidence establishes the modeled property.

## Mathematical foundations

The following model families use eight display formalisms. They encode different relationships, not competing universal definitions. Each example illustrates how to read the equations and relate them to classification without requiring their full solution.

### Continuous-time state-space model

A state-space representation organizes dynamics into two relationships: one predicts how the internal state changes; another predicts what can be observed or computed from it. For a tank, the first might describe the changing water level under inflow and drainage, and the second might describe the reading delivered by a level sensor.

<a id="axis-08-formula-01"></a>

$$
\dot{x}(t)=f\bigl(x(t),u(t),t;\theta\bigr),\qquad y(t)=g\bigl(x(t),u(t),t;\theta\bigr)
$$

Here $x(t)$ is the state (possibly a vector of several variables), $\dot{x}(t)$ its instantaneous rate of change, $u(t)$ the supplied input, $t$ time, and $\theta$ parameters. The function $f$ specifies the evolution law; $g$ maps state, input, time, and parameters to an output $y(t)$. An output can be a subset of state variables or a quantity computed from them.

**Read it aloud:** at this instant, the current state, input, time, and model parameters determine the rate through $f$; the observation or output is separately determined through $g$.

**Worked example.** A tank with a cross-sectional area of 10 square meters receives 3 cubic meters/minute and discharges 1 cubic meter/minute at a particular operating point. If water level is the state, the modeled instantaneous level change is 0.2 meters/minute. A sensor calibrated in centimeters reports the current level multiplied by 100. The rate law and output relation therefore describe different things. If the outlet flow changes with level, the calculated rate will change as the level changes.

**Use and limits.** A solution also requires an initial state and specified input law or trajectory, with assumptions ensuring well-posed evolution. The choice of state must capture the relevant mechanisms and time horizon. An ordinary derivative model does not automatically represent abrupt resets, random transitions, or history dependence; use appropriate extensions when required.

### Linear time-invariant approximation

A linear state-space model specifies the instantaneous rate as a weighted sum of state components and inputs. If the weights do not change with time, it is time-invariant. This makes it possible to separate contributions and apply algebraic and stability methods in the appropriate domain.

<a id="axis-08-formula-02"></a>

$$
\dot{x}(t)=Ax(t)+Bu(t),\qquad y(t)=Cx(t)+Du(t)
$$

| Symbol | Interpretation |
|---|---|
| $A$ | Matrix of how current state variables contribute to their rates of change |
| $B$ | Matrix of how input variables contribute to state changes |
| $C$ | Matrix mapping state to measured or reported outputs |
| $D$ | Matrix representing a direct input contribution to the output |

A matrix is an organized array of coefficients: multiplying it by a vector combines the entries using the weights in its rows. For a single-state, single-input example the matrices reduce to numbers.

**Worked example.** Let $x$ denote the temperature deviation from a reference in degrees Celsius and $u$ the net heating input in degrees Celsius/minute. If $A=-0.2$ per minute, $B=1$, $C=1$ and $D=0$, at $x=5$ degrees and $u=0$ the instantaneous temperature deviation changes at -1 degree/minute and the sensor output is 5 degrees. As the deviation shrinks, the cooling contribution shrinks. The local model predicts decay toward zero under zero input, not a straight-line temperature trajectory.

**Use and limits.** The matrices need compatible units and dimensions. Constants may be specified by known physics, estimated, or obtained by local linearization. The absence of a constant offset assumes a suitable reference or an exactly linear model; affine forms require separate treatment. A linear model near an operating point does not establish globally linear physical behavior.

### Stochastic discrete-time transition

The preceding deterministic examples give a unique next evolution when conditions are fixed. A stochastic transition model represents possible next states and their probabilities, conditional on the information assumed sufficient to characterize the transition.

<a id="axis-08-formula-03"></a>

$$
P(x_{t+1}\mid x_t,u_t,\theta)
$$

$P(\cdot\mid\cdot)$ denotes a probability law conditional on the quantities after the vertical bar. $x_t$ is the state at the current step, $u_t$ the known or selected input, and $\theta$ the specified parameters. The expression represents a distribution over possible next-state values $x_{t+1}$, not the probability of a single unspecified event. It may be implemented with probability masses, densities or a transition kernel, depending on the state space.

**Worked example.** In an illustrative one-minute queue model, there are three waiting customers and exactly one completes service during the next minute. Assume the number of arrivals is zero with probability 0.6 or one with probability 0.4. The next queue size is therefore two with probability 0.6 and three with probability 0.4. These probabilities are stipulated, not empirical claims.

**Use and limits.** Probabilities must be normalized and the transition model must reflect relevant history or latent variables. The conditioning expresses a Markov assumption under the chosen state if no additional history matters once that state and inputs are supplied. Unknown parameters or a noisy observation model require distinct uncertainty treatment; the transition law is not a guaranteed outcome.

### Hybrid dynamics with modes and events

A thermostat example has a continuous temperature state and a discrete mode specifying whether heating is on. Each mode changes the rate of warming or cooling. A transition event changes which rule governs the temperature; the room's temperature need not jump when the mode changes.

<a id="axis-08-formula-04"></a>

$$
\dot{x}=f_q(x,u),\qquad q^+=\Delta(q,x,u)\ \text{at specified transition events}
$$

$x$ is the continuous state, $q$ the discrete mode, $f_q$ the rate law associated with mode $q$, and $u$ the input. The superscript $+$ denotes the value immediately following an event (not addition). $\Delta$ specifies the mode update using the prior mode, state, and supplied input at the specified events.

**Worked example.** A model uses 'heater off' and 'heater on' modes. While off, room temperature falls toward the surrounding temperature. At a lower threshold, the switch turns on, and the temperature thereafter follows a heating law. At an upper threshold, the heater turns off. The thresholds determine the event times, which are generally unequal. A single rate law with no mode information cannot describe this switching unless the mechanism is otherwise encoded.

**Use and limits.** The model must specify valid flow conditions, guards triggering mode transitions, priority when events coincide, and any instantaneous changes. Hysteresis (separate on/off thresholds) can avoid rapid switching in the idealization. The equations identify a model family, not a proof that the switch is safe or that mode transitions happen at assumed times.

### Local linearization and the stability test

Nonlinear equations may be difficult to analyze directly. A **local linearization** approximates changes near a reference point by the slopes of the nonlinear rate law with respect to state and input. This is analogous to approximating a curved road by its tangent over a short segment. The approximation is intended for small deviations, not an entire trajectory that may move far from the reference.

The linearization of a differentiable nonlinear dynamics model $\dot{x}=f(x,u)$ near $(x^\ast,u^\ast)$ is:

<a id="axis-08-formula-05"></a>

$$
\delta\dot{x}\approx A\,\delta x+B\,\delta u,\qquad
A=\left.\frac{\partial f}{\partial x}\right|_{(x^\ast,u^\ast)},\quad
B=\left.\frac{\partial f}{\partial u}\right|_{(x^\ast,u^\ast)}.
$$

Here the star denotes the reference values, $\delta x=x-x^\ast$ and $\delta u=u-u^\ast$ are small deviations, and $\approx$ means an approximation. The derivative matrix $\partial f/\partial x$ (a Jacobian) collects how each component of the rate law changes when each state variable changes slightly with other variables held fixed. Similarly $\partial f/\partial u$ measures local sensitivity to inputs. The vertical bars with subscripts mean evaluate those slopes at the reference point. For a fixed operating point with $f(x^\ast,u^\ast)=0$, the constant rate term vanishes; a linearization about a reference trajectory instead accounts for its own evolution.

**Worked example.** If a nonlinear cooling model has zero net change at the reference temperature and local derivative -0.2 per minute, a small +0.5-degree perturbation has an approximate initial rate of -0.1 degrees/minute at unchanged input. A -0.5-degree perturbation has approximate rate +0.1 degrees/minute. Both local responses point back toward the equilibrium. A large excursion may encounter different slopes or a heater constraint; the approximation must then be reassessed.

For an autonomous smooth model linearized around an equilibrium, the **eigenvalues** of $A$ characterize elementary linear modes of perturbation evolution. Intuitively, each mode's real part indicates its exponential growth or decay rate (the imaginary part, if present, relates to oscillation). If all eigenvalues have strictly negative real parts, local asymptotic stability follows under standard smoothness conditions. A positive real part implies instability under the corresponding linearization theorem conditions. Eigenvalues on the imaginary axis or at zero make this test inconclusive for the nonlinear system; further analysis is needed.

**Use and limits.** Establish that the equilibrium exists with the chosen static input, that the derivative is defined, and that small perturbations remain within the region where the approximation is valid. Local eigenvalue conditions do not prove global stability, constraint satisfaction, safe recovery, or arbitrary switching stability. The same model can be accurate near equilibrium and poor during a large disturbance.

### Explicit delay differential equation

A feedback action may be based on a measurement or command from the past rather than the current state. For example, a reservoir operator may open an upstream valve but the additional water takes time to reach a downstream sensor. If a current-state-only model ignores that travel time, it may predict unrealistically prompt correction.

<a id="axis-08-formula-06"></a>

$$
\dot{x}(t)=f\bigl(x(t),x(t-\tau),u(t)\bigr),\qquad \tau>0.
$$

Here $x(t-\tau)$ is the state $\tau$ time units earlier; $\tau>0$ is a specified positive delay; $u(t)$ is the current input. The rate law depends on the present state and explicitly on a past state.

**Read it aloud:** the current rate of change depends in part on what the state was a fixed time ago.

**Worked example.** A simplified temperature controller acts on the measured temperature from 30 seconds earlier because of an assumed sensor/communication delay. At the present instant the room may have already warmed past its target; a correction based on the earlier value can continue heating unnecessarily. An explicit-delay model distinguishes this from immediate feedback.

**Use and limits.** Solving the fixed-delay form generally requires an initial history on an interval of length $\tau$, not just an initial value. Real delays may vary or affect inputs rather than states; hysteresis and accumulated wear may require other mechanisms. Delays can alter stability and transients, but do not necessarily cause oscillation or instability.

### Continuous stochastic dynamics

A continuous-time stochastic differential equation can represent a state driven by a systematic rate and a random fluctuation. A model of an asset's temperature, concentration or position might have a predictable tendency but also unresolved short-timescale disturbances. Rather than stipulating an identical perturbation on every path, the model describes a distribution of trajectories.

<a id="axis-08-formula-07"></a>

$$
dx_t=f(x_t,u_t,t)\,dt+G(x_t,t)\,dW_t,
$$

This is an Itô stochastic differential equation. $dx_t$ expresses an infinitesimal stochastic change; $f(x_t,u_t,t)\,dt$ is the drift contribution over an infinitesimal time interval. $G(x_t,t)$ determines the intensity and direction of the random increments, and $W_t$ is a Wiener process (standard Brownian noise of appropriate dimension). In a scalar case, increments over a time interval of length $\Delta t$ have mean zero and variance $\Delta t$, with independent non-overlapping increments; the noise scale therefore grows in proportion to $\sqrt{\Delta t}$, not $\Delta t$.

**Worked example.** In an illustrative short-interval model using a constant scalar drift of 0.2 units/minute and a constant noise intensity of 0.5 units per square root of a minute, the change over one minute has expected value 0.2 units and standard deviation 0.5 units under the stated Wiener model. Different sample paths can be above or below that mean. Over other intervals the drift and noise contributions scale differently.

**Use and limits.** The equation requires a defensible noise process, regularity, units, initial distribution and appropriate interpretation. Wiener-driven fluctuations are an abstraction, not a universal representation of all epistemic uncertainty, strategic responses, or correlated disturbances. A stochastic model can be useful while the assumed diffusion law remains approximate; test it against relevant data and time scales.

### Hybrid transition with state reset

Some events change not only a mode but also a modeled continuous state discontinuously. An idealized bouncing ball switches from free flight at contact with the ground, and its vertical velocity immediately after impact differs from the velocity immediately before impact. Position may remain continuous at the instant of impact. A hybrid model can explicitly record which changes occur.

<a id="axis-08-formula-08"></a>

$$
(q^+,x^+)=\bigl(\Delta(q,x),\,R_{q\to q^+}(x)\bigr)
\quad\text{when }(q,x)\in\mathcal{G},
$$

$\mathcal{G}$ is the guard set: the state/mode combinations that enable a transition. $\Delta$ specifies the next discrete mode. $R_{q\to q^+}(x)$ specifies the state reset from the old mode to the new one. The superscripts $+$ indicate the post-transition values of the mode and state.

**Worked example.** For an illustrative bouncing ball at ground contact with incoming vertical velocity -4 meters/second and a restitution factor of 0.75, the reset may set the post-impact velocity to +3 meters/second, while vertical position remains at ground level. The next flow trajectory follows the post-impact evolution. The guard must also specify motion toward the ground to avoid treating an upward-moving ball at the same position as a new impact.

**Use and limits.** The model must state guards, resets, admissible continuous flows, event ordering, and behavior if repeated events occur rapidly. Real impacts are not truly instantaneous; the reset is an idealization suited to some scales. For power electronics or autonomous vehicles, omitted guards and resets can invalidate transient predictions even when the continuous-mode equations are correct.

## Analytical implications and related axes

| Inquiry | Candidate model or method | Qualification |
|---|---|---|
| Motion and transient control margins | ODE/state-space models, local linearization, nonlinear stability analysis | Specify reference, perturbations and operating envelope; see [Axis 10](10-control-and-governance.md) |
| Wait times and resource utilization | Discrete-event simulation, queueing or sampled models | Specify service/arrival mechanisms, event timing and input uncertainty |
| Infrastructure accumulation over long horizons | Stock/flow, time-discretized scenarios, decision rules | Choose scale and aggregation, see [Axis 5](05-scale-and-aggregation.md) and [Axis 7](07-boundary-and-coupling.md) |
| Mode changes plus physical evolution | Hybrid automata, co-simulation | Document interface timing, guards, resets and numerical accuracy; see [Axis 6](06-architecture-and-topology.md) |
| Uncertain dynamics or adaptive actors | Stochastic processes, interval reachability, agent-based or game models | Identify uncertainty and decision assumptions; see [Axis 9](09-complexity-and-emergence.md), [Axis 13](../layer-c-assessment/13-observability-and-uncertainty.md) |

Selecting a model family is not equivalent to certifying its predictive validity. Validate assumptions, parameter values, data adequacy, numerical error, and the range for intended use. System trajectories depend on flows across the chosen boundary, and unmodeled environment changes can invalidate an apparently successful dynamical model.

## Worked classifications

### Case: automated elevator

For a service-performance and safety inquiry, define the scope as car, motor, doors, control logic, and passenger arrival interactions. Use motor position and velocity as continuous states, door/dispatch logic as discrete modes, and queue sizes as event-updated variables. Passenger arrivals can be modeled probabilistically for waiting-time assessment. A local linear motor-control model may be useful near a nominal operating point and nonlinear saturation may matter near limits.

| Facet | Defensible candidate | Qualification/evidence needed |
|---|---|---|
| 8.1 | 8.1.2 continuous-time, 8.1.4 discrete-event, 8.1.5 hybrid | Interlocks, arrival/service events and motion law; specify guards/resets. A static capacity estimate is insufficient for timing and safety scenarios. |
| 8.2 | 8.2.1 local linear/affine approximation; 8.2.2 nonlinear (e.g. saturation) | Establish error and validity range of approximation; distinguish plant from controller. |
| 8.3 | 8.3.1 deterministic motion law under specified inputs; 8.3.2 stochastic arrivals | Define uncertainty source and arrival model assumptions. |
| 8.4 | 8.4.1 stability as scoped claim or requirement; 8.4.3 transient qualification after command changes; 8.4.5 mode switching | State-test evidence required for stability; do not label normal acceleration as instability. |
| 8.5 | 8.5.1 Markov under adequate state; alternatively 8.5.2 delay/history-dependent | Include mode, queue and relevant timer state, or explicitly represent communication delay. |

A hybrid/discrete-event co-simulation can capture motion, queues, failures and interlocks, if its equations and failure scenarios are supported. The table is illustrative, not certification of a real elevator.

### Contrasting case: sampled watershed storage

An analyst may model water storage with daily discrete-time updates and uncertain rainfall inputs, use a continuous-time description for peak inflow routing, and model operating-rule thresholds as regime switches. Seasonal variation may produce recurring cycles, and drought can shift input distributions. The same referent receives different model descriptors because the inquiries and scales differ. None automatically proves chaos, instability, or poor engineering performance; the relevant evidence must support each distinct assertion.

## Common misconceptions

| Misconception | Clarification |
|---|---|
| Static modeling means the system is at equilibrium. | A static snapshot can represent a changing system; equilibrium is a property of specified dynamics. |
| Continuous time requires every state variable to be continuous. | Time domain and state space differ; events or jumps can coexist with continuous time. |
| A deterministic model is always predictable. | Unknown initial conditions, sensitivity, parameters, or computational limits can restrict prediction. |
| Feedback necessarily makes a system nonlinear. | Linear feedback systems exist; examine the mathematical relationships. |
| Stable means the state must converge. | Staying near a reference differs from tending toward it. |
| A transient proves instability. | Stable systems may have significant transients after disturbances. |
| Irregular motion proves chaos. | Noise, switching, or omitted inputs can generate irregularity; chaos requires scoped dynamical evidence. |
| Markov means that nothing about the past matters. | The chosen state may encode relevant history; no additional history is needed conditional on that state. |

## Minimum classification record

- Referent, inquiry, boundary, relevant resolution and observed configuration.
- State definition, inputs, disturbances, parameters, outputs and initial-state/history assumptions.
- Time domain, step size or event rules, model family, operating envelope.
- Linearity or approximation status, uncertainty sources and representation, strategic assumptions if applicable.
- Reference trajectory/equilibrium, stability notion, disturbance domain, observed or predicted regime, mode transitions and resets.
- Delay/memory description; numerical accuracy, parameter and model uncertainty, validation range, evidence and limitations.

Record separate claims for distinct properties even when they share a controlled compound descriptor. 

## References

References: [R11](../../part-5-references/23-bibliography.md#r11) (analysis), [R12](../../part-5-references/23-bibliography.md#r12) (model representations), [R26](../../part-5-references/23-bibliography.md#r26) (system dynamics/stock-flow models). The numerical examples are hypothetical; the original equations are retained and qualified rather than replaced.

# Petri Nets, Stochastic Simulation, and the Repressilator

This project uses a small synthetic gene circuit called the **repressilator** to explore how mathematical models can describe biological oscillations. It brings together three ideas:

- **Petri nets**, which provide a clear way to represent molecules and the reactions that change their numbers;
- **stochastic simulation and dynamical systems**, which let us study both random molecular events and the underlying mathematical behaviour of the circuit; and
- **topological data analysis**, which provides one way to examine the shape traced out by a system as it changes over time.

The repository contains eight Google Colab notebooks, along with guides and supporting files. The notebooks move from constructing the model to simulating it, analysing its dynamics, and testing how reliable the conclusions are under different modelling and observation choices.

## 1. What is the repressilator?

The **repressilator** is a synthetic genetic circuit introduced by Elowitz and Leibler in 2000. It was designed in *E. coli* and consists of three genes arranged in a cycle. Each gene produces a protein that represses the next gene in the cycle:

1. Gene 1 produces a protein that inhibits gene 2.
2. Gene 2 produces a protein that inhibits gene 3.
3. Gene 3 produces a protein that inhibits gene 1.

Because each gene inhibits the next one, the circuit contains a loop of **negative feedback**. The levels of the three proteins can rise and fall over time, producing oscillatory behaviour under suitable conditions.

The simplified model used here tracks six molecular quantities: three messenger RNA (mRNA) species and the three corresponding proteins. mRNA is produced when a gene is transcribed and is used as the template for protein production. Both mRNA and proteins are eventually degraded.

The repressilator is useful for this project because it is small enough to analyse and simulate repeatedly, but still contains the feedback, production, and degradation processes that make biological regulatory systems interesting. It is a synthetic oscillator, not a natural circadian clock; the model does not assume a 24-hour period.

## 2. Why use Petri nets?

A **Petri net** is a mathematical representation of a system in which components can change through a collection of events. In this project:

- A *place* represents a type of molecule, such as an mRNA or a protein.
- Tokens in a place represent how many copies of that molecule are present.
- A *transition* represents a reaction, such as transcription, translation, or degradation.
- The transition rules specify which molecules are consumed and which are produced when a reaction occurs.

For example, an mRNA-decay event removes one mRNA molecule. A translation event produces a protein, but does **not** consume the mRNA: the same mRNA can be used repeatedly to make proteins. Representing this distinction explicitly is one reason Petri nets are useful here.

The model also distinguishes between a reaction and the rate at which that reaction occurs. Repression affects the rate of transcription; it does not simply switch a gene between an entirely active and an entirely inactive state. In the Hill model, this effect is represented by a smooth function of the concentration of the repressing protein.

The Petri-net representation makes it possible to describe the reactions in a structured way and derive the corresponding deterministic and stochastic models from the same reaction definitions. In the promoter-binding extension, it also makes it possible to check that the total number of promoter copies is conserved.

Petri nets are used here as a modelling and structural tool. The project does not claim that they predict the biology better than an equivalent chemical-reaction-network description. Since Hill repression is a continuous, state-dependent rate law, its stochastic implementation uses generalized Petri-net semantics rather than only the simplest form of token-enabled transitions.

## 3. What the project investigates

The project is organised around a set of related questions:

1. How do negative feedback and the model parameters affect whether the repressilator settles down or oscillates?
2. How do random molecular events affect the regularity of those oscillations?
3. Can the shape of a trajectory, analysed using persistent homology, distinguish different kinds of dynamics?
4. How much do the conclusions change when measurements are noisy, sampled less frequently, or analysed over a shorter time interval?
5. How do three descriptions of repression compare: a Hill function, a simplified expression derived from promoter binding, and a model that represents promoter binding explicitly?
6. How do deterministic stability calculations, stochastic simulations, and phase-based measurements complement one another?

A recurring theme is that different measurements capture different aspects of a time series. A trajectory can have a loop-like shape without being a sustained oscillator, and a regular-looking oscillation can become difficult to detect when observations are noisy or sparse. The project therefore compares methods and includes control signals, rather than relying on one score alone.

## 4. The basic mathematical model

For each of the three genes, the model describes how the corresponding mRNA and protein concentrations change over time. The equations are

\[
\dot m_i = \alpha_0 + \frac{\alpha}{1+p_{i-1}^{n}} - m_i,
\qquad
\dot p_i = \beta(m_i-p_i),
\]

where the gene indices are cyclic: the protein repressing gene 1 is protein 3, the protein repressing gene 2 is protein 1, and the protein repressing gene 3 is protein 2.

Here, \(m_i\) and \(p_i\) are the mRNA and protein concentrations for gene \(i\). The first equation describes mRNA production and degradation. Its production rate has two parts: a small background production rate, \(\alpha_0\), and a larger production term, \(\alpha\), which is reduced by the preceding protein. The exponent \(n\) controls how sharply repression changes with protein concentration. The second equation describes protein production from mRNA and protein degradation, with rate parameter \(\beta\).

The default parameters are \(\alpha=50\), \(\alpha_0=0.1\), \(\beta=0.5\), and \(n=3\). The initial concentrations are \((0,1,2,0,1,2)\), in the model's state ordering. Time is measured in units scaled by the mRNA degradation time. Concentration and system-size parameters are model scales; they have not been calibrated to a particular bacterial strain.

### From differential equations to reaction events

The stochastic version represents the same processes as individual events. For each gene, the possible events are:

| Event | What happens | Stochastic event rate (propensity) |
|---|---|---|
| Transcription | One mRNA molecule is produced | \(\Omega\left[\alpha_0+\dfrac{\alpha}{1+(P_{i-1}/\Omega)^n}\right]\) |
| mRNA degradation | One mRNA molecule is removed | \(M_i\) |
| Translation | One protein is produced; the mRNA remains | \(\beta M_i\) |
| Protein degradation | One protein molecule is removed | \(\beta P_i\) |

Capital letters denote molecule counts, while lower-case letters denote concentrations. The parameter \(\Omega\) sets the scale connecting molecule counts to concentrations. A **propensity** is the rate that determines how likely a particular reaction is to occur at a given moment, given the current state of the system.

The simulations use the Gillespie direct method. At each step, it selects the next reaction according to the current reaction propensities and samples the time until that reaction occurs. This gives an exact simulation of the specified continuous-time Markov model; it does not mean that every biological detail has been modelled. The implementation uses Numba to speed up the event loop, but it does not replace the event simulation with an approximate tau-leaping method. Invalid negative molecule counts cause an error rather than being silently clipped.

Because the reaction rates are nonlinear, the average of many finite-population stochastic simulations need not follow the deterministic differential equations exactly. This difference is part of what the project investigates.

### Deterministic dynamics and stability

The deterministic equations can be analysed to find their symmetric equilibrium, where all three mRNA concentrations are equal and all three protein concentrations are equal. The notebooks examine the Jacobian at this equilibrium to determine whether small perturbations decay or grow. They also scan parameter values for changes in stability.

For parameter settings with periodic solutions, the project calculates **Floquet multipliers**. These describe whether small perturbations to a periodic orbit shrink or grow after one cycle. The notebooks also compare a linear-noise approximation near a stable equilibrium with estimates from stochastic simulations. Together, these analyses help distinguish three things: stability of an equilibrium, the existence and stability of a periodic orbit, and random fluctuations around the system's typical behaviour.

Notebook 01 contains these calculations, including a check of the reduced eigenvalue calculation against the full Jacobian.

## 5. A more detailed model of promoter binding

The Hill function is a convenient way to represent repression, but it does not describe the binding process itself. In a real gene-regulation system, a repressor protein binds to a promoter region of DNA and can prevent transcription. Binding and unbinding take time, and the number of promoter copies is finite.

The project therefore includes a second model in which each gene has \(G\) promoter copies. Each copy can be in one of three states:

- \(D_0\): no repressor is bound;
- \(D_1\): one repressor is bound;
- \(D_2\): two repressors are bound.

Binding moves a promoter from one state to the next and removes a free repressor protein from the available pool. Unbinding reverses this process and releases the protein. In this model, a bound repressor is protected from protein degradation. The total number of promoter copies is conserved, so the number in the three states always adds up to \(G\) for each gene.

Only promoters in state \(D_0\) contribute to transcription. The transcription rate is

\[
\Omega\left[\alpha_0+\alpha\frac{D_0}{G}\right].
\]

This keeps the maximum expression rate fixed as the number of promoter copies changes. It allows the project to study the effect of promoter copy number without also changing the maximum gene-expression level.

If the free repressor concentration is held fixed, the fraction of active promoters in the fast-binding approximation is

\[
\frac{1}{1+p/K_1+p^2/(K_1K_2)}.
\]

For \(K_1=10\) and \(K_2=0.1\), this becomes \(1/(1+p/10+p^2)\). It resembles a Hill repression function with exponent 2, but it is not exactly the same model. For that reason, the comparison uses three versions of the system: a Hill model with \(n=2\), the rational expression above, and the explicit promoter-binding model.

The explicit model has 15 places and 24 transitions, with one promoter-conservation invariant for each of the three genes. Comparing these models helps show when a simple repression function is a reasonable approximation and when the details of binding matter. In particular, binding can introduce additional timescales, and the sequestration of free repressors can make the explicit model differ from the reduced one even when binding is fast. Increasing the overall system size does not necessarily remove fluctuations caused by having a finite number of promoter copies.

## 6. Analysing trajectories with persistent homology

A central part of the project is to compare conventional measures of oscillation with a geometric description of the trajectories.

A time series records how a quantity changes over time. To study its shape, the project first selects a protein trace, removes the initial burn-in period, and standardises the trace. It then constructs **delay vectors**. Instead of representing the system by one measurement at a time, each point contains several measurements separated by a fixed time lag:

\[
(z_t,z_{t+\tau},\ldots,z_{t+(d-1)\tau}),
\]

where \(\tau\) is the delay and \(d\) is the embedding dimension. The resulting collection of points is called a delay embedding. It gives a geometric picture of how the signal evolves: a regular oscillation may produce points arranged around a loop.

The project then uses a method called **persistent homology**. Informally, it looks at the point cloud at many distance scales. At a small scale, nearby points form separate groups. As the distance threshold increases, groups join together and loops may appear and eventually fill in. Persistent homology records when these features appear and disappear.

The analysis focuses on two types of features:

- **H0 features** describe connected components, or separate groups of points.
- **H1 features** describe loops or holes in the point cloud.

The main topological score is the lifetime of the longest-lived H1 feature divided by the diameter of the point cloud. The lifetime measures how long the loop persists across distance scales. The diameter provides a scale for normalising that value. The project also records the second-longest lifetime, the sum of lifetimes, and the ratio between the first and second lifetimes. That last ratio can become extremely large when the second lifetime is close to zero, so it is treated as a secondary summary rather than the main result.

A persistent loop can be consistent with an oscillation, but it is not proof of one. A damped spiral, a chirp (a signal whose frequency changes over time), or even some forms of coloured noise can also produce loop-like geometry. It is important to distinguish a feedback loop in the gene-regulatory network, a conserved firing pattern in a Petri net, and a loop detected in a trajectory's point cloud: these are different mathematical objects.

The delay embedding uses the order of observations in time. By contrast, an ordinary point cloud made from measurements without preserving their temporal order would lose that information. Standardising the signal makes its geometric shape easier to compare, but removes its original amplitude; amplitude is therefore measured and reported separately. The analysis also subsamples point clouds to control computational cost, which can affect the resulting persistence diagrams.

The delay and embedding dimension are selected using a separate set of development controls and then held fixed for the evaluation. This avoids choosing them separately to make each result look favourable. It is an analysis convention, not a biological classifier learned from experimental data. Since the development procedure may work particularly well for the synthetic signals used to choose it, the project also includes held-out controls, sensitivity analyses, and inspection of the original time series.

## 7. Study design: what is varied?

The notebooks vary both the simulated biology and the way the resulting signals are observed and analysed. The main planned settings are summarised below.

| Part of the study | Planned settings |
|---|---|
| Independent simulations per setting | 40 trajectories |
| Simulation time grid | 0 to 1800, with time step 0.5 |
| Main analysis window | From time 600 up to (but not including) 1200 |
| Burn-in comparisons | 100, 300, and 600 time units |
| Observation-window lengths | 300, 600, and 1200 time units, where available |
| Hill-model evaluation | \(n=1,2,3,4\) and \(\Omega=0.25,1,4\), for 480 trajectories in total |
| Development controls | 30 draws per control design, plus 30 separate clock trajectories |
| Delay-embedding candidates | Delays of 4, 8, 16, and 24 samples; dimensions 2, 3, and 4; 160 points |
| Observation-noise study | 40 underlying trajectories at each of 3 system sizes |
| Repeated noisy observations | 10 repeats at each nonzero noise level; 1 at zero noise |
| Observation-noise levels | 0, 0.25, 0.5, and 1 times the latent signal's standard deviation |
| Sampling rates | Every 1, 2, 4, or 8 samples; with and without anti-alias filtering |
| Matched point-cloud sizes | 64 points for each sampling rate |
| Topology robustness checks | 40 traces, varying dimension, delay, point count, and point selection |
| Control signals | 40 examples each of noisy sine waves, damped sine waves, white noise, AR(1) noise, and chirps |
| Surrogate analysis | 199 surrogate signals per null type for each of 40 independent traces |
| Explicit promoter model | 2 system sizes, 3 binding-rate settings, 2 promoter copy numbers, and 40 trajectories per setting (480 total) |
| Reduced-model controls | 2 model forms, 2 system sizes, and 40 trajectories per setting (160 total) |
| Phase analysis | 40 independent trajectories at each of 3 system sizes |
| Bootstrap uncertainty estimates | 2,000 resamples at the trajectory level |

A few terms in this design are worth explaining:

- **Burn-in** is the initial part of a simulation that is left out of the main analysis so that the results are less affected by the chosen starting state.
- **Observation noise** is added when generating measurements from a simulated underlying trajectory. It is separate from the random reaction events already present in the stochastic model.
- **Sparse sampling** means recording the signal less frequently. The anti-aliased version filters the signal before downsampling to reduce distortions caused by removing samples.
- **Matched point clouds** contain the same number of points across sampling conditions, so differences are not simply due to one condition having more points available for the topological calculation.
- **Control signals** are examples with known or deliberately chosen behaviour. They help test whether the analysis is responding specifically to oscillations or also to other patterns.

The full study requires thousands of persistent-homology calculations and a large number of distance computations. It is computationally intensive, particularly for the observation-noise experiments. The notebooks save trajectory caches and periodically write metric tables to make long runs easier to recover. 

## 8. How oscillation and uncertainty are measured

Persistent homology is only one way the project evaluates a trajectory. It is compared with more conventional time-series measures:

- **Spectral concentration** measures how much of the signal's non-zero-frequency power lies near its strongest peak within a period range chosen during development.
- **Autocorrelation** measures how similar a signal is to a time-shifted version of itself. Repeated peaks can indicate a recurring pattern.
- **Peak-interval coefficient of variation (CV)** measures how variable the time between successive peaks is relative to the average interval.
- **Amplitude** records the size of the fluctuations.
- **Dominant period** records the period associated with the strongest spectral peak, without restricting the search to the preselected period range.

The fixed period range makes comparisons consistent, but it can miss a rhythm that falls outside that range. This matters particularly for the explicit promoter-binding model, where slow promoter switching may introduce a new timescale. A low score within the original frequency band should therefore not automatically be interpreted as an absence of oscillation. The unrestricted period and the raw trajectory should also be inspected.

Uncertainty is estimated by resampling independent trajectories rather than treating every time point as an independent observation. In the observation-noise study, several noisy measurements can be generated from the same underlying simulated trajectory. Those repeats are first averaged within their underlying trajectory before the bootstrap. This estimates uncertainty in the average observation score; it does not describe the full spread of individual noisy measurements.

When comparing burn-in or sampling choices, the same underlying trajectories are paired across conditions. Different mechanistic models are resampled independently, even if their replicate numbers happen to match. The reported bootstrap intervals are pointwise descriptive intervals; they are not simultaneous confidence bands and are not used to search for whichever comparison looks most significant.

The project also uses surrogate signals as reference comparisons. Phase-randomised surrogates preserve the signal's power spectrum, so they are not a test against a general “no oscillation” null. AR(1) surrogates provide a reference based on fitted, correlated noise. Exceedance ranks from these comparisons are treated as approximate diagnostics, not calibrated p-values. For external data, cells from the same experiment are grouped before resampling so that the experiment, rather than each cell, is treated as the independent unit.

## 9. The notebooks

The eight notebooks are intended to be read in sequence:

1. [Model structure and dynamical mathematics](notebooks/01_model_structure_and_dynamical_mathematics.ipynb) — defines the reaction model and examines equilibrium stability, periodic orbits, and linear-noise behaviour.
2. [Development and frozen analysis](notebooks/02_development_and_frozen_analysis.ipynb) — uses separate development controls to choose the delay-embedding settings and fixes those choices for later evaluation.
3. [Evaluation and trajectory uncertainty](notebooks/03_evaluation_and_trajectory_uncertainty.ipynb) — evaluates the main model settings and estimates uncertainty across independent trajectories.
4. [Observation noise and matched sampling](notebooks/04_observation_noise_and_matched_sampling.ipynb) — studies how measurement noise and less frequent sampling affect the analysis.
5. [Topology robustness and independent controls](notebooks/05_topology_robustness_and_independent_controls.ipynb) — tests how stable the topological results are under analysis choices and compares them with control signals.
6. [Explicit promoter binding](notebooks/06_explicit_promoter_binding.ipynb) — adds promoter states and compares explicit binding with simpler repression models.
7. [Phase coherence and parameter sensitivity](notebooks/07_phase_coherence_and_parameter_sensitivity.ipynb) — examines phase relationships and how the results respond to changes in model parameters.
8. [External data and final results bundle](notebooks/08_external_data_and_final_results_bundle.ipynb) — provides the external-data analysis interface and gathers the final outputs.

## 10. Interpreting the results

The main comparisons to look at are:

- Do the topological measures and conventional measures of temporal regularity tell the same story?
- If they disagree, does that disagreement remain when the signals are sampled at the same rate and represented by point clouds of the same size?
- Does the explicit promoter-binding model behave like its simpler rational approximation, or does promoter switching change the dynamics?
- Do the stability and periodic-orbit calculations support an explanation based on a deterministic change in the system, or are the differences more consistent with stochastic fluctuations?
- Does the chosen period range capture the rhythms in every model, or does a slower promoter process create a rhythm outside that range?
- Do the negative controls produce strong topological loops even when they are not sustained oscillators?

The control experiments are an important part of the analysis. They help establish what the methods can and cannot distinguish. A topological score should not be interpreted on its own, without looking at the signal, the conventional time-series measures, and the relevant controls.

## 11. Limitations

This is a deliberately simplified model. It does not include cell growth or division, explicit bursts of translation, fluorescent-reporter maturation, spatial effects, or many other molecular details. The promoter-binding extension uses sequential cooperative binding with chosen illustrative rates; it is a pedagogical mechanistic model, not a complete reconstruction of the repressilator's molecular biology.

There are also limitations to the numerical analyses:

- Floquet multipliers are calculated numerically. The calculations are diagnostics, not a computer-assisted mathematical proof.
- The linear-noise approximation is used near a stable equilibrium; it is not intended to describe every nonlinear or strongly oscillatory regime.
- Hilbert-transform phase estimates can become unreliable when the signal amplitude is close to zero or the trajectory is highly irregular.
- Bootstrap intervals rely on independent simulation runs and an adequate number of runs. Forty trajectories do not guarantee precise estimates in every parameter regime.
- The burn-in comparisons test several choices, but they do not prove that the system has fully forgotten its initial condition.
- Runtime can be dominated by large numbers of reaction events or by the persistent-homology calculations.

The repository includes the computational promoter-binding extension. It also provides an interface for analysing external data, but it does **not** bundle a verified raw single-cell time-series dataset. Published summaries of population-level or colony-level oscillations cannot replace longitudinal measurements from individual cells. 

## 12. Reproducibility and project outputs

The simulation outputs are designed to be traceable. Each trajectory is associated with its model parameters, random-seed namespace, simulation duration, time step, project version, and software-package versions. Results are written in a way that avoids treating an incomplete trajectory file as a completed simulation. Changing model parameters creates a separate cache, and the settings selected during the development stage are protected from being silently replaced during evaluation.

## 13. Results currently reported in the repository

The existing results summary reports 1,510 recorded trajectories. It describes stronger coherence in the strong-feedback Hill model at larger system sizes, while the control signals illustrate that persistent loop geometry and temporal regularity are not interchangeable measurements. It also reports that explicit promoter binding can introduce slower timescales, which may require analysis beyond the frequency range selected using the original Hill model.

These findings should be read alongside the scope of the computational run that produced them. The expanded study described in the run guide has not been completed for scientific conclusions, so the planned study design above should not be mistaken for a claim that every planned experiment has already been run. For the numerical results, bootstrap intervals, figures, controls, model comparisons, and remaining refinements, see [Results, interpretation, and limitations](RESULTS_AND_DISCUSSION.md). Supporting files are in [results/](results/).

## References

- Elowitz & Leibler (2000), original repressilator: https://doi.org/10.1038/35002125
- Heiner, Gilbert & Donaldson (2008), Petri nets for systems and synthetic biology: https://bura.brunel.ac.uk/handle/2438/2893
- Gillespie (1977), exact stochastic simulation: https://doi.org/10.1021/j100540a008
- TimeCycle (2021), topology and cyclic expression: https://academic.oup.com/bioinformatics/article/37/23/4405/6310169
- Potvin-Trottier et al. (2016), refined repressilator: https://doi.org/10.1038/nature19841
- Riglar et al. (2019), oscillator applications and source-data availability: https://pmc.ncbi.nlm.nih.gov/articles/PMC6789134/
- Ripser.py: https://ripser.scikit-tda.org/

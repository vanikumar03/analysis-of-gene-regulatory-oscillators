# Results, interpretation, and limitations

## Abstract

This computational study connects a Petri-net representation of a synthetic biological clock with deterministic dynamical analysis, exact stochastic simulation, and persistent homology of trajectory embeddings. The completed export contains 1,510 recorded trajectories. In the Hill model, increasing system size improves temporal coherence and loop persistence when feedback is sufficiently strong. Independent controls show that geometric circularity and temporal regularity can diverge: chirps retain strong loop persistence despite broad spectral content. Measurement noise substantially reduces the topology score, while the tested sampling changes have smaller effects under matched point counts. Explicit promoter binding introduces longer timescales that fall outside the analysis band selected from the Hill model. The results support topology as a complementary geometric description, while identifying limitations in cross-model frequency comparisons and time-grid-based period sensitivities.

## 1. Biological and mathematical context

The repressilator is a synthetic ring of three transcriptional repressors. The simplified model tracks three mRNA and three protein species. Petri-net places represent molecular species; transitions represent transcription, translation and degradation. Translation reads its mRNA template without consuming it. Repression modifies the transcription rate rather than consuming repressor tokens.

For cyclic indices, the Hill model is

$$\dot m_i=\alpha_0+\frac{\alpha}{1+p_{i-1}^{n}}-m_i,\qquad \dot p_i=\beta(m_i-p_i).$$

The default parameters are $\alpha=50$, $\alpha_0=0.1$, $\beta=0.5$, and $n=3$. System size $\Omega$ scales stochastic counts while preserving the deterministic concentration drift. Time and concentration are dimensionless and are not calibrated to a particular experimental strain. The model is a synthetic clock-like circuit, not a natural circadian clock with an assumed 24-hour period.

The topology analysis standardizes a protein trace, constructs delay vectors, and computes Vietoris–Rips persistent homology over $\mathbb F_2$. The main $H_1$ score is the longest persistence lifetime divided by the point-cloud diameter. It measures a persistent hole in sampled geometry, not clock accuracy directly.

## 2. Run completion and provenance

The trajectory manifest contains **1,510 distinct keys and 1,510 distinct seeds**. The expected-design audit confirms all 40 replicates in every primary Hill and promoter condition. These checks verify the exported records; the summary bundle excludes raw simulation trajectories, so raw-path reconstruction was not independently repeated during this review.

| Simulation cohort | Recorded trajectories |
|---|---:|
| Hill evaluation | 480 |
| Promoter-model comparison | 640 |
| Observation-noise latent trajectories | 120 |
| Phase analysis | 120 |
| Topology robustness | 40 |
| Surrogate diagnostics | 40 |
| Linear-noise evaluation | 40 |
| Development clock simulations | 30 |
| **Total** | **1,510** |

Other completed tables contain 4,320 Hill window-level records, 33,480 observation-level records, 2,160 topology-sensitivity records, 200 held-out control records, and 15,920 surrogate records. These are repeated analyses or synthetic controls and must not be counted as additional independent biological replicates. The inspected metric tables have no missing H1 scores.

Full mode used 40 runs per principal setting and 2,000 bootstrap resamples. The frozen topology settings are lag 8 samples, embedding dimension 3, and 160 points. At sampling interval 0.5, the delay is 4 time units. The development-derived spectral/ACF period band is approximately 12–48 time units. The primary analysis window is [600,1200).

External empirical validation was recorded as **not run**.

Evidence: [trajectory manifest](results/trajectory_manifest.json), [expected-design audit](results/expected_design_audit.csv), [environment](results/environment.json), and [frozen settings](results/development/frozen.json).

## 3. Deterministic dynamics

The default deterministic oscillator has a computed period of **24.2774** time units. Relative orbit-closure error is approximately $1.6\times10^{-10}$. One Floquet multiplier differs from 1 by approximately $1.0\times10^{-9}$, while all other computed multipliers have modulus below 1; the largest non-neutral modulus is approximately $5.39\times10^{-4}$.

These numerical checks strongly support a stable periodic orbit. The neutral multiplier near 1 corresponds to displacement along an autonomous periodic orbit. Very small computed multipliers should not be assigned more numerical precision than the integration supports.

The symmetric equilibrium changes linear stability near **$n=1.5399$**, with other parameters held fixed. This is a local stability crossing. The calculation does not independently establish all nondegeneracy and transversality conditions of a Hopf bifurcation.

![Default deterministic protein trajectories](results/01_math/fd9e59526985/ode.png)

Evidence: [floquet.json](results/01_math/fd9e59526985/floquet.json), [stability_boundary.json](results/01_math/fd9e59526985/stability_boundary.json).

## 4. Intrinsic noise and feedback strength

For the default Hill exponent $n=3$:

| System size | Mean H1 [95\% bootstrap interval] | Mean spectral concentration | Mean ACF score |
|---|---|---:|---:|
| 0.25 | 0.0898 [0.0819, 0.0981] | 0.2547 | 0.3710 |
| 1 | 0.1123 [0.1002, 0.1255] | 0.4556 | 0.6111 |
| 4 | 0.2543 [0.2360, 0.2735] | 0.6857 | 0.8212 |

All three measures increase as relative intrinsic fluctuations decrease. The direction is corroborated by the phase analysis, rather than inferred from topology alone.

The relationship depends on the feedback regime. At $n=1$, H1 remains low and the spectral and ACF scores decrease as system size increases. Removing noise does not create a deterministic oscillator in a stable-equilibrium regime. At $n=2$, temporal measures improve more clearly than H1, illustrating that temporal coherence and sampled geometric circularity need not change in parallel.

The full primary-window means are:

| hill | omega | acf | h1 | spectral |
| --- | --- | --- | --- | --- |
| 1.0000 | 0.2500 | 0.1823 | 0.0643 | 0.1478 |
| 1.0000 | 1.0000 | 0.1347 | 0.0551 | 0.1142 |
| 1.0000 | 4.0000 | 0.1230 | 0.0597 | 0.1049 |
| 2.0000 | 0.2500 | 0.3249 | 0.0868 | 0.2263 |
| 2.0000 | 1.0000 | 0.5401 | 0.0836 | 0.3805 |
| 2.0000 | 4.0000 | 0.7427 | 0.1154 | 0.5495 |
| 3.0000 | 0.2500 | 0.3710 | 0.0897 | 0.2547 |
| 3.0000 | 1.0000 | 0.6111 | 0.1123 | 0.4556 |
| 3.0000 | 4.0000 | 0.8212 | 0.2543 | 0.6857 |
| 4.0000 | 0.2500 | 0.3326 | 0.0936 | 0.2515 |
| 4.0000 | 1.0000 | 0.6056 | 0.1290 | 0.4515 |
| 4.0000 | 4.0000 | 0.8438 | 0.3298 | 0.6952 |

![Primary H1 results with trajectory-bootstrap intervals](results/03_evaluation/d8cceb697bf8/h1_primary.png)

Evidence: [bootstrap_ci.csv](results/03_evaluation/d8cceb697bf8/bootstrap_ci.csv). Intervals are pointwise bootstrap intervals for means over independent trajectories, not simultaneous confidence bands.

## 5. What the controls reveal about topology

| control | acf | h1 | spectral |
| --- | --- | --- | --- |
| AR1 | 0.0555 | 0.0500 | 0.0757 |
| chirp | 0.4484 | 0.5139 | 0.1926 |
| damped | 0.6427 | 0.0393 | 0.5742 |
| noisy_sine | 0.8427 | 0.2099 | 0.8268 |
| white | 0.0682 | 0.0617 | 0.0102 |

The chirp has the highest mean H1 score, approximately 0.514, despite a spectral concentration of only 0.193. A changing-frequency signal can retain pronounced loop geometry without a narrow constant-frequency spectral peak.

The damped control shows the opposite contrast: mean H1 is approximately 0.039, while spectral concentration and ACF remain about 0.574 and 0.643. This result applies to the tested damped-signal/noise construction; it does not establish that all damped oscillations have low H1.

White and AR(1) noise have nonzero H1 scores. Finite noisy point clouds can contain holes, so a positive H1 score is not itself evidence of a biological oscillator. No universal detection threshold was calibrated.

**Interpretation:** persistent homology describes geometric structure that complements temporal regularity measures. It does not rank clock precision universally. A feedback cycle in the reaction graph, a stoichiometric invariant, and a homological loop in state space are distinct objects.

![Held-out control H1 distributions](results/05_topology/6fc3ae0eb362/controls.png)

Evidence: [controls_ci.csv](results/05_topology/6fc3ae0eb362/controls_ci.csv).

## 6. Burn-in, record duration, and embedding choices

Changing burn-in from 100 to 600 time units produces generally modest changes in H1 in the oscillatory regimes. For $n=3,\Omega=4$, the paired mean difference is 0.0006, with interval approximately [−0.0253, 0.0257]. This supports robustness to these two window locations in this setting; it does not prove stationarity in every regime. The $n=1,\Omega=4$ contrast is a counterexample to claiming no burn-in dependence anywhere.

Observation length affects scores. At $n=3,\Omega=4$, burn-in 600, increasing window length from 300 to 1200 changes mean H1 from approximately 0.275 to 0.246 and spectral concentration from 0.687 to 0.577.

Two measurement effects complicate this comparison:

- With a fixed 160-point cloud, longer records change the spacing and coverage of selected delay vectors.
- The spectral score sums the dominant bin and its two neighbors. Longer records have narrower frequency bins, so the score uses a smaller physical bandwidth.

Therefore these changes cannot automatically be attributed to a biological loss of coherence. A fixed physical-bandwidth spectral measure would make cross-duration comparisons easier to interpret.

The dedicated embedding analysis also shows dependence on delay, dimension, point count and selection rule. For dimension 3, lag 8, and 128 points, mean H1 is about 0.107 with uniform-in-time selection and 0.082 with farthest-point selection. Farthest-point selection can emphasize geometric extremes and outliers; it is not automatically preferable.

The development-selected configuration was frozen before evaluation. Sensitivity results should qualify its interpretation rather than be used to choose a new best-performing setting after viewing outcomes.

Evidence: [paired_burnin_contrast.csv](results/03_evaluation/d8cceb697bf8/paired_burnin_contrast.csv), [trajectory_metrics.csv](results/03_evaluation/d8cceb697bf8/trajectory_metrics.csv), [sensitivity.csv](results/05_topology/6fc3ae0eb362/sensitivity.csv).

## 7. Measurement noise and matched sampling

For $\Omega=4$, raw stride-1 observations and matched 64-point clouds:

| Measurement-noise SD / latent SD | Mean H1 |
|---|---:|
| 0 | 0.249 |
| 0.25 | 0.164 |
| 0.50 | 0.096 |
| 1.00 | 0.070 |

Strong measurement noise substantially reduces loop persistence. At noise SD equal to latent SD, the score approaches the range seen in noise controls, although those controls use a different point-count protocol and should not be treated as a directly calibrated classification threshold.

At this system size, stride-8 minus stride-1 H1 differences are small under matched point counts. With zero measurement noise the difference is 0.0063, with paired interval [−0.0165, 0.0307]; intervals span zero at all tested noise levels. This is evidence of limited sensitivity over the tested sampling range, not evidence that arbitrarily sparse sampling is harmless.

The analysis averages repeated observation realizations within each latent trajectory before bootstrapping trajectories. This preserves the correct independent unit and estimates uncertainty in the mean observation score. It does not estimate the variability of a single noisy measurement realization. Anti-aliased sampling is a separate processing arm; its scores should not be pooled with raw skipped observations.

Evidence: [cluster_bootstrap.csv](results/04_observation/be4e520d894d/cluster_bootstrap.csv), [paired_sampling_effect.csv](results/04_observation/be4e520d894d/paired_sampling_effect.csv).

## 8. Explicit promoter binding and the Hill approximation

Three models were compared: model 0 is Hill repression with $n=2$; model 1 is the rational fast-binding occupancy reduction; model 2 explicitly represents two sequential binding steps. The comparison uses $n=2$ intentionally because the mechanistic model has two binding steps; it is not directly matched to the default $n=3$ oscillator.

Promoter states satisfy $D_0+D_1+D_2=G$. Binding consumes free repressor and unbinding releases it. At clamped free concentration p, the active fraction is

$$\frac{1}{1+p/K_1+p^2/(K_1K_2)}.$$

With $K_1=10,K_2=0.1$, the denominator is $1+p/10+p^2$. The Hill approximation drops the linear term. Explicit switching additionally introduces finite promoter timescales and protein sequestration. Bound proteins are protected from degradation in this particular model.

At $\Omega=4,G=1,\gamma=0.1$, mean H1 is about 0.332 and the mean unrestricted dominant period is about 173 time units. Every run's dominant spectral period lies outside the frozen 12–48 band. The representative trace contains prolonged high/low states and switching, consistent with slower dynamics, but individual cycle regularity still requires trace-level assessment.

**A low fixed-band spectral or ACF score cannot establish weak oscillation in these slow regimes.** The band was selected from Hill-model development trajectories and does not cover all explicit-promoter dynamics. Similarly, the maximum spectral peak within the original band must not be reported as the system's true dominant period when its unrestricted peak lies elsewhere.

Even with faster binding, the explicit model differs from the rational reduction. At $\Omega=4,G=4,\gamma=10$, mean dominant period is about 24.27 versus 20.58 for the rational model. Residual switching and sequestration can contribute; the current experiments do not isolate their individual causal effects.

![Representative slow promoter-binding trajectory, Omega 4, gamma 0.1, one promoter copy](results/06_promoters/668c7641db4b/trace_7878ccef10c1.png)

The full comparison below uses the unrestricted dominant period. `outside_band` is the fraction of trajectories whose dominant period falls outside 12–48. The period is a finite-window spectral estimate and may reflect broad low-frequency variation rather than a perfectly repeated cycle.

| model | omega | gamma | copies | h1 | spectral | acf | unrestricted_period | outside_band |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1.0000 | 0.0000 | 0 | 0.0816 | 0.3885 | 0.5303 | 21.4934 | 0.0000 |
| 0 | 4.0000 | 0.0000 | 0 | 0.1127 | 0.5617 | 0.7412 | 20.6626 | 0.0000 |
| 1 | 1.0000 | 0.0000 | 0 | 0.0796 | 0.3514 | 0.5167 | 21.8996 | 0.0000 |
| 1 | 4.0000 | 0.0000 | 0 | 0.1074 | 0.5516 | 0.7301 | 20.5751 | 0.0000 |
| 2 | 1.0000 | 0.1000 | 1 | 0.2389 | 0.0384 | 0.0027 | 240.3929 | 1.0000 |
| 2 | 1.0000 | 0.1000 | 4 | 0.0578 | 0.0352 | -0.0214 | 117.9107 | 1.0000 |
| 2 | 1.0000 | 1.0000 | 1 | 0.2200 | 0.1237 | 0.0012 | 64.2307 | 0.9500 |
| 2 | 1.0000 | 1.0000 | 4 | 0.0770 | 0.3011 | 0.2864 | 40.5159 | 0.0750 |
| 2 | 1.0000 | 10.0000 | 1 | 0.1093 | 0.2749 | 0.3297 | 31.4498 | 0.0000 |
| 2 | 1.0000 | 10.0000 | 4 | 0.0679 | 0.2493 | 0.3369 | 27.6821 | 0.0000 |
| 2 | 4.0000 | 0.1000 | 1 | 0.3320 | 0.0352 | 0.0000 | 173.2500 | 1.0000 |
| 2 | 4.0000 | 0.1000 | 4 | 0.0774 | 0.0460 | 0.0000 | 100.2321 | 1.0000 |
| 2 | 4.0000 | 1.0000 | 1 | 0.3306 | 0.3762 | 0.2851 | 47.9356 | 0.4000 |
| 2 | 4.0000 | 1.0000 | 4 | 0.1220 | 0.4309 | 0.4867 | 38.7080 | 0.0250 |
| 2 | 4.0000 | 10.0000 | 1 | 0.1212 | 0.3851 | 0.5376 | 27.5316 | 0.0000 |
| 2 | 4.0000 | 10.0000 | 4 | 0.0880 | 0.4297 | 0.6075 | 24.2678 | 0.0000 |

Evidence: [promoter_metrics.csv](results/06_promoters/668c7641db4b/promoter_metrics.csv), [independent_model_contrasts.csv](results/06_promoters/668c7641db4b/independent_model_contrasts.csv).

## 9. Phase coherence and linear-noise approximation

At 100 time units after phase alignment, the ensemble circular resultant is approximately 0.102, 0.439 and 0.646 for $\Omega=0.25,1,4$. Higher values mean stronger phase agreement across the independent simulated trajectories. This supports the coherence trend seen in the primary Hill comparison.

The fitted phase-diffusion slopes divided by two are approximately 0.0979, 0.0102 and 0.0036, with $R^2$ approximately 0.961, 0.796 and 0.708. These are diagnostics of an early-window linear variance model, not universally valid diffusion constants. Hilbert phase can be unreliable around low analytic amplitude or irregular waveform transitions; alignment and edge trimming also influence the estimate.

In the stable-equilibrium regime used for the linear-noise check ($n=1,\Omega=4$), predicted protein variance is 3.413, compared with mean finite-window SSA variance 3.711 over 40 runs—about 8.7\% higher. This indicates useful approximate scale agreement. Nonlinear finite-population effects and finite-window estimation both remain relevant. LNA about a stable equilibrium should not be extended to an unstable equilibrium without changing the analysis.

Evidence: [phase_diffusion_diagnostics.csv](results/07_phase/57403ba084c3/phase_diffusion_diagnostics.csv), [lna_check.csv](results/01_math/fd9e59526985/lna_check.csv).

## 10. Surrogate diagnostics

The surrogate analysis uses 40 independent trajectories and 199 surrogates per reference type. The median upper exceedance rank is 0.005 for both AR(1) and phase-randomized references. Original trajectories therefore often show stronger H1 than these particular surrogate constructions, but exceptions occur, especially for phase randomization.

These ranks are **not calibrated p-values**. The AR(1) reference is fitted and restricted to a first-order colored-noise model. Phase randomization preserves the periodogram, so it is not a null hypothesis of absence of oscillation. It asks whether the observed geometric organization differs from a spectrum-matched random-phase signal. Neither comparison establishes a universal detector or substitutes for experimental validation.

Evidence: [surrogate_ranks_not_calibrated_pvalues.csv](results/05_topology/6fc3ae0eb362/surrogate_ranks_not_calibrated_pvalues.csv).

## 11. Numerical limitations requiring refinement

### Period sensitivities

The parameter-sensitivity routine detects peaks on a grid with spacing 0.5. Period estimates therefore jump between grid-resolved values. For example, alpha perturbations at several step sizes produce estimated periods 24.0 and 24.5, causing estimated elasticities to vary strongly with the chosen perturbation size. The zero reported leak-period elasticity must not be interpreted as demonstrated insensitivity.

Use event-based upward crossing times after relaxation, as in the Floquet calculation, and repeat the perturbation-size check. This refinement concerns the sensitivity estimates; it does not invalidate the event-based default period or the completed stochastic study.

### Slow-promoter timescales

Preserve the original frozen-band results as the primary prespecified comparison. Add an explicitly labeled exploratory follow-up with a broader spectral range, timescale-appropriate delays, and longer windows. A 600-unit record spans only about 3.5 nominal periods at a characteristic timescale of 173 units; very slow cases require still longer observation.

The follow-up should use a separate development stage or prespecified timescale rules and retain an independent evaluation cohort. Do not choose delays or bands solely to maximize H1 on the already inspected evaluation data.

### Cross-window spectral comparability

Consider integrating spectral power over a fixed physical-frequency bandwidth, alongside the original three-bin score. Retain the original outputs and clearly document the changed estimand. Longer windows and fixed cloud size also change geometric sampling, so a matched-density sensitivity analysis would help separate these effects.

## 12. General limitations

- All observations analyzed here are generated by models or synthetic controls; no experimental trace dataset was analyzed.
- Parameters and units are illustrative and dimensionless; they are not inferred biological rate constants.
- The models omit growth, cell division, reporter maturation, spatial structure and many biochemical details.
- The explicit promoter model is a specific sequential-binding construction. Fixed maximal transcription across G deliberately isolates promoter averaging from gene-dose changes.
- Larger Omega does not remove every source of noise: finite promoter copy number and switching can remain consequential.
- H1 depends on embedding, normalization, distance, sampling and point selection. It does not prove periodicity or causal feedback.
- Standardization removes amplitude information; amplitude must be interpreted separately.
- Forty runs provide useful uncertainty estimates but do not guarantee precision in every regime. Confidence intervals are pointwise, not multiplicity-adjusted or simultaneous.
- Repeated windows, observations and surrogates are dependent on their parent trajectory and are not independent biological replicates.
- A fixed burn-in was examined through sensitivity checks, not proven sufficient for all slow regimes.
- Phase diffusion, LNA and Floquet analyses have different assumptions and domains of applicability; they should not be collapsed into one universal oscillator score.
- The export contains summaries, figures and manifests but omits the full raw trajectory cache. Those files should be retained for targeted reanalysis.

## 13. Conclusions

The strongest supported result is conditional: in the tested Hill-model regimes with sufficiently strong feedback, larger system size produces stronger temporal coherence and more persistent loop geometry. Measurement noise can substantially obscure that geometry. Independent controls demonstrate that strong geometric circularity need not imply a precise constant-frequency clock.

Explicit promoter dynamics introduce additional timescales and alter the behavior captured by reduced models. Their interpretation requires analysis settings that cover those timescales. The project therefore illustrates both the value of connecting mechanistic Petri-net models to topology and the need to examine what each numerical summary actually measures.

The immediate follow-up is targeted: refine period sensitivities and supplement slow-promoter analysis. The completed simulation grid does not need to be discarded or restarted wholesale.

## 14. Data and code availability

The accompanying `results/` directory preserves the supplied result export, including tables, figures, configuration files, audits and the trajectory manifest. It excludes raw trajectory caches, matching the original export. Eight Colab notebooks in the main project implement the study. Full software environment information is available in `results/environment.json`.

The numerical statements in this report are derived from the supplied outputs. Literature references below provide scientific background; they are not sources for these computed results.

## References

1. Elowitz MB, Leibler S. A synthetic oscillatory network of transcriptional regulators. Nature (2000). https://doi.org/10.1038/35002125
2. Heiner M, Gilbert D, Donaldson R. Petri Nets for Systems and Synthetic Biology (2008). https://bura.brunel.ac.uk/handle/2438/2893
3. Gillespie DT. Exact stochastic simulation of coupled chemical reactions (1977). https://doi.org/10.1021/j100540a008
4. TimeCycle: topology inspired method for the detection of cycling transcripts in circadian time-series data (2021). https://academic.oup.com/bioinformatics/article/37/23/4405/6310169
5. Potvin-Trottier et al. Synchronous long-term oscillations in a synthetic gene circuit (2016). https://doi.org/10.1038/nature19841

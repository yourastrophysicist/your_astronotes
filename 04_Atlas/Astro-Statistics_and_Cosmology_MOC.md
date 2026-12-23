---
layout: "default"
title: "Astro-Statistics_and_Cosmology_MOC"
---
# Astro-Statistics and Cosmology - Map of Content


Graduate course in Astro-Statistics and Cosmology  
Master in Astrophysics and Cosmology, Year 2 Semester 1, A.Y. 2026/2027  
Lecturer Prof. Michele Liguori, Department of Physics and Astronomy, University of Padua  
Schedule Monday 12.30 - 14.30 and Wednesday 12.30 - 14.30  
Classroom Aula P1C, Edificio Ricci Curbastro  
Timetable Dashboard Master Year 2 Semester 1 Timetable and Exams autumn 2026 sprint  

---

## Course Overview and Methodological Framework


Astro-Statistics and Cosmology focuses on modern statistical inference, probability theory, data analysis methodologies, and quantitative information extraction applied to large-scale cosmological surveys. The course spans foundational epistemology, computational algorithms, and concrete cosmological data analysis across the Cosmic Microwave Background, large-scale galaxy distributions, and Type Ia supernovae.

Observational cosmology inhabits a unique statistical regime. Because we observe a single realization of the universe, standard frequentist ensembles of repeated experiments are conceptually limited. The course develops Bayesian inference as an extension of formal logic under uncertainty, equips us with modern computational Markov Chain Monte Carlo machinery, and provides the mathematical formalism for experimental design and survey forecasting.

---

## The Four Thematic Pillars


### Pillar 1. Bayesian Foundations and Mathematical Formulations


Probability as plausible reasoning (Cox theorem), deductive logic boundaries, Bayes' theorem, likelihood construction under Gaussian noise, parameter estimation, Maximum A Posteriori (MAP) and Maximum Likelihood (MLE) estimators, asymptotic convergence (Bernstein-von Mises theorem), and credible regions versus frequentist confidence intervals.

### Pillar 2. High-Dimensional Computation and Sampling


Curse of dimensionality in cosmological parameter spaces, Monte Carlo integration, rejection and importance sampling, Markov Chain Monte Carlo (MCMC), Metropolis-Hastings transition kernels, Gibbs sampling, Hamiltonian Monte Carlo, proposal tuning, and convergence diagnostics including autocorrelation length, effective sample size, and Gelman-Rubin statistics.

### Pillar 3. Information Theory, Priors, and Model Selection


The Fisher Information Matrix, score functions, Cramér-Rao inequality bounds, Minimum Variance Unbiased Estimators, conditional versus marginalized forecast errors, survey optimization and Dark Energy Figures of Merit. Construction of objective priors via symmetry transformation groups, Jeffreys invariant prior, and the Principle of Maximum Entropy. Formal model selection, Bayesian evidence, Laplace approximation, Occam factors, and the Savage-Dickey density ratio for nested cosmological models.

### Pillar 4. Cosmological Applications and Real Surveys


Stochastic analysis of cosmic fields. The Cosmic Microwave Background angular power spectrum $C_\ell$, spherical harmonic decomposition, cosmic variance limits, sky masking, and exact inverted Wishart likelihoods. Large scale structure as a point process, 3D galaxy power spectrum $P(k)$, Poisson shot noise $1/\bar{n}$, optimal FKP weighting, and redshift space distortions. Bayesian Hierarchical Models for Type Ia supernovae, resolving selection effects, heteroscedastic covariances, and Malmquist bias via analytical marginalization over latent variables.

---


## Master Lecture Notes


1. [[01_Plausible_Reasoning_Cox_Theorem_and_Bayesian_Foundations\|Lecture 01: Plausible Reasoning, Cox's Theorem & Bayesian Foundations]]
   Deductive logic limitations, Cox postulates, derivation of product and sum rules, structure of Bayes' theorem, frequentist versus Bayesian paradigms, recursive updating. Source: notes Chapter 1 (pp. 1 to 9) and slides 10 to 25.

2. [[02_Parameter_Estimation_Gaussian_Noise_and_Credible_Intervals\|Lecture 02: Parameter Estimation, Gaussian Noise & Credible Intervals]]
   Generative noise models, Gaussian likelihoods, MLE and MAP estimators, Bernstein-von Mises theorem, scalar Gaussian updating, equal-tailed and Highest Posterior Density (HPD) credible intervals. Source: notes Chapter 2 (pp. 10 to 24) and slides 21 to 36.

3. [[03_Multivariate_Gaussians_Marginalization_Conditioning_and_Linear_Models\|Lecture 03: Multivariate Gaussians, Marginalization & Linear Models]]
   Multivariate Gaussian properties, Schur complement block matrix algebra, proofs of marginalization and conditioning, generalized least squares linear models, dual characteristic functions. Source: notes Chapter 3 (pp. 25 to 44) and slides 37 to 54.

4. [[04_Frequentist_vs_Bayesian_Inference_and_Confidence_Intervals\|Lecture 04: Frequentist vs Bayesian Inference & Confidence Intervals]]
   Sampling distributions, estimator bias and variance, Neyman confidence interval coverage, the stopping rule paradox, violation of the Likelihood Principle, physical boundary traps, Lindley's paradox. Source: slides 55 to 89.

5. [[05_Monte_Carlo_Metropolis_Hastings_and_MCMC_Convergence_Diagnostics\|Lecture 05: Monte Carlo, Metropolis-Hastings & MCMC Diagnostics]]
   High-dimensional integration challenges, Monte Carlo error scaling, Markov chains, detailed balance, Metropolis-Hastings algorithm, Gibbs sampling, proposal tuning, trace plots, autocorrelation time, effective sample size, Gelman-Rubin diagnostic. Source: notes Chapter 4 (pp. 45 to 96) and slides 92 to 126.

6. [[06_Fisher_Information_Matrix_Cramer_Rao_Bound_and_Survey_Forecasting\|Lecture 06: Fisher Information Matrix, Cramer-Rao Bound & Forecasting]]
   Score function, Fisher information matrix derivation, Cramér-Rao bound, conditional versus marginalized errors, Tegmark Gaussian formula, Dark Energy Task Force Figure of Merit, multi-probe combination. Source: notes Chapter 6 (pp. 97 to 106) and slides 184 to 213.

7. [[07_CMB_Power_Spectrum_Likelihood_Analysis_and_Cosmic_Variance\|Lecture 07: CMB Power Spectrum Likelihood Analysis & Cosmic Variance]]
   Recombination physics, spherical harmonic decomposition, statistical isotropy, unbiased $C_\ell$ estimator, exact cosmic variance derivation, sky masking and Knox formula, exact Wishart likelihood and high-$\ell$ Gaussian limit. Source: slides 127 to 157 and PhD_lectures.pdf.

8. [[08_Galaxy_Clustering_Point_Processes_and_Shot_Noise\|Lecture 08: Galaxy Clustering, Point Processes & Shot Noise]]
   LSS point process formalism, density contrast, linear bias, two-point correlation function $\xi(r)$, Landy-Szalay estimator, 3D power spectrum $P(k)$, exact proof of $1/\bar{n}$ Poisson shot noise, optimal FKP weighting, Kaiser and Finger-of-God redshift space distortions. Source: slides 198 to 213 and PhD_lectures.pdf.

9. [[09_Bayesian_Hierarchical_Models_for_Type_Ia_Supernovae\|Lecture 09: Bayesian Hierarchical Models for Type Ia Supernovae]]
   SNIa standardizable candles, Tripp standardization, classical chi-squared failure modes, three-level hierarchical model, Directed Acyclic Graph, analytical marginalization over latent variables, debiasing Malmquist selection effects. Source: slides 158 to 183.

10. [[10_Prior_Assignment_Transformation_Invariance_and_Maximum_Entropy\|Lecture 10: Prior Assignment, Invariance & Maximum Entropy]]
    Objective versus subjective priors, failure of Laplace's indifference, translation invariance for location parameters, scale invariance for scale parameters, proof of coordinate invariance for Jeffreys prior, Principle of Maximum Entropy via Lagrange multipliers. Source: slides 214 to 219.

11. [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio\|Lecture 11: Model Selection, Bayesian Evidence & Savage-Dickey Ratio]]
    Model comparison framework, Bayes factors, Jeffreys scale, Bayesian evidence as automatic Occam razor, Laplace approximation and Occam factor derivation, complete step-by-step mathematical proof of the Savage-Dickey density ratio. Source: slides 220 to 231, model_selection_notes.pdf, and handwritten notes pp. 158 to 178.

---

## Conceptual Zettelkasten Index


Modular atomic reference notes synthesized across the four thematic pillars:

### Pillar 1: Bayesian Foundations and Gaussian Inference (`03_Zettel/Theory/`)


- [[Cox theorem and probability as extended logic]] - Deductive boundaries, Cox desiderata, functional equations, and derivation of product and sum rules
- [[Bayes theorem and recursive belief updating]] - Commutativity of conjunction, prior/likelihood/evidence/posterior components, and sequential dataset updating
- [[Coin toss binomial posterior and MAP estimate]] - Binomial likelihood, flat prior, posterior $\propto h^r(1-h)^{n-r}$, MAP estimate, and error bar
- [[Marginalization and nuisance parameters]] - Mutually exclusive and exhaustive sums, integrating out nuisance parameters from the joint posterior
- [[Factorised likelihood for independent measurements]] - Product rule plus independence, likelihood as a product and log likelihood as a sum, uncorrelated against independent noise
- [[Posterior of a Gaussian mean with known noise and the sample mean]] - $x_i = \mu + n_i$ with known $\sigma$, flat prior, $\hat\mu$ equal to the sample mean, error $\sigma/\sqrt{N}$, exactly Gaussian posterior
- [[Inverse variance weighted mean for measurements with different errors]] - Different $\sigma_i$ per datum, weights $1/\sigma_i^2$, $\sigma_{\hat\mu} = (\sum_i 1/\sigma_i^2)^{-1/2}$
- [[Flat priors and the equivalence with maximum likelihood]] - Prior bounds in the tails of the likelihood, same numbers as the frequentist with a different statement, cases where it fails
- [[Prior wash-out and data domination]] - Likelihood growing as $\mathcal{O}(N)$ against a fixed prior, so observers with different priors converge
- [[Maximum likelihood versus maximum a posteriori estimation]] - Likelihood principle, score function, loss functions, and asymptotic optimality
- [[Bernstein-von Mises theorem and Bayesian asymptotics]] - Convergence of posterior to Gaussian, information dominance, and prior wash-out
- [[Multivariate Gaussian conditioning and marginalization]] - Partitioned covariances, Schur complements, and block matrix algebra
- [[Generalized least squares and correlated measurement errors]] - Cholesky factorization, weight matrix, and Aitken BLUE theorem
- [[Frequentist confidence intervals versus Bayesian credible regions]] - Neyman coverage construction, stopping rule paradox, and HPD regions
- [[Lindley paradox in statistical hypothesis testing]] - Point null hypotheses, p-values versus Bayes factors with increasing sample size
- [[Poisson likelihood for a Gaussian peak on a flat background]] - Signal amplitude $A$ and background $B$ from photon counts, log posterior $\sum_k [N_k \ln D_k - D_k]$, numerical maximisation
- [[Improper flat priors with positivity bounds]] - Constant prior on $A, B \geq 0$, why it is harmless for estimation and not for model selection
- [[Joint credible regions and posterior contours in two parameters]] - Smallest area region with 95% of the probability, horizontal cuts of the posterior surface, Gaussian contour levels
- [[Hessian of the log posterior and the parameter covariance matrix]] - Second order expansion in two and $M$ parameters, $\Sigma = -H^{-1}$, meaning of the entries through marginalization
- [[Multivariate Gaussian density, mean vector and covariance matrix]] - Normalised density, moments, bivariate case, the harmonic oscillator of statistics
- [[Error ellipse from the eigenvectors of the precision matrix]] - Quadratic form $Q = k$, principal axes from the eigenvectors of $-H$, aligned and tilted ellipses
- [[Parameter correlation and the degradation of marginalized error bars]] - $\sigma_x^2 = -H_{22}/\det H$, correlation coefficient, factor $1/(1-\rho^2)$ between conditional and marginalised errors
- [[Parameter degeneracy and well-measured linear combinations]] - $\det H \to 0$, the $A + B$ example, banana shaped contours, $A_s e^{-2\tau}$ and the geometric degeneracy in the CMB
- [[Uncorrelated versus independent random variables and the x squared counterexample]] - $x$ Gaussian and $y = x^2$, zero covariance with total dependence, jointly Gaussian against individually Gaussian
- [[Gaussian linear model, when a Gaussian likelihood gives a Gaussian posterior]] - Parameters in the mean or in the covariance, the $\mu = \theta^2$ example, four conditions, chi-square minimisation as maximum likelihood
- [[Normalisation of the multivariate Gaussian by rotation to the eigenbasis of the precision matrix]] - $O^T V O = \Lambda$, product of one dimensional integrals, $(2\pi)^{n/2}\sqrt{\det C}$
- [[Square completion formula for a quadratic form with a linear term]] - Matrix version of completing the square, the Gaussian integral with a linear term, replacements for the partitioned Gaussian
- [[Block matrix inversion and the Schur complement]] - Inverse of a matrix in four blocks, $C_{aa} = (V_{aa} - V_{ab}V_{bb}^{-1}V_{ba})^{-1}$, why $V_{aa} \neq C_{aa}^{-1}$
- [[Marginal of a multivariate Gaussian derived from the blocks of the precision matrix]] - Full derivation, delete rows and columns of the covariance, $\sigma_m = \sqrt{(-H^{-1})_{mm}}$
- [[Conditional of a multivariate Gaussian derived from the blocks of the precision matrix]] - $\mu_{b\vert a}$ and $C_{b\vert a} = V_{bb}^{-1}$, delete rows and columns of the precision, $\sigma_m = \sqrt{(-H_{mm})^{-1}}$ (taught 2026-10-14)
- [[Sum of independent multivariate Gaussian vectors, convolution and addition of covariances]] - Convolution of the densities, means add, covariances add (taught 2026-10-14)
- [[Covariance of a multivariate Gaussian from the derivative of the log determinant]] - $\langle y_i y_j \rangle = \partial \ln\det V/\partial V_{ij} = C_{ij}$ with cofactors (from the slides, apparently skipped in class on 2026-10-14)
- [[Conditioning shifts the mean, marginalising does not]] - Delete from the precision instead of the covariance, $\boldsymbol\mu_{b\vert a} = \boldsymbol\mu_b - V_{bb}^{-1}V_{ba}(\boldsymbol{x}_a - \boldsymbol\mu_a)$, the city temperature example
- [[Gaussian inpainting of a masked sky map by conditioning]] - Galactic foregrounds, the mask, filling masked pixels with the conditional mean $C_{ba}C_{aa}^{-1}\boldsymbol{x}_a$
- [[Gaussian process regression as conditioning of a multivariate Gaussian]] - Kernel covariance plus noise, predictive mean and covariance from the conditional
- [[Linear gradient of the log posterior, the maximum as a linear system]] - $\nabla L = A\boldsymbol{x} + \boldsymbol{c}$, $\boldsymbol{x}_0 = -A^{-1}\boldsymbol{c}$, constant Hessian so the Gaussian posterior is exact, $\Sigma = -A^{-1}$, $\mathcal{O}(n^3)$ cost (2026-10-14)
- [[From maximum posterior to chi-square minimisation to least squares fitting]] - Which assumption buys which step, Gaussian noise and fixed $C$ and flat prior give $\chi^2$, a linear mean gives least squares, the beginner $\chi^2 = \sum_i (d_i - \mu_i)^2/\sigma_i^2$ (2026-10-14)
- [[Gaussian mean with unknown noise, marginalising sigma and the Bessel corrected error]] - Flat priors on $\mu$ and $\sigma$, $\sigma = 1/t$, $P(\mu \mid \boldsymbol d) \propto [\sum_i (d_i - \mu)^2]^{-(N-1)/2}$, $\bar d \pm S/\sqrt N$, Bessel's correction, Student's t shape (2026-10-19)

### Pillar 2: High-Dimensional Computation and Sampling (`03_Zettel/`)


- [[Classification of posterior maximisation problems, from linear algebra to Monte Carlo]] - Gaussian linear model solved by linear algebra, nonlinear chi-square, general posteriors, then Newton-Raphson and Monte Carlo (roadmap from 2026-10-14)
- [[Newton-Raphson maximisation of the log posterior]] - Expansion at a trial point, $\boldsymbol{x}_0 = \boldsymbol{x}_1 - [\nabla\nabla L]^{-1}\nabla L$, iteration, local maxima, flat tails, Hessian cost, quasi maximum likelihood (2026-10-19)
- [[Posterior averages as Monte Carlo sample means]] - Marginals, means and variances as $\langle g \rangle$, $\hat E = \frac1N\sum_k g(\boldsymbol\theta_k)$, error $1/\sqrt N$, histograms for maxima and marginals (2026-10-19)
- [[Rejection sampling efficiency and the curse of dimensionality]] - Acceptance as a volume ratio, ball in a cube $\pi^{d/2}/(2^d\Gamma(d/2+1))$, exponential collapse with dimension (2026-10-19)
- [[From independent draws to a Markov chain, the idea behind MCMC]] - Correlated trials with memory of the last accepted point, the motivation for MCMC (2026-10-19)
- [[Markov chains on a discrete state space, the Markov property and the transition matrix]] - Discrete $\Omega$, prob(future | present, past) = prob(future | present), stationary chains, $p_{t+1} = T p_t$, the frog in the pond (2026-10-21)
- [[Irreducible, aperiodic and positive recurrent Markov chains, and the limiting distribution]] - Why each property matters for the histogram, stationary $p = Tp$, $p_n = T^n p_0$ converges to a unique limit independent of $p_0$ (2026-10-21)
- [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase]] - $T(x \mid y)p(y) = T(y \mid x)p(x)$, the three line proof, irreducibility still needed, burn-in (2026-10-21)
- [[Marginalized Posterior Distributions and Corner Plots]] - Pairwise marginal ellipses in a triangular grid, read by eye for correlated and degenerate pairs (2026-10-14)
- [[Monte Carlo integration and cursed dimensions]] - Deterministic quadrature failure, $N^{-1/2}$ convergence rate, and importance sampling
- [[Metropolis-Hastings algorithm and detailed balance]] - Proposal distribution, acceptance probability, reversibility, and normalization cancellation, the class proof and limits (2026-10-26)
- [[Metropolis-Hastings proposal scale, pilot chains and the fixed step rule]] - Step of the order of the credible interval, forecast or throw-away pilot chain, never change $Q$ inside a chain (2026-10-26)
- [[Gibbs sampling and conditional state transitions]] - Exact sampling from full conditionals, zero-rejection property, sequential vs random scan, updated values, staircase and degeneracy (2026-10-26), and Commander CMB map-making
- [[Trace plots, burn-in, poor mixing and multiple chains]] - Running mean against $n$, cut the burn-in plus a margin, a flat trace can hide poor mixing, run about four chains from dispersed starts (2026-10-26)
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]] - Integrated autocorrelation time $\tau$, effective sample size $N_{\rm eff}$, and potential scale reduction factor $\hat{R}$, the class derivation $\hat R = \hat V/W \le 1.02$ (2026-10-28)
- [[Autocorrelation function and integrated autocorrelation time of a Markov chain]] - $\rho_\theta(\tau)$ with $\rho_\theta(0) = 1$, $\mathrm{Var}(\bar\theta) = \tau_f\sigma_\theta^2/N$ derived, $N_{\rm eff} = N/\tau_f$ (2026-10-28)
- [[Hamiltonian Monte Carlo, momenta, the joint posterior and conserved energy]] - Typical set, auxiliary momenta, $V = -\log\pi$, $\pi(\vec p, \vec q) = e^{-H}$, Hamilton's equations, momentum redraw, accept or reject for numerical error (2026-10-28)
- [[Approximate Bayesian computation, the epsilon kernel posterior when the likelihood cannot be written]] - Likelihood-free posterior $\pi_\epsilon(\theta, s \mid d) \propto \rho_\epsilon(d, s)\,\pi(s \mid \theta)\,\pi(\theta)$, exact as $\epsilon \to 0$ with infinite rejection (2026-12-16)
- [[Summary statistics and optimal data compression for likelihood-free inference]] - Compressing data and simulations to $T$, sufficient power spectrum for Gaussian fields, open problem for non-Gaussian fields (2026-12-16)
- [[ABC-MCMC, Metropolis-Hastings with a forward simulation in place of the likelihood]] - Forward simulation per proposal, denominator kernel 1, detailed balance with $\pi_\epsilon$, full simulation cost (2026-12-16)
- [[Sampling importance resampling, turning a sample from g into a sample from f]] - Weights $w = f/g$, normalise and resample with replacement, asymptotic $p^\ast \propto g\,w = f$ (2026-12-16)
- [[ABC population Monte Carlo, moving a cloud of particles through a shrinking epsilon schedule]] - Cloud of particles moved with kernel $K_{t+1}$ through $\epsilon_1 > \dots > \epsilon_T$, weights prior over average kernel (2026-12-16)
- [[Neural density estimation, fitting a smooth density to all simulations instead of rejecting them]] - Smooth likelihood assumption, using all simulations via $D_{\rm KL}$ without rejection (2026-12-16)

### Pillar 3: Information Theory, Priors, and Model Selection (`03_Zettel/Theory/`)


- [[Fisher information matrix and Cramer-Rao bound]] - Score variance, log-likelihood curvature, Schwarz proof, exponential-family saturation, and Tegmark Gaussian formula (updated 2026-11-16; single-parameter bound machine-checked in Lean 4, 2026-11-21)
- [[Biased estimators, James-Stein shrinkage and the bias-variance trade-off]] - Biased Cramér-Rao numerator $(1+b'(\theta))^2$, James-Stein shrinkage, physics estimation against ML prediction, Ridge and LASSO priors (2026-11-16)
- [[Multivariate Gaussian Fisher matrix, trace representation and data matrix D]] - Rewriting $-2\ln\mathcal L = \mathrm{const} + \operatorname{Tr}[\ln C + C^{-1}D]$ with $\ln\det C = \operatorname{Tr}[\ln C]$ and $D_{ij} = (x_i-\mu_i)(x_j-\mu_j)$ (2026-11-16)
- [[Statistical estimators, unbiasedness and the search for the best unbiased estimator]] - Any function of the data, unbiased means no systematic error, mean against median against $x_{35}$, the BUE question and its answer (2026-11-11)
- [[Marginalized versus conditional parameter errors in Fisher forecasting]] - Inverse Fisher sub-matrices, parameter degradation factor, and cosmological degeneracies
- [[Uninformative priors and the principle of indifference]] - Jaynes' three cups, why uniform depends on parametrisation, and routes to objective priors
- [[Laplace quadratic approximation of the posterior]] - Second-order Taylor expansion at the MAP, $\sigma^2 = -1/L''(x_0)$, and Gaussian credible intervals without integration
- [[Transformation group invariance and Jeffreys prior]] - Location and scale invariance, Fisher matrix determinant, and coordinate invariance proof (class version added 2026-11-18)
- [[Jeffreys prior for the mean and the standard deviation of a Gaussian]] - $F(\mu) = 1/\sigma^2$ gives a flat prior, $F(\sigma) = 2/\sigma^2$ by the curvature or the fourth moment $3\sigma^4$ gives $1/\sigma$ (2026-11-18)
- [[Jeffreys prior in several parameters, marginalisation and the prior sensitivity check]] - $\sqrt{\det F}$ against marginalise first, $1/\sigma^2$ against $1/\sigma$, maximum entropy and reference priors, rerun with other priors and check the posterior (2026-11-18)
- [[Principle of maximum entropy in prior assignment]] - Shannon-Jaynes information entropy, Lagrange multiplier constraint optimization, and Gaussian derivation
- [[Bayesian evidence and model selection]] - Marginal likelihood integral, Laplace approximation, Occam factor, Jeffreys scale, and the Bayes factor for uniform priors and for nested Gaussian likelihoods
- [[Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes]] - Non-committal model prior, $B_{12}$ as average likelihood ratio times $\prod\Delta\phi/\prod\Delta\theta$, nested models leave only the extra ranges, the Ockham factor (2026-11-30)
- [[Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation]] - Peak against whole domain, tails count, proper priors whose ranges change $B$, plain MCMC is not enough (2026-11-30)
- [[Laplace approximation of the Bayes factor for nested models]] - Gaussian likelihoods, $(2\pi)^{-p/2}$, maximum likelihood ratio, $[\det H_2/\det H_1]^{1/2}$, Ockham penalty, slide 226 sign and factor 2 traps, $\Delta\chi^2$ threshold for $\Delta = 10\sigma$ (2026-11-30)
- [[Savage-Dickey density ratio for nested model comparison]] - Analytical Bayes factor shortcut from a single MCMC chain of the unconstrained model, with Prof. Liguori's exact derivation for one extra parameter and a separable prior (class route added 2026-11-30)
- [[Savage-Dickey ratio in practice, the marginal posterior of the extra parameter read from an MCMC chain]] - Histogram of $\psi$ from the complex model chain at $\psi_\ast$ over the prior, Gaussian case $B_{12} = \Delta e^{-n^2/2}/(\sqrt{2\pi}\sigma)$, tail samples and prior edge traps (2026-11-30)
- [[Why a parameter estimation MCMC chain cannot give the evidence, importance sampling toward the peak]] - The chain is already normalised, $\sum_i\mathcal L\pi\Delta\theta_i$ on its nodes is good at the peak and poor in the tails, "importance sampling in reverse" (2026-12-02)
- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]] - $E(\lambda) = \int \mathcal{L}^{\lambda}\pi\, d\theta$, $\ln Z = \int_0^1 \langle \ln\mathcal{L} \rangle_{\lambda}\, d\lambda$, and the annealing schedule (class version added 2026-12-02)
- [[Statistical mechanics analogy for Bayesian inference, evidence as partition function]] - Boltzmann distribution as posterior, partition function as evidence, temperature as $1/\lambda$ (class version added 2026-12-02)
- [[Prior volume shrinkage in nested sampling and the maximum of N uniform variables]] - $Z \simeq \sum_i \mathcal{L}_i (X_{i-1} - X_i)$, $X_i = t_i X_{i-1}$, and the proof that $\langle t \rangle = N/(N+1)$ (class version added 2026-12-02)
- [[Nested sampling as Lebesgue integration, the evidence as a one dimensional integral over prior volume]] - $X(\mathcal L^\ast)$ with the indicator, $X(0) = 1$, $X(\mathcal L_{\max}) = 0$, slice the codomain, $\mathcal Z = \int_0^1\mathcal L\,dX$ by the layer cake identity (2026-12-02)
- [[Live and dead points in nested sampling, the constrained prior draw and its falling acceptance]] - Kill the lowest likelihood, redraw from the prior above it, acceptance $X_i \approx e^{-i/n}$ under blind rejection, live points as a guide (2026-12-02)
- [[Forecasting the Bayes factor with the Fisher matrix and a shifted fiducial for the nested model]] - Gaussian likelihood with covariance ^{-1}$, Laplace evidence, conditional mean shift for the nested model, expected $\ln B$ against $\Delta\gamma$ (2026-12-09)

### Pillar 4: Cosmological Applications and Large-Scale Structure (`03_Zettel/Theory/`)


- [[CMB angular power spectrum estimator and cosmic variance]] - Spherical harmonic coefficients $a_{\ell m}$, statistical isotropy, $(2\ell+1)$ degrees of freedom, and cosmic variance limit
- [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]] - Inverted Wishart distribution at low multipoles, chi-squared transition, and multi-field polarization covariance
- [[Spatial two-point correlation function and Landy-Szalay estimator]] - Point processes, normalized pair counts $DD, DR, RR$, and first-order variance cancellation
- [[Galaxy power spectrum and Poisson shot noise]] - Wiener-Khinchin theorem, discrete particle sampling, and the $1/\bar{n}$ shot noise floor
- [[Feldman-Kaiser-Peacock optimal weighting for galaxy surveys]] - Calculus of variations minimization, dense versus sparse survey limits, and BAO weighting
- [[Bayesian hierarchical modeling for Type Ia supernovae]] - Directed Acyclic Graph, latent true distance modulus, Tripp standardization marginalization, and Malmquist bias correction
- [[Straight line through the origin with errors on both axes, the toy Bayesian hierarchical model]] - Latent true values, $\delta(y - mx)$ as the theory term, perpendicular distance in $(\hat y - m\hat x)^2/(1+m^2)$, improper flat slope prior, Gibbs conditionals (2026-11-23)
- [[Degeneracy between H0 and the SN Ia absolute magnitude]] - $5\log_{10}(H_0 d_L) = m - \mathcal M$, only the shape of the Hubble diagram from SNe, distance ladder for $H_0$ (2026-11-25)
- [[Observed against true redshift in a hierarchical model, when the Gaussian swap is allowed]] - $p(\hat z \mid z)\pi(z)$ equals $\mathcal N(z \mid \hat z, \sigma_z)$ only for flat $\pi(z)$, fails for photometric redshifts (2026-11-25)
- [[Cosmological fluctuations as a Gaussian random field, data as signal plus noise]] - Signal itself random from quantum initial conditions, zero mean, variance from the power spectrum, $\boldsymbol{d} \sim \mathcal{N}(\boldsymbol{0}, S + N)$
- [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]] - Independent signal and noise, $C = C_S + C_N$, parameters in the covariance, $\mathcal O(N_{\rm pix}^3)$ per call (2026-11-04)
- [[CMB signal covariance as the Legendre transform of the angular power spectrum]] - $C_S^{ij} = \sum_\ell\frac{2\ell+1}{4\pi}C_\ell P_\ell(\cos\theta_{ij})$ by the addition theorem, inverse $C_\ell = 2\pi\int\xi P_\ell\,d\mu$, dense in pixel space (2026-11-04)
- [[Full sky harmonic space likelihood of the CMB, a product over multipoles]] - Diagonal $a_{\ell m}$ covariance on the full sky, $2\ell+1$ real degrees of freedom, $-2\ln\mathcal L_\ell = (2\ell+1)[\ln C_\ell + \hat C_\ell/C_\ell]$, maximum at $\hat C_\ell$ (2026-11-04)
- [[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]] - Three noise assumptions, pixelised sums, $N_\ell = C_n\Delta\Omega = 4\pi C_n/N_{\rm pix}$, flat in $\ell$ (2026-11-04)
- [[COBE, WMAP and Planck, resolution, ell_max and why precision made the analysis harder]] - $N_{\rm pix}$, beam and $\ell_{\max}$ of the three satellites, peak ratios, B modes, why lower noise means harder analysis (2026-11-09)
- [[Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky]] - $\tilde a_{\ell m} = \sum a_{\ell'm'}K_{\ell m\ell'm'}$, dense cut sky covariance, $\langle\tilde C\rangle = MC$ and the $M^{-1}$ correction (2026-11-09)
- [[Two step CMB inference, power spectrum estimation then cosmological parameters]] - The $C_\ell$ as a sufficient statistic, estimate them first, then fit $\theta$, low $\ell$ pixel and high $\ell$ pseudo-$C_\ell$ split (2026-11-09)
- [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]] - $\chi^2$ in $\hat Z - Z(\theta)$, covariance from $10^4$ simulations at one fiducial cosmology, Planck took $Z = C_\ell$ (2026-11-09)
- [[Simulating CMB skies, Gaussian a_lm draws and testing an estimator on many universes]] - Boltzmann code, Gaussian $a_{\ell m}$, HEALPix map, a thousand universes, average converges to $C_\ell$, the scatter is cosmic variance (2026-11-11)
- [[Cosmic variance, instrumental noise and the three regimes of a CMB experiment]] - Cosmic variance dominated, signal dominated, noise dominated, and what moves the borders (2026-11-11)
- [[WMAP first year MCMC, why a grid fails and how the chains were tuned]] - Verde et al. 2003, $20^6$ grid points, $\theta_A$ against the curvature and $H_0$ degeneracy, step size, four chains, poor mixing figure (2026-11-11)

---

## Course Exercises and Problem Sets


One note per problem for all 12 problems (1 to 7 written 2026-10-26, all 12 rewritten 2026-10-27 and bidirectionally synced on 2026-12-21 with all Sep–Nov 2026 lectures, Master Lecture Notes `01` to `11`, zettels, and 05 Astro-Statistics and Cosmology Checklist), in `02_Literature/Lectures/Astrostatistics/Homework/`, from homework_astrostatistics.pdf. Only problems 1 and 7 need code (`hw01_coin.py`, `hw07_bivariate.py` in `code/`, both verified on 2026-12-21; write-up of Problems 1–3 in `submission/homework_01-03.pdf`). One problem can be asked at random in the oral.

1. [[Homework 01 - Coin toss posterior with a uniform and a Gaussian prior]] - Beta posterior, the Gaussian prior is worth about 21 tosses (precisions add), the uniform prior converges faster to the right answer because the Gaussian one is centred on the wrong value, bias fades like $9.2/\sqrt N$ widths.
2. [[Homework 02 - Two politicians and sequential testimony]] - $P(S) = 4/5$ after A, $4/7$ after B, a frequent liar's agreement lowers the belief (likelihood ratio $1/3$).
3. [[Homework 03 - Bacillum Bayesianum and the base rate]] - $P(D \mid +) = 19/118 \approx 0.16$, base rate fallacy, a second independent test gives 0.78.
4. [[Homework 04 - Characteristic function of the multivariate Gaussian]] - $\phi = e^{-i\boldsymbol\mu^T\boldsymbol k - \frac12\boldsymbol k^TC\boldsymbol k}$ by square completion (with the complex shift justified) and by rotation.
5. [[Homework 05 - Moments of the multivariate Gaussian from the characteristic function]] - mean and covariance by differentiation, cumulants, Isserlis fourth moment.
6. [[Homework 06 - The characteristic function of a Gaussian is a Gaussian]] - covariance $\Sigma$ in $\boldsymbol x$ becomes $\Sigma^{-1}$ in $\boldsymbol k$, the mean is a phase.
7. [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs]] - marginal 95% $X_1 \in [1.648, 6.352]$, $X_2 \in [0.236, 3.764]$, conditional widths shrink by $\sqrt{1-\rho^2} = 0.76$, three hand written samplers agree, Gibbs $\tau_{\rm int} = (1+\rho^2)/(1-\rho^2) \approx 2.5$.
8. [[Homework 08 - Template fitting and the generalised least squares amplitudes]] - $\hat{\boldsymbol A} = (TC^{-1}T^T)^{-1}TC^{-1}\boldsymbol d$, exact Gaussian posterior with covariance $F^{-1}$, unbiased, saturates Cramér-Rao.
9. [[Homework 09 - Straight line fit, MAP estimate and parameter covariance]] - usual regression formulae from problem 8 with templates $\boldsymbol x$ and $\boldsymbol 1$, $\operatorname{cov}(\omega, b) = -\sigma^2\bar x/\sum(x_i - \bar x)^2$, centring decorrelates.
10. [[Homework 10 - LASSO and ridge regression as MAP estimates]] - penalty $= -2\sigma^2\ln(\text{prior})$, Laplace gives LASSO and soft thresholding, Gaussian gives ridge, the sheet's sums from $j = 1$ mean a flat prior on $\beta_0$.
11. [[Homework 11 - Analytic marginalisation over a linear amplitude]] - profile likelihood times $\sqrt{2\pi/\bar x^TC^{-1}\bar x}$, same as infinite prior variance along the template.
12. [[Homework 12 - Bayesian spectrum analysis and the periodogram]] - exact sums $c, s = N/2 \pm \frac12\cos(2\omega t_{\rm mid})D_N$, $P(\omega \mid D) \propto e^{C(\omega)/2\sigma^2}$, least squares equals MAP when $\det M$ is flat, i.e. $N\lvert\sin\omega\Delta\rvert \gg 1$. The sheet has swapped $s$, $c$ labels and three other typos.

- [[Homework_Problems_and_Solutions\|Homework Problems & Solutions]] (older combined file, superseded by the 12 notes above; $\boldsymbol\mu = (4, 2)$ in Problem 7 and convention flags synced on 2026-12-21)
  Complete analytical solutions and Python algorithms for all twelve course homework problem sets
  - Problem 1 - Coin tossing simulation with uniform versus Gaussian priors, asymptotic convergence.
  - Problem 2 - Politician testimony credibility updating under lying probabilities.
  - Problem 3 - Bacillum Bayesianum medical screening and base rate fallacy.
  - Problem 4 - Proof of multivariate Gaussian characteristic function via two methods.
  - Problem 5 - Moment generation via characteristic function differentiation.
  - Problem 6 - Characteristic function of multivariate Gaussian as an unnormalized Gaussian.
  - Problem 7 - Bivariate Gaussian marginalization versus conditioning, with Cholesky, Metropolis-Hastings, and Gibbs sampling Python code.
  - Problem 8 - Template fitting and chi-squared minimization.
  - Problem 9 - Linear regression as a MAP problem with parameter covariance.
  - Problem 10 - Regularized regression, showing Laplace prior yields LASSO and Gaussian prior yields Ridge.
  - Problem 11 - Analytical marginalization of an amplitude parameter in Gaussian likelihoods.
  - Problem 12 - Bayesian spectral analysis, high-frequency limit, analytical amplitude marginalization, and derivation of the Lomb-Scargle periodogram.

---

## Literature & Primary Sources


### Course material from Prof. Liguori (`02_Literature/Book/ASTRO-STATISTICS AND COSMOLOGY/`)


- Handwritten notes, 2023 version (178 pages). Pages 1 to 156 are identical to the 2020 version. Pages 158 to 178 are a Model Selection section that the 2020 version does not have (Bayes factor and Ockham factor pp. 158 to 162, Savage-Dickey pp. 162 to 166, simulated annealing pp. 167 to 169, statistical mechanics analogy pp. 169 to 175, nested sampling pp. 175 to 178).
- Handwritten notes, 2020 version (158 pages). Kept because its p. 157, one step of the Gelman-Rubin exercise, is missing from the 2023 version.
- Typed lecture notes (106 pages), slides, October 2023 (231 slides), model selection notes (9 pages), homework problems, PhD lectures on the CMB (127 slides).
- Exam papers and guidelines in [[02_Literature/Papers/17_Astro_Statistics/00_Exam_Paper_List\|Astro-Statistics exam, paper list]].

### Papers


Canonical and modern arXiv astro-ph.IM/stat.ME benchmark papers underlying the Bayesian inference and GP-regression methodology above.

- [[Trotta_2008_Bayes_in_the_Sky\|Trotta (2008) — Bayes in the Sky]] — Bayesian evidence, Bayes factors, the Bayesian Occam's razor
- [[Speagle_2020_dynesty_Nested_Sampling\|Speagle (2020) — dynesty Dynamic Nested Sampling]] — adaptive live-point allocation for evidence + posterior estimation
- Aigrain & Foreman-Mackey (2023) — GP Regression for Astronomical Time Series — kernel choice, the joint-vs-sequential-fitting caution

---

## Cross-Course Connections and Synapses


- Early universe cosmology - Primordial inflationary perturbation spectrum $P_\mathcal{R}(k)$, scalar spectral index $n_s$, tensor-to-scalar ratio $r$, and primordial non-Gaussianity $f_{\text{NL}}$.
- [[Observational_Cosmology_MOC\|Observational Cosmology MOC]] - Observational distance ladder, Cepheids, galaxy redshift catalogs, gravitational lensing, and cosmic shear bandpowers.
- [[Mathematical_Numerical_Methods_MOC\|Mathematical & Numerical Methods MOC]] - Numerical linear algebra, Cholesky decomposition, eigenvalue problems, and optimization algorithms.
- [[Bayesian Inference and Bayes Theorem in Astronomy]] - Foundational zettel on Bayesian inverse problems in astrophysical settings.

---

## Master Figure Index (Astro-Statistics and Cosmology)


> Every figure is a page or crop from the course material (slides, lecture notes, handwritten notes), Jessica's own class pages, or Wikipedia. Nothing is drawn or plotted by us. Slides that were only section titles or off topic were removed on 2026-10-27.

| Asset | What it shows | Source | Used in |
| :--- | :--- | :--- | :--- |
| `2026-10-07_astrostat_hn_p20_model.png` | Gaussian peak of amplitude $A$ on a flat background $B$ | astrostat_handwritten_notes_2023.pdf, p. 20 | 2026-10-07 lecture, [[Poisson likelihood for a Gaussian peak on a flat background]] |
| `2026-10-07_astrostat_hn_p22_contours.png` | 68% and 95% credible regions in the $(A, B)$ plane | astrostat_handwritten_notes_2023.pdf, p. 22 | 2026-10-07 lecture, [[Joint credible regions and posterior contours in two parameters]] |
| `2026-10-07_astrostat_hn_p26_ellipse.png` | Error ellipse $Q = k$ with principal axes along the eigenvectors | astrostat_handwritten_notes_2023.pdf, p. 26 | 2026-10-07 lecture, [[Error ellipse from the eigenvectors of the precision matrix]] |
| `2026-10-07_astrostat_hn_p26_uncorrelated.png` | Uncorrelated case $H_{12} = 0$, axes aligned | astrostat_handwritten_notes_2023.pdf, p. 26 | 2026-10-07 lecture |
| `2026-10-07_astrostat_hn_p27_correlation.png` | Uncorrelated against large correlation, sign of the covariance | astrostat_handwritten_notes_2023.pdf, p. 27 | 2026-10-07 lecture, [[Parameter correlation and the degradation of marginalized error bars]], [[Parameter degeneracy and well-measured linear combinations]] |
| `2026-10-28_astrostat_mixing_sketch.jpg` | Poor and good mixing of three chains in the $(\theta_1, \theta_2)$ plane | Jessica's class notes, 2026-10-28, redrawn from slide 122 | 2026-10-28 lecture, [[Trace plots, burn-in, poor mixing and multiple chains]] |
| `2026-11-04_astrostat_class_notes_p1.jpg`, `_p2.jpg` | Jessica's class pages, end of lecture 8 and lecture 9 | Jessica's class notes, 2026-11-04 | 2026-11-04 lecture |
| `astrostat_slide141_cmb_analysis_nutshell.png` | CMB data analysis in five steps, TOD to map to $C_\ell$ to parameters | slide 141 | 2026-11-04 lecture, [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]] |
| `astrostat_slide143_cmb_likelihood.png` | Signal plus noise, pixel space likelihood | slide 143 | 2026-11-04 lecture, [[CMB pixel space likelihood, signal plus noise covariance and the inversion problem]] |
| `astrostat_slide144_signal_covariance.png` | Legendre series of $C_\ell$, harmonic space likelihood ($1/4\pi$ missing) | slide 144 | 2026-11-04 lecture, [[CMB signal covariance as the Legendre transform of the angular power spectrum]], [[Full sky harmonic space likelihood of the CMB, a product over multipoles]] |
| `astrostat_slide145_noise_covariance.png`, `astrostat_slide146_noise_power_spectrum.png` | White uniform noise, $N_\ell = C_n\Delta\Omega$ | slides 145 and 146 | 2026-11-04 lecture, [[White uniform noise power spectrum, N_ell equal to the pixel variance times the pixel area]] |
| `astrostat_slide147_beam.png`, `astrostat_slide148_cobe_wmap_planck.png` | Gaussian beam, and COBE, WMAP, Planck with $N_{\rm pix}$, FWHM, $\ell_{\max}$ | slides 147 and 148 | 2026-11-09 lecture, [[COBE, WMAP and Planck, resolution, ell_max and why precision made the analysis harder]] |
| `astrostat_slide149_power_spectrum_estimation.png`, `astrostat_slide151_two_step_compression.png` | Why the pixel likelihood fails, lossless compression to the $C_\ell$ | slides 149 and 151 | 2026-11-09 lecture, [[Two step CMB inference, power spectrum estimation then cosmological parameters]] |
| `astrostat_slide150_planck_frequency_maps.png` | The sky in the nine Planck channels (ESA and the Planck Collaboration) | slide 150 | 2026-11-09 lecture, [[Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky]] |
| `astrostat_slide152_pseudo_cl_chi2.png`, `astrostat_slide155_gamma_and_mask_coupling.png`, `astrostat_slide156_mask_coupling_matrix.png` | Pseudo-$C_\ell$ as a rescaled $\chi^2$, gamma distribution, mask coupling and $M^{-1}$ | slides 152, 155, 156 | 2026-11-09 lecture, [[Exact CMB Wishart likelihood and Gaussian high-multipole limit]], [[Sky mask breaks isotropy, the coupling kernel that mixes multipoles on the cut sky]] |
| `astrostat_slide153_pseudo_cl_simulations.png`, `astrostat_slide157_approximate_quadratic_likelihood.png` | Pseudo-$C_\ell$ from simulations, the Planck quadratic likelihood | slides 153 and 157 | 2026-11-09 lecture, [[Approximate Gaussian likelihood for the pseudo-C_ell with a covariance from simulations]] |
| `astrostat_slide154_cosmic_variance.png` | Cosmic variance, the four point function and $2/(2\ell+1)$ | slide 154 | 2026-11-11 lecture, [[CMB angular power spectrum estimator and cosmic variance]] |
| `astrostat_slide184_fisher_estimators.png`, `astrostat_slide185_fisher_matrix_cramer_rao.png`, `astrostat_slide186_best_unbiased_estimator.png` | Estimators and unbiasedness, the Fisher matrix and Cramér-Rao bound, ML as the best unbiased estimator | slides 184 to 186 | 2026-11-11 lecture, [[Statistical estimators, unbiasedness and the search for the best unbiased estimator]], [[Fisher information matrix and Cramer-Rao bound]] |
| `astrostat_phd_p94_parameter_sensitivity.png` | CMB temperature spectrum against baryons, matter, curvature, dark energy and $w$ | PhD_lectures.pdf, p. 94 | 2026-10-07 lecture, [[Parameter degeneracy and well-measured linear combinations]] |
| `astrostat_bhm_p01.png` | Handwritten summary of the BHM for SNe Ia, page 1 | BHM_Summary.pdf, p. 1 | [[09_Bayesian_Hierarchical_Models_for_Type_Ia_Supernovae]] |
| `astrostat_bhm_p03.png` | Handwritten summary of the BHM for SNe Ia, page 3 | BHM_Summary.pdf, p. 3 | [[09_Bayesian_Hierarchical_Models_for_Type_Ia_Supernovae]] |
| `march2011_fig1_bhm_graph.png` | Graph of the SN Ia BHM (March et al. 2011, Fig. 1) | paper p. 6, [arXiv:1102.3237](https://arxiv.org/abs/1102.3237) | [[Bayesian hierarchical modeling for Type Ia supernovae]], 2026-11-25 lecture |
| `march2011_fig4_chi2_vs_bhm.png` | $\chi^2$ against BHM contours on a mock catalogue (March et al. 2011, Fig. 4, slide 182) | paper p. 12 | [[Bayesian hierarchical modeling for Type Ia supernovae]], 2026-11-25 lecture |
| `astrostat_slide221_model_probability_bayes_factor.png`, `astrostat_slide224_uniform_priors_occam.png` | Probability of a model, evidence, Bayes factor, and its split into average likelihood ratio and Ockham's factor | slides 221 and 224 | 2026-11-30 lecture |
| `astrostat_slide226_laplace_gaussian_likelihoods.png`, `astrostat_slide227_laplace_bayes_factor_nested.png` | Gaussian likelihoods and the Bayes factor in the Laplace approximation (slide 226 has $p = N_1 - N_2$, read $N_2 - N_1$) | slides 226 and 227 | 2026-11-30 lecture, [[Laplace approximation of the Bayes factor for nested models]] |
| `astrostat_liguori_p02.png` | Chapter 1, the basics of Bayesian statistics | notes_liguori_astrostatistics.pdf, p. 2 | [[01_Plausible_Reasoning_Cox_Theorem_and_Bayesian_Foundations]] |
| `astrostat_liguori_p10.png` | Chapter 2, parameter estimation, introduction | notes_liguori_astrostatistics.pdf, p. 10 | [[02_Parameter_Estimation_Gaussian_Noise_and_Credible_Intervals]] |
| `astrostat_liguori_p18.png` | Section 2.3.1, coin tossing | notes_liguori_astrostatistics.pdf, p. 18 | [[02_Parameter_Estimation_Gaussian_Noise_and_Credible_Intervals]] |
| `astrostat_model_p01.png` | Handwritten model selection notes, page 1 | model_selection_notes.pdf, p. 1 | [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]] |
| `astrostat_model_p02.png` | Handwritten model selection notes, page 2 | model_selection_notes.pdf, p. 2 | [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]] |
| `astrostat_model_p04.png` | Handwritten model selection notes, page 4 | model_selection_notes.pdf, p. 4 | [[11_Model_Selection_Bayesian_Evidence_and_Savage_Dickey_Ratio]] |

---

## Professor Michele Liguori Oral Exam Defense Preparation Matrix


| Exam Question | Governing Equation(s) | Blackboard Derivation Flow & Strategy | Professor Trap Points & Pitfalls |
| :--- | :--- | :--- | :--- |
| **1. Cox Theorem and the Foundation of Bayesian Inference** | $P(A \cap B \\\| I) = P(A \\\| B, I) P(B \\\| I)$<br>$P(A \\\| I) + P(\neg A \\\| I) = 1$ | 1. State Jaynes-Cox desiderata: real number representation of plausibility, qualitative correspondence to common sense, and internal consistency.<br>2. Use associativity of boolean conjunction $(A \wedge B) \wedge C = A \wedge (B \wedge C)$ to formulate Abel's functional equation for plausibility function $F(F(x,y), z) = F(x, F(y,z))$.<br>3. Show that any monotonic transformation maps plausibility onto standard probability theory.<br>4. Prove Bayes' theorem as a trivial corollary of commutativity of boolean conjunction. | **Trap**: Confusing degrees of belief with frequentist limiting frequencies; claiming Cox's theorem is a physical law rather than an axiomatic consistency theorem. |
| **2. Fisher Information Matrix and Cramér-Rao Bound** | $F_{ij} = -\left\langle \frac{\partial^2 \ln \mathcal{L}}{\partial \theta_i \partial \theta_j} \right\rangle$<br>$\sigma(\theta_i) \ge \sqrt{(F^{-1})_{ii}}$ | 1. Define score function $S_i = \frac{\partial \ln \mathcal{L}}{\partial \theta_i}$ and show $\langle S_i \rangle = 0$.<br>2. Prove equivalence between Hessian of log-likelihood and variance of score: $\langle S_i S_j \rangle = -\langle \partial_i \partial_j \ln \mathcal{L} \rangle = F_{ij}$.<br>3. Apply Cauchy-Schwarz inequality to $\operatorname{Cov}(\hat{\theta}_i, S_j)$ for an unbiased estimator to derive the Cramér-Rao bound.<br>4. Derive Fisher matrix for Gaussian data: $F_{ij} = \frac{1}{2}\operatorname{Tr}[C^{-1} C_{,i} C^{-1} C_{,j}] + \mu_{,i}^T C^{-1} \mu_{,j}$.<br>5. Graph marginal vs conditional ellipses. | **Trap**: Inverting individual diagonal elements $1/\sqrt{F_{ii}}$ instead of inverting the full matrix $(F^{-1})_{ii}$ to obtain marginalized errors. Neglecting parameter degeneracies. |
| **3. Hierarchical Bayesian Modeling (BHM) for SNe Ia** | $P(\theta, \\{\mu_i\\}, \sigma_{\mathrm{int}} \\\| D) \propto$<br>$\prod_i P(m_i \\\| \mu_i) P(\mu_i \\\| z_i, \theta) \pi(\theta)$ | 1. Draw the Directed Acyclic Graph (DAG) separating hyperparameters, latent true distances $\mu_i$, and noisy measurements $(m_i, x_{1,i}, c_i)$.<br>2. Formulate the marginal likelihood integrating out individual latent distances analytically under Gaussian assumptions.<br>3. Explain why naive weighted $\chi^2$ minimization suffers from Malmquist bias (flux-limited sample truncation).<br>4. Demonstrate how incorporating intrinsic dispersion $\sigma_{\mathrm{int}}$ as an inferential parameter prevents underestimating cosmological uncertainties on $w$ and $\Omega_m$. | **Trap**: Setting intrinsic dispersion $\sigma_{\mathrm{int}} = 0$ or placing it outside the likelihood normalization, which biases the dark energy equation of state $w$. |
| **4. Savage-Dickey Density Ratio for Nested Hypotheses** | $B_{01} \equiv \frac{P(D \\\| M_0)}{P(D \\\| M_1)} = \frac{P(\omega_0 \\\| D, M_1)}{\pi(\omega_0 \\\| M_1)}$ | 1. Define nested models where $M_0$ fixes parameter $\omega = \omega_0$ while $M_1$ allows $\omega$ to vary freely.<br>2. Express marginal likelihood (evidence) under $M_1$: $\mathcal{Z}_1 = \int d\theta d\omega P(D \\\| \theta, \omega) \pi(\theta, \omega)$.<br>3. Assume separable prior $\pi(\theta, \omega \\\| M_1) = \pi(\theta \\\| \omega, M_1) \pi(\omega \\\| M_1)$ with $\pi(\theta \\\| \omega_0, M_1) = \pi(\theta \\\| M_0)$.<br>4. Apply Bayes' theorem to write posterior $P(\omega \\\| D, M_1)$ and evaluate at $\omega = \omega_0$, yielding the exact density ratio.<br>5. Explain the Occam factor: why an unnecessarily flexible model is penalized if the data do not require it. | **Trap**: Forgetting the prior separability condition; failing to evaluate the posterior at the nested value $\omega_0$; confusing $B_{01}$ with posterior odds (ignoring prior model odds). |
| **5. Two-Parameter Gaussian Approximation, Covariance and Degeneracy** | $\Sigma = -H^{-1}$<br>$\sigma_x^2 = \frac{-H_{22}}{H_{11}H_{22} - H_{12}^2}$ | 1. Define $L = \ln p(x, y \\\| D, I)$ and find $(x_0, y_0)$ from $\nabla L = 0$.<br>2. Taylor expand to second order and define the Hessian $H_{ij}$.<br>3. Exponentiate and identify the bivariate Gaussian with $\Sigma = -H^{-1}$.<br>4. Invert the $2 \times 2$ matrix and read $\sigma_x^2$, $\sigma_y^2$, $\sigma_{xy}$ as marginalised quantities.<br>5. Solve $(-H)\boldsymbol{e} = \lambda \boldsymbol{e}$ and draw the ellipse $Q = k$.<br>6. Discuss $H_{12} = 0$ and $\det H \to 0$, with the wide beam example measuring only $A + B$. | **Trap**: Quoting $1/\sqrt{-H_{11}}$ as the error bar when parameters are correlated; dropping the minus sign in $\Sigma = -H^{-1}$; saying that degenerate parameters carry no information instead of naming the well measured linear combination. |
| **6. When Is Least Squares the Right Answer?** | $-2\ln P = \chi^2 + \text{const}$<br>$\chi^2 = (\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta))^T C^{-1}(\boldsymbol{d} - \boldsymbol\mu(\boldsymbol\theta))$<br>$\nabla L = A\boldsymbol{x} + \boldsymbol{c} \Rightarrow \Sigma = -A^{-1}$ | 1. Recipe, $\nabla L(\boldsymbol{x}_0) = 0$ and negative curvature, and why it is a hard nonlinear system in general.<br>2. Linear gradient, linear system, constant Hessian, exact Gaussian posterior, $\mathcal{O}(n^3)$ cost.<br>3. Conditions, Gaussian likelihood, $C$ independent of the parameters, mean linear, flat prior (the Gaussian linear model).<br>4. Ladder, MAP to $\chi^2$ (Gaussian noise, fixed $C$, flat prior) to least squares (linear mean).<br>5. Independent data give $\chi^2 = \sum_i (d_i - \mu_i)^2/\sigma_i^2$ and the weighted mean.<br>6. Nonlinear case, Newton-Raphson, then Monte Carlo. | **Trap**: Saying Gaussian noise alone gives a Gaussian posterior; saying chi-square minimisation needs a linear model (it needs Gaussian noise and fixed $C$); calling the linear case a Laplace approximation when it is exact. |
| **7. Unknown Noise, Newton-Raphson, and Why Monte Carlo** | $P(\mu \mid \boldsymbol d) \propto [\sum_i (d_i - \mu)^2]^{-(N-1)/2}$<br>$\boldsymbol{x}_0 = \boldsymbol{x}_1 - [\nabla\nabla L(\boldsymbol{x}_1)]^{-1}\nabla L(\boldsymbol{x}_1)$<br>$\langle g \rangle \simeq \frac1N\sum_k g(\boldsymbol\theta_k)$, $\sigma_{\hat E}/\hat E \sim N^{-1/2}$ | 1. Likelihood with $\sigma^{-N}$, location and scale parameters, marginalise $\sigma$ with $\sigma = 1/t$.<br>2. Maximise, $\hat\mu = \bar d$. Curvature gives $S/\sqrt N$ with $S^2 = \sum_i (d_i - \hat\mu)^2/(N-1)$, explain Bessel's correction.<br>3. Nonlinear $\nabla L$. Expand at a trial point keeping the gradient term, differentiate, solve, iterate.<br>4. Failure modes, local maxima, flat tails, Hessian cost, degeneracies. One step from close by is QML.<br>5. Every posterior output is an average, sample and average, $1/\sqrt N$.<br>6. Rejection acceptance is a volume ratio, collapses with dimension, so build a chain. | **Trap**: Calling a flat prior on $\sigma$ uninformative; dropping $\sigma^{-N}$; dividing by $N$; forgetting the gradient term away from the peak; saying the Monte Carlo cost is dimension free when drawing the samples is the hard part. |
| **8. Markov Chains, Detailed Balance and Metropolis-Hastings** | $p(y) = \sum_x T(y \mid x)\,p(x)$, $p_n = T^n p_0$<br>$T(x \mid y)\,p(y) = T(y \mid x)\,p(x)$<br>$\alpha = \min\left\\{\frac{\tilde p(y)\,Q(x \mid y)}{\tilde p(x)\,Q(y \mid x)}, 1\right\\}$ | 1. Why a chain, rejection fails in many dimensions, propose a move from the last point.<br>2. Markov property on a discrete $\Omega$, stationary chain, transition matrix, the frog.<br>3. Irreducible, aperiodic, positive recurrent, each with its reason for the histogram.<br>4. Stationary distribution as a marginalisation fixed point, the theorem (exists, unique, independent of $p_0$), each jump then samples $p$.<br>5. Detailed balance, three line proof, irreducibility still needed, burn-in.<br>6. Metropolis-Hastings, proposal then accept/reject, symmetric case, uphill always, downhill with the ratio, repeat the point on rejection, $Z$ cancels. | **Trap**: Confusing a stationary chain ($T$ fixed in time) with a stationary distribution; calling detailed balance necessary or enough for convergence; keeping burn-in samples; dropping rejected (repeated) points; inverting the $Q$ ratio. |
| **9. Proving Metropolis-Hastings, Gibbs Sampling, and Checking a Chain** | $T(y \mid x)p(x) = \min\\{p(y)Q(x \mid y), p(x)Q(y \mid x)\\}$<br>$\theta_i \sim p(\theta_i \mid \boldsymbol\theta_{-i})$ with the newest values<br>$\bar\theta(n) = \frac1n\sum_{k\le n}\theta^{(k)}$, $N_{\rm eff} = N/\tau$ | 1. Detailed balance for Metropolis-Hastings with $\min\\{a/b,1\\} = \min\\{a,b\\}/b$, drop the tilde, recognise $T(x \mid y)p(y)$. The stationary distribution is the posterior because $\tilde p$ is in $\alpha$.<br>2. Limits, isotropic moves in many dimensions, degeneracies, change of variables.<br>3. Gibbs, conditionals, sequential or random scan, updated values (Gauss-Seidel), single step is Metropolis-Hastings with $\alpha = 1$.<br>4. Gibbs pros (no rejection, sticky) and cons (conditionals needed, staircase on degenerate ellipses), so Hamiltonian Monte Carlo.<br>5. Proposal scale, pilot chain thrown away, fixed $Q$.<br>6. Marginals by histogram, Monte Carlo error much smaller than statistical error, running mean trace plot, burn-in, poor mixing, several chains, $N_{\rm eff}$. | **Trap**: Forgetting that detailed balance gives neither irreducibility nor aperiodicity; conditioning on old values in Gibbs; saying a sequential Gibbs sweep satisfies detailed balance; tuning the step inside a chain; trusting one flat trace plot; using $N$ instead of $N_{\rm eff}$. |

| **10. Gelman-Rubin, Autocorrelation and Hamiltonian Monte Carlo** | $\hat V = \frac{n-1}{n}W + \frac Bn$, $\hat R = \hat V/W \le 1.02$<br>$\mathrm{Var}(\bar\theta) = \frac{\tau_f}{N}\sigma_\theta^2$, $\tau_f = 1 + 2\sum_{\tau \ge 1}\rho_\theta(\tau)$<br>$\pi(\vec p, \vec q) = e^{-H}$, $H = K + V$, $V = -\log\pi(\vec q)$ | 1. Draw poor and good mixing. A trace plot cannot tell them apart.<br>2. Define $\bar\theta^J$, $s^J$, $w^J$, add and subtract $\mu$ to get $s^J = \frac{n-1}{n}w^J + \mathrm{var}(\bar\theta^J)$.<br>3. Replace the last term by $B/n$, pool to $W$, form $\hat V$ and $\hat R$.<br>4. Derive $\mathrm{Var}(\bar\theta)$ from the double sum over covariances, then $\tau_f$ and $N_{\rm eff}$.<br>5. Typical set, why Metropolis-Hastings and Gibbs struggle. Add momenta, chosen $\pi(\vec p \mid \vec q) = \mathcal N(0, M)$.<br>6. Hamilton's equations conserve $H$, the momentum redraw changes contour, marginalise $\vec p$, accept or reject for numerical error. | **Trap**: Blaming $B$ when the bias is in $W$; chains started close together; treating $\hat R \simeq 1$ as proof (a second mode can be missed); confusing the error on the mean with the posterior width; the slide 123 prefactor, which gives $\rho(0) = 1/n$; forgetting that the momentum redraw is what changes contour; saying exact integration is possible in practice. |
| **11. The CMB Likelihood in Pixel and Harmonic Space** | $C = C_S + C_N$, $\mathcal L = \frac{e^{-\frac12\Delta^TC^{-1}\Delta}}{(2\pi)^{N/2}\sqrt{\det C}}$<br>$C_S^{ij} = \sum_\ell\frac{2\ell+1}{4\pi}C_\ell P_\ell(\cos\theta_{ij})$<br>$-2\ln\mathcal L_\ell = (2\ell+1)[\ln C_\ell + \hat C_\ell/C_\ell]$, $N_\ell = C_n\Delta\Omega$ | 1. Expand $\Delta T/T$ in $Y_{\ell m}$, $\langle a_{\ell m}a^\ast_{\ell'm'}\rangle = C_\ell\delta\delta$.<br>2. Signal and noise zero mean Gaussians, independent, covariances add, write the pixel likelihood.<br>3. Derive $C_S^{ij}$ with the addition theorem, dense matrix, $\mathcal O(N_{\rm pix}^3)$.<br>4. Full sky, harmonic basis, diagonal, product over $\ell m$, maximum at $\hat C_\ell$.<br>5. White uniform noise, pixelise, Kronecker delta and orthonormality give $N_\ell = C_n\Delta\Omega$, data variance $C_\ell + N_\ell$. | **Trap**: dropping $1/4\pi$ (as slide 144 does); claiming the harmonic covariance is diagonal with a mask; putting $\theta$ in the mean; mixing $\delta^\ast(\vec k_2)$ with $\delta_D(\vec k_1+\vec k_2)$; forgetting $a_{\ell,-m} = (-1)^ma^\ast_{\ell m}$ when counting degrees of freedom. |
| **12. From the Map to the Parameters on Real Data** | $\tilde a_{\ell m} = \sum a_{\ell'm'}K_{\ell m\ell'm'}$, $\langle\tilde C_\ell\rangle = \sum_{\ell'}M_{\ell\ell'}C_{\ell'}$<br>$\frac{(2\ell+1)\hat C_\ell}{C_\ell}\sim\chi^2_{2\ell+1}$<br>$\chi^2 = (\hat Z - Z)^T{\rm Cov}^{-1}(\hat Z - Z)$ | 1. Why brute force fails, $C^{-1}$ with $10^7$ pixels, COBE to Planck.<br>2. Full sky diagonal case and the chain on $\theta$ (the class exercise).<br>3. Mask, derive the kernel $K$ and the dense cut sky covariance. Noise and beam also couple.<br>4. $C_\ell$ as sufficient statistic, two steps.<br>5. Pseudo-$C_\ell$, unbiased in one line, rescaled $\chi^2$, gamma, Gaussian above $\ell\approx30$, low $\ell$ brute force.<br>6. Cut sky correction $M^{-1}$, quadratic likelihood, covariance from simulations at one fiducial, into Metropolis-Hastings. | **Trap**: calling $\hat C_\ell$ itself chi-square distributed; saying the compression is lossless for any field (only Gaussian); saying the mask only loses area (it couples $\ell$); forgetting why a fixed fiducial covariance is allowed; claiming the full sky maximum is not at $\hat C_\ell$ (it is, the skew moves the error bars). |
| **13. Cosmic Variance and the WMAP MCMC Analysis** | $\left\langle\left(\frac{\hat C_\ell - C_\ell}{C_\ell}\right)^2\right\rangle = \frac{2}{2\ell+1}$<br>$a_{\ell m} = (-1)^ma^\ast_{\ell,-m}$<br>$20^6 = 6.4\times10^7$ grid points | 1. Unbiasedness on simulated skies, the scatter that stays.<br>2. Relative variance as $-1 + \langle\hat C^2\rangle/C^2$, four point function.<br>3. Wick's theorem, three pair types, the reality condition for $\langle aa\rangle$, sum to $(2\ell+1)(2\ell+3)C_\ell^2$.<br>4. Meaning, $2\ell+1$ samples, gamma view, three regimes of the error budget.<br>5. WMAP, why a grid fails, likelihood with normalisation, $\theta_A$ reparametrisation, step size from pilot chains, several chains and Gelman-Rubin. | **Trap**: forgetting the $\langle aa\rangle$ pairs (gives $1/(2\ell+1)$); calling $2/(2\ell+1)$ the error instead of the relative variance; saying better instruments reduce cosmic variance; swapping the low and high $\ell$ regimes; saying Gaussian contours mean a linear model. |
| **14. Bayes Factor, Ockham Factor and the Laplace Approximation** | $B_{12} = \frac{P(D \mid M_1)}{P(D \mid M_2)}$, $P(D \mid M) = \int d\theta\,\mathcal L\,\pi$<br>$B_{12} = \frac{\int\mathcal L_1}{\int\mathcal L_2}\frac{\prod\Delta\phi}{\prod\Delta\theta}$<br>$B_{12} \simeq (2\pi)^{-p/2}\frac{\mathcal L_0^{(1)}}{\mathcal L_0^{(2)}}\left[\frac{\det H_2}{\det H_1}\right]^{1/2}\prod\Delta\theta_{\rm extra}$ | 1. Bayes' theorem for a model, the evidence as the dropped normalisation, marginalise the parameters.<br>2. Ratio of two models, $P(D)$ cancels, non-committal prior, $B_{12}$.<br>3. Why hard, dimension, tails, proper priors whose range matters.<br>4. Uniform priors, pull them out, average likelihood ratio times prior volume ratio, which way each pushes.<br>5. Nested models, common ranges cancel, Ockham factor.<br>6. Laplace, Gaussian likelihoods, Gaussian integral, $(2\pi)^{-p/2}$, maximum likelihood ratio, determinant ratio, times the extra ranges. When it fails. | **Trap**: keeping $P(M_1)/P(M_2)$ and calling it the Bayes factor; improper priors in an evidence; saying the better fit wins; slide 226 $p = N_1 - N_2$ (read $N_2 - N_1$) and the missing $-\frac12$; reading $\nabla\nabla\chi^2$ literally gives $4\pi$; Laplace with a prior boundary cutting the Gaussian. |

---

## Essential Formulas Quick Sheet (Astro-Statistics)


- **Bayes' Theorem**: $P(\theta \mid D, I) = \frac{\mathcal{L}(D \mid \theta) \pi(\theta)}{\mathcal{Z}}$ where $\mathcal{Z} = \int \mathcal{L}(D \mid \theta) \pi(\theta) d^N\theta$
- **Fisher Information Matrix**: $F_{ij} = \frac{1}{2} \operatorname{Tr}\left[C^{-1} \frac{\partial C}{\partial \theta_i} C^{-1} \frac{\partial C}{\partial \theta_j}\right] + \frac{\partial \boldsymbol{\mu}^T}{\partial \theta_i} C^{-1} \frac{\partial \boldsymbol{\mu}}{\partial \theta_j}$
- **Cramér-Rao Inequality**: $\operatorname{Var}(\hat{\theta}_i) \ge (F^{-1})_{ii}$ (marginalized), $\operatorname{Var}(\hat{\theta}_i \mid \theta_{j \ne i}) \ge \frac{1}{F_{ii}}$ (conditional)
- **Metropolis-Hastings Acceptance**: $\alpha(\theta \to \theta^\ast) = \min\left(1, \frac{\mathcal{L}(D\mid\theta^\ast) \pi(\theta^\ast) q(\theta\mid\theta^\ast)}{\mathcal{L}(D\mid\theta) \pi(\theta) q(\theta^\ast \mid\theta)}\right)$
- **Gelman-Rubin Convergence (course form)**: $\hat V = \frac{n-1}{n}W + \frac Bn$, $\hat R = \hat V/W \to 1$, recipe $\hat R \le 1.02$. The original paper quotes $\sqrt{\hat V/W}$
- **Integrated Autocorrelation Time**: $\mathrm{Var}(\bar\theta) = \frac{\tau_f}{N}\sigma_\theta^2$, $\tau_f = 1 + 2\sum_{\tau \ge 1}\rho_\theta(\tau)$, $N_{\rm eff} = N/\tau_f$
- **Hamiltonian Monte Carlo**: $\pi(\vec p, \vec q) = e^{-H}$, $H = \frac12\vec p^{\,T}M^{-1}\vec p - \log\pi(\vec q) + \text{const}$, $\dot{\vec q} = M^{-1}\vec p$, $\dot{\vec p} = \nabla_q\log\pi(\vec q)$
- **Savage-Dickey Ratio**: $B_{01} = \left.\frac{P(\omega \mid D, M_1)}{\pi(\omega \mid M_1)}\right\vert_{\omega = \omega_0}$
- **Chi-Square and Least Squares**: $\chi^2 = (\boldsymbol{d} - \boldsymbol\mu)^T C^{-1}(\boldsymbol{d} - \boldsymbol\mu)$, for independent data $\chi^2 = \sum_i (d_i - \mu_i(\boldsymbol\theta))^2/\sigma_i^2$; for $\boldsymbol\mu = A\boldsymbol\theta + \boldsymbol{b}$, $\hat{\boldsymbol\theta} = (A^T C^{-1} A)^{-1} A^T C^{-1}(\boldsymbol{d} - \boldsymbol{b})$ and $\Sigma_\theta = (A^T C^{-1} A)^{-1}$
- **Gaussian Mean with Unknown $\sigma$ (flat priors)**: $P(\mu \mid \boldsymbol d) \propto [\sum_i (d_i - \mu)^2]^{-(N-1)/2}$, $\mu = \bar d \pm S/\sqrt N$, $S^2 = \frac{\sum_i (d_i - \bar d)^2}{N-1}$
- **Newton-Raphson Step**: $\boldsymbol{x}_{k+1} = \boldsymbol{x}_k - [\nabla\nabla L(\boldsymbol{x}_k)]^{-1}\nabla L(\boldsymbol{x}_k)$
- **Markov Chain Evolution and Stationarity**: $p_{t+1}(y) = \sum_x T(y \mid x)\,p_t(x)$, $p_n = T^n p_0 \to p$, stationary $p = Tp$
- **Detailed Balance**: $T(x \mid y)\,p(y) = T(y \mid x)\,p(x) \Rightarrow \sum_y T(x \mid y)\,p(y) = p(x)$
- **Metropolis-Hastings Detailed Balance**: $T(y \mid x)\,p(x) = \min\\{p(y)Q(x \mid y),\, p(x)Q(y \mid x)\\}$, symmetric in $x \leftrightarrow y$
- **Gibbs on a Bivariate Gaussian**: each coordinate is AR(1) with coefficient $\rho^2$, $\tau_{\rm int} = (1+\rho^2)/(1-\rho^2)$
- **Monte Carlo Average**: $\langle g(\boldsymbol\theta) \rangle \simeq \frac1N\sum_{k=1}^{N} g(\boldsymbol\theta_k)$ with $\boldsymbol\theta_k \sim p(\boldsymbol\theta \mid \boldsymbol d)$, relative error $\sim 1/\sqrt N$
- **Laplace Approximation in $M$ Parameters**: $\ln p \simeq L_0 + \frac{1}{2}\boldsymbol\delta^T H \boldsymbol\delta$, $\Sigma = -H^{-1}$, and for two parameters $\sigma_x^2 = \frac{-H_{22}}{\det H}$, $\sigma_y^2 = \frac{-H_{11}}{\det H}$, $\sigma_{xy} = \frac{H_{12}}{\det H}$

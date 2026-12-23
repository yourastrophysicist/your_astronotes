---
layout: "default"
title: "Metropolis-Hastings algorithm and detailed balance"
---
# Metropolis-Hastings algorithm and detailed balance

The Metropolis-Hastings (MH) algorithm (Metropolis et al. 1953, Hastings 1970) generates a sequence of correlated random samples from an unnormalized probability distribution $p(\theta \mid D) \propto p(D \mid \theta)p(\theta)$ by simulating an ergodic Markov chain that has the target distribution as its unique stationary state.

## The Invariant Distribution and Detailed Balance

A Markov chain is defined by a transition probability $T(\theta \to \theta')$. A distribution $\pi(\theta)$ is a stationary (invariant) distribution of the chain if:

$$\pi(\theta') = \int \pi(\theta) T(\theta \to \theta') \, d\theta$$

A sufficient (though not necessary) condition to guarantee stationarity is **detailed balance**, which requires that probability flux between any two states balances identically:

$$\pi(\theta) T(\theta \to \theta') = \pi(\theta') T(\theta' \to \theta)$$

Integrating both sides over $\theta$ demonstrates that detailed balance implies invariance:

$$\int \pi(\theta) T(\theta \to \theta') \, d\theta = \pi(\theta') \int T(\theta' \to \theta) \, d\theta = \pi(\theta') \cdot 1 = \pi(\theta')$$

## Algorithm Construction

The MH algorithm splits the transition into two steps: a proposal step followed by an acceptance/rejection step:

$$T(\theta \to \theta') = q(\theta' \mid \theta) \alpha(\theta, \theta') + \left(1 - r(\theta)\right) \delta(\theta' - \theta)$$

where $q(\theta' \mid \theta)$ is the proposal distribution, $\alpha(\theta, \theta')$ is the acceptance probability, and $r(\theta) = \int q(\phi \mid \theta) \alpha(\theta, \phi) \, d\phi$.

Substituting into the detailed balance condition for $\theta' \ne \theta$:

$$\pi(\theta) q(\theta' \mid \theta) \alpha(\theta, \theta') = \pi(\theta') q(\theta \mid \theta') \alpha(\theta', \theta)$$

$$\frac{\alpha(\theta, \theta')}{\alpha(\theta', \theta)} = \frac{\pi(\theta') q(\theta \mid \theta')}{\pi(\theta) q(\theta' \mid \theta)}$$

Setting $\alpha(\theta', \theta) \le 1$ leads directly to the Metropolis-Hastings acceptance rule:

$$\alpha(\theta, \theta') = \min\left( 1, \frac{\pi(\theta') q(\theta \mid \theta')}{\pi(\theta) q(\theta' \mid \theta)} \right)$$

For symmetric proposals ($q(\theta' \mid \theta) = q(\theta \mid \theta')$), the ratio reduces to the original Metropolis ratio $\pi(\theta') / \pi(\theta)$.

## Normalization Cancellation

The primary practical power of the MH algorithm in Bayesian cosmology is that the normalizing evidence $p(D) = \int p(D \mid \theta)p(\theta)\,d\theta$ cancels identically:

$$\frac{\pi(\theta')}{\pi(\theta)} = \frac{p(D \mid \theta') p(\theta') / p(D)}{p(D \mid \theta) p(\theta) / p(D)} = \frac{p(D \mid \theta') p(\theta')}{p(D \mid \theta) p(\theta)}$$

High-dimensional Bayesian posteriors can thus be mapped without evaluating the intractable evidence integral.

## Proposal Tuning and Acceptance Rates
- **Roberts, Gelman & Gilks (1997) theorem**: For a target Gaussian distribution of dimension $D \to \infty$, the optimal proposal scale yields an acceptance rate of $\alpha \approx 0.234$ (for random-walk Metropolis) and $\alpha \approx 0.44$ for 1D models.
- If proposal variance is too small, $\alpha \to 1$ but the chain moves via slow diffusion ($N_{\rm step} \propto \sigma^{-2}$).
- If proposal variance is too large, proposed points land in low-probability tails, $\alpha \to 0$, and the chain freezes in place.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[05_Monte_Carlo_Metropolis_Hastings_and_MCMC_Convergence_Diagnostics]]
- [[Gibbs sampling and conditional state transitions]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]

## As taught in class (2026-10-21)

Liguori's version, with $\tilde p = \mathcal{L}\pi$ the unnormalised posterior and $X_t = (\theta_1, \dots, \theta_n)$ the current parameter vector $x$.
1. **Proposal.** Draw $y \sim Q(\cdot \mid x)$. To fix ideas a $d$ dimensional Gaussian with unit variance and uncorrelated components, one Gaussian number per coordinate of the step.
2. **Accept or reject** with

   $$\alpha(X_{t+1} = y \mid X_t = x) = \min\left\{\frac{\tilde p(y)}{\tilde p(x)}\,\frac{Q(x \mid y)}{Q(y \mid x)},\; 1\right\} .$$

- The original Metropolis case has a symmetric proposal (the unit Gaussian), the $Q$ ratio cancels.
- **Uphill**, ratio above 1, always accept. **Downhill**, accept with probability equal to the ratio. If the arrival point has 30% of the starting posterior, draw $u \sim U(0,1)$ and accept if $u < 0.3$.
- **On rejection stay and count the current point twice**, then propose again.
- A random walk, a Brownian diffusion biased toward high posterior. Like the rejection method, but each decision is tied to the previous position.
- Only a ratio of $\tilde p$ enters, so the evidence $Z$ is never computed.
- History in class. It started in statistical mechanics (sampling energy states and partition functions), Metropolis and colleagues in 1953, then Hastings (1970). It works well up to moderate numbers of parameters and becomes inefficient in the thousands or with strong degeneracies.
- The proof that this rule satisfies [[Detailed balance as a sufficient condition for stationarity, and the burn-in phase\|detailed balance]] with $\tilde p/Z$ was left for the next lecture, given on 2026-10-26 below.

## As taught in class (2026-10-26), the proof and the limits

**The proof.** For $y \neq x$ the transition is $T(y \mid x) = \alpha(y \mid x)\,Q(y \mid x)$. Start from the left hand side of detailed balance and use the identity, for $a, b > 0$,

$$\min\left\{\frac{a}{b}, 1\right\} = \frac1b \min\{a, b\}$$

(check the two cases $a > b$ and $a < b$). Then

$$T(y \mid x)\,p(x) = \min\left\{\frac{\tilde p(y)Q(x \mid y)}{\tilde p(x)Q(y \mid x)}, 1\right\} Q(y \mid x)\,p(x) = \min\{p(y)Q(x \mid y),\; p(x)Q(y \mid x)\} .$$

Removing the tilde is an explicit step, $\tilde p = Zp$ and $Z$ cancels in the ratio. Now multiply and divide by $p(y)Q(x \mid y)$ and use the identity backwards,

$$= p(y)\,Q(x \mid y)\,\min\left\{1,\; \frac{p(x)Q(y \mid x)}{p(y)Q(x \mid y)}\right\} = p(y)\,Q(x \mid y)\,\alpha(x \mid y) = T(x \mid y)\,p(y) .$$

Detailed balance holds, and with the posterior as the stationary distribution, because the posterior was put in the acceptance rule. Irreducibility and aperiodicity are not given by detailed balance, he argued them from the moves (the proposal reaches everywhere, the chain can stay in place). He warned that his handwritten notes have a mistake in this proof (factors dropped), and to follow the slides or the board version.

**In practice.** The computer only evaluates likelihood times prior at each point. Propose, take the ratio, draw $u$, accept or stay and count the point twice, repeat for many thousands of points. Throw away the burn-in.

**Limits.**
- The curse of dimensionality is weaker but not gone. Moves are isotropic, and the volume of the high posterior region becomes a tiny fraction of the space around it as the dimension grows, so most proposals are rejected. Fine for 10 to 100 parameters, slow in the thousands.
- Degeneracies. A thin elongated contour is hit only by proposals in one direction, almost every isotropic move jumps out of it. His advice is to find degenerate directions with physical intuition and change variables (rotate) before sampling. "The physics is first", the data analysis is not done blindly.
- Proposal scale. See [[Metropolis-Hastings proposal scale, pilot chains and the fixed step rule]].

Worked example with a step scan in [[Homework 07 - Bivariate Gaussian, marginal and conditional intervals, Cholesky, Metropolis-Hastings and Gibbs]].

## Vault Connections

- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 104 to 105 and notes_liguori_astrostatistics.pdf, Chapter 4

## Linked References

- [[Monte Carlo integration and cursed dimensions]]
- [[Gibbs sampling and conditional state transitions]]
- [[MCMC convergence diagnostics and Gelman-Rubin statistic]]
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[From independent draws to a Markov chain, the idea behind MCMC]] - the motivation given in class on 2026-10-19



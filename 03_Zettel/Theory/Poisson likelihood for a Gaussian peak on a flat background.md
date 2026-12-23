---
layout: "default"
title: "Poisson likelihood for a Gaussian peak on a flat background"
---
# Poisson likelihood for a Gaussian peak on a flat background

The first multi-parameter example of the course. Photon counts are collected in a set of detector positions, the expected count is a Gaussian shaped signal of amplitude $A$ sitting on a flat background of amplitude $B$, and the task is to infer $A$ and $B$ together. The example follows Sivia and Skilling, Section 3.1.

## Model for the expected counts

For the datum at position $x_k$ the expected number of counts is

$$D_k = n_0\left[A\, e^{-(x_k - x_0)^2/2w^2} + B\right].$$

The centre $x_0$ and width $w$ of the peak and the sensitivity $n_0$ (exposure, gain, number of measurements) are assumed known, which is part of the background information $I$. A problem with five parameters is reduced to two, the signal amplitude $A$ and the background amplitude $B$.

## Likelihood

A photon counting experiment gives integer counts $N_k$ scattered around $D_k$ with a Poisson distribution,

$$\mathcal{L}(N_k \mid A, B, I) = \frac{D_k^{N_k}\, e^{-D_k}}{N_k!}.$$

The parameters do not appear in the Poisson form itself. They sit inside the mean $D_k$, which makes the likelihood a nonlinear function of $A$ and $B$.

With independent measurements the joint likelihood is the product over the data, so the logarithm is a sum,

$$\ln \mathcal{L} = \text{const} + \sum_{k=1}^{M}\left[N_k \ln D_k - D_k\right],$$

where the constant collects $-\ln N_k!$, which does not depend on the parameters. In class the data vector was extended to several channels, with $x_i^{(k)}$ the datum at detector position $i$ in channel $k$. Independence is then assumed across both positions and channels and the sum runs over both indices.

## Posterior

With a flat prior on $A \geq 0$, $B \geq 0$ (see [[Improper flat priors with positivity bounds]]) the posterior is proportional to the likelihood inside the allowed quadrant,

$$\ln p(A, B \mid \{N_k\}, I) = \text{const} + \sum_k \left[N_k \ln D_k - D_k\right], \qquad A, B \geq 0.$$

The maximisation problem is formally the same as maximum likelihood, but the object is read as a probability for the parameters given the data.

## Maximum and curvature

Write $g_k = e^{-(x_k - x_0)^2/2w^2}$. The gradient is

$$\frac{\partial L}{\partial A} = n_0\sum_k \left(\frac{N_k}{D_k} - 1\right) g_k, \qquad \frac{\partial L}{\partial B} = n_0\sum_k \left(\frac{N_k}{D_k} - 1\right),$$

and the second derivatives are

$$H_{AA} = -n_0^2\sum_k \frac{N_k\, g_k^2}{D_k^2}, \qquad H_{AB} = -n_0^2\sum_k \frac{N_k\, g_k}{D_k^2}, \qquad H_{BB} = -n_0^2\sum_k \frac{N_k}{D_k^2}.$$

The gradient equations have no closed solution, so the maximum is found numerically. $H_{AB}$ is negative, hence the covariance $\sigma_{AB} = H_{AB}/\det H$ is negative and the posterior ellipse is tilted with $A$ and $B$ anticorrelated, as in Sivia and Skilling Fig. 3.3. More background can be traded against less signal. These derivative formulas are worked out here from the model and were not written on the board.

## How to solve it in practice

- With two parameters, evaluate the log posterior on a grid in the $(A, B)$ plane and pick the maximum, or use a gradient method.
- The cost of a grid grows exponentially with the number of parameters. With 100 parameters the grid is impossible, which is the motivation for sampling methods later in the course ([[Monte Carlo integration and cursed dimensions]]).
- If only the signal matters, $B$ is a nuisance parameter and is integrated out, $p(A \mid \\{N_k\\}, I) = \int p(A, B \mid \\{N_k\\}, I)\, dB$. If the science is in the background (CMB, cosmic infrared background, stochastic gravitational wave background), integrate out $A$ instead. See [[Marginalization and nuisance parameters]].

## What the example teaches

The width of the peak relative to the range covered by the detectors controls how well $A$ and $B$ can be separated. For a very wide peak the two amplitudes shift the data in the same way and become degenerate, see [[Parameter degeneracy and well-measured linear combinations]].

## Wikipedia definitions

- **Poisson distribution**. A discrete distribution for the number of independent events occurring at a constant mean rate in a fixed interval. ([Wikipedia](https://en.wikipedia.org/wiki/Poisson_distribution))
- **Likelihood function**. The probability of the observed data viewed as a function of the parameters of the model. ([Wikipedia](https://en.wikipedia.org/wiki/Likelihood_function))
- **Shot noise**. Noise that follows a Poisson process, such as the fluctuation in the number of detected photons. ([Wikipedia](https://en.wikipedia.org/wiki/Shot_noise))
- **Spectral line**. A weaker or stronger region in an otherwise continuous spectrum, produced by emission or absorption in a narrow frequency range. ([Wikipedia](https://en.wikipedia.org/wiki/Spectral_line))
- **Nuisance parameter**. A parameter that is not of direct interest but must be accounted for in the analysis of the parameters that are. ([Wikipedia](https://en.wikipedia.org/wiki/Nuisance_parameter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![2026-10-07 astrostat hn p20 model](../../assets/images/2026-10-07_astrostat_hn_p20_model.png)
*The model, a Gaussian peak of amplitude $A$ at $x_0$ on a flat background $B$* (Liguori, handwritten notes p. 20)

![Poisson probability mass function for several mean values|600](https://commons.wikimedia.org/wiki/Special:FilePath/Poisson_pmf.svg?width=700)
*Poisson probability mass function for several mean values* ([Commons file page](https://commons.wikimedia.org/wiki/File:Poisson_pmf.svg))

> Figures are from Prof. Liguori's handwritten notes and from Wikimedia Commons. Authors and licences are on each Commons file page.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Improper flat priors with positivity bounds]]
- [[Factorised likelihood for independent measurements]]
- [[Joint credible regions and posterior contours in two parameters]]
- [[Hessian of the log posterior and the parameter covariance matrix]]
- [[Marginalization and nuisance parameters]]
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Photon noise and statistics]]
- First introduced in 2026-10-05 - Astro-Statistics and Cosmology (catch-up note from the handwritten notes)
- Source lecture note 2026-10-07 - Astro-Statistics and Cosmology
- Source pages handwritten notes pp. 20 to 23
- **Verify**. the example was introduced on 2026-10-05, a lecture not attended and without a recording, now rebuilt from the handwritten notes pp. 20 to 21. The single-spectrum form above is from the handwritten notes, the multi-channel data vector is from the 2026-10-07 recording.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 20

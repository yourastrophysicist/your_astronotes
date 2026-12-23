---
layout: "default"
title: "Statistical mechanics analogy for Bayesian inference, evidence as partition function"
---
# Statistical mechanics analogy for Bayesian inference, evidence as partition function

The posterior of a Bayesian problem has the same mathematical form as the Boltzmann distribution of the canonical ensemble. The analogy explains the name simulated annealing and why raising a temperature helps an MCMC explore a multimodal posterior.

## Canonical ensemble

The probability of a microstate $\alpha$ with energy $E_\alpha$ is the Boltzmann distribution

$$P_\alpha = \frac{e^{-\beta E_\alpha}}{\sum_\alpha e^{-\beta E_\alpha}}, \qquad \beta = \frac{1}{k_B T},$$

and the denominator is the canonical partition function $Z = \sum_\alpha e^{-\beta E_\alpha}$. For a classical system of $N$ particles

$$\rho(\vec q, \vec p) = \frac{e^{-\beta H(\vec q, \vec p)}}{\int d^{3N}q\, d^{3N}p\ e^{-\beta H(\vec q, \vec p)}}.$$

All thermodynamic observables follow from derivatives of $Z$, through the Helmholtz free energy $F(T, V, N) = -k_B T \ln Z(T)$.

## The dictionary

| Statistical mechanics | Bayesian inference |
|---|---|
| $\rho(\vec q, \vec p)$ | posterior |
| $e^{-\beta E_\alpha}$ | likelihood times prior |
| partition function $Z$ | evidence |
| position in phase space (microstate) | position in parameter space |

## Why temperature helps

- In statistical mechanics one samples the microstate distribution to get thermodynamic averages or to find the minimum energy state, often at low temperature. This can be done with MCMC, and the Metropolis-Hastings algorithm was invented in this context.
- At low $T$ the distribution can be multimodal with a narrow main peak. A Metropolis-Hastings chain is then easily trapped in local minima, and climbing out is a slow diffusion process.
- Simulated annealing starts by raising the temperature. For $T \to \infty$, $e^{-\beta H} \to 1$, the distribution flattens and the whole phase space is explored efficiently.
- The temperature is then lowered slowly and the features of $\rho$ come back. Since the chain started by moving everywhere, the slow cooling squeezes the solution around the true equilibrium without being trapped in local energy minima.

## Back to the Bayesian case

The temperature corresponds to the inverse of the annealing parameter $\lambda$ of [[Thermodynamic integration and simulated annealing for the Bayesian evidence]]. There is one technical difference. In the evidence calculation only the likelihood is annealed and not the prior, while in the dictionary above $e^{-\beta E}$ stands for likelihood times prior.

## Class version (Liguori, 2026-12-02)

- Classical, not quantum, statistical mechanics. $\rho(\vec q, \vec p)$ is the probability of a microstate in a small hypercube of the $6N$ dimensional phase space, $Z$ is "the partition function of our parameter space gas", and from $F(T, V, N) = -k_B T\ln Z$ the other potentials follow by Legendre transforms.
- The problem it solves in physics is the same as ours. The microstate distribution has many local peaks, a plain chain gets trapped and takes the distribution for unimodal, and starting more chains does not help because you do not know how many are needed.
- Raising the temperature increases the momenta of the particles (he compares it to Hamiltonian Monte Carlo), the distribution flattens, the particles go everywhere, then slow cooling lets them settle on the peaks.
- Annealing is a real craft. A glass vase in Murano is cooled slowly, because quick cooling makes the atoms accumulate in a few points and the glass cracks.

**Sign convention (my own addition).** With $\mathcal L^\lambda = e^{\lambda\ln\mathcal L}$ the exact match is $\beta \leftrightarrow \lambda$, $H \leftrightarrow -\ln\mathcal L$, and the prior is the phase space measure, never raised to a power. The class line "$e^{-\beta H}$ is likelihood times prior" is the $\lambda = 1$ case.

## See Also
- [[Astro-Statistics_and_Cosmology_MOC]]
- [[Thermodynamic integration and simulated annealing for the Bayesian evidence]]
- [[Bayesian evidence and model selection]]
- [[Metropolis-Hastings algorithm and detailed balance]]
- [[Boltzmann equation in spectroscopy]]
- Source pages handwritten notes (2023 version) pp. 169 to 175
- 2026-12-02 lecture (sections 10 and 11). Taught on 2026-12-02.
- **Verify**. Written from the handwritten notes only, this part of the course has not been taught yet in 2026/2027. Pages 171 and 174 are repeat scans of pp. 169 and 173, and p. 172 appears to repeat p. 170.

## Vault Connections

- **Prof source**: astrostat_handwritten_notes_2023.pdf, p. 169

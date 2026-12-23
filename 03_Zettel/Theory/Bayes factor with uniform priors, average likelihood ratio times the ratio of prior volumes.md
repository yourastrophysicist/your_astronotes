---
title: "Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes"
type: zettel
created: 2026-11-30
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Bayes factor with uniform priors, average likelihood ratio times the ratio of prior volumes

> *With flat priors the Bayes factor splits into two factors pulling in opposite directions. The average likelihood ratio rewards the model that fits better. The ratio of prior volumes punishes the model that was given more room to fit. For nested models the second one is Ockham's razor.*

---

## From the posterior of a model to the Bayes factor

For two models $M_1$ (parameters $\theta$, $N_1$ of them) and $M_2$ (parameters $\phi$, $N_2$ of them),

$$\frac{P(M_1 \mid D)}{P(M_2 \mid D)} = \frac{P(D \mid M_1)}{P(D \mid M_2)}\,\frac{P(M_1)}{P(M_2)}, \qquad P(D \mid M) = \int d\theta\,P(D \mid \theta, M)\,P(\theta \mid M).$$

$P(D)$ cancels. With the non-committal choice $P(M_1) = P(M_2)$, the posterior odds equal the **Bayes factor** $B_{12} = P(D \mid M_1)/P(D \mid M_2)$.

## Uniform priors

Each parameter flat and normalised on its range, $P(\theta \mid M_1) = (\Delta\theta_1\cdots\Delta\theta_{N_1})^{-1}$ inside the box, zero outside. The prior is constant, so it leaves the integral,

$$\boxed{B_{12} = \underbrace{\frac{\int d\theta\,P(D \mid \theta, M_1)}{\int d\phi\,P(D \mid \phi, M_2)}}_{\text{average likelihood ratio}}\;\underbrace{\frac{\Delta\phi_1\cdots\Delta\phi_{N_2}}{\Delta\theta_1\cdots\Delta\theta_{N_1}}}_{\text{prior volume ratio}}}$$

(integrals over the prior boxes).

- **Average likelihood ratio.** The Bayesian version of the frequentist likelihood ratio test. Instead of comparing the likelihoods at their maxima it compares them averaged over the parameters. Between nested models it always favours the one with more parameters, which can always fit at least as well.
- **Prior volume ratio.** The model allowed to roam over a larger volume of parameter space sits in the denominator of its own evidence and is penalised. Nothing like it appears in a frequentist test unless degrees of freedom are added by hand.

## Nested models and the Ockham factor

$M_2$ contains the $N_1$ parameters of $M_1$ plus $p$ extra ones ($\Lambda$CDM plus $\Omega_k$, a line plus a quadratic term). The common ranges cancel,

$$\frac{\Delta\phi_1\cdots\Delta\phi_{N_2}}{\Delta\theta_1\cdots\Delta\theta_{N_1}} = \Delta\theta_{N_1+1}\cdots\Delta\theta_{N_1+p},$$

and this product multiplies $B_{12}$ in favour of the simple model. More extra parameters, or wider ranges for them, means a heavier penalty. The complex model is preferred only if its gain in average likelihood is larger than this **Ockham factor**. Adding parameters always improves the fit, the question is whether it improves it enough.

## Caveats

- The penalty depends on the chosen ranges, which are partly arbitrary. Widening a range by 10 multiplies $B$ by 10 ([[Prior volume dependence of the Bayesian evidence]]).
- The ranges must be finite. With $\Delta \to \infty$ the simple model always wins ([[Lindley paradox in statistical hypothesis testing]]).
- Doing the integrals is the hard part, see [[Laplace approximation of the Bayes factor for nested models]] and [[Savage-Dickey density ratio for nested model comparison]].

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture notes** 2026-11-30 Astro-Statistics and Cosmology, Prof. Liguori (sections 2, 5, 6)
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slides 221 to 225, handwritten notes pp. 158 to 162
- [[Bayesian evidence and model selection]]
- [[Why the Bayesian evidence is harder than parameter estimation, the tails and the prior normalisation]]
- [[Improper flat priors with positivity bounds]]

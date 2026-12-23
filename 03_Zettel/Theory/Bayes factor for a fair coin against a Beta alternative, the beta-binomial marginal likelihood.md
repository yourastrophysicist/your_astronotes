---
title: "Bayes factor for a fair coin against a Beta alternative, the beta-binomial marginal likelihood"
type: zettel
created: 2026-11-26
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - bayesian
  - model-selection
---

# Bayes factor for a fair coin against a Beta alternative, the beta-binomial marginal likelihood

> *A model's evidence is its likelihood averaged over its prior. For a coin this average has a closed form, so the Bayes factor between "fair" and "anything" is one line.*

## Marginal likelihood (slide 37)
Integrate $p$ out against the Beta prior,

$$P(D\mid\alpha,\beta) = \int_0^1\binom nk p^k(1-p)^{n-k}\,{\rm Beta}(p\mid\alpha,\beta)\,dp = \binom nk\frac{B(k+\alpha,\ n-k+\beta)}{B(\alpha,\beta)},$$

the beta-binomial distribution. The null model has no free parameter, so its evidence is the binomial itself at $\theta_{\rm null} = 0.5$.

## Bayes factor (slides 38, 40, 41)

$$B = \frac{P(n,k\mid M_{\rm alt})}{P(n,k\mid M_{\rm null})} = \frac{B(k+\alpha_{\rm alt},\ n-k+\beta_{\rm alt})/B(\alpha_{\rm alt},\beta_{\rm alt})}{\theta_{\rm null}^k(1-\theta_{\rm null})^{n-k}}$$

The binomial coefficient cancels.

| alternative prior | $B$ for $n=200$, $k=80$ |
| :--- | :--- |
| Beta(1, 1), anything is possible | **4.85** (slide 41, my check 4.853) |
| Beta(20, 30), the coin is tricked towards 0.4 | 25.0 (my check, the slide lists this prior but quotes no number) |
| Beta(0.2, 0.2), U shape | 1.61 (my check) |

The alternative that put its prior mass where the data landed wins by more. This is the Occam factor at work, a wide prior spends mass on values the data rule out, see [[Prior volume dependence of the Bayesian evidence]].

## Reading the number (slide 39, after Lee and Wagenmakers 2014)
| $B$ | evidence |
| :--- | :--- |
| > 10 | strong for $M_1$ |
| 3 to 10 | moderate for $M_1$ |
| 1 to 3 | negligible to weak for $M_1$ |
| 1/3 to 1 | weak to negligible for $M_2$ |
| 1/10 to 1/3 | moderate for $M_2$ |
| < 1/10 | strong for $M_2$ |

So $B = 4.85$ is moderate evidence that the coin is unfair. Slide 38 says $B>10$ is "decisive", while the table on slide 39 calls it "strong". On Jeffreys' original scale "decisive" starts at 100, see [[Bayesian evidence and model selection]] (my check).

## Why it matters for exoplanets (slides 38, 46, 47)
Tsiaras et al. 2018 ([AJ 155, 156](https://iopscience.iop.org/article/10.3847/1538-3881/aaaf75)) turn the Bayes factor between an atmosphere and a flat line into the ADI, see [[Atmospheric Detectability Index and the first population study of hot Jupiter transmission spectra]]. In a real retrieval the evidence has no closed form, so it comes from nested sampling, see [[Nested sampling algorithm and Bayesian evidence computation]].

## Related
- [[Beta prior conjugate to the binomial, pseudo-counts, posterior mean and posterior predictive]]
- [[HDI and ROPE, deciding whether a coin is fair from its posterior]]
- [[Savage-Dickey density ratio for nested model comparison]]
- Lecture, 2026-11-26, slides SL37 to SL41

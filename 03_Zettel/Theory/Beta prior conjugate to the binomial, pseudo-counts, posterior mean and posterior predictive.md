---
title: "Beta prior conjugate to the binomial, pseudo-counts, posterior mean and posterior predictive"
type: zettel
created: 2026-11-26
moc:
  - "[[Computational_Astrophysics_MOC]]"
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - bayesian
---

# Beta prior conjugate to the binomial, pseudo-counts, posterior mean and posterior predictive

> *With a Beta prior and a binomial likelihood the posterior is again a Beta, so updating is just adding the heads to $\alpha$ and the tails to $\beta$.*

## The pair (slides 24 to 26, 33)
- Likelihood of $k$ heads in $n$ flips, $f(k\mid p,n) = \binom nk p^k(1-p)^{n-k}$.
- Beta prior on $[0,1]$, $f(p\mid\alpha,\beta) = \dfrac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}\,p^{\alpha-1}(1-p)^{\beta-1}$. Slide 26 prints $(1-x^{\beta-1})$, the power belongs on $(1-x)$ (my check).
- Multiply and read off the exponents, $p^{\alpha+k-1}(1-p)^{\beta+n-k-1}$, so

  $$P(p\mid k,n,\alpha,\beta) = {\rm Beta}(p\mid\alpha+k,\ \beta+n-k).$$

  Slide 33 writes "$a+k$" for $\alpha+k$ (my check).
- **Conjugate** means the posterior is in the same family as the prior. For $\alpha,\beta\ge1$ read them as pseudo-counts, $\alpha-1$ heads and $\beta-1$ tails already seen.

## Shapes worth knowing (slides 27 to 32, 42)
| prior | shape | meaning |
| :--- | :--- | :--- |
| Beta(1, 1) | flat | anything is possible |
| Beta(20, 30) | peak at 0.4 | informative, like 50 earlier flips |
| Beta(0.2, 0.2), Haldane Beta(0.001, 0.001) | U shape | the coin is probably two-headed or two-tailed |
| Beta(101, 11) | peak near 0.9 | a strong biased hypothesis |

## Point estimates (slide 44)
- Posterior mean $E[p] = \dfrac{\alpha+k}{\alpha+\beta+n}$, which tends to the MLE $k/n$ as $n$ grows.
- MAP is the mode, $\dfrac{\alpha+k-1}{\alpha+\beta+n-2}$. With the flat prior it equals $k/n$, see [[Coin toss binomial posterior and MAP estimate]] and [[Maximum likelihood versus maximum a posteriori estimation]].
- For 80 heads in 200 with Beta(1, 1), mean 0.401 and mode 0.400 (my check, scipy).

## Posterior predictive (slide 45)
Probability of $j$ heads in $m$ future flips, averaging over the posterior,

$$P(j\mid m,k,n,\alpha,\beta) = \binom mj\frac{B(k+j+\alpha,\ n-k+m-j+\beta)}{B(\alpha+k,\ \beta+n-k)}.$$

Two heads in the next two flips, $P(2\mid2,80,200,1,1) = 0.162$ (my check 0.1620), against the plug-in MLE $(80/200)^2 = 0.16$. The Bayesian value is a little larger because it carries the spread of $p$ ($E[p^2] = E[p]^2 + {\rm Var}\,p$).

## Data against prior (slide 34)
The stronger the prior, the more data it takes to overrule it, see [[Prior wash-out and data domination]].

## Related
- [[Bayes theorem and recursive belief updating]]
- [[HDI and ROPE, deciding whether a coin is fair from its posterior]]
- [[Bayes factor for a fair coin against a Beta alternative, the beta-binomial marginal likelihood]]
- [[09_Bayesian_Inference_and_Parameter_Estimation]]
- Lecture, 2026-11-26, slides SL26, SL33, SL45

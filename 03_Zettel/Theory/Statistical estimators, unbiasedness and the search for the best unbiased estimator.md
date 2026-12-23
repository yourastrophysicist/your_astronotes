---
title: "Statistical estimators, unbiasedness and the search for the best unbiased estimator"
type: zettel
created: 2026-11-11
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Statistical estimators, unbiasedness and the search for the best unbiased estimator

> *Any function of the data can be an estimator. The question is which one is never systematically wrong and scatters least.*

---

## Definitions (slide 184)
- An **estimator** of $\vec\theta$ is any function of the data, $\hat{\vec\theta} = f(\vec x)$. ML, MAP, a median, a neural network, all qualify. Because the data are random, $\hat{\vec\theta}$ is a random variable with its own distribution.
- **Unbiased** if $\langle\hat{\vec\theta}\rangle = \langle f(\vec x)\rangle = \vec\theta$, averaged over all data realisations at the true $\vec\theta$. This is a frequentist notion, it needs a true value and an ensemble of data sets.
- For physics a bias is a systematic error, so unbiased estimators are preferred.

## Unbiased is not enough (class example, 2026-11-11)
$N$ Gaussian measurements $x_i$ with mean $\mu$ and known $\sigma$.

| Estimator | Unbiased? | Standard deviation |
| :--- | :--- | :--- |
| arithmetic mean $\frac1N\sum x_i$ (= ML = MAP with flat prior) | yes | $\sigma/\sqrt N$ |
| median | yes (symmetric distribution) | about $1.25\,\sigma/\sqrt N$ for large $N$ |
| one data point, $x_{35}$ | yes | $\sigma$ |

All three are unbiased. The mean is the most precise.

## The question
For a likelihood $\mathcal L(\vec x\mid\vec\theta)$, is there an unbiased estimator with smaller variance than any other (the **best unbiased estimator**, BUE)? If yes, which one, and can its error be computed before seeing data?

## The answer, previewed (slides 185 and 186)
1. Any unbiased estimator obeys the Cramér-Rao bound $\sigma_{\hat\theta_\alpha}\ge\sqrt{(F^{-1})_{\alpha\alpha}}$.
2. If an estimator reaches it, that estimator is ML.
3. ML reaches it asymptotically, with many data.
The BUE does not always exist (it does for Gaussian and some special families). The same statements hold for the posterior with a uniform prior. See [[Fisher information matrix and Cramer-Rao bound]].

---

## Vault Connections

- **Parent MOC**: [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note**: 2026-11-11 Astro-Statistics and Cosmology, Prof. Liguori
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, pp. 184, 185
- [[Maximum likelihood versus maximum a posteriori estimation]]
- [[Posterior of a Gaussian mean with known noise and the sample mean]]
- [[Simulating CMB skies, Gaussian a_lm draws and testing an estimator on many universes]]
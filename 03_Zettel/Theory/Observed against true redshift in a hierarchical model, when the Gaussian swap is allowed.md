---
title: "Observed against true redshift in a hierarchical model, when the Gaussian swap is allowed"
type: zettel
created: 2026-11-25
moc:
  - "[[Astro-Statistics_and_Cosmology_MOC]]"
tags:
  - zettel
  - theory
  - statistics
---

# Observed against true redshift in a hierarchical model, when the Gaussian swap is allowed

> *March et al. write the redshift term as a Gaussian of the true $z$ centred on the measured $\hat z$. In a hierarchical model the correct factor is $p(\hat z \mid z)\,\pi(z)$, and the two agree only for a flat redshift prior and a symmetric error.*

---

## The clean form

The redshift is measured independently of the light curve (host spectroscopy), so it factorises out of the SALT2 error term. Its contribution to the posterior is

$$p(\hat z_i \mid z_i)\,\pi(z_i).$$

With a Gaussian error, $p(\hat z \mid z) = \mathcal N(\hat z \mid z, \sigma_z^2)$, which as a function of $z$ is the same expression as $\mathcal N(z \mid \hat z, \sigma_z^2)$, because the Gaussian depends only on $(\hat z - z)^2$.

## When the swap holds

$$p(\hat z \mid z)\,\pi(z) \propto \mathcal N(z \mid \hat z, \sigma_z^2) \quad\Longleftrightarrow\quad \pi(z) = \text{const and the error is symmetric in } \hat z - z.$$

Slide 180 and the paper use the right-hand form directly, which hides the flat prior.

## When it fails

- The true redshift distribution of a survey is not flat. It follows the volume element times the SN rate times the selection function, so $\pi(z)$ rises then falls.
- For spectroscopic $\sigma_z \sim 10^{-3}$, $\pi(z)$ barely changes across the error, so the swap is harmless. For photometric redshifts ($\sigma_z \sim 0.03(1+z)$ or worse, with non-Gaussian tails and catastrophic outliers) the prior varies within the error, and $\mathcal N(z \mid \hat z, \sigma_z)$ biases the latent $z$ toward $\hat z$ instead of toward where SNe actually are (an Eddington-type bias).
- The fix is to model $\pi(z)$ explicitly and use a realistic photo-z error model as a function of $z$. Liguori called this "incremental research, but interesting", needed for future photometric SN samples (e.g. LSST).

---

## Vault Connections

- **Parent MOC** [[Astro-Statistics_and_Cosmology_MOC]]
- **Source lecture note** 2026-11-25 Astro-Statistics and Cosmology, Prof. Liguori ([35:48] to [39:38] of part 1)
- **Prof source**: slides_astrostatistics_updated_Oct2023.pdf, slide 180
- [[Bayesian hierarchical modeling for Type Ia supernovae]]
- [[Straight line through the origin with errors on both axes, the toy Bayesian hierarchical model]]

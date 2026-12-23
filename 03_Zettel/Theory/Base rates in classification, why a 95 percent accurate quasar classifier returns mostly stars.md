---
layout: "default"
title: "Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars"
---
# Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars

When classifying astronomical sources in an all-sky survey like Gaia, stars outnumber quasars and galaxies by roughly three orders of magnitude. Because of this extreme class imbalance, a classifier with high accuracy (high completeness and a small false-positive rate) can still produce a very impure candidate list if you ignore the class priors (base rates).

Suppose a quasar classifier achieves 95% completeness ($P(\text{call QSO} \mid \text{QSO}) = 0.95$) and 95% accuracy on stars, meaning a 5% false-positive rate ($P(\text{call QSO} \mid \text{star}) = 0.05$). Under Gaia's global sky prior (Table 16.11 of the DR4 documentation), quasars have prior $\pi_\mathrm{QSO} \approx 0.001$ (precisely $0.000989$) while stars have $\pi_\mathrm{star} \approx 0.999$ ($0.998813$). By Bayes' theorem, the purity of the resulting quasar sample is:

$$P(\text{QSO} \mid \text{call QSO}) = \frac{0.95 \times 0.001}{0.95 \times 0.001 + 0.05 \times 0.999} \approx \frac{0.00095}{0.0509} \approx 1.9\%$$

Over 98% of the returned "quasars" are actually misclassified stars. The same effect is even stronger for galaxies, whose global prior in DSC is $\pi_\mathrm{gal} = 0.000198$ (one fifth of the quasar prior). This is why the DR4 Combmod classifier can reach 94% galaxy completeness yet only 37% galaxy purity on the prior-adjusted test set.

A classifier trained on a balanced or artificially enriched training set (such as SDSS DR17) outputs probabilities tuned to the training base rates, not the sky. In Gaia DR4, DSC explicitly adjusts its neural-network outputs to realistic global sky priors ($\propto 1/1000 : 1/5000 : 1$ for quasar, galaxy, star) before publishing posterior probabilities. If your survey region has different base rates (for instance, high Galactic latitude vs the Galactic plane), you must re-weight the published posteriors $P^d_k$ to your new priors $\pi^{\text{new}}_k$ using Eq. 16.14:

$$P^{\text{new}}_k = \frac{P^d_k\,\pi^{\text{new}}_k/\pi^d_k}{\sum_{k'} P^d_{k'}\,\pi^{\text{new}}_{k'}/\pi^d_{k'}}$$

## Source
- doc p. 1088 (Table 16.11 global priors and Eq. 16.14 prior adjustment)
- doc p. 1245 (prior-adjusted completeness and purity of Combmod vs Specmod-Supp)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function]]
- [[Gaia_DR4_MOC]]

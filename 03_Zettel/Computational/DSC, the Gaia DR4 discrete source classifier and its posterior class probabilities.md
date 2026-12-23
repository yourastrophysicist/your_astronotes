---
layout: "default"
title: "DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities"
---
# DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities

The Discrete Source Classifier (**DSC**) assigns every Gaia DR4 source probabilistic classifications into three classes: **quasar**, **galaxy** and **star** (the separate white dwarf and physical binary classes from DR3 were removed in DR4). It runs on 1 791 382 242 sources in Gaia-only mode (`ap_class`) and 533 490 385 sources in Gaia-IR mode (`ap_class_ir`), with Combmod probabilities copied into `gaia_source` whenever `phot_bp_n_obs` $\ge 6$ and `phot_rp_n_obs` $\ge 6$.

Unlike DR3 (which used ExtraTrees and a Gaussian Mixture Model), DR4 DSC uses multilayer perceptron (MLP) neural networks trained on SDSS DR17 labels: 270 436 quasars, 44 894 galaxies and 857 977 stars. DSC provides six classifiers across two input regimes:

- **Base classifiers**: `Allosmod` (astrometry and photometry), `Specmod` (XP spectra) and `Specmod-Supp` (XP spectra plus CatWISE W1 and W2 infrared bands).
- **Combiners**: `Combmod`, `Combmod-α` and `Combmod-Supp`, which combine base-classifier probabilities.

The published outputs are **posterior probabilities** adjusted to a global sky prior (Table 16.11): $\pi_\mathrm{quasar} = 0.000989$, $\pi_\mathrm{galaxy} = 0.000198$ and $\pi_\mathrm{star} = 0.998813$ (proportional to $1/1000 : 1/5000 : 1$). Because true class fractions vary strongly with Galactic latitude and magnitude, users working on specific fields can swap the global prior $\pi^d_k$ for a custom prior $\pi^{\text{new}}_k$ using Eq. 16.14:

$$P^{\text{new}}_k = \frac{P^d_k\,\pi^{\text{new}}_k/\pi^d_k}{\sum_{k'} P^d_{k'}\,\pi^{\text{new}}_{k'}/\pi^d_{k'}}$$

On the prior-adjusted test set, DR4 improves extragalactic purity over DR3 at the cost of a moderate drop in completeness. `Combmod` achieves the highest completeness (97% for quasars, 94% for galaxies), but only 37% purity for galaxies. Adding mid-IR photometry (`Specmod-Supp`) or using `Combmod-α` gives the best balance: average completeness above 84% (quasars) and 76% (galaxies) with purity above 75% and 74%, respectively.

## Source
- doc p. 1080 to p. 1081 (six MLP classifiers and SDSS DR17 training set)
- doc p. 1088 to p. 1090 (Table 16.11 priors, Eq. 16.14, scope and removed classes)
- doc p. 1245 (prior-adjusted completeness and purity)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "Limb Darkening Computation with ldtk"
---
# Limb Darkening Computation with ldtk

The Python Limb Darkening Toolkit (`ldtk`; Parviainen & Aigrain 2015) calculates theoretical stellar limb darkening profiles and coefficients tailored to specific telescope passbands.

## Methodological Pipeline
1. **Model Grid**: downloads high-resolution synthetic stellar spectra from the PHOENIX library (Husser et al. 2013) spanning effective temperature $T_{\text{eff}}$, surface gravity $\log g$, and metallicity $[\text{Fe}/\text{H}]$.
2. **Filter Integration**: integrates synthetic spectra against empirical filter transmission curves queried from the Spanish Virtual Observatory (SVO) Filter Profile Service (e.g., Sloan $r'$, TESS passband).
3. **Monte Carlo Propagation**: propagates host star spectroscopic uncertainties ($\,\sigma_{T_{\text{eff}}}, \sigma_{\log g}, \sigma_{[\text{Fe}/\text{H}]}$) into joint probability distributions for limb darkening coefficients:

   $$u_1 \pm \sigma_{u_1}, \quad u_2 \pm \sigma_{u_2}$$

These values serve as informative Gaussian priors in Bayesian transit fitting.

## In our WASP-12 b report

For WASP-12 stellar parameters from Collins et al. (2017), `LDTk` predicts $(u_1, u_2) = (0.365, 0.166)$ in TESS and $(0.465, 0.168)$ in SDSS $r$ (proxy for Cousins $R$), used as Gaussian priors of width $\sigma = 0.10$ rather than narrow formal uncertainties to accommodate model-atmosphere systematics; `LDTk`'s alternative MC median for $r$ is $(0.27, 0.53)$, and switching to Wong/Collins priors moves $k$ by $1.8\,\sigma$. See [[Limb darkening prior against the radius ratio, why a different table moves k by 1.8 sigma]] and WASP-12 b Report Companion, every section and every choice explained.

## Related Notes
- [[Stellar Limb Darkening Laws]]
- [[Malavolta 11 - Transit Geometry and Analytical Light Curve Modeling]]
- [[Prior Probability Distributions in Exoplanet Fitting]]



## Vault Connections

- **Prof source**: Light curve modelling.pdf, pp. 4 to 6

## Linked References

- [[Stellar Limb Darkening Laws]]
- [[Astrophysics_Laboratory_2_MOC]]
- [[Computational_Astrophysics_MOC]]



---
layout: "default"
title: "GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples"
---
# GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples

The General Stellar Parametrizer from Spectroscopy (**GSP-Spec**) derives stellar atmospheric parameters ($T_\mathrm{eff}$, $\log g$, $[\mathrm{M/H}]$, $[\alpha/\mathrm{Fe}]$) and individual chemical abundances for 20 elements (N, Na, Mg, Al, Si, P, S, Cl, K, Ca, Ti, Cr, Fe, Ni, Sr, Zr, Ce, Nd, Sm, Hf, plus Fe II for hot stars) from rest-frame, pseudo-continuum normalised RVS spectra (846 to 870 nm, $R \approx 11\,500$, 961 bins of 0.025 nm). Unlike GSP-Phot, GSP-Spec uses RVS spectra alone, without parallax or photometry.

In DR4, the S/N threshold on combined RVS spectra dropped from 20 (in DR3) to $\mathrm{S/N} \ge 5$, expanding the catalogue to nearly 35.5 million stars in `ap_rvs` (plus abundances in `ap_chem` and epoch parameters in `ap_rvs_epoch`), with 95% of sources brighter than $G_\mathrm{RVS} = 14$ and a faint limit at $G = 15.25$.

Two parallel methods run on MARCS + TURBOSPECTRUM grids ($2750$ to $8000\ \mathrm{K}$, plus hotter grids to $14\,000\ \mathrm{K}$, with seven new broadening values and the Ca II IRT cores masked):

1. **MatisseGauguin**: starts with a DEGAS decision tree, projects onto the synthetic grid with MATISSE, and refines parameters via GAUGUIN Gauss-Newton optimisation with up to five continuum renormalisations.
2. **ANN**: a separate data-driven artificial neural network trained on APOGEE DR17 and GALAH DR3 cross-matches.

Raw spectroscopic parameters carry systematic biases (for example, raw $[\mathrm{M/H}]$ is offset by about $-0.13\ \mathrm{dex}$ against literature surveys). Always use the calibrated columns (`_calib`), whose calibrations now depend on $T_\mathrm{eff}$ and $\log g$ (and `vbroad` for $[\mathrm{M/H}]$ and $[\alpha/\mathrm{Fe}]$). Note that `gaia_source` copies the **uncalibrated** GSP-Spec values, and $[\mathrm{Cl/Fe}]$ is neither calibrated nor validated. Also watch hot dwarfs, where calibration shifts the global $T_\mathrm{eff}$ bias from $9.03\ \mathrm{K}$ uncalibrated to $18.84\ \mathrm{K}$ calibrated.

![gdr4 doc11 gspspec kiel](../../assets/images/gdr4_doc11_gspspec_kiel.png)
*Fig. 16.62 of the DR4 documentation, p. 1210. Calibrated GSP-Spec Kiel diagrams for the General Sample (GS), Medium Quality (MQ) and High Quality (HQ) cuts. The red clump near $\log g \approx 2.5$ appears in all three, while the subgiant branch and lower main sequence cleanly separate in MQ and HQ.*

Filtering relies on the character string `flags_gspspec` (digits 0 to 9 per flag, Table 16.14). The documentation defines three recommended samples (Eqs. 16.27 to 16.29):

- **General Sample (GS)**: 32 130 497 stars (Fig. 16.62 quotes 32 024 096; check which count is current).
- **Medium Quality (MQ)**: 9 503 176 stars (Fig. 16.62: 9 503 140).
- **High Quality (HQ)**: 4 674 293 stars (Fig. 16.62: 4 674 283).

## Source
- doc p. 1098 to p. 1105 (grids, MATISSE-GAUGUIN, ANN, scope, Table 16.14 flags and Eqs. 16.27 to 16.29 quality samples)
- doc p. 1208 to p. 1210 (source counts, biases and Fig. 16.62 Kiel diagrams)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]]
- [[Gaia_DR4_MOC]]

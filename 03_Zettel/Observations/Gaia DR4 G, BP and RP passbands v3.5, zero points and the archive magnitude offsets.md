---
layout: "default"
title: "Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets"
---
# Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets

External photometric calibration ties Gaia's internal flux system (in $\mathrm{e^- s^{-1}}$) to an absolute physical scale by determining the G, $G_{BP}$ and $G_{RP}$ passbands and zero points. Because each Gaia release is self-calibrated, the passbands shift slightly between releases, so per-source magnitudes should not be compared directly between DR3 and DR4 without accounting for colour terms and offsets.

In DR4, each passband is modelled as the nominal pre-launch curve multiplied by a Legendre polynomial perturbation (12 terms for G, 12 for $G_{BP}$, 8 for $G_{RP}$). The curves were fitted to XP synthetic photometry of a clean Passband Sample of single, non-variable stars with $\lvert b\rvert > 20^\circ$, $\varpi/\sigma_\varpi > 10$ and $11 < G < 16$, using 800 models and 1000 MCMC iterations to obtain the mean profile (v3.5). The Vega reference is the CALSPEC `alpha_lyr_stis_011` spectrum scaled to $V = 0.03$.

![gdr4 doc04 passbands v35](../../assets/images/gdr4_doc04_passbands_v35.png)
*Fig. 5.13 of the DR4 documentation, p. 424. Official v3.5 passbands for G (green), $G_{BP}$ (blue) and $G_{RP}$ (red) with $1\sigma$ envelopes, compared with the nominal pre-launch curves (dashed grey).*

Official v3.5 passband properties (Table 5.1):

| Quantity | G | $G_{BP}$ | $G_{RP}$ |
|---|---|---|---|
| VEGAMAG zero point | 25.6273 | 25.3373 | 24.7747 |
| AB zero point | 25.7188 | 25.3228 | 25.1275 |
| FWHM [nm] | 431.30 | 267.90 | 307.40 |
| Pivot wavelength [nm] | 621.37 | 511.93 | 779.13 |
| Mean wavelength [nm] | 638.38 | 518.99 | 784.97 |

A known issue affects every archive magnitude in DR4: the published archive magnitudes were computed with a provisional passband set (v3.4) rather than the official v3.5 system. To convert archive magnitudes to the official v3.5 system, apply Eqs. 5.26 to 5.28:

$$G_\mathrm{true} = G_\mathrm{archive} + 0.0036,\qquad G_{BP,\mathrm{true}} = G_{BP,\mathrm{archive}} + 0.0060,\qquad G_{RP,\mathrm{true}} = G_{RP,\mathrm{archive}}$$

The published mean fluxes in $\mathrm{e^- s^{-1}}$ require no correction; recomputing magnitudes from fluxes with the v3.5 zero points gives the corrected values directly.

## Source
- doc p. 396 (release-to-release passband differences)
- doc p. 423 to p. 427 (passband fitting, Table 5.1 zero points and Eqs. 5.26 to 5.28 offsets)

## See Also
- [[04_Photometric_Processing_G_BP_RP]]
- [[Photometric system conversion and color terms]]
- [[Vega zero points, from a magnitude to a physical flux and a photon rate]]
- [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "Long-period variables in Gaia DR4, multi-period Fourier models, RV-photometry ratios and carbon star identification"
---
# Long-period variables in Gaia DR4, multi-period Fourier models, RV-photometry ratios and carbon star identification

The third Gaia catalogue of Long-Period Variable candidates (`vari_long_period_variable`, DR4-LPV) expands to 4,437,454 red giants with no amplitude cut, achieving > 98% completeness for OGLE Miras and SRVs and ~95% purity against ASAS-SN. Unlike DR3 (which published one period per source), DR4 extracts up to three fundamental photometric periods (primary period > 35 d, requiring independent detection in at least two of G, GBP, GRP) fitted with fundamental $f$ and harmonic $2f$ for 1,208,338 stars, plus independent RV Fourier models ($f$, $2f$, $3f$) for 104,842 brighter stars. Period reliability is graded by `score_lpv` (1 to 4, not an LPV probability; `score_lpv >= 3` means a period common to all three bands, and `4` adds RV periods).

Combining photometric and RV models separates three distinct physical populations among the 104,842 RV-modelled giants:
- **Ellipsoidal binaries (ELL, 31,310 stars, ~30%):** systematically larger RV semi-amplitudes at fixed G amplitude, with $P_{\mathrm{RV},1} / P_{\mathrm{phot},1} = 2$ (within 10%) for about half of them because tidal distortion produces two light minima per orbital cycle.
- **Pulsating LPVs (40,198 stars):** follow the 1:1 period relation ($P_{\mathrm{RV},1} \approx P_{\mathrm{phot},1}$), rising to 73-74% agreement for G semi-amplitudes of 0.2-1 mag.
- **Long Secondary Periods (LSPs, 33,334 stars, rising to nearly 60% of non-ELL stars when adding ~9,100 stars with 400-700 d RV periods and ~10x shorter photometric periods):** populate sequence D in the period-Wesenheit diagram ($W_{G_{\mathrm{RP}}} = M_{G_{\mathrm{RP}}} - 1.3(G_{\mathrm{BP}} - G_{\mathrm{RP}})$). For LSPs with $P > 250$ d, the RV-to-G phase difference clusters around 0.73 cycles, constraining binary dust-cloud vs oscillatory convective-mode models.

For surface chemistry, DR4 upgrades epoch-RP spectral classification from DR3's single peak-separation cut ($\Delta\lambda_{\mathrm{RP}} > 7$) to Abbe-based epoch cleaning plus a 2D box in the pseudo-wavelength positions of the two highest peaks (separating TiO in O-rich from CN/C2 in C-rich giants), leaving ambiguous spectra unclassified. This classifies 2,033,981 stars (46%), identifying 28,436 carbon stars (0.18% in the Galactic bulge, 23.6% in the LMC, 58.0% in the SMC) with 91% confirmation against Galactic C-star references and 0% false positives among SIMBAD M-type stars.

![gdr4 p254 lmc period wesenheit](../../assets/images/gdr4_p254_lmc_period_wesenheit.png)
*Fig. 11 of DPACP-254, p. 11. LMC period-Wesenheit ($W_{G_{\mathrm{RP}}}$) diagram for `score_lpv >= 3` showing first (top) and second (bottom) periods, with C-rich stars (contours) shifted below O-rich stars on sequences C', C, and D.*

## Source
- DPACP-254, p. 2-4, 9-14

## See Also
- [[Pulsating stars and Mira variables]]
- [[DPACP-254_Long_Period_Variables]]
- [[DPACP-277_Pulsating_Stars]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]

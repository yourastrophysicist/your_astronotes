---
layout: "default"
title: "Gaia RVS wavelength calibration is a self-calibration on field angles with standard stars fixing the zero point"
---
# Gaia RVS wavelength calibration is a self-calibration on field angles with standard stars fixing the zero point

The Gaia RVS has no lamp or arc. Its wavelength scale is solved from the stars themselves. Each RVS sample is tagged with the field angles $(\eta, \zeta)$ of the source at the moment that sample crosses the CCD fiducial line (along-scan pixel 2253.5). The field angles come from the astrometric solution (AGIS positions, OGA3 attitude). Lines in bright calibrator spectra (`external_apparent_grvs` < 9.3, 4500 < Teff < 6500 K, so deep Ca II, Fe and Si lines) are identified against synthetic templates. Their rest wavelengths then fit the dispersion law (Gaia DR4 documentation, Eq. 6.1):

$$\lambda_\mathrm{rest}\left(1 + \frac{V^{(s)}}{c}\right) = C_{00} + C_{10}\eta + C_{20}\eta^2 + C_{01}\zeta + C_{11}\eta\zeta$$

with pivoted and scaled angles $\eta = 1000(\eta_s - \eta_0)$, $\zeta = 10(\zeta_s - \zeta_0)$, where $(\eta_0, \zeta_0)$ is where 860.5 nm crosses the fiducial time in each FoV-row-strip configuration. The pivoting keeps the normal equations well conditioned.

**The zero-point degeneracy.** The unknowns are the coefficients $C_{mn}$ and the Gaia-centric velocity $V^{(s)}$ of every calibrator. Over the narrow 846 to 870 nm band, raising $C_{00}$ by $\delta$ looks the same as shifting all calibrators by $\delta V = c\,\delta/\lambda$ (my step). So the solution cannot set its own zero point. Standard stars with ground-based RVs fix it: 8 557 calibration stars (2 973 CU6GB-cal with $\sigma \sim 0.1$ km s⁻¹, 5 584 XHIP tied to them). Scale (my arithmetic): at 860 nm, 1 km s⁻¹ is $2.9\times10^{-3}$ nm, about 1/8.5 of a 0.0245 nm sample.

**Time dependence.** Coefficients are solved per 30 h calibration unit, per CCD and FoV, then trended in time inside trending epochs. Trending epochs are bounded by breakpoints (decontaminations, refocusing, safe modes, basic-angle jumps). DR4 has 26 epochs. The zero point $C_{00}$ jumps by about 0.1 nm at some refocusing events (my reading of Fig. 6.21).

![gdr4 doc05 c00 trend](../../assets/images/gdr4_doc05_c00_trend.png)
*Fig. 6.21 of the Gaia DR4 documentation, p. 525. Trend of $C_{00}$ for one CCD: steps at refocusing (R) and decontamination (D).*

**DR4 changes.** The three CCDs of a transit are solved together with one common RV per source (DR3 solved each CCD alone), which reduces inter-detector bias and helps outlier rejection. Breakpoints were optimised. One consequence: any error in the astrometric field angle maps straight into an RV error. That is why epoch RVs of bright astrometric binaries are corrected for the orbital motion on the sky before the RV is measured. The along-scan error $\Delta\eta$ from ignoring the orbit is proportional to the wavelength shift.

## Source
- Gaia DR4 documentation, Sect. 6.3.3, pp. 491-493 (Eq. 6.1, Table 6.15); calibrators p. 484 and p. 500; trending epochs pp. 480-481; DR4 changes and astrometric-motion correction p. 479; Fig. 6.21 p. 525.

## See Also
- [[05_Spectroscopic_Processing_RVS]]
- [[DPACP-241_RVS_Products]]
- [[Wavelength calibration]]
- [[Instrumental profile stability in radial velocity spectrographs]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia_DR4_MOC]]

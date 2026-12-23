---
layout: "default"
title: "Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation"
---
# Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation

When a foreground galaxy or cluster strongly lenses a background quasar into multiple images, light along each path travels a different geometric distance and traverses a different gravitational potential. The same intrinsic quasar brightness fluctuations therefore appear in every image shifted in magnitude (magnification) and in time by a lag $\tau \propto 1/H_0$. Combined with lens and source redshifts and a lens mass model, $\tau$ provides a direct measurement of the Hubble constant independent of the local distance ladder and the CMB.

Gaia DR4 publishes 66-month G-band light curves for 576 images of 256 confirmed lensed quasars (404 pairs, separations 0.322 to 22.5 arcsec), free from atmospheric seeing and seasonal solar-conjunction gaps, though with irregular ~40 d typical sampling. Because stars in the lensing galaxy induce independent extrinsic microlensing variations on each image (characteristic crossing times $t_E = R_E/v \approx 11.3$ yr, $t_S \approx 2.6$ yr), DPACP-221 combines two complementary estimators on daily-binned G light curves:
1. **Light-curve shifting and matching (Method 1):** shifts each image against the other in time (12 h steps) and magnitude (0.01 mag steps) to minimise reduced $\chi^2/(N_{\mathrm{match}} - 2)$ across 8 combinations (data-data, spline-data, data-spline, spline-spline in both directions), subtracting degree 1-3 polynomials when slow microlensing trends appear.
2. **Gaussian Process Regression + Discrete Correlation Function (Method 2):** fits each image with a Constant * Matern ($\nu = 1.5$) + White kernel, cross-correlates 1-day GPR predictions with the locally normalised DCF, and estimates uncertainties from 1,000 flux-randomisation / random-subset-selection (FR/RSS) simulations.

The final delay is the unweighted mean $(t_1 + t_2)/2$ with conservative uncertainty bound:
$$\sigma = \sqrt{\left(\frac{\sigma_1 + \sigma_2}{2}\right)^2 + \left(\frac{t_1 - t_2}{2}\right)^2}$$
This yields 45 image pairs with $< 20\%$ uncertainty (22 measured for the first time) and 17 cosmologically useful delays with $\le 5\%$ uncertainty (6 new, including DESJ0340-2545 at ~636-640 d). An automated, parameter-free 9-diagnostic pipeline ($\chi^2$, Pearson $r$, $r/\chi^2$ across three Hermite interpolation schemes) broadly reproduces these delays and scales to millions of Gaia quasar candidates and LSST.

![gdr4 p221 desj0340 delay](../../assets/images/gdr4_p221_desj0340_delay.png)
*Fig. 4 of DPACP-221, p. 8. New $\le 5\%$ time-delay measurement for DESJ0340-2545 using Method 1 spline/data shifting (left) and Method 2 GPR + DCF with FR/RSS centroid distribution (right).*

## Source
- DPACP-221, p. 2-8, 15-17

## See Also
- [[DPACP-221_Time_Delays_in_Lensed_Quasars]]
- [[AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]

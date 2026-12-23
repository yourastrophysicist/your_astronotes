---
layout: "default"
title: "DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry"
---
# DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry

Gaia DR4 delivers homogeneous all-sky catalogues of 246,380 confirmed RR Lyrae stars (`vari_rrlyrae`) and 19,339 Cepheids (`vari_cepheid`, 19,309 validated) processed by the refactored SOS Cep&RRL pipeline over the 66-month baseline. Because pulsating stars vary strongly in brightness and colour across their cycles, standard arithmetic mean magnitudes do not match the static luminosity needed for Period-Luminosity (PL) and reddening-free Period-Wesenheit (PW) distance scales.

A major DR4 upgrade is **photometric and RV consolidation** into `gaia_source`: for pulsators passing strict quality cuts on Fourier fit errors, `lc_quality_flag_x` ($\sigma_{\mathrm{data}}/\mathrm{rms}_{\mathrm{resid}}$), and the Madore & Freedman (2005) phase Uniformity Index (`uniformity_index_x` >= 0.95-0.96), the SOS intensity-averaged magnitudes and Fourier mean RVs replace the default catalogue means. This covers 96.8% of `vari_rrlyrae` in G (78,948 full G/BP/RP, 160,135 G-only, 960 RV) and 15,453 Cepheids (12,092 full G/BP/RP, 3,361 G-only, 838 RV). When a Fourier fit fails to converge or exceeds amplitude bounds (2.2 mag or 100 km $\mathrm{s}^{-1}$), `peak_to_peak_x` is set to NULL while `int_average_x` falls back to the simple intensity mean.

Using DR4 bias-corrected parallaxes, DPACP-277 calibrates standard-candle relations across the Milky Way:
- **RR Lyrae PW via Astrometric Based Luminosity (ABL):** fitting directly in parallax space avoids $1/\varpi$ inversion bias and handles noisy or negative parallaxes:
  $$a = \varpi \cdot 10^{0.2(w - 10)} = 10^{0.2(\alpha \log_{10} P_F + \beta)}, \qquad w = G - 1.9\,(G_{\mathrm{BP}} - G_{\mathrm{RP}})$$
  Calibrated on 11,602 clean RRLs (combining RRab and fundamentalised RRc via $\log_{10} P_F = \log_{10} P_{1\mathrm{O}} + 0.127$), this gives $\alpha = -2.6872 \pm 0.0063$, $\beta = -1.0898 \pm 0.0020$ (RMS = 0.227 mag), yielding distances for 221,013 RRLs. Applying this Galactic calibration ($[\mathrm{Fe/H}] \approx -1.5$) to metal-poor ultra-faint dwarfs ($[\mathrm{Fe/H}] \lesssim -2$) shortens distances by 3.3-5.2% unless a metallicity term is added.
- **Classical Cepheid PWZ:** an iterative MCMC calibration on DR4 parallaxes yields a metallicity slope $\gamma \approx -0.27\ \mathrm{mag\ dex}^{-1}$ (down in magnitude from DR3's ~$-0.53\ \mathrm{mag\ dex}^{-1}$), easing tension with external distance-ladder determinations, and delivers distances for 4,154 Galactic DCEPs.
- **Parallax validation:** photometric vs trigonometric parallaxes agree globally to $\langle \Delta\varpi \rangle = -1 \pm 9\ \mu\mathrm{as}$ (61,231 RRLs) and $-2 \pm 7\ \mu\mathrm{as}$ (2,449 DCEPs), though bright DCEPs ($G < 10$) retain a mild $-7\ \mu\mathrm{as\ mag}^{-1}$ trend and excess normalised scatter ($\sigma_z = 1.38$).

![gdr4 p275 pw mw lmc smc](../../assets/images/gdr4_p275_pw_mw_lmc_smc.png)
*Fig. 11 of DPACP-275, p. 14. DR4 Cepheid Period-Wesenheit relations in the MW (absolute $W_{\mathrm{abs}}$), LMC (tight apparent sequences), and SMC (broadened by line-of-sight depth).*

## Source
- DPACP-274, p. 3, 20-22
- DPACP-275, p. 5-6, 14
- DPACP-277, p. 8-10, 26-27

## See Also
- [[Cepheid period-luminosity relation]]
- [[Variable stars as standard candles]]
- [[DPACP-274_RR_Lyrae]]
- [[DPACP-275_Cepheids]]
- [[DPACP-277_Pulsating_Stars]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators"
---
# YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators

Gaia DR4 introduces two complementary Specific Object Studies for young stars: `vari_yso` (218,341 variable young stellar object candidates within ~5 kpc) and `vari_pms_oscillator` (323 official archive sources, expanded to 563 validated candidates at CDS, targeting intermediate-mass pre-main-sequence pulsators in the Galactic plane $\lvert b\rvert < 15^\circ$).

The YSO SOS (`vari_yso`) characterises each candidate along two independent paths after strict scan-angle (`|phot_g_corr_ipd| < 0.41`, `|phot_g_corr_exf| < 0.8`) and parallax ($\varpi/\sigma_\varpi > 5$) cuts:
- **G-band periodicity-asymmetry (Q/M) morphology:** adopts the Cody et al. (2014) indices,
  $$M = \frac{\langle m_{10\%}\rangle - m_{50\%}}{\sigma_m}, \qquad Q = \frac{\sigma_r^2 - \langle\sigma^2\rangle}{\sigma_m^2 - \langle\sigma^2\rangle}$$
  using a fixed-grid GPU GLS periodogram (0.4 to 1000 d, Baluev FAP < 0.001) falling back to a unimodal structure function (reliable in $\tau \in [0.55, 2000]$ d). Sources with $\tau > 250$ d are classed as long-trend (`L`, 15.1%) so `Q` always spans at least 7-8 cycles. Among 207,875 classified sources, quasi-periodic symmetric (`QPS`, 26.1%), stochastic (`S`, 19.4%), and bursters (`B`, 17.3%) dominate, while dippers (`QPD` 11.1%, `APD` 8.4%) reach 3-4 mag amplitudes from circumstellar disk occultations compared to ~0.7-1 mag for bursters.
- **Colour-magnitude slope in (G - GRP, G):** uses daily-binned common transits, Mahalanobis outlier rejection, and iteratively reweighted orthogonal distance regression (ODR) to fit $\theta = \arctan(m)$, separating Short brightening (SB, 4.0%), Fluctuating accretion (FA, 14.9%), Intermediate (I, 52.9%), and Colour-independent (CI, 28.1%) behaviour for 16,142 high-correlation sources.

Complementing this, `PMSOscillator` targets intermediate-mass PMS $\delta$ Scuti ($5 < f < 80\ \mathrm{d}^{-1}$), $\gamma$ Doradus ($0.25 < f < 5\ \mathrm{d}^{-1}$), and hybrid pulsators by combining > 40-epoch pre-whitened three-frequency Fourier fits (0.1-26 $\mathrm{d}^{-1}$), XP H$\alpha$ emission, CU8 instability-strip bounds ($5400 < T_{\mathrm{eff}} < 8400$ K, $1 < \log g < 4.5$), 2MASS/WISE IR excess, and SED modelling. Seventy percent (393/563) overlap `vari_yso`, while 90 are completely novel PMS pulsators; Gaia's ~5.2 yr baseline resolves closely spaced modes that blend in single 27-day TESS sectors.

![gdr4 p250 q m plane](../../assets/images/gdr4_p250_q_m_plane.png)
*Fig. 4 of DPACP-250, p. 8. Q-M density plane of Gaia DR4 `vari_yso` sources split by GLS (red) and structure function (black) timescale methods.*

## Source
- DPACP-250, p. 3-10
- DPACP-276, p. 3-6, 12-15

## See Also
- [[Young stellar object disks]]
- [[DPACP-250_Variable_YSOs]]
- [[DPACP-276_PMS_Oscillators]]
- [[10_Variability_Processing]]
- [[Gaia_DR4_MOC]]

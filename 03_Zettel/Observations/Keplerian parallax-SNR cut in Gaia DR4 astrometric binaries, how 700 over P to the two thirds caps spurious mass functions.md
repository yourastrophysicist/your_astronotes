---
layout: "default"
title: "Keplerian parallax-SNR cut in Gaia DR4 astrometric binaries, how 700 over P to the two thirds caps spurious mass functions"
---
# Keplerian parallax-SNR cut in Gaia DR4 astrometric binaries, how 700 over P to the two thirds caps spurious mass functions

In Gaia DR3, spurious short-period astrometric orbits from scan-angle modulation were suppressed with a harsh empirical parallax signal-to-noise cut, $\varpi/\sigma_\varpi > 20\,000/P$, and a significance cut $s > 158/\sqrt{P}$. In Gaia DR4, adding explicit scan-angle harmonic diagnostics (`SA_ASTRO_3PSI`, `SA_PHOTO_2PSI`) and IPD cuts allowed the pipeline to relax the publication cut for `Orbital` and `AstroSpectroSB1` solutions to a physically motivated Keplerian scaling:
$$\frac{\varpi}{\sigma_\varpi} > \max\!\left(7,\, \frac{700}{P^{2/3}}\right)$$
with $P$ in days (`OrbitalPoorlyConstrained` uses $\max(15, 1500/P^{2/3})$).

## Why the exponent is $-2/3$

From the astrometric mass function $f(\mathcal{M}) = (a_0/\varpi)^3 / (P/365.25)^2$, the photocentric semi-major axis scales as
$$a_0 = \varpi \left(\frac{P}{365.25}\right)^{2/3} f(\mathcal{M})^{1/3}.$$
For periods shorter than the mission baseline, the formal semi-major axis uncertainty averages $\sigma_{a_0} \approx 1.25\,\sigma_\varpi$. Dividing $a_0$ by $\sigma_{a_0}$ links orbital significance $s = a_0/\sigma_{a_0}$ directly to parallax SNR and mass function:
$$s \approx \frac{1}{1.25}\left(\frac{\varpi}{\sigma_\varpi}\right)\left(\frac{P}{365.25}\right)^{2/3} f(\mathcal{M})^{1/3}.$$
Imposing $\varpi/\sigma_\varpi > 700\,P^{-2/3}$ cancels the period dependence completely and gives
$$f(\mathcal{M}) < \left(\frac{s}{k}\right)^3, \qquad k = \frac{700}{1.25 \times 365.25^{2/3}} \approx 11\,M_\odot^{-1/3}.$$
For low-significance spurious orbits near the $s \approx 5\text{-}7$ threshold, this caps $f(\mathcal{M}) \lesssim 0.3\,M_\odot$ at every period, filtering out fake black-hole candidates while preserving genuine high-significance compact objects and short-period main-sequence binaries.

![gdr4 p216 fm vs period scanangle](../../assets/images/gdr4_p216_fm_vs_period_scanangle.png)
*Fig. 1 of DPACP-216, p. 6. Astrometric mass function vs period ($P < 500$ d) coloured by `astro_scanangle_ampl35_over_error`, showing the residual 92-day scan-angle spike that still requires filtering via `spurious_signals`.*

## Source
- DPACP-216, Sect. 2.6, p. 6 and Appendix B, p. 14
- Gaia DR4 documentation, Sect. 11.2.4.3, p. 597

## See Also
- [[DPACP-216_Astrometric_Binaries]]
- [[07_Non-Single_Stars]]
- [[Gaia_DR4_MOC]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]

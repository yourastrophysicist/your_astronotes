---
layout: "default"
title: "Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias"
---
# Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias

Because distant quasars have negligible true parallax, the median measured parallax of Gaia-CRF4 quasars directly reveals any global zero-point offset in Gaia's parallaxes. In Gaia DR4, the global parallax zero point is $-46$ µas, compared with $-20$ µas in DR3 and $-28$ µas in DR2.

![gdr4 doc03 qso parallax](../../assets/images/gdr4_doc03_qso_parallax.png)
*Fig. 4.22 of the DR4 documentation, p. 389. Parallax distributions of 1.88 million Gaia-CRF4 quasars across four magnitude bins, all shifted negatively relative to the dashed zero line.*

Why is the global offset larger in DR4 than in DR3? The main reason is a deliberate modelling choice in the AGIS global block. The basic-angle variation harmonic $\delta C_{1,0}\cos\Omega$ (phased with the heliotropic spin phase $\Omega$) is mathematically degenerate with a global parallax shift. In DR4, $\delta C_{1,0}$ was constrained to zero rather than fitted. Its true unmodelled amplitude is expected to be on the order of tens of microarcseconds, which projects directly into the $-46$ µas zero point.

To help users correct for this offset, `gaia_source` includes a new column `tentative_parallax_bias`, which evaluates the empirical bias model $Z(G^\ast, \tilde\nu_\mathrm{eff}, \alpha, \delta)$ from Lindegren et al. (2026). On average, the DR4 bias is 20 to 30 µas more negative than the DR3 recipe, but it has a much weaker colour dependence, especially for bright stars ($G^\ast < 13$).

Two additional spatial biases remain even after removing the global zero point:
- **Large-scale sky pattern**: the smoothed quasar parallax map retains a dipole-like structure of comparable amplitude to DR3, with RMS systematics of 7.1 µas on scales $> 10^\circ$ and 8.0 µas on scales $> 1^\circ$ (Table 4.9).
- **Proximity bias**: for close pairs separated by less than 1 arcsec, parallaxes show a proximity bias of up to about 13 µas between components; this drops sharply beyond about 2 arcsec and may be absent at $G^\ast < 13$.

![gdr4 doc03 qso maps](../../assets/images/gdr4_doc03_qso_maps.png)
*Fig. 4.23 of the DR4 documentation, p. 390. Five-degree smoothed quasar maps for $G^\ast < 20$, DR4 (left) versus DR3 (right) for parallax (top), $\mu_{\alpha\ast}$ (middle), and $\mu_\delta$ (bottom).*

## Source
- DR4 documentation, chapter 4: $\delta C_{1,0}$ constraint p. 350, quasar zero point, `tentative_parallax_bias`, Table 4.9, and proximity bias pp. 389 to 392.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[Gaia DR4 formal astrometric uncertainties are underestimated by a factor 1.05 to 1.3]]
- [[Annual stellar parallax]]
- [[Gaia_DR4_MOC]]

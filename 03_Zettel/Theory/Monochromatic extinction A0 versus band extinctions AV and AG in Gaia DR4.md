---
layout: "default"
title: "Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4"
---
# Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4

Interstellar dust attenuates starlight as a function of wavelength. In Gaia DR4 Apsis, extinction is parametrised by the monochromatic extinction $A_0$ at a fixed reference wavelength of $542.9\ \mathrm{nm}$, using the Gordon et al. (2023) extinction law with a baseline $R_0 = 3.1$:

$$f(\lambda) = F(\lambda)\cdot 10^{-0.4\,A_0\,(A(\lambda,R_0)/A_0)}$$

where $F(\lambda)$ is the intrinsic stellar spectral energy distribution (SED) and $f(\lambda)$ is the attenuated SED. Because $A_0$ is evaluated at a single wavelength, it depends only on the dust column along the line of sight and is independent of the background star's spectral type.

A **band extinction** such as $A_G$ or $A_V$, by contrast, is defined by integrating the attenuated and unattenuated flux over the photometric passband:

$$A_G = -2.5\log_{10}\left(\frac{f_G}{F_G}\right)$$

Because the Gaia $G$ passband is very broad (FWHM $431.30\ \mathrm{nm}$), the effective wavelength at which a star's photons are detected shifts dramatically with stellar temperature and with extinction itself (the bandwidth effect): a hot O/B star puts most of its flux at the blue end of $G$ where dust absorbs strongly, whereas a cool M star puts its flux at the red end where dust is more transparent. Furthermore, as $A_0$ increases, the blue end of the passband is extinguished faster than the red end, shifting the effective wavelength redward and making $A_G / A_0$ decrease nonlinearly with $A_0$.

![gdr4 doc11 a0 vs av ag](../../assets/images/gdr4_doc11_a0_vs_av_ag.png)
*Fig. 16.3 of the DR4 documentation, p. 1073. $A_0 - A_V$ (left) and $A_0 - A_G$ (right) versus $A_0$, colour coded by $T_\mathrm{eff}$ for MARCS models at $R_0 = 3.1$. The same dust column $A_0$ produces different $A_G$ for stars of different temperature, and the relation is nonlinear.*

Consequently, $A_0$ is **not** equal to $A_V$, and $A_G$ is not a fixed constant multiple of $A_0$. When comparing dust columns between different stars or building extinction maps (such as TGE), always use $A_0$. When computing a star's absolute magnitude $M_G = G - 5\log_{10} d + 5 - A_G$, use the star-specific band extinction `ag_gspphot` computed for that star's own SED.

## Source
- doc p. 1072 to p. 1073 (Gordon et al. 2023 extinction law, $A_0$ at 542.9 nm, $A_G$ definition and Fig. 16.3)

## See Also
- [[11_Astrophysical_Parameters_Apsis]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers]]
- [[Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets]]
- [[Extinction law and Rv]]
- [[Gaia_DR4_MOC]]

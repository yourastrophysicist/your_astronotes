---
layout: "default"
title: "Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows"
---
# Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows

In Gaia DR4, neither a pure astrometric orbit nor a single-lined spectroscopic orbit (SB1) yields the companion mass $M_2$ directly without extra assumptions. Instead, each channel constrains a mass function that links $M_1$, $M_2$, and one unknown physical nuisance parameter.

For an unresolved astrometric binary with photocentre semi-major axis $a_0$ (mas), parallax $\varpi$ (mas), and period $P$ (days), Kepler's third law gives the **astrometric mass function**:

$$(M_1 + M_2)\left(\frac{M_2}{M_1 + M_2} - \frac{F_2}{F_1 + F_2}\right)^3 = \frac{(a_0/\varpi)^3}{(P/365.25)^2}.$$

Here the unknown nuisance parameter is the flux fraction $\beta = F_2/(F_1 + F_2)$. Because a luminous companion pulls the photocentre back towards the barycentre, setting $\beta = 0$ (a dark companion) gives the smallest possible companion mass consistent with $a_0$, which is published as `m2_lower` in `nss_masses`. If the companion emits significant light, $M_2$ must be larger (`m2_upper`).

For a single-lined spectroscopic binary with RV semi-amplitude $K_1$ (km s$^{-1}$), eccentricity $e$, and period $P$ (days), the **spectroscopic mass function** is

$$f(M) = \frac{M_2^3 \sin^3 i}{(M_1 + M_2)^2} = 1.0385 \times 10^{-7}\,K_1^3\,(1 - e^2)^{3/2}\,P.$$

Here the nuisance parameter is the orbital inclination $i$. Setting $\sin i = 1$ gives the lower mass limit of the hidden companion (published in `mass_function`, and also estimated for `TrendSB1` assuming $e = 0$ and $P = \Delta T$).

Combining observables breaks these degeneracies:
- **SB2**: measuring both $K_1$ and $K_2$ gives the mass ratio $M_2/M_1 = K_1/K_2$ directly.
- **AstroSpectroSB1**: the astrometric orbit fixes $i$, so the spectroscopic mass function yields $M_2$ once $M_1$ is estimated (from FLAME or IsocLum), and comparing $a_0$ with $a_1$ then fixes the flux ratio.
- **AstroSpectroSB2** or **EclipsingSpectroSB2**: knowing $K_1$, $K_2$, and $i$ yields $M_1$ and $M_2$ directly without needing stellar evolutionary models.

## Source
- DR4 documentation, chapter 11: SB1 `mass_function` p. 660, SB2 mass ratio p. 688, astrometric and spectroscopic mass functions pp. 739 to 740, `m2_lower` and flux ratio grid p. 745.

## See Also
- [[07_Non-Single_Stars]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Orbital inclination statistics, the mean of sin i and how close a minimum mass is to the true mass]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "Ellipsoidal tidal distortion and relativistic beaming in short-period compact binaries"
---
# Ellipsoidal tidal distortion and relativistic beaming in short-period compact binaries

In short-period detached binaries containing a massive dark companion (such as a dormant stellar-mass black hole), tidal gravity distorts the luminous star into a prolate ellipsoid pointing toward the companion. As the star orbits with period $P$, the projected cross-section peaks twice per orbit (at quadratures) and reaches minima twice per orbit (at conjunctions), producing a quasi-sinusoidal photometric modulation at $P/2$ whose fractional semi-amplitude is
$$A_{\rm ellip} \simeq \alpha \frac{M_2}{M_1}\left(\frac{R_1}{a}\right)^3 \sin^2 i,$$
where $M_1, R_1$ are the luminous star's mass and radius, $M_2$ the companion mass, $a$ the orbital semi-major axis, $i$ the orbital inclination, and $\alpha \sim \mathcal{O}(1)$ a coefficient depending on limb- and gravity-darkening (Morris & Naftilan 1993). Because $(R_1/a)^3$ drops rapidly with separation, ellipsoidal modulation is strong only in compact binaries ($P \lesssim$ a few days).

At the same time, the star's high radial-velocity orbital motion ($K \sim 10^2\,{\rm km\,s}^{-1}$) produces relativistic Doppler beaming (modulation of photon arrival rate, aberration, and Doppler-shifted flux within the bandpass) at the full orbital period $P$, with amplitude proportional to $K/c$.

Gaia DR4 **Gaia BH4** (`6081751760764752640`, $P = 1.8778$ d, $M_1 = 1.12\,M_\odot$, $M_{\rm BH} = 8.89\,M_\odot$, $d \approx 754$ pc) demonstrates how these photometric effects complement RVs and astrometry. Independently of its `SB1` orbit ($K \sim 300\,{\rm km\,s}^{-1}$), Gaia $G$-band epoch photometry detects a periodic signal at $P_{\rm phot} = 0.938942$ d ($= P/2$) with $\sim 1\%$ total amplitude, combining $\sim 0.6\%$ ellipsoidal modulation (for $\alpha = 1.3$, $i \approx 90^\circ$) and $\sim 0.4\%$ Doppler beaming.

![gdr4 p225 bh4 ellipsoidal](../../assets/images/gdr4_p225_bh4_ellipsoidal.png)
*Fig. 7 of DPACP-225, p. 8. Gaia $G$-band photometry of Gaia BH4 folded at $2 P_{\rm phot} = 1.87788$ d.*

## Source
- [[DPACP-225_Dormant_Black_Hole_Binaries]] (Sect. 4.1, Eq. 2, pp. 7-8, Fig. 7; Sect. 6, p. 11)

## See Also
- [[Gaia_DR4_MOC]]
- [[Selecting and vetting dormant black hole binaries in Gaia DR4]]
- [[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems]]

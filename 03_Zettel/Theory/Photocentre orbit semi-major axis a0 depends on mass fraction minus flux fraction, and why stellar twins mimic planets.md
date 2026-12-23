---
layout: "default"
title: "Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets"
---
# Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets

Gaia does not see the two stars of an unresolved binary. It sees the flux-weighted centroid, the photocentre. The photocentre moves on an ellipse around the barycentre with the same $P$, $e$, $i$, $\Omega$ and $T_P$ as the true orbit, but with semi-major axis
$$a_0 = \left(\frac{M_2}{M_1+M_2} - \frac{F_2}{F_1+F_2}\right)(a_1 + a_2), \qquad a_1M_1 = a_2M_2 .$$
Call $q$-like mass fraction $B = M_2/(M_1+M_2)$ and flux fraction $\beta = F_2/(F_1+F_2)$. Then $a_0 = (B - \beta)\,a$ with $a = a_1 + a_2$ the relative orbit.

Two limits:

- **Dark companion** ($\beta \approx 0$, a planet, brown dwarf, white dwarf or black hole): $a_0 \approx B\,a = a_1$, the full reflex orbit of the star.
- **Twin** (equal mass and luminosity, $B = \beta = 0.5$): $a_0 \to 0$. The stars swing widely but the light centre stays almost still.

Between these, a pair of similar stars gives a small $a_0$ with a period and amplitude like those of a giant planet. The DR4 doc says this "minimal astrometric wobble can mimic the signature of an exoplanet orbiting a single host star".

How DR4 deals with it: the twin is about 0.753 mag brighter than a single star of the same colour, so it sits above the main sequence. `nss_masses` uses this HRD shift to compute `exoplanet_candidate_hrd_proba`. A spectroscopic orbit also breaks the degeneracy: combined with $a_0$, the RV amplitude fixes $\beta$, and an SB2 gives $M_2/M_1$ directly.

Consequence for a thesis (my note): a small astrometric mass function alone does not prove a planet. Check the HRD position, `fluxratio_upper`, and if possible archival RVs.

## Source
- Eq. 11.3 and 11.4 p. 590; equal-luminosity shift and HRD probability p. 746.

## See Also
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]
- [[Binary stars in CMD]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[07_Non-Single_Stars]]
- [[Gaia_DR4_MOC]]

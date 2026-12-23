---
layout: "default"
title: "Mirrored parallaxes in Gaia DR4, equal-and-opposite spurious parallaxes in close ecliptic binaries"
---
# Mirrored parallaxes in Gaia DR4, equal-and-opposite spurious parallaxes in close ecliptic binaries

In Gaia DR4 pre-processing validation, cross-match verification uncovered a specific astrometric failure mode called **mirrored parallaxes** that affects roughly **3 000 sources** (doc p. 271).

## Mechanism
When a close binary system satisfies four conditions at once:
1. It lies near the ecliptic plane,
2. Its two components have similar apparent brightness,
3. Their angular separation is $\rho \approx 0.1\text{-}0.5\ \mathrm{arcsec}$,
4. The pair is roughly aligned with the ecliptic,

the cyclic cross-match (IDU XM) can swap transits between the two stars across opposing scan directions six months apart. Because the spacecraft viewing geometry reverses every six months along the ecliptic, swapping component A and component B mimics a six-month parallactic ellipse of semi-amplitude $\approx \rho / 2$.

## Catalogue signature
Affected pairs appear in the catalogue as two sources at the same reference-epoch position, sharing transits pointing to each other, with **equal absolute parallax and opposite signs** ($\varpi_1 \approx -\varpi_2$, with $\lvert\varpi\rvert \approx \rho / 2$).

You can flag candidate mirrored-parallax sources using three simultaneous conditions (doc p. 271):
- `duplicated_source = true`
- `blended = 0` (no blended transit used)
- $\lvert\varpi\rvert > 90\ \mathrm{mas}$

## Why this matters for exoplanet and nearby-star science
A spurious positive parallax of $+90$ to $+250\ \mathrm{mas}$ places a distant background binary inside $d \lesssim 11\ \mathrm{pc}$, right inside volume-limited nearby-star and astrometric exoplanet host samples. Always filter on `duplicated_source` and cross-check negative-parallax neighbours before treating a high-parallax star as a new nearby host.

## Source
- Gaia DR4 documentation, release 1.0, Chapter 3, Section 3.5.5.9 (doc p. 271).

## See Also
- [[02_Simulated_Data_and_Pre-processing]]
- [[Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Gaia_DR4_MOC]]

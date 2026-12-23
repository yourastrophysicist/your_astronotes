---
title: "PLATO prime sample, two metrics for a detectable habitable-zone Earth and its radial velocity follow-up"
type: zettel
created: 2026-12-21
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - PLATO
  - target-selection
  - follow-up
  - Padova
---

# PLATO prime sample, two metrics for a detectable habitable-zone Earth and its radial velocity follow-up

> *PLATO only measures the stars it is told to measure, and the consortium must follow up every planet found around the prime-sample stars. So the selection asks two questions, could PLATO see a habitable-zone Earth here, and could we then weigh it.*

---

## Why a list is needed
The field is too large to download images. Photometry is computed on board for listed stars, and small images (imagettes) are sent only for the best ones. The PLATO Input Catalogue (PIC, Padova responsibility, Piotto) therefore defines the science.

## Numbers
- About **245,000** dwarf and subgiant stars brighter than about $V = 13$ in the field list (the statistical sample).
- **15,000** selected as the **prime sample**, with ESA allowing up to 20,000. Mostly F5 to K7 dwarfs, $V \lesssim 11$, centred on solar parameters. The slides add about 1,000 K dwarfs and 2,500 G dwarfs with $V < 11$ (nearly all available) and about 750 M dwarfs with $V < 14$.

## The two metrics
1. **Detection metric** ($\mathcal{M}_2$ on the slide). Proportional to the transit signal to noise of a 1 $R_\oplus$ planet in the habitable zone over the nominal two years. $\mathcal{M}_2 > 1$ means such a planet would be detectable.
2. **Follow-up metric** ($\mathcal{R}_2$). Proportional to the RV signal to noise of a 1 $M_\oplus$ habitable-zone planet, normalised so $\mathcal{R}_2 = 1$ is as easy as an Earth twin around a G2 V star at $V = 11$.

The scalings follow from simple physics (my derivation, white noise, circular orbit). With $L \propto R_\star^2T_{\rm eff}^4$ the habitable zone sits at $a_{\rm HZ} \propto R_\star T_{\rm eff}^2$, so

$$P_{\rm HZ} \propto R_\star^{3/2}T_{\rm eff}^3M_\star^{-1/2}, \qquad K_{\rm HZ} \propto M_p\,P_{\rm HZ}^{-1/3}M_\star^{-2/3} \propto M_\star^{-1/2}\,T_{\rm eff}^{-1}\,R_\star^{-1/2}.$$

With photon-limited RV noise $\propto 10^{0.2V}$, $\mathcal{R}_2 \propto M_\star^{-1/2}T_{\rm eff}^{-1}R_\star^{-1/2}\,10^{-0.2V}$, which favours small, cool, bright stars. The transit side favours small stars through $\delta \propto R_\star^{-2}$.

The prime sample takes $\mathcal{M}_2$ as the base metric, forces in the brightest sample, excludes large ($> 1.5\,R_\odot$) and faint ($V > 14$) stars, and tunes the $\mathcal{R}_2$ cut to reach 15,000 stars (slide).

## The commitment
For prime-sample stars that host a candidate, the PLATO consortium is committed to the ground follow-up (false-positive filtering and RV masses). ESO time has already been requested from the expected number and size of planets. Other stars are followed up by the community worldwide.

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-21 Exoplanetary Astrophysics, Lecture 23 (`88:33 to 94:35`)
- **Prof source**: lecture_22_12_2025.pdf, pp. 50 to 63, with the metric formulas on p. 58
- **Papers on the slides**: Montalto, Piotto et al. 2021, A&A 653, A98 (all-sky PIC). Nascimbeni, Piotto et al. 2022 and 2025 (field selection, LOPS2)
- [[PLATO mission strategy, input catalogue and ground-based follow-up]]
- [[Host star designations from catalogues, HD, Gaia, 2MASS, KIC, KOI and the PLATO input catalogue]]
- [[Keplerian radial velocity and Doppler semi-amplitude]]
- [[Photon-limited radial velocity precision, pixels, number of lines, signal to noise and resolution]]
- **Verify**: the exact exponents printed on slide p. 58 are hard to read and are not copied here. The first number of the field catalogue is garbled in the audio ("among the 2045"). The metrics were worked out with Valerio Nascimbeni (spoken "Valerio").

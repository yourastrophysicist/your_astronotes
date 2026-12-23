---
layout: "default"
title: "Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4"
---
# Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4

Astrometric exoplanet searches in Gaia DR4 face two distinct false-positive mechanisms: an astrophysical degeneracy from unresolved stellar twins, and an instrumental periodicity from partially resolved blends interacting with the Gaia scanning law.

### 1. Astrophysical false positives: quasi-equal-mass ("twin") binaries
The photocentric semi-major axis is $a_{\rm phot} = a\lvert B - \beta\rvert$, where $B = M_2/(M_1+M_2)$ is the mass fraction and $\beta = F_2/(F_1+F_2)$ is the $G$-band flux fraction (see [[07_Non-Single_Stars]] for the full mass function). Because main-sequence luminosity scales steeply with mass ($L_G \propto M^\alpha$, $\alpha \sim 3-8$), $\beta < B$ and the inferred dark mass $M_{2,{\rm dark}}$ (computed assuming $\beta = 0$) is a non-monotonic function of true mass $M_2$: it rises with $M_2$, peaks, and then plunges back toward zero as $q \to 1$ and $B - \beta \to 0$. A near-equal-mass binary therefore mimics a giant planet in astrometry alone. RV follow-up of Gaia DR3 M-dwarf candidates confirmed a 30-50% twin-binary contamination rate.

In DR4, twin binaries are flagged photometrically because an equal-flux binary sits $\Delta M_G = -2.5\log_{10} 2 \simeq -0.753$ mag above the single-star main sequence:
- `nss_masses` computes `exoplanet_candidate_hrd_proba` ($P_{\rm exo}$) and `lowmass_candidate_hrd_proba` ($P_{\rm low}$) using PARSEC isochrones.
- DPACP-248 builds an empirical $(M_G, G - G_{\rm RP})$ ridge conditioned on GSP-Spec `[M/H]`, yielding $P_{\rm dark}$ and contamination bound $C_{\rm bright}$. This cleanly separates twins for G9-M1.5 dwarfs, but fails for evolved stars, young pre-MS stars, and mid-to-late M dwarfs, where high-resolution spectroscopy (to rule out SB2s) remains mandatory.

### 2. Instrumental false positives: partially resolved blends and scan-angle harmonics
Sources elongated at $\sim 0.1-0.5''$ produce centroid shifts that depend on the scan angle $\psi$. Beating the 63-day precession against the 1-year orbit creates spurious periods (e.g. a prominent vertical band at $P = 92$ d in `Orbital` solutions and a sharp $\cos i \approx 0$ edge-on excess at $P < 10$ d in `OrbitalAlternative`).

DR4 pipelines suppress these using `ipd_frac_multi_peak`, `ipd_gof_harmonic_amplitude`, odd scan-angle harmonic fits ($w_{H3}, w_{H5}$), and the frequency-stability cut $\Delta\nu_{H3} < 0.0015\,{\rm d}^{-1}$. Because higher-order harmonics can still leak through, users should discard $P < 1$ yr solutions with `astro_scanangle_ampl35_over_error > 5` in `spurious_signal` and treat $P < 10$ d astrometric orbits with caution.

![gdr4 p248 dark mass vs true](../../assets/images/gdr4_p248_dark_mass_vs_true.png)
*Fig. 2 of DPACP-248, p. 6. Turnover of $M_{2,{\rm dark}}$ back into the planetary regime as $M_{2,{\rm true}}$ approaches $M_1$.*

## Source
- DPACP-292, pp. 2-5
- DPACP-248, pp. 4-7
- DPACP-216, pp. 5-6 (Fig. 1)
- DPACP-223, pp. 6-9 (Fig. 4)

## See Also
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-216_Astrometric_Binaries]]

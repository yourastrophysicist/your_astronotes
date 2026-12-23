---
layout: "default"
title: "Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged"
---
# Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged

A small photocentre orbit $a_0$ does not guarantee a planetary companion: an unresolved twin binary of equal-mass, equal-luminosity stars also has $a_0 \to 0$ because the mass fraction and flux fraction cancel. To distinguish genuine substellar companions from twin binaries, `nss_masses` uses the Hertzsprung-Russell Diagram (HRD). An unresolved twin is $-0.753$ mag brighter than a single star of the same colour, placing it on a distinct binary sequence above the main sequence.

Assuming a low-mass companion contributes negligible flux, `nss_masses` computes the probability that the companion mass $M_2$ lies below a threshold $M_\max$:

$$P(M_2 < M_\max) = P_0 \times \frac{P^0_{M_1}}{P^0_{M_1} + P^{fr}_{M_1}},$$

where $P_0$ is the probability that $M_2 < M_\max$ under the zero-flux-ratio hypothesis, $P^0_{M_1}$ is the HRD isochrone likelihood of the primary with zero companion flux, and $P^{fr}_{M_1}$ is the likelihood with a luminous companion (non-zero flux ratio). Two thresholds are published:
- $M_\max = 80\,M_J$ gives `lowmass_candidate_hrd_proba` (brown dwarf and planet regime).
- $M_\max = 20\,M_J$ gives `exoplanet_candidate_hrd_proba` (exoplanet regime).

![gdr4 doc07 exoplanet hrd](../../assets/images/gdr4_doc07_exoplanet_hrd.png)
*Fig. 11.103 of the DR4 documentation, p. 746. HRD positions of systems with `exoplanet_candidate_hrd_proba` $> 0.5$, $> 0.2$, and $< 0.2$ (with `m2_lower` $< 13\,M_J$). Low-probability candidates sit systematically on the brighter twin-binary sequence.*

![gdr4 doc07 exoplanet proba m2](../../assets/images/gdr4_doc07_exoplanet_proba_m2.png)
*Fig. 11.104 of the DR4 documentation, p. 747. `exoplanet_candidate_hrd_proba` versus `m2_lower` for systems with `lowmass_candidate_hrd_proba` $> 0.5$, dropping off near the $20\,M_J$ threshold (red line marks $13\,M_J$).*

Important caveats from the documentation:
- The HRD separation depends on stellar metallicity.
- `exoplanet_candidate_hrd_proba` is not computed for giant primaries.
- The zero-flux assumption breaks down for brown dwarfs orbiting very low-mass M dwarfs.
- Results are less reliable in the "fluffy" main-sequence region $9 < M_G < 12$.
- Pre-main-sequence stars sit above the main sequence and can be misclassified as twins.

## Source
- DR4 documentation, chapter 11: HRD binary shift, probability formula, Figs. 11.103 and 11.104, and caveats pp. 746 to 747.

## See Also
- [[07_Non-Single_Stars]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "Coeval sequence test for young pre-main-sequence astrometric planet candidates in Gaia DR4"
---
# Coeval sequence test for young pre-main-sequence astrometric planet candidates in Gaia DR4

For main-sequence stars, Gaia DR4 separates dark substellar companions from equal-flux stellar twins by comparing a host's $(M_{G,0}, (G_{\rm BP}-G_{\rm RP})_0)$ position against the narrow, age-independent single-star main sequence and the $-0.753$ mag equal-mass twin locus. That test breaks down for young pre-main-sequence (pre-MS) stars because they are still contracting along the Hayashi track, where luminosity scales with age as
$$L \propto t^{-2/3}.$$
An equal-mass binary brightening of $\Delta M_G = -0.753$ mag (a factor of 2 in luminosity) is photometrically indistinguishable from a single star that is $2^{3/2} \approx 2.8$ times younger. As a result, in `gaiadr4.nss_masses`, both single-star and binary isochrone fits remain acceptable for young hosts, `exoplanet_candidate_hrd_proba` ($P_{\rm exo}$) saturates near $\approx 0.25$ regardless of orbit quality, and `m2_upper` stays unconstrained (median $323\,M_{\rm J}$ across the 350 young hosts in DPACP-292).

When young hosts belong to a coeval moving group, association, or open cluster, the degeneracy can be broken by replacing the field main sequence with the empirical single-star sequence of kinematic group members (e.g. `RUWE < 1.4`). Measuring each candidate's magnitude offset $\Delta M_G$ above the coeval sequence directly tests whether its luminosity matches single members ($\Delta M_G \approx 0$) or the equal-mass twin offset ($\Delta M_G \approx +0.75$ mag brighter).

In Gaia DR4, applying this test to 66 young exoplanet candidates in Upper Centaurus-Lupus and Lower Centaurus-Crux (Sco-Cen, age $\approx 15$ Myr, reference sequence from 5 831 kinematic members) reveals a median offset of $+0.73$ mag above the coeval sequence (83% more than 0.4 mag above), matching the $+0.60$ mag offset predicted for diluted near-equal-mass stellar twins ($q \approx 0.87$). A mixture model gives a dark-companion fraction consistent with zero, with a 95% upper limit of 11% (only 5 of 66 lie within 0.15 mag of the coeval sequence). For individual pre-MS stars without a coeval reference (such as PDS 70, age 5.4 Myr), high-resolution spectroscopy (e.g. archival HARPS CCFs) is required instead to rule out a twin companion.

## Source
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]] (Sect. 10.3, pp. 40-42, Fig. 42)
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]] (Sect. 6.3, pp. 21-23, PDS 70 e)

## See Also
- [[Gaia_DR4_MOC]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]

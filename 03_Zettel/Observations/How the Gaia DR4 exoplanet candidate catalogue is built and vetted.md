---
layout: "default"
title: "How the Gaia DR4 exoplanet candidate catalogue is built and vetted"
---
# How the Gaia DR4 exoplanet candidate catalogue is built and vetted

The Gaia DR4 exoplanet candidate catalogue (`gaia_exoplanet_candidates`) brings together candidates from all three Gaia observational channels over 66 months of data: astrometry (`Gaia-ASOI-*`), RVS spectroscopy (`Gaia-RVOI-*`), and epoch photometry (`Gaia-TROI-*`).

Astrometric candidates originate from two independent NSS pipelines: the unresolved binary pipeline (`Orbital`, `OrbitalPoorlyConstrained`, `AstroSpectroSB1` out to 500 pc or $G < 16.5$) and the dedicated exoplanet pipeline (`OrbitalAlternative*`, mostly within 200 pc, the only pipeline fitting two-companion triple models). Companion masses and main-sequence dark-companion probabilities (`exoplanet_candidate_hrd_proba`, $P_{\rm exo}$ for $M_{\max} = 20\,M_{\rm J}$; `lowmass_candidate_hrd_proba`, $P_{\rm low}$ for $M_{\max} = 80\,M_{\rm J}$) are computed in `nss_masses` and `nss_masses_supp` (preferring `_supp` when both exist).

To enter the astrometric catalogue, a system must satisfy `m2_lower < 30 MJ` (chosen because the driest part of the brown dwarf desert lies near $30\,M_{\rm J}$) together with at least one of three confidence criteria: $P_{\rm exo} > 0.1$, $P_{\rm low} > 0.5$ (retaining $20-30\,M_{\rm J}$ companions and evolved hosts where $P_{\rm exo}$ is undefined), or `m2_upper < 30 MJ` (retaining multi-channel systems where the HRD twin test does not apply). This yields 8 009 new astrometric candidates (7 535 single-companion TBO and 474 multiple-companion MAO/multi-channel), supplemented by 72 DR3 ASOIs and 166 unique candidates from the metallicity-conditioned empirical CMD classifier of DPACP-248 ($P_{\rm dark} > 0.5$), for **8 230** astrometric entries total (3 654 with $M_c < 13\,M_{\rm J}$; 2 829 with $P_{\rm exo}$ or $P_{\rm dark} > 0.5$; 922 with $P_{\rm exo} = 1.0$).

Spectroscopic candidates start from 7 657 `SB1` orbits with `m2_lower < 30 MJ`, remove known variables across 12 `vari_*` tables, re-run the pipeline at $3\sigma$ FAP (0.27%), require `bootstrap_probability = 1`, `significance > 8`, `ruwe <= 2`, reject `astrometric_motion_corrected = True` RVs, and visually vet TESS light curves, leaving 40 new `Gaia-RVOI` candidates (36 `SB1` + 4 `AstroSpectroSB1`, 60 total with DR3 and known planets). Photometric candidates come from `vari_planetary_transit` (1 007 entries, including 362 vetted new candidates).

![gdr4 p292 pexo vs m2lower](../../assets/images/gdr4_p292_pexo_vs_m2lower.png)
*Fig. 1 of DPACP-292, p. 4. `exoplanet_candidate_hrd_proba` vs. `m2_lower` for systems with `lowmass_candidate_hrd_proba > 0.5`.*

## Source
- DPACP-292, pp. 3-5, 31-32, 46 (Table 3)
- DPACP-248, pp. 10-11 (Table 3)

## See Also
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- 2026-12-07 Exoplanets L20

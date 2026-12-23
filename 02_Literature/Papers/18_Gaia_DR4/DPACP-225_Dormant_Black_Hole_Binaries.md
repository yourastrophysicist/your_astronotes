---
layout: "default"
title: "DPACP-225_Dormant_Black_Hole_Binaries"
---
# DPACP-225 Dormant Black Hole Binaries

## Metadata
- **Authors**: Gaia Collaboration, T. Mazeh, P. Panuzzo, B. Holl, K. El-Badry, C. Babusiaux, U. Bastian, A. Binnenfeld, et al.
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `aa62927-26` (DPACP-225), dated 30 November 2026.
- **Status**: Accepted (received 7 September 2026; accepted 14 November 2026).
- **PDF**: DR4-DPACP-225-Dormant_Black_Holes_binaries.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-12 (entire main text: Sects. 1-6, Table 1) and 19-22 (Appendices A-D: bootstrap stability, RVS-disfavoured candidate, `gaiadr4.bh_two_body_orbit` data model, FEROS/HERMES/SOPHIE verification RVs). All counts, masses, periods, distances, selection cuts, and column names come directly from the PDF.

## Executive Summary
DPACP-225 searches the Gaia DR4 two-body orbital catalogues `nss_two_body_orbit` and `nss_two_body_orbit_supp` (`Orbital`, `SB1`, and `AstroSpectroSB1`) for detached binaries with massive, unseen companions ($M_2 > 5\,M_\odot$ and $M_{2,{\rm min}} > 2\,M_1$), delivering **26 solid dormant black hole (BH) binary candidates** (23 newly discovered plus Gaia BH1, BH2, and BH3), an order-of-magnitude increase over previous catalogues (p. 1, p. 4). The full published archive table `gaiadr4.bh_two_body_orbit` contains **126 entries** covering solid (`confidence_level = 1`), uncertain (`2`), and refuted/unreliable (`3`) candidates (p. 4, p. 20). Twenty of the 26 solid BHs have wide periods of $\sim 600-3\,000$ d, while six have $P < 200$ d, including **Gaia BH4** ($P = 1.878$ d, $M_{\rm BH} \simeq 8.9\,M_\odot$, the only SB1-discovered solid BH, displaying $\sim 1\%$ ellipsoidal plus beaming modulation in Gaia $G$ photometry) (pp. 7-8). Standout discoveries include **Gaia BH15** ($37.4 \pm 1.7\,M_\odot$, the most massive BH in the sample, orbiting a metal-poor giant on a low-energy retrograde Galactic orbit), **Gaia BH21** ($10.24^{+0.79}_{-0.73}\,M_\odot$ orbited by a $0.37\,M_\odot$ white dwarf at $\sim 200$ pc, the nearest known BH to Earth), **Gaia BH6 and BH10** (subdwarf B companions, with BH10 linked to a Swift X-ray source), and **Gaia BH17** ($P = 21.65$ d, $e = 0.002 \pm 0.055$, constraining BH natal kicks) (pp. 8-9). Simple thin-disc volume scaling from 13 wide BHs within 2.5 kpc implies at least $10^4-10^5$ dormant BH binaries in the Milky Way (pp. 10-11).

## 1. Introduction and Comparison with DR3
Stellar-mass black holes in binaries probe massive-star evolution, supernova explosions, and binary interactions, yet X-ray binaries are heavily biased toward short-period interacting systems (p. 1). Gaia DR3 (~1 000 d baseline) yielded two astrometrically discovered dormant BHs confirmed by ground-based RVs: **Gaia BH1** ($\sim 9\,M_\odot$, $P = 185$ d) and **Gaia BH2** ($\sim 9\,M_\odot$, $P = 1277$ d), later joined by the pre-release DR4 discovery **Gaia BH3** ($33\,M_\odot$, $P \simeq 4200$ d in early data; $31.11^{+0.62}_{-0.60}\,M_\odot$, $P = 4399.63 \pm 29.11$ d in DR4) (p. 1, p. 7).

By roughly doubling the observation count and temporal baseline relative to DR3 (to 66 months) and releasing individual epoch astrometry and RVs, Gaia DR4 extends sensitivity to longer periods, fainter magnitudes, smaller orbital amplitudes, shorter periods, and larger distances (pp. 1-2). Because an unseen companion above the $2-3\,M_\odot$ maximum neutron-star mass could still be a diluted luminous star or an unresolved inner stellar binary in a hierarchical triple, DPACP-225 applies multi-stage vetting and treats all 26 solid systems as candidates pending full spectroscopic and SED confirmation (p. 2; see [[Selecting and vetting dormant black hole binaries in Gaia DR4]]).

## 2. Methods
Candidates are drawn strictly from two-body orbital solutions in `gaiadr4.nss_two_body_orbit` and `gaiadr4.nss_two_body_orbit_supp` (see [[07_Non-Single_Stars]]) with `solution_type` in `Orbital`, `SB1`, and `AstroSpectroSB1` (p. 2). Accelerations, spectroscopic trends, multiple orbits, and resolved pairs are excluded. `OrbitalAlternative` solutions ([[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]) are excluded by construction because their $f_{m,1} < 0.5\,M_\odot$ filter removes high-mass-function binaries, while 25 `OrbitalPoorlyConstrained` solutions with $f_{M,a} > 2\,M_\odot$ had uncertainties too large to pursue (p. 2).

### 2.1 Astrometric orbits (`Orbital`)
Starting from all `Orbital` solutions ([[DPACP-216_Astrometric_Binaries\|DPACP-216]]), DPACP-225 computes the bias-corrected astrometric mass function (Eq. 1, p. 2):
$$f_{M,a} = \left(\frac{a_0}{\varpi_{\rm corr}}\right)^3 P^{-2}, \qquad \varpi_{\rm corr} = \varpi - \text{tentative\_parallax\_bias}$$
with $P$ in years and `tentative_parallax_bias` taken from `gaia_source`. Uncertainties on $f_{M,a}$ are obtained by Monte Carlo sampling of the published parameter uncertainties and correlation matrix, adding **$7\,\mu{\rm as}$** Gaussian noise in quadrature to $\varpi_{\rm corr}$ to reflect the $2\,\mu{\rm as}$ formal and $\sim 5\,\mu{\rm as}$ systematic uncertainty of the parallax zero-point model (p. 2).

> [!math]- Derivation: Astrometric mass function, dark companion mass, and parallax-limited horizon
> **1. Astrometric mass function and dark-companion lower limit (Eq. 1, p. 2):**
> By Kepler's third law, the relative semi-major axis $a$ (in au) satisfies $a^3 / P^2 = M_1 + M_2$ (with $P$ in yr and masses in $M_\odot$). For a dark companion (flux ratio $\ell = F_2/F_1 = 0$), the photocentric semi-major axis is the barycentric orbit of the primary, $a_{\rm phot} = a_0/\varpi_{\rm corr} = a \frac{M_2}{M_1 + M_2}$ (my step). Cubing and dividing by $P^2$ yields
> $$f_{M,a} = \left(\frac{a_0}{\varpi_{\rm corr}}\right)^3 P^{-2} = \frac{M_2^3}{(M_1 + M_2)^2}.$$
> Since $M_1 > 0$, $(M_1 + M_2)^2 > M_2^2$, so $f_{M,a} < M_2$; hence $f_{M,a}$ is a strict lower bound on $M_2$ for a dark companion (and solving the cubic $M_2^3 - f_{M,a} M_2^2 - 2 f_{M,a} M_1 M_2 - f_{M,a} M_1^2 = 0$ given $M_1$ yields $M_2$, Eq. 15 of Halbwachs et al. 2023) (my step). Note that because $f_{M,a} \propto \varpi_{\rm corr}^{-3}$, a small negative parallax bias on a distant star inflates $f_{M,a}$ dramatically if left uncorrected.
>
> **2. Why the discovery horizon is set by parallax precision, not BH mass (Sect. 6, p. 10):**
> Rearranging Eq. 1 gives the ratio of photocentric semi-major axis to parallax:
> $$\frac{a_0}{\varpi_{\rm corr}} = f_{M,a}^{1/3}\, P^{2/3} \quad\Longrightarrow\quad a_0 > \varpi_{\rm corr} \iff P > f_{M,a}^{-1/2}\;{\rm yr}.$$
> For a $10\,M_\odot$ BH ($f_{M,a} \sim 8\,M_\odot$), $f_{M,a}^{-1/2} \approx 0.35$ yr ($\sim 130$ d). Thus for any wide BH binary ($P \gtrsim 130$ d), the orbital amplitude $a_0$ exceeds the parallax $\varpi$. Because the published astrometric binary catalogue enforces $\varpi/\sigma_\varpi > 7$, a wide BH's orbital signal is already easily detected whenever its parallax passes the $\varpi/\sigma_\varpi > 7$ cut; hence the maximum discovery distance is governed by parallax precision rather than $M_{\rm BH}$ (p. 10).

Selecting $f_{M,a} > 2\,M_\odot$ returns **103 `Orbital` sources** from `nss_two_body_orbit` (including Gaia BH1 and BH2, note that BH2 has separate `Orbital` and `SB1` solutions in DR4 rather than `AstroSpectroSB1` as in DR3) and **0** from `nss_two_body_orbit_supp` (p. 2). Vetting then removes:
1. **Scan-angle spurious signals**: **20** sources with `astro_scanangle_ampl35_over_error > 5` and $P < 1$ yr in `spurious_signal` (caused by partially resolved blends beating with the satellite precession period; see [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]).
2. **Bootstrap instability (Appendix A)**: **56** sources whose 500-iteration transit-level bootstrap resampling (implemented in Julia on binned epoch astrometry from `dr4-nss-tools`) fails to keep both the 16th and 84th percentiles of $P$ and $a_0$ within $3.5\sigma$ of the published values (e.g. `2143673707068703744`, whose bootstrap splits between $P = 107.2$ d and $\sim 900$ d despite significance 17.3, vs. solid BH11 `2078568806098099840` at $P = 164.13$ d) (p. 2, pp. 19-20).
3. **Phase-Distance Correlation (PDC)**: Independent scan-angle periodicity test (Binnenfeld et al. 2023, 2026); none of the final solid candidates show suspicious scan-angle dependence (p. 3).
4. **Epoch RVS contradiction**: **16** sources whose Gaia epoch RVs contradict the astrometric orbit (15 already caught by bootstrap/scan-angle; the 16th, `4254464831022874240` in Appendix B, has $P \approx 83.7$ d and $f_{M,a} = 6.6\,M_\odot$ but observed RV amplitude only $\approx 6\,{\rm km\,s}^{-1}$ vs. predicted $50.5\,{\rm km\,s}^{-1}$, requiring an improbable $i \approx 4^\circ$ face-on orbit with 0.3% geometric probability, so it is flagged uncertain) (p. 3, pp. 19, 21).
5. **Photometric eclipses & known impostors**: **4** edge-on systems showing eclipses in phase-folded Gaia epoch photometry plus **1** known stripped-star + Be binary (HIP 15429, `442992311418593664`), all set to refuted (p. 3).
6. **Mass & uncertainty cuts**: **17** uncertain cases (4 bright stars missing $M_1$, systems with $M_{2,{\rm min}} \le 2\,M_1$ where an evolved/stripped primary + MS companion cannot be ruled out, and low-mass star `5476577876477650944` with $M_2 < 3\,M_\odot$, a possible neutron star). For the two sdB hosts (BH6 and BH10), which fall outside the `nss_masses` isochrones, $M_1 = 0.45 \pm 0.1\,M_\odot$ is adopted (p. 3).

Because `nss_masses` does not assume a dark companion, $M_2$ is recomputed for all solid cases using Eq. 15 of Halbwachs et al. (2023) via Monte Carlo sampling. In total, `Orbital` yields **60 unreliable**, **5 refuted**, **17 uncertain**, and **21 solid BHs** (19 new + BH1 + BH2). All five BH candidates found independently by Line Integral Analysis (LIA, Bashi et al. 2026) are included (p. 3).

### 2.2 Spectroscopic orbits (`SB1`)
From **356 545** `SB1` solutions ([[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems\|DPACP-270]]), quality and mass cuts progressively narrow the sample (p. 3):

| Step | Filter criterion | Remaining `SB1` |
| :-- | :-- | --: |
| 0 | All `solution_type = 'SB1'` in NSS | 356 545 |
| 1 | `significance > 20`, `rv_n_good_obs_primary > 20`, `all_source_rvs.grvs_mag < 13.5` | 96 380 |
| 2 | Cross-match `nss_masses` (`combination_method` in `'SB1_M1'`, `'ORBITAL_SB1_M1'`) + Criterion I: `m2_lower` ($M_{2,{\rm min}}$) $> 5\,M_\odot$ | 135 |
| 3 | Criterion II: $M_{2,{\rm min}} - 3\sigma(M_{2,{\rm min}}) > M_1 + 3\sigma(M_1)$, with $\sigma(M_{2,{\rm min}})/M_{2,{\rm min}} = 3\,\sigma(K_1)/K_1$ | 50 |
| 4 | Criterion III: $M_{2,{\rm min}} > 2\,M_1$ | 8 |
| 5 | Vetting: 2 marginal uncertain ($M_{2,{\rm min}}/M_1 = 2.23, 2.07$); 1 luminous companion (`flux ratio = 0.79` from astrometry); 3 variable/Be stars lacking expected astrometric motion; 1 eclipsing binary (`5606657871648966016`) | **1 solid (Gaia BH4)** |

### 2.3 Combined orbits (`AstroSpectroSB1`)
Selecting $f_{M,a} > 2\,M_\odot$ gives **15** `AstroSpectroSB1` sources (14 from `nss_two_body_orbit` including Gaia BH3, plus 1 from `nss_two_body_orbit_supp`) (pp. 3-4). None fail the scan-angle cut, 2 are marked unreliable for $e > 0.98$, and 9 are marked uncertain for $M_{2,{\rm min}} \le 2\,M_1$ or $f_{M,a} < 3\,M_\odot$, leaving **4 solid combined BHs** (BH3, BH12, BH15, BH26) (p. 4).

### 2.4-2.5 Improved orbits and ground-based RV validation
Combined astrometry + RV refits (using transit-binned epoch astrometry from `dr4-nss-tools`) were computed for six solid systems to shrink mass uncertainties: **BH1, BH2, BH3** (adding literature RVs), **BH4** (Gaia RVS + epoch astrometry), **BH15** (RVS + new FEROS RVs), and **BH17** (new FEROS RVs) (p. 4). In addition, **82 verification spectra** of 15 targets were acquired with **FEROS** ($R \approx 50\,000$, ESO 2.2 m), **HERMES** ($R = 85\,000$, 1.2 m Mercator), and **SOPHIE** ($R = 75\,000/40\,000$, 1.93 m OHP) (Appendix D, Table D.1, p. 4, pp. 20-22). They cleanly confirm the astrometric predictions for high-eccentricity **BH16** ($e = 0.90$), short-period **BH17** ($P = 21.649$ d, also showing a 1.04 d, $\sim 1\%$ stellar rotation signal), **BH18** ($P = 1902$ d), and **BH22** ($P = 104.20$ d, $e = 0.71$) (Fig. 3).

![gdr4 p225 rv verification](../../../assets/images/gdr4_p225_rv_verification.png)
*Fig. 3 of DPACP-225, p. 7. Ground-based verification RVs (red points) overlaid on Gaia DR4 `Orbital` astrometric predictions (grey Monte Carlo curves) for BH16 ($e = 0.90$), BH18 ($P = 1902$ d), and BH22 ($P = 104$ d, $e = 0.71$).*

## 3. Catalogue of Dormant BHs (`gaiadr4.bh_two_body_orbit`)
The public archive table `gaiadr4.bh_two_body_orbit` contains **126 entries** (26 solid, plus uncertain, unreliable, and refuted systems) with key columns documented in Appendix C (p. 20):

| Archive column | Description |
| :-- | :-- |
| `source_id` | Gaia DR4 source identifier |
| `Gaia-BHOI-nnnn` (ID) / `gaiaBlackHoleName` | Running object ID (`BHOI` = Black Hole Object of Interest) and solid name (e.g. `Gaia BH1` to `Gaia BH26`) |
| `confidence_level` | `1` = solid (26), `2` = uncertain, `3` = refuted or unreliable |
| `refute_reason` | Reason for `confidence_level = 3` (e.g. bootstrap, scan-angle, eclipse, RV mismatch) |
| `special_solution_flag` | Flags improved orbits refit in Sect. 2.4 (BH1, BH2, BH3, BH4, BH15, BH17) vs. copied from `nss_two_body_orbit` |
| `mass_function_astro`, `mass_function_spectro` | Bias-corrected astrometric mass function (Eq. 1) and spectroscopic mass function |
| `m1ref`, `m2ref` | Provenance of primary and secondary mass estimates (`nss_masses` vs. DPACP-225) |

Cross-matching with post-DR3 summary-statistic BH catalogues (Andrew et al. 2022; Müller-Horn et al. 2026) yields zero new overlaps beyond BH2 and BH3 because those searches required `rv_method_used = 1` ($G_{\rm RVS} < 12$, limiting MS stars to $\lesssim 700$ pc), whereas only BH12 and BH17 among MS solid BHs have `rv_method_used = 1` (and BH12's large orbital motion degraded its single-star `parallax_over_error`), while giant BH15 varied too slowly over the DR3 window (pp. 4-5).

![gdr4 p225 bh cmd](../../../assets/images/gdr4_p225_bh_cmd.png)
*Fig. 4 of DPACP-225, p. 8. Dereddened CMD of the 26 solid BH candidates (red squares; BH1-BH3 yellow stars) and uncertain candidates (cyan circles, mostly bright $M_{G,0} < 0$). Note BH21 on the upper white-dwarf cooling track and BH6/BH10 on the hot subdwarf B clump.*

### Summary of the 26 solid BH candidates (Table 1, p. 7)
| Name | `source_id` (DR4) | $G$ [mag] | $\varpi_{\rm corr}$ [mas] | $P$ [d] | $a_0$ [mas] | $e$ | $M_1$ [$M_\odot$] | $M_2$ [$M_\odot$] | Type |
| :-- | :-- | --: | --: | --: | --: | --: | --: | --: | :-- |
| BH1* | `4373465352415301632` | 13.79 | 2.114 | 185.425 | 2.651 | 0.432 | 0.93 | $8.69 \pm 0.20$ | O |
| BH2* | `5870569352746779008` | 12.30 | 0.848 | 1276.85 | 3.684 | 0.517 | 0.97 | $8.89 \pm 0.15$ | O,S |
| BH3* | `4318465066420528000` | 11.25 | 1.715 | 4399.63 | 28.15 | 0.739 | 0.81 | $31.11^{+0.62}_{-0.60}$ | A |
| BH4* | `6081751760764752640` | 13.43 | 1.327 | 1.8778 | 0.071 | 0.031 | 1.12 | $8.89^{+0.71}_{-0.28}$ | S |
| BH5 | `269409795101728128` | 17.08 | 0.704 | 1174 | 3.46 | 0.79 | 0.71 | $12.84^{+7.58}_{-4.80}$ | O |
| BH6 (sdB) | `482419939396318208` | 14.81 | 1.251 | 2951 | 10.5 | 0.49 | 0.45 | $9.80^{+1.67}_{-1.57}$ | O |
| BH7 | `1107730481491145216` | 15.36 | 0.472 | 1821 | 3.183 | 0.19 | 1.11 | $14.30^{+1.92}_{-1.57}$ | O |
| BH8 | `1857856724589659776` | 14.26 | 0.656 | 1828 | 3.961 | 0.48 | 1.31 | $11.01^{+0.64}_{-0.61}$ | O |
| BH9 | `1967933059893033472` | 16.77 | 0.380 | 1333.3 | 1.847 | 0.64 | 0.92 | $10.23^{+3.39}_{-2.32}$ | O |
| BH10 (sdB) | `2047645660063606144` | 16.44 | 0.439 | 1820 | 2.57 | 0.15 | 0.45 | $8.88^{+1.97}_{-1.50}$ | O |
| BH11 | `2078568806098099840` | 15.71 | 0.876 | 164.13 | 0.948 | 0.66 | 0.94 | $7.87^{+1.05}_{-0.92}$ | O |
| BH12 | `2898663433685425024` | 12.12 | 1.818 | 1790.3 | 10.558 | 0.426 | 1.15 | $9.40^{+0.42}_{-0.41}$ | A |
| BH13 | `3454703849879783936` | 16.32 | 0.464 | 1147 | 1.572 | 0.19 | 1.42 | $6.03^{+1.54}_{-1.10}$ | O |
| BH14 | `4103755493819511168` | 14.29 | 0.555 | 1237.0 | 2.356 | 0.21 | 2.03 | $9.74^{+0.83}_{-0.73}$ | O |
| BH15* | `4144158418573343744` | 12.87 | 0.369 | 2620.7 | 4.60 | 0.490 | 0.80 | $37.4 \pm 1.7$ | A |
| BH16 | `4235627310590648832` | 14.34 | 1.235 | 925.48 | 4.18 | 0.90 | 0.91 | $7.59^{+0.98}_{-0.88}$ | O |
| BH17* | `4306674419080509312` | 12.57 | 1.281 | 21.649 | 0.358 | 0.002 | 2.18 | $7.82^{+1.47}_{-1.29}$ | O |
| BH18 | `4631221011454900864` | 14.55 | 0.901 | 1902 | 6.732 | 0.06 | 1.01 | $17.23^{+0.71}_{-0.68}$ | O |
| BH19 | `4649839827835173120` | 16.19 | 0.821 | 621.99 | 2.078 | 0.04 | 0.86 | $7.05^{+0.76}_{-0.66}$ | O |
| BH20 | `4794771545020267136` | 16.37 | 0.832 | 585.95 | 2.136 | 0.43 | 0.71 | $7.82^{+0.81}_{-0.71}$ | O |
| BH21 (WD) | `4967649197068254080` | 18.30 | 5.019 | 172.78 | 6.461 | 0.03 | 0.37 | $10.24^{+0.79}_{-0.73}$ | O |
| BH22 | `5318768172295153664` | 14.67 | 1.044 | 104.20 | 0.990 | 0.71 | 0.93 | $12.14^{+2.00}_{-1.78}$ | O |
| BH23 | `5370984769776187008` | 16.74 | 0.730 | 2144 | 4.33 | 0.85 | 0.83 | $7.49^{+2.10}_{-1.78}$ | O |
| BH24 | `5599968713481553664` | 16.01 | 0.664 | 2117 | 4.222 | 0.76 | 0.86 | $9.16^{+1.35}_{-1.13}$ | O |
| BH25 | `5842914917272391424` | 15.58 | 0.689 | 1397 | 3.032 | 0.32 | 0.92 | $7.37^{+0.67}_{-0.61}$ | O |
| BH26 | `6905816175086865792` | 13.36 | 3.387 | 1984.4 | 20.181 | 0.340 | 0.83 | $8.13^{+0.87}_{-0.79}$ | A |

*(Table 1, p. 7. Type: O = `Orbital`, A = `AstroSpectroSB1`, S = `SB1`. Asterisk denotes improved joint orbit in Sect. 2.4.)*

## 4. Notable Individual Systems
### 4.1 Gaia BH4: short-period X-ray binary progenitor
`6081751760764752640` is the shortest-period solid candidate ($P = 1.877802 \pm 0.000012$ d) and the only `SB1`-selected BH (pp. 7-8). Although absent from astrometric NSS, fitting Gaia epoch astrometry recovers $a_0 = 0.071 \pm 0.015$ mas at the same period, constraining inclination and yielding $M_{\rm BH} = 8.89^{+0.71}_{-0.28}\,M_\odot$ around a normal solar-type star ($T_{\rm eff} = 5750$ K, $\log g = 4.5$, $M_1 = 1.12\,M_\odot$, $d \approx 754$ pc; closer than any known BH X-ray binary). Its Gaia $G$ light curve independently shows periodic variability at $P_{\rm phot} = 0.938942$ d ($= P/2$) with $\sim 1\%$ flux amplitude (Fig. 7), consistent with **ellipsoidal tidal distortion** (Eq. 2, p. 8):
$$A_{\rm ellip} \simeq \alpha \frac{M_2}{M_1}\left(\frac{R_1}{a}\right)^3 \sin^2 i$$
which predicts $\sim 0.6\%$ semi-amplitude for $i = 90^\circ$ and $\alpha = 1.3$, combined with $\sim 0.4\%$ relativistic Doppler beaming at $P$ from its $\sim 300\,{\rm km\,s}^{-1}$ RV semi-amplitude. Remarkably, Green et al. (2023) missed BH4 in TESS, and Green et al. (2025) set an upper limit of $< 10^{-5}$ short-period BHs per solar-type star, consistent with finding just one in Gaia DR4 SB1s (p. 11).

![gdr4 p225 bh4 ellipsoidal](../../../assets/images/gdr4_p225_bh4_ellipsoidal.png)
*Fig. 7 of DPACP-225, p. 8. Gaia $G_{\rm FoV}$ photometry of Gaia BH4 folded at $2 P_{\rm phot} = 1.87788$ d, showing the $\sim 1\%$ double-peaked ellipsoidal plus beaming modulation.*

### 4.2 Gaia BH15: $37.4\,M_\odot$ BH on an inner retrograde orbit
`4144158418573343744` (`AstroSpectroSB1`, validated with FEROS RVs) hosts the most massive BH in the sample ($M_{\rm BH} = 37.4 \pm 1.7\,M_\odot$, $P = 2620.7 \pm 3.5$ d, $e = 0.490 \pm 0.012$) at $d = 2.76$ kpc toward the bulge in Sagittarius (pp. 8-9). It is also a stark warning against blind reliance on GSP-Phot at high extinction: GSP-Phot inferred $d = 4.1$ kpc, $M_1 = 4.38\,M_\odot$, and $[{\rm M/H}] = +0.14$, whereas RVS and DR3 XP spectroscopy (Andrae et al. 2023) plus broadband SED fitting ($A_V = 4.2 \pm 0.1$, $R = 49 \pm 1\,R_\odot$, $T_{\rm eff} = 4431$ K, $\log g = 1.29$, $[{\rm M/H}] = -1.29$) establish a metal-poor red giant of $M_1 = 0.8 \pm 0.1\,M_\odot$ (Fig. 8). In the McMillan (2017) potential, BH15 follows a low-energy retrograde inner-Galaxy orbit ($E = -2.03 \times 10^5\,{\rm km}^2\,{\rm s}^{-2}$, $L_z = -141.3\,{\rm kpc\,km\,s}^{-1}$, $r_{\rm peri} = 0.3$ kpc, $r_{\rm apo} = 5.6$ kpc), contrasting with BH3's high-energy retrograde ED-2 stream orbit ($E = -1.29 \times 10^5\,{\rm km}^2\,{\rm s}^{-2}$), and possibly pointing to an ancient accreted dwarf galaxy (p. 9).

![gdr4 p225 bh15 spec sed](../../../assets/images/gdr4_p225_bh15_spec_sed.png)
*Fig. 8 of DPACP-225, p. 10. Gaia DR4 RVS mean spectrum (left) and broadband SED (right) of Gaia BH15, confirming a $4431$ K, $R \approx 49\,R_\odot$, $[{\rm M/H}] = -1.29$ giant and ruling out a $37.4\,M_\odot$ main-sequence companion (red dashed curve).*

### 4.3 Gaia BH6, BH10, BH17, and BH21
- **BH6 and BH10 (sdB companions)**: Both companions sit on the hot subdwarf B clump ($M_1 = 0.45 \pm 0.1\,M_\odot$) in wide orbits ($P = 2951$ d and $1820$ d). Because sdB lifetimes are short ($\sim 100$ Myr), finding two implies frequent formation. **BH10** lies $0.4''$ from the Swift X-ray source `2SXPS J195054.5+354149` ($L_X \simeq 5 \times 10^{31}\,{\rm erg\,s}^{-1}$ at 2.3 kpc; $0.05\%$ single-target chance alignment, $1.3\%$ after $\times 26$ look-elsewhere correction), possibly from bound post-mass-transfer gas or an unseen inner companion (p. 9).
- **BH17 (low natal kick)**: $P = 21.649$ d, $e = 0.002 \pm 0.055$, $M_{\rm BH} = 7.82\,M_\odot$. At $P = 21.6$ d, tidal circularisation is too weak to erase post-SN eccentricity, indicating minimal mass loss and a small natal kick during BH formation (p. 9).
- **BH21 (nearest known BH, WD companion)**: $M_{\rm BH} = 10.24^{+0.79}_{-0.73}\,M_\odot$, $P = 172.78 \pm 0.13$ d, $e = 0.03 \pm 0.02$, orbited by a low-mass white dwarf ($M_1 = 0.37 \pm 0.03\,M_\odot$, $T_{\rm eff} \approx 8600$ K, $\log g \approx 7.43$, indicating prior mass transfer) at $d \approx 200$ pc ($\varpi_{\rm corr} = 5.019 \pm 0.114$ mas) (p. 9).

### 4.4 Cygnus X-1
The archetypal HMXB **Cygnus X-1** (`2059383668236814720`, O9.7 supergiant, $P = 5.6$ d) lacks a DR4 NSS orbit because of its short period, but folding its DR4 epoch astrometry at the known period recovers $a_0 = 0.043 \pm 0.011$ mas and $\varpi_{\rm corr} = 0.507$ mas (uncorrected $0.4575 \pm 0.0087$ mas), agreeing within $1\sigma$ with the VLBA parallax ($0.46 \pm 0.04$ mas) (p. 9).

## 5. Statistical Features and Galactic Population (Sects. 5-6)
Comparing the 26 solid Gaia BHs against 19 well-characterised BH X-ray binaries (Figs. 9 and 10, pp. 9-12):
- **Period & distance**: Almost all X-ray binaries have $P < 10$ d (needed for Roche-lobe overflow) and $d = 1-10$ kpc, whereas 20 of 26 Gaia BHs have $P \sim 600-3\,000$ d and lie at $d \lesssim 2$ kpc (five within 0.6 kpc). All six Gaia BHs with $P < 500$ d lie within $\sim 1$ kpc because short-period astrometric amplitudes shrink below detectability.
- **Mass distribution**: Most Gaia BHs peak at $8-10\,M_\odot$ (all $< 20\,M_\odot$) except two metal-poor giants above $30\,M_\odot$ (BH3 at $31.1\,M_\odot$, BH15 at $37.4\,M_\odot$; $\sim 10\%$ of the sample). Because the discovery horizon is set by $\varpi/\sigma_\varpi > 7$ rather than $M_{\rm BH}$, this high-mass fraction is not simply a selection bias toward heavier BHs (p. 10).
- **Period-eccentricity relation (Fig. 10)**: Every BH binary with $P < 10$ d is circular (tidal circularisation). Above $P = 100$ d, eccentricities span $[0, 1]$ (with high-$e$ sensitivity dropping slightly), while a few wide systems (BH18, BH19, BH21) plus BH17 ($21.6$ d) and GRS 1915+105 ($33.9$ d) are near-circular, pointing to low-kick formation rather than tides.
- **Milky Way population estimate**: 13 wide ($P \sim 2000$ d) BHs within 2.5 kpc scale as $d^2$ in a thin disc to $\sim 2$ within 1 kpc. Against $\sim 10^7-10^8$ stars within 1 kpc (scaled from $\sim 4 \times 10^5$ stars within 0.1 kpc), this gives $\sim 10^{-7}$ wide dormant BHs per star, or at least $\sim 10^4$ wide systems (and a few $\times 10^4$ to $10^5$ total including $P < 500$ d) across a $10^{11}$-star Milky Way (pp. 10-11).

![gdr4 p225 bh properties](../../../assets/images/gdr4_p225_bh_properties.png)
*Fig. 9 of DPACP-225, p. 11. Period, distance, $M_{\rm BH}$, and $M_1$ of the 26 solid Gaia BHs (blue `Orbital`, green `AstroSpectroSB1`, orange `SB1`) versus 19 BH X-ray binaries (purple). Dashed line shows $a_1 = 0.3$ mas for a $1 + 10\,M_\odot$ binary.*

![gdr4 p225 period ecc](../../../assets/images/gdr4_p225_period_ecc.png)
*Fig. 10 of DPACP-225, p. 12. Period-eccentricity diagram of the 26 solid Gaia BHs and 19 X-ray binaries, showing circularisation below $P \sim 10$ d, wide-orbit spread across $e \in [0, 1]$, and near-circular outliers (BH17, BH18, BH19, BH21).*

## Using it
*(Both snippets below are **untested** and use only table and column names explicitly printed in DPACP-225.)*

### ADQL: Retrieve all 26 solid BHs from `gaiadr4.bh_two_body_orbit`
```sql
-- Untested ADQL query using columns from Appendix C (p. 20)
SELECT
    source_id,
    gaiaBlackHoleName,
    confidence_level,
    special_solution_flag,
    mass_function_astro,
    mass_function_spectro,
    m1ref,
    m2ref
FROM gaiadr4.bh_two_body_orbit
WHERE confidence_level = 1
ORDER BY mass_function_astro DESC
```

### ADQL: Reproduce the initial `Orbital` + `spurious_signal` BH screening (Sect. 2.1)
```sql
-- Untested ADQL query reproducing Sect. 2.1 bias-corrected f_M,a screening
SELECT
    o.source_id,
    o.solution_type,
    o.period,
    o.semi_major_axis,
    o.parallax,
    g.tentative_parallax_bias,
    s.astro_scanangle_ampl35_over_error
FROM gaiadr4.nss_two_body_orbit AS o
JOIN gaiadr4.gaia_source AS g
  ON o.source_id = g.source_id
LEFT JOIN gaiadr4.spurious_signal AS s
  ON o.source_id = s.source_id
WHERE o.solution_type IN ('Orbital', 'AstroSpectroSB1')
  AND (o.parallax - COALESCE(g.tentative_parallax_bias, 0.0)) > 0
  AND POWER(o.semi_major_axis / (o.parallax - COALESCE(g.tentative_parallax_bias, 0.0)), 3)
      / POWER(o.period / 365.25, 2) > 2.0
  AND NOT (o.period < 365.25 AND s.astro_scanangle_ampl35_over_error > 5)
```

## Caveats and Known Limitations
- **Candidates until spectroscopic & SED follow-up**: An unseen companion could still be a compact inner binary in a hierarchical triple; high-resolution RVs and broadband SEDs are required to confirm darkness and single-body nature (p. 2, p. 12).
- **Strong selection incompleteness**: Only two-body orbits (`Orbital`, `SB1`, `AstroSpectroSB1`) with $f_{M,a} > 2\,M_\odot$ and $M_{2,{\rm min}} > 2\,M_1$ were searched. Mass-gap BHs (such as `3425577610762832384`), $P > 3\,000$ d acceleration/trend BHs, BHs around M dwarfs, faint BH-WD pairs beyond $\sim 200$ pc, and $P < 10$ d astrometric BHs (like Cyg X-1) are missed (p. 4, pp. 9-11).
- **GSP-Phot failures in high extinction**: As demonstrated by BH15 ($A_V = 4.2$), GSP-Phot can severely overestimate $T_{\rm eff}$, $M_1$ ($4.38$ vs. $0.8\,M_\odot$), and $[{\rm M/H}]$ ($+0.14$ vs. $-1.29$), requiring independent SED and spectroscopic checks (p. 8).
- **High-eccentricity sensitivity loss**: Gaia's astrometric and spectroscopic orbital recovery declines at high eccentricity, biasing the observed $e-P$ distribution (p. 10).
- **Uncertain Galactic scaling**: The $10^4-10^5$ Galactic population estimate is sensitive to the total Milky Way star count, unknown metallicity dependence, and unconstrained $P > 3000$ d and M-dwarf populations (p. 11).

## Relevance for a Thesis
Even for an exoplanet-focused thesis, DPACP-225 is the gold-standard blueprint for **dark-companion vetting** in Gaia DR4 astrometry:
1. Applying `tentative_parallax_bias` with a $7\,\mu{\rm as}$ quadrature floor before computing $f_{M,a}$ or $M_2$.
2. Running 500-iteration transit-level bootstrap resampling (16th-84th percentile within $3.5\sigma$ of published $P$ and $a_0$) plus `astro_scanangle_ampl35_over_error` and PDC checks to catch bimodal spurious solutions that look clean in $\chi^2$ and `significance`.
3. Cross-checking epoch RVs, phase-folded epoch photometry (eclipses/ellipsoidal modulation), and independent SEDs (never trusting GSP-Phot blindly in high extinction).
This exact vetting pipeline transfers directly to exoplanet, brown-dwarf, white-dwarf, and neutron-star searches in `nss_two_body_orbit` and `epoch_astrometry`.

## Points to Remember
- DPACP-225 delivers **26 solid dormant BH binaries** (23 new + BH1, BH2, BH3) in `gaiadr4.bh_two_body_orbit` (126 rows total with `confidence_level` 1, 2, or 3) (pp. 1, 4, 20).
- Breakdown by discovery channel: **21 `Orbital`**, **4 `AstroSpectroSB1`** (BH3, BH12, BH15, BH26), and **1 `SB1`** (BH4) (pp. 3-4, 7).
- Subtracting `tentative_parallax_bias` (with $7\,\mu{\rm as}$ quadrature uncertainty) is mandatory before computing $f_{M,a} = (a_0/\varpi_{\rm corr})^3 P^{-2}$ (p. 2).
- Of 103 `Orbital` sources with $f_{M,a} > 2\,M_\odot$, 60 were rejected as unreliable (20 scan-angle, 56 bootstrap instability, 16 RV mismatch), 5 refuted (4 eclipsing + HIP 15429), and 17 marked uncertain (pp. 2-3).
- **Gaia BH4** ($P = 1.878$ d, $M_{\rm BH} \simeq 8.9\,M_\odot$, $d \approx 754$ pc) is an X-ray binary progenitor showing $\sim 1\%$ ellipsoidal + beaming variability in Gaia $G$ photometry (pp. 7-8).
- **Gaia BH15** ($37.4 \pm 1.7\,M_\odot$, $P = 2621$ d, $d = 2.76$ kpc) orbits a metal-poor giant ($[{\rm M/H}] = -1.29$, $M_1 = 0.8\,M_\odot$) on a low-energy retrograde inner-Galaxy orbit; GSP-Phot failed badly due to $A_V = 4.2$ (pp. 8-9).
- **Gaia BH21** ($10.24\,M_\odot$ BH + $0.37\,M_\odot$ WD at $\sim 200$ pc) is the nearest known BH to Earth (p. 9).
- **Gaia BH6 and BH10** host short-lived ($\sim 100$ Myr) sdB companions; BH10 has a likely Swift X-ray counterpart ($L_X \simeq 5 \times 10^{31}\,{\rm erg\,s}^{-1}$) (p. 9).
- **Gaia BH17** ($P = 21.65$ d, $e = 0.002 \pm 0.055$) is too wide for post-BH tidal circularisation, implying a low natal kick and minimal mass loss (p. 9).
- For wide BHs ($P > f_{M,a}^{-1/2}$ yr), $a_0 > \varpi$, so the discovery horizon is set by parallax precision ($\varpi/\sigma_\varpi > 7$), not BH mass (p. 10).
- Volume scaling from 13 wide BHs within 2.5 kpc implies at least $10^4-10^5$ dormant BH binaries in the Milky Way (pp. 10-11).

## Questions to Check Yourself
1. Why is subtracting `tentative_parallax_bias` (and adding $7\,\mu{\rm as}$ in quadrature) mandatory before computing $f_{M,a}$ for distant BH candidates?
2. What four independent vetting steps eliminated 65 unreliable or refuted systems from the initial 103 `Orbital` sources with $f_{M,a} > 2\,M_\odot$?
3. How does the Appendix A bootstrap stability test catch spurious orbits that have high `significance` and low `astro_scanangle_ampl35_over_error`?
4. Why is the $M_{2,{\rm min}} > 2\,M_1$ criterion enforced across all three channels (`Orbital`, `SB1`, `AstroSpectroSB1`)?
5. Why did post-DR3 summary-statistic catalogues (Andrew et al. 2022; Müller-Horn et al. 2026) miss all 23 newly discovered solid DR4 BHs?
6. What three Gaia data modalities (spectroscopy, astrometry, photometry) combined to confirm Gaia BH4, and what physical effects drive its $\sim 1\%$ photometric modulation?
7. Why did GSP-Phot fail so severely on Gaia BH15, and how was its true primary mass ($0.8\,M_\odot$) established?
8. What do Gaia BH21 (WD companion at 200 pc) and Gaia BH17 ($P = 21.65$ d, $e \approx 0$) teach us about BH binary evolution and natal kicks?
9. Prove why the discovery horizon for wide dormant BH binaries in Gaia DR4 is dictated by parallax precision rather than BH mass.
10. Why is Cygnus X-1 absent from `gaiadr4.bh_two_body_orbit`, and what did folding its DR4 epoch astrometry recover?

> [!example]- Answers
> 1. Because $f_{M,a} = (a_0/\varpi_{\rm corr})^3 P^{-2} \propto \varpi_{\rm corr}^{-3}$, a small uncorrected parallax zero-point offset on a small-parallax star produces an unrealistically inflated mass function; the $7\,\mu{\rm as}$ noise combines the $2\,\mu{\rm as}$ formal and $5\,\mu{\rm as}$ systematic bias uncertainties (p. 2).
> 2. (i) `astro_scanangle_ampl35_over_error > 5` with $P < 1$ yr (20 sources), (ii) 500-iteration bootstrap resampling + PDC scan-angle test (56 unstable), (iii) Gaia epoch RV contradiction (16 sources), and (iv) phase-folded Gaia epoch photometry eclipse checks plus literature check (4 eclipsing + HIP 15429) (pp. 2-3).
> 3. Randomly resampling $N$ transits with replacement 500 times reveals bimodal/multimodal period-amplitude solutions (e.g. `2143673707068703744` splitting between 107 d and 900 d); solid solutions keep the 16th-84th percentiles of $P$ and $a_0$ within $3.5\sigma$ of the published values (p. 19).
> 4. If $M_{2,{\rm min}} \le 2\,M_1$, the unseen companion could be a luminous main-sequence star whose light is diluted by an evolved or stripped primary (like HIP 15429) rather than a compact object (p. 3).
> 5. Those searches required `rv_method_used = 1` ($G_{\rm RVS} < 12$, restricting MS stars to $\lesssim 700$ pc); the only two MS solid BHs meeting this (BH12, BH17) failed their `parallax_over_error` cut or were missed, while giant BH15 varied too slowly over the shorter DR3 baseline (pp. 4-5).
> 6. `SB1` RVs ($K \sim 300\,{\rm km\,s}^{-1}$), epoch astrometry ($a_0 = 0.071$ mas constraining $i$), and Gaia $G$ photometry showing $\sim 0.6\%$ ellipsoidal modulation at $P/2$ plus $\sim 0.4\%$ relativistic Doppler beaming at $P$ (pp. 7-8).
> 7. High extinction ($A_V = 4.2$) caused GSP-Phot to overestimate distance (4.1 vs. 2.76 kpc), $M_1$ ($4.38$ vs. $0.8\,M_\odot$), and $[{\rm M/H}]$ ($+0.14$ vs. $-1.29$). Combining DR4 RVS + DR3 XP spectra ($T_{\rm eff} = 4431$ K, $[{\rm M/H}] = -1.29$) with a broadband SED ($R = 49\,R_\odot$) and MIST tracks gave $M_1 = 0.8 \pm 0.1\,M_\odot$ (p. 8).
> 8. BH21 ($0.37\,M_\odot$ low-mass WD at 200 pc) shows prior mass transfer and implies faint BH-WD binaries are common nearby; BH17's circular orbit ($e = 0.002$) at $P = 21.65$ d is too wide for post-BH tidal circularisation, pointing to little mass loss and a small natal kick (pp. 9-10).
> 9. From Eq. 1, $a_0/\varpi = f_{M,a}^{1/3} P^{2/3} > 1$ whenever $P > f_{M,a}^{-1/2}$ yr ($\sim 130$ d for $10\,M_\odot$). Since the astrometric binary catalogue enforces $\varpi/\sigma_\varpi > 7$, the orbit is already well resolved whenever the parallax passes the cut (p. 10).
> 10. Its $P = 5.6$ d period is too short for the DR4 astrometric NSS pipeline, but phase-folding its DR4 epoch astrometry at 5.6 d recovers $a_0 = 0.043 \pm 0.011$ mas and $\varpi_{\rm corr} = 0.507$ mas, matching VLBA within $1\sigma$ (p. 9).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-216_Astrometric_Binaries]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems]]
- [[Selecting and vetting dormant black hole binaries in Gaia DR4]]
- [[Ellipsoidal tidal distortion and relativistic beaming in short-period compact binaries]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]

---
layout: "default"
title: "DPACP-292_The_Exoplanet_Candidate_Catalogue"
---
# DPACP-292 The Exoplanet Candidate Catalogue

## Metadata
- **Authors**: Gaia Collaboration, A. Sozzetti, M. Pinamonti, U. Abbas, C. Babusiaux, A. Binnenfeld, Y. Damerdji, E. Gosset, et al.
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-292), dated 30 November 2026.
- **Status**: Proofs / submitted (Gaia DR4 Performance Verification Paper).
- **PDF**: DR4-DPACP-292-The_Exoplanet_Candidate_Catalogue.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-16 (abstract, intro, `nss_masses`, selection criteria, TBO/MAO statistics, known exoplanets), 16-35 (internal/external validation, PMA, GaiaPMEX, `RvConstrained`, SB1 channel, transit channel, HWO targets), and 35-48 (S-type/P-type stellar systems, young stars & Sco-Cen coeval test, HD 30422 debris disc, 14 white dwarfs, UCDs, 100 pc FGK occurrence rate, `gaia_exoplanet_candidates` schema, Tables 3-4, DR5 outlook). All counts, medians, column names, and table names come directly from the PDF.

## Executive Summary
DPACP-292 presents the first large Gaia exoplanet candidate catalogue, built from 66 months of Gaia DR4 observations across all three observational channels: astrometry, RVS spectroscopy, and epoch photometry (p. 1). Delivered in `gaiadr4.gaia_exoplanet_candidates`, the catalogue contains **8 230 astrometric exoplanet candidates** (`Gaia-ASOI-*`, $M_c < 30\,M_{\rm J}$, exceeding the current NASA Exoplanet Archive total by $1.27\times$ and matching the full Kepler KOI haul), **60 spectroscopic entries** (`Gaia-RVOI-*`, including 40 new candidates), and **1 007 transit entries** (`Gaia-TROI-*`, including 362 new vetted candidates) (p. 46). Among the 8 230 astrometric candidates, **3 654** have $M_c < 13\,M_{\rm J}$, **2 829** have high planetary/dark probability ($P_{\rm exo}$ or $P_{\rm dark} > 0.5$), and **922** have $P_{\rm exo} = 1.0$ (Table 3, p. 46). Combining Gaia data with external radial velocities and internal `AstroSpectroSB1` orbits, the paper confirms **eight new Gaia exoplanets**, **`Gaia-7 b` through `Gaia-14 b`** (Table 4, p. 46). A preliminary 100 pc FGK injection-recovery experiment yields a cold-Jupiter occurrence rate of $f_{\rm CJ} = 2.08^{+0.16}_{-0.1}\%$ ($365.25 < P < 3000$ d, $1 < M_c < 20\,M_{\rm J}$), a factor of $\sim 2.5$ below RV estimates ($5.40\%$) due to selection, multiplicity, noise-floor, and aliasing effects (pp. 44-45).

## 1-2. Data, Mass Estimation (`nss_masses`), and Selection Criteria
### 2.1 Comparison with DR3 and `nss_masses` HRD probabilities
In Gaia DR3 (34 months), astrometric exoplanet candidates numbered only 72 `Gaia-ASOI`s (and 10 `Gaia-RVOI`s), with companion masses computed externally in `gaiadr3.binary_masses`. In Gaia DR4 (66 months), companion masses and HRD dark-companion probabilities are computed directly inside the NSS pipeline in `gaiadr4.nss_masses` and `nss_masses_supp` (p. 3; see [[07_Non-Single_Stars]] and [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]):
- **Primary masses ($M_1$)**: Isochrone fitting in the extinction-corrected $(M_{G,0}, (G_{\rm BP}-G_{\rm RP})_0)$ diagram testing different flux ratios, using metallicities from GSP-Spec, GSP-Phot, or solar default (`m1_ref`), 3D extinction from Lallement et al. (2022), and PARSEC isochrones rescaled at low mass to Chevalier et al. (2023) and Mann et al. (2019). White dwarfs are assigned $M_1 = 0.65 \pm 0.16\,M_\odot$, and stars fainter than $M_G = 16.4$ are assigned $0.05 \pm 0.025\,M_\odot$ (p. 3).
- **Twin-binary degeneracy (Eq. 1, p. 2)**: The astrometric mass function relates observed photocentric semi-major axis $a_0$, parallax $\varpi$, and period $P$ (in days) to masses and flux ratio $F_2/F_1$:
  $$f(M) = (M_1 + M_2)\left(\frac{M_2}{M_1 + M_2} - \frac{F_2/F_1}{1 + F_2/F_1}\right)^3 = \frac{(a_0/\varpi)^3}{(P/365.25)^2}.$$

> [!math]- Derivation: Why twin binaries mimic planets in $f(M)$ and how `nss_masses` breaks the degeneracy
> Let $q = M_2/M_1$ and $\ell = F_2/F_1$. Rewriting Eq. 1 gives $f(M) = M_1(1 + q)\left(\frac{q}{1+q} - \frac{\ell}{1+\ell}\right)^3 = M_1 \frac{(q - \ell)^3}{(1+q)^2(1+\ell)^3}$ (my step). A tiny $f(M)$ (and tiny $a_0$) arises in **two** opposite physical limits:
> 1. **Dark planet**: $q \ll 1$ and $\ell = 0$, giving $f(M) \approx M_1 q^3 = M_2^3/M_1^2$ and zero photometric excess ($\Delta M_G = 0$).
> 2. **Stellar twin**: $q \to 1$ and $\ell \to 1$, so $q - \ell \to 0$ and $f(M) \to 0$, while total luminosity doubles, brightening the system by $\Delta M_G = -2.5\log_{10}(1 + \ell) \to -0.753$ mag above the single-star main sequence (my step).
>
> To separate these two cases, `nss_masses` evaluates two HRD-weighted posterior probabilities alongside `[m2_lower, m2_upper]`:
> - `lowmass_candidate_hrd_proba` ($P_{\rm low}$): upper mass limit $M_{\max} = 80\,M_{\rm J}$.
> - `exoplanet_candidate_hrd_proba` ($P_{\rm exo}$): upper mass limit $M_{\max} = 20\,M_{\rm J}$.
> Neither $P_{\rm exo}$ nor $P_{\rm low}$ can be computed for evolved stars (subgiants/giants) or multiple-star systems where the twin-sequence test is undefined (pp. 3-4).

![gdr4 p292 pexo vs m2lower](../../../assets/images/gdr4_p292_pexo_vs_m2lower.png)
*Fig. 1 of DPACP-292, p. 4. `exoplanet_candidate_hrd_proba` versus `m2_lower` for systems with `lowmass_candidate_hrd_proba > 0.5` (colourbar), showing the transition above $13\,M_{\rm J}$ (vertical dashed line) toward the $20\,M_{\rm J}$ cap.*

### 2.2 Four selection criteria for astrometric candidates
Drawing from `nss_masses` and `nss_masses_supp` (preferring `_supp` when both exist) and orbital tables `nss_two_body_orbit*` and `nss_multiple_orbits*` across `Orbital`, `OrbitalAlternative`, `OrbitalPoorlyConstrained`, `SB1`, `AstroSpectroSB1`, `OrbitalAlternativeAcceleration`, `OrbitalAlternativeJerk`, and `OrbitalAlternativeMultiple` (from both [[DPACP-216_Astrometric_Binaries\|DPACP-216]] and [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]), candidates must satisfy (pp. 4-5; see [[How the Gaia DR4 exoplanet candidate catalogue is built and vetted]]):
1. `m2_lower < 30 MJ` (chosen because the driest part of the brown dwarf desert sits near $30\,M_{\rm J}$, rather than 13 or 20 $M_{\rm J}$), **AND** at least one of:
2. `exoplanet_candidate_hrd_proba` ($P_{\rm exo}$) $> 0.1$, **OR**
3. `lowmass_candidate_hrd_proba` ($P_{\rm low}$) $> 0.5$ (retaining $20-30\,M_{\rm J}$ companions and evolved hosts where $P_{\rm exo}$ is 0 or undefined), **OR**
4. `m2_upper < 30 MJ` (retaining multi-channel/multiple-orbit solutions where HRD probabilities are undefined).

## 3-4. Astrometric Candidate Populations: TBO (7 535) and MAO (474)
### 3. Single-companion astrometric sample (7 535 TBO, 105x DR3)
- **Confidence breakdown**: **2 503** (33%) have $P_{\rm exo} > 0.5$ (**855** with $P_{\rm exo} = 1.0$), plus **2 291** with $P_{\rm low} > 0.5$ exclusively (59-64% high-confidence overall) (p. 5, p. 46).
- **Hosts & HRD (Fig. 2)**: Median $G = 12.3$ mag (range $2.7-20.6$ mag), median $d = 214$ pc (from 4.47 pc for GJ 9066 to 2.1 kpc). Highest-confidence candidates ($P_{\rm exo} = 1.0$) sit at $d < 400$ pc and $9 \lesssim G \lesssim 13$ mag around solar-type stars. On the lower MS, a low-$P_{\rm exo}$ ($\lesssim 0.3$) band sits $0.5-0.75$ mag above the MS (twin binary false positives), while 283 TBO (305 total) sit $> 1$ mag above the MS (young pre-MS stars) (pp. 5-6).
- **Orbits & masses (Figs. 4, 8)**: Median $P = 1511$ d (peaking near 2000 d, the 5.5 yr DR4 baseline), median $e = 0.44$, median $a_0 = 163\,\mu{\rm as}$ (minimum $25\,\mu{\rm as}$; $106\,\mu{\rm as}$ median for $P_{\rm exo} = 1.0$). Median $M_c = 14.5\,M_{\rm J}$ overall, $8.4\,M_{\rm J}$ for $P_{\rm exo} > 0.5$, and **$6.1\,M_{\rm J}$** for $P_{\rm exo} = 1.0$ (88% of $P_{\rm exo} = 1.0$ have $M_c < 10\,M_{\rm J}$). Only **21** candidates have $M_c < 1.0\,M_{\rm J}$ (lowest is $0.12\,M_{\rm J}$ around LP 368-128) (pp. 6-8).
- **Host metallicity & mass ratio**: Median $[{\rm M/H}] = +0.04$ overall, $+0.14$ for $P_{\rm exo} > 0.5$, and **$+0.26$** for $P_{\rm exo} = 1.0$ (vs. $-0.02$ for $P_{\rm low} > 0.5$), matching the RV giant-planet metallicity correlation. Median mass ratio $q = M_c/M_1 = 0.0079$ for $P_{\rm exo} > 0.5$ vs. $0.0015$ for known RV planets (p. 9).
- **Scan-angle cleanliness**: Only 11 TBO sources have `ipd_frac_multi_peak > 10` and 9 have `astro_scanangle_ampl35_over_error > 5` with $P < 1$ yr (p. 5).

![gdr4 p292 hrd candidates](../../../assets/images/gdr4_p292_hrd_candidates.png)
*Fig. 2 of DPACP-292, p. 5. HR diagram of the 7 535 single-companion TBO candidates coloured by $P_{\rm exo}$ (or $P_{\rm low}$), showing the empirical MS, $q=1$ twin sequence, 20 Myr pre-MS isochrone, and $0.6\,M_\odot$ WD track.*

![gdr4 p292 p a0 e hist](../../../assets/images/gdr4_p292_p_a0_e_hist.png)
*Fig. 4 of DPACP-292, p. 7. Period $P$, semi-major axis $a_0$, and eccentricity $e$ distributions for all TBO candidates (black), $P_{\rm exo} > 0.5$ (red), $P_{\rm low} > 0.5$ (green), and $P_{\rm exo} = 1.0$ (blue).*

![gdr4 p292 mass period](../../../assets/images/gdr4_p292_mass_period.png)
*Fig. 8 of DPACP-292, p. 8. Mass-period plane of Gaia DR4 TBO candidates compared with NASA Exoplanet Archive planets (grey squares) and the mock DR4 catalogue of Lammers & Winn (2026) (cyan triangles).*

### 4. Multiple-companion astrometric sample (474 MAO & multi-channel)
- **412 MAO** solutions in `nss_multiple_orbits*` (exclusively from DPACP-223, hence within $\sim 200$ pc, median $d = 119$ pc, median $G = 11.7$ mag): **234** `OrbitalAlternativeAcceleration`, **156** `OrbitalAlternativeJerk`, and **22** `OrbitalAlternativeMultiple` (always one companion $< 30\,M_{\rm J}$ and one $> 30\,M_{\rm J}$; no two-planet Keplerian fits yet), plus **62 multi-channel** (astrometric + short-period spectroscopic) systems (pp. 10-11).
- Among MAO candidates, 160 have $P_{\rm exo} > 0.5$ (67 with $P_{\rm exo} = 1.0$) and 59 have $P_{\rm low} > 0.5$ exclusively (46% high-confidence) (p. 46).

## 5-7. Validation, Known Planets, `RvConstrained`, and 8 New Confirmations
### 5. Known exoplanets (92 TBO + 14 MAO)
Cross-matching the NASA Exoplanet Archive yields **92 TBO** and **14 MAO** matches (including 16 TBO + 1 MAO added manually). Across 79 TBO systems with RV literature orbits (Fig. 14), median fractional differences are **3.1% in $P$**, **~33% in $e$**, and **~17% in $M_c$** (median $a_0 = 270\,\mu{\rm as}$) (p. 12). Landmark cases include **$\beta$ Pic c**, **$\pi$ Men b**, a new inner **$\sim 5.0\,M_{\rm J}$ ($P = 471$ d)** candidate around **HR 8799**, and the re-confirmation of **HD 33636 b** as a true planet ($M_c \sim 6.3 \pm 2.0\,M_{\rm J}$, $i = 77 \pm 5^\circ$, overturning an earlier HST/FGS M-dwarf claim) (pp. 13-16).

![gdr4 p292 known rv validation](../../../assets/images/gdr4_p292_known_rv_validation.png)
*Fig. 14 of DPACP-292, p. 12. Gaia DR4 orbital periods (top), eccentricities (middle), and companion masses (bottom) versus literature RV values for ~80 known exoplanets (median differences: 3.1% in $P$, ~33% in $e$, ~17% in $M_c$).*

### 6. Internal/external validation and 8 newly confirmed planets (`Gaia-7 b` to `Gaia-14 b`)
Cross-checks with Hipparcos-Gaia proper motion anomalies (PMA), `GaiaPMEX`, and public HARPS/HIRES/CARMENES RVs (plus GAPS HARPS-N follow-up validating 19 new candidates and exposing 6 twin binaries; see [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]) confirm **8 new Gaia exoplanets** (Table 4, p. 46):

| Gaia Name | Catalogue Name | Gaia DR4 `source_id` | Confirmation channel |
| :-- | :-- | :-- | :-- |
| **Gaia-7 b** | HD 26736 | `149005270337201792` | External RV + Gaia astrometry (Sect. 6.5) |
| **Gaia-8 b** | HD 200297 | `6833477002991093888` | External RV + Gaia astrometry (Sect. 6.5) |
| **Gaia-9 b** | $\sigma^1$ CrB | `1328866562170960384` | External RV (after $\sigma^2$ CrB trend) + astrometry (Sect. 6.5) |
| **Gaia-10 b** | HD 120056 | `6064303438971713920` | Internal Gaia `AstroSpectroSB1` (Sect. 6.1) |
| **Gaia-11 b** | HD 89703 | `5245128209236783616` | Internal Gaia `AstroSpectroSB1` (Fig. 17, Sect. 6.1) |
| **Gaia-12 b** | HD 85801 | `5464191469967685504` | Internal Gaia `AstroSpectroSB1` (Sect. 6.1) |
| **Gaia-13 b** | HD 131724 | `1289189723013472000` | Internal Gaia `AstroSpectroSB1` (Sect. 6.1) |
| **Gaia-14 b** | HD 224810 | `2421123474787861120` | Joint Gaia `K2A0` + RVS circumbinary planet (Sect. 10.2.4, [[DPACP-248_Brown_Dwarfs_and_Giant_Planets\|DPACP-248]]) |

![gdr4 p292 gaia11 astrospectro](../../../assets/images/gdr4_p292_gaia11_astrospectro.png)
*Fig. 17 of DPACP-292, p. 16. Joint Gaia DR4 `AstroSpectroSB1` photocentric orbit (top) and RVS radial-velocity curve (bottom) of `Gaia-11` (HD 89703), one of four planets confirmed solely with internal Gaia data.*

### 7. `RvConstrained` analysis and the $\sim 30\,\mu{\rm as}$ systematic floor
Fitting **662 known RV planets** in 564 systems with Gaussian RV priors (`RvConstrainedSingleSystems`, 475 `OrbitalAlternativeExtRvConstrained` solutions, and `RvConstrainedMultipleSystems`) gives tight $P$ and $e$ agreement for $a_0/\sigma_{a_0} > 3$ (median $a_0({\rm MCMC})/a_0({\rm RV}) \simeq 1.7$, as expected since RV gives minimum $a_0$), improves outer orbits like TOI-969 c, and exposes two key biases (p. 23):
1. Long-period, low-significance signals bias $a_0$ upward (and unmodelled binaries like $\nu$ Oct A's WD dominate the signal).
2. For expected $a_0 < 50\,\mu{\rm as}$, fitted $a_0$ aligns around a **$\sim 30\,\mu{\rm as}$ per-transit systematic noise floor**, below which planetary signals cannot be claimed in DR4 astrometry.

## 8-9. Spectroscopic (`Gaia-RVOI`) and Transit (`Gaia-TROI`) Channels
- **Spectroscopic (`SB1`, Sect. 8)**: Starting from **7 657** `SB1` solutions with `m2_lower < 30 MJ`, removing variable stars (12 `vari_*` tables) and re-analysing updated DR4 RVs at $0.27\%$ ($3\sigma$) FAP left 1 830 SB1s. Strict cuts (`bootstrap_probability = 1`, `significance > 8`, $P > 2$ d or $N_{\rm obs} \ge 50$, rejecting `astrometric_motion_corrected = True` in `all_source_rvs`) left 96; TESS light-curve vetting and `ruwe <= 2` left **36 new SB1** + **4 `AstroSpectroSB1`** = **40 new `Gaia-RVOI`** (plus 10 DR3 RVOIs and 10 known planets = **60 total**) (pp. 30-32, p. 46). Highlights in Sect. 8.2: Gaia SB1 recovers **HD 195019 b** down to $K = 255 \pm 31\,{\rm m\,s}^{-1}$, definitively re-confirms **HD 73256 b** ($P = 2.547$ d, $K = 316 \pm 51\,{\rm m\,s}^{-1}$, previously marked FP on NASA Archive), and refutes **Kepler-1541 b** as an eclipsing binary/WD ($P = 8.406$ d, $K = 39.2 \pm 4.7\,{\rm km\,s}^{-1}$, Fig. 28) (p. 30).
- **Transits (`vari_planetary_transit`, Sect. 9)**: **1 007 `Gaia-TROI`** entries (204 known planets, 355 previously reported, 448 unmatched of which 362 survive vetting and $\ge 155$ show repeated TESS dips; full details in [[DPACP-256_Transiting_Planets\|DPACP-256]]) (pp. 32-34, p. 46).

## 10. Special Populations
1. **Nearest stars & Habitable Worlds Observatory (HWO) targets (Sect. 10.1)**: **21 candidates** orbit potential HWO targets (Tuchow et al. 2025): 2 Tier-1 (**$\beta$ Hyi** at $P = 379$ d, $5.45\,M_{\rm J}$, cast in doubt by HARPS $< 10\,{\rm m\,s}^{-1}$ scatter; **HD 76151** at $P = 1.62$ d, likely spurious alias), 4 Tier-2 ($\alpha$ Cir, HD 13579, HD 52711, GJ 348 B), and 15 Tier-3 (p. 35).
2. **S-type binaries (Sect. 10.2.2)**: Cross-matching the Gaia Bottom of the Main Sequence (GBMS, $M_G > 9.5$) finds **121 TBO + 22 MAO** in binaries and **43 TBO + 7 MAO** in higher-order multiples (nearly tripling known low-mass S-type candidates). Cross-matching `nss_resolved_pair*` ($\rho < 4''$, 22.8M pairs) finds **419 TBO** (381 primary, 38 secondary) and **43 MAO** (33 primary, 10 secondary), with zero wide binaries hosting candidates around *both* components. Nearby M-dwarf binary **GJ 65 A** ($d = 2.67$ pc) yields an `OrbitalAlternativeJerk` candidate ($P = 1312$ d, $28\,M_\oplus$), though low-significance and differing from VLTI/GRAVITY's 156 d candidate (pp. 36-38).
3. **P-type circumbinary candidates & alignment (Sects. 10.2.3-10.2.4, Fig. 38)**: **19 MAO** circumbinary candidates plus **50** astrometric candidates around `SB1`/`SB2`/`EclipsingSpectroSB2` inner binaries (median outer mass $\sim 15\,M_{\rm J}$, almost all outside the Holman & Wiegert 1999 stability boundary). Across the 22 `OrbitalAlternativeMultiple` systems, mutual inclinations are non-isotropic with median **$i_{\rm rel} = 22^\circ$** (~30% have $i_{\rm rel} < 10^\circ$), led by coplanar **Gaia-14 b** ($i_{\rm rel} \sim 5^\circ$), while **VZ Cep** is strongly misaligned ($i_{\rm rel} \gtrsim 44^\circ$) (pp. 38-40).
4. **Young stars & debris discs (Sect. 10.3)**: **350 young hosts** (305 sitting $> 1$ mag above the MS + 45 independently flagged; mostly $\sim 0.2\,M_\odot$ M dwarfs at median 125 pc). Because pre-MS contraction mimics the $+0.75$ mag binary shift ($L \propto t^{-2/3}$), $P_{\rm exo}$ saturates at $\approx 0.25$ and `m2_upper` stays unconstrained (median $323\,M_{\rm J}$). Testing **66 young candidates in Sco-Cen (UCL/LCC, 15 Myr)** against the empirical coeval single-star sequence of 5 831 members reveals a **$+0.73$ mag** median offset (83% $> 0.4$ mag above), placing a **95% upper limit of 11%** on the dark-companion fraction (only 5 lie within 0.15 mag and remain viable substellar candidates)! Among 154 SPHERE debris-disc hosts, 4 enter the catalogue: $\beta$ Pic, HR 8799, HD 52265, and one new discovery, **HD 30422** ($P_{\rm exo} = 1.00$, $P = 4.96$ yr, $M_c = 4.9-5.7\,M_{\rm J}$, $a = 3.3$ au, line of nodes $\Omega = 95.3^\circ$ aligned within $\sim 2^\circ$ of its resolved Herschel debris disc) (pp. 40-42).
5. **White dwarfs (Sect. 10.4) & ultracool dwarfs (Sect. 10.5)**: **14 WD candidates** (13 TBO + 1 MAO around **van Maanen 2**, $d = 4.3-141$ pc, $M_c = 1.4-30\,M_{\rm J}$, all with unconstrained `m2_upper` $= 0.82-0.97\,M_\odot$ because faint double-WD companions $< 12\%$ flux escape the HRD test; 4 have $P_{\rm exo} > 0.5$: van Maanen 2, VVV J1411-5920, EGGR 199, Stein 2051 B). Among ultracool dwarfs, **GJ 1001 BC** is exposed as a known L5+L5 binary false positive (pp. 41-45).

![gdr4 p292 circumbinary](../../../assets/images/gdr4_p292_circumbinary.png)
*Fig. 38 of DPACP-292, p. 39. Outer companion separation versus inner binary separation for Gaia DR4 circumbinary candidates (red stars) compared to transiting (orange), RV (blue), and microlensing (green) circumbinary planets, with the Holman & Wiegert (1999) stability limit (black line).*

## 11. Preliminary 100 pc FGK Cold-Jupiter Occurrence Rate
Selecting all `Orbital` TBO candidates with $\varpi > 10$ mas ($d < 100$ pc) around FGK stars ($0.65 < M_1 < 1.4\,M_\odot$) gives **276** candidates against 60 766 FGK stars, reduced by 50% for stellar multiplicity to **$N_{\rm eff} = 30\,383$** effective single FGK stars (p. 44). Running injection-recovery (Pinamonti & Sozzetti 2026) with quadrature noise floors of **$30\,\mu{\rm as}$** ($G > 9$) and **$60\,\mu{\rm as}$** ($G < 9$) across 1 500 random stars + the 276 hosts gives an average completeness $\bar{C} = \mathbf{38.7\%}$ for $365.25 < P < 3000$ d ($1-4$ au) and $1 < M_c < 20\,M_{\rm J}$ (Fig. 45). From $N_{\rm det} = 246$ candidates in that box, the Poisson occurrence rate is $f_{\rm CJ} = N_{\rm det}/(N_{\rm eff}\bar{C}) = \mathbf{2.08^{+0.16}_{-0.1}\%}$, a factor of **$\sim 2.5$ lower** than RV estimates ($f_{\rm CJ,RV} = 5.40^{+0.62}_{-0.71}\%$, Naponiello 2026).

DPACP-292 lists **six concrete factors** behind this $2.5\times$ gap (pp. 44-45): (1) RV survey target selection bias (quiet, bright single stars) vs. volume-limited Gaia; (2) RV $M_c \sin i$ vs. Gaia true $M_c$; (3) difficulty replicating HRD false-positive probability cuts in injection-recovery; (4) multi-planet astrometric signal confusion; (5) single-source astrometric error budgets not captured by global $30/60\,\mu{\rm as}$ floors (overestimating completeness); and (6) sparse 1D sampling aliasing causing true planets to be overshadowed and discarded.

![gdr4 p292 completeness 100pc](../../../assets/images/gdr4_p292_completeness_100pc.png)
*Fig. 45 of DPACP-292, p. 45. Period-mass completeness map for the 100 pc FGK `Orbital` sample (grey scale, averaging 38.7% in $1-20\,M_{\rm J}$, $365-3000$ d) with the 276 detected candidates (red circles). Sensitivity peaks at 1000-2000 d and drops steeply beyond 2000 d.*

## 12-13. Final Catalogue Table (`gaia_exoplanet_candidates`) and DR5 Outlook
The public archive table `gaiadr4.gaia_exoplanet_candidates` carries columns: `gaia_candidate_id` (`Gaia-ASOI-*`, `Gaia-RVOI-*`, `Gaia-TROI-*`), `gaia_confirmed_id` (`Gaia-#b`), `known_system`, `origin` (DPACP-292, DPACP-248, or both), `solution_type`, and `comments` (e.g. false-positive flags) (pp. 45-46). Note that DPACP-248 contributes 1 053 `Gaia-ASOI`s ($P_{\rm dark} > 0.5$), of which **166** are unique to DPACP-248 (missing `nss_masses` or below $P_{\rm exo}/P_{\rm low}$ cuts).

| Astrometric subset (TBO + MAO, Table 3, p. 46) | $M_c < 30\,M_{\rm J}$ | $M_c < 20\,M_{\rm J}$ | $M_c < 13\,M_{\rm J}$ |
| :-- | --: | --: | --: |
| All `Gaia-ASOI` | 8 230 | 5 923 | 3 654 |
| $P_{\rm exo}, P_{\rm dark} > 0.5$ | 2 829 | 2 793 | 2 303 |
| $P_{\rm exo} = 1.0$ | 922 | 922 | 893 |
| $P_{\rm low} > 0.5$ only | 2 350 | 222 | 82 |

**DR5 outlook (Sect. 13, p. 47)**: Extending the baseline from 5.5 yr to the full **10.5 yr** in DR5, combined with improved AGIS calibration pushing bright stars ($G < 13$ mag) closer to the photon-noise floor, will open sensitivity across and beyond the snowline out to Jupiter-like 10-12 yr orbits.

## Using it
*(Both snippets below are **untested** and use only table and column names explicitly printed in DPACP-292.)*

### ADQL: Select high-confidence planetary candidates ($P_{\rm exo} = 1.0$, $M_c < 13\,M_{\rm J}$) with scan-angle checks
```sql
-- Untested ADQL query using columns from DPACP-292 Sects. 2, 3, and 12
SELECT
    c.gaia_candidate_id,
    c.gaia_confirmed_id,
    c.known_system,
    c.origin,
    c.solution_type,
    m.m2_lower,
    m.m2_upper,
    m.exoplanet_candidate_hrd_proba,
    m.lowmass_candidate_hrd_proba,
    g.phot_g_mean_mag,
    g.parallax,
    g.ipd_frac_multi_peak
FROM gaiadr4.gaia_exoplanet_candidates AS c
JOIN gaiadr4.nss_masses AS m
  ON c.source_id = m.source_id
JOIN gaiadr4.gaia_source AS g
  ON c.source_id = g.source_id
WHERE c.gaia_candidate_id LIKE 'Gaia-ASOI-%'
  AND m.exoplanet_candidate_hrd_proba = 1.0
  AND m.m2_lower < 13.0
  AND g.ipd_frac_multi_peak <= 10
ORDER BY m.m2_lower ASC
```

### ADQL: Retrieve all 8 newly confirmed Gaia DR4 planets (`Gaia-7 b` to `Gaia-14 b`)
```sql
-- Untested ADQL query using Section 12 columns (p. 46)
SELECT
    gaia_candidate_id,
    gaia_confirmed_id,
    known_system,
    origin,
    solution_type,
    comments
FROM gaiadr4.gaia_exoplanet_candidates
WHERE gaia_confirmed_id IS NOT NULL
ORDER BY gaia_confirmed_id
```

## Caveats and Known Limitations
- **Twin-binary false positives**: Near-equal-mass binaries ($M_2/M_1 \simeq F_2/F_1$) mimic small $a_0$, especially on the lower MS ($9 < M_G < 12$, where DR3 follow-up showed 30-50% twin contamination) and among young pre-MS stars (Sco-Cen coeval test shows $\ge 89\%$ of young candidates are twin binaries) (pp. 2-4, p. 41).
- **Short-period spurious aliases**: Many astrometric solutions with $P < 10$ d (e.g. HWO Tier-1 HD 76151 at 1.62 d, Tier-2 HD 52711 at 1.91 d) are spurious aliases refuted by RVs (p. 14, p. 35).
- **Systematic noise floor**: Per-transit systematic floor sits near $\sim 30\,\mu{\rm as}$ ($G > 9$ mag) and $\sim 60\,\mu{\rm as}$ ($G < 9$ mag, worse for $G < 5$ mag), preventing planetary claims below $a_0 \approx 50\,\mu{\rm as}$ (p. 23, p. 44).
- **Unconstrained white-dwarf upper masses**: All 14 WD candidates have `m2_upper` $= 0.82-0.97\,M_\odot$ because double-WD companions contributing $< 12\%$ flux escape the HRD test (pp. 41-42).
- **Low-metallicity GSP-Phot tail**: Candidates with $[{\rm M/H}] < -0.5$ come mainly from GSP-Phot and require spectroscopic confirmation (p. 9).
- **Occurrence-rate systematics**: The preliminary $2.08\%$ cold-Jupiter rate is sensitive to unmodelled single-source errors, aliasing losses, multiplicity confusion, and HRD-cut completeness (pp. 44-45).

## Relevance for a Thesis
1. **Resolving the $2.5\times$ cold-Jupiter occurrence-rate gap**: Build a forward-modelled 100 pc FGK occurrence rate directly from public `epoch_astrometry` (incorporating per-source noise, aliasing, HRD probability cuts, and multiplicity) to determine whether the $2.08\%$ vs. $5.40\%$ discrepancy is astrophysical or methodological.
2. **Joint DR4 astrometry + public RV confirmation & 3D architectures**: Combine DR4 `epoch_astrometry` with HARPS/HIRES/CARMENES archives on high-$P_{\rm exo}$ candidates and the 22 `OrbitalAlternativeMultiple` circumbinary/S-type systems to confirm new planets and measure 3D mutual inclinations.
3. **Vetting special sub-populations**: Apply the Sco-Cen coeval-sequence method to other young associations/open clusters, or follow up the 14 WD candidates and 21 HWO targets with high-contrast imaging / RVs.

## Points to Remember
- `gaiadr4.gaia_exoplanet_candidates` delivers **8 230 `Gaia-ASOI`** ($M_c < 30\,M_{\rm J}$), **60 `Gaia-RVOI`** (40 new), and **1 007 `Gaia-TROI`** (362 new vetted) (p. 46).
- Astrometric selection requires `m2_lower < 30 MJ` (chosen near the driest part of the brown dwarf desert) plus $P_{\rm exo} > 0.1$ OR $P_{\rm low} > 0.5$ OR `m2_upper < 30 MJ` (pp. 4-5).
- Among the 8 230 `Gaia-ASOI`s, **3 654** have $M_c < 13\,M_{\rm J}$, **2 829** have $P_{\rm exo}/P_{\rm dark} > 0.5$, and **922** have $P_{\rm exo} = 1.0$ (median $M_c = 6.1\,M_{\rm J}$, median $[{\rm M/H}] = +0.26$) (pp. 6-9, 46).
- **8 new Gaia exoplanets (`Gaia-7 b` to `Gaia-14 b`)** are confirmed: 4 internally via `AstroSpectroSB1` (Gaia-10 to 13), 3 via external RVs (Gaia-7 to 9), and 1 circumbinary planet via `K2A0` + RVS (Gaia-14) (p. 46).
- Across 79 known RV planets in TBO, Gaia agrees to 3.1% in $P$, ~33% in $e$, and ~17% in $M_c$; HD 33636 b is re-confirmed as a $6.3\,M_{\rm J}$ planet, and HR 8799 shows a new inner $5.0\,M_{\rm J}$ ($P = 471$ d) candidate (pp. 12-16).
- The `RvConstrained` analysis (662 known RV planets) reveals a **$\sim 30\,\mu{\rm as}$** per-transit systematic floor below $a_0 \approx 50\,\mu{\rm as}$ (p. 23).
- Strict `SB1` vetting cuts 7 657 initial solutions down to 36 new SB1 + 4 `AstroSpectroSB1` candidates, re-confirms HD 73256 b, and refutes Kepler-1541 b ($K = 39.2\,{\rm km\,s}^{-1}$) (pp. 30-32).
- The 22 `OrbitalAlternativeMultiple` circumbinary/S-type systems are preferentially aligned (median $i_{\rm rel} = 22^\circ$, ~30% $< 10^\circ$) (pp. 39-40).
- In Sco-Cen (UCL/LCC), the coeval-sequence test proves that $\ge 89\%$ of the 66 young pre-MS candidates are unresolved near-equal-mass twin binaries (95% dark upper limit $= 11\%$) (p. 41).
- **HD 30422** ($P_{\rm exo} = 1.00$, $5\,M_{\rm J}$, $a = 3.3$ au) is a new candidate aligned within $\sim 2^\circ$ of its resolved Herschel debris disc; **14 WD candidates** include van Maanen 2 (pp. 41-42).
- The preliminary 100 pc FGK cold-Jupiter rate is **$2.08^{+0.16}_{-0.1}\%$** (38.7% completeness, 246 candidates, 30 383 effective single stars), $\sim 2.5\times$ lower than RV rates ($5.40\%$) (p. 44).

## Questions to Check Yourself
1. Why does Eq. 1 ($f(M)$) allow a quasi-equal-mass binary to mimic a planetary companion, and how does `nss_masses` use the HRD to assign `exoplanet_candidate_hrd_proba`?
2. Why was `m2_lower < 30 MJ` chosen as the mass threshold for `gaia_exoplanet_candidates` instead of $13\,M_{\rm J}$ or $20\,M_{\rm J}$?
3. Why are `exoplanet_candidate_hrd_proba` values missing for subgiants, giants, and multiple-star systems, and which selection criteria still bring those hosts into the catalogue?
4. How were the eight newly confirmed exoplanets (`Gaia-7 b` to `Gaia-14 b`) confirmed across different data channels?
5. What systematic noise floor does the `RvConstrained` analysis uncover, and what happens to fitted $a_0$ for planets with expected $a_0 < 50\,\mu{\rm as}$?
6. What filtering steps reduced the 7 657 initial `SB1` candidates down to 36 new spectroscopic exoplanet candidates?
7. Why does the standard HRD twin-binary test fail for the 350 young pre-main-sequence candidates, and what did the Sco-Cen coeval-sequence test reveal?
8. Why do all 14 white-dwarf exoplanet candidates have unconstrained `m2_upper` $= 0.82-0.97\,M_\odot$ despite passing the white-dwarf HRD test?
9. What are the six factors that may explain why the preliminary DR4 100 pc FGK cold-Jupiter occurrence rate ($2.08\%$) is $\sim 2.5\times$ lower than the RV rate ($5.40\%$)?
10. What new science will Gaia DR5 (10.5 yr baseline) unlock compared to DR4 (5.5 yr)?

> [!example]- Answers
> 1. In $f(M) = (M_1+M_2)\left(\frac{M_2}{M_1+M_2} - \frac{F_2/F_1}{1+F_2/F_1}\right)^3$, a twin binary has $M_2/M_1 \simeq F_2/F_1$, cancelling $a_0$ just like a dark planet. `nss_masses` compares the star's $(M_{G,0}, (G_{\rm BP}-G_{\rm RP})_0)$ position against single-star PARSEC isochrones versus the $-0.753$ mag twin sequence to compute $P_{\rm exo}$ ($M_{\max} = 20\,M_{\rm J}$) and $P_{\rm low}$ ($M_{\max} = 80\,M_{\rm J}$) (pp. 2-3).
> 2. Because the driest minimum of the brown dwarf desert lies near $30\,M_{\rm J}$, rather than at the conventional $13\,M_{\rm J}$ deuterium-burning or $20\,M_{\rm J}$ `nss_masses` cap (p. 4).
> 3. The single-star vs. twin-sequence HRD test is undefined for evolved stars (subgiants/giants) and unresolved triples; those hosts enter via Criteria 3 ($P_{\rm low} > 0.5$) and 4 (`m2_upper < 30 MJ`) (pp. 4-5).
> 4. Four (`Gaia-10` to `Gaia-13`) were confirmed internally via Gaia `AstroSpectroSB1`, three (`Gaia-7` to `Gaia-9`) via external RVs + Gaia astrometry, and `Gaia-14 b` via joint Gaia `K2A0` + RVS analysis of a circumbinary system (p. 16, p. 46).
> 5. Fitted $a_0$ values pile up around a $\sim 30\,\mu{\rm as}$ per-transit systematic floor when expected $a_0 < 50\,\mu{\rm as}$, preventing planetary detections below that level in DR4 (p. 23).
> 6. Removing variable stars (12 `vari_*` tables), lowering RV FAP from 5% to 0.27% (leaving 1 830), requiring `bootstrap_probability = 1`, `significance > 8`, $P > 2$ d or $N_{\rm obs} \ge 50$, and `astrometric_motion_corrected = False` (leaving 96), then visual TESS vetting + `ruwe <= 2` (leaving 36 new SB1s) (pp. 31-32).
> 7. Pre-MS contraction ($L \propto t^{-2/3}$) makes youth degenerate with the $+0.75$ mag binary brightening, saturating $P_{\rm exo} \approx 0.25$. Comparing 66 UCL/LCC candidates to 5 831 coeval Sco-Cen members showed a $+0.73$ mag median offset, giving a 95% upper limit of only 11% dark companions (pp. 40-41).
> 8. A faint white-dwarf companion contributing $< 12\%$ of the $G$-band flux shifts the system by less than $2\sigma$ ($0.14$ mag) above the mean WD track, escaping the HRD test and leaving double-WD masses up to $0.97\,M_\odot$ allowed (pp. 41-42).
> 9. (1) RV target selection bias vs. volume-limited Gaia, (2) RV $M_c \sin i$ vs. true $M_c$, (3) HRD false-positive cuts in injection-recovery, (4) multi-planet astrometric confusion, (5) unmodelled single-source astrometric errors overestimating completeness, and (6) sparse 1D sampling aliasing (pp. 44-45).
> 10. Doubling the baseline to 10.5 yr and pushing bright-star ($G < 13$) calibration closer to the photon-noise floor will extend astrometric sensitivity across the snowline out to true Jupiter-like ($\sim 10-12$ yr) orbital periods (p. 47).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]]
- [[DPACP-216_Astrometric_Binaries]]
- [[DPACP-256_Transiting_Planets]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[How the Gaia DR4 exoplanet candidate catalogue is built and vetted]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[Gaia DR4 astrometric exoplanet detection limits in period and mass]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Coeval sequence test for young pre-main-sequence astrometric planet candidates in Gaia DR4]]
- [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]
- 2026-12-07 Exoplanets L20 (Prof. Piotto)
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]

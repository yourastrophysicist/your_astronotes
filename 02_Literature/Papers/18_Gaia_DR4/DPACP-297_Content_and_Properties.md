---
layout: "default"
title: "DPACP-297 Content and Properties"
---
# DPACP-297 Content and Properties

## Metadata
- **Authors:** Gaia Collaboration, A.G.A. Brown, A. Vallenari, J. Sahlmann, J.H.J. de Bruijne, T. Prusti, F. Arenou, C. Babusiaux, et al.
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (manuscript no. GaiaDR4Summary, dated November 30, 2026; status: proofs)
- **PDF:** DR4-DPACP-297-Content-and-Properties.pdf
- **Reference index:** [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Read pages 1 to 24 of DR4-DPACP-297-Content-and-Properties.pdf (entire main text, Sects. 1 to 14, plus TOC/figure captions). All numbers, table names, column names, and equations come directly from the PDF.

## Executive Summary
Gaia Data Release 4 (DR4) is the nominal-mission release of Gaia, built from the first **66 months (5.5 years)** of science observations from July 25, 2014 to January 20, 2020 (p. 1, p. 6). It is the first release to publish all originally foreseen data products together with every underlying epoch observation (astrometry, CCD images, photometry, XP spectra, RVS spectra, radial velocities, and line broadening) for the complete, unfiltered working catalogue of **2.8 billion** sources down to $G \sim 23$ (p. 1, p. 3). Alongside the unfiltered `all_source_*` tables, DR4 provides a curated, multi-pipeline `gaia_source` table of **2 billion** reliable sources with consolidated "best" parameters (p. 4). Doubling the DR3 baseline delivers gains of $\sim\sqrt{2}$ in parallax precision and $\sim 2\sqrt{2}$ in proper motion precision, unlocking 33 million non-single star entries, ~8 200-8 300 astrometric exoplanet candidates, 26 dormant black holes (23 new), crowded-field SM imaging, source environment analysis, and diffuse-light residual images (p. 1, p. 4, pp. 22-23).

## 1. Mission timeline and survey architecture (Sects. 1-3)
- **Mission completion:** Gaia completed 10.5 years of science on January 15, 2025, executed end-of-mission technology tests until March 25, 2025, and was passivated on March 27, 2025 (p. 2).
- **DR4 observing span:** 66 months, from OBMT 1078.3795 rev (J2014.5624599 TCB, ~July 25, 2014 10:30:00 UTC) to OBMT 9100.2963 rev (JD 2458869.417711 TCB, ~January 20, 2020 22:00:00 UTC), including 6 months of reverse precession scanning law (started August 2019) to break parallax vs across-scan motion degeneracies (p. 2, p. 6). Reference epoch is **J2017.5 (TCB)**, 1.5 years later than DR3 (p. 7).
- **Four-level data architecture:** **117** distinct data products (**96 TAP tables** and **21 DataLink array products**) organised into four levels (p. 3):
  - **DL1:** Raw/calibrated pixel-level image data (`epoch_image`, `crowded_field_image`, `residual_image`).
  - **DL2:** CCD- and transit-level epoch time series (astrometry, photometry, XP/RVS spectra, RVs).
  - **DL3:** Source-level summaries (`all_source_astrometry`, `all_source_photometry`, `all_source_rvs`, `gaia_source`, mean spectra).
  - **DL4:** Derived astrophysical products (non-single stars, variability, astrophysical parameters, extragalactic, SSOs, ISM).

![gdr4 p297 overview](../../../assets/images/gdr4_p297_overview.png)
*Fig. 1 of DPACP-297, p. 3. Overview of the four Gaia DR4 data product levels (DL1 pixel data, DL2 epoch time series, DL3 source summaries, DL4 astrophysical products) plus specialised pixel-derived products.*

![gdr4 p297 gaiasource build](../../../assets/images/gdr4_p297_gaiasource_build.png)
*Fig. 2 of DPACP-297, p. 4. Construction of the consolidated `gaia_source` table (~2 billion reliable sources) from the unfiltered 2.8-billion-source core tables and specialised pipelines (NSS, SIF-CF, SEAPipe, variability, Apsis).*

- **Source list vs `gaia_source` (Sect. 3.2-3.3):** `all_source_astrometry` (ASA) holds **2 793 009 568** sources (1.85B 6p, 865M 2p, 73M prior-cycle positions to retain time series). About 8.6 million sources flagged as spurious are Solar System objects (bit 5 of `spurious_class`), while 333 million sources in ASA are absent from `gaia_source` yet not flagged spurious (p. 4, p. 7). Always check `spurious_signal` to screen scan-angle-induced periodic artefacts in astrometric and photometric time series (pp. 5-6). See [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]] and [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]].

![gdr4 p297 skymaps](../../../assets/images/gdr4_p297_skymaps.png)
*Fig. 3 of DPACP-297, p. 5. Sky distribution (HEALPix level 9, Galactic Hammer) of all 2.8B sources in ASA (top) vs the 2.0B curated sources in `gaia_source` (bottom), showing removal of scanning-law spurious overdensities.*

![gdr4 p297 g hist](../../../assets/images/gdr4_p297_g_hist.png)
*Fig. 4 of DPACP-297, p. 5. Apparent magnitude distributions ($G$ or $G^\ast$) of ASA, `gaia_source`, non-spurious and spurious subsets, and newly added sources from SEAPipe, SIF-CF, and VBS.*

## 2. Processing upgrades and key equations (Sects. 4, 7)
Major pipeline changes relative to DR3 (pp. 6-7):
- Initial IDU run decoupled from AGIS so DR3 systematics do not propagate into DR4 (see [[02_Simulated_Data_and_Pre-processing]]).
- Double-Peak IPD (DIPD) detects and fits multiple ELSF/PSF peaks in AF windows, adding ~12 million sources detected solely as secondaries in blended transits.
- AGIS produces only **2p** or **6p** solutions (no 5p solutions): every full solution solves for pseudocolour $\nu_{\mathrm{eff}}$ ($\mu\mathrm{m}^{-1}$) to absorb residual chromaticity (see [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]).

Key equations printed in DPACP-297:
1. Approximate OBMT-to-TCB conversion (Eq. 1, p. 6):
$$\mathrm{TCB} \simeq \mathrm{J}2015.0 + \frac{\mathrm{OBMT} - 1717.6256\ \mathrm{rev}}{1461\ \mathrm{rev\ yr}^{-1}}.$$
2. Archive magnitudes ($G_{\mathrm{archive}}$, computed with v3.4 `passbands_used_in_processing`) to official release passbands (v3.5 `passbands_at_release`) (Eq. 2, p. 11):
$$G_{\mathrm{true}} = G_{\mathrm{archive}} + 0.0036, \qquad G_{\mathrm{BP,true}} = G_{\mathrm{BP,archive}} + 0.0060, \qquad G_{\mathrm{RP,true}} = G_{\mathrm{RP,archive}}.$$

> [!math]- Derivation: baseline scaling of astrometric uncertainties (my step)
> For $N \propto T$ uniformly distributed transits over baseline $T$:
> - Position and parallax errors scale as $\sigma_{\alpha,\delta,\varpi} \propto N^{-1/2} \propto T^{-1/2}$. Doubling $T$ from DR3 (34 mo) to DR4 (66 mo) gives $(34/66)^{1/2} \approx 0.72$ ($\approx 1/\sqrt{2}$).
> - Proper motion measures a linear slope over baseline $T$, so $\sigma_\mu \propto T^{-1} N^{-1/2} \propto T^{-3/2}$. Going from 34 to 66 months gives $(34/66)^{3/2} \approx 0.37$ ($\approx 1/(2\sqrt{2})$), matching the observed DR4 factor of 0.38 (p. 8).
> - Acceleration measures curvature ($\propto t^2$), so $\sigma_a \propto T^{-2} N^{-1/2} \propto T^{-5/2}$; extending from DR4 (5.5 yr) to DR5 (10.5 yr) will improve parallax by $\sim 1.4\times$, proper motion by $\sim 2.6\times$, and acceleration by $\sim 5\times$.

## 3. Core data products: astrometry, specialised images, photometry, spectroscopy (Sects. 5-8)

### 3.1 Astrometry and epoch astrometry (Sect. 5)
- **Systematics:** Parallax RMS systematic error reduced to **7-8 $\mu$as** on scales $> 1^\circ$ and **3-4 $\mu$as** on small scales; proper motion systematic RMS is **3-4 $\mu$as yr$^{-1}$** on scales $> 1^\circ$ (now dominated by Solar System acceleration aberration) (p. 7). See [[Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4]].
- **Parallax zero point:** Median bias is **$-46\ \mu$as** (larger magnitude than DR3, but much smoother over sky, $G$, and colour); subtract `tentative_parallax_bias` from `parallax` (p. 7).
- **Reference frame (Gaia-CRF4):** Aligned to ICRF3 with **2 835** sources (orientation) and **1 874 286** sources (spin).
- **Precision gains:** Median formal uncertainty gains over DR3 achieve or beat **0.72** (parallax) and **0.38** (proper motion), matching pre-launch predictions scaled to 5.5 yr across $G = 6\text{-}20$ (p. 8).
- **Epoch astrometry:** Gaia-centric local plane coordinates at CCD level (aberration and Solar-System light bending already removed). Only **AL AF** coordinates are true observations; AC coordinates are computed from catalogue parameters, and SM has negligible astrometric weight (p. 9). See [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]].

![gdr4 p297 astrom unc](../../../assets/images/gdr4_p297_astrom_unc.png)
*Fig. 5 of DPACP-297, p. 8. Formal parallax and proper motion uncertainties vs consolidated $G$ in `gaia_source` (DR4 vs DR3 and pre-launch predictions scaled to 5.5 yr).*

### 3.2 Specialised image products (Sect. 6)

| Product / Table | Sample and scope (pp. 10-11) |
|---|---|
| **Very Bright Stars** (`bright_source_astrometry`) | 49 of the 51 brightest stars ($G \lesssim 2$, incl. Sirius) via VO-sync windows ($\alpha$ Cen A/B missing); 21 with 6p, 20 with 2p solutions. |
| **Crowded Fields** (`crowded_field_source`) | ~20 million sources from full-frame SM SIF readouts in 9 dense regions (LMC, SMC, Baade's window, Sgr I, 47 Tuc, NGC 4372, $\omega$ Cen, M4, M22), reaching ~3 mag deeper than nominal mode. |
| **Source Environment** (`gaia_source_environment`) | ~109 million components found within ~1-2 arcsec around 99 million main-catalogue sources by stacking SM/AF windows. |
| **Diffuse Light** (`residual_image`) | PSF-subtracted 2D AF stacks around ~7 million isolated bright stars ($G < 13$) within ~1.3 arcsec (~0.1 arcsec resolution inside 0.5 arcsec). See [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]]. |

### 3.3 Photometry, XP, and RVS (Sects. 7-8)
- **Integrated and epoch photometry (Sect. 7.1, 7.3):** $G$-band uncertainties improve by $\sqrt{2}$ (and 2-3x for $G_c < 13$). Epoch photometry is published for ~2.8B sources at both transit (`epoch_photometry`) and CCD (`epoch_photometry_ccd`) levels (pp. 11-13). Note the notation distinction: $G$ = PhotPipe, $G^\ast$ = IDU partially calibrated `raw_g_mean_mag`, $G_c$ = consolidated `gaia_source` magnitude.

![gdr4 p297 phot unc](../../../assets/images/gdr4_p297_phot_unc.png)
*Fig. 7 of DPACP-297, p. 12. Photometric uncertainties in consolidated $G_c$, $G_{\mathrm{BP}}$, and $G_{\mathrm{RP}}$ vs $G_c$ (DR4 vs DR3), illustrating the 2-3x bright-end $G$ improvement and bright-end BP/RP features.*

- **XP spectrophotometry (Sect. 7.2):** **1.8 billion** mean spectra to $G \sim 21$ represented as **B-spline** coefficients (replacing DR3 Hermite functions) + covariance matrix; `xp_sampled_mean_spectrum` is discontinued. **2.1 billion** sources have partially calibrated epoch XP spectra on a pseudo-wavelength grid (pp. 12-13).
- **RVS spectroscopy (Sect. 8):** 312M sources processed from 27B CCD spectra, yielding **6.9 billion** FoV-transit epoch spectra (296M sources), **250M** mean spectra and RVs to $G_{\mathrm{RVS}} \sim 16$ (**85M** valid), **7M** `vbroad` (**2.6M** valid at $G_{\mathrm{RVS}}^{\mathrm{ext}} < 11$), **230M** $G_{\mathrm{RVS}}$ (**130M** valid), and **1.4 billion** epoch RVs for 40M sources ($G_{\mathrm{RVS}}^{\mathrm{ext}} \le 14$) (pp. 13-14).

## 4. Astrophysical products, curation, software, and PV highlights (Sects. 9-14)

### 4.1 High-level astrophysical products (Sect. 9)

| Domain | Headline DR4 counts and new features (pp. 15-19) |
|---|---|
| **Non-Single Stars** (9.1) | **33 million** entries: 5.9M two-body orbits (4M astrometric, 1.2M eclipsing, 370k spectroscopic, 260k combined), 3.5M accelerations (80k spectroscopic), 23M resolved pairs (20M common PM), 10M optical pairs, 640k LIA orbits (`rvs_two_body_orbit`), and **150 059** exoplanet-pipeline orbits with astrometric mass function $< 0.5\ M_\odot$. |
| **Solar System Objects** (9.2) | **436 551** SSOs (314 comets, 42 natural satellites, 192 KBOs, 1 957 unidentified), 100 648 reflectance spectra (33 fuzzy classes), 55 510 spin/shape inversions, 87 asteroid masses, 718 candidate asteroid satellites. |
| **Variability** (9.3) | 281M variable + 111M possibly variable; 27M classified into 36 types (46M merged labels in `gaia_source`); 18-D neural-network latent space for 102M sources; 246 380 RR Lyrae, 19 339 Cepheids, 2.4M EBs, 4.4M LPVs, 1 360 microlensing events (192 lens masses: 8 BDs, 17 NSs, 11 BHs). |
| **APs & Extragalactic** (9.4-9.5) | 1B stellar APs, 21 chemical species (8 new), epoch APs for UCDs/Cepheids/RR Lyrae; **5 370 820** QSO candidates and **8 120 093** galaxy candidates (3.4M morphologies, 167 880 QSO hosts, 67 new high-confidence lensed QSOs, 27 with time delays). |

![gdr4 p297 nss hist](../../../assets/images/gdr4_p297_nss_hist.png)
*Fig. 9 of DPACP-297, p. 15. $G$-magnitude distributions of DR4 non-single star solutions across resolved pairs, astrometric orbits (`Orbital*`), accelerations, eclipsing binaries, spectroscopic binaries (`SB*`), combined `AstroSpectro*`, and exoplanet-pipeline `OrbitalAlternative` solutions.*

### 4.2 Auxiliary data, software tools, and `gaia_source` curation (Sects. 10-12)
- **Auxiliary data & alerts:** Historical `science_alerts` (with `alerts_mixedin_sourceids`) and `sso_alerts`; BAM, `commanded_scan_law`, `gaia_gap`, GBOT, `onboard_detection_*`; spacecraft/planetary ephemerides and High-Accuracy Time Transformation (HATT, OBMT $\leftrightarrow$ TCB); RVS along-scan LSF; event log; updated GUMS/GOG 21 (`gum_mw`, `gum_galaxy`, `gum_qso`, `gum_sn`, `gaia_source_simulation`) (p. 19).
- **Official software tools:** `GaiaXPy` (XP spectra), `gaiasupdate` (reproducing/refitting AGIS solutions from `epoch_astrometry`), `nsstools` (NSS orbit handling), `Gaia Event Explorer`, parallax-bias Python tool, and ESA Datalabs tutorial notebooks (p. 20).
- **Curation precedence (Sect. 12.2, p. 21):**
  - Astrometry: NSS > SEAPipe/SIF-CF (via SCON) > AGIS.
  - Photometry: VariPipe (Cepheids, RR Lyrae, EBs, LPVs) > PhotPipe > IDU $G^\ast$.
  - Radial velocity: Cepheid/RR Lyrae models > NSS systemic velocities > LIA systemic velocities > single-star RVS.

### 4.3 Performance Verification highlights and DR5 outlook (Sects. 13-14)
- **Exoplanets & compact objects:** ~8 200-8 300 astrometric exoplanet candidates (~2 800 high-confidence, ~5 900 with $M < 20\ M_{\mathrm{J}}$, ~550 virtually confirmed giant planets), ~1 007 transiting candidates (488 new), and **26** dormant black holes (23 new, up to ~37 $M_\odot$) (p. 22).
- **Nearest stars (< 10 pc):** Proxima Centauri tangential velocity measured to **$\pm 33\ \mathrm{cm\ s}^{-1}$** with a tentative $5.2 \pm 3.9\ M_\oplus$ planet signal at $5.8 \pm 2$ yr; candidate signals also in $\epsilon$ Eri, $\tau$ Ceti, G254-29, L 471-42, Ross 318, GJ 357, and G36-4 (p. 23).
- **Galactic & extragalactic:** First purely geometric 3D structure of the LMC from parallaxes; M31/M33 rotation from proper motions; 45 lensed QSO time delays (22 new, 16 better than 5% precision); smooth activity trends across the Jao gap; 300 dynamical-mass pairs from $2\ M_\odot$ to $30\ M_{\mathrm{J}}$ (pp. 22-23).
- **Gaia DR5:** Full 10.5-year mission release, expected **not before the end of 2030**, adding PSF/ELSF models for epoch images (p. 24).

## 5. Using it
Example Python snippet (untested) applying the official DR4 archive-to-release passband offsets (Eq. 2, p. 11) and querying `gaia_source` with `spurious_signal`:

```python
# (untested) Convert DR4 archive magnitudes (v3.4) to official release passbands (v3.5)
def to_v35_passbands(g_arch, bp_arch, rp_arch):
    return g_arch + 0.0036, bp_arch + 0.0060, rp_arch
```

```sql
-- (untested) Select exoplanet-pipeline orbits with scan-angle spurious check
SELECT nss.source_id, nss.period, nss.period_error, nss.a_thiele_innes,
       gs.astrometry_origin, gs.phot_g_mean_mag
FROM gaiadr4.nss_two_body_orbit AS nss
JOIN gaiadr4.gaia_source AS gs ON nss.source_id = gs.source_id
WHERE nss.nss_solution_type = 'OrbitalAlternative'
  AND gs.phot_g_mean_mag < 13.0
LIMIT 50;
```

## 6. Caveats and Known Limitations
- **Inhomogeneous `gaia_source`:** Mixed pipelines; `unreliable_astrometry` can differ from ASA because PhotPipe $G$ vs $G^\ast$ was used in quality checks (p. 21).
- **Underestimated errors:** AGIS formal uncertainties are underestimated by factors of 1.03 to 1.3; SEAPipe secondary errors are also underestimated (p. 8).
- **Missing NSS astrometry in `gaia_source`:** ~3 million NSS rows (`JerkColour`, `OrbitalPoorlyConstrained`, `AstroSpectroSB2`) lack parallax and PM in `gaia_source` (p. 20).
- **NSS processing oversights:** Data before **November 29, 2014** were accidentally excluded from NSS processing; stars brighter than **$G = 5.7$** were initially missed and placed in `*_supp` NSS tables (p. 16).
- **BP/RP bright-end floor:** Photometric secondaries show a 40-50 mmag uncertainty floor at bright $G$; filter on bit 1 of `phot_proc_flag` for primaries (p. 12).
- **Spurious periodic signals:** Always check `spurious_signal` for scan-angle modulation (pp. 5-6).
- **RVS low S/N:** 83% of epoch RVS spectra and 40% of mean RVS spectra have $\mathrm{S/N} < 1$ (p. 13).
- **ESP-ELS and synthetic photometry gaps:** ~77k ESP-ELS sources were excluded by a bug; blue-end synthetic photometry is incomplete (released separately on known-issues pages) (p. 20).
- **No external cross-matches & no epoch-image PSFs:** Bridge to external surveys via `dr3_neighbourhood`; epoch images are bias-calibrated only, with PSF/ELSF models deferred to DR5 (p. 9, p. 20).

## 7. Thesis angle (exoplanets and astrometry)
DPACP-297 is the master roadmap for an astrometric exoplanet thesis:
1. **Entry tables:** Use `gaia_source` for curated properties, `all_source_astrometry` for a homogeneous AGIS baseline, `nss_two_body_orbit` + `*_supp` (for $G < 5.7$ bright hosts), `gaia_exoplanet_candidates` (PV table), and `spurious_signal` to veto scan-angle harmonics.
2. **Custom orbit refitting:** Download `epoch_astrometry` via DataLink and fit with `gaiasupdate` or `nsstools`, using **only AL AF** measurements, discarding SM, and **including the pre-November 29, 2014 epochs** accidentally omitted from the DPAC NSS run (which adds ~4 months of early leverage for long-period planets).
3. **High-precision nearby hosts:** The Proxima Centauri ($\pm 33\ \mathrm{cm\ s}^{-1}$) and 10-pc PV results show that accounting for second-order effects (perspective acceleration, light-travel time, parallax variation) unlocks super-Earth sensitivity around the nearest M dwarfs.

## Points to remember
- DR4 covers 66 months (Jul 2014 to Jan 2020, ref epoch J2017.5), including 6 months of reverse precession; 117 products (96 TAP tables, 21 DataLink).
- 2.793B sources in unfiltered `all_source_astrometry`; 2.0B curated, multi-pipeline sources in `gaia_source`.
- Astrometry gains over DR3: 0.72x parallax error, 0.38x PM error; systematic RMS 7-8 $\mu$as (>1 deg) and 3-4 $\mu$as (small scale); median parallax bias $-46\ \mu$as.
- AGIS produces only 2p or 6p solutions; DIPD adds ~12M close-pair secondaries.
- Convert DR4 archive magnitudes to v3.5 passbands via $+0.0036$ ($G$) and $+0.0060$ ($G_{\mathrm{BP}}$).
- Mean XP spectra (1.8B) switch from Hermite functions to B-splines + covariance; 2.1B epoch XP spectra released.
- NSS delivers 33M entries (5.9M two-body orbits, 3.5M accelerations, 150 059 exoplanet-pipeline orbits), yielding ~8 200-8 300 exoplanet candidates and 26 dormant black holes.
- NSS missed data before Nov 29, 2014 and placed $G < 5.7$ stars in `*_supp` tables.
- Official tools: `GaiaXPy`, `gaiasupdate`, `nsstools`, parallax-bias tool, and ESA Datalabs notebooks.
- Gaia finished science on Jan 15, 2025 (10.5 yr); DR5 is expected not before end of 2030.

## Questions to check yourself
1. Why does `gaia_source` contain 2 billion sources while `all_source_astrometry` contains 2.793 billion, and why is `gaia_source` inhomogeneous?
2. What is the difference between $G$, $G^\ast$, and $G_c$ in Gaia DR4, and how do you convert archive magnitudes to v3.5 passbands?
3. Why did Gaia run six months of reverse precession scanning law inside the DR4 baseline?
4. When refitting an astrometric orbit to `epoch_astrometry`, which coordinates and CCDs should you use or discard, and what early epoch span did DPAC NSS accidentally exclude?
5. Where do you find NSS solutions for bright stars with $G < 5.7$?
6. Why are DR4 mean XP spectra published as B-spline coefficients + covariance rather than `xp_sampled_mean_spectrum`?
7. How do astrometric uncertainties scale from DR3 (34 mo) to DR4 (66 mo) and to DR5 (10.5 yr) for parallaxes, proper motions, and accelerations?
8. What are the three official Python tools highlighted in DPACP-297 for working with XP, epoch astrometry, and NSS?

> [!example]- Answers
> 1. `all_source_astrometry` is the complete, unfiltered working catalogue from AGIS; `gaia_source` filters for good astrometry + photometry and consolidates best parameters across AGIS, NSS, SEAPipe, SIF-CF, VariPipe, LIA, and Apsis, making it inhomogeneous across rows (p. 4, p. 21).
> 2. $G$ is PhotPipe, $G^\ast$ is IDU partially calibrated `raw_g_mean_mag`, and $G_c$ is consolidated `gaia_source` $G$. Add $+0.0036$ to $G_{\mathrm{archive}}$ and $+0.0060$ to $G_{\mathrm{BP,archive}}$; $G_{\mathrm{RP}}$ is unchanged (p. 11).
> 3. To break degeneracies between parallax and across-scan motion (AC-rate-dependent AL centroid biases) (p. 2).
> 4. Use only AL AF measurements (AC is computed from catalogue parameters, SM has negligible weight); DPAC NSS accidentally excluded data before November 29, 2014 (p. 9, p. 16).
> 5. In the supplementary `*_supp` NSS tables (p. 16).
> 6. B-spline coefficients + covariance preserve full spectral information compactly without the strong inter-pixel correlations and storage overhead of sampled tables (`xp_sampled_mean_spectrum` is discontinued) (pp. 12-13).
> 7. $\sigma_\varpi \propto T^{-1/2}$ (~0.72x DR3$\to$DR4, ~0.72x DR4$\to$DR5), $\sigma_\mu \propto T^{-3/2}$ (~0.38x DR3$\to$DR4, ~0.38x DR4$\to$DR5), $\sigma_a \propto T^{-5/2}$ (~5x gain DR4$\to$DR5) (p. 8).
> 8. `GaiaXPy` (XP spectra), `gaiasupdate` (reproducing/refitting AGIS solutions from `epoch_astrometry`), and `nsstools` (NSS data) (p. 20).

## Linked References
- [[Gaia DR4 content in numbers and the multi-pipeline gaia_source curation]]
- [[DPACP-215_Catalogue_Validation]]
- [[DPACP-209_The_Gaia_ESA_Archive]]
- [[01_Introduction_to_Gaia_DR4]]
- [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]
- [[Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4]]
- [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]]
- [[Gaia_DR4_MOC]]
- 2026-12-07 Exoplanets L20 (Prof. Piotto)

---
layout: "default"
title: "DPACP-237 Astrophysical Parameters"
---
# DPACP-237 Astrophysical Parameters

## Metadata
- **Authors:** O. L. Creevey, R. Andrae, N. Baudeau, I. Bellas-Velidis, L. Delchambre, R. Drimmel, M. Fouesneau, Y. Frémat, et al.
- **Title:** Gaia Data Release 4: The astrophysical parameters
- **Journal:** A&A, Gaia DR4 special issue (A&A proofs, manuscript no. output, dated November 15, 2026)
- **Status:** check, received/accepted dates left blank in this version
- **PDF:** DR4-DPACP-237-astrophysical_parameters.pdf

> **Source check (2026-12-02, pass 2).** Read in full: abstract and Sect. 1 to 2 with Table 2 (pp. 1-4), Sect. 3 what is new, Table 3 (pp. 4-7), Sect. 4 description of every table including Table 4 field names (pp. 7-17), Sect. 5 uses, limitations, known issues, tools, data sets, notebooks (pp. 17-19), Sect. 6 golden samples and Sect. 7 conclusion (pp. 19-20), all figure captions. Appendix A decision tree read via caption only. Module detail lives in the documentation chapter [[11_Astrophysical_Parameters_Apsis]]; this note keeps to what the paper says. Thesis remarks are my own context.

## Executive Summary
This is the overview paper of Apsis, the DPAC chain (CU8) that turns BP/RP, RVS, astrometry and photometry into classifications and astrophysical parameters (APs) with 14 modules. DR4 gives about 2 billion source classifications, up to 1 billion stellar atmospheric and evolutionary parameter sets, several hundred million emission-line and activity indicators, chemical abundances for several million stars, and extinction products. The big practical change is the table layout: the DR3 tables `astrophysical_parameters` and `astrophysical_parameters_supp` are replaced by eight content-named source tables (`ap_xp`, `ap_rvs`, `ap_hot`, ...) within 23 CU8 tables, and `gaia_source` now holds a consolidated "best" `teff`, `logg`, `mh` with an `ap_origin` flag. The paper also lists the known issues, the tools and notebooks, and three "golden sample" demonstrations (solar analogues, OB stars and young UCDs, DIB map). Validation is in the companion [[DPACP-245_Astrophysical_Parameters_Validation]].

## 1-2. Apsis modules, input data and models
**Modules** (pp. 2-4), grouped as in the paper:
- *Extragalactic and classification*: DSC (star, galaxy, quasar probabilities), UCA (SOM classification, 1.26 billion sources), OA (SOM of 139 million outliers), QSOC (quasar redshifts), UGC (galaxy redshifts).
- *Stellar*: GSP-Phot (XP + parallax + G), GSP-Spec (RVS; Matisse-Gauguin plus ANN, the ANN giving only the main parameters), FLAME (L, R, $RV_{GR}$, M, age, stage for about 500 and 30 million sources from the two inputs), ESP-CS (activity from RVS, accretion from XP, 3000 to 7000 K), ESP-UCD (Teff 1000 to 3000 K and youth index from RP), ESP-ELS (spectral type for about 334 million and emission-line classes), ESP-HS (7500 < Teff < 50 000 K, with Teff, log g, [M/H], v sin i, $A_G$, $R_0$).
- *Interstellar*: TGE (total extinction from tracers at |Z| > 300 pc) and DIB-Spec (stacked RVS spectra in bins of l, b, distance).

**Input data** (p. 4): mean astrometry with an updated parallax-bias function, mean G, BP, RP photometry, mean BP/RP spectra and mean RVS spectra. Apsis used non-final versions called `passbands_used_in_processing` and `parallax_bias_used_in_processing`; revised versions come with the release (both passband sets are published).

**Models** (p. 4): forward modelling against synthetic spectra passed through the instrument model and dispersion law (Korn et al. 2026), or data-driven training; evolution models PARSEC (GSP-Phot) and BaSTI (FLAME). See [[Isochrones and isochrone fitting]].

![gdr4 p237 apsis workflow](../../../assets/images/gdr4_p237_apsis_workflow.png)
*Fig. 3 of DPACP-237, p. 3. The Apsis chain: which input data (photometry, BP/RP, RVS, astrometry, epoch data) feed which module, and the dependencies. FLAME uses GSP-Phot and GSP-Spec; ESP-HS starts from the ESP-ELS spectral tag; TGE starts from GSP-Phot.*

**Table 2, sizes and limits** (p. 3):

| Module | Object | Input | Model / method | Number (millions) | G limit |
|---|---|---|---|---|---|
| DSC | SE | XP, ϖ, pm, G | MLP / combined classifiers | 1 800 | < 21 |
| UCA | SE | XP | SOM | 1 258 | < 21 |
| OA | O | XP (DSC, UCA) | SOM | 139 | < 21 |
| UGC | E | XP | SVM | 6.4 | < 21.5 |
| QSOC | E | XP (DSC) | templates | 6 | < 21 |
| GSP-Phot | SI | XP, ϖ, G, BP, RP | MARCS/OB/A + PARSEC | 999 | < 20 |
| GSP-Spec | S | RVS | MARCS/A | 36 (abundances 3.3) | < 15.3 |
| ESP-ELS | S | XP (GSP-Phot) | random forest | 0.01 classes; 343 Hα pEW; 334 types | < 18.3 |
| ESP-HS | S | XP, RVS (ESP-ELS) | A/OB | 13 | < 18.3 |
| ESP-CS | S | RVS (GSP-Spec) / XP (GSP-Phot) | MARCS | 2 / 32 | < 18.3 |
| ESP-UCD | S | RP, ϖ, G | Gaussian process | 0.1 (Hα 0.1) | < 21 |
| FLAME | S | ϖ, G + GSP-Phot / GSP-Spec | MARCS/A/BaSTI | 527 / 30 | < 19 / < 15 |
| TGE | I | GSP-Phot | | | < 19 |
| DIB-Spec | I | RVS | spectral comparison | | < 16 |

Two numbers in Table 2 do not match the text: ESP-UCD is 0.1 million in the table but "approximately 1.7 million" in Sect. 4.4.1 (and 1 694 574 in the documentation); ESP-CS is 2 and 32 million in the table, while the documentation gives 4 024 569 (RVS) and 2 947 118 (XP). Check the current archive.

## 3. What is new compared with DR3
### 3.1-3.2 Table structure and numbers
- The 1D APs from the two DR3 tables are now in eight new tables named by content. MSC tables are gone (p. 5).
- More sources thanks to 66 months of data against 34: GSP-Phot about 1 billion (DR3 480 million), GSP-Spec 36 million (DR3 6 million) (p. 5).

**Table 3** (p. 6): new in DR4 are `ap_class`, `ap_class_ir`, `ap_xp`, `ap_xp_supp`, `ap_rvs`, `ap_hot`, `ap_emission`, `ap_chem`, `ap_xp_epoch`, `ap_rvs_epoch`, `uca_neuron_information`, `uca_neuron_xp_spectra`, `gaia_source` (in its consolidated form) and `grav_lens_redshift`. The DIB tables first appeared in the Focused Product Release. TGE maps cover HEALPix 6 to 11, the optimum map up to level 9. Note the paper spells the MCMC table `mcmc_samples_gsp_phot`, the documentation `mcmc_samples_gspphot`: check the archive name.

### 3.3 Contents of gaia_source
(p. 5)
- gaia_source is now "consolidated": even the parallax may come from the non-single-star solution; the single-star astrometry for all sources is in `all_source_astrometry`.
- `teff`, `logg` may come from GSP-Phot, GSP-Spec, ESP-UCD, ESP-CS or ESP-HS. For an RR Lyrae classified by CU7 the CU7 metallicity is used and no Teff or log g is given. `ap_origin` says which table; for a UCD the origin is `ap_xp` and only Teff is filled.
- `ag` and `ebpminrp` come from GSP-Phot, ESP-HS or CU7 (RR Lyrae), given by `extinction_origin`. Decision tree in Fig. A.1.
- DSC probabilities and the GSP-Phot distance remain, as in DR3.

![gdr4 p237 kiel](../../../assets/images/gdr4_p237_kiel.png)
*Fig. 4 of DPACP-237, p. 5. Kiel diagram from the consolidated `teff` and `logg` in `gaia_source`. The sharp rectangular edges are, in my reading, grid limits of the different source modules, not physics.*

### 3.4 New products
(pp. 5-7)

| Module | New in DR4 |
|---|---|
| DSC | six classifiers (three neural networks Allosmod, Specmod, SpecmodSupp; three combinations Combmod, Combmod-α, CombmodSupp); classes star, galaxy, quasar only (DR3 also had binary and white dwarf) |
| GSP-Phot | isochrone [M/H], initial mass, age; extinction in V, J, H, Ks, W1, W2 and E(B−V); absolute magnitudes in G, J, H, Ks, W1, W2 (not V: the isochrones lack $M_V$) |
| FLAME | model log g, Teff, [M/H], L and log posterior; new inference; strong solar-metallicity prior removed |
| ESP-HS | [Fe/H]; $R_0$ and $R_V$ (`rzero`, `rv` in the text) with Gordon et al. (2023) curve |
| ESP-ELS | probability that Hα is in emission |
| ESP-UCD | `youthindex_espucd`; epoch results |
| TGE | up to HEALPix 11 (DR3: 9); extra $A_0$ statistics (mean, mode, median, absolute deviation) |
| DIB-Spec | larger distances, finer angular and distance resolution than FPR |
| UCA | new module, three pre-trained SOMs |
| QSOC | second redshift `redshiftalt`, log-probabilities, absolute magnitude for flat ΛCDM with $H_0$ = 67.66 km/s/Mpc, $\Omega_\Lambda$ = 0.69034 |
| GSP-Spec | 21 species; new: Na, Al, P, Cl, K, Sr, Sm, Hf; reworked flags |

![gdr4 p237 ext coeffs](../../../assets/images/gdr4_p237_ext_coeffs.png)
*Fig. 5 of DPACP-237, p. 5. $A_\lambda/A_0$ against $A_0$ for 100 000 solar-metallicity dwarfs, coloured by Teff/5772 K. $A_G/A_0$ spans about 0.6 to 0.95 depending on Teff and falls with $A_0$; $A_V$ (shown divided by 2) and $A_{K_s}$ are nearly flat. The broad G band is the problem. See [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]].*

> [!math]- Derivation: why the G-band ratio drifts (my step)
> Band extinction is the SED-weighted mean of the curve over the passband, to first order $A_G \approx \int w(\lambda)A(\lambda)\,d\lambda$ with $w = F_\lambda S_G(\lambda)/\int F_\lambda S_G\,d\lambda$. A hot star weights the blue end, where $A(\lambda)$ is larger, so $A_G/A_0$ is higher (top of the band in Fig. 5). As $A_0$ grows the transmitted SED becomes redder, the weight shifts to the red and the ratio falls. Narrow bands (V, Ks) have little room for $w$ to change, so their ratio is almost constant.

$R_0$ in `ap_hot` typically ranges 2.5 to 4.0, higher towards the Galactic centre, between −90° and +30° in longitude (Fig. 6, p. 6). See [[Extinction law and Rv]]. TGE: the smallest level-11 pixel is 2.95 arcmin² (1.72′ × 1.72′) (Fig. 7, p. 7).

### 3.5 Epoch spectra
(p. 7)
- ESP-UCD processed epoch RP spectra for 8796 sources: Teff and Hα EW time series in `ap_xp_epoch` (Fig. 9).
- GSP-Spec processed epoch RVS spectra for over 8000 Cepheids and RR Lyrae: `ap_rvs_epoch` (Fig. 10, a Cepheid with a 4.7 d period, filtered on σ(Teff) < 125 K, σ(log g) < 0.25, `gspspec_logchisq` < −3).

## 4. Description of the products
### 4.1 Field names
Rule: `<base>_<module>[_detail]`, e.g. `classlabel_dsc`, `teff_gspspec`, `distance_gspphot`, `radius_flame`; details such as `upper`, `lower`, `uncertainty`, `calib`, `spec`, `model`, `epoch`, combined as in `teff_flame_model_spec_lower`, `mh_gspspec_lower_calib`, `activityflux_t1_espcs_uncertainty`. Exceptions: single-module group tables and gaia_source (p. 8).

Selected base names from Table 4 (p. 10):

| Field | Meaning | Field | Meaning |
|---|---|---|---|
| `mh` | global metallicity [M/H] | `activityindex` | ΔEW_IRT |
| `feh` | global iron abundance | `activityflux` | $R'_\text{IRT}$ |
| `alphafe` | [α/Fe] (O, Ne, Mg, Si, S, Ar, Ca, Ti) | `massaccrrate`, `accrfillfactor` | $\dot M$, f |
| `fem` | [Fe/M], with [Fe/H] = [Fe/M] + [M/H] | `youthindex` | $p_y$ for UCDs |
| `xfe` | [X/Fe] | `azero` | $A_0$ at 542.9 nm (TGE uses `a0`) |
| `rzeromag` | $R_0$ of the curve | `rvmag` | $R_V$ in Johnson V |
| `evolstage` | evolutionary stage ε | `gravredshift` | $rv_{GR}$ |
| `bc` | $BC_G$ | `contpolyfit` | RVS continuum polynomial |
| `delta_rv` | RV deviation from CU6 | `p0`, `p1`, `p2` | DIB depth, centre, width |

Auxiliary names: `flags`, `logposterior`, `logchisq`, `bestlib`, `processmode`, `logpost_spread`, `loglikelihood`, `mcmcaccept`, `num_tracers_used`, `optimum_hpx_flag`, `libname_gspphot`.

### 4.2 Extragalactic and outlier tables
(pp. 8-11)
- `ap_class`: 18 DSC probability fields `classprob_dsc_<classifier>_<class>` plus `classlabel_joint`; `flags_dsc` marks outliers. Combmod favours completeness, Combmod-α purity. Gaia+IR results in `ap_class_ir`; training set in `training_sources_dsc`.
- UCA: `som_uca_id`, `neuron_uca_id`, `neuron_uca_dist`, `classlabel_uca` (e.g. `GAL_Z01_02`, `QSO_Z25_35`, `STAR_G_LATE`, `STAR_M_EARLY`; "OUTLIER" if not classified), `flags_uca`. OA: `neuron_oa_id`, `neuron_oa_dist`, `classlabel_oa`, `flags_oa`, `neuron_oa_dist_percentile_rank`.
- QSOC: `redshift_qsoc` for 0 < z < 6.3891, `redshiftalt_qsoc`, log-probabilities, `zscore_qsoc`, `ccfratio_qsoc`, `flags_qsoc`, `gmag_qsoc`. 76.7% have |Δz| < 0.1 against Milliquas (91.3% at G < 20). Failure modes: template line mismatches, constant predictions at z ≈ 0.5 and 1, false predictions at 1 ≲ z ≲ 2 for G > 20.7.
- UGC: `redshift_ugc` up to 0.6 for 6.4 million candidates, with `redshift_ugc_lower`/`_upper` as a **95%** prediction interval (other modules use 68%). Distribution peaks at 0.18; above ≃ 0.35 artefacts from non-galaxies and extinction.
- `grav_lens_redshift`: unfiltered, non-validated redshifts for lens candidates from GravLens. Use with caution.

Fig. 12 counts (highest-probability class, G < 20.5, |sin b| > 0.2, `phot_[bp;rp]_n_obs` ≥ 10): Combmod-Supp 1 425 021 quasars and 972 969 galaxies; Combmod-α 1 215 830 and 502 209; Combmod 1 238 073 and 469 429 (p. 11). More in [[12_Integrated_Extragalactic_Tables]].

### 4.3 Interstellar medium
- TGE (p. 12): per `healpix_id` and `healpix_level` (6 to 11) the statistics of GSP-Phot $A_0$ (`a0_uncertainty`, `a0_mean`, `a0_mode`), `num_tracers_used`, `status`, `optimum_hpx_flag` (levels 6 to 9: smallest pixel with at least four tracers). `total_galactic_extinction_map_opt` is a level-9 map at variable resolution. See [[Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers]].
- DIBs (pp. 12-13): `interstellar_medium_spectra` holds `lambda`, `flux`, `flux_uncertainty` per voxel (healpix, $l_c$, $b_c$, $d_c$); `interstellar_medium_params` holds `ew8621`, `ew8648` (fitted), `ew8621int`, `ew8648int` (integrated), depths `p08621`, `p08648`, centres `p18621`, `p18648`, widths `p28621` (Gaussian) and `p28648` (Lorentzian), continuum `dibcont_a0`, `dibcont_a1`. A Ca II residual region is masked in the fit (Fig. 17). See [[Diffuse interstellar bands and polycyclic aromatic hydrocarbons]].

### 4.4 Stellar parameters
**`ap_xp`, `ap_xp_supp`, `ap_xp_epoch`, `mcmc_samples_gsp_phot`** (pp. 13-14)
- `ap_xp` has entries for 1 billion objects from ESP-UCD, ESP-ELS, GSP-Phot and FLAME.
- GSP-Phot quality indicators: `loglikelihood_gspphot`, `logposterior_gspphot`, `logpost_spread_gspphot`, `mcmcaccept_gspphot`. Per-library (MARCS, A, OB) results in `ap_xp_supp`; best library in `libname_gspphot`; the best-library values and MCMC samples are the ones passed to FLAME, ESP-HS, ESP-ELS, ESP-CS. 100 thinned samples as datalink. GSP-Phot with special priors was also run on LMC, SMC, M31 and M33 members (`gaiadr4.m31_m33_members`, `gaiadr4.lmc_smc_members`).
- FLAME in `ap_xp`: `lum_flame`, `radius_flame`, `gravredshift_flame`, `bc_flame`; model-dependent `mass_flame`, `age_flame`, `evolstage_flame`; model values `lum_flame_model` etc.; `logposterior_flame`, `flags_flame`. G < 19 only.
- `radius_gspphot` and `radius_flame` are independent: the first comes from the XP flux scale and the distance (like an angular diameter), the second from Stefan-Boltzmann. GSP-Phot and FLAME masses and ages are also independent (p. 14). See [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]].

> [!math]- Derivation: two independent radii (my steps)
> GSP-Phot: the model XP spectrum is scaled by $a = (R/d)^2$, so the fit returns the angular radius $R/d$. With $d$ constrained by the parallax term, $R_\text{GSP-Phot} = d\sqrt{a}$.
> FLAME: $L = 10^{0.4(4.74 - M_G - BC_G)}L_\odot$, then $R_\text{FLAME} = \sqrt{L/(4\pi\sigma T_\text{eff}^4)}$.
> Both use the same Teff, but one uses the spectral flux scale and the other the G magnitude with a bolometric correction. Agreement tests the flux calibration and BC; disagreement points to a bad distance, wrong extinction, or an unresolved companion adding flux.

![gdr4 p237 hrd flame flags](../../../assets/images/gdr4_p237_hrd_flame_flags.png)
*Fig. 18 of DPACP-237, p. 14. HR diagram of `lum_flame` against `teff_gspphot` for 1 000 000 random `ap_xp` sources (grey), with the subset `flags_flame LIKE '0___'` in colour. That filter only concerns input data quality (flag A), yet it removes most of the scatter and leaves a clean main sequence, subgiant branch and red clump.*

- ESP-ELS in `ap_xp`, G < 18.3: `spectraltype_espels` (UCD, M, K, G, F, A, B, O, AGBC, WD) with quality and process-mode fields; `ew_espels_halpha`, `ew_espels_halpha_uncertainty`, `ew_espels_halpha_probability`, `ew_espels_halpha_model`. Subtracting the model from the measured pEW gives the Hα excess and corrects the molecular-band bias below 5000 K.
- ESP-UCD in `ap_xp`: UCDs defined as 1000 K < Teff < 2700 K; about 1.7 million sources with `teff_espucd`, `teff_espucd_uncertainty`, `youthindex_espucd`, `flags_espucd` (0 best to 3; class 3 highly contaminated, included only for completeness). 8796 UCDs with epoch `teff`, `teff_uncertainty`, `ew_halpha`, `ew_halpha_uncertainty` in `ap_xp_epoch`.

![gdr4 p237 ucd teff](../../../assets/images/gdr4_p237_ucd_teff.png)
*Fig. 19 of DPACP-237, p. 14. Histogram of `teff_espucd` by quality class (log scale), with the UCDs in the parallax-$G$ plane in the inset. Most UCDs are 2500 to 3000 K; only a few tens are below 1500 K.*

**`ap_rvs` and `ap_rvs_epoch`** (pp. 14-15)
- GSP-Spec Teff, log g, [M/H], [α/Fe] for 36 million sources with G < 15.3, raw and calibrated (`teff_gspspec`, `alphafe_gspspec_calib`, `logg_gspspec_lower_calib`), and ANN versions (`teff_gspspec_ann`, `mh_gspspec_ann_lower`). Flags for both algorithms. Continuum renormalisation coefficients `contpolyfit0_gspspec`, `contpolyfit1_gspspec`, ...
- HQ in Fig. 20 means the first 8 characters of the GSP-Spec flags are 0. Discontinuities in the calibrated Kiel diagram come from changes of calibration regime.
- Epoch means in `ap_rvs`: `teff_gspspec_epoch_mean`, `logg_gspspec_epoch_std`, `mh_gspspec_epoch_ntransits`, `rv_gspspec_epoch_mean`, `rv_gspspec_epoch_std`; fit quality `logchisq_gspspec`.
- FLAME from calibrated GSP-Spec for 30 million sources, same names with `_spec`. It used a non-final calibration, so a few sources may be incoherent. Compare `logg_flame_model_spec` with `logg_gspspec_calib` as a quality check. See [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]] and [[DPACP-265_GSP-Spec]].

**`ap_hot`** (p. 15): ESP-HS on O, B, A tags: `teff_esphs`, `logg_esphs`, `feh_esphs`, `vsini_esphs`, `ag_esphs`, `azero_esphs`, `av_esphs`, `ebpminrp_esphs`, `ebminv_esphs`, `rzeromag_esphs`, `rvmag_esphs`, `processmode_esphs`, `flags_esphs` (best: 0 or 1).

**`ap_emission`** (pp. 15-16)
- ESP-ELS class probabilities (`classprob_espels_wcstar`, `classprob_espels_bestar`, `classprob_espels_pne`, ...) and `classlabel_espels` among beStar, HerbigStar, PlanetaryNebula, RedDwarfEmStar (dMe), TTauri, wC, wN, with a quality flag. Fig. 21 shows example spectra agreeing with SIMBAD. See [[DPACP-239_Emission-Line_Stars]].
- ESP-CS Ca II IRT activity: `activityflux` (excess flux over a radiative-equilibrium photosphere) and `activityindex` (excess EW in the cores), for each of three lines and three AP sets (GSP-Phot, GSP-Spec, ESP-CS), so 9 estimates each (e.g. `activityflux_t1_spec`, `activityindex_t3_espcs`), plus one global value. See [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]].
- ESP-CS T Tauri parameters: `teff_espcs`, `logg_espcs`, `feh_espcs`, `massaccrrate_espcs`, `accrfillfactor_espcs`, `azero_espcs`. ESP-CS favours completeness, so many non-T Tauri stars have accretion values; use the CTTS probability tool (Fig. 22 shows Orion and Taurus with p > 0.1). See [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]].

**`ap_chem`** (p. 16): abundances with Teff, log g, [M/H], [α/Fe] fixed to the `ap_rvs` values. [X/Fe] for N, Na, Mg, Al, Si, P, S, Cl, K, Ca, Ti, Cr, Ni, Sr, Zr, Ce, Nd, Sm, Hf, plus `fem_gspspec` and `feiim_gspspec`; up to about 3.3 million sources, each with only a subset. Up to nine fields per element, e.g. `sife_gspspec`, `_lower`, `_upper`, `sife_gspspec_calib` with bounds, `sife_gspspec_nlines`, `sife_gspspec_linescatter`, `sife_gspspec_ulim`. Epoch abundance means (e.g. `nfe_gspspec_epoch_mean`) exist for 50 to 200 sources.

**Auxiliary quality fields** (pp. 16-17): flags `flags_gspspec`, `flags_gspspec_ann`, `flags_flame`, `flags_flame_spec`, `flags_dsc`, `flags_oa`, `flags_espels_classlabel`, `flags_espels_spectraltype`, `flags_espels_halpha`, `flags_esphs`, `flags_espucd`, `flags8621`, `flags8648`, `quality_category`, `optimum_hpx_flag`; fit measures `logposterior_gspphot`, `loglikelihood_gspphot`, `mcmcaccept_gspphot`, `logpost_spread_gspphot`, `logchisq_gspspec`, `logchisq_gspspec_ann`, `logposterior_flame`, `logposterior_flame_spec`.

## 5. Uses, limitations and tools
### 5.1 General guidance
(pp. 17-18)
- Apsis does not try to reproduce other surveys (except the GSP-Spec calibration); external surveys qualify biases.
- Bad parameter regions were often removed in post-processing, so gaps in parameter space can be real. Some modules keep odd results; these usually mean the source breaks a model assumption (binary, variable, exotic).
- Check input quality: `rvs_spec_sig_to_noise`, `phot_g_mean_flux_over_error` (in gaia_source or `all_source_photometry`, `all_source_rvs`).
- Variables, multiple systems and white dwarfs give wrong APs: check `phot_variable_type` or `non_single_star` in `all_source_flags`. Check `qso_candidates`, `galaxy_candidates` or `ap_class` when you want stars. Crowded regions are contaminated.

### 5.2 Known issues with the results
(p. 18)
- Unexpectedly high $A_G$ for some nearby stars in GSP-Phot (`ap_xp`); distances seem little affected. These sources have very poor `logposterior_gspphot`. Filter GSP-Phot and FLAME on a value around −15000, or −10000 to be conservative; apply the same filter to FLAME in `ap_rvs`.
- Some high-extinction regions of the second quadrant near the plane have XP metallicities correlated with extinction.
- Below 3000 K the RVS spectra carry little [M/H] and log g information; Teff is reliable.

### 5.3 Known issues in the catalogues
(p. 18)

| Issue | Table | Fix |
|---|---|---|
| time stamps are OBMT in ns, not TCB in days since 2010 | `ap_xp_epoch`, `ap_rvs_epoch` | conversion function on the known-issues page |
| `ew_espucd_halpha` and its uncertainty set to zero | `ap_xp_epoch` | separate data set |
| calibrated abundances kept where raw values were removed | `ap_rvs`, `ap_chem` | require the raw value to exist, or use the flag |
| some ESP-ELS emission sources rejected | `ap_emission` | complementary data set |
| some sources missing from `ap_hot` (bug) | `ap_hot` | complementary table |

### 5.4-5.6 Tools, data sets, notebooks
(pp. 18-19) TGE at (l, b); do-it-yourself optimum extinction map; `dustapprox` for extinction coefficients as a function of APs, $A_0$, $R_0$; bolometric corrections in Gaia passbands (both passband versions); T Tauri (CTTS) probability tool; GUASOM-DR4 for SOMs; GaiaGravLensXPy. Data sets: XP wavelength sampling, XP simulations, grids of stellar fluxes, QSOC redshift correction, training sources (`training_sources_dsc`, `training_sources_uca_oa` in the archive). CU8 Jupyter notebooks on the Gaia cosmos pages and ESA DataLabs.

## 6. Golden samples
**Solar analogues** (p. 19). Same cuts as Gaia Collaboration (2023b), Sect. 7.2, plus the Palicio et al. (2026) HQ sample:
- `phot_g_mean_mag` < 16, `parallax`/`parallax_error` > 20
- |`teff_gspspec_calib` − 5772| < 100, |`logg_gspspec_calib` − 4.44| < 0.25, |`mh_gspspec_calib`| < 0.2
- |`mass_flame_spec` − 1.0| < 0.05, |`radius_flame_spec` − 1.0| < 0.2

Result: 12 832 candidates whose RVS spectra match the solar twin 18 Sco. From GSP-Phot analogues with $A_G$ < 0.001 mag: median $M_G$ = 4.65 ± 0.16 mag, $G_{BP} - G_{RP}$ = 0.799 ± 0.018, $G_{BP} - G$ = 0.310 ± 0.010, $G - G_{RP}$ = 0.489 ± 0.013.

![gdr4 p237 solar analogues](../../../assets/images/gdr4_p237_solar_analogues.png)
*Fig. 23 of DPACP-237, p. 20. Top: median RVS spectrum of 1000 random solar-analogue candidates against 18 Sco. Bottom: difference with 16th to 84th percentile band. Residuals are at the 1 to 2% level except in the Ca II IRT cores, where activity and the masking matter.*

**OB stars and spiral arms** (pp. 19-20): O or B from ESP-HS, within 2500 pc, `flags_esphs` 0 or 1; over-densities at the Reid et al. (2019) arms (Fig. 24, same as doc Fig. 16.79).

**Young UCDs** (p. 20): `youthindex_espucd` > 0.2 picks out known associations in proper motion space. The index uses the RP spectrum only, no kinematics.

![gdr4 p237 youth vpd](../../../assets/images/gdr4_p237_youth_vpd.png)
*Fig. 25 of DPACP-237, p. 20. Proper-motion diagrams for UCDs with youth index ≤ 0.2 (left) and > 0.2 (right). The young set clumps into known moving groups although no kinematic information went into the index. An independent validation of the youth index.*

**DIBs** (p. 20): EW8621 map in the plane reaches further and at higher resolution than the FPR (Fig. 26).

## Using it
All blocks untested; names as printed in the paper.

Solar analogues (Sect. 6.1 cuts, without the HQ flag condition):
```sql
-- untested
SELECT g.source_id, r.teff_gspspec_calib, r.logg_gspspec_calib, r.mh_gspspec_calib,
       r.mass_flame_spec, r.radius_flame_spec
FROM gaiadr4.gaia_source AS g
JOIN gaiadr4.ap_rvs AS r ON r.source_id = g.source_id
WHERE g.phot_g_mean_mag < 16
  AND g.parallax / g.parallax_error > 20
  AND ABS(r.teff_gspspec_calib - 5772) < 100
  AND ABS(r.logg_gspspec_calib - 4.44) < 0.25
  AND ABS(r.mh_gspspec_calib) < 0.2
  AND ABS(r.mass_flame_spec - 1.0) < 0.05
  AND ABS(r.radius_flame_spec - 1.0) < 0.2
```

GSP-Phot and FLAME with the known-issue posterior cut and good input data:
```sql
-- untested
SELECT source_id, teff_gspphot, logg_gspphot, mh_gspphot, ag_gspphot,
       radius_gspphot, radius_flame, mass_flame, flags_flame
FROM gaiadr4.ap_xp
WHERE logposterior_gspphot > -10000
  AND flags_flame LIKE '0___'
```

Abundance only where the raw value exists (known issue 5.3):
```sql
-- untested
SELECT source_id, sife_gspspec_calib, sife_gspspec_nlines
FROM gaiadr4.ap_chem
WHERE sife_gspspec IS NOT NULL AND sife_gspspec_calib IS NOT NULL
```

## Thesis angle
- **Where host parameters live.** Bright hosts (G < 15.3): `ap_rvs` with `_calib` values and `flags_gspspec`, FLAME `_spec` masses. Fainter hosts: `ap_xp` (GSP-Phot + FLAME). M and L dwarfs: `teff_espucd`. Activity: `ap_emission`. Start from `gaia_source.ap_origin` to see what Gaia judged best, then go to the source table for errors and flags. See [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]].
- **Apply the known-issue filters.** `logposterior_gspphot` > −10000 for GSP-Phot and FLAME, and for calibrated abundances require the raw value. Nearby stars are exactly where the high-$A_G$ issue appears, and nearby stars are where astrometric planets are found.
- **Binaries.** The paper says multiple systems give wrong APs and points to `non_single_star` in `all_source_flags`. For a host with an orbital solution, the APs may be biased by the companion's light. Compare `radius_gspphot` with `radius_flame` as a quick consistency test. See [[Unresolved binary flux contamination and Gaia RUWE]].
- **Open:** how often the two radii disagree for known planet hosts with stellar companions, and whether that flags hidden binaries.

## Points to remember
- 14 Apsis modules, 23 CU8 tables, eight new content-named source tables replacing the two DR3 AP tables.
- `gaia_source` `teff`, `logg`, `mh` can come from five modules (or CU7 for RR Lyrae [M/H]); read `ap_origin` and `extinction_origin`.
- GSP-Phot: about 1 billion sources (DR3 480 million); GSP-Spec 36 million (DR3 6 million); FLAME 527 and 30 million.
- Field names: base + module + detail. ANN results carry `ann`, FLAME-on-RVS results carry `spec`.
- UGC intervals are 95%, everything else 68%.
- Known issue: high $A_G$ for nearby stars; cut `logposterior_gspphot` around −15000 (−10000 conservative).
- Epoch tables have OBMT time stamps in ns, not TCB.
- Calibrated abundances can exist without raw ones; require the raw value.
- `radius_gspphot` and `radius_flame` are independent measurements.
- ESP-CS accretion rates need the CTTS probability tool.
- Solar-analogue recipe: 12 832 candidates; the Sun has $M_G$ = 4.65 and BP−RP = 0.799 from GSP-Phot analogues.

## Questions to check yourself
1. Which DR3 tables were split, and into which DR4 tables?
2. What does `ap_origin` tell you about `teff` in `gaia_source`, and what happens for an RR Lyrae?
3. Which module gives parameters for Teff > 7500 K stars, in which table, and which flag values are best?
4. What filter is recommended for GSP-Phot and FLAME results and why?
5. Why is the timestamp in `ap_xp_epoch` a trap?
6. Which columns and cuts select solar analogues?
7. Why are `radius_gspphot` and `radius_flame` independent?
8. Why does $A_G/A_0$ depend on Teff while $A_{K_s}/A_0$ barely does?
9. What confidence level do UGC redshift intervals use?
10. Name two inconsistencies between Table 2 and the text or documentation.

> [!example]- Answers
> 1. `astrophysical_parameters` and `astrophysical_parameters_supp` became `ap_class`, `ap_class_ir`, `ap_xp`, `ap_xp_supp`, `ap_rvs`, `ap_hot`, `ap_emission`, `ap_chem` (pp. 4-6).
> 2. The table the value was copied from. For a CU7 RR Lyrae, [M/H] comes from CU7 and no Teff or log g is given (p. 5).
> 3. ESP-HS in `ap_hot`; `flags_esphs` 0 or 1 (p. 15).
> 4. `logposterior_gspphot` around −15000 or −10000, because some nearby stars have spurious high $A_G$ with poor convergence (p. 18).
> 5. It is OBMT in nanoseconds instead of TCB in days (p. 18).
> 6. G < 16, ϖ/σ > 20, calibrated GSP-Spec Teff, log g, [M/H] near solar, `mass_flame_spec` and `radius_flame_spec` near 1, HQ sample (p. 19).
> 7. One comes from the XP flux scale and distance, the other from L and Teff via Stefan-Boltzmann (pp. 13-14).
> 8. G is broad, so the SED weighting over the band changes with Teff and with reddening; Ks is narrow and far in the red (Fig. 5, p. 5).
> 9. 95% prediction intervals (p. 10).
> 10. ESP-UCD 0.1 million in Table 2 vs about 1.7 million in the text; ESP-CS 2 and 32 million vs 4.0 and 2.9 million in the documentation (p. 3, p. 14).

## Linked References
- [[11_Astrophysical_Parameters_Apsis]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[FLAME masses, radii and ages in Gaia DR4 and their validation]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]]
- [[DPACP-245_Astrophysical_Parameters_Validation]], [[DPACP-238_Masses_and_Ages_FLAME]], [[DPACP-265_GSP-Spec]], [[DPACP-239_Emission-Line_Stars]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "Gaia_DR4_MOC"
---
# Gaia Data Release 4 - Map of Content

Thesis preparation track for Master in Astrophysics and Cosmology, Year 2, University of Padua.  
Primary sources: official ESA/DPAC Gaia DR4 documentation, release 1.0 (2775 pages, stored in `02_Literature/Book/GAIA DR4/`) and the 48 DR4 release and Performance Verification papers (stored in `02_Literature/Papers/18_Gaia_DR4/pdf/`).  
Study set (Pass 2 complete, 2026-12-03): 15 chapter notes and 48 paper notes (2.45 MB total, 514 verified figures, worked derivations, untested ADQL/Python recipes, and folded recall Q&A in every note), plus 150 linked zettels.  

> [!important] Thesis Starting Path (Exoplanets and Astrometry)
> Read in this order before touching archive queries or choosing a thesis topic:
> 1. **Release overview**: [[01_Introduction_to_Gaia_DR4]] and [[DPACP-297_Content_and_Properties]].
> 2. **Core astrometry and epoch data**: [[03_Astrometric_Processing_AGIS]] and [[15_Datamodel_Key_Tables]].
> 3. **Non-single stars and exoplanet pipelines**: [[07_Non-Single_Stars]], [[DPACP-292_The_Exoplanet_Candidate_Catalogue]], [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]], [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]], and [[DPACP-216_Astrometric_Binaries]].
> 4. **Host star parameters and caveats**: [[11_Astrophysical_Parameters_Apsis]], [[DPACP-238_Masses_and_Ages_FLAME]], [[DPACP-215_Catalogue_Validation]], and [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]].

> [!warning] Critical Query Traps and Caveats (Pass 2 Synthesis)
> - **Union `_supp` NSS tables**: Bright-star ($G \lesssim 6$) and gate-affected astrometric solutions were fixed in `nss_*_supp` tables, which supersede the main `nss_*` tables ([[Gaia DR4 NSS supplementary tables (_supp) and why bright-star queries must union them]]).
> - **Null `ruwe` and null parallaxes in `gaia_source`**: `ruwe` is NULL for NSS-sourced rows in `gaia_source` (use `astrometric_gof_al` or check `astrometry_origin`), and some NSS sources lack a `gaia_source` parallax ([[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]).
> - **Underestimated astrometric errors**: Formal AGIS single-star uncertainties are underestimated by 1.05x to 1.3x for single stars and up to 4x on unresolved binaries and resolved pairs ([[AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs]]).
> - **Twin-binary and close-pair false positives**: Quasi-equal-mass twins mimic small $a_0$ planets (filter via `exoplanet_candidate_hrd_proba`, `P_dark`, and [[Coeval sequence test for young pre-main-sequence astrometric planet candidates in Gaia DR4]]); close ecliptic pairs can produce [[Mirrored parallaxes in Gaia DR4, equal-and-opposite spurious parallaxes in close ecliptic binaries]].
> - **RVS invalid majority**: Most rows in `all_source_rvs` are invalid; always filter on validity flags (`rv_invalid_reason`) and check `rv_renormalised_gof` ([[rv_renormalised_gof is a Wilson-Hilferty normal score of the radial velocity unit weight error]]).
> - **Angle and coordinate units**: Check table units carefully (e.g., radians vs degrees across NSS Campbell elements and epoch astrometry local plane coordinates). See [[15_Datamodel_Key_Tables]].

---

## Release Overview and Thematic Pillars

Gaia Data Release 4 covers 66 months of nominal mission observations (July 2014 to January 2020), delivering 2.00 billion curated sources in `gaia_source` (out of 2.79 billion working sources) and releasing per-transit epoch data across astrometry, photometry, XP spectra, and RVS spectra for the first time.

### Pillar 1. Astrometry, Scanning Law, and Reference Frame
Along-scan 1D transit time measurements, AGIS block-iterative least squares, 6-parameter and 2-parameter astrometric solutions, basic angle variations (BAM and AVU-BAM), Gaia-CRF4 quasar spin and Solar System acceleration glide, formal uncertainty inflation, parallax zero point, and per-transit local plane coordinates in `epoch_astrometry`.

### Pillar 2. Non-Single Stars, Exoplanets, and Compact Companions
Unresolved astrometric binaries (`Orbital`, `OrbitalPoorlyConstrained`, `JerkColour`), the 200 pc exoplanet pipeline (`OrbitalAlternative*`), spectroscopic binaries (`SB1`, `SB2`, `AstroSpectroSB1`), eclipsing binaries, variability-induced movers, resolved pairs, hierarchical triples, dormant black hole binaries, transiting planets (`vari_planetary_transit`), and the `gaia_exoplanet_candidates` and `nss_*_supp` tables.

### Pillar 3. Photometry, Spectroscopy, and Astrophysical Parameters
Internal and external G/BP/RP calibration, continuous XP basis spectra and `GaiaXPy` synthetic photometry, RVS epoch spectra and radial velocities, Apsis 14-module stellar parameter inference (GSP-Phot, GSP-Spec, FLAME masses/radii/ages, DSC, TGE), emission-line and magnetic activity indicators, and crowded-field / bright-star / diffuse-light imaging.

### Pillar 4. Variability, Solar System, Extragalactic, and Archive Operations
General variability detection across 2 billion sources, 48-class XGBoost supervised classification, multimodal VaDE unsupervised embeddings, pulsating standard candles (Cepheids, RR Lyrae, LPVs), variable AGN and lensed quasar time delays, Solar System orbits/shapes/taxonomy, integrated extragalactic tables, cross-pipeline validation, and TAP/ADQL, DataLink, and VOParquet archive access.

---

## Documentation Chapter Notes (`02_Literature/Lectures/Gaia_DR4/`)

1. [[01_Introduction_to_Gaia_DR4]]
   Mission overview, 66-month baseline, scanning law, what is new vs DR3, content summary, `source_id` changes, `dr3_neighbourhood`, and known catalogue limitations. Source: doc pp. 91 to 164.
2. [[02_Simulated_Data_and_Pre-processing]]
   GOG/GASS simulations, IDT/IDU pre-processing, 1D window readout, image parameter determination (LSF/PSF), cross-match, and basic angle monitoring. Source: doc pp. 166 to 298.
3. [[03_Astrometric_Processing_AGIS]]
   AGIS sphere reconstruction (S/A/C/G blocks), 6p and 2p solutions, 10-parameter acceleration/jerk models, Gaia-CRF4, parallax zero point, uncertainty inflation, DR4 `ruwe`, and `epoch_astrometry` local plane coordinates. Source: doc pp. 299 to 394.
4. [[04_Photometric_Processing_G_BP_RP]]
   Internal LS1/LS2/SS calibration, v3.5 passbands and archive magnitude offsets, mean flux accumulation, BP/RP XP basis spectra, epoch photometry, and epoch XP calibration limits. Source: doc pp. 395 to 461.
5. [[05_Spectroscopic_Processing_RVS]]
   RVS cross-correlation pipeline (STA and MTA), `grvs_mag`, `vbroad`, `all_source_rvs`, epoch radial velocities in `rvs_epoch_parameters_single`, and Line Integral Analysis. Source: doc pp. 462 to 536.
6. [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
   SEAPipe source environment analysis, diffuse light imaging, SIF Sky Mapper crowded-field 2D PSF catalogue (9 dense regions), and very bright star VO sync mosaics (`bright_source_astrometry`). Source: doc pp. 537 to 580.
7. [[07_Non-Single_Stars]]
   Core thesis chapter: all NSS pipelines (astrometric orbits, `JerkColour` accelerations, `OrbitalAlternative` exoplanet pipeline, `AstroSpectroSB1`, SB1/SB2, eclipsing binaries, VIMs, resolved pairs), Thiele-Innes to Campbell conversion, BIC selection, scan-angle tests, `nss_masses`, and the epoch-flag bug (`nss_*_supp`). Source: doc pp. 582 to 750.
8. [[08_Solar_System_Objects]]
   SSO 1D astrometry and random/systematic covariance, Gaia-only asteroid orbits in TCB, genetic-algorithm spin/shape inversion, and 33-class reflectance spectrum taxonomy. Source: doc pp. 751 to 881.
9. [[09_Extragalactic_Surface_Brightness_and_Quasar_Environment]]
   Galaxy and quasar-host Radon-transform surface brightness modelling from 1D windows and GravLens DBSCAN + BP/RP search for multiply imaged quasars. Source: doc pp. 882 to 904.
10. [[10_Variability_Processing]]
    CU7 variability pipeline across 2 billion sources (281.1M `VARIABLE`), supervised/unsupervised classification, 13 SOS modules including SparseBLS planetary transits (`vari_planetary_transit`, 1007 rows) and astrometric microlensing, plus `spurious_signal` scan-angle diagnostics. Source: doc pp. 905 to 1060.
11. [[11_Astrophysical_Parameters_Apsis]]
    All 14 CU8 Apsis modules (GSP-Phot, GSP-Spec, FLAME, DSC, ESP-*, MSC, OA, TGE), consolidated `ap_origin` in `gaia_source`, monochromatic vs band extinction, and selecting host-star masses for exoplanet work. Source: doc pp. 1061 to 1292.
12. [[12_Integrated_Extragalactic_Tables]]
    Completeness-driven `qso_candidates` (5.37M) and `galaxy_candidates` (8.12M) tables, stellar contamination analysis, and official ADQL recipes for purer samples (54% QSO, 86% galaxy). Source: doc pp. 1293 to 1333.
13. [[13_Catalogue_Consolidation_Validation_and_Crossmatch]]
    Multi-pipeline `gaia_source` consolidation (`astrometry_origin`, `astrometric_params`), statistical and external validation, GOG comparisons, `dr3_neighbourhood`, and linking DR4 to external surveys via DR3 best-neighbour tables. Source: doc pp. 1334 to 1626.
14. [[14_Gaia_ESA_Archive_and_Performance_Verification]]
    Archive access via TAP/ADQL, DataLink (21 epoch products), and VOParquet CDN bulk download (plus SFTP for the 6 largest epoch products), alongside the 14 Performance Verification papers and their 19 convenience tables. Source: doc pp. 1627 to 1643.
15. [[15_Datamodel_Key_Tables]]
    Complete directory of all 19 DR4 table groups plus exact column-level schemas and caveats for `gaia_source`, `epoch_astrometry`, `nss_two_body_orbit`, `nss_acceleration_astro`, `nss_multiple_orbits`, `nss_masses`, all `nss_*_supp` tables, `gaia_exoplanet_candidates`, `vari_planetary_transit`, and `dr3_neighbourhood`. Source: doc pp. 1644 to 2729.

---

## Gaia DR4 Papers (`02_Literature/Papers/18_Gaia_DR4/`)

### Exoplanets, Binaries, and Compact Companions (9 papers, Thesis Core)
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]] - Flagship DR4 exoplanet candidate catalogue (`gaia_exoplanet_candidates`: 8 230 astrometric, 60 RV, 1 007 transit entries, 8 new confirmed planets `Gaia-7 b` to `Gaia-14 b`, and preliminary 100 pc cold-Jupiter occurrence rate).
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]] - Technical description of the 200 pc astrometric exoplanet pipeline (`OrbitalAlternative*`, 150 830 orbits including triples, `kepmodel` BIC selection, scan-angle filters, and $\Delta\chi^2 > 100$ effective threshold).
- [[DPACP-248_Brown_Dwarfs_and_Giant_Planets]] - Metallicity-conditioned CMD dark/twin classifier, 1 800-companion gold sample mapping the brown dwarf desert ($20.2\,M_{\rm J}$ minimum, $23.1 \pm 1.2\,M_{\rm J}$ host-metallicity step), ZLK mutual-inclination peaks in 730 triples, and PDS 70 e.
- [[DPACP-216_Astrometric_Binaries]] - Main unresolved astrometric binary pipeline (>3.68M orbits, 3.36M `JerkColour` accelerations, 118.5M-source distance/magnitude input list, scan-angle filtering, and 8.6M DR5 orbit forecast).
- [[DPACP-225_Dormant_Black_Hole_Binaries]] - Selection and vetting of 26 solid dormant BH binaries (23 new, including $37.4\,M_\odot$ BH15, 200 pc WD+BH BH21, and 1.88 d SB1 BH4), expanding known dormant BHs tenfold.
- [[DPACP-256_Transiting_Planets]] - Two-stage XGBoost + three-band `SparseBLS` transit search (`vari_planetary_transit`: 1 007 sources, 362 vetted new candidates, 155 with TESS dips) and empirical recovery limits.
- [[DPACP-270_Single-Lined_Spectroscopic_Binaries_and_Multiple_Systems]] - DR4 RVS single-lined spectroscopic pipeline (350 915 `SB1`, 77 586 `TrendSB1`, 263 193 `AstroSpectroSB1`, 1 028 `SB1SB1` triples) with first-harmonic periodogram and jackknife `bootstrap_probability`.
- [[DPACP-299_Astrometry_of_Resolved_Pairs]] - First joint astrometric fit of resolved pairs ($< 4''$: 22.8M physical pairs, 10.5M optical pairs in `nss_resolved_pair`) and 945 523 `DA`/`DJ` hierarchical triple candidates.
- [[DPACP-226_High-Accuracy_Dynamics]] - Dedicated 3D individual-CCD astrometry of 359 stars within 10 pc (19 single-star exoplanet candidates including Proxima Cen, $\epsilon$ Eri b, GJ 832 b), demonstrating light-travel-time false positives on Barnard's Star.

### Release Overview, Validation, Archive, and Technical Pipelines (11 papers)
- [[DPACP-297_Content_and_Properties]] - Master overview of Gaia DR4's 66-month baseline, 2.79B working / 2.00B curated multi-pipeline `gaia_source` catalogue, 117 data products, and PV highlights.
- [[DPACP-215_Catalogue_Validation]] - Independent transversal validation across 122 tables exposing astrometric error underestimation (up to 4x in binaries), SIF-CF 1-2 mas biases, close-pair swaps, and AP/variability column bugs.
- [[DPACP-209_The_Gaia_ESA_Archive]] - Guide to the 426 TB Gaia ESA Archive, authenticated quotas, DataLink (`source_id`/`transit_id`/`image_id`), VOParquet 1 788-tile bulk download, 34 TB golden sample, ESA Datalabs, and `Icepeek`.
- [[DPACP-290_Monitoring_the_Basic_Angle]] - First public release of raw BAM interferograms (`gaiadr4.bam_observation`), BAM vs ODAS 10.5-year comparison, and 2025 EOO proof linking the 2-3 mas 6-hour BAV to Launcher-Interface Ring thermal gradients.
- [[AVU-BAM_Basic_Angle_Monitoring_66_months]] - Double-blind Torino verification of 66 months of BAM data confirming 4-harmonic BAV structure, solar-irradiance modulation, the Rev 2330-3020 FOV2 window mis-centring, and full spacecraft event tables.
- [[DPACP-309_Global_Patterns_in_the_Quasar_Proper_Motions]] - VSH analysis of 1.68M bright Gaia-CRF4 quasars detecting Solar System acceleration at 40 sigma ($5.83 \pm 0.14\ \mu\mathrm{as\ yr}^{-1}$), testing cosmological proper motion, and setting nHz gravitational-wave upper limits.
- [[DPACP-203_XMC_M3X]] - Performance Verification of Local Group kinematics from the Magellanic Clouds (LMC/SMC) to M31 and M33, publishing `lmc_smc_members` and `m31_m33_members`, LMC warp, SMC expansion, and M31/M33 rotation.
- [[DPACP-204_Crowded_Field_Image_Analysis]] - Full-frame SIF Sky Mapper imaging across 9 dense regions delivering 19.7M `crowded_field_source` stars (6.99M new, 3.19M superseding nominal astrometry) up to 3 mag deeper than nominal Gaia.
- [[DPACP-283_Source_Environment_Analysis]] - SEAPipe 2D window stacking around 1.38B sources identifying 106.7M multiple environments and 19.9M new sources, plus injection-recovery curves and the secondary astrometric error bug.
- [[DPACP-284_Diffuse_Light_Imaging]] - PSF-subtracted Drizzle `residual_image` stacks around ~7M bright ($G < 13$) isolated stars resolving circumstellar discs (373 candidates) and nearly-resolved long-period visual binaries missed by NSS.
- [[DPACP-154_Deblending_RVS_Spectra]] - SVD deblending of overlapping 1D RVS slitless spectra, quantifying $\ge \sqrt{2}$ noise amplification, net combined $V_R$ precision gains, crowded-field telemetry bottlenecks, and DR4 per-transit flags.

### Stellar Parameters, RVS, BP/RP, and Galactic Structure (16 papers)
- [[DPACP-211_Bottom_of_the_Main_Sequence]] - DR4 `gbms` catalogue of M dwarfs and ultracool dwarfs, Jao gap structure, and magnetic activity trends across the fully convective boundary.
- [[DPACP-212_Star_Clusters]] - Gaia DR4 star cluster census, membership kinematics, and GSP-Spec chemical homogeneity across open and globular clusters.
- [[DPACP-234_Mass-Luminosity_Relation]] - Empirical dynamical mass to absolute $G$ magnitude relation from Gaia DR4 astrometric and spectroscopic binaries.
- [[DPACP-237_Astrophysical_Parameters]] - Overview of the DR4 Apsis astrophysical parameter tables, consolidated `gaia_source` AP columns, and where to retrieve host-star parameters.
- [[DPACP-238_Masses_and_Ages_FLAME]] - FLAME Bayesian (SPInS/BaSTI) luminosities, radii, masses and ages for ~500M XP and ~30M RVS stars, uncertainty inflation, and validation against asteroseismology, StarHorse and low-mass companion hosts.
- [[DPACP-239_Emission-Line_Stars]] - Complementary emission-line star detection via the CU6 RVS CNN (`fraction_emission_lines`) and Apsis ESP-ELS H$\alpha$ (`ew_espels_halpha`, `ap_emission`), plus RVS invalidation rules.
- [[DPACP-240_Epoch_Spectra_and_Radial_Velocities]] - First release of 6.91B RVS epoch spectra and 1.35B epoch RVs (696M valid), accuracy (<50 m/s), precision (<1 km/s at $G_\mathrm{RVS} \le 10$), and `rv_invalid_reason` bit flags.
- [[DPACP-241_RVS_Products]] - Entry-point overview of all DR4 RVS products (84.7M valid source RVs to $G_\mathrm{RVS} \simeq 16$, 130M valid `grvs_mag`, 2.6M valid `vbroad`), archive table map, and purity vs completeness guidance.
- [[DPACP-243_Statistical_Parameters_RV_Vbroad_Grvs]] - 47 regular and robust NCD time-series statistics in `all_source_rvs` and CCF-based transit outlier flags, enabling RV-variability screening down to hot-Jupiter amplitudes (~300 m/s).
- [[DPACP-245_Astrophysical_Parameters_Validation]] - Module-by-module and cross-module scientific validation of all 14 Apsis modules against GBS, GALAH, MWM, Kepler asteroseismology, StarHorse and wide binaries.
- [[DPACP-265_GSP-Spec]] - Purely spectroscopic RVS atmospheric parameters for 35.75M stars, 21 chemical species across 3.27M stars, astrometric/asteroseismic $\log g$ calibrations, and GS/MQ/HQ quality flags.
- [[DPACP-286_Synthetic_Photometry_BP_RP]] - Raw and polynomial-standardised BP/RP synthetic photometry for 1.8B stars via `GaiaXPy`, plus the ~546M-star GSPC-DR4 secondary standard catalogue (`dr4.synthetic_photometry_gspc`).
- [[DPACP-287_External_Calibration_BP_RP]] - Cubic B-spline and diffuse-wing LSF external calibration of DR4 XP spectra, fixing DR3 ringing and bright 580 nm biases, and releasing Tikhonov inverse bases and forward modelling in `GaiaXPy`.
- [[DPACP-291_Symbiotic_Star_Candidates]] - Curated XGBoost `SYST` variability catalogue of 468 symbiotic stars (75 new candidates), showing how synthetic IPHAS H$\alpha$ photometry eliminates pulsating red-giant contaminants.
- [[DPACP-294_Geometry_of_the_LMC]] - First direct 3D trigonometric parallax map of the LMC (6.24M stars, 1 $\mu$as systematic floor, average parallax $21.5 \pm 1.0\,\mu$as), resolving the warped disc and off-centred bar.
- [[DPACP-305_Magnetic_Activity]] - Galactic magnetic-variability census of 18.3M stars (17.0M rotation periods, 3.1M candidate cycles, 89k flaring stars, 53k RV periods), including 2 391 confirmed exoplanet hosts.

### Variability, Pulsating Stars, AGN, and Lensed Quasars (12 papers)
- [[DPACP-244_General_Variability_Detection]] - General variability detection across 2 billion DR4 sources using empirical p-values, `phot_variable_flag`, and scan-angle spurious variability diagnostics.
- [[DPACP-250_Variable_YSOs]] - Dedicated SOS `vari_yso` catalogue (218,341 YSO candidates within ~5 kpc) providing G-band Q/M morphological classes, timescales, amplitudes, and (G - GRP, G) ODR colour-magnitude slopes.
- [[DPACP-254_Long_Period_Variables]] - Third Gaia LPV catalogue (`vari_long_period_variable`, 4.44M candidates) adding multi-periodic photometric (1.21M) and RV (105k) Fourier models, ELL/pulsator/LSP separation, and improved epoch-RP carbon star classification (28,436 C-rich).
- [[DPACP-258_Supervised_Classification_of_Variable_Sources]] - 48 one-versus-rest XGBoost classifiers on 158 features for 278M GVD variables (`vari_classifier_result`, `vari_classifier_feature`), assigning 26M best-class labels and introducing the semi-supervised `OTHER` class and `OvrCv` cross-validation scores.
- [[DPACP-267_Second_Gaia_Catalogue_of_Variable_AGN]] - Second Gaia variable AGN catalogue (`vari_agn`, GLEAN2, 1.97M sources; ~89% complete, ~90% pure) built with DRW structure-function metrics, zero-astrometry cuts, and 20 new ML variability features, including 71,686 new faint candidates.
- [[DPACP-274_RR_Lyrae]] - Refactored SOS Cep&RRL catalogue (`vari_rrlyrae`, 246,380 confirmed RRLs, 18,092 new) adding three-peak period finding, GRVS light curves, aRRd and Blazhko flags, quality/uniformity metrics, photometric `[Fe/H]` and `A(G)`, and 96.8% G-band consolidation into `gaia_source`.
- [[DPACP-275_Cepheids]] - DR4 SOS Cepheid catalogue (`vari_cepheid`, 19,339 entries, > 4,200 Galactic DCEPs) adding NGC 6822, DCEP_2O in the MCs, Galactic $A_G$ from a PC relation, DCEP_F/1O metallicities, and a joint pulsation-Keplerian RV binarity module (73 binaries, 30 new).
- [[DPACP-276_PMS_Oscillators]] - First official `PMSOscillator` run (`vari_pms_oscillator`, 323 archive / 563 validated CDS candidates) identifying intermediate-mass PMS delta Sct, gamma Dor, and hybrid pulsators via three-frequency Fourier fits, XP H-alpha emission, IR excess, and SED modelling (90 novel discoveries).
- [[DPACP-277_Pulsating_Stars]] - DR4 Performance Verification Paper calibrating HADS PL, ABL RRL PW (221k distances), MCMC DCEP PWZ (4,154 distances, $\gamma \approx -0.27$), and LMC-anchored Mira PW (5,992 distances) to validate DR4 parallaxes, map Milky Way structure/kinematics, and release RVS RV templates plus LSST/JWST photometric transformations.
- [[DPACP-298_Neural_Network_Organisation_of_Variables]] - Unsupervised two-stage multimodal VaDE embeddings (`vari_unsupervised`, 101.8M primary variables split into `VADE_BRIGHT` and `VADE_FAINT`) with 18-D latent codes and 2D parametric UMAP projections that separate classes without labels and recover 79% of known TESS/Gaia gamma Doradus stars.
- [[DPACP-304_MACCHININOS]] - Hierarchical four-stage ML funnel (Autoencoder gate, Balanced RF Gatekeeper, TabPFN rare Specialist with rejection fallback, XGBoost Generalist) in disjoint Full/Light branches achieving P = R = 0.94 on rare RRd/aRRd subtypes and > 99.8% contaminant rejection for DR4 RRL validation.
- [[DPACP-221_Time_Delays_in_Lensed_Quasars]] - Gravitational-lensing time delays measured from 66-month Gaia DR4 G-band light curves using spline/data shifting and GPR + DCF cross-correlation, delivering 45 pairs with < 20% error (22 new) and 17 cosmologically useful <= 5% delays (6 new).

---

## Conceptual Zettelkasten Index

### Theory (`03_Zettel/Theory/`)
- [[Acceleration and jerk solutions for long-period astrometric binaries, the JerkColour model and significances s7 and s9]]
- [[Age-velocity relation and kinematic ages of a stellar population]]
- [[AGN variability in Gaia DR4, structure functions, damped random walk metrics and GLEAN2]]
- [[Astrometric and spectroscopic mass functions in Gaia DR4 and how the companion mass follows]]
- [[Astrometric excess noise in Gaia DR4, a rescaled additive misfit in mas]]
- [[Astrometric exoplanet detection and Gaia astrometry]] (updated with Gaia DR4 results)
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Combined astrometric and spectroscopic orbits in Gaia DR4, AstroSpectroSB1 compatibility and acceptance cuts]]
- [[Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function]]
- [[Contact-binary alternative mass-luminosity relation from Roche-lobe geometry]]
- [[DR4 Cepheid and RR Lyrae period-Wesenheit relations and consolidated intensity-averaged photometry]]
- [[Dynamical masses from Gaia DR4 binaries and the empirical mass to absolute G magnitude relation]]
- [[Eclipsing binary model in Gaia DR4 NSS, Roche geometry, fill factors and g_rank]]
- [[Ellipsoidal tidal distortion and relativistic beaming in short-period compact binaries]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[Gaia DR4 acceleration solutions, a 10-parameter model with orthogonalised acceleration and jerk terms]]
- [[Gaia DR4 asteroid astrometric error model, random and systematic covariance per transit]]
- [[Gaia DR4 astrometric orbital solutions, significance a0 over sigma a0 and Orbital versus OrbitalPoorlyConstrained]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]] (updated with Gaia DR4 results)
- [[Gaia morphology of galaxies and quasar hosts from one-dimensional windows via a Radon-transform forward model]]
- [[High-accuracy nearby-star astrometry and light-travel-time false positives in Gaia DR4]]
- [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]]
- [[Line Integral Analysis, systemic velocity and semi-amplitude from Gaia RVS CCFs with a known astrometric orbit]]
- [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]]
- [[Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4]]
- [[Photocentre orbit semi-major axis a0 depends on mass fraction minus flux fraction, and why stellar twins mimic planets]]
- [[Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback]]
- [[Solar System acceleration glide, cosmological proper motion, and GW bounds in Gaia-CRF4]]
- [[Spectroscopic binary models in Gaia DR4, SB1, SB2, trends and composite solutions]]
- [[Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration]]
- [[The brown dwarf desert and host metallicity transition at 23 Jupiter masses in Gaia DR4]]
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[Thiele-Innes constants and Campbell elements, the conversion and why Gaia DR4 publishes Campbell elements]]
- [[Time-delay cosmography with Gaia DR4 lensed quasar light curves, spline shifting and GPR cross-correlation]]
- [[Variability-induced movers, photocentre motion from a variable component of an unresolved binary]]

### Observations and Catalogue Products (`03_Zettel/Observations/`)
- [[AGIS single-star uncertainty underestimation on Gaia DR4 non-single stars and resolved pairs]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[Basic Angle variations in Gaia, BAM vs ODAS vs AVU-BAM, and the LIR thermal origin]]
- [[Coeval sequence test for young pre-main-sequence astrometric planet candidates in Gaia DR4]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Cross-pipeline validation caveats in Gaia DR4 astrometry, photometry, and APs]]
- [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]]
- [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]]
- [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]]
- [[FLAME masses, radii and ages in Gaia DR4 and their validation]]
- [[Gaia basic angle, the BAM interferometer and the six-hour basic-angle variation]]
- [[Gaia BP RP XP spectra, continuous basis coefficients, pseudo-wavelength and GaiaXPy]]
- [[Gaia DR4 astrometric exoplanet detection limits in period and mass]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[Gaia DR4 bottom of the main sequence catalogue gbms, M dwarfs and ultracool dwarfs for planet searches]]
- [[Gaia DR4 BP RP external calibration and synthetic photometry GSPC-DR4]]
- [[Gaia DR4 content in numbers and the multi-pipeline gaia_source curation]]
- [[Gaia DR4 crowded-field catalogue from SIF Sky Mapper images in nine dense regions]]
- [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]]
- [[Gaia DR4 epoch flag bug, missing bright binaries and the supp tables that supersede the main NSS tables]]
- [[Gaia DR4 epoch photometry and epoch XP spectra, what is calibrated and what is not]]
- [[Gaia DR4 epoch radial velocities in rvs_epoch_parameters_single and how to use them for binaries and planets]]
- [[Gaia DR4 formal astrometric uncertainties are underestimated by a factor 1.05 to 1.3]]
- [[Gaia DR4 G, BP and RP passbands v3.5, zero points and the archive magnitude offsets]]
- [[Gaia DR4 GRVS magnitude and vbroad from RVS spectra]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[Gaia DR4 magnetic variability catalogue, rotation periods, activity cycles and flares]]
- [[Gaia DR4 non-single star tables and solution types, from nss_two_body_orbit to nss_resolved_pair]]
- [[Gaia DR4 parallax angular covariance floor and visibility_periods_used cut]]
- [[Gaia DR4 parallax zero point, minus 46 microarcseconds from quasars, and tentative_parallax_bias]]
- [[Gaia DR4 Performance Verification tables, peer-reviewed convenience catalogues including gaia_exoplanet_candidates]]
- [[Gaia DR4 RVS data products, archive tables and validity flags]]
- [[Gaia DR4 RVS radial velocity tables, gaia_source, all_source_rvs and the invalid majority]]
- [[Gaia DR4 SSO motion-deconvolved IPD, convolving the PSF with 2D motion and an illuminated ellipsoid]]
- [[Gaia DR4 window classes and TDI gates, why bright stars below G 13 behave differently from faint stars]]
- [[Gaia measures along-scan transit times, why only the one-dimensional AL coordinate carries the astrometry]]
- [[Gaia scanning law, six-hour spin and 63-day precession at 45 degrees, and why the number of transits depends on ecliptic latitude]]
- [[Gaia SSO astrometry is one-dimensional, the along-scan and across-scan error ellipse and correlated RA-Dec errors]]
- [[Gaia-CRF4, quasars fix the spin and ICRF3 radio sources fix the orientation of the Gaia frame]]
- [[GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags]]
- [[How the Gaia DR4 exoplanet candidate catalogue is built and vetted]]
- [[Integrated extragalactic tables in Gaia DR4, qso_candidates and galaxy_candidates and how to filter purer samples]]
- [[Joint astrometry of resolved pairs and hierarchical triple detection in Gaia DR4]]
- [[Keplerian parallax-SNR cut in Gaia DR4 astrometric binaries, how 700 over P to the two thirds caps spurious mass functions]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Local Group galaxy kinematics in Gaia DR4, from Magellanic Clouds to M31 and M33]]
- [[Long-period variables in Gaia DR4, multi-period Fourier models, RV-photometry ratios and carbon star identification]]
- [[Mirrored parallaxes in Gaia DR4, equal-and-opposite spurious parallaxes in close ecliptic binaries]]
- [[Periodicity index Q diverges near the photometric noise floor, so cut on the variance ratio R]]
- [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]]
- [[Scan-angle spurious variability in Gaia light curves and the IPD and flux-excess correlations]]
- [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]]
- [[Selecting and vetting dormant black hole binaries in Gaia DR4]]
- [[Single-lined spectroscopic binaries and triples in Gaia DR4 RVS]]
- [[The nss_masses table in Gaia DR4, m1, m2, flux ratio, m1_ref and combination_method]]
- [[Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers]]
- [[Transiting exoplanet detection and TESS synergy in Gaia DR4 sparse photometry]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[Validation of the Gaia DR4 catalogue, statistics, internal consistency, GOG simulations and external comparisons]]
- [[Very bright stars in Gaia DR4, VO sync mosaics and the bright_source_astrometry table]]
- [[What is new in Gaia DR4 compared with DR3, 66 months, epoch data for everything and a consolidated gaia_source]]
- [[YSO variability in Gaia DR4, Q-M morphology, colour-magnitude slopes and PMS oscillators]]

### Computational Pipelines and Archive Usage (`03_Zettel/Computational/`)
- [[Abbe index for separating smooth rotational modulation from eclipsing binaries in Gaia DR4]]
- [[AGIS, the Gaia astrometric global iterative solution as block-iterative least squares]]
- [[Asteroid spin and triaxial shape from sparse Gaia photometry by genetic-algorithm inversion]]
- [[BIC model selection in Gaia DR4 NSS processing, the Delta BIC of 10 and the simplest-model rule]]
- [[Chance alignment probability for wide binaries from a shifted comparison catalogue]]
- [[Deep autoencoder reconstruction error as an unsupervised anomaly gate]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Gaia attitude model, quaternion B-splines, micro-clanks and the corrective attitude]]
- [[Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry]]
- [[Gaia DR4 archive access, VOParquet bulk download, DataLink, and Icepeek]]
- [[Gaia DR4 asteroid taxonomy from reflectance spectra, KL divergence, minimum spanning tree and fuzzy K-means]]
- [[Gaia DR4 astrometric binary input list, distance and magnitude limited samples instead of a RUWE cut]]
- [[Gaia DR4 astrometric_params bit code, from 2-parameter to orbital, acceleration and VIM solutions]]
- [[Gaia DR4 exoplanet pipeline, OrbitalAlternative solutions, BIC model choice and the five filters]]
- [[Gaia DR4 GUMS and GOG 21 simulations, error models and binary resolution limit]]
- [[Gaia DR4 NSS supplementary tables (_supp) and why bright-star queries must union them]]
- [[Gaia DR4 ruwe is a rescaled unit weight error, and why it differs from DR3 ruwe]]
- [[Gaia DR4 variability detection with empirical p-values and the phot_variable_flag]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[Gaia ESA Archive access in DR4, TAP and ADQL for tables, DataLink for epoch products and bulk Parquet download]]
- [[Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity]]
- [[Gaia image parameter determination, maximum-likelihood LSF fit for transit time, flux and background]]
- [[Gaia internal photometric calibration, bootstrap reference fluxes and the LS1 LS2 SS chain]]
- [[Gaia mean flux accumulation, weighted mean, scatter-based error and the excess noise]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia RVS wavelength calibration is a self-calibration on field angles with standard stars fixing the zero point]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[Gaia-only asteroid orbits, weighted least squares with full RA-Dec covariance in TCB and their agreement with JPL]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[Iterative scene modelling and global PSF fitting for crowded Gaia images]]
- [[Linking Gaia DR4 sources to 2MASS, Pan-STARRS and AllWISE through dr3_neighbourhood and the DR3 best-neighbour tables]]
- [[Low-mass and exoplanet candidate HRD probabilities in Gaia DR4 nss_masses, how a planet candidate is flagged]]
- [[MACCHININOS funnel architecture for rare-class validation in Gaia DR4 RR Lyrae]]
- [[Periodogram false alarm probability and bootstrap probability for Gaia DR4 spectroscopic binaries]]
- [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]]
- [[RUWE in Gaia DR4, renormalised for six parameters, null for NSS solutions, with astrometric_gof_al as the better fit statistic]]
- [[rv_renormalised_gof is a Wilson-Hilferty normal score of the radial velocity unit weight error]]
- [[RVS slitless spectrum deblending by SVD, noise amplification, and DR4 per-transit flags]]
- [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]]
- [[SEAPipe source environment analysis, selection function, and secondary error caveats]]
- [[Supervised classification of Gaia DR4 variables, 48 one-versus-rest XGBoost models and the best class]]
- [[TabPFN in-context learning for small-sample tabular classification]]
- [[The dr3_neighbourhood table and the probable_match rule for linking Gaia DR4 sources to DR3]]
- [[TUWE, the transit unit-weight error that inflates binned along-scan uncertainties in Gaia DR4 NSS processing]]
- [[Two-phase pyUPMASK cluster membership and LOWESS CCD cleaning in Gaia DR4]]
- [[Unsupervised multimodal embeddings of Gaia DR4 variables, two-stage VaDE and the vari_unsupervised table]]
- [[Validating Gaia DR4 astrometric exoplanets with radial velocities and proper motion anomalies]]

### Related Existing Zettels
- 2026-12-07 Exoplanets L20 (Prof. Piotto) (synced with lecture_EP_07_12_2026.pdf)
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Joint 3D astrometry and radial velocity orbits, breaking inclination and node degeneracies and solving multi-planet systems]]
- [[Nearest planetary systems within 3 parsecs, Proxima Centauri, Barnard's Star and Lalande 21185]]
- [[Annual stellar parallax]]
- [[Proper motion and stellar kinematics]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[What an astrometric orbit gives, the full orbit, true mass and an ephemeris for imaging]]
- [[Exoplanetary_Astrophysics_MOC]]
- [[Astro-Statistics_and_Cosmology_MOC]]

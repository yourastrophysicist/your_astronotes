---
layout: "default"
title: "11_Astrophysical_Parameters_Apsis"
---
# 11_Astrophysical_Parameters_Apsis

Gaia DR4 documentation, release 1.0 (ESA/DPAC, 2026), Part III, chapter 16 (Astrophysical parameters).
Reference index [[Gaia_DR4_MOC]]

> **Source check (2026-12-02, pass 2).** Chapter 16 runs from doc p. 1061 to doc p. 1292. Pass 1 read: introduction and table map (pp. 1061 to 1070), input data and extinction curve (pp. 1070 to 1075), method, scope and "uses and limitations" of DSC, GSP-Phot, GSP-Spec and FLAME (pp. 1080 to 1111), the gaia_source consolidation (pp. 1182 to 1183), GSP-Phot, GSP-Spec and FLAME validation (pp. 1182 to 1221), DSC metrics (pp. 1244 to 1245), TGE results (p. 1264), cross-validation overview (pp. 1290 to 1292). Pass 2 added, read in full: 16.1.3 to 16.1.5 (pp. 1067 to 1070), SMSgen (pp. 1079 to 1080), the GSP-Spec flag table and GS/MQ/HQ definitions (pp. 1102 to 1104), FLAME inputs, outputs, scope and the full ABCD flag definitions (pp. 1106 to 1111), ESP-ELS (pp. 1111 to 1116), ESP-HS (pp. 1116 to 1119), ESP-CS (pp. 1120 to 1128), ESP-UCD goal, inputs, outputs, scope and limitations (pp. 1129 to 1137), DIB-Spec (pp. 1179 to 1181), and the results sections for ESP-ELS (pp. 1195 to 1197), ESP-UCD (pp. 1198 to 1200), ESP-HS (pp. 1221 to 1224), ESP-CS (pp. 1239 to 1241), ap_chem (pp. 1258 to 1259) and DIBs (pp. 1272 to 1274). Still skimmed: UGC, QSOC, UCA, OA method details (see [[12_Integrated_Extragalactic_Tables]]), most per-module validation plots outside GSP-Phot, GSP-Spec and FLAME. Every number below is from the PDF with a page link. The exoplanet host-star discussion and steps marked "(my step)" are my added context.

## Why this matters
Almost every Gaia DR4 source has some astrophysical parameter (AP) attached: a class probability, a temperature, a distance, an extinction, and for half a billion stars a mass, radius and age. For an exoplanet thesis the host-star mass sets the planet mass from an astrometric orbit, so you need to know which module produced it, from which data, and how far to trust it. Activity indices (ESP-CS) and emission-line flags (ESP-ELS) tell you which hosts are young or active. The chapter is also the reference for extinction ($A_0$ versus $A_G$) and for the stellar models (PARSEC, BaSTI, MARCS) that sit under the numbers. The two companion papers are [[DPACP-237_Astrophysical_Parameters]] (overview) and [[DPACP-245_Astrophysical_Parameters_Validation]] (validation); module papers are [[DPACP-238_Masses_and_Ages_FLAME]], [[DPACP-265_GSP-Spec]] and [[DPACP-239_Emission-Line_Stars]].

## 16.1 What APs are and where they live
- APs are produced by Coordination Unit 8 (CU8) with the Astrophysical Parameters Inference System, **Apsis**, made of 14 modules (doc p. 1062). They come mainly from mean BP/RP (XP) and RVS spectra, mean photometry and the astrometry, always assuming a single source (doc p. 1061).
- Three changes from DR3 (doc pp. 1061 to 1062): (1) gaia_source now holds consolidated APs from several modules, with origin flags `ap_origin` and `extinction_origin` (in DR3 they came only from GSP-Phot); (2) the full CU8 output is split into tables by object type and input data; (3) two new modules, DIB-Spec and UCA, and MSC was discontinued.
- Naming rule: the column suffix names the module, e.g. `teff_gspphot`, `mh_gspspec`, `flags_dsc`. Exception: tables owned by one module, e.g. `oa_neuron_information` (doc p. 1067). The chapter asks users to use the quality indicators in each table (flags, $\chi^2$, log-posterior) before anything else.
- Total CPU cost: 3 025 067 hours (doc p. 1067).

![gdr4 doc11 apsis workflow](../../../assets/images/gdr4_doc11_apsis_workflow.png)
*Fig. 16.1 of the DR4 documentation, p. 1062. Data flow into the 14 Apsis modules. The coloured boxes show which inputs each module uses (photometry, BP/RP, RVS, astrometry, epoch data). FLAME sits downstream of both GSP-Phot and GSP-Spec, TGE downstream of GSP-Phot, and ESP-HS downstream of the ESP-ELS spectral-type tag.*

### 16.1.3 The 23 tables
23 tables carry CU8 products. Four are shared with other DPAC units (`gaia_source`, `galaxy_candidates`, `qso_candidates`, `grav_lens_redshift`). Of the 19 pure CU8 tables, 11 are source-based (three of them multi-dimensional: time series or MCMC samples) and 8 are group-based (HEALPix maps, SOMs, DIB bins) (doc p. 1067). Table 16.5 (doc p. 1068):

| Table | Content | Modules |
|---|---|---|
| `ap_class` | class probabilities from several combinations of Gaia data | DSC, OA, UCA |
| `ap_class_ir` | class probabilities with infrared photometry | DSC |
| `ap_xp` | stellar parameters, distance, extinction from XP | ESP-UCD, ESP-ELS, GSP-Phot, FLAME |
| `ap_xp_supp` | as `ap_xp` for each individual stellar library | GSP-Phot |
| `ap_rvs` | stellar parameters from RVS | GSP-Spec, FLAME |
| `ap_hot` | stars with Teff > 7500 K from XP and RVS | ESP-HS |
| `ap_emission` | activity and emission | ESP-ELS, ESP-CS |
| `ap_chem` | chemical abundances from RVS | GSP-Spec |
| `ap_xp_epoch` | time series for ultracool dwarfs from RP | ESP-UCD |
| `ap_rvs_epoch` | time series for Cepheids and RR Lyrae from RVS | GSP-Spec |
| `mcmc_samples_gspphot` | MCMC samples | GSP-Phot |
| `oa_neuron_information`, `oa_neuron_xp_spectra` | SOM of outliers and prototype spectra | OA |
| `uca_neuron_information`, `uca_neuron_xp_spectra` | pre-trained SOM and prototype spectra | UCA |
| `total_galactic_extinction_map`, `total_galactic_extinction_map_opt` | 2D extinction at 4 HEALPix levels, and at optimal level | TGE |
| `interstellar_medium_params`, `interstellar_medium_spectra` | DIB parameters and stacked DIB spectra | DIB-Spec |
| `gaia_source` | subset of stellar parameters and class probabilities | DSC, GSP-Phot, GSP-Spec, ESP-HS, ESP-UCD |
| `galaxy_candidates` / `qso_candidates` | galaxy / QSO parameters and probabilities | DSC, OA, UCA, UGC / QSOC |
| `grav_lens_redshift` | redshifts for lens searches | QSOC, UGC |

Table 16.6 (doc p. 1069) points to each module's "uses and limitations" subsection. That subsection is the one to read before using a column.

### 16.1.5 Completeness and selection function
Completeness of an AP sample is done in two steps: ratios inside the Gaia catalogue, then the Gaia selection function (doc pp. 1069 to 1070).

> [!math]- Derivation (Eqs. 16.1 to 16.3)
> Marginalise over being in Gaia:
> $$P(\text{has APs}) = P(\text{has APs}\wedge\text{in Gaia}) + \underbrace{P(\text{has APs}\wedge\text{not in Gaia})}_{=0}$$
> The second term vanishes because a source outside the catalogue cannot have Gaia APs. Then use the product rule $P(A\wedge B) = P(A\vert B)P(B)$:
> $$P(\text{has APs}) = P(\text{has APs}\,|\,\text{in Gaia})\cdot P(\text{in Gaia})$$
> Condition everything on the same background information $I$ (position, magnitude, colour):
> $$P(\text{has APs}\,|\,I) = P(\text{has APs}\,|\,\text{in Gaia}\wedge I)\cdot P(\text{in Gaia}\,|\,I)$$
> The first factor is a counting ratio, e.g. the fraction of sources in a G bin with GSP-Phot results. The second is the selection function.

Caveat from the text: $I$ must be something the selection function is also conditioned on. If the selection function does not depend on colour, a colour-dependent ratio makes no sense. Current best selection function: GaiaUnlimited (Cantat-Gaudin et al. 2023, DR3-based); a DR4 one is announced as Castro-Ginard & Brown (2026). An Apsis example is in the CU8 notebook on the DR4 tools page (doc p. 1070). See [[Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function]].

## 16.2 Input data and models
- **Astrometry**: used by DSC, GSP-Phot, FLAME, DIB-Spec, ESP-CS, ESP-HS, ESP-ELS, ESP-UCD, UGC, QSOC and OA. All modules applied a DR4 parallax zero-point from CU3 that is *not identical* to the one released to users (doc p. 1070).
- **Photometry**: `phot_g_mean_flux` is used by DSC, GSP-Phot, ESP-HS, ESP-ELS, ESP-CS, FLAME, UGC, QSOC. Apsis used a cycle-04 passband version that differs slightly from the public DR4 passbands (doc p. 1070).
- **BP/RP spectra** come on an absolute flux scale, not normalised. This is what lets GSP-Phot constrain radius and distance from the flux level (doc p. 1071). Only QSOC and ESP-UCD use epoch BP/RP spectra.
- **RVS spectra**: rest-frame, re-binned 846 to 870 nm, 0.025 nm bins, 961 bins, normalised to a pseudo-continuum (doc p. 1074). Used by GSP-Spec, ESP-CS, ESP-HS, DIB-Spec.

### Extinction curve (16.2.3.2)
Gordon et al. (2023) with $R_0 = 3.1$ baseline; $A_0$ is the monochromatic extinction at 542.9 nm (doc p. 1072). The attenuated SED is
$$f(\lambda) = F(\lambda)\cdot 10^{-0.4\,A_0\,(A(\lambda,R_0)/A_0)}$$
and band extinctions come from integrating over the passband (doc p. 1073).

> [!math]- Derivation: why $A_G/A_0$ depends on the star
> Band flux with passband $S_G(\lambda)$: $f_G = \int F(\lambda)\,10^{-0.4A(\lambda)}S_G(\lambda)\,d\lambda$, $F_G = \int F(\lambda)S_G(\lambda)\,d\lambda$, and $A_G = -2.5\log_{10}(f_G/F_G)$.
> Write $w(\lambda) = F(\lambda)S_G(\lambda)/F_G$, a normalised weight. Then $A_G = -2.5\log_{10}\int w(\lambda)\,10^{-0.4A(\lambda)}d\lambda$.
> For small $A$, expand $10^{-0.4A}\approx 1 - 0.4\ln 10\,A$ and $\log_{10}(1-x)\approx -x/\ln 10$ (my step): $A_G \approx \int w(\lambda)A(\lambda)\,d\lambda$, a weighted mean of the extinction curve over the band.
> The weight contains the stellar SED $F(\lambda)$. A cool star puts more weight at red wavelengths, where $A(\lambda)$ is smaller, so its $A_G/A_0$ is lower than for a hot star. At large $A_0$ the reddening also shifts the weight to the red as the column grows, so $A_G$ is not linear in $A_0$.

![gdr4 doc11 a0 vs av ag](../../../assets/images/gdr4_doc11_a0_vs_av_ag.png)
*Fig. 16.3 of the DR4 documentation, p. 1073. $A_0 - A_V$ (left) and $A_0 - A_G$ (right) against $A_0$, coloured by Teff, for MARCS models with $R_0 = 3.1$. The same dust column gives different band extinctions for stars of different temperature, and the relation is not linear. The effect is larger in the broad G band.*

See [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]] and [[Extinction law and Rv]].

### BP/RP simulator and models
- Linear instrument model $c_{BP/RP} = I_{BP/RP}\cdot s$, averaged over 1000 MCMC samples of the instrument model so that calibration uncertainty propagates into the model coefficients (doc p. 1074).
- Synthetic libraries (MARCS and hotter grids), bolometric corrections, and stellar evolution models: PARSEC for GSP-Phot, BaSTI for FLAME (16.2.5). See [[Isochrones and isochrone fitting]] and [[Bolometric correction and effective temperature]].

## 16.3 The Apsis modules
Map of all 14 (goal pages in brackets).

| Module | What it does | Main input | Table |
|---|---|---|---|
| SMSgen | samples XP coefficients into flux vs wavelength for other modules (p. 1079) | XP | none (internal) |
| DSC | quasar / galaxy / star probabilities (p. 1080) | XP, astrometry, photometry, CatWISE | `ap_class`, `ap_class_ir`, `gaia_source` |
| GSP-Phot | Teff, log g, [M/H], [Fe/H], A0, distance, radius, mass, age (p. 1090) | XP, parallax, G | `ap_xp`, `ap_xp_supp` |
| GSP-Spec | Teff, log g, [M/H], [α/Fe], 20 abundances (p. 1098) | RVS | `ap_rvs`, `ap_chem`, `ap_rvs_epoch` |
| FLAME | L, R, M, age, evolutionary stage, gravitational redshift (p. 1105) | GSP-Phot or GSP-Spec + G + distance | `ap_xp`, `ap_rvs` |
| ESP-ELS | emission-line star classes, Hα pEW, spectral-type tag, G < 18.25 (p. 1111) | XP | `ap_emission`, `ap_xp` |
| ESP-HS | stars hotter than 7500 K: Teff, log g, AG, A0, R0, [Fe/H], v sin i (p. 1116) | XP, RVS | `ap_hot` |
| ESP-CS | Ca II IRT activity indices from RVS; T Tauri accretion rates from XP (p. 1120) | RVS, XP | `ap_emission` |
| ESP-UCD | ultracool dwarfs (Teff published up to 3000 K), youth index, epoch Teff (p. 1129) | RP, epoch RP | `ap_xp`, `ap_xp_epoch` |
| UGC | galaxy candidates and redshifts (p. 1138) | XP | `galaxy_candidates` |
| QSOC | quasar redshifts and absolute G (p. 1149) | epoch XP | `qso_candidates`, `grav_lens_redshift` |
| TGE | all-sky total Galactic extinction HEALPix maps (p. 1155) | GSP-Phot A0 of tracers | `total_galactic_extinction_map(_opt)` |
| UCA | unsupervised SOM classes star / galaxy / quasar / outlier (p. 1159) | XP | `ap_class`, `uca_neuron_*` |
| OA | SOM of outliers left by DSC and UCA, 900 neurons (p. 1170) | XP | `oa_neuron_*` |
| DIB-Spec | DIBs at 862.1 and 864.8 nm in stacked interstellar spectra (p. 1179) | RVS, astrometry | `interstellar_medium_*` |

Overview zettel: [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]].

### SMSgen (16.3.1)
Converts the BP/RP coefficients into sampled spectra for the other modules. Not published; for public spectra use GaiaXPy (doc p. 1079). Two differences from GaiaXPy: SMSgen gives integrated flux in small wavelength intervals (GaiaXPy gives flux densities), and it works on *internally* calibrated spectra (GaiaXPy on externally calibrated ones). With $c$ the coefficients and $D$ a $P\times K$ design matrix built from the wavelength grid, dispersion relation and basis functions (doc p. 1080):
$$f = D\,c,\qquad C_\text{pixel} = D\,C_\text{coeffs}\,D^T$$
Since $P > K$, $C_\text{pixel}$ has rank at most $K$ and cannot be inverted, so only $\sqrt{\text{diag}\,C_\text{pixel}}$ is passed on as errors. Change from DR3: basis functions are now B-splines instead of Gauss-Hermite functions, with a new dispersion relation; the sampling grid is the same as in DR3. See [[04_Photometric_Processing_G_BP_RP]] for the coefficient side.

### DSC (16.3.2)
- Six classifiers: Allosmod (astrometry and photometry), Specmod (XP), Specmod-Supp (XP plus CatWISE W1, W2), and the combiners Combmod, Combmod-α, Combmod-Supp. DR4 uses neural networks (MLP); DR3 used ExtraTrees and a GMM (doc p. 1081).
- Training labels from SDSS DR17. Final training set: 270 436 quasars, 44 894 galaxies, 857 977 stars (doc p. 1081).
- Output columns have the form `classprob_dsc_<classifier>_<class>`, e.g. `classprob_dsc_combmod_quasar`, `classprob_dsc_combmodalpha_galaxy`, `classprob_dsc_allosmod_star`.
- Global priors (Table 16.11): quasar 0.000989, galaxy 0.000198, star 0.998813, i.e. proportional to 1/1000, 1/5000, 1 (doc p. 1088). Published values are posteriors.

> [!math]- Derivation: changing the DSC prior (Eq. 16.14)
> The classifier output under the default prior $\pi^d$ is $P^d_k = \dfrac{L_k\pi^d_k}{\sum_{k'}L_{k'}\pi^d_{k'}}$, with $L_k = p(\text{data}\vert k)$.
> So $L_k \propto P^d_k/\pi^d_k$ (the normalisation is common to all $k$). Under a new prior,
> $$P^\text{new}_k = \frac{L_k\pi^\text{new}_k}{\sum_{k'}L_{k'}\pi^\text{new}_{k'}} = \frac{P^d_k\,\pi^\text{new}_k/\pi^d_k}{\sum_{k'}P^d_{k'}\,\pi^\text{new}_{k'}/\pi^d_{k'}}$$
> which is Eq. 16.14 (doc p. 1088). Setting $\pi^\text{new}$ uniform gives the "prior-free" likelihood ratios used in the test-set metrics.

- Scope: 1 791 382 242 sources (Gaia-only mode), 533 490 385 (Gaia-IR mode). gaia_source gets Combmod probabilities only for sources with `phot_[bp;rp]_n_obs` ≥ 6 (doc p. 1090).
- White dwarf and binary classes from DR3 are gone. Purity for quasars and galaxies improved, with a moderate completeness loss (doc p. 1090).
- Test-set results (prior-adjusted): Combmod reaches the highest completeness, 97% and 94% for quasars and galaxies, but only 37% purity for galaxies; Specmod-Supp and Combmod-α give the best compromise, average completeness over 84% and 76% and purity over 75% and 74% for quasars and galaxies (doc p. 1245).

See [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]] and [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]].

### GSP-Phot (16.3.3)
- Infers radius, mass, age, [Fe/H], [M/H], Teff, log g, A0 and distance for every source with G < 20 and a parallax, assuming a single star (doc p. 1090). Libraries: MARCS, A, OB; isochrones PARSEC-1.2S Colibri S37. No training data, it is a forward model (doc p. 1091).
- Forward model (doc p. 1093): age, evolutionary state and [M/H] go through the isochrones to give M, R, Teff, log g, $M_G$; Teff, log g, [Fe/H], A0 go through the spectral grid to give a model XP spectrum. Its amplitude is $a = (R/d)^2$, so a radius from the isochrone gives a distance.

> [!math]- Derivation: the GSP-Phot likelihood
> The model spectrum at the star's surface, $F_\lambda$, is diluted by the solid angle: observed $f_\lambda = (R/d)^2F_\lambda$, so the amplitude is $a = (R/d)^2$ (my step: flux at distance $d$ from a sphere of radius $R$ with surface flux $F$ is $F\,4\pi R^2/4\pi d^2$).
> Three data terms, each a Gaussian log-likelihood written as $\chi^2$:
> $$\chi^2_\varpi = \left(\frac{\varpi - 1/d}{\sigma_\varpi}\right)^2,\qquad \chi^2_G = \left(\frac{G - M_G - A_G - 5\log_{10}d + 5}{\sigma_G}\right)^2$$
> The second uses the distance modulus $G - M_G - A_G = 5\log_{10}(d/10\,\text{pc})$ with $d$ in pc.
> The XP terms $\chi^2_{BP}$, $\chi^2_{RP}$ compare sampled spectra. New in DR4 they enter through a Huber loss with $\delta = 5$ (doc p. 1096):
> $$\chi^2 = H_\delta(\chi^2_{BP}) + H_\delta(\chi^2_{RP}) + \chi^2_\varpi + \chi^2_G$$
> A Huber loss is quadratic for small residuals and linear beyond $\delta$ (my step: $H_\delta(r) = r^2/2$ for $\lvert r\rvert\le\delta$, $\delta(\lvert r\rvert - \delta/2)$ otherwise, written here on the residual scale). The XP spectra have hundreds of samples and model mismatches, so their $\chi^2$ would dominate the two single-number constraints. The Huber loss caps that growth and gives parallax and G more say.

- Optimised by differential evolution then EMCEE; MCMC chains of 700 samples, 100 thinned samples published per source in `mcmc_samples_gspphot` (doc p. 1091).
- Best library = highest mean log-posterior (minimum differential entropy), with disqualification rules (e.g. A0 > 9.95 mag, Teff > 15000 K and $M_G$ > 1.75). Its name is in `libname_gspphot`; per-library results are in `ap_xp_supp` (doc p. 1094).
- Priors: [M/H] Gaussian with mean −0.5 and standard deviation 0.3; a HEALPix distance prior from the Gaia EDR3 mock catalogue; exponential A0 prior (doc p. 1097).
- Scope: 1 082 339 439 sources with G < 20, of which 1 076 763 942 have a parallax. DR3 had 471 million with G < 19 (doc p. 1094). Best-library results for 998 981 564 sources (92.3%), MARCS best for 91.78% (doc p. 1182, doc p. 1184).
- New in DR4: [Fe/H] and [M/H] separately, with $[M/H] = [Fe/H] + \log(0.638\cdot 10^{[\alpha/Fe]} + 0.362)$ (see [[Alpha-Fe enhancement]]); stellar **mass** (`mass_gspphot`, initial mass from PARSEC); `av_gspphot`, `ebminv_gspphot`; near-IR extinctions and absolute magnitudes (`aj_gspphot`, `aks_gspphot`, `aw1_gspphot`, `aw2_gspphot`, `absmag_j_gspphot`, `absmag_ks_gspphot`, `absmag_w1_gspphot`, `absmag_w2_gspphot`); `logpost_spread_gspphot` (typically 10 to 20, much larger hints at convergence problems) (doc pp. 1096 to 1097). Metallicities are now "usable", which was not the case in DR3 (doc p. 1095).
- Known limitations (doc pp. 1094 to 1095): confidence intervals are systematically too small; log g and mass, radius are not always self-consistent because of isochrone interpolation; LMC and SMC distances mostly too small (it fits a foreground dwarf).

| GSP-Phot output | Column |
|---|---|
| Teff, log g, [M/H], [Fe/H] | `teff_gspphot`, `logg_gspphot`, `mh_gspphot`, `feh_gspphot` |
| distance, radius, mass, age | `distance_gspphot`, `radius_gspphot`, `mass_gspphot`, `age_gspphot` |
| extinctions | `azero_gspphot`, `ag_gspphot`, `abp_gspphot`, `arp_gspphot`, `av_gspphot` |
| reddening | `ebpminrp_gspphot`, `ebminv_gspphot` |
| quality | `logpost_spread_gspphot`, `libname_gspphot` |

![gdr4 doc11 gspphot hrd qso gal](../../../assets/images/gdr4_doc11_gspphot_hrd_qso_gal.png)
*Fig. 16.8 of the DR4 documentation, p. 1095. GSP-Phot HR diagram of ten million sources (grey) with 20 000 DSC quasars (a) and galaxies (b) in red. Non-stars get forced onto stellar solutions and pile up in odd places. If a GSP-Phot result looks strange, ask first whether the source is a single star at all.*

Validation (doc pp. 1184 to 1191): against APOGEE DR17, GALAH DR4 and HotPayne, Teff has a median offset of about +100 K but a median absolute error only mildly larger; A0 is overestimated by about 0.1 mag compared with Planck; asteroseismic log g bias and MAE shrank by a factor of two relative to DR3. Teff is reliable to better than 10% down to G ∼ 18; log g to 0.2 dex down to G ∼ 16; metallicity to 0.25 dex down to G ∼ 16 for cool stars. Angular diameters $\theta = 2R/d$ agree with interferometry to within 6 to 9%.

![gdr4 doc11 gspphot apogee](../../../assets/images/gdr4_doc11_gspphot_apogee.png)
*Fig. 16.31 of the DR4 documentation, p. 1186. GSP-Phot minus APOGEE DR17 for Teff, log g and [Fe/H]. The panel labels give median error 103.9 K, 0.029 dex and 0.168 dex. The Teff offset is the systematic +100 K quoted in the text.*

![gdr4 doc11 gspphot vs gmag](../../../assets/images/gdr4_doc11_gspphot_vs_gmag.png)
*Fig. 16.36 of the DR4 documentation, p. 1188. Absolute differences between GSP-Phot and literature values against G. Degradation is gradual for cool stars, but hot stars (HotPayne, blue) fail abruptly near G ∼ 18.*

![gdr4 doc11 mass radius cool dwarfs](../../../assets/images/gdr4_doc11_mass_radius_cool_dwarfs.png)
*Fig. 16.39 of the DR4 documentation, p. 1190. Mass-radius relation for 12 645 cool dwarfs (teff_gspphot < 4000 K, logg_gspphot > 3.75). There are 126 534 551 such dwarfs in total. The tight relation is the PARSEC relation built into the fit, not an independent measurement. Relevant for M-dwarf planet hosts.*

Zettel: [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]].

### GSP-Spec (16.3.4)
- Atmospheric parameters (Teff, log g, [M/H], [α/Fe]) and abundances for N, Na, Mg, Al, Si, P, S, Cl, K, Ca, Ti, Cr, Fe, Ni, Sr, Zr, Ce, Nd, Sm, Hf, plus Fe II for hot stars, from RVS spectra only (doc p. 1098).
- Grids: MARCS with TURBOSPECTRUM for 2750 to 8000 K, hotter grids up to 14 000 K; convolved to RVS resolution R ≈ 11 500; seven broadening values (new) (doc p. 1098).
- Method: DEGAS decision tree, then MATISSE projection, refined by GAUGUIN Gauss-Newton, with continuum renormalisations (doc pp. 1100 to 1101). A separate ANN, now data-driven, trained on APOGEE DR17 and GALAH DR3 crossmatches (doc p. 1101). The ANN is good inside its training domain but may inherit the biases of the reference catalogues; its 16th and 84th percentile intervals come from Monte Carlo flux noise (doc p. 1104).
- Scope: S/N ≥ 5 for combined spectra (was 20 in DR3); 95% of sources have $G_{RVS}$ < 14, faint limit G = 15.25 (doc p. 1102).
- Changes from DR3 (doc pp. 1104 to 1105): grid extended to 14000 K; new line spread function and non-zero broadening, one grid per vbroad interval; Ca II IRT cores masked at [850.000, 850.075], [854.375, 854.500] and [866.425, 866.500] nm, which lowers the bias and limits NLTE and chromospheric effects; continuum normalisation now stops on a convergence criterion instead of a fixed number of iterations. Calibrations now depend on Teff and log g, and on vbroad for [M/H] and [α/Fe]; the Teff bias should not be ignored in DR4.

**Flags.** `flags_gspspec` is a string of digits, 0 best, 9 poor (Table 16.14, doc p. 1103):

| Index | Name | Meaning | Values |
|---|---|---|---|
| 0, 1, 2 | vbroadT, vbroadG, vbroadM | bias in Teff, log g, [M/H] from vbroad | 0,1,2,9 |
| 3, 4, 5 | vradT, vradG, vradM | bias from radial velocity error | 0,1,2,9 |
| 6 | fluxNoise | flux-noise uncertainties | 0 to 5, 9 |
| 7 | extrapol | extrapolation level | 0 to 4, 9 |
| 8 | negFlux | negative flux | 0,1,9 |
| 9 | nanFlux | NaN flux | 0,9 |
| 10 | emission | emission line detected by CU6 | 0,9 |
| 11 | nullFluxErr | null uncertainties | 0,9 |
| 12 | validVbroad | valid vbroad | 0,1,9 |
| 13 | variabilityFlag | variability from CU6 | 0,1 |
| 14 | Mflag | M-star filtering | 0 to 3 |
| 15 | loggCalibFlag | log g calibration method | 0 to 4 |
| 16-56 even | XUpLim | abundance upper-limit flag for element X | 0 to 4 |
| 17-57 odd | XUncer | abundance uncertainty flag for element X | 0 to 4 |

**Quality samples** (Eqs. 16.27 to 16.29, doc pp. 1103 to 1104), all on calibrated values:
- **GS** (32 130 497 stars): (log g ≥ 3.6) or (Teff ≥ 4150 K) or ((log g ≤ 2.4) and (Teff ≥ 3800 K)), and [M/H] ≤ 0.75.
- **MQ** (9 503 176): GS plus 3500 K < Teff, 0 < log g < 5, errors Teff < 375 K, log g < 0.5, [M/H] < 0.25 (error = half the confidence interval width), vbroad flags < 2 when S/N < 15, vrad flags < 2, fluxNoise < 4, extrapol < 3, Mflag < 3, plus a Teff/log g region condition.
- **HQ** (4,674,293): MQ plus all vbroad flags 0 when S/N < 15, all vrad flags 0, fluxNoise = 0, negFlux = nanFlux = emission = nullFluxErr = 0.

The Kiel-diagram panels in Fig. 16.62 quote slightly different counts (N = 32024096, 9503140, 4674283); check which is current. Do not use a calibrated abundance if the non-calibrated one is null; [Cl/Fe] is neither calibrated nor validated (doc p. 1104).

- Results: almost 35.5 million sources in `ap_rvs`; raw [M/H] bias of ∼−0.13 dex against literature, near zero after calibration; for Teff the bias goes from 9.03 K uncalibrated to 18.84 K calibrated because of the poor hot-dwarf calibration (doc pp. 1208 to 1209).

![gdr4 doc11 gspspec kiel](../../../assets/images/gdr4_doc11_gspspec_kiel.png)
*Fig. 16.62 of the DR4 documentation, p. 1210. Kiel diagrams with calibrated GSP-Spec parameters for the GS, MQ and HQ samples. The red clump at log g ≈ 2.5 is visible in all three. The subgiant branch and lower main sequence separate only in MQ and HQ.*

**Abundances in `ap_chem`** (doc p. 1259): element xx is in `xxfe_gspspec`, with bounds `xxfe_gspspec_lower` and `xxfe_gspspec_upper`, calibrated versions with the infix `calib`, the line-to-line dispersion `xxfe_gspspec_linescatter` and the minimum measurable abundance `xxfe_gspspec_ulim`. Against literature for the MQ sample: Si, S, Ca, Ti have low bias even before calibration; Mg needs a median correction of ∼0.13 dex (one weak line); [Fe/H] from up to eight lines keeps a 0.02 dex bias after calibration; calibration cut the [Cr/Fe] bias from 0.18 to 0.02 dex. `ap_rvs_epoch` carries epoch parameters for Cepheids and RR Lyrae.

Zettel: [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]. Paper: [[DPACP-265_GSP-Spec]].

### FLAME (16.3.5)
- Final Luminosity Mass Age Estimator: L, R, gravitational redshift, mass, age, evolutionary stage, plus model Teff, log g, [M/H], L (doc p. 1105). Inputs: Teff, [Fe/H], log g, [α/Fe], G, a distance and $A_G$. For GSP-Phot inputs FLAME uses [M/H] (already α-corrected) with [α/Fe] = 0 (doc p. 1106). Bolometric corrections use MARCS below 8000 K and LL models (Shulyak et al. 2004) above, matched at 8000 K.
- Step 1 (algo1, "observational"): luminosity, radius, gravitational redshift (Eqs. 16.30, 16.31). Step 2 (algo2, model-dependent): mass, age, evolutionary stage, model metallicity (only three independent) from BaSTI (Hidalgo et al. 2018) with a Bayesian MCMC after Lebreton & Reese (2020) (doc p. 1106).

> [!math]- Derivation: FLAME algo1, from G to L, R and $RV_{GR}$
> 1. Absolute magnitude: $M_G = G - 5\log_{10}d + 5 - A_G$ ($d$ in pc).
> 2. Bolometric magnitude: $M_\text{bol} = M_G + BC_G$.
> 3. Luminosity, with $M_{\text{bol},\odot} = 4.74$ mag (doc p. 1105):
> $$\frac{L}{L_\odot} = 10^{0.4\,(M_{\text{bol},\odot} - M_\text{bol})} = 10^{0.4\,(4.74 - [M_G + BC_G])}$$
> 4. Radius from Stefan-Boltzmann, $L = 4\pi R^2\sigma T_\text{eff}^4$, so (my step, solar units)
> $$\frac{R}{R_\odot} = \left(\frac{L}{L_\odot}\right)^{1/2}\left(\frac{T_{\text{eff},\odot}}{T_\text{eff}}\right)^{2}$$
> 5. Gravitational redshift of a photon leaving the surface, weak-field limit $\Delta\lambda/\lambda \approx GM/(Rc^2)$, so in velocity units
> $$RV_{GR} = \frac{GM}{Rc} = \frac{GM}{R^2}\frac{R}{c} = \frac{gR}{c}$$
> (Eq. 16.31, doc p. 1106). The input log g and the new R give it without needing a model mass.
> Error budget (my step): $\sigma_R/R \approx \tfrac12\sigma_L/L + 2\sigma_T/T$. A 1% Teff error alone is a 2% radius error, so the Teff scale (GSP-Phot about +100 K hot) feeds straight into R.

See [[Blackbody radiation and Stefan-Boltzmann]] and [[Gravitational redshift and time dilation]].

**Inputs and outputs** (Table 16.15, doc p. 1107):

| Quantity | `ap_xp` (GSP-Phot based) | `ap_rvs` (GSP-Spec based) |
|---|---|---|
| Teff, log g, [M/H] in | `teff_gspphot`, `logg_gspphot`, `mh_gspphot` | `teff_gspspec_calib`, `logg_gspspec_calib`, `mh_gspspec_calib`, `alphafe_gspspec_calib` |
| distance in | `distance_gspphot` | `parallax` |
| $A_G$ in | `ag_gspphot` | `ag_gspphot` |
| L, R | `lum_flame`, `radius_flame` | `lum_flame_spec`, `radius_flame_spec` |
| $RV_{GR}$ | `gravredshift_flame` | `gravredshift_flame_spec` |
| M, age, stage | `mass_flame`, `age_flame`, `evolstage_flame` | `mass_flame_spec`, `age_flame_spec`, `evolstage_flame_spec` |
| model values | `mh_flame_model`, `logg_flame_model`, `lum_flame_model`, `teff_flame_model` | same with `_spec` |
| BC, posterior, flags | `bc_flame`, `logposterior_flame`, `flags_flame` | `bc_flame_spec`, `logposterior_flame_spec`, `flags_flame_spec` |

Confidence intervals are 68% (doc p. 1106).

**Scope cuts** (doc p. 1108). `ap_xp`: G < 19; $10^{-4} < L/L_\odot < 10^6$; [M/H] > −3.9; if |Teff − 15000 K| < 10 K then only 10 < $L/L_\odot$ < 10000 is kept (a grid-edge pile-up). `ap_rvs`: $10^{-4} < L/L_\odot < 10^6$; [M/H] and calibrated [M/H] > −3.9; 1000 K < Teff < 12000 K; −1 < log g < 4.9 (raw and calibrated).

**Flags `ABCD`** (doc pp. 1108 to 1110). Non-zero does not mean bad. They are help, not a filter on the astrometry or spectroscopy.

| Digit | Concerns | Values |
|---|---|---|
| A | non-Apsis inputs. `flags_flame`: 0 if $f_G/\sigma_{f_G} > 2000$ and $\varpi/\sigma_\varpi > 20$ and $f_{BP}/\sigma > 1300$ and $f_{RP}/\sigma > 1500$; 2 if any of $f_G/\sigma < 800$, $\varpi/\sigma_\varpi < 3$, $f_{BP}/\sigma < 800$, $f_{RP}/\sigma < 1000$; 3 if all of these; 1 otherwise. `flags_flame_spec` uses RVS S/N (> 50 for 0, < 10 for 2 and 3) instead of BP/RP | 0 to 3 |
| B | known issue in the Apsis inputs (e.g. Teff in narrow pile-up windows such as 3149 to 3151 K, $A_G < 0$; for `_spec`: $\sigma_{T}$ < 0.01 K, $\sigma_{\log g}$ or $\sigma_{[M/H]}$ > 1.5) | 0, 1 |
| C | 1: uncertainties suspiciously small ($\sigma_R/R < 0.001$, $\sigma_L/L < 0.005$, $\sigma_M/M > \sigma_L/L/6 + 0.006$, one of these); 2: mass < 0.5 $M_\odot$, ages very uncertain; 3: both | 0 to 3 |
| D | parameters removed: 1 age outside [0, 16] Gyr; 2 evolstage outside [0, 2000]; 3 mass outside [0, 10.5] $M_\odot$; 4 $RV_{GR}$ outside [0.0001, 10] km/s; 5 radius outside [0.0001, 1500] $R_\odot$; 6 likely white dwarf, only L kept | 0 to 6 |

A missing parameter with D = 0 means it was not produced (convergence), not flagged. Example query from the text: `select top 10 source_id, flags_flame from gaiadr4.ap_xp where flags_flame LIKE '01__'` (doc p. 1110).

**Caveats** (doc pp. 1110 to 1111): no environment constraints (cluster, binary); input uncertainties inflated empirically to reach 3σ compatibility with reference stars, by adding 60 K, 0.1 dex, 0.1 dex in quadrature to GSP-Spec Teff, log g, [M/H], and for GSP-Phot by scaling the MCMC samples with a 50 K factor on Teff keeping correlations; models cover main sequence to the RGB tip only, so red clump stars cannot be told from the lower RGB; masses go down to 0.1 $M_\odot$ but ages below about 0.5 $M_\odot$ are very hard; the GSP-Spec-based results used *preliminary* calibrated parameters, not the ones published.

**Changes from DR3** (doc p. 1111): new mass and age inference, the narrow solar-metallicity prior is removed; model Teff, [M/H], log g, L now published; processing to G < 19; the flag field is new.

- Results: 527 470 860 sources in `ap_xp`, 29 485 468 in `ap_rvs` (doc p. 1192, doc p. 1218). Masses range 0.13 to 10 $M_\odot$, most between 0.5 and 1.5. Against asteroseismology (Serenelli et al. 2017): mass median and MAD 4% and 5%, age 0.1 ± 0.7 Ga for `ap_xp` (doc p. 1195); mass offset just under +5% with MAD 8% for `ap_rvs` (doc pp. 1219 to 1221). Radii against asteroseismic giants: −3% (MAD 2%) for ap_xp, −1% (MAD 4%) for ap_rvs.

![gdr4 doc11 flame distributions](../../../assets/images/gdr4_doc11_flame_distributions.png)
*Fig. 16.43 of the DR4 documentation, p. 1193. Distributions of FLAME L, R, gravitational redshift, M, age and model [M/H] in `ap_xp` (blue) and `ap_rvs` (orange). The age peak near 0 Gyr comes partly from stars outside the modelled phases (red clump, pre-main sequence) getting a mass that is too high.*

![gdr4 doc11 flame mass age astero](../../../assets/images/gdr4_doc11_flame_mass_age_astero.png)
*Fig. 16.48 of the DR4 documentation, p. 1195. FLAME mass (a) and age (b) from `ap_xp` against asteroseismic values for main-sequence and subgiant stars, coloured by metallicity difference. Large [M/H] disagreements drive the outliers.*

Zettels: [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]] and [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]]. Paper: [[DPACP-238_Masses_and_Ages_FLAME]].

### ESP-ELS (16.3.6)
- Identifies seven emission-line classes in XP spectra: Be, Herbig Ae/Be, T Tauri, active M dwarfs, Wolf-Rayet WC and WN, planetary nebulae. Also gives a spectral-type tag (O, B, A, F, G, K, M, UCD, AGBC, WD) used to pick targets for itself and for ESP-HS. G < 18.25 (doc p. 1111).
- Inputs: XP sampled at 120 points per band by SMSgen, only if co-added from more than 10 transits in both bands and integrated S/N > 600; plus GSP-Phot Teff, log g, A0, [Fe/H] unfiltered, to predict the non-emission Hα pEW from a grid of simulations (doc pp. 1112 to 1113).
- Five random forest classifiers (Fig. 16.12):

| Classifier | Task | Training |
|---|---|---|
| RFC1 / RFC2 | spectral-type tag, with / without reddened $M_G$ | synthetic XP for O to UCD, observed XP for WD and AGBC |
| RFC3 | probability that Hα is in emission | synthetic RP 630 to 750 nm with a Gaussian emission added |
| RFC4 | WC, WN, PN, other | observed XP of known WR and PN |
| RFC5 | beStar, HerbigStar, RedDwarfEmStar, TTauri | edge-normalised XP parts plus GSP-Phot APs |

Spectral-type Teff ranges (Table 16.17, doc p. 1112): O 30 000 to 60 000 K, B 10 164 to 30 000, A 7 300 to 10 164, F 6 200 to 7 300, G 5 100 to 6 200, K 3 900 to 5 100, M 2 700 to 3 900, UCD < 2 700 K.

![gdr4 doc11 espels workflow](../../../assets/images/gdr4_doc11_espels_workflow.png)
*Fig. 16.12 of the DR4 documentation, p. 1115. ESP-ELS workflow. RFC4 runs first on every spectrum. Only sources labelled "other" by RFC4 and with RFC3 Hα probability above 0.9 go to RFC5. So a T Tauri or dMe label always requires strong Hα in emission.*

**Hα pEW** (doc pp. 1114 to 1115): linear pseudo-continuum between 646 and 670 nm, then
$$\text{pEW} = \sum_{\text{samples in }[646,670]} \left(1 - F_\text{norm}\right)\Delta\lambda$$
(my addition: the sample width $\Delta\lambda$ to give units of length). Negative pEW means emission.

**Output columns** (doc pp. 1113 to 1114). In `ap_xp`: `ew_espels_halpha`, `ew_espels_halpha_uncertainty`, `ew_espels_halpha_model` (non-ELS reference from GSP-Phot APs), `flags_espels_halpha`, `ew_espels_halpha_probability`, `spectraltype_espels`, `spectraltype_espels_processmode` (0 = RFC1, 1 = RFC2), `flags_espels_spectraltype`. In `ap_emission`: `classprob_espels_wcstar`, `classprob_espels_wnstar`, `classprob_espels_pne`, `classprob_espels_bestar`, `classprob_espels_herbigstar`, `classprob_espels_ttauristar`, `classprob_espels_dmestar`, `classlabel_espels`, `classlabel_espels_mode`, `flags_espels_classlabel`.

| `flags_espels_spectraltype` | Meaning | `flags_espels_classlabel` | Meaning |
|---|---|---|---|
| 1 | p1 > 0.5, p2 ≤ 0.1 | 0 | Δp ≥ 0.8 |
| 2 | p1 > 0.5, p2 ≤ 0.2 | 1 | Δp ≥ 0.6 |
| 3 | p1 > 0.5, p2 ≤ 0.3 | 2 | Δp ≥ 0.4 |
| 4 | p1 > 0.5, p2 ≤ 0.4 | 3 | Δp ≥ 0.2 |
| 5 | p1 ≤ 0.5 | 4 | Δp < 0.2 |
| 6 | type unstable in < 50% of 50 noise realisations | | |
| 0 | golden C-star candidate | | |

- Limitations (doc pp. 1115 to 1116): Hα pEW uncertainties underestimated by a factor ∼2, and they ignore molecular-band blending below 5000 K. The correction is in `ew_espels_halpha_model` but depends on the synthetic spectra and the GSP-Phot APs.
- Changes from DR3 (doc p. 1116): `ew_espels_halpha` is *not* corrected any more (subtract `ew_espels_halpha_model` yourself; `flags_espels_halpha` should always be 0); CSTAR renamed AGBC with golden C-star flag; new WD tag to clean ESP-HS; Hα emitters chosen by RFC3 probability, not by pEW; two separate labelling classifiers.
- Results (doc pp. 1195 to 1196): spectral-type labels for 334 million sources, Hα pEW for 344 million. Precision and recall usually above 60% except O stars (confused with B). Beyond G = 15 the B label degrades: for `flags_espels_spectraltype` < 5 the B label holds 58% of targets with GSP-Phot Teff < 7000 K, often RR Lyrae in SIMBAD.

Paper: [[DPACP-239_Emission-Line_Stars]].

### ESP-HS (16.3.7)
- Stars hotter than 7500 K, with methods different from GSP-Phot and GSP-Spec: Teff, log g, $A_G$, $A_0$, E(BP−RP), $R_0$, [Fe/H], v sin i (doc p. 1116). Minimum-distance fit to A (7000 to 15000 K) and OB (15000 to 50000 K) synthetic libraries.
- Inputs: XP resampled to 40 bins per band, normalised, integrated S/N > 600; RVS added if S/N per bin > 10; $M_G$ when G and parallax exist. Only sources tagged O, B or A by ESP-ELS, excluding emission-line stars except Be. A median flux correction (from Xiang et al. 2022 stars with A0 < 0.2) fixes a Balmer-jump mismatch at 7000 to 12000 K, and XP uncertainties were rescaled up (doc p. 1117).
- Method (doc pp. 1118 to 1119): minimise
$$\chi^2 = \sum_{k=1}^{n}\frac{(F^\text{obs}_k - F^\text{sim}_k)^2}{\sigma_k^2}$$
with $R_0$ grid values 2.5, 3.1, 4.1, 5.1, 5.6. Step 1: Nelder-Mead from 14 starting points (Teff 7500 to 50000 K, log g 3.5 and 4.0, [Fe/H] = 0, $R_0$ = 4.3). Step 2: 50 minimisations on noise-perturbed data; value = mean of the distribution truncated to the 15.87th to 84.13th percentiles, uncertainty = half that range. With RVS, the RVS residuals are added and the residual RV offset and v sin i are fitted.
- Columns in `ap_hot` (doc p. 1117): `teff_esphs`, `logg_esphs`, `feh_esphs`, `azero_esphs`, `ag_esphs`, `av_esphs`, `ebpminrp_esphs`, `ebminv_esphs`, `rzeromag_esphs` ($R_0$ of the curve), `rvmag_esphs` ($R_V$ = `av_esphs`/`ebminv_esphs`; $R_0 \neq R_V$), `vsini_esphs`, `delta_rv_esphs`, `flags_esphs`, `processmode_esphs`, each with `_uncertainty`.
- `flags_esphs`: 0 = no issue and G < 17, eligible for gaia_source; 1 = next best; anything else is a 64-bit bitmask string, treat with great caution (many cool stars mistaken for hot) (doc p. 1118).
- Limitations (doc p. 1119): $R_0$ unreliable at A0 < 0.5; LMC and SMC results unreliable; [Fe/H] has large scatter, especially above 9000 K, where the solution stays near its solar start.
- Changes from DR3: [Fe/H] and $R_0$ now fitted (fixed in DR3); Gordon et al. (2023) curve; bad solutions kept with a flag instead of deleted.
- Results (doc p. 1221): 13 045 699 stars. v sin i only in the BP/RP+RVS modes. Fig. 16.78 shows unphysical structure for flags other than 0 or 1.

![gdr4 doc11 esphs disk](../../../assets/images/gdr4_doc11_esphs_disk.png)
*Fig. 16.79 of the DR4 documentation, p. 1224. ESP-HS stars hotter than 10000 K (flags 0 and 1 only) in Galactic Cartesian coordinates around the Sun. Over-densities follow the Reid et al. (2019) spiral arms and known open clusters. A sanity check that the hot-star sample is real.*

### ESP-CS (16.3.8)
Two products: Ca II IRT activity indices from RVS, and photospheric APs plus mass accretion for T Tauri stars from XP (doc p. 1120).

**RVS activity.** The excess equivalent width against an inactive MARCS template (doc p. 1124):
$$\Delta EW_\text{IRT} \equiv \int_{-\Delta\lambda}^{+\Delta\lambda}\left(r^\text{obs}_\lambda - r^\text{templ}_\lambda\right)d\lambda,\qquad r_\lambda \equiv f_\lambda/f^c_\lambda$$
integrated over ±0.15 nm around each IRT line, after a third-order Chebyshev renormalisation. The template is interpolated in (Teff, log g, [M/H]) from ESP-CS, GSP-Phot or GSP-Spec APs. Uncertainties propagate only pixel noise, not AP errors.

> [!math]- Derivation: from $\Delta EW$ to $R'_\text{IRT}$
> Excess flux at the surface: $F' = F_c\,\Delta EW$ (Eq. 16.41), with $F_c$ the continuum flux per unit wavelength near the IRT, units W m⁻² nm⁻¹, so $F'$ is in W m⁻².
> Normalise by the bolometric surface flux $\sigma T_\text{eff}^4$ (Eq. 16.40):
> $$R'_\text{IRT} \equiv \frac{F'}{\sigma T_\text{eff}^4} = \frac{F_c}{\sigma T_\text{eff}^4}\,\Delta EW$$
> The ratio $F_c/\sigma T_\text{eff}^4$ (units nm⁻¹) is a sixth-order polynomial in Teff fitted to MARCS, $\sum_{i=0}^{6}c_iT_\text{eff}^i$ (Eq. 16.44, coefficients in Table 16.22, doc p. 1125), valid for log g 3.0 to 5.5 and [M/H] −1 to 1. So $R'_\text{IRT}$ is the IRT analogue of $R'_{HK}$: chromospheric line flux as a fraction of the total output, independent of distance.

**XP accretion model** (doc pp. 1120 to 1126): $F_\lambda = (1-f)F_{\text{quiet},\lambda} + fF_{\text{acc},\lambda}$, with the column flux the sum of heated photosphere, post-shock and pre-shock parts. The heated photosphere has $T_{hp} = (3F_\text{acc}/4\sigma)^{1/4}$. Inference with conditional variational autoencoders trained on the HotSpot library (grid: M 0.25 to 1.3 $M_\odot$, $\dot M/f$ $5\times10^{-8}$ to $10^{-4}$ $M_\odot$/yr, f 0.003 to 0.3, Teff 3000 to 7000 K, A0 0 to 10, Table 16.19).

> [!math]- Derivation: accretion luminosity and shock temperature (Eqs. 16.45 to 16.47)
> Gas falls from the truncation radius $R_M \approx 5.5R$. Energy conservation per unit mass from $R_M$ to $R$: $\tfrac12v_s^2 = GM/R - GM/R_M$ (my step), so
> $$v_s = \left(\frac{2GM}{R}\right)^{1/2}\left(1 - \frac{R}{R_M}\right)^{1/2}$$
> All kinetic energy is dissipated at the shock: $L_\text{acc} = \tfrac12\dot Mv_s^2 = \zeta\,G\dot MM/R$ with $\zeta = 1 - R/R_M$ (= 0.82 for $R_M = 5.5R$, my arithmetic).
> Strong-shock jump conditions give $T_s = \tfrac{3}{16}\mu m_H v_s^2/k$.
> With $R$ fixed by $g = GM/R^2$, and $\dot M/f = 8\pi R^2F_\text{acc}/v_s^2$ (Eq. 16.37), the spectrum depends on $\dot M/f$, not on $\dot M$ and $f$ separately.

**Columns** (Table 16.21, doc p. 1123), all in `ap_emission`: `activityindex_t1_espcs` to `_t3_espcs`, same with `_phot` and `_spec` (one per IRT line and per AP set), `activityflux_t1_espcs` etc. for $R'_\text{IRT}$, the combined `activityindex`, `activityflux`, `activityindex_input`; XP side `teff_espcs`, `logg_espcs`, `feh_espcs`, `massaccrrate_espcs` (log $\dot M$), `accrfillfactor_espcs`, `azero_espcs`. Accepted ranges: $\Delta EW_\text{IRT}$ −0.5 to 1.0 nm, $R'_\text{IRT}$ $-10^{-8}$ to $10^{-4}$, log $\dot M$ −11.3 to −4.5 (doc pp. 1126 to 1127).

**Limitation and the CTTS probability** (doc pp. 1127 to 1128): many non-zero accretion rates for stars that are not CTTS. GSP-Phot does not model accretion and returns a hotter Teff for accreting stars; ESP-CS returns the quiet photosphere. So the pair (Teff ESP-CS, Teff GSP-Phot) separates them. The probability is a four-Gaussian fit:
$$p(x,y) = \sum_{k=1}^{4}A_k\exp Q_k(x,y),\quad x = \frac{T^\text{ESP-CS}_\text{eff} - 2600}{2400},\ y = \frac{T^\text{GSP-Phot}_\text{eff} - 2000}{12400}$$
with $Q_k = a_k(x-x_k)^2 + b_k(x-x_k)(y-y_k) + c_k(y-y_k)^2$ and coefficients in Table 16.23. It is not in the tables; no threshold is recommended. See [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]].

- Results (doc pp. 1239 to 1241): RVS activity for 4 024 569 sources; XP APs for 2 947 118, of which 20 992 have $p_\text{CTTS}$ ≥ 0.1. About 84% have relative uncertainty on the combined index below 100%. $\log R'_\text{IRT}$ correlates with $\log R'_{HK}$ (Boro Saikia et al. 2018) with r = 0.65 using ESP-CS APs, 0.34 using GSP-Phot. DR3 to DR4 correlation for ΔW: 0.72, 0.82, 0.83 (ESP-CS, GSP-Phot, GSP-Spec APs). Photospheric Teff of accretors: bias about 3%, scatter about 7% against CASPAR, Manara-PPVII and Gaia-ESO.

![gdr4 doc11 espcs rirt rhk](../../../assets/images/gdr4_doc11_espcs_rirt_rhk.png)
*Fig. 16.98 of the DR4 documentation, p. 1240. Combined $\log R'_\text{IRT}$ against literature $\log R'_{HK}$. Red uses ESP-CS APs, cyan GSP-Phot APs. The same spectra give a much tighter relation with the ESP-CS APs: the template choice, set by Teff, controls the index. Below $\log R'_{HK}\approx -5$ (quiet stars) the scatter is large.*

Zettel: [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]] and [[Stellar activity signals and radial velocity jitter mitigation]].

### ESP-UCD (16.3.9)
- Ultracool dwarfs: spectral type M7 or later, adopted as Teff < 2700 K, but Teff is published up to 3000 K. Main-sequence UCDs have $M_G$ fainter than 13 and G − G_RP redder than ≈ 1.2; young ones (< 10 Myr) can reach $M_G$ ≈ 8 (doc p. 1129).
- Method (doc p. 1133): Teff from a Gaussian Process on RP spectra; youth index from a diffusion map (young UCDs show shallower RP absorption); epoch Teff and Hα pEW from epoch RP spectra reconstructed by weighted ridge regression.
- Inputs include `parallax`, `phot_g_mean_mag`, `phot_rp_mean_mag`, `ruwe`, `ipd_frac_multi_peak`, `ipd_gof_harmonic_amplitude` (doc pp. 1130 to 1131).
- Outputs: `teff_espucd`, `teff_espucd_uncertainty`, `flags_espucd` (0 pristine to 3 poor with contamination), `youthindex_espucd` (0 main-sequence-like, near 1 young ∼10 Myr) (doc p. 1131).
- Processing cuts: ϖ > 0.35 mas, G − G_RP > 1.0, ≥ 15 RP transits, G > 9, plus RP flux-percentile cuts (doc p. 1134). Post-processing keeps most sources only with ϖ ≥ 1.4 mas and astrometric quality cuts.
- Limitations (doc p. 1137): contamination mainly in `flags_espucd` = 3, from reddened dwarfs hotter than 3000 K and a few giants or AGB stars (some LPVs) with bad parallaxes.
- Changes from DR3: Teff up to 3000 K; flags include astrometric indicators; new training set; youth index new; epoch products new.
- Results (doc p. 1198): 1 694 574 sources, 156 880 with Teff < 2700 K (DR3: 94 158). The first selection stage had more than 22 million candidates.

For planet searches around M dwarfs and UCDs see [[Gaia DR4 bottom of the main sequence catalogue gbms, M dwarfs and ultracool dwarfs for planet searches]] and [[Brown dwarf desert between the deuterium and hydrogen burning limits]].

### TGE (16.3.12)
2D total Galactic extinction maps from GSP-Phot A0 of distant tracers, HEALPix levels 6 to 11, plus an "optimum" level-9 map (doc p. 1156). Needs at least 3 tracers per pixel; 4 of 49 152 level-6 pixels fail, all at |b| < 1° (doc p. 1158). A 0.1 mag offset in A0 relative to Planck, inherited from GSP-Phot; do not use at very low latitude towards |l| < 90° (doc p. 1159). Sky coverage 99.4, 73, 26.1 and 7.9% at levels 8, 9, 10, 11 (doc p. 1264).

![gdr4 doc11 tge maps](../../../assets/images/gdr4_doc11_tge_maps.png)
*Fig. 16.20 of the DR4 documentation, p. 1157. TGE median A0 at HEALPix levels 6 to 11. Grey pixels have too few tracers. Above level 9 the map is mostly empty except near the plane and the Magellanic Clouds.*

Zettel: [[Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers]].

### DIB-Spec (16.3.15)
- Measures the DIBs at 862.1 and 864.8 nm in stacked interstellar spectra: stellar component removed with a template built from morphologically similar DIB-free spectra, residuals stacked in 3D bins (doc p. 1179). Method from Gaia Collaboration et al. (2023g).
- Reference sample: 225 041 RVS spectra with S/N > 20, |b| ≥ 65°, σ(V_rad) < 5 km/s. Target sample: 17 330 913 spectra with S/N > 10, |b| < 65°, σ(V_rad) < 5 km/s, ϖ > 0.1 mas, σϖ/ϖ ≤ 30%. 36 925 352 spectra processed, within 10 kpc (doc p. 1180).
- Quality flags QF 0 (best) to 5. Limitations: 55′ bins smooth out small structures; single-component profile fits fail where several clouds overlap (doc p. 1181).
- Changes from FPR: about 37 million spectra (FPR 6 million); HEALPix level 6 binning (FPR level 5).
- Results (doc p. 1272): successful fits in 1 272 139 bins (58%); 245 001 (19%) high quality for λ8621 (`flags8621` ≤ 2), 123 148 (9%) for λ8648 (`flags8648` ≤ 2). Distance reach grew from ∼4 kpc (FPR) to 6 to 8 kpc.

![gdr4 doc11 dib ew8621 plane](../../../assets/images/gdr4_doc11_dib_ew8621_plane.png)
*Fig. 16.126 of the DR4 documentation, p. 1273. Mean EW of the 862.1 nm DIB within |Z| ≤ 100 pc, face-on over a Milky Way sketch. EW grows faster towards the inner Galaxy. Second-quadrant coverage stops near 2 kpc for lack of background stars.*

See [[Diffuse interstellar bands and polycyclic aromatic hydrocarbons]].

### Extragalactic modules (UGC, QSOC, UCA, OA)
Summarised in [[12_Integrated_Extragalactic_Tables]]. Key limits: UGC, disregard redshifts below 0.02 and do not use estimates above 0.4 (doc p. 1140), with caution already above z ≳ 0.35 to 0.4 (doc p. 1144); for QSOC 76.7% of Milliquas-matched sources have |Δz| < 0.1 (doc p. 1155).

## 16.4 Results and validation
Validation was per module (sanity checks, internal, external) and across modules on common sources (doc p. 1182).

### Key counts

| Product | Count | Page |
|---|---|---|
| DSC, Gaia-only / Gaia-IR | 1 791 382 242 / 533 490 385 | 1090 |
| GSP-Phot processed (G < 20) | 1 082 339 439 | 1094 |
| GSP-Phot best library | 998 981 564 | 1182 |
| GSP-Spec `ap_rvs` | almost 35.5 million | 1208 |
| FLAME `ap_xp` / `ap_rvs` | 527 470 860 / 29 485 468 | 1192 |
| ESP-ELS type tags / Hα pEW | 334 million / 344 million | 1195 |
| ESP-HS | 13 045 699 | 1221 |
| ESP-CS RVS / XP / $p_\text{CTTS}$ ≥ 0.1 | 4 024 569 / 2 947 118 / 20 992 | 1239 |
| ESP-UCD / Teff < 2700 K | 1 694 574 / 156 880 | 1198 |
| DIB bins fitted | 1 272 139 | 1272 |

### Astrophysical parameters in gaia_source (16.4.2)
- gaia_source holds about 70% of DR4 sources. It always has DSC probabilities and the GSP-Phot distance; Teff, log g, [M/H], $A_G$, E(BP−RP) come from the "best" module via a decision tree (Fig. 18.7). Very hot and very cool stars take ESP-HS, ESP-CS, ESP-UCD first; FGKM stars take GSP-Spec only if RVS quality and RV error criteria are met (doc pp. 1182 to 1183).
- To know a value in gaia_source came from GSP-Phot: `ap_origin` = ap_xp and `logg` not NULL; from ESP-UCD: `ap_origin` = ap_xp and `logg` NULL (doc p. 1183).
- Counts by origin: 986 223 285 from GSP-Phot, 1 287 066 from GSP-Spec, 3 834 249 from ESP-HS, 719 175 from ESP-UCD (only `flags_espucd` 0 or 1), 73 from ESP-CS. 71 213 ESP-HS entries should have been GSP-Phot (known issue). No quality cuts were applied to the GSP-Phot values. GSP-Spec values in gaia_source are the **non-calibrated** ones. `mh` is [Fe/H] when from `ap_hot` or `ap_emission`, [M/H] when from `ap_xp` or `ap_rvs` (doc p. 1183).
- Zettel: [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]].

### Cross-validation (16.4.13)
Teams compared GSP-Phot vs GSP-Spec ("XP and RVS consistency"), metallicity and evolution parameters across GSP-Phot, GSP-Spec, FLAME ("MetLumRadMasAge"), clusters, hot stars, cool stars, extinction and extragalactic products. Details are in Heiter (2026) and technical notes (doc pp. 1290 to 1292), summarised in [[DPACP-245_Astrophysical_Parameters_Validation]].

## Comparison with DR3

| Item | DR3 | DR4 | Page |
|---|---|---|---|
| APs in gaia_source | GSP-Phot only | consolidated, `ap_origin` | 1061 |
| Modules | MSC included | DIB-Spec and UCA added, MSC dropped | 1062 |
| XP basis | Gauss-Hermite | B-splines | 1080 |
| DSC | ExtraTrees + GMM, WD and binary classes | MLP, three classes | 1081 |
| GSP-Phot | 471 million, G < 19, [M/H] not usable | 1.08 billion, G < 20, [M/H] and [Fe/H] usable, mass added, Huber loss | 1094 |
| GSP-Spec | S/N ≥ 20, grid to 8000 K | S/N ≥ 5, grid to 14000 K, IRT cores masked | 1102 |
| FLAME | solar-metallicity prior | prior removed, G < 19, flags, model params | 1111 |
| ESP-ELS pEW | corrected for cool stars | uncorrected, model given | 1116 |
| ESP-HS | [Fe/H], $R_0$ fixed; bad results deleted | fitted; bad results flagged | 1119 |
| ESP-CS | IRT index only | per-line, three AP sets, $R'_\text{IRT}$, T Tauri accretion | 1128 |
| ESP-UCD | 94 158 with Teff < 2700 K | 1 694 574, Teff to 3000 K, youth index | 1198 |

## Caveats (all listed in the chapter)
- All results assume a single source; quasars, galaxies and binaries get stellar solutions (p. 1061, p. 1095).
- Parallax zero-point and passbands used inside Apsis differ from the public ones (p. 1070).
- GSP-Phot: intervals too small; log g not always consistent with M and R; Magellanic Cloud distances too small; Teff about +100 K, A0 about +0.1 mag (pp. 1094 to 1095, p. 1184).
- GSP-Spec: use `_calib` and flags; Teff bias not negligible; [Cl/Fe] not calibrated; ANN may inherit reference-catalogue biases; gaia_source has uncalibrated values (p. 1104, p. 1183).
- FLAME: no environment; inflated input errors; MS to RGB tip only, red clump confused; ages unreliable below 0.5 $M_\odot$; GSP-Spec flavour used preliminary calibrations (pp. 1110 to 1111).
- ESP-ELS: pEW errors ×2 too small; cool-star blending; B label impure beyond G = 15 (p. 1115, p. 1196).
- ESP-HS: flags other than 0/1 suspect; $R_0$ bad at A0 < 0.5; LMC/SMC bad; [Fe/H] scatter above 9000 K (p. 1119).
- ESP-CS: false-positive accretors; use the CTTS probability; ΔEW errors exclude AP errors (p. 1124, p. 1127).
- ESP-UCD: contamination in flag 3 from reddened dwarfs and giants (p. 1137).
- TGE: 0.1 mag offset; avoid |b| very low towards |l| < 90° (p. 1159).
- DIB-Spec: 55′ resolution; single-component fits (p. 1181).
- Known issue: 71 213 ESP-HS values in gaia_source should be GSP-Phot (p. 1183).

## Using it
All blocks untested; table and column names as printed in the chapter (archive schema `gaiadr4`).

FLAME mass for good-quality inputs, flag A = 0 (pattern from the chapter's own example):
```sql
-- untested
SELECT TOP 1000 source_id, mass_flame, age_flame, radius_flame, lum_flame,
       evolstage_flame, flags_flame
FROM gaiadr4.ap_xp
WHERE flags_flame LIKE '0___'
```

FLAME from RVS parameters with GSP-Spec calibrated inputs:
```sql
-- untested
SELECT r.source_id, r.teff_gspspec_calib, r.logg_gspspec_calib, r.mh_gspspec_calib,
       r.mass_flame_spec, r.age_flame_spec, r.flags_flame_spec, r.flags_gspspec
FROM gaiadr4.ap_rvs AS r
WHERE r.flags_flame_spec LIKE '00__'
```

GS-like cut on calibrated GSP-Spec (Eq. 16.27):
```sql
-- untested
SELECT source_id, teff_gspspec_calib, logg_gspspec_calib, mh_gspspec_calib
FROM gaiadr4.ap_rvs
WHERE (logg_gspspec_calib >= 3.6 OR teff_gspspec_calib >= 4150
       OR (logg_gspspec_calib <= 2.4 AND teff_gspspec_calib >= 3800))
  AND mh_gspspec_calib <= 0.75
```

Where does a gaia_source Teff come from:
```sql
-- untested
SELECT ap_origin, COUNT(*) AS n
FROM gaiadr4.gaia_source
GROUP BY ap_origin
```

Python: re-weight DSC posteriors to a new prior (Eq. 16.14), and the CTTS probability (Eqs. 16.49 to 16.51, coefficients from Table 16.23):
```python
# untested
import numpy as np
PI_D = np.array([0.000989, 0.000198, 0.998813])        # quasar, galaxy, star (Table 16.11)
def reprior(P_d, pi_new):
    w = P_d * np.asarray(pi_new) / PI_D
    return w / w.sum(axis=-1, keepdims=True)

A  = [15.50, 2.95, 1.15, 0.69]
a  = [30.0624, 31.3784, 73.0370, 46.7988]
b  = [56.6045, 4.5170, -13.4161, -44.7717]
c  = [188.2533, 75.4974, 26.9650, 137.6207]
xk = [0.429871, 0.628969, 0.222344, 0.322158]
yk = [0.363931, 0.244400, 0.283076, 0.850872]
def p_ctts(teff_espcs, teff_gspphot):
    x = (teff_espcs - 2600) / 2400
    y = (teff_gspphot - 2000) / 12400
    return sum(A[k] * np.exp(a[k]*(x-xk[k])**2 + b[k]*(x-xk[k])*(y-yk[k]) + c[k]*(y-yk[k])**2)
               for k in range(4))
```
The printed $a_k$ and $c_k$ are positive, so the exponent as written grows away from the centre. Check the sign convention against the CU8 notebook on the DR4 tools page before trusting it (check p. 1127).

## Thesis angle (exoplanets and astrometry)
- **Host mass for an astrometric orbit.** Prefer `mass_flame_spec` (RVS-based, parallax distance) when the host is bright enough for RVS; otherwise `mass_flame`. Check flag C: C = 2 or 3 means M < 0.5 $M_\odot$ and the age is not usable, which is most M-dwarf hosts. Expect mass accuracy of about 5% for FGK main-sequence and subgiant stars (asteroseismic comparison), and remember the input errors were inflated, so the quoted intervals are not purely statistical. See [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]].
- **The single-star assumption bites hardest for your targets.** A host with a massive companion or an unresolved stellar binary has a photocentre wobble and a blended XP spectrum. GSP-Phot and FLAME do not know. Compare with the non-single-star solutions ([[DPACP-238_Masses_and_Ages_FLAME]] also discusses companions) and check `ruwe`.
- **M dwarfs.** GSP-Phot radii and masses for cool dwarfs follow the PARSEC relation by construction (Fig. 16.39). An independent empirical relation, such as the mass-luminosity relation in [[DPACP-234_Mass-Luminosity_Relation]], is a useful cross-check.
- **Activity.** For RV follow-up or jitter estimates, use $R'_\text{IRT}$ from `ap_emission` computed with ESP-CS or GSP-Spec APs (r = 0.65 with $R'_{HK}$ for ESP-CS APs). Strong Hα emitters (ESP-ELS dMe label) are flaring M dwarfs.
- **Young hosts.** `youthindex_espucd` and the T Tauri labels flag very young systems, where planet masses from evolutionary models are most uncertain.
- **Open questions.** How large is the bias in FLAME mass when the host is an unresolved binary? How consistent are `mass_flame` and `mass_gspphot` (two different model grids, BaSTI vs PARSEC) for the same host? Both are testable on the Gaia DR4 planet host sample.

## Points to remember
- Apsis = 14 modules, CU8, 23 tables. The column suffix tells you the module, and gaia_source mixes modules, so always read `ap_origin`.
- All Apsis stellar results assume a single star. Binaries, quasars and galaxies get forced into stellar solutions.
- GSP-Phot: XP plus parallax plus G, forward model through PARSEC, G < 20, about a billion stars. Huber loss with δ = 5 is new. Teff about +100 K too hot, A0 about 0.1 mag too high, error bars too small.
- GSP-Spec: RVS only, about 35.5 million stars, use `_calib` columns, the digit flags and the GS, MQ, HQ cuts. gaia_source carries the uncalibrated values.
- FLAME: L from $M_G + BC_G$, R from Stefan-Boltzmann, $RV_{GR} = gR/c$, M and age from BaSTI. `ap_xp` version (527 million), `ap_rvs` version (29.5 million). Flags ABCD; non-zero is not bad; C = 2 means M < 0.5 $M_\odot$.
- $A_0$ is a curve parameter at 542.9 nm, not $A_V$. Band extinction depends on the star's SED.
- DSC outputs are posteriors under very small quasar and galaxy priors. Re-weight with Eq. 16.14.
- ESP-ELS Hα pEW is uncorrected in DR4; subtract `ew_espels_halpha_model`. Errors are about two times too small.
- ESP-CS gives $R'_\text{IRT}$ activity for 4 million stars; accretion rates need the CTTS probability first.
- ESP-UCD: 1.7 million sources to 3000 K, youth index new.
- Completeness of an AP sample = within-catalogue ratio times the Gaia selection function.

## Questions to check yourself
1. Which two inputs besides the XP spectrum does GSP-Phot use, and why does the absolute flux scale of XP spectra matter?
2. What does the Huber loss change in the GSP-Phot $\chi^2$, and what is $\delta$?
3. How does FLAME get a radius, and which table should you use for a star with a good RVS spectrum?
4. Name three FLAME caveats that matter for an M-dwarf planet host.
5. Why is $A_G$ not a fixed multiple of $A_0$?
6. Write the formula to convert DSC probabilities to a new prior and say where it comes from.
7. What fraction of gaia_source Teff values come from GSP-Phot, and are the GSP-Spec values there calibrated?
8. Where should you not use the TGE map, and what offset does it inherit?
9. Why does SMSgen publish only diagonal errors?
10. How is the ESP-CS CTTS probability built, and why does it work?
11. What does `flags_flame` = '0120' tell you?
12. What changed in `ew_espels_halpha` between DR3 and DR4?

> [!example]- Answers
> 1. The parallax and the G magnitude. The XP flux level fixes $(R/d)^2$, so with an isochrone radius it gives a distance (p. 1071, p. 1093).
> 2. It grows linearly instead of quadratically for large XP residuals, so XP does not swamp parallax and G; δ = 5 (p. 1096).
> 3. L from $M_G + BC_G$, then Stefan-Boltzmann with the input Teff. Use `ap_rvs` (`radius_flame_spec`, calibrated GSP-Spec inputs, parallax distance) (p. 1106).
> 4. Ages unreliable below 0.5 $M_\odot$ (flag C = 2); no binary or cluster constraint; input errors inflated; plus GSP-Phot Teff offsets propagate into R (pp. 1110 to 1111).
> 5. $A_G$ is the extinction curve weighted by the stellar SED over the broad G band, so it depends on Teff and is non-linear in $A_0$ (p. 1073).
> 6. $P^\text{new}_k \propto P^d_k\pi^\text{new}_k/\pi^d_k$, normalised. Bayes: dividing out the old prior leaves the likelihood (p. 1088).
> 7. 986 223 285 from GSP-Phot, by far the majority; GSP-Spec values there are not calibrated (p. 1183).
> 8. Very low latitude towards |l| < 90°; 0.1 mag A0 offset relative to Planck from GSP-Phot (p. 1159).
> 9. More pixels than coefficients, so the pixel covariance is rank deficient and cannot be inverted (p. 1080).
> 10. A four-Gaussian fit to kernel densities of known CTTS (CASPAR) and non-CTTS in the (Teff ESP-CS, Teff GSP-Phot) plane. GSP-Phot reads the accretion UV excess as a hotter photosphere (p. 1127).
> 11. A = 0 good inputs; B = 1 an Apsis input issue; C = 2 mass below 0.5 $M_\odot$, age very uncertain; D = 0 nothing removed (pp. 1108 to 1110).
> 12. It is no longer corrected; subtract `ew_espels_halpha_model` yourself, and `flags_espels_halpha` should be 0 (p. 1113, p. 1116).

## Linked References
- [[Apsis, the fourteen modules that produce Gaia DR4 astrophysical parameters and the tables they fill]]
- [[GSP-Phot, forward modelling of Gaia XP spectra, parallax and G magnitude through PARSEC isochrones]]
- [[GSP-Spec, RVS stellar parameters and abundances with MATISSE-GAUGUIN and the GS, MQ and HQ quality samples]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]]
- [[DSC, the Gaia DR4 discrete source classifier and its posterior class probabilities]]
- [[Base rates in classification, why a 95 percent accurate quasar classifier returns mostly stars]]
- [[Monochromatic extinction A0 versus band extinctions AV and AG in Gaia DR4]]
- [[Total Galactic extinction maps in Gaia DR4, TGE HEALPix A0 from distant tracers]]
- [[Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function]]
- [[Consolidated astrophysical parameters in Gaia DR4 gaia_source and the ap_origin flag]]
- [[ESP-CS accretion rates in Gaia DR4 need the CTTS probability from two temperature scales before they mean accretion]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[Isochrones and isochrone fitting]], [[Bolometric correction and effective temperature]], [[Extinction law and Rv]], [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]]
- [[DPACP-237_Astrophysical_Parameters]], [[DPACP-245_Astrophysical_Parameters_Validation]], [[DPACP-238_Masses_and_Ages_FLAME]], [[DPACP-265_GSP-Spec]], [[DPACP-239_Emission-Line_Stars]], [[DPACP-234_Mass-Luminosity_Relation]]
- [[12_Integrated_Extragalactic_Tables]]
- [[Gaia_DR4_MOC]]

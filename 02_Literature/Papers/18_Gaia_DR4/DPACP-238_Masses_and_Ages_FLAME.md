---
layout: "default"
title: "DPACP-238 Masses and Ages FLAME"
---
# DPACP-238 Masses and Ages FLAME

## Metadata
- **Authors:** O. L. Creevey, L. Casamiquela, Y. Lebreton, C. Ordenovic, F. Thévenin, M. Fouesneau, R. Andrae, C. A. L. Bailer-Jones, F. Pailler, et al.
- **Title:** Stellar masses and ages in Gaia Data Release 4 from the Final Luminosity Age Mass Estimator algorithm
- **Journal:** A&A, 714, A344 (2026), Gaia DR4 special issue
- **Status:** Received 23 May 2026, accepted 1 August 2026
- **PDF:** DR4-DPACP-238-masses-ages-gaiadr4.pdf

> **Source check (2026-12-02, pass 2).** Read the full paper: Abstract and Sect. 1 (pp. 1-2), Sect. 2 on ALGO1, bolometric corrections, ALGO2 and BaSTI models (pp. 2-4), Sect. 3 on Gaia input data and Tables 1-2 (pp. 4-5), Sect. 4 on simulated grid and solar tests with Table 3 (pp. 5-7), Sect. 5 on Gaia Benchmark Stars, asteroseismology, StarHorse and open clusters (pp. 7-10), Sect. 6 on high-velocity stars, low-mass companions and PLATO scvPIC (pp. 10-11), Sect. 7 on uncertainty inflation and expected DR4 precisions (pp. 11-13), Sect. 8 Conclusions (pp. 13-14), and Appendices B-F (pp. 16-18). The derivations marked "(my step)" and the astrometric exoplanet host-mass discussion are added context.

## Executive Summary
The Final Luminosity Age Mass Estimator (FLAME) is the CU8/Apsis module ([[11_Astrophysical_Parameters_Apsis]], [[DPACP-237_Astrophysical_Parameters]]) that turns Gaia atmospheric parameters, photometry and parallaxes into stellar luminosities $L$, radii $R$, gravitational redshift radial-velocity corrections $V_\mathrm{GR}$, masses $M$, ages $\tau$ and evolutionary stages $\epsilon$ (p. 2). In Gaia DR4, FLAME processes roughly 500 million sources using GSP-Phot inputs (published in `ap_xp`) and roughly 30 million sources using GSP-Spec inputs (published in `ap_rvs`), up from ~300 million ($G < 18.25$) and ~6 million ($G < 13$) in DR3 (p. 4).

DR4 replaces the DR3 Levenberg-Marquardt optimiser and narrow solar-metallicity prior with a Java port of the Bayesian MCMC code SPInS over 16.6 million BaSTI evolutionary tracks, introduces input-error inflation, and publishes the fitted model observables (`*_flame_model*`) plus the median log-posterior so users can judge fit quality (pp. 3-4, p. 12). For good inputs, mass accuracy is within 5% with typical precisions peaking at 2-6%, while main-sequence age precisions are 20-40% for solar-like stars, ~20% for 1.2-1.3 $M_\odot$ dwarfs, and >50% below $0.8\,M_\odot$ (p. 14). See [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]] and [[FLAME masses, radii and ages in Gaia DR4 and their validation]].

## 1. Architecture, Method and Models (Sect. 2)

FLAME splits the inference into two separate stages, **ALGO1** (analytical, observational) and **ALGO2** (model-based inference) (p. 2). Separating the stages keeps all passband and model-atmosphere details inside a single bolometric correction $BC$ in ALGO1, lets ALGO2 compare observed $\{L, T_\mathrm{eff}, \log g, [\mathrm{M/H}]\}$ directly against stellar structure equations, and simplifies validation against external observatories.

### 1.1 ALGO1: Luminosity, radius, gravitational redshift and bolometric correction (Sect. 2.1)
ALGO1 computes $L$, $R$ and $V_\mathrm{GR}$ from $G$-band flux $f_G$, distance $d$, $G$-band extinction $A_G$, and atmospheric parameters $\{T_\mathrm{eff}, \log g, [\mathrm{Fe/H}], [\alpha/\mathrm{Fe}]\}$ (Eqs. 1-4, p. 2):
$$M_\mathrm{bol} = G - 5\log_{10} d + 5 - A_G + BC, \qquad M_\mathrm{bol} - M_{\mathrm{bol},\odot} = -2.5\log_{10}\!\left(\frac{L}{L_\odot}\right),$$
$$\frac{R}{R_\odot} = \frac{(L_\star/L_\odot)^{1/2}}{(T_\mathrm{eff}/T_{\mathrm{eff},\odot})^2}, \qquad V_\mathrm{GR} = \frac{GM}{Rc} = \frac{gR}{c},$$
with the IAU 2015 zero point $M_{\mathrm{bol},\odot} = 4.74$ mag. Inside FLAME, $G$ is computed directly from `phot_g_mean_flux` ($f_G$), its uncertainty and the passband zero point for clean error propagation. Uncertainties (median, 16th and 84th percentiles) are propagated in two ways:
- **Bootstrap** for GSP-Spec inputs: $\{T_\mathrm{eff}, \log g, [\mathrm{Fe/H}], [\alpha/\mathrm{Fe}], f_G, d, A_G\}$ are perturbed $N$ times.
- **Direct MCMC propagation** for GSP-Phot inputs: ALGO1 runs directly on the GSP-Phot MCMC samples, preserving inter-parameter correlations (p. 2, p. 5).

**Bolometric correction ($BC$):** evaluated on synthetic atmosphere grids as a function of $(T_\mathrm{eff}, \log g, [\mathrm{Fe/H}], [\alpha/\mathrm{Fe}])$ using MARCS for $T_\mathrm{eff} \in [2500, 8000]$ K and Line-by-Line (LL or A) models for $T_\mathrm{eff} > 8000$ K, matched smoothly at 8000 K (p. 3). The model zero point is anchored to the Sun: in DR3, $M_{G,\odot} = 4.66$ mag gave $BC_{G,\odot} = 0.08 \pm 0.015$ mag; in DR4, this is revised for the DR4 photometric passbands. See [[Bolometric correction and effective temperature]].

> [!math]- Derivation: ALGO1 luminosity, radius error propagation (Eq. 7) and analytical mass-luminosity error scaling
> Starting from $M_\mathrm{bol} = G - 5\log_{10} d + 5 - A_G + BC$ and $M_\mathrm{bol} - M_{\mathrm{bol},\odot} = -2.5\log_{10}(L/L_\odot)$:
> $$\log_{10}\!\left(\frac{L}{L_\odot}\right) = -0.4\,\big(G - 5\log_{10} d + 5 - A_G + BC - M_{\mathrm{bol},\odot}\big). \qquad \text{(my step)}$$
> Taking $R/R_\odot = (L/L_\odot)^{1/2} x^{-2}$ with $x = T_\mathrm{eff}/T_{\mathrm{eff},\odot}$, taking natural logarithms gives (my step):
> $$\ln R = \ln R_\odot + \frac{1}{2}\ln\!\left(\frac{L}{L_\odot}\right) - 2\ln x.$$
> Assuming $L$ and $T_\mathrm{eff}$ errors are uncorrelated and differentiating,
> $$\frac{\mathrm{d}R}{R} = \frac{1}{2}\frac{\mathrm{d}L}{L} - 2\frac{\mathrm{d}x}{x} \implies \frac{\sigma(R)}{R} = \sqrt{\frac{\sigma_L^2}{4L^2} + \frac{4\sigma_x^2}{x^2}}. \qquad \text{(my step; paper Eq. 7 prints } \sigma_L^2/(4L) \text{ for } L=1\,L_\odot \text{)}$$
> Note that Eq. 7 on p. 12 prints $\sqrt{\sigma_L^2/(4L) + 4\sigma_x^2/x^2}$ (missing the square on $L$ in the denominator, which is identical at $L = 1\,L_\odot$ where they evaluate it for a solar-like star).
>
> For a main-sequence mass-luminosity power law $L \propto M^\alpha$ with $\alpha \approx 3$:
> $$\frac{\mathrm{d}L}{L} = \alpha\frac{\mathrm{d}M}{M} \implies \frac{\sigma(M)}{M} \approx \frac{1}{\alpha}\frac{\sigma(L)}{L}. \qquad \text{(my step)}$$
> The paper approximates $\sigma(M) \sim \sqrt{\sigma_L^2/(4L)}$ on p. 12 (corresponding to $\sigma_M/M \approx \frac{1}{2}\sigma_L/L$ at $L = 1\,L_\odot$, giving $0.007$ to $0.035\,M_\odot$ for $\sigma_L = 0.014$ to $0.070\,L_\odot$). In practice, adding $T_\mathrm{eff}$, $\log g$ and $[\mathrm{M/H}]$ constraints in BaSTI tightens $\sigma(M)/M$ to 2-4% when $\sigma(L)/L \approx 7\%$ (pp. 12-13).

### 1.2 ALGO2: Bayesian MCMC inference with SPInS and BaSTI tracks (Sect. 2.2)
ALGO2 infers mass $M$, age $\tau$ and evolutionary stage $\epsilon$ ($\epsilon \in [100, 1600]$, with $\epsilon < 420$ on the main sequence and $\epsilon > 490$ from the base of the red giant branch) from $\{L, [\mathrm{M/H}], T_\mathrm{eff}, \log g\}$ and their symmetrised uncertainties $(\mathrm{p84} - \mathrm{p16})/2$ (p. 3).
- **Solver:** Java port of SPInS (Lebreton & Reese 2020; Casamiquela et al. 2024), using an `emcee`-style affine-invariant MCMC sampler ([[Affine-Invariant Ensemble MCMC with emcee]]) with on-the-fly autocorrelation-time computation and automatic convergence checks. Burn-in is 50% of all model evaluations; outputs are the median, 16th and 84th percentiles, plus the median log-posterior and the four model observables (`teff_flame_model`, `logg_flame_model`, `mh_flame_model`, `lum_flame_model`) (p. 3).
- **Priors:** flat age prior on $[0, 13.8]$ Ga and the Salpeter (1955) initial mass function (p. 3).
- **BaSTI stellar evolution sub-grid** ([[Isochrones and isochrone fitting]]): 16 622 293 models from Hidalgo et al. (2018), spanning $M_0 \in [0.1, 10]\,M_\odot$ (excluding $M > 10\,M_\odot$ from the full BaSTI grid up to $15\,M_\odot$) and $[\mathrm{M/H}] \in [-3.197, +0.45]$ with $\Delta Y/\Delta Z = 1.31$, solar-scaled Caffau et al. (2011) + Lodders (2010) mixture, atomic diffusion of He and metals (except at $[\mathrm{M/H}] = +0.45$, where deep outer convection makes diffusion negligible), convective-core overshooting and mass loss. Only evolutionary phases from the zero-age main sequence (ZAMS) to the tip of the RGB are retained (pp. 3-4).
- **Solar-mixture zero-point shift:** MARCS uses Grevesse et al. (2007), while BaSTI uses Caffau et al. (2011), which is higher by $+0.0976$ dex in overall metallicity. FLAME adds $+0.0976$ dex to input $[\mathrm{M/H}]$ before entering ALGO2 (p. 4).
- **$\alpha$-enhancement rescaling:** rather than interpolating across a second $[\alpha/\mathrm{Fe}] = +0.4$ BaSTI grid, FLAME rescales $[\mathrm{M/H}]$ for the 34 million GSP-Spec stars with non-zero $[\alpha/\mathrm{Fe}]$ using a Salaris-type formula calibrated for the Caffau et al. (2011) mixture (Eqs. 5-6, p. 4):
$$[\mathrm{M/H}]_\alpha \approx [\mathrm{Fe/H}] + 0.76[\alpha/\mathrm{Fe}] \quad \text{(linear)}, \qquad [\mathrm{M/H}]_\alpha \approx [\mathrm{Fe/H}] + 0.208[\alpha/\mathrm{Fe}]^2 + 0.655[\alpha/\mathrm{Fe}] \quad \text{(quadratic, used in DR4)}.$$

### 1.3 Comparison with Gaia DR3

| Aspect | Gaia DR3 | Gaia DR4 | Reference |
|---|---|---|---|
| XP-based sample | ~300M stars ($G < 18.25$), `astrophysical_parameters` | ~500M stars, `ap_xp` | p. 4 |
| RVS-based sample | ~6M stars ($G < 13$), `astrophysical_parameters_supp` | ~30M stars, `ap_rvs` | p. 4 |
| ALGO2 solver | Levenberg-Marquardt (Creevey & Lebreton 2022) | Bayesian MCMC (Java SPInS / `emcee`) | p. 3 |
| Metallicity prior | Narrow solar-metallicity prior | Removed (uses input $[\mathrm{M/H}]$ + $+0.0976$ dex shift + Eq. 6 $\alpha$-rescaling) | pp. 3-4 |
| Input uncertainty inflation | None | GSP-Spec: +60 K, +0.1 dex, +0.1 dex in quadrature; GSP-Phot: MCMC stretch $T = 50$ K | p. 12 |
| Published model observables | Not published | `teff_flame_model*`, `logg_flame_model*`, `mh_flame_model*`, `lum_flame_model*`, median log-posterior | pp. 3-4 |
| GSP-Phot libraries | 4 (MARCS, PHOENIX, A, OB) | 3 (MARCS, A, OB; OB outside FLAME range) | p. 5 |

## 2. Gaia Input Data and Archive Columns (Sect. 3)

FLAME runs source by source using only Gaia inputs, with no knowledge of binarity, cluster membership or non-stellar nature (pp. 4-5).

### Table 1 & Table 2: Inputs and Archive Columns (pp. 4-5)

| Quantity | Description | XP column (`ap_xp`) | RVS column (`ap_rvs`) | XP input | RVS input |
|---|---|---|---|---|---|
| $L$ | Luminosity | `lum_flame` | `lum_flame_spec` | $d$ (GSP-Phot), $G$, $A_G$ (GSP-Phot) | $\varpi$ (bias-corrected), $G$, $A_G$ (GSP-Phot) |
| $R$ | Radius | `radius_flame` | `radius_flame_spec` | $T_{\mathrm{eff},\mathrm{XP}}$ (GSP-Phot best) | $T_{\mathrm{eff},\mathrm{RVS}}$ (GSP-Spec Matisse-Gauguin) |
| $V_\mathrm{GR}$ | Gravitational redshift RV corr. | `gravredshift_flame` | `gravredshift_flame_spec` | $\log g_\mathrm{XP}$ | $\log g_\mathrm{RVS}$ |
| $BC$ | $G$-band bolometric correction | `bc_flame` | `bc_flame_spec` | $T_\mathrm{eff}, \log g, [\mathrm{M/H}]$ (XP) | $T_\mathrm{eff}, \log g, [\mathrm{M/H}], [\alpha/\mathrm{Fe}]$ (RVS) |
| $M$ | Stellar mass | `mass_flame` | `mass_flame_spec` | $\{L, T_\mathrm{eff}, \log g, [\mathrm{M/H}]\}$ | $\{L, T_\mathrm{eff}, \log g, [\mathrm{M/H}]_\alpha\}$ |
| $\tau$ | Stellar age | `age_flame` | `age_flame_spec` | SPInS + BaSTI | SPInS + BaSTI |
| $\epsilon$ | Evolutionary stage | `evolstage_flame` | `evolstage_flame_spec` | SPInS + BaSTI | SPInS + BaSTI |
| $[\mathrm{M/H}]_\mathrm{mod}$ | Model metallicity (new DR4) | `mh_flame_model` | `mh_flame_model_spec` | Posterior median | Posterior median |
| $\log g_\mathrm{mod}$ | Model $\log g$ (new DR4) | `logg_flame_model` | `logg_flame_model_spec` | Posterior median | Posterior median |
| $T_{\mathrm{eff},\mathrm{mod}}$ | Model $T_\mathrm{eff}$ (new DR4) | `teff_flame_model` | `teff_flame_model_spec` | Posterior median | Posterior median |
| $L_\mathrm{mod}$ | Model $L$ (new DR4) | `lum_flame_model` | `lum_flame_model_spec` | Posterior median | Posterior median |

Every parameter has `_lower` (16th percentile) and `_upper` (84th percentile) columns (p. 4). Because RVS spectra (840-870 nm, $R \sim 11\,000$) carry no extinction information, `ap_rvs` FLAME borrows $A_G$ from GSP-Phot and uses $1/\varpi$ (with Lindegren et al. 2021 parallax bias correction) for distance (p. 5). For XP, FLAME processes only the GSP-Phot best-library model (typically MARCS for FGK, A for intermediate temperatures; OB stars lie outside FLAME's validity range). For RVS, FLAME uses the Matisse-Gauguin GSP-Spec parameters, not the ANN ones.

## 3. Validation of the Methodology (Sect. 4)

### 3.1 Simulated data from the BaSTI grid (Sect. 4.1)
FLAME ALGO2 was tested on 372 simulated stars spanning the main sequence, subgiant branch and RGB across all metallicities, both on and between grid nodes, perturbed with Gaussian noise (1-5% in $T_\mathrm{eff}$ and $L$, 0.1 dex in $\log g$ and $[\mathrm{M/H}]$; detailed results shown for 2% in $T_\mathrm{eff}$ and $L$, typical of $G < 14$) (pp. 5-6).
- **Mass recovery:** no systematic offset or trend with $\log g$; scaled residual mean $\mu = 0.12\sigma$ ($0.005\,M_\odot$) and $\sigma = 0.97$ (MAD $0.045\,M_\odot$), with ~68% inside $\pm 1\sigma$ (p. 6).
- **Age recovery:** mean offset $-0.07\sigma$ ($0.0$ Ga) and $\sigma = 0.75$ (MAD $0.3$ Ga), no trend with mass (p. 6).

![gdr4 p238 sim recovery](../../../assets/images/gdr4_p238_sim_recovery.png)
*Fig. 2 of DPACP-238, p. 7. Recovery of true input mass (top) and age (bottom) for 372 simulated stars with 2% errors in $T_\mathrm{eff}$ and $L$ and 0.1 dex in $\log g$ and $[\mathrm{M/H}]$. Left: one-to-one comparisons coloured by $\log g$ (top) and $M$ (bottom). Right: uncertainty-scaled residual histograms showing well-calibrated mass errors ($\sigma = 0.97$) and slightly conservative age errors ($\sigma = 0.75$).*

### 3.2 Solar tests: random vs systematic input errors (Sect. 4.2-4.3, Table 3)
Five hundred Monte Carlo realisations of the Sun were run across precision regimes ($\Sigma_0$ down to $\Sigma_{LTGM2}$) and single-parameter systematic shifts (Table 3, p. 6):

| Case | $\sigma_L$ (%) | $\sigma_{T_\mathrm{eff}}$ (K) | $\sigma_{\log g}$ (dex) | $\sigma_{[\mathrm{M/H}]}$ (dex) | Systematic shift | Retrieved $M$ ($M_\odot$) | Retrieved $\tau$ (Ga) |
|---|---|---|---|---|---|---|---|
| $\Sigma_0$ (best) | 1 | 60 | 0.05 | 0.05 | none | $0.99 \pm 0.05$ | $4.9 \pm 3.1$ |
| $\Sigma_{LTGM}$ | 3 | 120 | 0.15 | 0.15 | none | $0.98 \pm 0.06$ | $6.1 \pm 4.3$ |
| $\Sigma_{LTGM2}$ | 10 | 250 | 0.25 | 0.25 | none | $0.97 \pm 0.06$ | $6.0 \pm 4.4$ |
| $\Sigma_{0,Lp}$ / $\Sigma_{0,Lm}$ | 1 | 60 | 0.05 | 0.05 | $\Delta L = \pm 5\%$ | $1.01 \pm 0.04$ / $0.98 \pm 0.04$ | $4.3 \pm 2.9$ / $5.7 \pm 3.2$ |
| $\Sigma_{0,Tp}$ / $\Sigma_{0,Tm}$ | 1 | 60 | 0.05 | 0.05 | $\Delta T_\mathrm{eff} = \pm 80$ K | $0.99 \pm 0.04$ / $0.99 \pm 0.05$ | $5.0 \pm 3.1$ / $5.1 \pm 3.1$ |
| $\Sigma_{0,Gp}$ / $\Sigma_{0,Gm}$ | 1 | 60 | 0.05 | 0.05 | $\Delta \log g = \pm 0.1$ dex | $1.04 \pm 0.03$ / $0.93 \pm 0.03$ | $1.7 \pm 1.7$ / $10.5 \pm 2.6$ |
| $\Sigma_{0,Mp}$ / $\Sigma_{0,Mm}$ | 1 | 60 | 0.05 | 0.05 | $\Delta [\mathrm{M/H}] = \pm 0.1$ dex | $1.01 \pm 0.04$ / $0.97 \pm 0.04$ | $4.8 \pm 3.1$ / $5.4 \pm 3.1$ |
| $\Sigma_{LTGM,Gp}$ / $\Sigma_{LTGM,Gm}$ | 3 | 120 | 0.15 | 0.15 | $\Delta \log g = \pm 0.1$ dex | $0.99 \pm 0.06$ / $0.96 \pm 0.06$ | $4.8 \pm 4.2$ / $7.4 \pm 4.3$ |

Key finding: with tight formal uncertainties ($\Sigma_0$), a $\pm 0.1$ dex systematic in $\log g$ destroys both mass ($0.93$ to $1.04\,M_\odot$) and age ($10.5$ to $1.7$ Ga), while $[\mathrm{M/H}]$ has the second-largest impact (mainly on mass). When input uncertainties are inflated to realistic values ($\Sigma_{LTGM}$), the same $\pm 0.1$ dex $\log g$ bias is absorbed with much smaller parameter bias. This directly motivates DR4 uncertainty inflation (Sect. 7.1).

## 4. Comparison with External Datasets (Sect. 5)

| Reference sample | N stars | Inputs used | Mass offset (MAD) | Age offset (MAD) | Notes & page |
|---|---|---|---|---|---|
| Gaia Benchmark Stars v3 | 140 (non-RC) | GBS $L, T_\mathrm{eff}, \log g, [\mathrm{Fe/H}]$ | Most within $2\sigma$ of `MassB` | (GBS has no ages) | Radius diff $-0.08\sigma$ ($-0.002\sigma$, $\sigma = 0.003\,R_\odot$); Table C.1 (pp. 7-8) |
| Serenelli+17 (Kepler dwarfs/SG) | ~450 | GDR3 GSP-Spec calibrated | $-3\%$ (11%) | large scatter | Input-driven scatter (p. 8) |
| Serenelli+17 (Kepler dwarfs/SG) | ~450 | Catalogue APs + Vergely+22 $A_V$ | $< +0.01\%$ (3%) | along bisector | Matches asteroseismology (p. 8) |
| APOKASC (Pinsonneault+18 RGB) | ~6 000 | GDR3 GSP-Spec calibrated | $-7\%$ (13%) + mass trend | biased | Tracks crowd on RGB (p. 8) |
| APOKASC (Pinsonneault+18 RGB) | ~6 000 | Catalogue APs + `logg_seis` ($\oplus 0.05$ dex) | $+2\%$ (7%), no trend | along bisector | Confirms input APs cause giant bias (p. 8) |
| StarHorse (Queiroz+23) | 344 767 ($\log g > 3.2$) | Pre-op DR4 GSP-Phot (agreeing APs) | $+3\%$ (5%, FLAME higher) | $-0.16$ Ga (0.75 Ga) for 285 325 with $\Delta M < 10\%$ | Relaxed mass cut: $-0.1$ Ga (MAD 1.0 Ga); RANSAC slope 0.8667, intercept $-0.3934$ (p. 9) |
| Open clusters (NGC 188, 2682, 3532) | $M_G < 4.5$ members | Pre-op DR4 GSP-Phot | not tabulated | Lit / Median / KDE: 6.5/6.6/6.2; 3.7/4.3/4.3; 0.4/1.6/1.5 Ga | Star-by-star, no cluster prior; largest spread in youngest cluster (pp. 9-10) |

![gdr4 p238 asteroseismic](../../../assets/images/gdr4_p238_asteroseismic.png)
*Fig. 4 of DPACP-238, p. 9. FLAME vs asteroseismic masses (left) and ages (right) for Serenelli+17 dwarfs/subgiants (top) and APOKASC RGB giants (bottom). Grey points use GDR3 GSP-Spec inputs; coloured points use the reference catalogue's atmospheric parameters, eliminating the giant mass trend.*

![gdr4 p238 starhorse](../../../assets/images/gdr4_p238_starhorse.png)
*Fig. 5 of DPACP-238, p. 10. Pre-operational DR4 FLAME vs StarHorse masses (left, 344 767 stars with agreeing inputs) and ages (right, 285 325 stars whose masses agree within 10%, coloured by relative mass difference). Orange line is the RANSAC fit (slope 0.8667, intercept $-0.3934$).*

![gdr4 p238 cluster ages](../../../assets/images/gdr4_p238_cluster_ages.png)
*Fig. 6 of DPACP-238, p. 10. Per-star FLAME age histograms and KDEs for NGC 188 (old, lit 6.5 Ga, median 6.6 Ga), NGC 2682 / M67 (intermediate, lit 3.7 Ga, median 4.3 Ga) and NGC 3532 (young, lit 0.4 Ga, median 1.6 Ga), processed independently without cluster constraints.*

## 5. Applications of High Astrophysical Interest (Sect. 6)

- **High-velocity metal-poor stars (Sect. 6.1, 51 stars from Katz et al. 2025):** spectroscopic $T_\mathrm{eff}$, $\log g$, $[\mathrm{Fe/H}]$, $[\alpha/\mathrm{Fe}]$ (assumed errors 100 K, 0.1 dex; Eq. 6 for $[\mathrm{M/H}]$) combined with DR3 parallaxes and extinctions yield an age distribution peaking near 11 Ga, matching the Milky Way halo phase, with a few younger outliers (e.g. Gaia_16 at $1.2 \pm 0.1$ Ga, Gaia_28 at $1.4 \pm 0.2$ Ga) (p. 10, Table E.1 p. 17).
- **Solar-like stars with very low-mass companions (Sect. 6.2, 36 systems from Maxted 2025, including 8 transiting exoplanets):** companions contribute $< 0.1\%$ of V-band flux, so the primary can be modelled as a single star to age-date sub-stellar and low-mass stellar companions. Primary masses agree with Maxted (2025) to a median relative difference of 2% (MAD 3%) (p. 11, Table F.1 p. 18):

| Transiting exoplanet host (Table F.1) | $q$ | $M_\mathrm{comp}$ ($M_\odot$) | FLAME $M_\mathrm{primary}$ ($M_\odot$) | FLAME Age (Ga) |
|---|---|---|---|---|
| CoRoT-1 | 0.001 | 0.001 | $1.206 \pm 0.012$ | $1.7 \pm 0.2$ |
| HAT-P-7 | 0.001 | 0.002 | $1.543 \pm 0.009$ | $2.1 \pm 0.1$ |
| HD 189733 | 0.001 | 0.001 | $0.825 \pm 0.009$ | $4.4 \pm 0.9$ |
| HD 209458 | 0.001 | 0.001 | $1.145 \pm 0.009$ | $2.6 \pm 0.3$ |
| Kepler-1 (TrES-2) | 0.001 | 0.001 | $1.072 \pm 0.008$ | $1.4 \pm 0.3$ |
| WASP-4 | 0.001 | 0.001 | $0.941 \pm 0.010$ | $5.9 \pm 0.8$ |
| WASP-18 | 0.007 | 0.010 | $1.326 \pm 0.009$ | $0.2 \pm 0.1$ |
| WASP-43 | 0.003 | 0.002 | $0.658 \pm 0.014$ | $11.5 \pm 2.3$ |

![gdr4 p238 companion mass age](../../../assets/images/gdr4_p238_companion_mass_age.png)
*Fig. 8 of DPACP-238, p. 11. Companion mass vs FLAME primary age for 36 low-mass companion systems from Maxted (2025), including 8 transiting exoplanets (bottom), coloured by primary mass.*

- **PLATO Input Catalogue scvPIC (Sect. 6.3, 338 stars in Table D.1 at CDS, ~200 benchmark stars from Zwintz et al. 2026):** reprocessed with DR4 FLAME on DR3 GSP-Phot/FLAME inputs to supply homogeneous reference masses and ages ahead of PLATO's planned January 2027 launch (p. 11, p. 16).

## 6. Specifics of Gaia Data and Expected DR4 Uncertainties (Sect. 7)

### 6.1 Inflation of input uncertainties (Sect. 7.1)
Formal S/N-based errors from GSP-Phot and GSP-Spec can be ~10 K in $T_\mathrm{eff}$ and $< 0.03$ dex in $\log g$ and $[\mathrm{M/H}]$, whereas external systematics are ~110 K and 0.1-0.25 dex. Feeding uninflated errors makes $\sigma(BC) \sim 0.001$ mag and biases ALGO2 masses and ages (Sect. 4.3). DR4 inflates inputs differently for the two pipelines (pp. 11-12):
- **GSP-Spec (`ap_rvs`):** adds 60 K, 0.1 dex and 0.1 dex in quadrature to $\sigma(T_\mathrm{eff})$, $\sigma(\log g)$ and $\sigma([\mathrm{M/H}])$ before computing $BC$, propagating through ALGO1 and ALGO2.
- **GSP-Phot (`ap_xp`):** stretches each of the 5D MCMC sample vectors $\{T_\mathrm{eff}, [\mathrm{M/H}], \log g, A_G, d\}$ away from the sample mean by a factor $T/T_\mathrm{eff}$ with $T = 50$ K (empirically tuned so external comparisons fall within $\pm 3\sigma$), preserving all inter-parameter correlations.

### 6.2 Expected uncertainties in $L$, $R$, $M$ and $\tau$ (Sect. 7.2)

| Parameter | Regime | Expected DR4 uncertainty | Dominant driver & page |
|---|---|---|---|
| $L$ | Solar-like, $G = 11$ | 0.5-3% (~1% at $\sigma_{T_\mathrm{eff}} = 50$ K) | $\sigma(T_\mathrm{eff})$ and $\sigma(\log g)$ via $BC$ (p. 12) |
| $L$ | Solar-like, $G = 13$ | 2-4% | Parallax + photometry floor at 2% (p. 12) |
| $L$ | Solar-like, $G = 15$ | 6-7% | Almost flat in $\sigma(\log g)$; parallax/flux dominated (p. 12) |
| $L$ | Solar-like, $G = 17$ | ~35% (constant) | Entirely parallax + photometry dominated (p. 12) |
| $L$ | Nearby M dwarf, $G = 15$ | 1.5-4% (1-2% typical) | Large parallax keeps $\sigma_\varpi/\varpi$ small (p. 12) |
| $R$ | $1\,R_\odot$ star, $G = 11$ / $15$ | $0.02$-$0.07\,R_\odot$ / $0.035$-$0.08\,R_\odot$ (down to 1-2%) | Eq. 7 from $\sigma_L$ and $\sigma_{T_\mathrm{eff}}$ (p. 12) |
| $M$ | 10M pre-op sample ($>90\%$ $G < 17$) | Peaks at 2-6% (mostly $< 10\%$; 2-4% at $\sigma_L/L = 7\%$) | Follows M-L scaling tightened by tracks (pp. 13-14) |
| $\tau$ (MS, $[\mathrm{M/H}] > -0.5$) | $M < 0.8\,M_\odot$ | >50% (clusters near 65-70%) | Slow surface evolution; grid-edge truncation at 13.8 Ga (p. 13) |
| $\tau$ (MS) | Solar-like (~$1\,M_\odot$) | 15-60% (typical 20-40%) | Depends on actual age and input errors (pp. 13-14) |
| $\tau$ (MS) | $1.2$-$1.3\,M_\odot$ | ~20% | Faster $T_\mathrm{eff}, L, \log g$ evolution (p. 13) |
| $\tau$ (evolved, $\epsilon > 420$) | $0.8\,M_\odot$ / higher mass | ~10% / rising to 15-20% | Opposite mass trend to MS (pp. 13-14) |

![gdr4 p238 lum errors](../../../assets/images/gdr4_p238_lum_errors.png)
*Fig. 10 of DPACP-238, p. 12. Predicted relative luminosity uncertainty $\sigma(L)/L$ vs $\sigma(T_\mathrm{eff})$ for solar-like stars at $G = 11$ (blue), 13 (orange) and 15 (black) and a $G = 15$ M dwarf (light grey), comparing $\sigma(\log g) = 0.05$ (dashed) and 0.25 dex (solid).*

![gdr4 p238 mass vs lum err](../../../assets/images/gdr4_p238_mass_vs_lum_err.png)
*Fig. 11 of DPACP-238, p. 13. Relative mass uncertainty $\sigma(M)/M$ vs relative luminosity uncertainty $\sigma(L)/L$ for ~10 million pre-operational stars ($>90\%$ with $G < 17$). Most stars have $\sigma(L)/L < 20$-$30\%$ and $\sigma(M)/M < 10\%$, peaking at 2-6%.*

![gdr4 p238 age uncertainty](../../../assets/images/gdr4_p238_age_uncertainty.png)
*Fig. 12 of DPACP-238, p. 13. Normalised histograms of relative (top) and absolute (bottom) FLAME age uncertainties for main-sequence stars ($[\mathrm{M/H}] > -0.5$) across four FGK mass ranges. Below $0.8\,M_\odot$ relative errors peak around 65-70%.*

## Using it (Appendix B, untested)

High-quality DR4 HR diagram selection using `flags_flame` (Appendix B, p. 16, untested):
```sql
SELECT TOP 10000 ap.lum_flame, ap.teff_gspphot, ap.mass_flame, ap.age_flame,
       ap.teff_flame_model, ap.lum_flame_model
FROM gaiadr4.ap_xp AS ap
INNER JOIN gaiadr4.all_source_astrometry AS ast
  ON ast.source_id = ap.source_id
WHERE ast.random_index_as < 1000000
  AND ap.flags_flame LIKE '0___'
```

Flagging variable stars (eclipsing binaries, RR Lyrae) whose FLAME parameters are unreliable (Appendix B, p. 16, untested):
```sql
SELECT TOP 10000 ap.source_id
FROM gaiadr4.ap_xp AS ap
INNER JOIN gaiadr4.vari_summary AS vs
  ON vs.source_id = ap.source_id
WHERE ap.lum_flame IS NOT NULL
  AND (vs.in_vari_eclipsing_binary = 'True' OR vs.in_vari_rrlyrae = 'True')
```

## Caveats and Known Limitations
- **No post-RGB models:** the BaSTI sub-grid stops at the RGB tip, so red-clump and AGB stars are forced onto RGB tracks and get wrong masses and ages (p. 4, p. 7).
- **Extreme input sensitivity on the RGB:** giant evolutionary tracks crowd in the HRD, so small input offsets in $T_\mathrm{eff}$, $\log g$ or $[\mathrm{M/H}]$ cause large mass and age trends (p. 8).
- **Single-star assumption:** FLAME runs source by source without binary, cluster, pre-main-sequence or non-stellar awareness; unresolved binaries with non-negligible secondaries yield biased $L$, $M$ and $\tau$ (pp. 4-5).
- **Low-mass main-sequence ages:** below $0.8\,M_\odot$, surface observables change too slowly to constrain age (relative errors $>50\%$, clustering near 70%, truncated at the 13.8 Ga grid edge) (p. 13).
- **Residual small uncertainties:** ~1% of the 10 million test stars still have relative age uncertainties $< 5\%$ despite inflation (p. 13).
- **OB stars excluded:** high-mass models ($M > 10\,M_\odot$) and GSP-Phot OB-library stars lie outside the FLAME grid (pp. 4-5).

## Relevance for a thesis
For Gaia DR4 astrometric exoplanet hosts ([[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]]), FLAME provides the default homogeneous host mass (`mass_flame_spec` in `ap_rvs` for bright $G \lesssim 15$ hosts with clean GSP-Spec flags, `mass_flame` in `ap_xp` for fainter hosts), radius (`radius_flame*`) and age (`age_flame*`). Because astrometric companion mass scales as $M_p \propto M_\star^{2/3}$ (for $M_p \ll M_\star$), FLAME's 2-6% mass precision and $< 5\%$ accuracy for main-sequence FGK hosts contribute roughly 1.5-4% to the planet-mass error budget. Concrete thesis workflow:
1. Cross-check `mass_flame_spec` and `mass_flame` against the empirical mass-$M_G$ relation in [[DPACP-234_Mass-Luminosity_Relation]] (especially for M dwarfs where FLAME's nearby-$G=15$ luminosity precision is 1-2%).
2. Inspect `teff_flame_model*`, `logg_flame_model*`, `mh_flame_model*`, `lum_flame_model*` and the log-posterior against the input atmospheric parameters to catch poor fits or post-RGB stars.
3. Filter out eclipsing binaries and pulsators via `vari_summary`, non-single stars via `all_source_flags`, and reject FLAME ages for main-sequence K/M hosts with $M < 0.8\,M_\odot$ (unless a wider solar-type companion exists, as in Maxted 2025).

## Points to remember
- FLAME has two stages: ALGO1 (analytical $L$, $R$, $V_\mathrm{GR}$ using $BC_G$) and ALGO2 (Bayesian MCMC SPInS over 16.6M BaSTI models for $M$, $\tau$, $\epsilon$).
- DR4 covers ~500M stars in `ap_xp` (from GSP-Phot) and ~30M in `ap_rvs` (from GSP-Spec Matisse-Gauguin), both using GSP-Phot $A_G$.
- DR4 removes the DR3 solar-metallicity prior, adds $+0.0976$ dex to align MARCS (Grevesse+07) to BaSTI (Caffau+11), and applies the quadratic Salaris-type $\alpha$-rescaling (Eq. 6) for 34M stars with $[\alpha/\mathrm{Fe}] \neq 0$.
- DR4 publishes model observables (`*_flame_model*`) and median log-posterior to check fit quality.
- Input uncertainties are inflated in DR4: $+60$ K, $+0.1$ dex, $+0.1$ dex in quadrature for GSP-Spec; 5D MCMC stretch with $T = 50$ K for GSP-Phot to preserve correlations.
- Solar tests show a $\pm 0.1$ dex $\log g$ systematic severely biases both $M$ and $\tau$ if formal errors are uninflated, motivating inflation.
- Against asteroseismology, using identical input APs removes the RGB mass trend and gives $< +0.01\%$ (MAD 3%) for dwarfs/subgiants and $+2\%$ (MAD 7%) for giants.
- Pre-op DR4 FLAME vs StarHorse (344 767 stars): $+3\%$ (MAD 5%) in mass, $-0.16$ Ga (MAD 0.75 Ga) in age.
- Expected DR4 precisions: $L$ down to 1% ($G=11$ G star or $G=15$ M dwarf), $R$ down to 1-2%, $M$ peaks at 2-6%, MS $\tau$ is 20-40% (solar-like), ~20% ($1.2$-$1.3\,M_\odot$), $>50\%$ ($< 0.8\,M_\odot$); evolved $\tau$ is 10-20%.
- BaSTI sub-grid covers ZAMS to RGB tip only ($0.1$-$10\,M_\odot$); red-clump and AGB stars are forced onto RGB tracks.

## Questions to check yourself
1. Why is FLAME split into an analytical module (ALGO1) and a model-inference module (ALGO2)?
2. What changed in FLAME between Gaia DR3 and DR4 regarding the solver, metallicity prior, tables and published model columns?
3. Why is a $+0.0976$ dex offset applied to MARCS metallicities before entering the BaSTI grid, and how is $[\alpha/\mathrm{Fe}]$ handled?
4. What does the solar systematic-error test (Table 3) show about $\log g$ bias, and how does uncertainty inflation mitigate it?
5. How are input uncertainties inflated differently for GSP-Spec vs GSP-Phot, and why?
6. What does the APOKASC comparison show about the main source of error in giant star masses and ages?
7. Why is the luminosity precision of a $G = 15$ M dwarf (1.5-4%) much better than that of a $G = 15$ solar-like star (6-7%)?
8. Why are FLAME main-sequence age uncertainties around 20% at $1.25\,M_\odot$ but around 70% below $0.8\,M_\odot$?
9. How does FLAME age-date transiting exoplanets and very low-mass companions in the Maxted (2025) sample?

> [!example]- Answers
> 1. Separating ALGO1 encapsulates all passband and atmosphere-grid complexity into one parameter ($BC$), lets ALGO2 compare physical $\{L, T_\mathrm{eff}, \log g, [\mathrm{M/H}]\}$ directly to stellar structure tracks, and simplifies validation against external surveys (p. 2).
> 2. Solver switched from Levenberg-Marquardt to Bayesian MCMC (Java SPInS); narrow solar-metallicity prior removed; tables moved from `astrophysical_parameters(_supp)` to `ap_xp` and `ap_rvs`; DR4 adds model observables (`teff/logg/mh/lum_flame_model*`) and median log-posterior (pp. 3-4).
> 3. MARCS uses Grevesse et al. (2007) whereas BaSTI uses Caffau et al. (2011), which is $+0.0976$ dex higher; for stars with $[\alpha/\mathrm{Fe}] \neq 0$, FLAME rescales metallicity via $[\mathrm{M/H}]_\alpha \approx [\mathrm{Fe/H}] + 0.208[\alpha/\mathrm{Fe}]^2 + 0.655[\alpha/\mathrm{Fe}]$ (Eq. 6, p. 4).
> 4. With tight errors ($\Sigma_0$), a $\pm 0.1$ dex $\log g$ bias shifts solar mass to $1.04$/$0.93\,M_\odot$ and age to $1.7$/$10.5$ Ga; inflating errors ($\Sigma_{LTGM}$) gives the sampler freedom and reduces the bias to $0.99$/$0.96\,M_\odot$ and $4.8$/$7.4$ Ga (p. 6).
> 5. GSP-Spec adds 60 K, 0.1 dex and 0.1 dex in quadrature before $BC$; GSP-Phot stretches its 5D MCMC samples around their mean by $T/T_\mathrm{eff}$ ($T = 50$ K) to preserve inter-parameter correlations (p. 12).
> 6. Using GDR3 GSP-Spec inputs gives a $-7\%$ mass offset and a mass trend on APOKASC giants, whereas switching to the catalogue's own atmospheric parameters removes the trend ($+2\%$, MAD 7%), proving that small input AP offsets on crowded RGB tracks dominate giant errors (p. 8).
> 7. A $G = 15$ M dwarf is much closer than a $G = 15$ solar-like star, so its parallax is large and its fractional parallax uncertainty $\sigma_\varpi/\varpi$ is much smaller (p. 12).
> 8. Below $0.8\,M_\odot$, surface properties ($T_\mathrm{eff}, L, \log g$) evolve too slowly on the main sequence to constrain age, and posteriors truncate at the 13.8 Ga grid boundary; at $1.2$-$1.3\,M_\odot$, stars evolve rapidly across the HRD (p. 13).
> 9. Because the companion contributes $< 0.1\%$ of the V-band flux, FLAME models the brighter solar-like primary as an isolated star (recovering Maxted 2025 masses to 2%, MAD 3%) and assigns the primary's age to the companion (p. 11).

## Linked References
- [[11_Astrophysical_Parameters_Apsis]]
- [[FLAME masses, radii and ages in Gaia DR4, luminosity from a bolometric correction then BaSTI evolution models]]
- [[FLAME masses, radii and ages in Gaia DR4 and their validation]]
- [[Host star mass from Gaia DR4 Apsis for converting an astrometric orbit into a planet mass]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[DPACP-237_Astrophysical_Parameters]]
- [[DPACP-234_Mass-Luminosity_Relation]]
- [[DPACP-245_Astrophysical_Parameters_Validation]]
- [[DPACP-265_GSP-Spec]]
- [[Isochrones and isochrone fitting]]
- [[Bolometric correction and effective temperature]]
- [[Affine-Invariant Ensemble MCMC with emcee]]
- [[Asteroseismology for stellar mass, radius and age, and why the planet age equals the star age]]
- [[Gaia_DR4_MOC]]

---
layout: "default"
title: "DPACP-248_Brown_Dwarfs_and_Giant_Planets"
---
# DPACP-248 Brown Dwarfs and Giant Planets

## Metadata
- **Authors**: Gaia Collaboration, D. Ségransan, J.-B. Delisle, J. Sahlmann, T. Mazeh, B. Holl, C. Cantero Mitjans, F. Arenou, et al.
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-248), dated 30 November 2026.
- **Status**: Accepted (received 5 October 2026; accepted 27 November 2026).
- **PDF**: DR4-DPACP-248_Brown-Dwarfs_Giant-Planets.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-11 (abstract, intro, merged sample, `strict` selection, dark mass, empirical CMD, T1-T4 Voigt mixture $P_{\rm dark}$ & $C_{\rm bright}$, spectral-type breakdown, Table 3), 11-20 (gold sample, brown dwarf desert, metallicity step, 730 strict `K2A0` triples, mutual inclination PDF, 60 joint astrometry+RVS fits), and 20-27 (known/additional gold-sample planets, four showcase systems: Kepler-1541, PDS 70 e, Gaia-14 b, Gaia DR4 5067447679929532032, conclusions). All counts, boundaries, bootstrap intervals, and table/column names come directly from the PDF.

## Executive Summary
DPACP-248 analyses the merged **150 059-source** catalogue from the Gaia DR4 astrometric exoplanet pipeline ([[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]), introducing stricter orbit-quality filters (`strict`, retaining **117 583** single-Keplerian `K1A0` and **730** two-Keplerian `K2A0` systems) and an empirical, metallicity-conditioned colour-magnitude diagram (CMD) probabilistic classifier ($P_{\rm dark}$, $C_{\rm bright}$) to separate dark substellar companions from equal-flux twin-binary false positives (p. 1, pp. 3-8). Using a high-purity **gold sample of 1 800 companions** ($M_{2,{\rm dark}} < 120\,M_{\rm J}$, $300 \le P < 3000$ d, $d < 200$ pc, $\varpi/\sigma_\varpi > 10$, G9-M1.5 hosts with GSP-Spec metallicities, including **566 giant planets** with $M_2 < 13\,M_{\rm J}$), the paper maps the brown dwarf desert as a broad floor at $\sim 15-35\,M_{\rm J}$ with a density minimum at **$20.2\,[18.9, 22.3]\,M_{\rm J}$** ($1000 q = 25.0$) and a sharp host-metallicity transition at **$23.1 \pm 1.2\,M_{\rm J}$** ($1000 q = 27.6^{+1.1}_{-0.9}$), where median host `[M/H]` drops from **$+0.21$ dex** to **$+0.06$ dex** (KS $p = 2.4 \times 10^{-28}$) (pp. 12-14, Table 5). For the 730 strict triple systems, hierarchical Bayesian deconvolution of mutual inclinations reveals strong alignment at $0^\circ$ for compact triples ($P_2/P_1 < 30$) and a secondary peak near **$45^\circ$** (plus a tentative retrograde peak near **$135^\circ$**) for wider triples ($P_2/P_1 > 30$), matching von Zeipel-Lidov-Kozai (ZLK) migration predictions (pp. 16-17). Four showcase analyses outside the gold sample reveal an inner planet **PDS 70 e** ($9.2^{+1.4}_{-1.1}\,M_{\rm J}$, $P = 865 \pm 26$ d, $a = 1.76$ au), a likely coplanar $\sim 20\,M_{\rm J}$ circumbinary planet **Gaia-14 b**, the reclassification of **Kepler-1541 b** as a likely white dwarf ($0.50\,M_\odot$), and a misaligned retrograde stellar triple (`5067447679929532032`) mimicking a circumbinary brown dwarf (pp. 20-27).

## 1-2. Merged Sample and `strict` Orbit Selection
DPACP-248 starts from the merged original + supplementary exoplanet-pipeline catalogues ([[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery\|DPACP-223]]), selecting `_supp` over the main table for the 771 overlapping sources to obtain **150 059 unique sources**: 135 489 `K1A0` (`OrbitalAlternative`), 9 127 `K1A2` (`OrbitalAlternativeAcceleration`), 4 355 `K1A3` (`OrbitalAlternativeJerk`), and 1 088 `K2A0` (`OrbitalAlternativeMultiple`) (Table 1, p. 3).

Because the main DR4 NSS tables do not publish the BIC values of rejected scan-angle or acceleration models, DPACP-248 publishes complementary validation tables (`nss_orbital_alternative_validation_criteria_k1_a0` and `nss_orbital_alternative_validation_criteria_k2_a0`) containing $\Delta{\rm BIC}_{K0}$, $\Delta{\rm BIC}_{K1}$, `strict` flags, $P_{\rm dark}$, $C_{\rm bright}$, and mutual-inclination posteriors (pp. 3-4, p. 7, p. 17).

| Model | Total merged | `strict` retained | Exact `strict` criteria (Table 2, p. 4) |
| :-- | --: | --: | :-- |
| `K1A0` (`OrbitalAlternative`) | 135 489 | **117 583** (86.8%) | $\varpi/\sigma_\varpi > 5$, $a_s/\sigma_{a_s} > 2$, ${\rm FAP}_0 < 0.01$, $\Delta{\rm BIC}_{K0} > 5$ |
| `K2A0` (`OrbitalAlternativeMultiple`) | 1 088 | **730** (67.1%) | $\varpi/\sigma_\varpi > 5$, $a_{s,j}/\sigma_{a_{s,j}} > 2$, ${\rm FAP}_0, {\rm FAP}_1 < 0.01$, $\Delta{\rm BIC}_{K0} > 20$, $\Delta{\rm BIC}_{K1} > 20$, $N_{\rm vis} \ge 28$, $\|1/P_0 - 1/P_1\| > 0.0015\,{\rm d}^{-1}$, $\sigma_\varpi < 0.04$ mas, valid covariance |

Note that 54 strict `K1A0` orbits hit the $P = 50\,000$ d period grid ceiling with placeholder $\sigma_P = 10^{10}$ d and are excluded from population analyses ($P < 3000$ d) (pp. 3-4).

## 3. Dark Mass and Empirical Metallicity-Conditioned CMD Classification
### 3.1 Photocentric semi-major axis and dark-mass turnover
Astrometry measures only the photocentric orbit $a_{\rm phot}$, which suffers from the classic degeneracy between a dark low-mass companion and a luminous near-equal-mass stellar twin ([[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]).

> [!math]- Derivation: Dark-mass turnover ($M_{2,{\rm dark}}$ vs. $M_{2,{\rm true}}$) and Voigt mixture ($P_{\rm dark}, C_{\rm bright}$)
> **1. Dark-mass degeneracy (Eqs. 1-3, pp. 4-6):**
> Let $q = M_2/M_1$ be the mass ratio and $\ell = F_{G,2}/F_{G,1}$ the $G$-band flux ratio. Define the fractional mass $B = q/(1+q)$ and fractional flux $\beta = \ell/(1+\ell)$. The photocentric semi-major axis and astrometric mass function are
> $$a_{\rm phot} = a|B - \beta|, \qquad f_m \equiv \frac{a_{\rm phot}^3}{P^2} = (M_1 + M_2)|B - \beta|^3.$$
> Solving for $M_2$ under the dark-companion assumption ($\beta = 0$) defines $M_{2,{\rm dark}} \le M_{2,{\rm true}}$. On the main sequence, $L_G \propto M^\alpha$ with $\alpha \sim 3-8$ (my step), so $\ell = q^\alpha < q$ for $q < 1$, implying $\beta < B$ and $\lvert B - \beta\rvert = B - \beta$. As $q$ increases from $0$ toward $1$, $B - \beta$ first rises linearly ($\approx q$), reaches a maximum at intermediate $q$, and then turns over and vanishes as $q \to 1$ ($\ell \to 1 \implies \beta \to B = 1/2$) (my step). Consequently, $M_{2,{\rm dark}}(M_{2,{\rm true}})$ is non-monotonic: a twin binary ($q \approx 1$) collapses back into the planetary $M_{2,{\rm dark}} < 20\,M_{\rm J}$ regime (Fig. 2).
>
> **2. Metallicity-conditioned CMD residual and Voigt mixture (Eqs. 4-6, pp. 6-7):**
> Using Gaia DR4 single stars, DPACP-248 defines an empirical main-sequence ridge $\hat{\mu}(G - G_{\rm RP}, [{\rm M/H}])$ with a linear metallicity correction in each colour bin (using GSP-Spec `[M/H]`, which is independent of CMD photometry) and computes the residual:
> $$\Delta M_G^{\rm cond} = M_G - \hat{\mu}(G - G_{\rm RP}, [{\rm M/H}]).$$
> An unresolved equal-flux twin sits at $\Delta M_G = -2.5\log_{10} 2 = -0.753$ mag at unchanged colour. In each mass tier, the histogram of $x = \Delta M_G^{\rm cond}$ is fitted by two normalised Voigt profiles, $V_d(x)$ (dark) and $V_b(x)$ (bright), with weights $w_d + w_b = 1$:
> $$P_{\rm dark}(x) = \frac{w_d V_d(x)}{w_d V_d(x) + w_b V_b(x)}, \qquad C_{\rm bright}(x_i) = \frac{w_b \int_{x_i}^{x_{\max}} V_b(u)\,du}{\int_{x_i}^{x_{\max}} [w_d V_d(u) + w_b V_b(u)]\,du}.$$
> Here $P_{\rm dark}(x_i)$ is the local posterior probability that source $i$ is dark, while $C_{\rm bright}(x_i)$ is the cumulative bright-binary contamination upper bound for the entire sample at least as faint/dark as $x_i$ ($x \ge x_i$).

![gdr4 p248 dark mass vs true](../../../assets/images/gdr4_p248_dark_mass_vs_true.png)
*Fig. 2 of DPACP-248, p. 6. Dark mass $M_{2,{\rm dark}}$ versus true companion mass $M_{2,{\rm true}}$ for F0V-M4V primaries (Mamajek 2022), showing how luminous equal-mass binaries turn over at $\ell = 0.2-0.8$ and drop back into the planetary $M_{2,{\rm dark}}$ regime.*

### 3.2-3.4 Mass tiers (T1-T4) and spectral-type validity domain
Unlike `nss_masses` (which fits PARSEC isochrones in $(M_{G,0}, G_{\rm BP} - G_{\rm RP})$), DPACP-248 uses $G - G_{\rm RP}$ (more precise than $G_{\rm BP}$ for cool stars) and derives $M_1$ from the empirical dwarf colour sequence (Mamajek 2022) so unresolved companion flux does not bias $M_1$ via $M_G$ (pp. 6-7). Conditioned residuals split into four mass tiers (Fig. 4, pp. 7-8):
- **T1 ($M_{2,{\rm dark}} < 120\,M_{\rm J}$)**: Cleanly separated dark ridge ($\Delta M_G^{\rm cond} \approx 0$, companion brightening $\le 0.014$ mag) and twin peak ($-0.753$ mag). For G9-M1.5 ($N = 4\,493$), $w_d = 0.648$, $w_b = 0.352$; $P_{\rm dark} > 0.90$ ($\Delta M_G^{\rm cond} > -0.27$ mag) gives $C_{\rm bright} = 1.3\%$, and $P_{\rm dark} > 0.50$ ($> -0.42$ mag) gives $C_{\rm bright} = 2.1\%$.
- **T2 ($120 \le M_{2,{\rm dark}} < 240\,M_{\rm J}$)**: Branches remain distinguishable, but companion light begins brightening the dark ridge (up to 0.13 mag at M1.5).
- **T3 ($240 \le M_{2,{\rm dark}} < 516\,M_{\rm J}$)**: Branches merge; CMD cannot separate dark vs. bright companions.
- **T4 ($M_{2,{\rm dark}} \ge 516\,M_{\rm J}$)**: A sharp dark concentration reappears on the single-star ridge near **$M_{2,{\rm dark}} \simeq 0.58\,M_\odot$**, tracing **white-dwarf companions** (much narrower than DR3's $0.6\,M_\odot$ peak).

**Performance by spectral type (Sect. 3.4, Figs. 5-6, pp. 8-9)**:
- **F0-G0** ($0.23 \le G - G_{\rm RP} < 0.44$) and **G0-G9** ($0.44 \le G - G_{\rm RP} < 0.52$): Bright component dominates T1 ($w_b \approx 0.60$) because subgiant turn-off evolution spreads single stars onto the twin sequence; **no** clean $\{P_{\rm dark} > 0.5 \land C_{\rm bright} < 0.1\}$ T1 substellar candidates exist (though G0-G9 yields 577 clean T4 white dwarfs).
- **G9-M1.5** ($0.52 \le G - G_{\rm RP} < 1.02$): **Sweet spot.** Metallicity conditioning cleanly separates the dark and twin sequences across the entire interval, yielding both the gold substellar sample and 1 501 T4 white dwarfs.
- **M1.5-M5.5** ($1.02 \le G - G_{\rm RP} < 1.38$) and **M5.5+** ($\ge 1.38$): No GSP-Spec `[M/H]`; strong metallicity dispersion in visible M-dwarf colours causes the bright component to dominate raw-residual T1 mixtures ($w_b = 0.685$ and $0.718$; max $P_{\rm dark}$ clamped at $0.72$ and $0.82$).

![gdr4 p248 cmd dark bright](../../../assets/images/gdr4_p248_cmd_dark_bright.png)
*Fig. 3 of DPACP-248, p. 7. Left: `K1A0` strict CMD ($N = 48\,481$) with single-star ridge (cyan) and $-0.753$ mag twin sequence (green). Right: G9-M1.5 hosts ($N = 4\,513$) before (top, coloured by `[M/H]`) and after (bottom) GSP-Spec metallicity conditioning, cleanly opening the valley between dark and twin populations.*

### 3.6 Released candidate counts (Table 3, p. 11)
Applying $P_{\rm dark} > 0.5$ and $C_{\rm bright} < 0.1$ produces three released families (with `loose only` adding $500 \le P < 2500$ d):
- **1 016 `Gaia-ASOI`** ($M_{2,{\rm dark}} < 30\,M_{\rm J}$: 751 metallicity-conditioned strict, 138 loose-only, 127 unconditioned; feeding [[DPACP-292_The_Exoplanet_Candidate_Catalogue\|DPACP-292]]).
- **2 092 `Gaia-BDASOI`** ($30 \le M_{2,{\rm dark}} < 100\,M_{\rm J}$: 1 361 conditioned strict, 17 loose, 714 unconditioned).
- **2 625 white-dwarf companion candidates** (T4 strict only, raw residual, clustering at $0.58\,M_\odot$: 1 787 at $G \le 14$ and 838 at $G > 14$).

## 4. The Brown Dwarf Desert and Host Metallicity Transition
### 4.1-4.3 Gold sample and the $23.1\,M_{\rm J}$ metallicity step
The **gold sample** comprises **1 800 companions** around G9-M1.5 hosts ($0.52 \le G - G_{\rm RP} < 1.02$, median $M_1 = 0.774\,M_\odot$) with quality GSP-Spec `[M/H]`, `K1A0` strict, $P_{\rm dark} \ge 0.90$, $C_{\rm bright} < 0.1$, $d < 200$ pc, $\varpi/\sigma_\varpi > 10$, $M_{2,{\rm dark}} < 120\,M_{\rm J}$, and $300 \le P < 3000$ d ($a \approx 0.8-3.7$ au, capturing 97% of companions below $13\,M_{\rm J}$) (pp. 11-14; see [[The brown dwarf desert and host metallicity transition at 23 Jupiter masses in Gaia DR4]] and [[Brown dwarf desert between the deuterium and hydrogen burning limits]]). It holds **566 giant planets** ($< 13\,M_{\rm J}$: 553 new + 13 known), **646** below $23.1\,M_{\rm J}$, **640** in $13-80\,M_{\rm J}$, and **115** inside the $15-35\,M_{\rm J}$ desert floor.

![gdr4 p248 mass period gold](../../../assets/images/gdr4_p248_mass_period_gold.png)
*Fig. 9 of DPACP-248, p. 12. $M_{2,{\rm dark}}$ versus orbital period for 2 553 G9-M1.5 group-A hosts ($d < 200$ pc, $\varpi/\sigma_\varpi > 10$), showing the sparse brown dwarf desert at $\sim 15-35\,M_{\rm J}$ and the giant-planet overdensity at $300-3000$ d.*

| Diagnostic (gold sample, kernel $h = 0.075$ dex) | $M_{2,{\rm dark}}\;[M_{\rm J}]$ | $1000\,q$ |
| :-- | :-- | :-- |
| Companion density minimum | $20.2\;[18.9,\,22.3]$ | $25.0\;[23.7,\,26.6]$ |
| Host `[M/H]` transition | **$23.1\;[21.9,\,24.3]$** | **$27.6\;[26.7,\,28.7]$** |
| `[M/H]` transition after detrending colour/distance | $23.3\;[22.0,\,24.8]$ | - |

*(Table 5 and Sect. 4.3, p. 13.)*

- **Sharp metallicity step (Figs. 10-11)**: Splitting at $23.1\,M_{\rm J}$, companions in $3.9 \le M_{2,{\rm dark}} < 23.1\,M_{\rm J}$ ($N = 545$) orbit distinctly metal-rich stars (median $[{\rm M/H}] = +0.21$ dex, normal fit $\mu = +0.20, \sigma = 0.19$ dex), whereas $23.1 \le M_{2,{\rm dark}} < 120\,M_{\rm J}$ ($N = 1\,154$) orbit near-solar hosts (median $+0.06$ dex, $\mu = +0.05, \sigma = 0.26$ dex; difference $0.156 \pm 0.012$ dex; **KS $D = 0.292$, $p = 2.4 \times 10^{-28}$**). Contrary to earlier RV claims of a metallicity turnover at $4-10\,M_{\rm J}$, hosts remain metal-rich all the way up to $23.1\,M_{\rm J}$ (median $+0.19$ at $3.9-10\,M_{\rm J}$ and $+0.26$ at $10-23.1\,M_{\rm J}$), favouring core-accretion formation up to $\sim 23\,M_{\rm J}$ and gravitational fragmentation/binary formation above it (pp. 13-14).
- **Mass vs. mass-ratio scaling**: Across G0-K9 in the wider substellar sample ($N = 20\,108$, Fig. 7), the density split follows a constant mass ratio **$q_{\rm dip} = 0.0242\,[0.0232, 0.0252]$**, matching the microlensing mass-ratio desert ($0.02 \lesssim q \lesssim 0.05$, Zhang 2025). Exploratory splits on G0-G9 ($N=259$, transition $25.4\,M_{\rm J}$) and F0-G0 ($N=102$, transition $39.0\,M_{\rm J}$) hint at primary-mass scaling $M_{\rm trans} \propto M_1^\beta$ ($\beta \approx 0.6-0.9$) (p. 11, pp. 13-14).

![gdr4 p248 bd desert gold](../../../assets/images/gdr4_p248_bd_desert_gold.png)
*Fig. 10 of DPACP-248, p. 14. Gold sample ($N = 1\,800$) raw (grey) and completeness-corrected (blue) companion counts with smoothed host `[M/H]` (orange/red) versus $M_{2,{\rm dark}}$ (left) and $1000 q$ (right), pinpointing the density minimum at $20.2\,M_{\rm J}$ and metallicity step at $23.1\,M_{\rm J}$.*

![gdr4 p248 mh folded cdf](../../../assets/images/gdr4_p248_mh_folded_cdf.png)
*Fig. 11 of DPACP-248, p. 14. Folded cumulative host-metallicity distribution below ($N = 545$, orange, $\mu = +0.20$) versus above ($N = 1\,154$, red, $\mu = +0.05$) the $23.1\,M_{\rm J}$ transition (KS $D = 0.292$, $p = 2.4 \times 10^{-28}$).*

## 5. Three-Body System Architectures (`K2A0`)
### 5.1-5.3 Mutual inclinations of 730 strict triples and ZLK signatures
For the **730 strict `K2A0` triples**, inner periods span $\sim 1$ d to $1$ yr, outer periods $100$ to $10^4$ d, period ratios $P_2/P_1$ peak at $10-20$, and almost all systems are Hill-stable (Figs. 12-13, pp. 15-16). The mutual inclination $J$ between the inner and outer orbits is given by spherical trigonometry (Eq. 7, p. 16):
$$\cos J = \cos i_1 \cos i_2 + \sin i_1 \sin i_2 \cos(\Omega_2 - \Omega_1).$$
Because astrometry alone leaves each ascending node $\Omega_j$ ambiguous by $\pi$ ($\Omega_j \leftrightarrow \Omega_j + \pi$), $\cos(\Omega_2 - \Omega_1)$ has a sign ambiguity, yielding two equally likely values of $J$ per system. DPACP-248 applies the hierarchical Bayesian Gaussian-mixture deconvolution of Delisle (2026) to reconstruct the population PDF of $J$ and per-system posteriors (`mutual_inclination_posterior`, 180 bins of $1^\circ$) (Fig. 14; see [[Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4]]):
- **Compact triples ($P_2/P_1 < 30$, $N = 343$)**: Strongly aligned near **$J = 0^\circ$** with lower eccentricities ("dynamically cooler").
- **Wide triples ($P_2/P_1 > 30$, $N = 387$)**: Clear secondary peak near **$J \approx 45^\circ$** and a tentative retrograde peak near **$J \approx 135^\circ$**, the hallmark of **von Zeipel-Lidov-Kozai (ZLK) oscillations** combined with tidal friction (Fabrycky & Tremaine 2007).

![gdr4 p248 mutual inclination](../../../assets/images/gdr4_p248_mutual_inclination.png)
*Fig. 14 of DPACP-248, p. 16. Hierarchical Bayesian mutual inclination PDF for all 730 strict `K2A0` triples (top), compact triples ($P_2/P_1 < 30$, middle, tightly aligned), and wide triples ($P_2/P_1 > 30$, bottom, showing the $45^\circ$ and tentative $135^\circ$ ZLK peaks).*

### 5.4 Joint astrometry + RVS fits for 60 `K2A0` + `SB1SB1` triples
For **60** `K2A0` triples that also have double-SB1 (`SB1SB1`) spectroscopic orbits, DPACP-248 runs joint MCMC fits (`kepmodel` + `samsam`) of `EPOCH_ASTROMETRY` and `EPOCH_PARAMETERS_RVS_SINGLE` (filtered to `outlier_status = 0`) (pp. 18-20). Adding RVs breaks the $\pi$ node ambiguity (confirming the alignment and compactness trends unambiguously, Figs. 17-19) and directly measures the photocenter-to-primary scaling factor $\alpha_p = a_{\rm phot}/a_p$, which constrains companion flux ratios $f_F$ versus mass ratios $q$ (Fig. 20).

![gdr4 p248 q vs fluxratio](../../../assets/images/gdr4_p248_q_vs_fluxratio.png)
*Fig. 20 of DPACP-248, p. 20. Companion mass ratio versus flux ratio from joint astrometry + RVS MCMC fits of the 60 `K2A0` + `SB1SB1` triples (inner blue, outer orange), directly breaking the mass-luminosity degeneracy.*

## 6. Known Systems and Four Showcase Analyses
### 6.1 Known and newly discovered planets in transiting systems (Table 7, p. 22)
Of the 1 800 gold-sample companions, **16** match the NASA Exoplanet Archive (13 below $13\,M_{\rm J}$, 3 above $23.1\,M_{\rm J}$, **zero** inside the $13-23.1\,M_{\rm J}$ gap), including outer RV planets **Kepler-94 c** ($i = 112 \pm 5^\circ$) and **TOI-2537 c** ($i = 100 \pm 6^\circ$). Among the 553 new $< 13\,M_{\rm J}$ gold companions, **4** orbit known transiting-planet hosts (**TOI-1260**, **K2-284**, **TOI-1533**, **TIC 390586021**) with astrometric inclinations $i = 88^\circ, 91^\circ, 88^\circ, 96^\circ$, all compatible with coplanarity with the inner transiting planets (pp. 20-22).

### 6.2-6.5 Four showcase systems outside the gold sample
All four were re-fitted with `kepmodel` + `samsam` MCMC (posteriors public on DACE, `doi:10.82180/dace-2t83mb60`) (pp. 20-26):

| System | DR4 `source_id` | Model / data | Key derived parameters | Scientific takeaway |
| :-- | :-- | :-- | :-- | :-- |
| **Kepler-1541** (Sect. 6.2, Table 8) | KOI-4024 | Astrometry-only (`K1A0`), $d = 417$ pc | $P = 8.4069$ d (matches Kepler transit), $a_0 = 81\,\mu{\rm as}$, $i = 88.0^\circ$, $M_{2,{\rm dark}} = 0.50\,[0.38, 0.74]\,M_\odot$; on single-star ridge ($P_{\rm dark} = 0.928$, $C_{\rm bright} = 0.0044$) | Reclassifies validated Earth-sized planet Kepler-1541 b as a likely **white dwarf** companion (corroborated by SB1 $K = 39.2\,{\rm km\,s}^{-1}$ in DPACP-292) |
| **PDS 70 e** (Sect. 6.3, Table 9) | `6110141563309613056` | Astrometry-only + archival HARPS CCFs; $d = 113.2$ pc, age 5.4 Myr | $P = 865 \pm 26$ d, $a_0 = 140^{+20}_{-16}\,\mu{\rm as}$, $a = 1.76 \pm 0.04$ au, $e = 0.39^{+0.22}_{-0.20}$, $i = 121.2^{+13.4}_{-10.0}{}^\circ$, **$M_2 = 9.2^{+1.4}_{-1.1}\,M_{\rm J}$** | Third confirmed giant planet inside PDS 70's transition-disc cavity (with b at 20.8 au, c at 34.1 au); pre-MS star sits above twin sequence ($P_{\rm dark} = 0.04$ invalid), so HARPS CCFs (Fig. 24) rule out a $\ge 20\%$ flux twin; mutual inclination with outer disc $J = 15.5^\circ$ or $109.4^\circ$ |
| **Gaia-14 b** / HD 224810 (Sect. 6.4, Table 10) | `2421123474787861120` | Joint `K2A0` astrometry + RVS ($G = 8.83$, subgiant $\log g = 4.21$, `[M/H]` $= +0.15$) | Inner M dwarf: $P = 34.544$ d, $M = 0.335\,M_\odot$, $f_F = 0.007$. Outer planet: $P = 1344^{+67}_{-42}$ d, **$M = 0.0194^{+0.0038}_{-0.0023}\,M_\odot$ ($\sim 20\,M_{\rm J}$)**, $f_F = 0.0015$, **$J = 5.1^{+3.3}_{-2.5}{}^\circ$** | Confirmed nearly coplanar **circumbinary giant planet** around a solar-type + M-dwarf binary; RVS breaks both the node degeneracy and flux-ratio degeneracy (over-luminous on CMD only because host is a metal-rich subgiant) |
| **Gaia DR4 `5067447679929532032`** (Sect. 6.5, Table 11) | `5067447679929532032` | Joint `K2A0` astrometry + RVS ($G = 12.67$) | Inner M dwarf: $P = 10.110$ d, $M = 0.191\,M_\odot$. Outer: $P = 894.1$ d, $e = 0.695$, **$J = 138.2^{+6.7}_{-6.4}{}^\circ$** (retrograde) | **Cautionary impostor**: naive dark assumption gives a $44\,M_{\rm J}$ circumbinary BD, but joint RVS + CMD reveal a luminous outer star in a misaligned retrograde triple |

![gdr4 p248 pds70 harps ccf](../../../assets/images/gdr4_p248_pds70_harps_ccf.png)
*Fig. 24 of DPACP-248, p. 23. Archival HARPS CCF test for PDS 70: median CCF at RV minimum (2018, left) vs. line crossing (2020, centre) and their residual (right), ruling out an equal-flux twin (red dashed) or even a 20%-flux stellar secondary (blue dotted) and confirming the planetary nature of PDS 70 e.*

## Using it
*(Both snippets below are **untested** and use only table and column names explicitly printed in DPACP-248.)*

### ADQL: Query the DPACP-248 complementary validation tables
```sql
-- Untested ADQL query using complementary table names from Sects. 3.3 and 5.3
-- (Verify exact column names in the Gaia DR4 archive schema for these tables)
SELECT
    k1.source_id,
    o.period,
    o.semi_major_axis,
    o.parallax,
    o.eccentricity,
    o.inclination
FROM gaiadr4.nss_orbital_alternative_validation_criteria_k1_a0 AS k1
JOIN gaiadr4.nss_two_body_orbit AS o
  ON k1.source_id = o.source_id
WHERE o.solution_type = 'OrbitalAlternative'
  AND o.period BETWEEN 300.0 AND 3000.0
  AND o.parallax > 5.0
  AND o.parallax / o.parallax_error > 10.0
```

### Python: Compute $P_{\rm dark}$ and $\cos J$ for the two node orientations (Eqs. 5, 7)
```python
# Untested Python helper implementing DPACP-248 Eqs. 5 and 7
import numpy as np

def mutual_inclination_pair(i1_deg, i2_deg, om1_deg, om2_deg):
    i1, i2 = np.radians(i1_deg), np.radians(i2_deg)
    d_om = np.radians(om2_deg - om1_deg)
    cos_j_plus = np.cos(i1) * np.cos(i2) + np.sin(i1) * np.sin(i2) * np.cos(d_om)
    cos_j_minus = np.cos(i1) * np.cos(i2) - np.sin(i1) * np.sin(i2) * np.cos(d_om)
    j1 = np.degrees(np.arccos(np.clip(cos_j_plus, -1.0, 1.0)))
    j2 = np.degrees(np.arccos(np.clip(cos_j_minus, -1.0, 1.0)))
    return min(j1, j2), max(j1, j2)
```

## Caveats and Known Limitations
- **CMD validity domain**: Metallicity-conditioned CMD classification works cleanly only for G9-M1.5 dwarfs with quality GSP-Spec `[M/H]`. It fails for F0-G9 turnoff/subgiant stars (like Gaia-14), young pre-MS stars (like PDS 70), and M1.5-M9 dwarfs where visible colours depend strongly on metallicity (pp. 8-9, pp. 21, 25).
- **Eccentricity precision in the planetary regime**: Median formal $\sigma_e = 0.17$ below $23.1\,M_{\rm J}$ (vs. $0.02$ above), preventing a decisive eccentricity test across the brown dwarf desert without RV follow-up (pp. 14-15).
- **Completeness below $3-4\,M_{\rm J}$**: First-order completeness drops below 0.2 below $3\,M_{\rm J}$ (and to $\sim 0.01$ at $1\,M_{\rm J}$), making counts and metallicity trends below $\sim 4\,M_{\rm J}$ noisy (p. 13).
- **GSP-Spec residual trends**: Calibrated GSP-Spec `[M/H]` retains a small colour offset and distance trend for K6-M1.5 dwarfs, though detrending leaves the metallicity transition unchanged at $23.3\,[22.0, 24.8]\,M_{\rm J}$ (p. 13).
- **Period grid boundary fits**: 54 strict `K1A0` orbits pile up at $P = 50\,000$ d with $\sigma_P = 10^{10}$ d (pp. 3-4).
- **Integrated photometry ambiguity in triples**: In three-body systems (`K2A0`), a CMD flux excess cannot be attributed uniquely to the inner or outer companion; joint astrometry + RVs are required (illustrated by Gaia-14 vs. `5067447679929532032`) (pp. 24-27).

## Relevance for a Thesis
DPACP-248 supplies both a ready-to-use methodology (`strict` cuts, $P_{\rm dark}$, $C_{\rm bright}$, `kepmodel` + `samsam`, public DACE posteriors) and three high-impact thesis projects:
1. **Mass vs. mass-ratio scaling of the brown dwarf desert**: Cross-match the F0-G9 and M1.5-M9 `K1A0` strict samples with external spectroscopic metallicities (APOGEE, GALAH, HARPS, CARMENES) to test whether the $23.1\,M_{\rm J}$ metallicity transition is fixed in companion mass $M_2$ or in mass ratio $q \simeq 0.025$.
2. **Eccentricity across the $23.1\,M_{\rm J}$ boundary**: Combine DR4 `epoch_astrometry` with archival RVs for the 545 gold-sample planets ($3.9-23.1\,M_{\rm J}$) to cut $\sigma_e$ from 0.17 to $< 0.03$ and test core accretion vs. disc instability.
3. **3D architectures and ZLK dynamics**: Perform N-body stability and ZLK modelling on the 730 strict `K2A0` triples in `nss_orbital_alternative_validation_criteria_k2_a0` and check the four new outer giant planets in transiting systems (TOI-1260, K2-284, TOI-1533, TIC 390586021).

## Points to Remember
- DPACP-248 merges main + `_supp` exoplanet-pipeline tables (150 059 unique sources) and applies `strict` quality cuts leaving **117 583 `K1A0`** and **730 `K2A0`** orbits (pp. 3-4).
- Dark mass $M_{2,{\rm dark}}(M_{2,{\rm true}})$ is non-monotonic because $B - \beta \to 0$ as $q \to 1$, causing equal-mass twin binaries to mimic planets (pp. 4-6).
- Conditioning $M_G(G - G_{\rm RP})$ on GSP-Spec `[M/H]` cleanly separates the single-star ridge from the $-0.753$ mag twin sequence across G9-M1.5 ($0.52 \le G - G_{\rm RP} < 1.02$) (pp. 6-7).
- Voigt-mixture fitting yields local dark probability $P_{\rm dark}$ and cumulative bright-contamination bound $C_{\rm bright}$, producing **1 016 `Gaia-ASOI`**, **2 092 `Gaia-BDASOI`**, and **2 625 white-dwarf companion candidates** near $0.58\,M_\odot$ (pp. 7-11).
- The **1 800-companion gold sample** ($P_{\rm dark} \ge 0.90$, $C_{\rm bright} < 0.1$, $300 \le P < 3000$ d, $d < 200$ pc, $\varpi/\sigma_\varpi > 10$, G9-M1.5) includes **566 giant planets** ($< 13\,M_{\rm J}$, 553 new) (pp. 12-13, 20).
- In the gold sample, the brown dwarf desert has a density minimum at **$20.2\,M_{\rm J}$** ($1000 q = 25.0$) and a sharp host-metallicity drop at **$23.1 \pm 1.2\,M_{\rm J}$** ($1000 q = 27.6$) (p. 13).
- Median host `[M/H]` drops from **$+0.21$ dex** ($3.9-23.1\,M_{\rm J}$) to **$+0.06$ dex** ($23.1-120\,M_{\rm J}$, KS $p = 2.4 \times 10^{-28}$), staying metal-rich all the way up to $23.1\,M_{\rm J}$ (pp. 13-14).
- Hierarchical Bayesian mutual-inclination deconvolution of 730 strict `K2A0` triples shows tight $0^\circ$ alignment for compact triples ($P_2/P_1 < 30$) and ZLK peaks near **$45^\circ$** and **$135^\circ$** for wide triples ($P_2/P_1 > 30$) (pp. 16-17).
- Joint `EPOCH_ASTROMETRY` + RVS MCMC fits of 60 `K2A0` + `SB1SB1` triples break the $\pi$ node ambiguity and measure mass ratio vs. flux ratio directly (pp. 18-20).
- Four showcases: **PDS 70 e** ($9.2\,M_{\rm J}$, $P = 865$ d, confirmed dark by HARPS CCFs), **Gaia-14 b** (coplanar $\sim 20\,M_{\rm J}$ circumbinary planet), **Kepler-1541** (likely $0.50\,M_\odot$ WD), and `5067447679929532032` (retrograde luminous triple impostor) (pp. 20-27).

## Questions to Check Yourself
1. Why is $M_{2,{\rm dark}}(M_{2,{\rm true}})$ non-monotonic for main-sequence stars, and how does metallicity conditioning of the $(M_G, G - G_{\rm RP})$ CMD separate dark companions from twins?
2. What is the conceptual difference between $P_{\rm dark}(x_i)$ and $C_{\rm bright}(x_i)$ in Eqs. 5 and 6?
3. Why does the metallicity-conditioned CMD classifier work cleanly for G9-M1.5 dwarfs but fail for F0-G9 and M1.5-M9 hosts?
4. What are the four mass tiers (T1-T4) in Fig. 4, and what astrophysical population reappears on the single-star ridge in T4?
5. What are the two empirical markers of the brown dwarf desert in the 1 800-companion gold sample, and at what exact masses and mass ratios do they occur?
6. How does the gold-sample host-metallicity trend between $3.9$ and $23.1\,M_{\rm J}$ challenge earlier RV-based claims of a planet-formation boundary at $4-10\,M_{\rm J}$?
7. Why does astrometry alone leave a two-fold ambiguity in the mutual inclination $J$ of a triple system, and how do the hierarchical Bayesian method and joint RVS fits each handle it?
8. What dynamical mechanism explains the secondary peaks at $45^\circ$ and $135^\circ$ in the mutual inclination PDF of wide ($P_2/P_1 > 30$) triples?
9. Why could the CMD classification not be applied to PDS 70 e (despite its K7 spectral type), and how was the twin-binary hypothesis ruled out?
10. Why is Gaia-14 over-luminous on the CMD even though both of its companions are dark ($f_F < 0.01$), and how does it contrast with `5067447679929532032`?

> [!example]- Answers
> 1. Because $L_G \propto M^\alpha$ ($\alpha \sim 3-8$), as $q \to 1$ the fractional flux $\beta$ catches up to the fractional mass $B$, driving $a_{\rm phot} = a\lvert B-\beta\rvert \to 0$ and collapsing twins into the planetary $M_{2,{\rm dark}}$ regime. Conditioning $M_G$ on spectroscopic GSP-Spec `[M/H]` removes metallicity scatter and opens a clean valley between the single-star ridge and the $-0.753$ mag twin sequence (pp. 4-7).
> 2. $P_{\rm dark}(x_i)$ is the local posterior probability that a single source at residual $x_i$ belongs to the dark Voigt component, whereas $C_{\rm bright}(x_i)$ is the integrated cumulative fraction of bright-component systems in the entire dark-side tail $x \ge x_i$ (p. 7).
> 3. For F0-G9 hosts, subgiant turn-off evolution spreads single stars upward onto the twin sequence; for M1.5-M9 dwarfs, GSP-Spec `[M/H]` is unavailable and strong metallicity dispersion in visible colours broadens the main sequence (pp. 8-9).
> 4. T1 ($< 120\,M_{\rm J}$, separated dark/bright), T2 ($120-240\,M_{\rm J}$, dark ridge brightens), T3 ($240-516\,M_{\rm J}$, branches merge), and T4 ($\ge 516\,M_{\rm J}$), where a sharp white-dwarf companion population reappears on the single-star ridge near $0.58\,M_\odot$ (pp. 7-8).
> 5. Companion density minimum at $20.2\,[18.9, 22.3]\,M_{\rm J}$ ($1000 q = 25.0$) and sharp host `[M/H]` transition at $23.1\,[21.9, 24.3]\,M_{\rm J}$ ($1000 q = 27.6$) (p. 13, Table 5).
> 6. Gold-sample hosts stay metal-rich all the way up to $23.1\,M_{\rm J}$ (median $+0.19$ at $3.9-10\,M_{\rm J}$, $+0.26$ at $10-23.1\,M_{\rm J}$) before dropping sharply to $+0.06$ dex above $23.1\,M_{\rm J}$ (KS $p = 2.4 \times 10^{-28}$), pushing the metal-rich giant-planet regime up to $\sim 23\,M_{\rm J}$ (pp. 13-14).
> 7. Astrometry determines each ascending node $\Omega_j$ only modulo $\pi$, flipping the sign of $\cos(\Omega_2 - \Omega_1)$ in $\cos J$. The hierarchical Bayesian method deconvolves the population PDF across all 730 systems statistically, while joint RVS fits break the $\pi$ ambiguity directly for each of the 60 `SB1SB1` triples (pp. 16-20).
> 8. von Zeipel-Lidov-Kozai (ZLK) oscillations coupled with tidal friction pile misaligned wide triples up near the critical ZLK inclinations ($\sim 40^\circ-45^\circ$ prograde and $\sim 135^\circ$ retrograde) (pp. 16-17).
> 9. PDS 70 is a 5.4 Myr pre-main-sequence T Tauri star sitting above the equal-flux twin sequence (making its nominal $P_{\rm dark} = 0.04$ invalid). Comparing archival HARPS CCFs at predicted RV minimum (2018) vs. line crossing (2020) ruled out any secondary contributing $\ge 20\%$ of the primary's flux (pp. 21-23).
> 10. Gaia-14's primary is a metal-rich subgiant ($\log g = 4.21$, `[M/H]` $= +0.15$), and joint astrometry+RVS confirms both companions are dark ($f_F < 0.01$, nearly coplanar $J = 5.1^\circ$); in `5067447679929532032`, joint RVS reveals a luminous outer star in a retrograde ($J = 138.2^\circ$) triple mimicking a $44\,M_{\rm J}$ circumbinary brown dwarf (pp. 24-26).

## Linked References
- [[Gaia_DR4_MOC]]
- [[07_Non-Single_Stars]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[DPACP-223_Astrometric_orbit_determination_for_exoplanet_discovery]]
- [[DPACP-216_Astrometric_Binaries]]
- [[Brown dwarf desert between the deuterium and hydrogen burning limits]]
- [[The brown dwarf desert and host metallicity transition at 23 Jupiter masses in Gaia DR4]]
- [[Mutual inclinations of triple systems and von Zeipel-Lidov-Kozai peaks in Gaia DR4]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[How the Gaia DR4 exoplanet candidate catalogue is built and vetted]]
- 2026-12-07 Exoplanets L20 (Prof. Piotto)
- [[Candidate versus confirmed exoplanets and the 13 Jupiter-mass boundary in Gaia DR4]]
- [[Gaia astrometric planets on edge-on orbits as PLATO targets for inner transiting planets]]

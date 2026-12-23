---
layout: "default"
title: "DPACP-256_Transiting_Planets"
---
# DPACP-256 Transiting Planets

## Metadata
- **Authors**: A. Binnenfeld, S. Zucker, T. Mazeh, Y. Damerdji, M. Audard, C. Chaudet, N. Chornay, B. Holl, G. Jevardat de Fombelle, N. Mowlavi, L. Rimoldini, K. Nienartowicz, P. Gavras, P. García-Lario, D. W. Evans, M. Riello, S. Shahaf, R. I. Anderson, and L. Eyer (20 authors).
- **Journal / ID**: Astronomy & Astrophysics, Gaia DR4 special issue, manuscript `output` (DPACP-256), dated 1 December 2026.
- **Status**: Accepted (received 26 August 2026; accepted 29 November 2026).
- **PDF**: DR4-DPACP-256-Transiting_planets.pdf

> **Source check (2026-12-02, pass 2).** Read pages 1-12 (entire main text: Sects. 1-7) and 15-16 (Appendices A and B). All counts, medians, recovery fractions, RV fit parameters, column names, and equations come directly from the PDF.

## Executive Summary
DPACP-256 presents the Gaia DR4 transiting-planet search in 66 months (July 2014 to January 2020) of sparse, irregular $G$, $G_{\rm BP}$, and $G_{\rm RP}$ epoch photometry averaging ~70 field-of-view (FoV) observations per source (p. 2). Starting from 7 185 sources pre-selected by the Gaia DR4 XGBoost variability classifier, the team runs a joint three-band `SparseBLS` period search ($P \in [0.5, 100]$ d, $G < 15$ mag for new candidates) followed by visual vetting and Gaia RVS plus TESS cross-checks (pp. 2-4). The full analysis sample holds **1 239 sources**: **436** in the known-planet reference group (including 232 training-reference hosts absent from the official transit table), **355** previously reported transit-like sources (346 TESS-associated and 9 Gaia DR3 transit candidates), and **448** unmatched sources, of which **86** are excluded during vetting, leaving **362** new transit-like candidates (p. 1, p. 4). The published archive table `gaiadr4.vari_planetary_transit` contains **1 007** sources (all 1 239 minus the 232 absent reference hosts) (p. 4). Among the 362 retained new candidates, **155** (> 40% of the 358 inspected in TESS) show repeated transit-like dimming in TESS apertures, with **52** matching the Gaia period within 0.1% and **42** passing a nominal transit timing-window check (p. 10).

## 1. Introduction and Context
Transit photometry directly constrains planetary radius and orbital geometry, but detections always depend on cadence, angular resolution, blending, and survey selection (pp. 1-2). Unlike dedicated transit missions (Kepler, K2, TESS, CoRoT), Gaia observes with sparse, irregular timing set by its astrometric scanning law. Its strengths are all-sky coverage, a 66-month baseline from July 2014 to January 2020, high angular resolution compared to wide-field transit surveys, and detailed source-environment diagnostics (p. 2).

The historical precedent is Hipparcos, whose archival sparse photometry recovered transits of HD 209458 b and sharpened its orbital period via the longer baseline (Robichon & Arenou 2000) (p. 2). In Gaia DR3, the feasibility of transit discovery was proved by Gaia-1b and Gaia-2b (Panahi et al. 2022b; Eyer et al. 2023), alongside eclipsing-binary catalogues (Mowlavi et al. 2023) and Gaia-TESS synergy studies (Panahi et al. 2022a). DR4 extends the photometric time series to 66 months (~70 FoV epochs on average), allowing a systematic population study across three samples: known planets, previously reported candidates, and new detections (p. 2).

## 2. Methods
The pipeline adapts Panahi et al. (2022b) to DR4: (1) build a training set of known transiting planets detectable in Gaia, (2) pre-select transit-like light curves with the CU7 supervised variability classifier (see [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]), (3) run a joint three-band `SparseBLS` period search, (4) visually vet and cross-match against external catalogues, and (5) validate with Gaia RVS epoch radial velocities and TESS photometry (pp. 2-4; see also [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]]).

Calibrated DR4 epoch photometry in $G$, $G_{\rm BP}$, and $G_{\rm RP}$ is normalized and combined onto a common scale to triple the effective number of measurements, under the first-order approximation that planetary transits are achromatic ([[Mandel-Agol analytical transit light curve model]]) (p. 2). Separate per-band depths are measured afterward for chromatic vetting. New candidates are restricted to $G < 15$ mag for photometric precision and ground-based spectroscopic follow-up feasibility (p. 2).

### 2.1 Training set and classifier preselection
Running Box-fitting Least Squares (BLS) over 2 billion Gaia sources is computationally infeasible, so the variability classifier acts strictly as a pre-selector (its score is not treated as proof of periodicity or planetary nature) (p. 2).
- **Training reference search**: Started from TEPCat (archived 1 April 2025: 3 620 entries across 2 712 distinct host systems), cross-matched with the NASA Exoplanet Archive. Searching within $\pm 3\sigma$ of published period, epoch, and duration and requiring ${\rm S/N}_T > 6$ plus visual acceptance yielded **434** reference hosts (p. 2).
- **XGBoost variability classifier**: The DR4 CU7 pipeline uses XGBoost one-versus-rest (Ovr) classifiers for 48 classes/class groups plus a multiclass model, trained on ~1 million sources using colours, variability amplitudes, time-series statistics, period-search/Fourier features, astrometry, and source environment (p. 2).
- **Pre-selection thresholds**: For the planetary-transit Specific Object Study (SOS) input, CU7 applies thresholds of **0.8** for `Ovr(Cv)` and **0.9** for `Multiclass(Cv)`, supplying **7 185 sources** to the transit period search (p. 2).
- **No independent completeness**: Because known transiting planets trained the classifier, targeted recovery of those same systems measures representation in the analysis sample rather than independent classifier recall or completeness (p. 3).

### 2.2 Transit search and initial candidate selection
The joint $G + G_{\rm BP} + G_{\rm RP}$ series is searched with `SparseBLS` (Panahi & Zucker 2021), which places trial box edges midway between adjacent phase-folded observations rather than on a fixed phase grid (p. 3):
- **Period grid**: $P \in [0.5, 100]$ d with uniform frequency step $\Delta f = 10^{-5}\,{\rm d}^{-1}$ (~50-fold oversampling of $1/T$ for $T \simeq 2\,000$ d).
- **Maximum trial duration**: $\tau_{\max} = 0.15\,{\rm d}\,(P/{\rm d})^{1/3}$ (scaling with orbital period as $P^{1/3}$ for a circular orbit around a solar-type star).
- **Detection statistics** (Eq. 1, p. 3):
  $${\rm SDE} = \frac{ {\rm SR}_{\rm peak} - \langle {\rm SR}\rangle}{\sigma_{\rm SR}}, \qquad {\rm S/N}_T = \frac{d}{\sigma_{\rm oot}}\sqrt{N_{\rm it}}$$
  where ${\rm SR}_{\rm peak}$, $\langle {\rm SR}\rangle$, and $\sigma_{\rm SR}$ are the peak, mean, and standard deviation of the BLS signal residue; $d$ is the fitted box depth; $\sigma_{\rm oot}$ is the unweighted sample standard deviation of out-of-transit magnitudes; and $N_{\rm it}$ is the total count of individual in-transit points summed across $G$, $G_{\rm BP}$, and $G_{\rm RP}$ (no correction for time-correlated noise or inter-band correlation).
- **Initial new-candidate criteria**:
  1. ${\rm S/N}_T \ge 7$ (no explicit SDE or depth cut).
  2. At least **3 sampled transit events** in the CU7-cleaned, recomputed FoV $G$ photometry. An event is counted only if its median flux deficit exceeds $5\sigma_G$, where $\sigma_G = 1.4826\,{\rm MAD}(F_{G,{\rm oot}})$.
  3. At least **10 out-of-transit** $G$ measurements.
  4. At least **one out-of-transit** measurement between successive counted transit events.
  5. $G < 15$ mag.
  Known planets and TOIs were retained independently of these stricter new-candidate cuts (p. 3).

### 2.3 Candidate vetting and period selection
Every selected source was visually inspected by one author using unfolded and phase-folded light curves, the `SparseBLS` periodogram, and the time/phase distribution of dips (p. 3). Vetting checked cross-band consistency and rejected long-term variability, isolated outliers, deep or V-shaped eclipses, and secondary eclipses. While Gaia's high angular resolution reduces confusion from resolved neighbours compared to wide-field surveys, the wider $G_{\rm BP}$ and $G_{\rm RP}$ windows remain susceptible to unresolved blends, motivating explicit checks of nearby sources and astrometric multiplicity indicators (p. 3; see [[Transit false positive vetting and blending validation]]).

### 2.4 Cross-matching and final catalogue (`gaiadr4.vari_planetary_transit`)
Sources were cross-matched by both identifier and sky position (required because `source_id` can change between releases; see [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]) against: TOIs, CTOIs (ExoFOP), DIAmante, DTARPS, QLP, RAVEN, Olmschenk et al. (2021), Salinas et al. (2025), the Gaia DR3 planetary-transit catalogue (Eyer et al. 2023), and the Gaia DR3 EB catalogue (Mowlavi et al. 2023) (pp. 3-4).

| Group | Analysis sample | In `gaiadr4.vari_planetary_transit` | Notes |
| :-- | --: | --: | :-- |
| Known-planet reference group | 436 | 204 | Includes 232 training-reference hosts absent from archive table; 5 of 436 are BDs/uncertain/FP (Sect. 3.1) |
| Previously reported candidates | 355 | 355 | 346 TESS-associated (TOI/CTOI/RAVEN/etc.) + 9 Gaia DR3 transit candidates |
| Other / new-candidate group | 448 | 448 | 362 retained after vetting; 86 excluded in Sect. 5 / Appendix B (still present in archive table) |
| **Total** | **1 239** | **1 007** | One row per `source_id` in `gaiadr4.vari_planetary_transit` |

*(Compiled from Sects. 2.4, 3.1, 4, and 5.1, pp. 4, 7-8.)*

![gdr4 p256 cmd sky](../../../assets/images/gdr4_p256_cmd_sky.png)
*Fig. 2 of DPACP-256, p. 5. Colour-magnitude diagram (left) and Galactic sky distribution (right) of the 1 239-source analysis sample. Known planets (blue, 436) show the dense Kepler field patch; previously reported candidates (pink, 355) and new candidates (orange, 448, with 86 rejected marked by grey crosses) trace the main sequence all-sky.*

The archive table `gaiadr4.vari_planetary_transit` contains one row per source with:
- `source_id` and processing-solution identifier,
- transit epoch in ${\rm BJD(TCB)} - 2455197.5$ d (note the TCB timescale vs. TESS's TDB; see [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]),
- orbital period $P$ (days) and box duration $\tau$ (days),
- transit depth $d_{\rm mmag}$ (millimagnitudes),
- `num_in_transit`, which counts individual in-transit observations summed across $G$, $G_{\rm BP}$, and $G_{\rm RP}$ (not distinct transit events).

Formal uncertainties on period and epoch are **not** published in the SOS output (p. 4). Section 2.4 gives the exact recipe for users to reproduce per-band depths, distinct event counts, secondary-eclipse and odd-even checks, and transit-time predictions from public epoch photometry:

> [!math]- Derivation: Event indexing, ephemeris propagation, and occulting-body radius
> **1. Event index and in-transit selection (Sect. 2.4, p. 4):**
> For a trial or published ephemeris $(P, t_0, \tau)$, each observation at barycentric time $t_i$ is assigned an integer cycle index
> $$n_i = \mathrm{round}\!\left(\frac{t_i - t_0}{P}\right),$$
> and is classified as in-transit if
> $$|t_i - t_0 - n_i P| < \frac{\tau}{2}.$$
> Counting unique $n_i$ values in $G$ gives the number of distinct sampled transits. Shifting $t_0 \to t_0 + P/2$ tests for a secondary eclipse at phase 0.5; splitting $n_i$ into even and odd integers tests for alternating eclipse depths.
>
> **2. Linear ephemeris uncertainty propagation (Sect. 2.4, p. 4):**
> The predicted mid-transit time at cycle $N$ is $t_N = t_0 + N P$. Applying standard first-order error propagation (my step: $\sigma^2(t_N) = (\partial t_N/\partial t_0)^2\sigma^2(t_0) + (\partial t_N/\partial P)^2\sigma^2(P) + 2(\partial t_N/\partial t_0)(\partial t_N/\partial P){\rm Cov}(t_0, P)$) yields
> $$\sigma^2(t_N) = \sigma^2(t_0) + N^2 \sigma^2(P) + 2 N\,{\rm Cov}(t_0, P).$$
> This holds only for the chosen period alias; over multi-year gaps, $N^2 \sigma^2(P)$ dominates unless $t_0$ is anchored near the midpoint of the baseline (see [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]]).
>
> **3. Undiluted occulting-body radius from depth in mmag (Eq. 2, p. 10):**
> For a dark body of radius $R_{\rm occ}$ crossing a uniform stellar disk of radius $R_\star$ with zero dilution, the fractional flux drop is $\delta = (F_{\rm oot} - F_{\rm it})/F_{\rm oot} = (R_{\rm occ}/R_\star)^2$ (my step). The magnitude increase in millimagnitudes is $d_{\rm mmag} = -2500 \log_{10}(F_{\rm it}/F_{\rm oot})$, so $F_{\rm it}/F_{\rm oot} = 10^{-0.4\,d_{\rm mmag}/1000}$ and $\delta = 1 - 10^{-0.4\,d_{\rm mmag}/1000}$ (my step). Taking the square root gives Eq. 2:
> $$R_{\rm occ} = R_\star \sqrt{1 - 10^{-0.4\,d_{\rm mmag}/1000}}.$$
> For small depths ($d_{\rm mmag} \ll 1000$), $1 - 10^{-0.4\,d_{\rm mmag}/1000} \approx 0.921 \times 10^{-3}\,d_{\rm mmag}$ (my step), so $10$ mmag corresponds to $\delta \approx 9.17$ ppt and $R_{\rm occ} \approx 0.096\,R_\star$.

### 2.5 Gaia radial-velocity validation
Per-transit RVS velocities from `EPOCH_PARAMETERS_RVS_SINGLE` (finite values, positive uncertainties; see [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]) were analysed with weighted Generalized Lomb-Scargle (GLS) periodograms over $0.8-100$ d and phase-folded on the photometric ephemeris (p. 4). For initial screening, measurements deviating by $> 8\sigma$ from the median (using MAD, or standard deviation if MAD $= 0$) were clipped unless fewer than 4 points remained; for the GLS FAPs in Sect. 4.2 and sensitivity estimates in Sect. 5.1, all valid unique epochs were kept unclipped (except 1 outlier removed in TOI-6115). Because most planetary RV signals fall below RVS precision, an RV non-detection does not exclude a massive companion, whereas coherent RV variation at the transit period or its aliases flags a stellar or substellar companion (p. 4).

## 3. Known-Planet Reference Group
### 3.1 Reference sample and representation
Cross-matching against the NASA Exoplanet Archive (3 573 confirmed transiting-planet hosts with Gaia counterparts, hosting 4 679 evaluable confirmed transiting planets) yields **422** represented hosts (~12%) containing **531** confirmed planets (~11%) (p. 4). The 436-source known-planet reference group (based on the 1 April 2025 TEPCat snapshot) includes 9 confirmed systems in TEPCat absent from the adopted NASA sample and retains 5 non-confirmed-planet entries kept for table stability: EPIC 219388192 and TOI-3755 (brown dwarfs), KELT-25 and TOI-4081 (uncertain planetary status), and TOI-1113 (a false positive mistakenly linked to neighbour HD 207496 / TOI-1099) (pp. 4-5).

### 3.2 Empirical selection effects
The represented sample is strongly biased toward large, short-period planets around bright stars (Fig. 3 and Fig. 4, pp. 5-6):
- **Planet radius**: Median $R_p = 11.28\,R_\oplus$ in Gaia vs. $2.45\,R_\oplus$ in the NASA reference population. Representation stays $< 10\%$ for small planets and exceeds $40\%$ in the largest-radius bins (since depth $\propto (R_p/R_\star)^2$).
- **Orbital period**: Median $P = 4.02$ d vs. $8.01$ d in NASA; representation peaks at $P \sim 2-4$ d and falls at both shorter and longer periods.
- **Host brightness**: Median $G = 12.37$ mag vs. $13.57$ mag in NASA; representation drops sharply fainter than $G \simeq 13$ mag as photometric scatter grows.
- **Period-radius plane**: Representation reaches **44-50%** for giant planets ($> 10\,R_\oplus$) at $P \sim 1-4$ d, but stays at only a few percent for small planets at all periods (p. 6).

![gdr4 p256 period radius rep](../../../assets/images/gdr4_p256_period_radius_rep.png)
*Fig. 5 of DPACP-256, p. 6. Representation fraction (%) of confirmed transiting planets in the period-radius plane (cells with $\ge 20$ evaluable planets), peaking at 44-50% for hot Jupiters ($>10\,R_\oplus$, $P = 1-4$ d).*

### 3.3 Targeted versus blind recovery of known planets
Two recovery experiments were run on the 434 known hosts (pp. 5-7):
1. **Targeted search** (using literature $P, t_0, \tau$): **242 / 427** usable sources (**56.7%**) achieve ${\rm S/N}_T > 6$. Recovery rises to ~75-85% for depths $> 5$ ppt and $G = 10-13$ mag, then drops steeply below 5 ppt and fainter than $G \approx 13$ mag (Fig. 6).
2. **Blind BLS search** (using Astropy BLS on combined $G, G_{\rm BP}, G_{\rm RP}$ over $P \in [0.5, 100]$ d, 28 log-spaced durations $0.010-2.0$ d with $0.003 \le T_{\rm dur}/P \le 0.12$, phase oversampling 10): Only **~18%** recover the literature period within 0.1%, rising to **~21%** when $P/2$ and $2P$ aliases are included (Fig. 7).
   - **Depth vs. duration**: When the period is directly recovered, Gaia depths agree closely with literature values, whereas durations show larger scatter and grid discretization.
   - **Sampling drivers (Fig. 8)**: Blind recovery depends weakly on total epoch count, but strongly on the number of **in-transit measurements** and **distinct sampled transits** (1-2 transits suffice for targeted confirmation but not for blind period determination). Ecliptic-latitude $\lvert\beta\rvert$ variations track the scanning-law sampling density with no residual latitude effect.
   - **Significance reliability (Fig. 9)**: Blind period recovery (including $P/2$ and $2P$) climbs steeply with signal significance, reaching **~52%** in the highest ${\rm S/N}_T$ bin and **~65%** in the highest BLS SDE bin.

![gdr4 p256 recovery vs depth](../../../assets/images/gdr4_p256_recovery_vs_depth.png)
*Fig. 6 of DPACP-256, p. 6. Targeted recovery fraction (${\rm S/N}_T > 6$) versus literature transit depth (left, $N = 357$) and Gaia $G$ magnitude (right, $N = 427$), dropping sharply below 5 ppt and fainter than $G \approx 13$ mag.*

![gdr4 p256 blind recovery](../../../assets/images/gdr4_p256_blind_recovery.png)
*Fig. 7 of DPACP-256, p. 7. Blind BLS recovery of period (left), depth (middle), and duration (right) for known planets. Direct period recovery is ~18% (orange) and ~21% including $P/2$ and $2P$ aliases (purple), while recovered depths for direct matches track literature closely.*

### 3.4 Noteworthy RV detections among known planets
Phase-locked circular RV fits to Gaia epoch RVs at the literature ephemeris recover planetary reflex motion at high significance for two massive hot Jupiters (Fig. 10, pp. 6-8):
- **WASP-18 b** ($P_{\rm lit} = 0.94$ d): $K_{\rm Gaia} = -1.78 \pm 0.15\,{\rm km\,s}^{-1}$ (**$12.2\sigma$**), matching literature $1.8167 \pm 0.0019\,{\rm km\,s}^{-1}$.
- **KELT-24 b** ($P_{\rm lit} = 5.55$ d): $K_{\rm Gaia} = -0.51 \pm 0.09\,{\rm km\,s}^{-1}$ (**$5.5\sigma$**), matching literature $0.4491^{+0.0072}_{-0.0077}\,{\rm km\,s}^{-1}$.

## 4. Previously Reported Candidates
This group holds **355** hosts: **346** TESS-based candidates (TOI, CTOI, RAVEN, etc.) and **9** Gaia DR3 transit candidates (p. 7). Relative to the full ExoFOP TOI catalogue (downloaded 13 November 2026), the 346 TESS-associated Gaia sources have deeper transits (median **10.76** vs. **4.74 ppt**), slightly shorter periods (median **3.57** vs. **4.15 d**), and slightly fainter hosts (median $T = 12.49$ vs. $11.96$ mag) (Fig. 11, pp. 7, 9).

### 4.1 Agreement with TESS transit parameters
Across 344 TESS-associated sources with both period and depth (Fig. 12, pp. 7-9):
- **Period**: **119 / 344 (34.6%)** agree within 0.1% (median absolute relative difference **0.0032%**); 8 match $P/2$, 5 match $2P$, and 212 yield other aliases.
- **Depth**: Strong agreement across the full sample, with ${\rm median}(\delta_{\rm Gaia}/\delta_{\rm TESS}) = 0.97$ (and **1.01** for the 119 direct period matches).
- **Epoch**: Converting to ${\rm BTJD} = {\rm BJD}_{\rm TDB} - 2457000$ and propagating TESS ephemerides to the nearest Gaia transit gives median $\lvert\Delta T_0\rvert = 0.33$ h for direct matches (0.45 h for $2P$, 31.36 h for $P/2$, 22.72 h for others). For the 115 direct matches with published TESS uncertainties, median $\lvert\Delta T_0\rvert = 0.32$ h versus median propagated TESS uncertainty $0.15$ h (76 of 115 within $3\sigma$, assuming zero period-epoch covariance and ignoring unavailable Gaia epoch errors) (p. 8).

![gdr4 p256 tess comparison](../../../assets/images/gdr4_p256_tess_comparison.png)
*Fig. 12 of DPACP-256, p. 9. Comparison of Gaia and TESS period (left), transit depth (middle), and propagated epoch residual $\Delta T_0$ (right) for 344 previously reported TESS candidates. Direct period matches (pink, 34.6%) agree to 0.0032% in period, 1.01 in depth ratio, and 0.32 h in timing.*

### 4.2 RV flags and noteworthy cases
Gaia epoch RVs confirm five previously flagged ExoFOP massive companions (TOI-425, TOI-577, TOI-673, TOI-5746, TOI-7093) and flag **six additional TOIs** against a planetary interpretation, plus independently recover the confirmed giant planet **TOI-4492 b** ($5.92^{+0.67}_{-0.64}\,M_{\rm J}$, Lillo-Box et al. 2026) in both photometry and RVs ($K_{\rm Gaia} = 0.72 \pm 0.17\,{\rm km\,s}^{-1}$ vs. literature $0.7128 \pm 0.0067\,{\rm km\,s}^{-1}$) (Table 1 and Fig. 13, pp. 8-9):

| Target | $N_{\rm RV}$ | $K_{\rm circ}$ [${\rm km\,s}^{-1}$] | Blind GLS FAP | Conjunction offset $\Delta\phi$ [cycles] | Interpretation |
| :-- | --: | :-- | :-- | :-- | :-- |
| TOI-2757 | 31 | $16.19 \pm 6.05$ | $\approx 1$ | $-0.066 \pm 0.054$ | Likely massive companion |
| TOI-2836 | 39 | $8.44 \pm 0.66$ | $\approx 10^{-10}$ | $-0.010 \pm 0.012$ | Massive companion (phase-locked) |
| TOI-3793 | 17 | $22.60 \pm 7.12$ | $\approx 10^{-2}$ | $-0.051 \pm 0.047$ | Likely massive companion |
| TOI-4244 | 42 | $10.42 \pm 2.10$ | $\approx 0.5$ | $-0.070 \pm 0.031$ | Massive companion (~2$\sigma$ phase offset) |
| TOI-5768 | 60 | $9.94 \pm 2.32$ | $\approx 0.5$ | $-0.025 \pm 0.043$ | Likely massive companion |
| TOI-6115 | 14* | $27.85 \pm 4.54$ | $\approx 0.1$ | $+0.002 \pm 0.026$ | Massive companion (*1 $>5\sigma$ outlier clipped) |
| TOI-4492 b | - | $0.72 \pm 0.17$ | - | Fixed phase | Independent Gaia photometry + RV planet recovery |

*(Table 1 and Sect. 4.2, p. 8.)*

![gdr4 p256 rv vetting](../../../assets/images/gdr4_p256_rv_vetting.png)
*Fig. 13 of DPACP-256, p. 9. Folded Gaia $G$ photometry (top) and epoch RVs (bottom) for three RV-flagged massive-companion TOIs (left three columns) and the independently recovered $5.92\,M_{\rm J}$ planet TOI-4492 b (right).*

## 5. New Planet Candidates
### 5.1 Candidate population and vetting diagnostics
Out of 448 unmatched sources, **86** were excluded using Gaia RVs (majority, stellar-mass reflex motions), literature EB/SB classifications, and Gaia/TESS photometry (secondary eclipses, V-shaped eclipses, odd-even depth differences, additional dips, or inconsistent chromatic photometry; all 86 listed in Appendix B, Table B.1, p. 16), leaving **362 retained new candidates** (p. 8).

Compared to NASA confirmed transiting planets (Fig. 14, p. 10), the 362 candidates have deeper transits (median **11.16 ppt** vs. 0.733 ppt), shorter periods (median **2.16 d** vs. 8.01 d), and similar host magnitudes (median $G = 13.46$ mag vs. 13.57 mag). Key vetting diagnostics across the 362 retained candidates (pp. 8-10):

| Diagnostic | Evaluable $N$ | Flagged / notable count | Meaning and caveat |
| :-- | --: | --: | :-- |
| Gaia RVS sensitivity ($K = 5\,{\rm km\,s}^{-1}$, $\alpha=0.001$) | 292 ($\ge 6$ epochs) | 91 at $\ge 90\%$ prob. (18 if $2\sigma$) | Non-detection does not exclude massive companions |
| $G$-band secondary eclipse (phase 0.5) | 266 ($\ge 2$ events) | None excluded in retained set | Insufficient coverage separated from non-detection |
| Odd-even transit depth check | 110 ($\ge 2$ per parity) | None excluded in retained set | Requires $\ge 2$ sampled events in each parity |
| Per-band depth differences ($G, G_{\rm BP}, G_{\rm RP}$) | 355 | 3 at $>3\sigma$ (0 after look-elsewhere) | Conservative error sum; does not rule out blends/EBs |
| Undiluted $R_{\rm occ} > 2\,R_{\rm J}$ (FLAME/TIC/QLP $R_\star$) | 354 | 48 | Sensitive to $R_\star$, dilution, and grazing geometry |
| Duration $> 1.5 \times$ circular central expectation | 266 | 33 | Could be wrong alias, EB, eccentricity, or sparse sampling |
| DR3 neighbour within $4''$ ($\Delta G < 5$ mag) | 362 | 51 (14%); 37 (10%) within $2''$ | Resolved neighbour does not prove blending |
| Astrometric multiplicity flags | 362 | 56 total (4 `RUWE > 1.4`, 53 `ipd_frac_multi_peak > 2%`, 2 `ipd_frac_odd_win > 0`) | 0 have DR3 NSS solutions; 12/89 have DR3 `rv_chisq_pvalue < 0.01` |

### 5.2 TESS counterparts and follow-up
TESS light curves (QLP, TGLC, and custom apertures) were inspected for **358** of the 362 retained candidates (1-20 sectors per source, median 3). Requiring $\ge 2$ events, positive depth in $\ge 70\%$ of events, no single-event domination, and depth ${\rm S/N} \ge 5$ for both constant and linear local baselines ($\ge 7$ for at least one, persisting after harmonic detrending) yielded (p. 10):
- **155 / 358** (> 40%) show repeated transit-like dips in TESS apertures.
- **52 / 155** have TESS-adopted periods matching Gaia within 0.1%.
- **42 / 52** have all predicted Gaia transit centres falling inside the TESS transit windows in a nominal timing comparison.
Because TESS pixels are large ($21''$), aperture-level dips do not by themselves prove the signal originates on the Gaia target; centroid and high-resolution checks remain necessary.

![gdr4 p256 new candidates tess](../../../assets/images/gdr4_p256_new_candidates_tess.png)
*Fig. 15 of DPACP-256, p. 11. Six newly discovered Gaia DR4 transit candidates (orange diamonds: unbinned Gaia $G$) overlaid on 200-bin phase-folded TESS photometry (grey points) at the TESS ephemeris, illustrating clean joint recovery.*

## 6. Discussion, Comparison with DR3, and Future Prospects
### 6.1-6.2 Empirical sensitivity, false-positive status, and DR3 comparison
Compared with Gaia DR3 (which demonstrated feasibility via Gaia-1b and Gaia-2b in 34 months of data), DR4 doubles the baseline to 66 months (~70 FoV epochs), expands the variability classifier to 48 classes via XGBoost, and publishes 1 007 entries in `gaiadr4.vari_planetary_transit` (362 new vetted candidates). However, matching the 155 TESS-dimming new candidates against 111 period-matched reference TOIs in period-depth cells shows that **103 / 111** reference TOIs (90.5% of the matched weight) still lack resolved planet or false-positive dispositions on ExoFOP (p. 11). Consequently, no calibrated false-positive rate or confirmed-planet yield can be assigned yet.

### 6.3 Comparison with predicted hot-Jupiter yields
A back-of-the-envelope yield estimate using DR3 GSP-Phot selects $N_\star = 1.38 \times 10^7$ bright FGK dwarfs ($G < 15$, $4000 \le T_{\rm eff} \le 7000$ K, $\log g \ge 4.0$). Adopting hot-Jupiter occurrence $f_{\rm HJ} = 0.5-1\%$, geometric transit probability $p_{\rm tr} = 0.1$, and an illustrative overall detection efficiency $\epsilon = 5\%$ gives (p. 11):
$$N_{\rm det} \approx N_\star f_{\rm HJ} p_{\rm tr} \epsilon = 345\text{-}691\text{ detections.}$$
Of the 362 new candidates, 204 meet these stellar cuts with Gaia periods in $1-10$ d (97 with repeated TESS dimming), consistent in order of magnitude with the estimate, though the prediction includes known planets and $\epsilon = 5\%$ is assumed rather than measured.

### 6.4 Prospects for Gaia DR5 and community science
Section 6.4 highlights four immediate extensions possible already with public DR4 data and for DR5 (p. 12):
1. **Per-CCD photometry**: Preserves intra-transit structure across the 9 AF CCDs (~40 s per FoV transit) to spot short dimming events and reject calibration outliers.
2. **Alternative search methods**: Broader period grids, likelihood-based searches, anomaly detection, and simple photometric **asymmetry measures** (recurring dimming without brightening) to bypass classifier pre-selection bottlenecks.
3. **Fainter than $G = 15$ mag**: Deep transits around fainter stars remain searchable in DR4 epoch photometry.
4. **Longer DR5 baseline**: More distinct sampled transits will sharply increase blind period recovery (Fig. 8).

## Using it
*(Both snippets below are **untested** and use only table and column names explicitly printed in DPACP-256.)*

### ADQL: Select clean new-candidate-regime targets from `gaiadr4.vari_planetary_transit`
```sql
-- Untested ADQL query using columns cited in DPACP-256 (Sects. 2.4, 5.1)
SELECT
    t.source_id,
    t.num_in_transit,
    g.phot_g_mean_mag,
    g.ruwe,
    g.ipd_frac_multi_peak,
    g.ipd_frac_odd_win
FROM gaiadr4.vari_planetary_transit AS t
JOIN gaiadr4.gaia_source AS g
  ON t.source_id = g.source_id
WHERE g.phot_g_mean_mag < 15.0
  AND (g.ruwe IS NULL OR g.ruwe <= 1.4)
  AND g.ipd_frac_multi_peak <= 2
  AND g.ipd_frac_odd_win = 0
ORDER BY t.num_in_transit DESC
```
*(Note: Check the exact transit period/epoch/depth/duration column names in the Gaia DR4 archive schema for `gaiadr4.vari_planetary_transit`, as DPACP-256 Sect. 2.4 names `source_id` and `num_in_transit` verbatim and describes the remaining columns in prose.)*

### Python: Event counting, $5\sigma_G$ deficit check, and undiluted $R_{\rm occ}$ (Sects. 2.2, 2.4, 5.1)
```python
# Untested Python helper implementing DPACP-256 Sects. 2.2, 2.4, and Eq. 2
import numpy as np

def evaluate_gaia_transit(t_bjd_tcb, flux_g, period, t0, duration, r_star_rsun, depth_mmag):
    # Event index and in-transit mask (Sect. 2.4)
    n_i = np.round((t_bjd_tcb - t0) / period).astype(int)
    in_tr = np.abs(t_bjd_tcb - t0 - n_i * period) < (duration / 2.0)
    oot_flux = flux_g[~in_tr]
    if oot_flux.size < 10:
        return {"pass_oot": False}

    # Robust out-of-transit scatter (Sect. 2.2)
    med_oot = np.median(oot_flux)
    sigma_g = 1.4826 * np.median(np.abs(oot_flux - med_oot))

    # Count distinct G-band events with median flux deficit > 5 * sigma_g
    good_events = []
    for ev in np.unique(n_i[in_tr]):
        deficit = med_oot - np.median(flux_g[in_tr & (n_i == ev)])
        if deficit > 5.0 * sigma_g:
            good_events.append(ev)

    # Undiluted occulting-body radius (Eq. 2; 1 R_sun = 9.731 R_Jup)
    r_occ_rjup = (r_star_rsun * 9.731) * np.sqrt(1.0 - 10.0 ** (-0.4 * depth_mmag / 1000.0))
    return {
        "n_distinct_events": len(good_events),
        "pass_3_events": len(good_events) >= 3,
        "sigma_g": sigma_g,
        "r_occ_rjup": r_occ_rjup,
    }
```

## Caveats and Known Limitations
- **Preliminary parameters without formal errors**: `gaiadr4.vari_planetary_transit` omits formal uncertainties on period and reference epoch; sparse-sampling aliases dominate blind searches (~18% direct period recovery on known planets) (p. 4, p. 6).
- **86 excluded sources remain in the archive table**: All 448 unmatched sources sit in `gaiadr4.vari_planetary_transit`; users must filter out the 86 exclusions listed in Table B.1 (p. 4, p. 16).
- **232 known-planet reference hosts are absent from the archive table**: Only 1 007 of the 1 239 analysis sources appear in `gaiadr4.vari_planetary_transit` (p. 4).
- **No calibrated false-positive fraction**: 90.5% of weight in the matched TOI reference sample is still unresolved, so the 362 retained sources remain unvalidated candidates (p. 11).
- **Training-set circularity**: Known planets trained the XGBoost classifier, so representation fractions cannot be interpreted as blind completeness (p. 3).
- **BP/RP window blending and TESS aperture blending**: Wider BP/RP windows can suffer unresolved blends, and TESS's $21''$ pixels mean TESS aperture dips do not guarantee the signal is on-target (p. 3, p. 10).
- **Single-author visual vetting and $G < 15$ cutoff**: Visual vetting is not a calibrated FAP, and fainter deep transits ($G \ge 15$) were excluded (pp. 2-3).
- **Timescale conversion**: Gaia epochs are in ${\rm BJD(TCB)} - 2455197.5$ d, whereas TESS uses ${\rm BTJD} = {\rm BJD}_{\rm TDB} - 2457000$; ignoring TCB vs. TDB introduces a systematic timing offset (p. 4, p. 8).

## Relevance for a Thesis
For an exoplanet/astrometry thesis, `gaiadr4.vari_planetary_transit` plus Gaia DR4 epoch photometry and RVS epoch RVs enable three concrete projects:
1. **Long-baseline ephemeris refinement and orbital decay**: Combine Gaia 2014-2020 transits with TESS (2018-2026+) on hot Jupiters to extend timing baselines beyond 10 years, shrink $\sigma(P)$, and search for tidal orbital decay or TTVs (especially on the 119 direct-match TOIs and 436 known hosts).
2. **Systematic vetting of the 155 TESS-matched new candidates**: Cross-match the 362 retained candidates (minus the 86 Table B.1 exclusions) with per-CCD Gaia photometry, TESS difference-image centroids, Gaia DR4 `epoch_astrometry`, and `EPOCH_PARAMETERS_RVS_SINGLE` to separate genuine hot Jupiters from diluted EBs.
3. **Classifier-free transit search on nearby stars**: Apply photometric dimming-asymmetry metrics and `SparseBLS` directly to DR4 epoch photometry (or per-CCD photometry) for volume-limited FGKM stars without the XGBoost pre-selection bottleneck.

## Points to Remember
- Gaia DR4 epoch photometry spans 66 months (July 2014 to January 2020) with ~70 FoV epochs per source on average (p. 2).
- The CU7 XGBoost classifier pre-selects 7 185 sources (`Ovr(Cv) >= 0.8`, `Multiclass(Cv) >= 0.9`) for joint three-band `SparseBLS` ($P \in [0.5, 100]$ d, $\Delta f = 10^{-5}\,{\rm d}^{-1}$) (pp. 2-3).
- New candidates ($G < 15$ mag) require ${\rm S/N}_T \ge 7$, $\ge 3$ distinct $G$-band events with median flux deficit $> 5\sigma_G$, $\ge 10$ out-of-transit points, and $\ge 1$ out-of-transit point between consecutive events (p. 3).
- `gaiadr4.vari_planetary_transit` contains 1 007 rows: 204 known-planet reference hosts, 355 previously reported candidates, and 448 unmatched sources (362 retained + 86 excluded in Table B.1) (p. 4).
- `num_in_transit` counts individual points summed across $G$, $G_{\rm BP}$, and $G_{\rm RP}$, not distinct transit events (p. 4).
- Known-planet representation is ~12% of hosts (~11% of planets) overall, but reaches 44-50% for hot Jupiters ($> 10\,R_\oplus$, $P = 1-4$ d) (pp. 4-6).
- Targeted recovery at known ephemerides is 56.7% (242/427 at ${\rm S/N}_T > 6$), whereas blind BLS recovers only ~18% of periods directly (~21% including $P/2$ and $2P$), rising to 52-65% in the highest ${\rm S/N}_T$ and SDE bins (pp. 5-7).
- Among 344 TESS-associated previously reported sources, 34.6% (119) match TESS periods within 0.1%, with median depth ratio $\delta_{\rm Gaia}/\delta_{\rm TESS} = 0.97$ and median timing residual $\lvert\Delta T_0\rvert = 0.32$ h (pp. 7-9).
- Gaia epoch RVs recover WASP-18 b ($12.2\sigma$), KELT-24 b ($5.5\sigma$), and TOI-4492 b ($5.92\,M_{\rm J}$), and flag 6 additional TOIs as likely massive companions (pp. 6-8).
- Among 358 TESS-inspected new candidates, 155 (> 40%) show repeated transit-like dimming in TESS apertures, with 52 matching the Gaia period within 0.1% and 42 passing the nominal timing window (p. 10).

## Questions to Check Yourself
1. Why does the Gaia transit pipeline combine normalized $G$, $G_{\rm BP}$, and $G_{\rm RP}$ photometry before running `SparseBLS`, and what physical assumption does that rely on?
2. Why can the 12% known-planet representation fraction and 56.7% targeted recovery rate not be used as an independent measure of blind-search completeness?
3. What are the exact quantitative cuts used to select new transit candidates in Sect. 2.2?
4. Why is targeted recovery (56.7%) much higher than blind period recovery (~18%), and which sampling quantity most strongly controls blind period recovery?
5. What does `num_in_transit` in `gaiadr4.vari_planetary_transit` actually count, and how do you compute the number of distinct sampled transits from public epoch photometry?
6. What time scale are Gaia transit epochs published in, and why does that matter when comparing with TESS?
7. How did Gaia DR4 epoch RVs contribute to both false-positive rejection and planet confirmation in this paper?
8. Why can the authors not quote a calibrated false-positive fraction for the 362 retained new candidates?
9. What is the difference between the 1 239-source analysis sample and the 1 007 rows in `gaiadr4.vari_planetary_transit`?
10. How can per-CCD photometry and dimming-asymmetry metrics improve transit searches in DR4 and DR5?

> [!example]- Answers
> 1. Combining the three bands triples the effective number of measurements for sparsely sampled light curves (~70 FoV epochs), relying on the first-order approximation that planetary transits are achromatic (p. 2).
> 2. Known transiting planets were used to train the XGBoost variability classifier and were searched with prior literature ephemerides and looser thresholds, introducing circularity (pp. 3-5).
> 3. $G < 15$ mag, ${\rm S/N}_T \ge 7$, at least 3 distinct sampled $G$-band events with median flux deficit $> 5\sigma_G$ ($\sigma_G = 1.4826\,{\rm MAD}(F_{G,{\rm oot}})$), at least 10 out-of-transit points, and at least one out-of-transit point between consecutive events (pp. 2-3).
> 4. Sparse sampling admits many competing period aliases when searching blindly; blind recovery depends most strongly on the number of in-transit measurements and distinct sampled transit events (not total epochs) (pp. 6-7).
> 5. `num_in_transit` sums individual in-transit observations across all three bands ($G, G_{\rm BP}, G_{\rm RP}$). Distinct transits are counted as unique values of $n_i = {\rm round}[(t_i - t_0)/P]$ with $\lvert t_i - t_0 - n_i P\rvert < \tau/2$ in the $G$ band (p. 4).
> 6. Gaia epochs are in ${\rm BJD(TCB)} - 2455197.5$ d, while TESS uses ${\rm BTJD} = {\rm BJD}_{\rm TDB} - 2457000$; comparing transit times requires converting both to a common barycentric timescale (TDB) (p. 4, p. 8).
> 7. Gaia epoch RVs flagged 6 new TOIs (plus 5 known ExoFOP FPs) and most of the 86 excluded new candidates as massive stellar/substellar companions, while independently recovering planetary reflex motion for WASP-18 b ($12.2\sigma$), KELT-24 b ($5.5\sigma$), and TOI-4492 b (pp. 6-8).
> 8. In the matched period-depth TOI reference sample, 103 of 111 TOIs (90.5% of the matched weight) still lack resolved planet or false-positive classifications on ExoFOP (p. 11).
> 9. The 1 239-source analysis sample includes 232 known-planet training-reference hosts that are absent from `gaiadr4.vari_planetary_transit` (1 239 - 232 = 1 007); meanwhile all 86 excluded new-candidate sources still remain in the archive table (p. 4).
> 10. Per-CCD photometry resolves ~40 s intra-transit behaviour across the 9 AF CCDs to catch short dips and reject outliers, while dimming-asymmetry metrics can pre-select transit-like sources without relying on the supervised XGBoost classifier (p. 12).

## Linked References
- [[Gaia_DR4_MOC]]
- [[DPACP-292_The_Exoplanet_Candidate_Catalogue]]
- [[Planetary transit detection in sparse Gaia photometry and the vari_planetary_transit table]]
- [[Gaia DR4 variability pipeline, general detection, supervised classification and specific object studies]]
- [[Gaia RVS radial velocity by cross-correlation, STA epoch values and MTA combination by magnitude]]
- [[Gaia source_id encodes a HEALPix level-12 pixel and is not stable between data releases]]
- [[Mandel-Agol analytical transit light curve model]]
- [[Transit false positive vetting and blending validation]]
- [[Mid-transit time precision and ephemeris drift, why follow-up can miss a transit]]
- [[Two problems of a Julian Date in UTC, leap seconds and the TDB scale, and why transit times are given in BJD_TDB]]
- 2026-12-07 Exoplanets L20 (Prof. Piotto)

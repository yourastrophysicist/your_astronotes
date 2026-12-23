---
layout: "default"
title: "DPACP-211_Bottom_of_the_Main_Sequence"
---
# DPACP-211 Bottom of the Main Sequence

## Metadata
- **Authors:** Gaia Collaboration, L. M. Sarro, R. L. Smart, A. Mohandasan, A. C. Lanzafame, U. Abbas, C. A. L. Bailer-Jones, A. Castro-Ginard, et al.
- **Title:** Gaia Data Release 4: The bottom of the main sequence
- **Journal:** A&A, Gaia DR4 special issue (A&A proofs, manuscript no. output)
- **Status:** Received 17 September 2026, accepted 13 November 2026
- **PDF:** DR4-DPACP-211-The_bottom_of_the_main_sequence.pdf
- **Archive tables:** `gbms` (full 89 million), `gbms_multiples`, `gbms_selection_function`, all under Performance verification (p. 24). CDS tables D.1 and D.2 hold the extra ultracool dwarfs.

> **Source check (2026-12-03, pass 2).** Read in full: Sects. 1-9 (pp. 1-24), Appendix A (catalogue columns, radial velocity priorities, solar motion, p. 31), Appendix B (diagnostic figures, pp. 31-33), Appendix C (BANYAN Σ membership, pp. 33-34) and Appendix D (online tables, p. 34). Table 1 to Table 5 read from the text dump. The reference list was not read. Remarks marked "(my step)" and the planet-host context in the Thesis angle are my own.

## Executive Summary
The paper builds the Gaia bottom of the main sequence (GBMS) catalogue: every non white dwarf source in DR4 with $M_G > 9.5$ mag. That covers the M dwarfs from just above the fully convective transition down into the brown dwarfs. The full table `gbms` has 89,284,316 sources. An abridged, higher quality subset has 37,866,930, and a stricter `clean` flag keeps 21,328,437. The authors then use it for six studies: the selection function, the luminosity function (LF), magnetic activity across the Jao gap, resolved wide multiplicity, kinematic ages and chemodynamics with Galactic orbits, and the stellar-substellar boundary.

Three results matter most to me:
1. Activity indicators (Ca II IRT index, rotation period, spot amplitude, flare amplitude) change smoothly across the lower main sequence. The Jao gap sits inside a broad transition and is not a sharp switch between two magnetic regimes.
2. The LF dip at $M_G \approx 17.6$ mag survives stricter astrometric cuts and the addition of 326 recovered ultracool dwarfs. It is therefore probably physical, linked to the hydrogen-burning limit.
3. The paper is a worked example of using `epoch_astrometry` and `all_source_astrometry` directly. It merges four `source_id` entries of one brown dwarf and combines Gaia transits with unWISE positions to get a parallax that DR4 did not publish.

## 1. Why this population
- The GBMS starts slightly above the partially to fully convective transition, so it includes the Jao gap at $M_G \approx 10.2$ mag. The cut is $M_G > 9.5$ mag to leave a margin above the gap (p. 2). Brown dwarfs are included even though they are not strictly main sequence.
- The mode of $T_\mathrm{eff}$ in the abridged catalogue is about 3450 K, broadly M2-M3, consistent with the $M_G = 9.5$ cut (p. 4).
- Zettel context: [[M dwarfs as targets for small and habitable-zone planets]], [[Jao et al. 2018]], [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]].

## 2. The catalogue

### 2.1 The full GBMS catalogue
Steps, in order (pp. 2-3):
1. Select about 530M `gaia_source` rows with $G + 5\log(\varpi/1000) + 5 > 8$ mag. Sources with true $M_G > 9.5$ but a measured value $\le 8$ are lost; Sect. 2.4.1 estimates how many.
2. NSS sources with missing parallaxes in `gaia_source` (see the known issues page) were not in the initial queries. 89,872 of them that pass the cuts were added afterwards to `gbms`, flagged in `from_nss`. They are 0.1% of the full catalogue. All counts in the paper exclude them.
3. Distance posteriors as in Bailer-Jones et al. (2021), with the `tentative_parallax_bias` correction and the same priors. The posterior median $r_\mathrm{med}$ gives $Q_G$ (Eq. 1).
4. Initial membership: $Q_G > 9.5$ mag.
5. White dwarf removal with a Gaussian mixture model (GMM) in the space $(Q_G, G-G_\mathrm{RP}, G_\mathrm{BP}-G_\mathrm{RP})$. Training: Gentile Fusillo et al. (2021) DR3 white dwarfs, matched to DR4 with `dr3_neighbourhood`. Of 359,073 sources with $p_\mathrm{WD} > 0.75$, 328,337 have $Q_G > 9.5$. 21 components (minimum BIC); very wide outlier components are dropped. A source is called a WD if the GMM density at its position exceeds 0.001 mag$^{-3}$ (threshold set by eye).
6. Sources without $G_\mathrm{BP}$ are kept (a missing BP is more likely on the main sequence, which is redder). Sources missing both BP and RP are removed.
7. Sources bluer than a linear fit to the GMM centres are removed. The fit is truncated at $G_\mathrm{BP}-G_\mathrm{RP} = 2$ mag so noisy UCD colours are not cut.

Result: 89,284,316 sources. Their CAMDs (Fig. B.1, p. 32) show many unphysical colours and magnitudes, so extra filters are needed.

> [!math]- Derivation: the initial magnitude cut and Eq. 1
> Distance modulus with extinction: $G - M_G = 5\log_{10} r - 5 + A_G$, with $r$ in pc.
> So $M_G + A_G = G - 5\log_{10} r + 5 \equiv Q_G$. With $r = r_\mathrm{med}$ this is Eq. 1 (p. 2). The paper then sets $A_G = 0$ and uses $Q_G$ and $M_G$ as the same thing.
> For the first query the distance is the inverted parallax, $r = 1000/\varpi$ with $\varpi$ in mas (my step):
> $G - 5\log_{10}(1000/\varpi) + 5 = G + 5\log_{10}(\varpi/1000) + 5$.
> The cut at 8 mag, not 9.5, is a loose pre-selection. Parallax inversion scatters stars both ways, so the final cut is made on the posterior median, which is better behaved (my step).

### 2.2 The abridged catalogue
A random forest (RF) classifier scores astrometric quality (p. 3). The method follows the GCNS paper (Gaia Collaboration et al. 2021). Background zettel: [[Random forests, bagging, random features, out-of-bag error and feature importance]].

| Item | Value |
|---|---|
| Input features (14) | `parallax_error`, `parallax_over_error`, `astrometric_sigma5d_max`, `pmra_error`, `pmdec_error`, `astrometric_excess_noise`, `ipd_gof_harmonic_amplitude`, `ipd_frac_multi_peak`, `ipd_frac_odd_win`, `ruwe`, `visibility_periods_used`, `pmra`, `pmdec`, `astrometric_gof_al` |
| Positive examples | 1,271,391 sources whose Gaia plus 2MASS photometry fits the main sequence locus in a 5-D space ($G-J$, $M_G$, $M_\mathrm{RP}$, $M_H$, $M_K$) |
| Negative examples | Mirror set: negative parallaxes with $G + \log(-\varpi/1000) + 5 > 8$, randomly cut to the same size |
| Forest | 1000 trees, 5 nodes each |
| Performance (66.7/33.3 split, balanced set) | AUC 0.995, F1 0.94, accuracy 0.99 |
| Output $p$ histogram | big peak at $p \approx 0$, second peak at $p \approx 0.96$ (Fig. 1, p. 4) |

The formula for the negative set prints $\log(-\varpi/1000)$ without the factor 5 (p. 3). I read it as a typo for $5\log$; check p. 3.

Feature availability depends on where the astrometry comes from:
- `all_source_astrometry`: 97% of the full catalogue, all 14 features.
- `gaia_source_environment` (SEAPipe): 2%, only 9 features.
- The rest (crowded field, four NSS tables): 1%, 8 features.

**Abridged definition** (pp. 3-4):
- at least ten valid observations in BP or RP,
- $p > 0.05$,
- `unreliable_astrometry` false or null,
- `astrometry_origin` not equal to `gaia_source_environment`.

Result: 37,866,930 sources, flag `abridged` (p. 4).

Why SEAPipe is excluded (p. 4, Fig. B.2):
- 2,316,095 sources in the full catalogue have SEAPipe astrometry. Many are real M dwarfs, but there is a vertical contamination strip at $G_\mathrm{BP}-G_\mathrm{RP} \approx 1.5$-$2$ mag. It spoils the LF at $Q_G > 15$.
- Five RF features are missing, so $p$ just tracks `parallax_over_error`. The contaminants have parallax S/N as high as, or higher than, real sources (typically above 100, p. 31).
- Possible rescue found late: keep SEAPipe sources whose G differs from the parent by more than 1.5 mag (keeps 389,541). Or keep `phot_variable_flag` in ('NON_VARIABLE', 'POSSIBLE') (keeps 653,251). Both also drop some good stars.
- Zettel: [[SEAPipe source environment analysis, selection function, and secondary error caveats]].

Other facts from Sect. 2.2 (pp. 4-5):
- In the $G-G_\mathrm{RP}$ CAMD a parallel sequence sits about 0.8 mag redder (explained in Sect. 2.3.2).
- Sky maps (Fig. 3): the full catalogue is dominated by the Galactic centre and the Magellanic Clouds, which are contamination. The abridged map shows scanning law patterns instead.
- `teff` is available for 69% of abridged sources and `logg` for 67%. Of those, 97.4% have `teff` below 4000 K and 99.6% have `logg` above 4.5 dex.
- Flag `inconsistent_ap`: `teff` > 4000 K or `logg` < 4.5. It marks 2,135,282 sources in the full catalogue and 682,383 in the abridged one.
- 1417 sources with $T_\mathrm{eff} > 7500$ K are not shown in the Kiel diagram (Fig. 5).
- The `teff` histogram jumps at 3000 K, where GSP-Phot (only $G < 20$) hands over to ESP-UCD (no magnitude limit).

![gdr4 p211 camd](../../../assets/images/gdr4_p211_camd.png)
*Fig. 2 of DPACP-211, p. 5. Log density CAMDs of the abridged GBMS catalogue in $G_\mathrm{BP}-G_\mathrm{RP}$ (left) and $G-G_\mathrm{RP}$ (right). In $G-G_\mathrm{RP}$ the sequence stays narrow down to $M_G \approx 20$ because BP is too faint for the coolest objects. Look for the faint parallel sequence to the right in the $G-G_\mathrm{RP}$ panel.*

### 2.3 Additional filters
The paper offers these filters and leaves the choice to the user (pp. 5-7).

**2.3.1 Astrometric quality.** Raise the $p$ threshold. $p$ is the fraction of trees voting "good". It was trained only on 0/1 labels, so it is monotonic in quality but not necessarily linear.

**2.3.2 Photometric processing flags** (Table 1, p. 7):

| `phot_proc_flag` | 000000 | 000100 | 000110 | 000111 | 001000 | 010000 |
|---|---|---|---|---|---|---|
| Counts | 4000 | 3,669,168 | 30,773,415 | 2,424,362 | 701,108 | 153,487 |
| Percentage | 0.01% | 9.7% | 81.6% | 6.4% | 1.9% | 0.4% |

- 000100 means nominal processing (bit 2 set) but neither a primary nor a calibration source. It has the most extreme colours. The red parallel sequence in $G-G_\mathrm{RP}$ comes only from this subset (Fig. B.3).
- Inside 000100 the parallel sequence is mostly sources with `ipd_frac_multi_peak` > 20, likely affected by a companion or chance alignment (Fig. B.4).
- 000111 marks calibration sources with excellent photometry.

**2.3.3 Excess flux** (p. 6). Two new columns:
- `corrected_excess_flux` $C^\ast = C - f(G_\mathrm{BP}-G_\mathrm{RP})$ (Eq. 2), with $C = (I_\mathrm{BP}+I_\mathrm{RP})/I_G$. $f$ is the piecewise fourth order polynomial of Evans et al. (2026).
- `corrected_excess_flux_sigma` $\sigma_{C^\ast}(G)$, fitted to a reference set (Eq. 3) with $a = 3.169\times10^{-3}$, $b = 0.1363$, $c = 18.46$. My text extraction shows only "$+ b\,(G/20)^c$"; I read the formula as $\sigma_{C^\ast} = a + b\,(G/20)^c$. Check p. 6.
- The reference set was chosen to give a looser filter than Evans et al. (2026).
- Suggested test: $\lvert C^\ast\rvert < n\,\sigma_{C^\ast}$. Even $n = 10$ cleans the CAMDs.
- Warning: no reference set is universal. The GCNS has much more $C^\ast$ scatter. A $3\sigma$ cut would remove 43,879 GCNS sources (22%).
- 000100 is 21% of the full catalogue and 9.7% of the abridged one. 560,345 abridged sources have 000100 and $\lvert C^\ast\rvert > 10\sigma_{C^\ast}$. Removing them clears most extreme $G-G_\mathrm{RP}$ colours, but also 7% of the GCNS (13,991 sources), mostly real main sequence stars (Fig. B.5).

> [!math]- Derivation: what $\sigma_{C^\ast}(G)$ does with magnitude (my step)
> Take $\sigma_{C^\ast} = a + b\,(G/20)^c$ with the printed $a, b, c$ (form to check on p. 6).
> At $G = 20$: $(G/20)^c = 1$, so $\sigma \approx 0.0032 + 0.1363 = 0.1395$.
> At $G = 18$: $(0.9)^{18.46} = \exp(18.46 \ln 0.9) = \exp(-1.945) \approx 0.143$, so $\sigma \approx 0.0032 + 0.0195 \approx 0.023$.
> At $G = 15$: $(0.75)^{18.46} = \exp(-5.31) \approx 0.0049$, so $\sigma \approx 0.0039$, close to the floor $a$.
> The large exponent means the allowed excess is flat for bright stars and grows steeply near the faint limit, where BP and RP are background-dominated.

**2.3.4 Astrophysical parameters** (p. 6):
- You can remove giants, subgiants and stars earlier than M3 V.
- Sources with $A_G < 2$ and $T_\mathrm{eff} > 4000$ K form a vertical strip in the CAMD. They are probably astrometric interlopers, and their $p$ piles up at the 0.05 boundary.
- 681,912 abridged sources have $T_\mathrm{eff} > 4000$ K (2%). 93,239 have $\log g < 4.5$ (0.4%).
- Caution: some sources with inconsistent $T_\mathrm{eff}$ are confirmed members from other data (Sect. 2.4.2).

**2.3.5 Scan-angle spurious signals** (p. 7). Thresholds come from documentation Sect. 15.19 and use the `spurious_signal` table:

| Column | Flag if |
|---|---|
| `phot_g_corr_exf` | > 0.8 |
| `phot_g_corr_ipd` | absolute value > 0.8 |
| `phot_g_scanangle_sig24` | > 8 |
| `astro_scanangle_sig35` | > 3.7 |

- 0.24% of abridged sources fail all four tests and 9% fail at least one.
- The flag `scan_angle_spurious` marks failing any of them.
- Zettels: [[Scan-angle spurious variability signals in Gaia DR4 and the spurious_signal table]], [[Scan-angle model test for spurious Gaia astrometric binaries, SA_ASTRO_3PSI and SA_PHOTO_2PSI]].

**Recipes** (p. 7):
- To reduce the Galactic centre and disc overdensities, remove sources with `phot_proc_flag` = 000100 and $p > 0.2$. The text says "and $p > 0.2$"; I read it as "remove 000100, keep $p > 0.2$". Check p. 7.
- The `clean` flag: `abridged` = true AND $p > 0.3$ AND `inconsistentAP` = false AND (`mg_r_med_geo` > 17.5 OR $\lvert C^\ast\rvert < 3\sigma_{C^\ast}$) AND (`mg_r_med_geo` > 17.5 OR `dens_wd` < $10^{-5}$ mag$^{-3}$).
- Result: 21,328,437 sources, 56% of abridged.
- The faint end ($M_G > 17.5$) is exempt from the photometric and WD tests, so the UCDs are not lost.

### 2.4 Validation
**2.4.1 Against Gaia simulations** (p. 7):

| Quantity | Number |
|---|---|
| `gum_mw` sources | 3.9 billion |
| ... with true $M_G > 9.5$ and $G < 20.7$ | 88.2 million (74 million non-WD) |
| `gaia_source_simulation` sources | 1484 million |
| ... with measured $M_G(1/\varpi) > 9.5$ | 205 million (about 400,000 WDs) |
| ... of those with true $M_G > 9.5$ | 48.6 million (23.7%) |
| True $M_G > 9.5$ sources in the simulated catalogue | 66.3 million |
| ... lost by negative parallax or measured value < 9.5 | 17.7 million (about 28%), 75% of them between 8 and 9.5 |
| Contamination by true $M_G < 9.5$ MW stars | 151 million (about 74%) |
| Extragalactic, asteroids, other | additional 2.5% |
| Real `gaia_source` with $M_G(1/\varpi) > 9.5$ | 323.3 million |
| ... with $M_G(r_\mathrm{med}) > 9.5$ | 111 million |

Scale factors: 2 billion / 1.5 billion = 1.35 by source count. 323.3/205 = 1.57 by this selection. They differ, so a simple scaling does not capture the simulation selection function.

> [!math]- Derivation: expected size of the full catalogue
> With the 1.35 factor, after removing about 0.4 million WDs: $(66.3 - 0.4)\times 1.35 \approx 89$ million, close to the 89.3 million in the full catalogue. The paper says this is "probably just by a chance compensation of contamination and incompleteness" (p. 7).
> With 1.57: $(66.3-0.4)\times1.57 \approx 103.5$ million (my step), and $89.3/103.5 \approx 0.86$, the "86%" quoted in the paper.

**2.4.2 Against other catalogues** (pp. 7-8):

| Reference | Eligible sample | In full GBMS | In abridged | Main loss reasons |
|---|---|---|---|---|
| LAMOST M stars (Li et al. 2025a), dwarfs M3 V or later | 196,580 | 70% (138,148) | 8267 of full missing (6%) | Full: 16,957 missing parallax or $M_G(\varpi) < 8$; 41,475 with $M_G(r_\mathrm{med}) < 9.5$. Abridged: 74% SEAPipe, 15% `unreliable_astrometry`, 12% < 10 BP/RP obs, 2% $p < 0.05$ |
| APOGEE DR17 ASPCAP, $T_\mathrm{eff} < 3500$ K, $\log g > 4.5$ | 7936 | 85.4% | 81.5% | Full: missing parallax or $M_G < 9.5$. Abridged (312 lost): 85% SEAPipe, about 10% `unreliable_astrometry`, 5% too few transits |
| GCNS, $M_G(\mathrm{dist\_50}) > 9.5$, `wd_prob` < 0.5 | 197,129 matched (206,010 before matching) | 195,378 (99%) | 187,907 (95%) | Abridged (7471 lost): 4493 (60%) SEAPipe, 2487 (33%) `unreliable_astrometry`, yet all on the main sequence |

Other points:
- In the LAMOST comparison, 562 of the 41,475 lack both BP and RP, and 9 have high WD density.
- ASPCAP vs `teff`: good agreement down to 3300 K, then a bias reaching about $-150$ K at 3100 K (GBMS cooler).
- 41 APOGEE stars below 3500 K have GSP-Phot `teff` near 6000 K. They match the point-like overdensity in Fig. 5.
- GCNS: 8883 sources have no probable match in `dr3_neighbourhood`.

The lesson: SEAPipe exclusion is the main completeness cost of the abridged catalogue.

## 3. The selection function
Decomposition (Eq. 4, p. 8):
$$S_\mathrm{tot}(\ell,b,G) = S_\mathrm{Gaia}(\ell,b,G)\times S_\mathrm{sample}(\ell,b,G).$$
- $S_\mathrm{Gaia}$: hierarchical Bayesian model of Castro-Ginard et al. (2026). For each source, `astrometric_matched_transits` out of $n$ possible scans is binomial with a detection probability $\theta(G)$. New: $n$ is a free parameter, constrained by the scanning law. Fitting all magnitude bins jointly per pixel absorbs crowding. The model uses the DR4 scanning law and data gaps, on HEALPix level 5.
- $S_\mathrm{sample}$: empirical fraction of Gaia sources passing the GBMS cuts in cells of $(\ell, b, G)$ (Castro-Ginard et al. 2023), via the GaiaUnlimited package.
- Fig. 6 results: Gaia DR4 is basically complete from $G \gtrsim 15$ to $G \lesssim 21$, then drops sharply. At bright magnitudes the median is still about 1, but the mean drops because of a few pixels. $S_\mathrm{sample}$ is reliable for $G \gtrsim 15$. Brighter, it is less constrained and falls back to the uninformative prior for $G \lesssim 7$.
- Released as `gbms_selection_function` (p. 9).
- Zettel: [[Completeness of Gaia DR4 astrophysical parameters, a within-catalogue ratio times the Gaia selection function]].

> [!math]- Derivation: why a binomial and why $n$ matters (my step)
> If a source at magnitude $G$ is detected on each scan with probability $\theta(G)$, and the satellite passed $n$ times, then $k$ = `astrometric_matched_transits` follows $P(k) = \binom{n}{k}\theta^k(1-\theta)^{n-k}$.
> Catalogue inclusion requires $k \ge k_\mathrm{min}$, so $S_\mathrm{Gaia} = \sum_{k\ge k_\mathrm{min}} P(k)$.
> If $n$ were fixed from the nominal scanning law, then dead time, data gaps or crowded-field losses would bias $\theta$ low. Fitting $n$ lets the model separate "the scan did not happen" from "the scan happened but the source was not detected".
> I did not read $k_\mathrm{min}$ in this paper; see the Castro-Ginard et al. (2026) paper.

## 4. The luminosity function
Method (p. 9):
- Sample: the abridged catalogue (37.9 million).
- Per HEALPix pixel, a limiting magnitude $m_\mathrm{lim}$ at 95% completeness from Sect. 3. The median is about 20.47 mag; the range is 19.25-20.79.
- Sources with $m_G > m_\mathrm{lim}$ are dropped. Each source gets $d_\mathrm{max}$ and a generalised $V_\mathrm{max}$, with density falling away from the plane (Eqs. 9-10 of the GCNS paper).
- $\phi = \sum_i 1/V_{\mathrm{max},i}$ per $M_G$ bin.
- A full Bayesian LF including 103 million extra sources with $8 < M_G < 9.5$ gave an indistinguishable result.
- Masses on the top axis come from the DR4 mass-magnitude relation.
- Zettels: [[1Vmax estimator]], [[Luminosity function definition]].

> [!math]- Derivation: $d_\mathrm{max}$ and the $V/V_\mathrm{max}$ test (my step)
> For a source of absolute magnitude $M_G$ at distance $d$ with apparent $G$: $m_\mathrm{lim} - G = 5\log_{10}(d_\mathrm{max}/d)$, so $d_\mathrm{max} = d\,10^{0.2(m_\mathrm{lim}-G)}$.
> For a uniform density and a complete sample, $V$ (volume out to the source) is uniformly distributed on $[0, V_\mathrm{max}]$. Then $\langle V/V_\mathrm{max}\rangle = \int_0^1 x\,dx = 0.5$.
> The paper uses generalised volumes, $V = \int_0^d \rho(\mathbf{r})/\rho_\odot\,dV$, so the same argument works with a disc density law. A mean below 0.5 means sources are missing at large distance (incompleteness). Above 0.5 means an excess at large distance (contamination) or a wrong density model.

Results (pp. 9-10):
- Within 100 pc the GBMS LF agrees with the GCNS LF. At $M_G \gtrsim 18$ it is more stable and has smaller errors than the GCNS.
- Small excess over $13 \lesssim M_G \le 15$.
- At the bright end, the LF without a distance limit falls below the GCNS. The astrometric quality cut removes distant bright stars. Volume-limited tests show no further decline beyond about 1 kpc.
- Prominent dip between $M_G = 16.5$ and $18.5$. Oscillations at 18-20 are within Poisson errors.
- Unresolved binaries: Gaia's resolution limit is 0.15 arcsec. A stricter cut, `ipd_frac_multi_peak` = 0 and RUWE < 1.4, lowers the normalisation but leaves the dip shape unchanged. Binary fractions also drop sharply at $M_G > 16$ (LeBlanc et al. 2026).

![gdr4 p211 lf](../../../assets/images/gdr4_p211_lf.png)
*Fig. 7 of DPACP-211, p. 9. LF of the abridged catalogue: full (red diamonds), within 100 pc (green triangles), GCNS (black). The bottom panel shows mean $V/V_\mathrm{max}$. Look at the bright end, where the red points fall below the others, and at the dip near $M_G \approx 17.6$.*

### 4.1 Number density versus $T_\mathrm{eff}$
Sources of $T_\mathrm{eff}$ (p. 10):

| Source table / module | Objects | $T_\mathrm{eff}$ range |
|---|---|---|
| `ap_xp`, ESP-UCD | about 1.6 million | about 1000-3000 K |
| `ap_xp`, GSP-Phot | about 26 million | about 2500-35,000 K |
| `ap_rvs`, GSP-Spec | about 140 thousand | about 3000-16,000 K |

- Only ESP-UCD is used, with 25 K bins and the `flags_espucd` quality cut. My text dump shows "flags_espucd, 3"; the comparison operator was lost (check p. 10). This leaves about 700 thousand objects.
- The LF-$T_\mathrm{eff}$ is shown in Fig. 8. Mean $V/V_\mathrm{max}$ stays close to 0.5, with some incompleteness at the hot edge.
- It is not corrected for the partial availability of $T_\mathrm{eff}$ or for the flag cut.

### 4.2 Moving group LFs
BANYAN Σ candidate members with `best_prob` ≥ 0.9 (Table 2, p. 10):

| Group | Age (Myr) | $d$ (pc) | Count | Volume (pc$^3$) |
|---|---|---|---|---|
| Octans-Near | 55 | 57 | 1968 | 142,288 |
| Corona-Ursa Major | 414 | 114 | 18,136 | 555,547 |
| Crius 203 | 670 | 59 | 2631 | 89,373 |

- Normalisation: the number in each bin divided by the volume of the 0.683 probability ellipsoid of the BANYAN 3-D Gaussian. For the Ursa Major corona, the overlap of its 20 Gaussian components is subtracted.
- Ursa Major corona shows a dip near $M_G \approx 18$, like the field. The other two have too few faint members to tell.
- These are candidate-member distributions, not intrinsic LFs. Field contamination is possible and RVs were not used. Differences between groups cannot yet be read as an age sequence (p. 11).
- Appendix C (pp. 33-34): the 2026 BANYAN Σ covers 8125 groups within 500 pc. Input is astrometry only, because only 1.1% of sources have RVs. About 2.1% (0.8 million) are candidate members of about 3900 groups. About 1% (0.4 million) have probability ≥ 90%. Largest samples: Ursa Major corona (about 24,000), Theia 6046 (about 15,000), Circinus molecular cloud (about 12,000).
- Columns: `banyan_best_hyp` (group abbreviation or 'FIELD') and `banyan_best_group_prob`.

## 5. Stellar activity across the Jao gap

### 5.1 The Jao gap
Method, after Jao & Feiden (2020) (p. 11):
1. Sample: 1,215,826 abridged stars within 200 pc.
2. Build the CAMD $(G_\mathrm{BP}-G_\mathrm{RP}, M_G)$ in 0.01 × 0.01 mag bins.
3. In each colour column, fit a skew-Gaussian in $M_G$.
4. New step: the centroid is not free per column. It is fixed to a cubic B-spline ridge line fitted to the first-pass centroids. This removes vertical striping.
5. Residual = data minus model. Zero-pad to 1200 × 1200, Fourier transform, apply a first-order Butterworth low-pass filter with $D_0 = 100$, then transform back.

> [!math]- Derivation: the Butterworth filter (my step)
> A Butterworth low-pass filter of order $n$ in 2-D frequency space has transfer function $H(u,v) = 1/[1 + (D(u,v)/D_0)^{2n}]$, where $D$ is the distance from the zero frequency.
> For $n = 1$: $H = 1/(1 + D^2/D_0^2)$. It falls off smoothly, so there is little ringing compared with a sharp cutoff.
> With a 1200-pixel array and $D_0 = 100$, structures smaller than about $1200/100 = 12$ pixels, i.e. 0.12 mag at 0.01 mag per pixel, are damped. Gap-sized features of a few tenths of a mag pass (my estimate of scale, not stated in the paper).
> The general form of $H$ is standard and was not printed in the paper; the paper gives only "first-order" and $D_0 = 100$.

Results:
- The Jao gap is the dominant residual feature, a narrow diagonal under-density.
- The filtered map shows several nearly parallel structures on both sides, so the lower main sequence is not one smooth locus.
- The residual background is smoother than in the DR2 analysis, thanks to the larger sample and the spline ridge.
- The gap is recovered with high significance, so it is intrinsic and not a reduction artefact (p. 11).

![gdr4 p211 jao residual](../../../assets/images/gdr4_p211_jao_residual.png)
*Fig. 10 of DPACP-211, p. 12. Left: residual CAMD after subtracting the skew-Gaussian model. Middle: Butterworth filtered residual ($D_0 = 100$). Right: the model. Look at $M_G \approx 10$-$10.5$, $G_\mathrm{BP}-G_\mathrm{RP} \approx 2.4$-$2.8$, where the white diagonal stripe is the Jao gap.*

### 5.2 Chromospheric activity
Data (pp. 11-12):
- Ca II IRT index $R'_\mathrm{IRT}$ (`activityindex`) from ESP-CS on RVS spectra.
- 150,208 reliable values out of 997,464 abridged stars within 200 pc, in the region studied. That is about seven times fewer than the full sample.
- RVS coverage is high on the brighter part of the lower main sequence and drops fast towards faint magnitudes.

Analysis:
- Quartile boundaries are $8.68\times10^{-6}$, $1.52\times10^{-5}$ and $2.18\times10^{-5}$. They are empirical percentiles, not physical thresholds.
- In each CAMD bin, the fraction of measured stars in each quartile is shown. This divides out the RVS sampling.

Results:
- Inside the Jao et al. (2023) envelopes, the overdensity shifts to higher $M_G$ (fainter) from Q1 to Q4. There is also a shift to bluer colours across the sequence, strongest for the most active stars.
- Q4 has a concentration above the ridge: young overluminous stars, maybe pre-main sequence, or unresolved binaries.
- No sharp discontinuity at the gap. The quartile mix changes over a broad region.
- Literature context: Jao et al. (2023) found a sharp drop in H alpha emission across the gap (640 M dwarfs). Jao & Youngblood (2025) found no jump in near-UV. The two are not inconsistent, since H alpha incidence and $R'_\mathrm{IRT}$ probe different levels of activity.

![gdr4 p211 activity](../../../assets/images/gdr4_p211_activity.png)
*Fig. 11 of DPACP-211, p. 13. CAMD of the sample and the fraction with $R'_\mathrm{IRT}$, then the four activity quartiles Q1-Q4. The most active quartile sits on the faint side of the ridge, with no break at the Jao gap.*

### 5.3 Rotation, spots and flares
Data (pp. 12-13):
- 106,271 stars with `best_rotation_period` and `mean_fit_amplitude` (`vari_rotation_modulation`).
- 4432 stars with flares, `flare_g_amplitude` (`vari_flaring_star`).
- Median per bin, at least 5 measurements per bin. Bins are 0.07 × 0.07 mag for rotation and amplitude, and 0.15 × 0.15 mag for flares.

Results:
- Faster rotators sit on the less luminous side of the sequence, longer periods on the more luminous side.
- Larger spot amplitudes and the most energetic flares are on the same faint side.
- Limitation: Gaia periods are mostly shorter than about 10 d. Slow M dwarf rotators (tens to over 100 d, as found by MEarth) are missing. So "no sharp transition at the gap" does not exclude a different behaviour of slow rotators (p. 13).
- Modulation amplitude depends on spot coverage, contrast, longitude distribution and inclination. It is not a direct measure of field strength.

### 5.4 Synthesis
All four diagnostics agree. The less luminous side of the lower main sequence holds stars with stronger Ca II emission, shorter detected periods, larger amplitudes and stronger flares. The Jao gap appears to be the centre of a broad, continuous reorganisation of magnetic properties near the onset of full convection, not a boundary between two regimes (p. 14). This does not contradict the known fast and slow rotator regimes; those just do not show up as a sharp spatial break at the gap.

## 6. Multiplicity (resolved pairs)
Context (p. 14):
- Field multiplicity is $22^{+6}_{-4}$% for low-mass stars (0.1-0.6 $M_\odot$, M0-M6 V) and $26\pm3$% for very low mass stars (≤ 0.1 $M_\odot$, M7 V and later).
- About 21% of low-mass systems that are multiple are higher order (Reid & Hawley 2005).
- Only pairs resolved by Gaia (> 0.15 arcsec) are studied here.

### 6.1 Selection
Abridged GBMS sources are matched against all 2 billion `gaia_source` rows (p. 14):

| Cut | Condition |
|---|---|
| Angular separation | $\theta\,[\mathrm{arcsec}] \le 100\,\varpi\,[\mathrm{mas}]$ ($\varpi$ of the GBMS star) |
| Parallax difference | $\lvert\varpi_1-\varpi_2\rvert < \max\left(1\ \mathrm{mas},\ 3\sqrt{\sigma_{\varpi_1}^2+\sigma_{\varpi_2}^2}\right)$ |
| Proper motion difference | $\Delta\mu < 0.2\,\mu_1$ |
| Proper motion direction | $\Delta\psi < 18^\circ$ |

- The queries were ADQL, run on parallax slices.
- Result: 2,115,396 binary candidates and 2,887,258 higher-order candidates (multiplicity ≤ 4) within 500 pc (p. 15). The 500 pc limit is there because chance alignments dominate beyond it.

> [!math]- Derivation: the separation cut is a fixed projected separation (my step)
> Projected separation $s\,[\mathrm{au}] = \theta\,[\mathrm{arcsec}]\times d\,[\mathrm{pc}]$ and $d = 1000/\varpi\,[\mathrm{mas}]$.
> So $\theta \le 100\,\varpi$ means $s \le 100\,\varpi \times 1000/\varpi = 10^5$ au.
> That matches the $10^5$ au right edge of the separation histograms in Fig. 13.
> The proper motion cut $\Delta\mu < 0.2\mu_1$ is scalar and loose. At large $s$ it lets in unbound comoving pairs; the paper says this on p. 15.

### 6.2 Chance alignment probability
Method from Lépine & Bongiorno (2007) and El-Badry et al. (2021) (p. 15):
1. Shift each GBMS entry slightly in RA to build a fake catalogue. Source density hardly changes, so chance pairs keep the same statistics but real pairs disappear.
2. Fit Gaussian KDEs in 7-D: angular separation, distance, parallax difference uncertainty, local sky density, tangential velocity, parallax difference over error, proper motion difference over error. Each axis is rescaled to an order-unity range.
3. $R(x) = N_\mathrm{chance}(x)/N_\mathrm{candidates}(x)$ (Eq. 5).
4. Three shifts (1, 0.7 and 0.5 deg) are averaged, i.e. the density is divided by three, to reduce noise.

### 6.3 Results
- High confidence ($R < 0.1$): 426,179 binaries and 240,818 higher-order multiples. Low confidence: 1,689,217 binaries and 2,646,440 multiples (p. 15).
- Check: 426,179 + 1,689,217 = 2,115,396 and 240,818 + 2,646,440 = 2,887,258 (my step). Both sums match.
- High-confidence multiples still cluster towards the Galactic centre and crowded fields, a sign of background contamination.
- The separation distribution resembles El-Badry et al. (2021) Fig. 2. Low-confidence counts rise steeply with separation.
- Cluster and moving group members fall mostly in the low-confidence sets.
- Unresolved inner pairs push triples into the binary count.
- $R$ can be pushed down to $10^{-10}$ for clean wide samples. A second peak beyond 10,000 au may be unbound comoving pairs.

![gdr4 p211 binaries sky](../../../assets/images/gdr4_p211_binaries_sky.png)
*Fig. 13 of DPACP-211, p. 16. Top: separation histograms for binaries (left) and higher-order multiples (right), high confidence in blue and low confidence in orange. Bottom: sky maps of the high-confidence sets. Look at where the orange curve crosses the blue near $10^4$ au, and at the Galactic centre and LMC concentration in the multiples map.*

Cross-match with other DR4 products (Table 3, p. 15):

| | `nss_resolved_pair` | `nss_resolved_pair_supp` | `optical_pair` |
|---|---|---|---|
| Binaries | 165,504 | 97 | 111,138 |
| High-confidence binaries | 160,369 | 90 | 26,262 |
| Multiples | 148,914 | 72 | 224,205 |
| High-confidence multiples | 71,418 | 41 | 28,480 |

- The text gives 97%, 93% and 24% of high-confidence binaries in NRP, NRPS and NOP. For multiples it gives 48%, 57% and 13% (p. 16).
- These percentages do not follow from the counts divided by 426,179 (160,369/426,179 is about 38%, my step). They are probably fractions of the binaries present in each table's footprint. The denominator is not stated; check p. 16.
- Zettel: [[Resolved pairs in Gaia DR4, common-parallax fits and the nss_resolved_pair table]].

### 6.4 Wide binary fraction
Results (p. 15, Fig. 14):
- 500 pc, high confidence, four mass bins (0.55-0.24, 0.24-0.09, 0.09-0.08, 0.08-0.06 $M_\odot$): $f_\mathrm{WB}$ = 2.2-4.2%, rising slightly towards the lowest bin (about L0-L8). The first bin edge, $M_G \approx 10.2$, is the Jao gap.
- 100 pc, M0.0-M7.0 V (parallax > 10 mas, about complete): 8.84%. The GCNS gives 3.4%.
- 25 pc: 11.5% (348 wide systems out of 3021 GBMS M stars). Literature: GCNS 4.8%, Winters et al. (2019) $7.9\pm0.8$ (including higher-order), LeBlanc et al. (2026) $8.7\pm0.5$%.
- Discrepancy: the conclusions (p. 24) quote 3.2%, 8.7% and 11.5% for 500, 100 and 25 pc. Sect. 6.4 gives a 2.2-4.2% range and 8.84%. Check pp. 15 and 24.
- The excess over the literature is probably due to unbound pairs, background contamination and unresolved multiples. Incompleteness at 500 pc works the other way.

> [!math]- Derivation: the 25 pc fraction and its binomial error (my step)
> $f = 348/3021 = 0.1152$, so 11.5% as printed.
> Binomial standard error: $\sigma_f = \sqrt{f(1-f)/N} = \sqrt{0.1152\times0.8848/3021} = \sqrt{3.37\times10^{-5}} \approx 0.0058$.
> So about $11.5 \pm 0.6$%. The paper gives no error for this number. The Fig. 14 error bars are binomial (caption, p. 16).
> Against LeBlanc's $8.7\pm0.5$%, the difference is $2.8$ points with a combined error of about 0.8, about $3.5\sigma$. So it is not noise. The paper's explanation is unbound pairs and contamination.

### 6.5 Other DR4 products and exoplanets
- Fig. 15 places 79 single-companion and 19 multiple-companion exoplanet candidates from the DR4 exoplanet paper (Sozzetti) on the separation vs distance plot of high-confidence GBMS binaries (p. 16).
- For unresolved multiplicity, the relevant tables are `nss_acceleration_astro`, `nss_two_body_orbit` and `nss_multiplicity`. The last holds sources in more than one pair, at most 20 within 4 arcsec, in crowded fields.

![gdr4 p211 binary sep](../../../assets/images/gdr4_p211_binary_sep.png)
*Fig. 15 of DPACP-211, p. 17. Projected separation vs distance for high confidence GBMS binaries found in other DR4 tables, with the DR4 exoplanet candidates (red triangles) that live in these binaries.*

## 7. Kinematic ages, chemodynamics, orbits

### 7.1 Kinematic ages
The age-velocity relation (AVR) of Aumer & Binney (2009), Eq. 6 (p. 17):
$$\sigma_\mathrm{tot} = \nu_{1,0}\left(\frac{\tau+\tau_1}{10+\tau_1}\right)^\beta,$$
- Valid ranges: $55.179 < \nu_{1,0} < 57.975$ km s$^{-1}$, $0.148 < \tau_1 < 0.261$ Gyr, $0.349 < \beta < 0.385$.
- Unweighted dispersion: $\sigma_\mathrm{tot} = (\sigma_U^2+\sigma_V^2+\sigma_W^2)^{1/2}$ (Eq. 7).
- Weighted version (Eq. 8): each component is weighted by $\lvert W_i\rvert$, and the $W$ term carries a factor 0.5.

Sample:
- Full velocities, $p > 0.5$, $\varpi/\sigma_\varpi > 10$, $r_\mathrm{med} < 300$ pc, BANYAN `best_hyp` = 'FIELD'.
- A thin disc probability $P_\mathrm{thin}$ from Kordopatis et al. (2013). Varying the cut between 0.2 and 0.7 had no significant effect.
- $M_G$ bins of 0.5 mag from 9.5 to 13.5, with at least 300 stars per bin.

Errors:
- 100 Monte Carlo draws of ra, dec, pmra, pmdec, RV and distance with correlations, giving $\sigma_\mathrm{stat}$. It is unrealistically small.
- Added in quadrature:
  - $\sigma_{\sigma\mathrm{tot}}$, from the parameter range;
  - $\sigma_\beta$, with $\beta$ from 0.25 to 0.50 (Table 3 of Aumer & Binney); this is the largest term;
  - $\sigma_{\sigma\mathrm{wtd}}$, weighted minus unweighted.

Result (Fig. 16):
- Roughly flat age between 3000 and 3600 K, with a small inflection near 3300 K (the convective transition). It is not significant given the errors.
- Ages rise below 3000 K, with large errors.

> [!math]- Derivation: inverting the AVR for an age (my step)
> From Eq. 6: $\left(\sigma/\nu_{1,0}\right)^{1/\beta} = (\tau+\tau_1)/(10+\tau_1)$, so
> $$\tau = (10+\tau_1)\left(\frac{\sigma_\mathrm{tot}}{\nu_{1,0}}\right)^{1/\beta} - \tau_1 \quad [\mathrm{Gyr}].$$
> Illustration with mid-range parameters $\nu_{1,0} = 57$, $\tau_1 = 0.2$, $\beta = 0.37$ and an assumed $\sigma_\mathrm{tot} = 40$ km s$^{-1}$ (my numbers, not from the paper):
> $40/57 = 0.702$, $\ln 0.702 = -0.354$, $\div 0.37 = -0.957$, $e^{-0.957} = 0.384$, then $10.2\times0.384 - 0.2 \approx 3.7$ Gyr.
> Sensitivity: $d\ln\tau/d\ln\sigma \approx 1/\beta \approx 2.7$. A 10% error in $\sigma$ gives about a 27% error in age. That is why $\beta$ dominates the error budget.

### 7.2 Chemodynamics
Sample (p. 18):
- Cross-match with `ap_rvs` (GSP-Spec, calibrated) gives 139,708 stars.
- Cuts `rvs_spec_sig_to_noise` > 10 and `logchisq_gspspec` < -3 leave 6892.

Results:
- $\sigma_\mathrm{RV} = 59.6\,[\alpha/\mathrm{Fe}] + 31.2$ km s$^{-1}$, with $R^2 = 0.833$ and $p = 0.0002$ (Fig. 17a caption, p. 19). The body text writes "R = 0.833"; the figure and conclusions say $R^2$.
- In the [M/H]-[α/Fe] plane there are two sequences separated by $0.2\pm0.078$ dex. They are traced with the 30th and 70th percentiles per [M/H] bin.
- GMM: low-α at -0.049 dex (66% of stars) and high-α at 0.089 dex (34%). Both have negative slopes with [M/H], -0.103 and -0.215. The paper calls these "nearly parallel".
- Kinematic ages of the low-α sample in [α/Fe] bins rise with α-enhancement (Fig. 18). This matches trends seen at higher masses.

### 7.3 Galactic orbits
Method (p. 18; Appendix A, p. 31):
- GravPot integrator. Columns: $R_\mathrm{peri}$, $R_\mathrm{apo}$, $e$, $Z_\mathrm{max}$, mean $L_Z$, mean Jacobi energy $E_J$, $E_\mathrm{max}$, $E_\mathrm{min}$.
- Solar position $R = 8$ kpc, $Z = 0$. $U_\odot = 9.5$, $V_\odot = 250.7$, $W_\odot = 8.56$ km s$^{-1}$. Orbits are integrated 1 Gyr backwards.
- Quality cuts: `radial_velocity_error` < 5 km s$^{-1}$, `pmra_error` and `pmdec_error` < 0.5 (mas yr$^{-1}$; the paper prints "mas"), $r_\mathrm{med}$ S/N > 10 with $\sigma_{r} = (r_\mathrm{hi}-r_\mathrm{lo})/2$, `ruwe` < 1.4. About 40% of the Gaia-RV and 50% of the non-Gaia-RV samples survive.

| | GravPot | Agama (axisymmetrised) |
|---|---|---|
| Fraction with $R_\mathrm{peri} < 10$ kpc and $e < 0.6$ | 98.5% | 96.8% (95.8-96.9% across Agama models) |
| Median $R_\mathrm{peri}$ (kpc) | 7.05 | 7.32 |
| Median $R_\mathrm{apo}$ (kpc) | 8.80 | 8.98 |
| Median $e$ | 0.137 | 0.132 |
| Median $Z_\mathrm{max}$ (kpc) | 0.265 | 0.225 |

- The $e$-$L_Z$ peak is near $L_Z \approx 2000$ kpc km s$^{-1}$, as expected for prograde disc orbits near the Sun.
- In the $E_\mathrm{char}$-$E_J$ plane ($E_\mathrm{char} = (E_\mathrm{min}+E_\mathrm{max})/2$), a tail reaches into the 1σ halo ellipse but also overlaps the 2σ disc ellipse. The paper calls these "dynamically hotter candidates", not halo stars (p. 18).

> [!math]- Derivation: a quick check of the median eccentricity (my step)
> With $e = (R_\mathrm{apo}-R_\mathrm{peri})/(R_\mathrm{apo}+R_\mathrm{peri})$ and the GravPot medians: $(8.80-7.05)/(8.80+7.05) = 1.75/15.85 = 0.110$.
> The printed median $e$ is 0.137. A median of ratios is not the ratio of medians, so they need not agree. The definition of $e$ is not printed in the paper; I assumed the usual one.

### Radial velocities in the catalogue (Appendix A)
- Priority order: Gaia DR4, then RAVE DR6, APOGEE DR17, GALAH DR4, GES DR5, LAMOST DR5 M-star VAC (p. 31). Within surveys: the highest-S/N RAVE spectrum, the APOGEE value with `radial_velocity_error_combined` and the smallest error, and the error-weighted LAMOST mean.
- 493,807 full-catalogue sources have an RV: 378,748 from Gaia and 115,059 external. In the abridged catalogue: 346,764 Gaia and 108,079 external. Under 1% of sources in every case.
- A footnote says sources without a DR3 match carry a large negative DR3 id because of an ingestion problem (p. 31).

## 8. The stellar-substellar boundary

### 8.1 Extra targets
- Sample: $M_G > 16$ (about the median of L0). The abridged catalogue has 3889 such sources (p. 20).
- Additions from the Gaia UCD sample (GUCDS), L0 or later:
  - 251 in the full but not the abridged catalogue;
  - 11 new with DR4 parallaxes;
  - 3 with DR3 five-parameter solutions only;
  - 61 with only two-parameter DR4 solutions, which get new five-parameter fits.
- Total 326 extra objects, so 4215 UCDs.

### 8.2 Epoch astrometry plus unWISE
Method (p. 20):
- unWISE W2 coadd positions (pixel about 6 arcsec, more than a decade of baseline). The coadds beat single exposures: about 20% more successful solutions and about 10% better precision.
- Tie to Gaia: gnomonic projection about the target's DR4 position at epoch 2017.5. A linear transform from mosaic to standard coordinates uses the 50 nearest Gaia stars.
- Joint linear model (Eq. 9), solved by weighted least squares:

$$\begin{aligned}
\xi &= \xi_0 + (t-t_0)\mu_\xi + P_\xi\varpi,\\
\eta &= \eta_0 + (t-t_0)\mu_\eta + P_\eta\varpi,\\
W &= \sin\theta\,\xi_0 + \cos\theta\,\eta_0 + (t-t_0)\sin\theta\,\mu_\xi + (t-t_0)\cos\theta\,\mu_\eta + P_W\varpi .
\end{aligned}$$

- $W$ is the Gaia along-scan centroid and $\theta$ the scan angle. $P_W$ is the along-scan parallax factor from the spacecraft position in `epoch_astrometry`. $P_\xi, P_\eta$ are the WISE parallax factors.
- Example: L6 dwarf 2MASS J14460061+0024519, 11 Gaia transits but no accepted DR4 solution. Result $\varpi = 42.8\pm1.7$ mas vs literature $40.3\pm1.2$ mas (Vrba et al. 2026).

> [!math]- Derivation: why Eq. 9 is one linear system (my step)
> Unknowns $\mathbf{x} = (\xi_0, \eta_0, \mu_\xi, \mu_\eta, \varpi)^T$.
> Each unWISE epoch gives two rows, $(1, 0, \Delta t, 0, P_\xi)$ and $(0, 1, 0, \Delta t, P_\eta)$.
> Each Gaia transit gives one row, $(\sin\theta, \cos\theta, \Delta t\sin\theta, \Delta t\cos\theta, P_W)$. Gaia measures only the along-scan projection of the position.
> Stack into $A\mathbf{x} = \mathbf{y}$ with weights $C^{-1}$ = diag$(1/\sigma_i^2)$. Then $\hat{\mathbf{x}} = (A^T C^{-1} A)^{-1}A^T C^{-1}\mathbf{y}$ and $\mathrm{Cov}(\hat{\mathbf{x}}) = (A^T C^{-1}A)^{-1}$.
> Gaia rows are precise but one-dimensional. WISE rows are coarse but two-dimensional and long-baseline. Together they fix all five parameters even when Gaia alone is degenerate.
> Note the projection convention: $W = \xi\sin\theta + \eta\cos\theta$, so $\theta$ is measured from north towards east. Compare [[Gaia DR4 epoch astrometry, local plane coordinates w and z and the scan angle theta]].

![gdr4 p211 ucd motion](../../../assets/images/gdr4_p211_ucd_motion.png)
*Fig. 22 of DPACP-211, p. 21. 2MASS J14460061+0024519: unWISE positions over 10 years (blue), Gaia along-scan CCD positions (red lines) and the fitted motion (green). This is how a solution is rebuilt for an ultracool dwarf that DR4 did not solve.*

### 8.3 Combining observations across source_ids
Example: L7pec 2MASS J00470038+6803543. Its transits are split over four `all_source_astrometry` entries within 2 arcsec (Table 4, p. 21):

| `source_id` | Q (`quality_flag`) | M (`matched_transits`) | W (`which_matched_semesters`) | Obs range |
|---|---|---|---|---|
| 529737834619080704 | 5 | 2 | 1 | 2015.01-2015.01 |
| 529737834619080576 | 0 | 7 | 62 | 2015.27-2017.15 |
| 529737834619080448 | 4 | 4 | 448 | 2017.62-2019.04 |
| 529737834619080320 | 5 | 5 | 1536 | 2019.30-2019.64 |

- Only ...576 is in `gaia_source`, and only with a two-parameter solution.
- Q = 4 means `astrometric_matched_transits` < 5. Q = 5 means the position error ellipse semi-major axis exceeds 100 mas (p. 22).
- To merge, all epochs must be referred to the same (ra0, dec0) of the primary id (Lindegren & Bastian 2022, App. D).

> [!math]- Derivation: decoding `which_matched_semesters` (my step)
> Treat W as a bit mask with bit $k-1$ for semester $k$.
> $1 = 2^0$, so semester 1. $62 = 2^1+2^2+2^3+2^4+2^5$, so semesters 2-6. $448 = 2^6+2^7+2^8$, so semesters 7-9. $1536 = 2^9+2^{10}$, so semesters 10-11.
> This reproduces the paper's reading (semester 1, 2-6, 7-9, 10-11, p. 22). The four ids cover consecutive time blocks, a signature of one fast-moving source split by the cross-match, not four objects. See [[Gaia cross-match, linking detections to sources and why wrong matches give spurious astrometry]].

Table 5 (p. 22):

| Data set | $\varpi$ (mas) | $\mu_{\alpha\ast}$ (mas/yr) | $\mu_\delta$ (mas/yr) |
|---|---|---|---|
| 1: transits of ...576 only | 40 ± 45 | 383.6 ± 5.2 | -195.1 ± 4.3 |
| 2: all four ids | 83.2 ± 4.7 | 383.0 ± 2.1 | -198.4 ± 1.7 |
| 3: Gaia plus unWISE | 76.9 ± 2.9 | 386.9 ± 1.0 | -200.3 ± 1.1 |

- Literature weighted mean: $81.92\pm1.31$ mas.
- For the 61 targets: a 2 arcsec match to `all_source_astrometry`, then visual checks against Pan-STARRS and VISTA. Merging split ids reduced the parallax error for all 30 targets with split ids.
- Reliable solutions need reduced $\chi^2 < 5$, $\varpi > 10$ mas and $\sigma_\varpi < 10$ mas.
- Transits per object range from 5 to 110. $\sigma_\varpi$ runs 1.1-9.6 mas (median 3.5). $\sigma_\mu$ runs 0.6-13.4 mas/yr (median 2.1). Nineteen objects with literature parallaxes agree.
- Table D.2 (CDS, `extra_recalculated`, 16 columns) includes `PARALLAX`, `PMRA`, `PMDEC` with errors, `CHI2`, `unWISE_Epochs_used`, `Gaia_Epochs_used` and `SpT_numeric` (70 = L0, 80 = T0) (p. 34). Table D.1 (`extra_recovered`) has `source_id` and `DATASET_SOURCE`.
- Zettels: [[Epoch astrometry in Gaia DR4, per-transit local plane coordinates that let you refit the astrometry yourself]], [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]].

### 8.4 The LF dip at the hydrogen-burning limit
Fig. 24 (pp. 22-23):
- 4215 objects, of which 866 have spectroscopic GUCDS types.
- Yellow and red objects at $M_G < 16$ are probably young or misclassified.
- Unclassified objects at $M_G = 16$-$17$ are mostly scattered M dwarfs. They thin out at 17-17.5.
- Objects more than 2σ from the median colour were inspected one by one. Blends, mismatches and misclassifications were removed.

Dip:
- At $M_G \approx 17.6$, the stellar-substellar transition.
- Adding the extra objects raises the trough only slightly and fills the fainter bins more. So the dip is unlikely to be incompleteness.
- Physical reading: below the hydrogen-burning mass, luminosity drops fast with mass, and brown dwarfs cool and fade. That depletes a band of luminosity. Further down, more massive brown dwarfs pile up as their cooling slows.
- Dust condensation and molecules also push flux into the IR.
- A full simulation of birth rate, atmospheres and evolution is left for later.

![gdr4 p211 ucd lf dip](../../../assets/images/gdr4_p211_ucd_lf_dip.png)
*Fig. 24 of DPACP-211, p. 23. Top: $G-G_\mathrm{RP}$ CAMD of the abridged plus extra UCDs, coloured by spectral type (cyan = no spectral type). Bottom: LF of abridged only (green) and abridged plus extra (blue). Look at the trough at $M_G \approx 17.6$, which the extra objects hardly fill.*

Zettel: [[Brown dwarf desert between the deuterium and hydrogen burning limits]] (a different topic, companion mass, but the same mass scale).

## Key numbers
| Quantity | Value | Page |
|---|---|---|
| Pre-selection | about 530M sources | 2 |
| Full GBMS | 89,284,316 (+89,872 `from_nss`) | 3, 2 |
| Abridged | 37,866,930 | 4 |
| `clean` | 21,328,437 (56% of abridged) | 7 |
| `inconsistent_ap` | 2,135,282 full / 682,383 abridged | 4 |
| SEAPipe sources in full | 2,316,095 | 4 |
| WD training stars | 328,337 ($Q_G > 9.5$) | 3 |
| RF positives | 1,271,391 | 3 |
| $m_\mathrm{lim}$ (95%) | median about 20.47, range 19.25-20.79 | 9 |
| Jao gap sample | 1,215,826 (200 pc) | 11 |
| $R'_\mathrm{IRT}$ sample | 150,208 of 997,464 | 11 |
| Rotation / flare samples | 106,271 / 4432 | 12 |
| Binaries (all / high conf.) | 2,115,396 / 426,179 | 15 |
| Multiples (all / high conf.) | 2,887,258 / 240,818 | 15 |
| Exoplanet candidates in GBMS binaries | 79 single + 19 multiple companion | 16 |
| GSP-Spec chemodynamic sample | 6892 | 18 |
| Extra UCDs | 326 (61 refit), total 4215 | 20 |
| LF dip | $M_G \approx 17.6$ | 22 |

## Using it
All code is **untested**. It uses only table and column names printed in the paper. The schema prefix of the PV tables in the archive is not given in the paper (check the archive table browser). The name of the RF score column and of the distance percentile columns other than `mg_r_med_geo` are not printed; check the datamodel.

Clean M dwarf sample with good photometry, no scan-angle problems, joined to `gaia_source`:
```sql
-- untested
SELECT g.source_id, g.mg_r_med_geo, g.corrected_excess_flux,
       g.corrected_excess_flux_sigma, s.parallax, s.parallax_error, s.ruwe
FROM gbms AS g
JOIN gaia_source AS s ON s.source_id = g.source_id
WHERE g.clean = 'true'
  AND g.scan_angle_spurious = 'false'
  AND ABS(g.corrected_excess_flux) < 3 * g.corrected_excess_flux_sigma
  AND s.ruwe < 1.4
```

GBMS hosts of DR4 exoplanet candidates, with their wide-companion status taken from the NSS tables:
```sql
-- untested; gaia_exoplanet_candidates columns from the datamodel (ch. 15 note)
SELECT e.source_id, e.gaia_candidate_id, e.solution_type,
       g.mg_r_med_geo, g.abridged, g.from_nss, g.banyan_best_hyp
FROM gaia_exoplanet_candidates AS e
JOIN gbms AS g ON g.source_id = e.source_id
```

Python, via astroquery:
```python
# untested
from astroquery.gaia import Gaia
q = """SELECT g.source_id, g.mg_r_med_geo, g.inconsistent_ap
       FROM gbms AS g WHERE g.abridged = 'true' AND g.mg_r_med_geo > 16"""
tab = Gaia.launch_job_async(q).get_results()
print(len(tab))  # compare with the 3889 sources at M_G > 16 in the abridged catalogue (p. 20)
```

The flag naming is inconsistent in the paper: `inconsistent_ap` (p. 4), `inconsistentAP` (p. 7) and `inconsistent_aps` (p. 31). Check the archive.

## DR3 comparison
- **GCNS (EDR3, 100 pc):** 331,312 sources. The GBMS recovers 99% of matched GCNS M dwarfs in the full catalogue and 95% in the abridged one. The GBMS LF has smaller errors at $M_G \gtrsim 18$ (p. 8, p. 9).
- **Wide binaries:** the GBMS fractions (8.84% at 100 pc, 11.5% at 25 pc) are higher than the GCNS ones (3.4%, 4.8%).
- **Jao gap:** DR2 work (Jao & Feiden 2020) had a noisier residual. DR4 with the spline ridge gives a smoother background and parallel fine structures.
- **New in DR4 and used here:** `epoch_astrometry` and `all_source_astrometry`, `tentative_parallax_bias`, `astrometry_origin`, `unreliable_astrometry`, the `spurious_signal` table, and `vari_rotation_modulation` / `vari_flaring_star`. The DR3-to-DR4 link uses `dr3_neighbourhood`.

## Caveats
- Extinction is ignored in $M_G$. That is fine near the Sun but not for distant or reddened sources (p. 2).
- NSS sources with missing `gaia_source` parallaxes were not in the paper's sample. They are in `gbms` with `from_nss`, but were not used. With `gaia_source`, add `nss_two_body_orbit` and `nss_acceleration_astro` yourself (p. 2).
- SEAPipe sources (2% of full) are excluded from the abridged catalogue. This is the main completeness loss, and it hits crowded or companion-rich fields (pp. 4, 7-8).
- $p$ is not calibrated. Only its ordering is meaningful (p. 5).
- The excess flux filter depends on the reference set. It removes 22% of GCNS stars at $3\sigma$ (p. 6).
- $S_\mathrm{sample}$ falls back to the prior for $G \lesssim 7$ (p. 8).
- LF bright-end deficit without a distance limit (quality cut). The $T_\mathrm{eff}$ LF is not corrected for the availability of $T_\mathrm{eff}$ (pp. 9-10).
- Moving group LFs are candidate-member distributions, selected without RVs (p. 10).
- $R'_\mathrm{IRT}$ follows the RVS selection. Rotation periods are biased to under about 10 d (pp. 11, 13).
- Wide binaries include unbound pairs and background, and $f_\mathrm{WB}$ is likely overestimated. The 500 pc and 100 pc numbers differ between Sect. 6.4 and the conclusions (pp. 15, 24).
- Table 3 percentages cannot be reproduced from the counts (p. 16).
- Kinematic age errors are dominated by the AVR parameter $\beta$, not by the data (p. 17).
- DR3 ids for sources without a DR3 match are large negative numbers (ingestion bug, p. 31).
- The abstract says "13,082,495 million sources" for the 500 pc subsample (p. 1). "Million" is a typo; it is 13 million.

## Discrepancies to check
- **Binary counts:** this paper (abstract and Sect. 6.3) gives 426,179 high-confidence binaries and 240,818 multiples. Documentation ch. 24.2 gives 340 199 and 303 760 for `gbms_multiples` (see [[14_Gaia_ESA_Archive_and_Performance_Verification]]). Check which is the released table.
- **Wide binary fractions:** Sect. 6.4 gives 2.2-4.2% (500 pc), 8.84% (100 pc) and 11.5% (25 pc). The conclusions give 3.2%, 8.7% and 11.5% (pp. 15, 24).
- **Formulas:** $\sigma_{C^\ast}$ formula form (p. 6), the negative-set formula without the factor 5 (p. 3), and the `flags_espucd` operator (p. 10).

## Thesis angle (exoplanet / astrometry)
- **Target list.** `gbms` with `clean` or `abridged` is a quality-graded M dwarf and UCD host sample. The astrometric signature scales as $\alpha \propto M_p a / (M_\star d)$. M dwarfs are light and close, so they give the largest $\alpha$ for a given planet. Background: [[M dwarfs as targets for small and habitable-zone planets]], [[Astrometric exoplanet detection and Gaia astrometry]].
- **False positive control.**
  - Use `gbms_multiples` to flag wide companions within $10^5$ au.
  - Use `phot_proc_flag` = 000100 together with `ipd_frac_multi_peak` > 20 as a marker of close neighbours.
  - Use `scan_angle_spurious` against spurious orbital signals.
  - All three map onto the false positive routes in [[Unresolved binary flux contamination and Gaia RUWE]].
- **Concrete exercise.**
  1. Take the 79 + 19 exoplanet candidates that sit in GBMS binaries (Fig. 15).
  2. For each, read $s$ and the companion's $\Delta G$.
  3. Estimate whether the companion could add photocentre motion at the reported period (it cannot if $s \gtrsim 10$ au and the period is short).
  4. Compare with the `solution_type` in `gaia_exoplanet_candidates`.
- **Method to copy.** Sect. 8.2-8.3 is a template for refitting an astrometric source yourself from `epoch_astrometry`. The same linear system with an added Keplerian term is how you would test a candidate orbit on faint red hosts. Merging split `source_id`s matters for high proper motion M dwarfs.
- **Activity as RV noise.** Q4 $R'_\mathrm{IRT}$ stars and short `best_rotation_period` stars sit on the faint side of the ridge. Those hosts will be harder for RV confirmation of astrometric candidates.

## Points to remember
- GBMS = non-WD DR4 sources with $M_G > 9.5$ from the posterior median distance. Full 89.3M, abridged 37.9M, `clean` 21.3M.
- Abridged = $p > 0.05$, ≥ 10 BP/RP obs, `unreliable_astrometry` not true, and no SEAPipe astrometry.
- The RF score $p$ is trained on main-sequence positives and negative-parallax negatives. It is monotonic but not linear in quality.
- SEAPipe exclusion is the main reason real M dwarfs are missing from the abridged catalogue (60-85% of losses against external catalogues).
- `phot_proc_flag` = 000100 (9.7% of abridged) causes the red parallel $G-G_\mathrm{RP}$ sequence, from sources with `ipd_frac_multi_peak` > 20.
- `corrected_excess_flux` and `corrected_excess_flux_sigma` are GBMS columns. Cutting at $\lvert C^\ast\rvert < n\sigma$ cleans the sample but removes real nearby stars.
- The selection function is $S_\mathrm{Gaia}\times S_\mathrm{sample}$, released as `gbms_selection_function`. Gaia DR4 is about complete for $15 \lesssim G \lesssim 21$.
- The LF matches the GCNS within 100 pc. There is a dip at $M_G \approx 16.5$-$18.5$, minimum near 17.6, robust to binarity cuts and to adding UCDs.
- The Jao gap is recovered from 1.2M stars. Activity (Ca II IRT, rotation, spots, flares) shifts smoothly across it, with no jump.
- Wide pairs: $s \le 10^5$ au from $\theta \le 100\varpi$. $R < 0.1$ gives 426,179 binaries and 240,818 multiples.
- Wide binary fractions are above the literature, because of unbound pairs and contamination.
- AVR ages: flat over 3000-3600 K. Errors are dominated by $\beta$.
- $\sigma_\mathrm{RV}$ rises with [α/Fe] (59.6 km s$^{-1}$ dex$^{-1}$). Two α sequences.
- Gaia epoch astrometry plus unWISE gives parallaxes for UCDs that DR4 did not solve. Split `source_id`s can be merged using `which_matched_semesters`.

## Questions to check yourself
1. Why is the GBMS cut placed at $M_G > 9.5$ mag and not at the Jao gap itself?
2. How is the abridged catalogue defined, and what does the random forest score $p$ measure?
3. Why were sources with SEAPipe astrometry excluded, and what does that cost?
4. What causes the parallel red sequence in the $G-G_\mathrm{RP}$ CAMD?
5. What do the four $R'_\mathrm{IRT}$ quartiles show about activity across the Jao gap, and why are they normalised per bin?
6. Why does $G - G_\mathrm{RP}$ give a cleaner sequence than $G_\mathrm{BP}-G_\mathrm{RP}$ for ultracool dwarfs?
7. Show that the angular separation cut corresponds to a fixed projected separation. What is it?
8. How is the chance alignment probability $R(x)$ estimated?
9. Why are the measured wide binary fractions probably overestimates?
10. Why is the LF dip at $M_G \approx 17.6$ thought to be real?
11. How can a UCD missing from `gaia_source` still get a parallax? Write down the observation equations.
12. What does $\langle V/V_\mathrm{max}\rangle = 0.5$ test?

> [!example]- Answers
> 1. The cut leaves a margin above the gap ($M_G \approx 10.2$) so the gap and the population just above it are both in the sample (p. 2).
> 2. ≥ 10 BP or RP observations, $p > 0.05$, `unreliable_astrometry` false or null, and `astrometry_origin` not SEAPipe. $p$ is the fraction of 1000 trees voting "good astrometry", from 14 quality columns. It is monotonic but not calibrated (pp. 3, 5).
> 3. They add a vertical contamination strip at $G_\mathrm{BP}-G_\mathrm{RP} \approx 1.5$-$2$ that distorts the faint LF. Five RF inputs are missing, so $p$ is useless for them. Cost: 2,316,095 sources, and the main loss of real M dwarfs, e.g. 74% of LAMOST losses and 60% of GCNS losses (p. 4, pp. 7-8).
> 4. Sources with `phot_proc_flag` = 000100, mostly with `ipd_frac_multi_peak` > 20, i.e. close companions or chance neighbours (p. 5, p. 6).
> 5. The overdensity shifts to fainter $M_G$ from Q1 to Q4, gradually, with no jump at the gap. Per-bin normalisation to the number of measured stars removes the strong RVS selection (p. 12).
> 6. UCDs are very faint in BP. The BP flux is noisy or missing, so $G_\mathrm{BP}-G_\mathrm{RP}$ scatters, while $G$ and $G_\mathrm{RP}$ stay well measured (p. 3, Fig. 2).
> 7. $s = \theta d = 100\varpi\cdot1000/\varpi = 10^5$ au (my step from the cut on p. 14).
> 8. Build shifted-RA copies (1, 0.7, 0.5 deg), fit 7-D KDEs to real and shifted pairs, and take the ratio $N_\mathrm{chance}/N_\mathrm{candidates}$ (p. 15).
> 9. Unbound comoving pairs pass the loose scalar proper motion cut, and background contamination and unresolved multiples add more. Incompleteness at 500 pc works the other way (p. 15, p. 24).
> 10. It survives `ipd_frac_multi_peak` = 0 and RUWE < 1.4. Binary fractions are low there. Adding 326 extra UCDs hardly fills it. It matches the expected luminosity drop at the hydrogen-burning limit (p. 10, p. 22).
> 11. Combine `epoch_astrometry` along-scan positions with unWISE W2 positions in Eq. 9 and solve by weighted least squares. Also merge split `source_id`s referred to one (ra0, dec0) (pp. 20-22).
> 12. Whether the sample is complete and the density model right. The mean is 0.5 for a uniform (generalised) distribution in the volume (my step; the statistic is on p. 9).

## Linked References
- [[The Jao gap and a gradual change in M dwarf magnetic activity at the fully convective boundary]]
- [[Gaia DR4 bottom of the main sequence catalogue gbms, M dwarfs and ultracool dwarfs for planet searches]]
- [[Gaia DR4 magnetic activity indicators from RVS, the Ca II IRT index and the H alpha index]]
- [[Unresolved binary flux contamination and Gaia RUWE]]
- [[Astrometric exoplanet detection and Gaia astrometry]]
- [[Gaia DR4 exoplanet candidates, why the release waited and what to expect]]
- [[Age-velocity relation and kinematic ages of a stellar population]]
- [[Chance alignment probability for wide binaries from a shifted comparison catalogue]]
- [[DPACP-305_Magnetic_Activity]]
- [[14_Gaia_ESA_Archive_and_Performance_Verification]]
- [[15_Datamodel_Key_Tables]]
- [[Gaia_DR4_MOC]]

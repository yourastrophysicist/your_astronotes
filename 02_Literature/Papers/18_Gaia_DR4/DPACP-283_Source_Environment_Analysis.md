---
layout: "default"
title: "DPACP-283 Source Environment Analysis"
---
# DPACP-283 Source Environment Analysis

## Metadata
- **Authors:** D. L. Harrison, P. W. Burgess, P. J. Osborne, D. Teyssier, A. Mora, M. Riello, D. W. Evans, M. Davidson, F. De Angeli, C. Fabricius, F. van Leeuwen, N. A. Walton
- **Publication:** Astronomy & Astrophysics, Gaia DR4 special issue (manuscript dated October 27, 2026; status: proofs). Cited elsewhere in DR4 as Harrison et al. (2026b).
- **PDF:** DR4-DPACP-283-Source_environment_analysis.pdf
- **Reference index:** [[Gaia_DR4_MOC]]
- **Companion notes:** the documentation chapter summary is in [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]; the residual images made with the same machinery are in [[DPACP-284_Diffuse_Light_Imaging]]; the competing crowded-field pipeline is [[DPACP-204_Crowded_Field_Image_Analysis]]; how its astrometry enters `gaia_source` is in [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]].

> **Source check (2026-12-02, pass 2).** Read the whole paper again, pages 1 to 11 of DR4-DPACP-283-Source_environment_analysis.pdf, including all tables and all twelve figure captions. Also read in the documentation: the SEAPipe consolidation section 18.3.2.1 with Eq. 18.1 and Table 18.11 (doc pp. 1344 to 1346), the `gaia_source_environment` and `residual_image` data model (doc pp. 2510 to 2516) and the `sea_env_flag` / `sea_num_detections` definitions (doc p. 1709, p. 1714). Column names are written with underscores as in the archive; the PDF renders them with spaces. Thesis remarks are my own.

## Executive summary
Most Gaia sources fainter than $G = 13$ are observed through one-dimensional windows. A companion that sits inside the window of a brighter source is never detected on board, and it biases the brighter source's flux and position, possibly with fake variability that follows the scan direction (p. 1). SEAPipe uses the many scan orientations of the mission to reconstruct a 2D image around each source, decides whether the source is single, multiple or extended, and for point-like multiples fits positions, proper motions, parallaxes and mean fluxes of all components with the Gaia ELSFs (p. 2).

DR4 is the first release where SEAPipe results enter the catalogue (p. 11). The headline numbers:

| Quantity | Value | Page |
|---|---|---|
| Sources considered | 2 793 009 568 | p. 4 |
| Successfully classified (`sea_env_flag` 0 to 3) | 1 375 008 574 | p. 4 |
| Multiple point sources (flag 1) | 106 696 093 | p. 4 |
| Extended primaries (flags 2 + 3) | 6 624 111 + 712 224 | p. 4 |
| Unique source IDs created, rows of `gaia_source_environment` | 217 242 690 | p. 8 |
| New sources unmatched to AGIS | 19 862 769 | p. 9 |
| `gaia_source` rows with `astrometry_origin = 'gaia_source_environment'` | 81 332 459 | p. 9 |
| `gaia_source` rows with `g_photometry_origin = 'gaia_source_environment'` | 17 408 738 | p. 9 |
| Input data volume | about 286 TB | p. 3 |
| Total runtime | about 670 h (28 days) | p. 3 |

Two problems found in validation shape how the product may be used. The flux-ratio error was not propagated into the secondaries, so secondary astrometric errors are mostly wrong and secondaries never win the consolidation; and the fixed flux ratio across transits made the SEAPipe epoch photometry fully correlated, so it was not published (p. 4, p. 11). The algorithms themselves were described earlier in Harrison et al. (2023); this paper is about the cycle 4 run and its integration (p. 1).

## 1. Introduction: why a source environment pipeline
The on-board detected source is called the primary or parent; companions found on ground are secondaries (p. 1). An unaccounted companion can:
- bias the flux of the primary, or create fictitious variability that correlates with scan direction;
- shift the measured position to the photocentre of primary plus companion.

The second effect is the one that matters for astrometric exoplanet work: a blend photocentre moves with scan angle and can mimic an astrometric signal (see [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]).

## 2. SEAPipe
### 2.1 Gaia need-to-knows (scanning law and windows)
- Gaia spins at 60 arcsec s$^{-1}$, with the spin axis at 45° to the Sun, precessing around the solar direction once every 63 days (p. 2).
- Coverage depends mainly on ecliptic latitude $\beta$. Transit counts peak at $\beta = \pm 45^\circ$, where a source may have 5 times the observations of a low-latitude source. Outside $\pm 45^\circ$ orientations are fairly uniform; between them a gap in orientation coverage opens and grows towards the ecliptic. At very low $\beta$ most passes come in two roughly orthogonal orientations that depend on ecliptic longitude.
- The focal plane has 106 CCDs in 7 across-scan rows and 17 along-scan strips. SEAPipe uses the 14 SM and 62 AF CCDs. A pass of the full focal plane is a FoV transit.
- A pixel subtends about 59 mas AL by 177 mas AC.

Window geometry, which sets everything about SEAPipe sensitivity (p. 2):

| On-board $G$ | SM window | AF window | AF sampling |
|---|---|---|---|
| $G < 13$ | 80 AL x 12 AC pixels | 18 AL x 12 AC pixels | 2D, one sample per pixel |
| $13 \le G < 16$ | 80 AL x 12 AC, binned samples | 18 AL pixels | 1D, binned across scan |
| $G \ge 16$ | 80 AL x 12 AC, binned samples | 12 AL pixels | 1D, binned across scan |

These classes are the window classes WC0, WC1, WC2 used in Sect. 2.5. With 59 mas pixels, an 18-pixel AF window spans about 1.06 arcsec AL and a 12-pixel window about 0.71 arcsec (my step: $18 \times 59$ and $12 \times 59$ mas). Half widths are 0.53 and 0.35 arcsec, which you can see in Figs. 1 and 4 below.

SEAPipe also needs the local plane coordinates (LPCs) of each window, given relative to a reference position $(\alpha_0, \delta_0)$, the barycentric geometric position of the primary at the DR4 reference epoch (p. 2).

### 2.2 Methods overview
**Image reconstruction** (algorithm of Harrison 2011). The problem is to stack mostly 1D samples without the primary's flux, smeared along each 1D sample, filling the whole image (p. 2):
1. For each output pixel, take the contributing samples with the lowest values (the fraction used is a user parameter) and average them with uniform weights. This gives an initial pixel value.
2. Add the remaining samples with weights that decrease progressively the more they differ from the initial value.

Samples that cross the primary are high, so they are down-weighted. The cost: the image does not conserve flux. It is used only for discovery and starting values.

> [!math]- Why a "lowest values first" estimator suppresses the primary (my illustration)
> Let pixel $k$ receive samples $s_{k,1}, \dots, s_{k,N}$ from $N$ transits at different scan angles $\theta_i$. A 1D AF sample integrates the 12 AC pixels, so
> $$s_{k,i} = \int_{\text{AC strip}} I(\mathbf{x})\,\mathrm{d}y + n_{k,i},$$
> and for any transit whose strip passes through the primary, $s_{k,i}$ carries the primary flux $F_1$ even when pixel $k$ is far from it. Only transits whose strip misses the primary give $s_{k,i} \approx I_k\,\Delta y + n_{k,i}$. Sorting the samples and averaging the lowest fraction $f$:
> $$\hat I_k^{(0)} = \frac{1}{fN}\sum_{i \in \text{lowest } fN} s_{k,i}$$
> estimates the uncontaminated level, provided at least $fN$ transits miss the primary. A weight like $w_{k,i} = g\!\left(\lvert s_{k,i} - \hat I_k^{(0)}\rvert/\sigma\right)$ with $g$ decreasing then lets in samples consistent with $\hat I_k^{(0)}$ (including a real companion seen in many orientations) and rejects strips dominated by $F_1$. The exact weight function is in Harrison (2011), not given in this paper. Since bright samples are suppressed, $\sum_k \hat I_k \ne$ total flux, hence "does not preserve flux".

**Image segregation** (Harrison et al. 2023). Finds sources in the reconstructed image, gives initial positions and magnitudes, and tests whether the primary is a point source or extended (galaxies are still detected on board, although the detection algorithm tries to avoid them). If the primary is extended, or has no companions, processing stops here. Only point-like primaries with companions go on (p. 2).

**Image parameter analysis (IPA).** A least-squares fit of mean fluxes, positions, proper motions and parallaxes of all components to the window samples, predicted with the Gaia ELSFs of Rowell et al. (2026) (p. 2).

> [!math]- The IPA model written out (my step, standard Gaia forward model)
> For component $j$ with parameters $\mathbf{a}_j = (\alpha_j, \delta_j, \varpi_j, \mu_{\alpha\ast,j}, \mu_{\delta,j})$ and mean flux $F_j$, the predicted value of sample $m$ in transit $t$ is
> $$\hat s_{t,m} = b_{t,m} + \sum_{j=1}^{N_c} F_j\, L_{t}\!\left(u_{t,m} - u_{t,j}(\mathbf{a}_j),\; v_{t,m} - v_{t,j}(\mathbf{a}_j)\right),$$
> where $L_t$ is the ELSF (or ePSF for 2D windows) for that CCD and transit, $(u, v)$ are AL and AC coordinates, $b$ is the background, and $u_{t,j}(\mathbf{a}_j)$ is the projected position of component $j$ at the transit time, including proper motion and the parallax factor. The fit minimises
> $$\chi^2 = \sum_{t,m} \frac{(s_{t,m} - \hat s_{t,m})^2}{\sigma_{t,m}^2}$$
> over all $5N_c + N_c$ parameters. One flux $F_j$ per component for the whole mission is the key simplification, and the root of the photometry problem in Sect. 2.4.

**Why stack on the co-moving LPC centroid.** Stacking at the catalogue reference position would smear a high proper motion primary, so it would be classified as extended, or the windows would not overlap at all. Stacking on the moving primary removes this. A companion detected in that stack must then share a similar motion, so IPA initialises secondary $\varpi$ and $\mu$ with the primary's values; starting from zeros tends not to converge (p. 3).

### 2.3 Cycle 4 processing
**Processability.** At least 10 usable transits and largest gap between neighbouring transit orientations $\le 92^\circ$. The ideal would be $90^\circ$; $92^\circ$ makes every sky position potentially processable (p. 3).

A transit is rejected if truncated, if all acquisition flags are bad, if all gates are complex or missing, if all LPC sample or LPC centroid data are missing, or if scan-rate data are missing. It counts as usable only with at least one usable window from SM1/SM2 (with matching FoV) or AF2 to AF9. A window is usable only with: a non-complex non-null gate, more than one sample, non-negative AC position, non-negative signal after local background subtraction, distance to last charge injection greater than 50 TDI, and non-missing LPC sample parameters (p. 3).

**Pipeline variant.** DR4 used the "vanilla" pipeline. The image subtraction pipeline, shown in Harrison et al. (2023) to be more complete at given purity, is expected for DR5. Personnel limits are the stated reason (p. 3, p. 5).

**Computing.** Input: astrometric observations, cross-match, LPC data, CCD bias estimates, attitude, about 286 TB. Cluster of 220 nodes, 5280 cores, 55 TB RAM, 2.3 PB disk, Apache Spark 3.2.0 on Hadoop 3.3.1, Java 11 (p. 3).

| Process (Table 1) | Runtime (h) |
|---|---|
| Input data set generation | 140.5 |
| Image reconstruction and segregation | 219.5 |
| Image parameter analysis | 301.0 |
| Validation and post processing | 9.0 |

**Intermediate outcomes** (Tables 2 and 3, p. 4):

| Status | Meaning | Count | % |
|---|---|---|---|
| `SinglePointSource` | one point source | 1 257 552 092 | 45.0250 |
| `NotEnoughUsableTransits` | fewer than 10 usable transits | 1 083 059 107 | 38.7775 |
| `NoSourcesFound` | nothing found in image | 231 126 561 | 8.2752 |
| `MultiplePointSources` | multiple point sources | 110 139 646 | 3.9434 |
| `MaxGapLimitExceededTransits` | orientation gap > 92°, no image | 89 134 440 | 3.1913 |
| Not attempted | non-finite input position errors | 11 715 343 | 0.4195 |
| `ExtPrimarySource` | extended primary, no others | 6 624 111 | 0.2372 |
| `NoPrimaryFoundSingle` | single source but > 0.2" from centre | 1 774 791 | 0.0635 |
| `MaxGapLimitExceededImage` | image made but coverage of used data insufficient | 1 162 530 | 0.0416 |
| `ExtPrimaryMultipleSources` | extended primary plus others | 712 224 | 0.0255 |
| `EmptyReconstructedImage` | windows misplaced from centroid | 5 254 | 0.0002 |
| `NoPrimaryFoundMultiple` | several sources, none within 0.2" | 3 469 | 0.0001 |
| Total | | 2 793 009 568 | 100 |

The 38.8% without enough transits is expected: 955 347 662 sources (34.2%) had fewer than 10 FoV transits matched at all, consistent with the AGIS 2-parameter and no-solution cases (p. 3).

IPA reclassified 3 443 553 multiple point sources: 3 424 054 became single point sources, 19 499 failed IPA (p. 3). Hence 110 139 646 minus 3 443 553 = 106 696 093 final multiples (my check, it matches Table 4).

**Final environment flag** (Table 4, p. 4). In the archive this is `sea_env_flag` in `all_source_astrometry` and `all_source_flags` (doc p. 1709, p. 1714):

| `sea_env_flag` | Meaning (doc wording) | Count |
|---|---|---|
| 0 | data consistent with a single point source | 1 260 976 146 |
| 1 | data consistent with multiple sources | 106 696 093 |
| 2 | not consistent with only point sources, primary extended | 6 624 111 |
| 3 | primary extended and additional sources found around it | 712 224 |
| Total | | 1 375 008 574 |

Next to it, `sea_num_detections` gives the number of components found by image segregation. It is always at least the number of components with published parameters, so a larger value hints at further low S/N sources rejected in IPA (doc p. 1709).

**Failure codes** (Table 5, p. 5):

| Code | Includes | Count |
|---|---|---|
| 0 Insufficient data | `NotEnoughUsableTransits`, `MaxGapLimitExceededTransits`, Not attempted | 1 183 908 890 |
| 1 Image reconstruction failure | `EmptyReconstructedImage`, `MaxGapLimitExceededImage` | 1 167 784 |
| 2 Image segregation failure | `MissingPrimary`, `NoSourcesFound`, `PrimaryTooFaintMultiple`, `ExtendedPrimaryTooFaintMultiple`, `NoPrimaryFoundSingle`, `NoPrimaryFoundMultiple` | 232 904 821 |
| 3 IPA failure | `ImageParamRejectsAll` | 19 499 |
| Total | | 1 418 000 994 |

**The scan-law offset and its fix.** Comparing SEAPipe with AGIS showed small systematic offsets that correlated with the scanning law. The fault was in SEAPipe. Rerunning IPA was too expensive, so the epoch photometry step (still to run) was used to extract positions as well as fluxes, and updated astrometric parameters were made from those positions. The offset went away, but the secondary errors became underestimated (p. 3). This is the origin of the caveats below.

### 2.4 Photometry
SEAPipe fits one flux per source. To follow the standard photometric route (calibrate epoch fluxes, then average), epoch fluxes were extracted by reusing part of IDU, which fits a template to the window. The template needs the flux ratio and projected separation of the components; here SEAPipe provided them, whereas IDU normally derives them from the AF2 to AF9 averages within each transit (p. 4).

Calibration (Evans et al. 2026, summary only here): large scale (LS) and small scale (SS) components. LS is split into LS1 (AC response variations, AC flux loss, everything except colour) and LS2 (colour term only). LS2 needs a colour: primaries use the system mean from BP/RP synthetic photometry used in PhotPipe, or a default $G_{BP} - G_{RP} = 1.5$ when missing. Non-primary components always get the default colour. Weighted mean fluxes use sigma clipping (p. 4).

#### 2.4.1 Validation of photometry
- Secondary errors were strongly underestimated: the flux-ratio error was not propagated into the AstroElementaries (internal format) passed to PhotPipe (p. 4).
- With one SEAPipe flux per component, the secondary flux is a fixed fraction of the primary in every transit. Epoch photometry of components is fully correlated and useless for variability. The faintest components show far less scatter than expected, because all components inherit the accuracy of the brightest one.
- For systems wide enough to get separate windows in some scans, the main photometric pipeline also produced photometry. The comparison showed SEAPipe photometry was not reliable for any component (p. 5).

Outcome: no SEAPipe epoch photometry published; SEAPipe photometry enters `gaia_source` only when it is the only photometry for the object; mean photometry is in `gaia_source_environment` with limited precision and no quoted accuracy. It was too late in the schedule to fix for DR4 (p. 5).

> [!math]- Why a fixed flux ratio makes epoch photometry fully correlated (my step)
> With a template fixed at ratio $r = F_2/F_1$, each transit fits one amplitude $A_t$ to the window, and the components are $F_{1,t} = A_t/(1+r)$, $F_{2,t} = r A_t/(1+r)$. Then
> $$\mathrm{Corr}(F_{1,t}, F_{2,t}) = \frac{r\,\mathrm{Var}(A_t)/(1+r)^2}{\sqrt{\mathrm{Var}(A_t)/(1+r)^2 \cdot r^2\mathrm{Var}(A_t)/(1+r)^2}} = 1 .$$
> The fractional scatter of $F_{2,t}$ equals that of $A_t$, which is set by the total (mostly primary) flux. A component $\Delta G = 4$ mag fainter therefore shows the scatter of the bright star, far below its own photon noise. That is what the validation found.

### 2.5 Detection sensitivity (approximate selection function)
The reporting threshold was $\mathrm{S/N} = 10$, where the vanilla pipeline purity is expected to be about 99% from Harrison et al. (2023) (p. 5). The goal here is a selection function (detection probability versus separation and $\Delta G$), not a completeness for an assumed population. Method: inject fake point sources, built with the ELSFs, into the window data of real Gaia sources and rerun SEAPipe.

![gdr4 p283 recovery g14](../../../assets/images/gdr4_p283_recovery_g14.png)
*Fig. 1 of DPACP-283, p. 5. Recovery fraction of injected companions around $G \sim 14$ primaries versus separation and $\Delta G$. Nothing is recovered inside about 0.2 arcsec, then a steep rise; full recovery to $\Delta G \approx 4$ out to about 1.2 arcsec, then a decline where AF windows stop covering the companion on every transit.*

![gdr4 p283 injection recovery](../../../assets/images/gdr4_p283_injection_recovery.png)
*Fig. 2 of DPACP-283, p. 5. $\Delta G$ at 50% recovery versus separation for primaries $G = 8.5$ to 19.5 in 1 mag steps, coloured by window class. WC0 and WC1 curves rise and then peak; WC2 curves plateau at lower $\Delta G$.*

Reading Fig. 2 (p. 7):
- **WC0 and WC1 ($G < 16$, 18-pixel AF windows):** contrast limited. Residual primary flux sets the limit. The detectable $\Delta G$ rises steeply with separation and peaks at the edge of the region that always receives AF data in every transit, slightly inside half the AF window width because the window is not perfectly centred. Beyond that it declines as fewer transits cover the location.
- **WC2 ($G \ge 16$, 12-pixel AF windows):** after the initial rise the curve plateaus at different levels. The limit is the noise floor, not the primary.
- Magnitudes 8.5 to 19.5 in integer-plus-half steps avoid the class boundaries at 13 and 16.

Real detections around $G = 14$ primaries (Fig. 3, p. 6) agree broadly with the Besançon model companion distribution (Robin et al. 2012) times the region SEAPipe can reach (p. 7).

**Scan-law imprint near the ecliptic.** The region $\lvert\beta\rvert < 5^\circ$, $265^\circ < \lambda < 275^\circ$ is where the Galactic centre is closest to the ecliptic, so many companions are found and scan effects become visible (p. 7).

![gdr4 p283 lowbeta cross](../../../assets/images/gdr4_p283_lowbeta_cross.png)
*Fig. 4 of DPACP-283, p. 6. Secondary positions relative to their primaries for $\lvert\beta\rvert < 5^\circ$, $265^\circ < \lambda < 275^\circ$ (North up, East left). Red dotted rectangles: the $G > 16$ AF windows along the two dominant scan directions. Note the X-shaped excess along the window axes, and the oval elongated North-South.*

- **The cross.** At low $\beta$ almost all transits come along two near-orthogonal directions (Fig. 5 of the paper, a polar plot of scan angle; scan angle $\theta = 0^\circ$ when the FoV moves to local North, $90^\circ$ to local East). The excess lies in the middle of the AF windows of these two directions. Probable cause: the reconstruction suppresses primary flux in the long 1D samples, but where a real source lines up with a dominant scan direction, the sheer number of scans makes a high value more likely, so detection is favoured. Prediction: the excess should grow for fainter secondaries. Fig. 6 confirms it, with the lines at $\varphi \approx 45^\circ$ and $135^\circ$ rising steeply at the faint end (p. 7).
- **The North-South oval.** SM windows have the same AC width as AF but are much longer AL. Transits between the two dominant directions place the long SM dimension roughly North-South, giving extra coverage there; there are no transits that would do the same East-West (p. 7).
- Injection-recovery confirms both patterns, so they affect real detections.

In Fig. 6 the excess is $N_{\rm sec}/N_{\rm exp}$, where $N_{\rm exp}$ is the number of secondaries in a magnitude bin divided by the number of position-angle bins, that is, the count expected for an isotropic distribution. They define $\varphi = 90^\circ$ as North/South and $\varphi = 0^\circ$ as East/West, folding $180^\circ$ onto $0^\circ$ (p. 6).

## 3. Source consolidation
Two modules process the multiple-source results: the Source Consolidator (SCON), which decides whether SEAPipe sources were also found elsewhere, and the Consolidation Integrator (COIN), which builds `gaia_source` (p. 7). Details are in documentation chapter 18 (Utrilla et al. 2026).

### 3.1 The Source Consolidator
Four steps (p. 7, p. 8):
1. **Source IDs.** Each component gets a new `source_id` built from the parent's `source_id` (`parent_source_id`) by incrementing the least-significant "component" bits (Bastian and Portell 2020). 217 242 690 such IDs exist, all in `gaia_source_environment`.
2. **Internal duplicates.** Overlapping environments of nearby parents find the same component twice. Two SEAPipe sources closer than 80 mas are duplicates; one winner is kept. 9 848 710 sources are involved: 4 923 149 winners and 4 925 561 losers (more losers than winners because a scenario can have several duplicates). Field: `astrometric_duplicate_source_id`.
3. **Cross-match** against AGIS and against the crowded-field pipeline, radius 120 mas. The SEAPipe versus SIF-CF cross-match could not run inside SCON and was done with an ADQL query (footnote 1, p. 8).
4. **Best astrometry** among matched pairs.

Table 6 (p. 9):

| Cross-match | Matched AGIS | Matched SEAPipe primaries | Matched SEAPipe secondaries | Matched CF | Unmatched SEAPipe | Unmatched CF | Dup. SEAPipe | Dup. CF |
|---|---|---|---|---|---|---|---|---|
| SEAPipe vs AGIS | 205 934 187 | 103 365 757 | 89 088 603 | n/a | 19 862 769 | n/a | 4 925 561 | n/a |
| SEAPipe vs CF | n/a | 1 132 336 | 1 164 089 | 2 294 671 | 210 020 704 | 17 423 263 | 4 925 561 | 1 153 |

Primaries are components SCON considers to be the parent itself, field `matched_to_parent` in `gaia_source_environment`. Duplicates are not counted in the unmatched column but are still tagged `matched = false` (p. 8).

| `matched_to_parent` | Meaning (doc p. 2514) |
|---|---|
| 0 | No |
| 1 | Yes |
| 2 | Yes, one of several |
| 3 | Cannot determine |

![gdr4 p283 mag matched](../../../assets/images/gdr4_p283_mag_matched.png)
*Fig. 7 of DPACP-283, p. 7. $G$ distribution of SEAPipe sources: matched (blue), unmatched (orange), duplication losers (green). Unmatched sources dominate beyond $G \approx 21.5$; they are the faint companions the on-board detection missed.*

![gdr4 p283 dmag sep](../../../assets/images/gdr4_p283_dmag_sep.png)
*Fig. 8 of DPACP-283, p. 8. $\Delta G$ (parent minus SEAPipe) versus separation, matched (top) and unmatched (bottom). The blob at zero separation and $\Delta G \approx 0$ in the top panel is the primaries rediscovered. Secondaries span separations out to about 2.5 arcsec and are mostly fainter, down to $\Delta G \approx -6$. The dashed line marks the 120 mas match radius. Parents with `unreliable_g` set in `all_source_photometry` are left out.*

**Winner rules (documentation, Eq. 18.1).** When an AGIS 6-parameter solution meets a SEAPipe 5-parameter solution, SCON compares
$$\mathrm{QUADSUM} = \sqrt{\sigma_{\mu_{\alpha*}}^2 + \sigma_{\mu_\delta}^2 + (0.445\,\sigma_\varpi)^2}$$
computed for each module, and the ratio AGIS/SEAPipe is published as `astrometric_error_ratio`. A ratio above 1 means SEAPipe wins (doc p. 1345). Results land in `all_source_match` with fields `rule` and `winner`.

> [!math]- Where the 0.445 comes from (my reading)
> QUADSUM mixes errors of different units (mas yr$^{-1}$ and mas). The factor rescales $\sigma_\varpi$ so that parallax and proper motion enter with comparable weight for a typical DR4 solution. The paper says primaries show $\sigma_\varpi/\sigma_{\mu_\delta}$ peaking above unity, "consistent with the expectations for Gaia DR4 comprising 5.5 yr of data", and that this ratio is used in the consolidation comparison (p. 11). In Fig. 12 the primary peak sits near 2, so $0.445\,\sigma_\varpi \approx \sigma_{\mu_\delta}$ for a normal solution and the three terms in QUADSUM are of the same size. A heuristic for the scaling: for a uniform sampling over a baseline $T$, $\sigma_\mu \propto \sigma_\varpi/T$ up to a geometry factor, so the ratio $\sigma_\varpi/\sigma_\mu$ grows with $T$ (my step; the exact factor depends on the scanning law and is not derived in either source).

Selected counts from Table 18.11 (doc p. 1346):

| SEAPipe sol. | AGIS sol. | Winner | Rule | Pairs | Note |
|---|---|---|---|---|---|
| 5p | 6p | SEAPipe | 3A | 64 876 748 | primary, QUADSUM ratio check |
| 5p | 6p | AGIS | 3B | 118 406 545 | QUADSUM ratio check |
| 5p | 2p | SEAPipe | 2B | 7 881 234 | secondary |
| 5p | 0p | AGIS | 1B | 82 034 | secondary |
| 5p | none | SEAPipe | n/a | 19 591 303 | unmatched |
| 5p | none | n/a | n/a | 4 548 526 | duplicate |
| 2p | 6p | AGIS | 8 | 659 238 | |
| 2p | none | SEAPipe | n/a | 270 524 | unmatched |
| Any | Any | AGIS or SEAPipe | 10000 | 337 474 | multiple matches, winner drawn randomly |

Secondaries are always set as losers regardless of these rules, because their errors were not computed correctly (p. 9, doc p. 1345). Overall SEAPipe astrometry is preferred over AGIS in about two thirds of cases and over CF in about half (p. 9). Fig. 9 shows the winning fraction versus $G$, reaching 100% at the faint end because unmatched SEAPipe sources count as winners by construction.

### 3.2 The Consolidation Integrator
- A main-catalogue source matched to a SEAPipe source of better astrometry gets the SEAPipe astrometry in `gaia_source`, with `astrometry_origin = 'gaia_source_environment'`: 81 332 459 rows (p. 9).
- Not every SEAPipe winner supersedes AGIS: non-single-star solutions have top priority (Arenou et al. 2026).
- Unmatched SEAPipe sources are added as new `gaia_source` rows. The same is done for CF sources unmatched to AGIS, so one object can appear twice with two IDs. These pairs are flagged `both_in_gaia_source = true` in `crowded_field_source_environment_match`.
- Photometry: no superseding for matched SEAPipe sources. Eligible unmatched sources (only those processed by IPA, footnote 2) carry SEAPipe photometry with `g_photometry_origin = 'gaia_source_environment'`: 17 408 738 rows. Use with caution.

## 4. Comparison with AGIS
### 4.1 Scene resolution
![gdr4 p283 scene scenarios](../../../assets/images/gdr4_p283_scene_scenarios.png)
*Fig. 10 of DPACP-283, p. 9. Left: SEAPipe confirms all sources of the main cross-match. Centre: the main catalogue had only the blended photocentre; SEAPipe resolves two components. Right: SEAPipe finds an extra companion (an unmatched source).*

The centre case is the one that matters for astrometric planet searches: an AGIS "single star" that is really a photocentre of two sources (p. 10).

### 4.2 Astrometric solution quality
#### 4.2.1 Primaries
![gdr4 p283 plx err agis](../../../assets/images/gdr4_p283_plx_err_agis.png)
*Fig. 11 of DPACP-283, p. 9. Median parallax error versus $G$: SEAPipe primaries (solid), AGIS for the same sources (dashed), AGIS sources not in SEAPipe scenarios with reliable astrometry (dotted). For $G \lesssim 14$ SEAPipe roughly halves the AGIS error of these crowded stars and approaches the isolated-star floor; fainter, the three converge.*

SEAPipe errors are smaller than AGIS for bright primaries but still larger than for isolated AGIS stars; similar for proper motions. SEAPipe fits non-isolated bright stars better than AGIS (p. 10).

#### 4.2.2 Secondaries
![gdr4 p283 secondary errors](../../../assets/images/gdr4_p283_secondary_errors.png)
*Fig. 12 of DPACP-283, p. 10. Top: secondary/primary error ratios; the spike at 1 is truncated (four times higher than shown). Middle: $\sigma_\varpi/\sigma_{\mu_\delta}$; primaries peak near 2, secondaries show a second peak near 0.45. Bottom: fraction of anomalous secondaries versus distance to the parent: "too similar to primary" dominates below about 350 mas, "too large proper motion errors" grows beyond about 400 mas.*

Two anomalies (p. 10, p. 11):
1. Secondary and primary errors are virtually the same although secondaries are typically up to 4 mag fainter. Cause: the unpropagated flux-ratio error, carried into astrometry by the epoch-photometry positions used to remove the scan-law offset.
2. A population with larger secondary errors, but with proper motion errors inflated more than parallax errors. This is unphysical. In $\sigma_\varpi/\sigma_{\mu_\delta}$ it forms a second peak centred near 0.45. No explanation found. A ratio below 1 is used as an arbitrary threshold for "unusually large" proper motion errors.

A majority of secondary formal errors are anomalous for one of the two reasons. Users should derive their own uncertainty estimates for SEAPipe secondaries (p. 11).

## 5. Discussion and outlook
DR4 is the first release with SEAPipe in the catalogue. Despite the issues, it shows that some "single" sources are blends, and it brings crowded-star astrometry close to isolated-star quality. Cycle 5 will fix the issues and run the image subtraction pipeline, which is more sensitive at small separations where most companions are expected (Robin et al. 2012) (p. 11).

## Archive products and columns
`gaia_source_environment` columns (doc pp. 2510 to 2515): `solution_id`, `designation`, `source_id`, `parent_source_id`, `astrometry_origin`, `ref_epoch`, `matched`, `ra`, `ra_error`, `dec`, `dec_error`, `parallax`, `parallax_error`, `parallax_over_error`, `pm`, `pmra`, `pmra_error`, `pmdec`, `pmdec_error`, `astrometric_n_obs`, `astrometric_dof`, `astrometric_chi2`, `phot_g_mean_mag`, `phot_g_n_obs`, `astrometric_duplicate_source_id`, `distance_to_parent_source`, `parent_env_flag`, `matched_to_parent`, `l`, `b`, `ecl_lon`, `ecl_lat`, `healpix29`.

| Column / table | What to know |
|---|---|
| `phot_g_mean_mag` | computed on uncalibrated CCD fluxes, limited to 2 decimals to signal non-standard photometry (doc p. 2513) |
| `astrometric_duplicate_source_id` | equal to `source_id` means preferred member of a duplicate group; empty means no duplicates (doc p. 2513) |
| `distance_to_parent_source` | mas, to the AGIS position of the parent |
| `parent_env_flag` | only 1 (multiple) and 3 (extended plus others) defined (doc p. 2514) |
| `sea_env_flag`, `sea_num_detections` | in `all_source_astrometry` and `all_source_flags` (doc pp. 1709, 1714) |
| `all_source_match` | `sea_source_id`, `rule`, `winner`, `astrometric_error_ratio` (doc pp. 1344 to 1345) |
| `crowded_field_source_environment_match` | `both_in_gaia_source` for CF/SEAPipe duplicates |
| `residual_image` (DataLink) | 102 x 102 pixels of 30 mas, primary removed, with mask; see [[DPACP-284_Diffuse_Light_Imaging]] (doc p. 2516) |

## Using it
All blocks untested. Table and column names as printed in the paper and the documentation.

Environment of a list of target stars (flag and number of detections):
```sql
-- untested
SELECT f.source_id, f.sea_env_flag, f.sea_num_detections
FROM gaiadr4.all_source_flags AS f
WHERE f.source_id IN (/* your host star source_ids */)
```

All SEAPipe components found around one host, with separation and magnitude:
```sql
-- untested
SELECT e.source_id, e.matched_to_parent, e.distance_to_parent_source,
       e.phot_g_mean_mag, e.parallax, e.parallax_error,
       e.pmra, e.pmdec, e.astrometric_duplicate_source_id, e.matched
FROM gaiadr4.gaia_source_environment AS e
WHERE e.parent_source_id = 1234567890123456789   -- replace
ORDER BY e.distance_to_parent_source
```

Hosts whose `gaia_source` astrometry came from SEAPipe:
```sql
-- untested
SELECT g.source_id, g.astrometry_origin, g.parallax, g.parallax_error
FROM gaiadr4.gaia_source AS g
WHERE g.astrometry_origin = 'gaia_source_environment'
  AND g.source_id IN (/* targets */)
```

The documentation's query for sources wrongly flagged `matched = false` (doc p. 1344):
```sql
-- untested, copied from doc p. 1344
select distinct(gse.source_id) from gaiadr4.gaia_source_environment as gse
inner join gaiadr4.all_source_match as asm
on asm.sea_source_id = gse.source_id
where gse.matched = 'false'
```

Python, dropping SEAPipe duplication losers before counting companions (untested):
```python
# untested; df is a gaia_source_environment query result (pandas)
keep = df["astrometric_duplicate_source_id"].isna() | (df["astrometric_duplicate_source_id"] == df["source_id"])
companions = df[keep & (df["matched_to_parent"] == 0)]
```

## Comparison with DR3
DR3 had no SEAPipe results in the catalogue; DR4 is the first release that integrates them (p. 11). The consolidated `gaia_source` with `astrometry_origin` is new in DR4 (p. 9); see [[What is new in Gaia DR4 compared with DR3, 66 months, epoch data for everything and a consolidated gaia_source]].

## Caveats and known limitations
- **Secondary astrometric errors are unreliable.** Below about 350 mas they copy the primary's errors; at larger separations a population has proper motion errors inflated more than parallax errors ($\sigma_\varpi/\sigma_{\mu_\delta}$ peak near 0.45). Secondaries always lose in SCON. Estimate your own errors (p. 11).
- **Photometry.** No SEAPipe epoch photometry. Mean photometry has limited precision and no quoted accuracy. Non-primary components are calibrated with default colour $G_{BP} - G_{RP} = 1.5$ (p. 4, p. 5).
- **SEAPipe and CF duplicates in `gaia_source`**, flagged `both_in_gaia_source = true` (p. 9).
- **Bug in `matched`:** it reports 32 753 330 unmatched sources against the nominal XM; the true number is 24 788 330, so 7 965 000 appear unmatched but have a match in `all_source_match` (doc p. 1344).
- **942 spurious sources** too close to each other for SEAPipe resolution were meant to be removed but were published in `gaia_source_environment` (doc pp. 1344 to 1345).
- **Scan-law dependent selection.** Near the ecliptic the detection probability depends on position angle (cross and oval patterns). Do not treat companion position angles there as isotropic (p. 7).
- **No image subtraction in DR4.** Close, high-contrast companions are missed; nothing is recovered inside about 0.2 arcsec at $G \sim 14$ (Fig. 1) (p. 3).
- **Coverage.** 38.8% of sources had too few usable transits and are not classified; a missing `sea_env_flag` means "not analysed", not "single".
- `phot_g_mean_mag` in `gaia_source_environment` is from uncalibrated CCD fluxes (doc p. 2513).
- The table is listed with known issues on the ESA COSMOS pages (doc p. 2510).

## Thesis angle
- **Vetting hosts.** For every astrometric planet candidate, query `sea_env_flag` and `sea_num_detections`. Flag 1 or 3 means a companion within the SEAPipe field. Flag 2 means the "star" looks extended. Either can make the photocentre wobble with scan angle.
- **Choosing astrometry.** If the host's `astrometry_origin` is `gaia_source_environment`, its formal errors are those of a primary, which are fine and better than AGIS for $G \lesssim 14$ (Fig. 11). If the host is itself a SEAPipe secondary, do not trust its errors.
- **Using the selection function.** Fig. 2 gives the contrast curve: at $G \sim 14$, full sensitivity to $\Delta G \approx 4$ between about 0.25 and 1.2 arcsec (Fig. 1). A host with `sea_env_flag = 0` has no companion in that box, which is a quantitative statement for false-positive analysis. Inside 0.2 arcsec SEAPipe says nothing.
- **Transit dilution.** Unmatched SEAPipe companions are extra flux in large photometric apertures (TESS, PLATO). Their $G$ is indicative only.
- **Open points.** The 0.45 proper motion error population is unexplained. DR5 with image subtraction should push to smaller separations.

## Points to remember
- SEAPipe reconstructs a 2D image around each source from multi-orientation 1D windows, then classifies and fits (p. 2).
- The reconstruction down-weights samples that differ from a "lowest values" estimate; it does not conserve flux.
- Processable: at least 10 usable transits and orientation gap $\le 92^\circ$.
- 1 375 008 574 classified; 106 696 093 multiples; 7 336 335 extended (flags 2 + 3).
- Images are stacked on the co-moving LPC centroid; secondaries start from the primary's $\varpi$ and $\mu$.
- 217 242 690 component source IDs; 80 mas internal duplicate radius; 120 mas cross-match radius.
- 19 862 769 new sources unmatched to AGIS; 81 332 459 `gaia_source` rows have SEAPipe astrometry.
- QUADSUM with $0.445\,\sigma_\varpi$ decides AGIS versus SEAPipe for primaries; secondaries always lose.
- WC0/WC1 sensitivity is contrast limited and peaks near the AF half width; WC2 is noise limited.
- Near the ecliptic, detections show a cross along the dominant scan directions and a North-South oval from SM coverage.
- No SEAPipe epoch photometry; mean photometry has no quoted accuracy.
- Secondary errors are anomalous: copied from the primary below about 350 mas, inflated proper motion errors beyond.

## Questions to check yourself
1. Why do 1D windows make companion detection hard, and how does the reconstruction stop the primary from filling the image?
2. Why does SEAPipe stack on the co-moving LPC centroid, and what does that imply for initialising secondaries?
3. What are the two processability criteria, and why $92^\circ$ rather than $90^\circ$?
4. How many sources get each `sea_env_flag` value, and where is the flag stored?
5. Why does WC2 sensitivity plateau while WC0/WC1 peaks?
6. What causes the cross-shaped excess near the ecliptic, and what test supports the explanation?
7. How is a SEAPipe component `source_id` built, and how are duplicates handled?
8. What is QUADSUM, and which column stores the ratio?
9. Why are SEAPipe secondaries never winners in SCON?
10. Why was SEAPipe epoch photometry withheld?
11. How do you find `gaia_source` objects that may be duplicated between CF and SEAPipe?
12. What does Fig. 11 say about SEAPipe primaries compared with AGIS?

> [!example]- Answers
> 1. Faint windows are binned across scan, so the primary's flux is in every sample along the strip. The reconstruction starts from the lowest sample values per pixel and down-weights samples that differ from that estimate (p. 2).
> 2. Stacking at the reference position would smear high proper motion stars (false "extended") or not stack at all. Detected companions then share the motion, so secondaries are initialised with the primary's $\varpi$ and $\mu$ (p. 3).
> 3. At least 10 usable transits; largest orientation gap $\le 92^\circ$. $92^\circ$ makes all sky positions processable (p. 3).
> 4. 0: 1 260 976 146; 1: 106 696 093; 2: 6 624 111; 3: 712 224 (p. 4). Stored in `all_source_astrometry` and `all_source_flags` (doc p. 1709).
> 5. WC2 AF windows are 12 pixels and faint primaries leave little residual flux, so noise sets the limit; for brighter classes residual primary flux sets it, and sensitivity peaks where AF windows always cover the location (p. 7).
> 6. Two dominant scan directions; a real source aligned with them gets many high samples and is favoured. The excess grows for fainter secondaries (Fig. 6), and injection-recovery reproduces it (p. 7).
> 7. From the parent `source_id` by incrementing the component bits. Sources closer than 80 mas are duplicates; one winner, losers flagged via `astrometric_duplicate_source_id` (p. 8).
> 8. $\sqrt{\sigma_{\mu_{\alpha\ast}}^2 + \sigma_{\mu_\delta}^2 + (0.445\sigma_\varpi)^2}$; AGIS over SEAPipe ratio in `astrometric_error_ratio`, above 1 means SEAPipe wins (doc p. 1345).
> 9. Their formal errors are wrong because the flux-ratio error was not propagated (p. 9).
> 10. A single flux per component fixed the ratio in every transit, so component epoch fluxes are fully correlated and too quiet for faint components (p. 4).
> 11. `both_in_gaia_source = true` in `crowded_field_source_environment_match` (p. 9).
> 12. For bright stars SEAPipe primary errors are well below AGIS for the same stars and close to the isolated-star floor; at the faint end they converge (p. 10).

## Linked references
- [[SEAPipe source environment analysis, selection function, and secondary error caveats]]
- [[Consolidated gaia_source in Gaia DR4, best astrometry chosen across pipelines and tracked by astrometry_origin]]
- [[Known gaia_source problems in Gaia DR4, NSS sources without parallax and duplicate pairs within 120 mas]]
- [[Astrometric false positives from twin binaries and partially resolved blends in Gaia DR4]]
- [[Transit false positive vetting and blending validation]]
- [[Diffuse light residual images in Gaia DR4 for circumstellar discs and nearly-resolved binaries]]
- [[DPACP-284_Diffuse_Light_Imaging]]
- [[DPACP-204_Crowded_Field_Image_Analysis]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Gaia_DR4_MOC]]

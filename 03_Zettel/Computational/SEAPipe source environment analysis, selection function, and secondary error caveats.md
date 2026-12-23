---
layout: "default"
title: "SEAPipe source environment analysis, selection function, and secondary error caveats"
---
# SEAPipe source environment analysis, selection function, and secondary error caveats

The Source Environment Analysis Pipeline (SEAPipe, DPACP-283) stacks multi-orientation Sky Mapper (SM) and Astrometric Field (AF) observation windows around Gaia sources to reconstruct 2D images of their ~1 to 2 arcsec environments, flag companions or extended structure, and jointly fit astrometry and $G$ photometry (p. 1, p. 2).

### Pipeline stages and DR4 census
Sources are processable only if they have at least **10 usable FoV transits** and a maximum scan-angle gap $\le 92^\circ$; out of 2 793 009 568 sources, 38.8% lacked transits and 3.2% failed the angle-gap criterion (p. 3, p. 4). The DR4 "vanilla" (non-PSF-subtracted) pipeline runs in three stages:
1. **Image reconstruction:** Stacks windows on the primary's co-moving LPC centroid using exponential down-weighting to suppress 1D primary-flux streaks (non-flux-preserving).
2. **Image segregation:** Classifies the primary (`sea_env_flag`) into single point (`0`: 1 260 976 146), multiple point (`1`, $\mathrm{S/N} \ge 10$ for ~99% purity: **106 696 093**), extended (`2`: 6 624 111), or extended plus companions (`3`: 712 224) (Table 4, p. 4).
3. **Image parameter analysis (IPA):** Jointly fits positions, proper motions, parallaxes, and mean fluxes using Gaia ELSFs for point-like primaries with companions (initialising secondaries with the primary's parallax and proper motion).

In consolidation (120 mas matching), SEAPipe discovers **19 862 769** unmatched new sources and supplies winning astrometry (`astrometry_origin = 'gaia_source_environment'`) for **81 332 459** entries in `gaia_source` (beating AGIS in ~2/3 of primary cases and reducing bright-primary astrometric errors nearly to the isolated-star AGIS floor) (Table 6, p. 8 to p. 10).

![gdr4 p283 injection recovery](../../assets/images/gdr4_p283_injection_recovery.png)
*Fig. 2 of DPACP-283, p. 5. Contrast $\Delta G$ for 50% companion recovery vs separation across primary magnitudes $G = 8.5$ to $19.5$.*

### Selection function and critical error caveats
Injection-recovery tests show that bright window classes WC0 ($G < 13$) and WC1 ($13 \le G < 16$) are contrast-limited by primary residual flux (peaking near half the AF window width), whereas WC2 ($G \ge 16$) plateaus at the noise floor. Near the ecliptic ($\lvert\beta\rvert < 5^\circ$), two roughly orthogonal scan directions imprint a cross-shaped faint-companion excess (p. 5 to p. 7).

Three caveats govern practical use:
- **Secondary astrometric error bug:** Un-inflated flux-ratio errors propagated into secondary astrometry, making secondary formal errors artificially identical to the primary's below ~350 mas separation and producing anomalously large proper-motion errors ($\sigma_\varpi / \sigma_{\mu_\delta} \sim 0.45$) at wider separations. Consequently, SEAPipe secondaries never beat AGIS in consolidation, and users must not trust formal errors on unmatched secondaries (p. 9 to p. 11).
- **Photometry:** Fixed flux ratios across transits made epoch photometry 100% correlated, so SEAPipe epoch photometry was withheld and `g_photometry_origin = 'gaia_source_environment'` (17.4M unmatched sources) has no quoted accuracy (p. 4, p. 9).
- **Duplicates and PSF subtraction:** Independent promotion of unmatched CF and SEAPipe sources left duplicates flagged by `both_in_gaia_source = true` in `crowded_field_source_environment_match`; PSF-subtracted SEAPipe is deferred to DR5 (p. 9, p. 11).

## Source
- DPACP-283: pipeline stages, Table 4/6 counts, injection-recovery selection function, and secondary error bug pp. 1 to 11.

## See Also
- [[DPACP-283_Source_Environment_Analysis]]
- [[DPACP-284_Diffuse_Light_Imaging]]
- [[DPACP-215_Catalogue_Validation]]
- [[06_SEAPipe_Crowded_Fields_and_Bright_Sources]]
- [[Gaia_DR4_MOC]]

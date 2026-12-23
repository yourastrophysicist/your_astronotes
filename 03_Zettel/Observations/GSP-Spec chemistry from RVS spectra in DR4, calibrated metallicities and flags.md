---
layout: "default"
title: "GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags"
---
# GSP-Spec chemistry from RVS spectra in DR4, calibrated metallicities and flags

GSP-Spec is the Apsis module that derives purely spectroscopic atmospheric parameters ($T_\mathrm{eff}$, $\log g$, $[\mathrm{M/H}]$, $[\alpha/\mathrm{Fe}]$) and individual elemental abundances from Gaia RVS spectra ($R \approx 11\,500$, 847-874 nm). In Gaia DR4, GSP-Spec analyses ~35.75 million stacked spectra down to $\mathrm{S/N} > 5$ (95% in $2 < G < 15.25$, six times DR3) and ~188 000 epoch spectra of 8 475 Cepheids and RR Lyrae (`ap_rvs_epoch`). Major DR4 upgrades include 7 rotational broadening (`vbroad`) grids up to $T_\mathrm{eff} = 14\,000$ K, updated CU6 LSF models, masking of the Ca II triplet cores, and 8 new chemical species, bringing the total in `ap_chem` to 21 species (N, Na, Mg, Al, Si, P, S, Cl, K, Ca, Ti, Cr, Fe I, Fe II, Ni, Sr, Zr, Ce, Nd, Sm, Hf) across 3 267 383 stars.

Raw GSP-Spec parameters carry temperature- and gravity-dependent biases, so users should always adopt the calibrated columns (`*_gspspec_calib` in `ap_rvs`). In DR4, calibration uses a 2D polynomial in $t = T_\mathrm{eff}/5750$ K and $\log g$ trained on 39 literature catalogues (907 158 stars), plus two specialised $\log g$ calibrations recorded by `loggCalibFlag`: astrometric $\log g$ (`loggCalibFlag = 1`) for cool dwarfs, and an asteroseismic correction (`loggCalibFlag = 2, 3, 4`, trained on 288 198 Kepler/K2/TESS $\nu_\mathrm{max}$ stars, MAE 0.06 dex) for giants. Post-processing yields median literature offsets of $\lvert\Delta T_\mathrm{eff}\rvert \approx 50$ K, $\lvert\Delta\log g\rvert \approx 0.12$ dex and $\lvert\Delta[\mathrm{M/H}]\rvert \approx \lvert\Delta[\alpha/\mathrm{Fe}]\rvert \approx 0.05$ dex, with precision improved by ~2x in $T_\mathrm{eff}, \log g, [\mathrm{M/H}]$ and ~3x in $[\alpha/\mathrm{Fe}]$ over DR3.

Quality filtering via `flags_gspspec` is essential. DPAC defines three calibrated working samples: General (GS, 32.1M), Medium Quality (MQ, 9.5M) and High Quality (HQ, 4.7M), or a strict baseline requiring the first 12 flags equal to zero (~3.2M stars). New DR4 flags include `validVbroad`, `variabilityFlag`, `Mflag` (cool M-star TiO normalisation) and `loggCalibFlag`. For individual abundances in `ap_chem`, clean atmospheric flags first, require `XUpLim <= 1` and `XUncer <= 1`, discard any calibrated $[\alpha/\mathrm{Fe}]$ or abundance whose uncalibrated value is NaN, and note that 5D abundance grids do not include rotational broadening.

![gdr4 p265 chem alpha mh](../../assets/images/gdr4_p265_chem_alpha_mh.png)
*Fig. 7 of DPACP-265, p. 7. Calibrated GSP-Spec MDF (top) and $[\alpha/\mathrm{Fe}]$ vs $[\mathrm{M/H}]$ contours (bottom) for GS, MQ and HQ.*

## Source
- DPACP-265, pp. 2-7, 10-12, 17
- DPACP-245, p. 11

## See Also
- [[DPACP-265_GSP-Spec]]
- [[DPACP-212_Star_Clusters]]
- [[Gaia DR4 astrophysical parameter tables, where to find host star Teff, logg, metallicity, mass and radius]]
- [[Validation of Gaia DR4 astrophysical parameters against benchmark stars and surveys]]
- [[Alpha-Fe enhancement]]
- [[11_Astrophysical_Parameters_Apsis]]
- [[Gaia_DR4_MOC]]

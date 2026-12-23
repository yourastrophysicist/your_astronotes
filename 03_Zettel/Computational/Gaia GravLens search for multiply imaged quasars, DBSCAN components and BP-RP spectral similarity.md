---
layout: "default"
title: "Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity"
---
# Gaia GravLens search for multiply imaged quasars, DBSCAN components and BP-RP spectral similarity

Gravitationally lensed quasars appear as two or more close, point-like images with nearly identical spectra and redshifts. Because Gaia's main source catalogue applies strict quality filters that often drop faint, closely separated companions, the DR4 GravLens pipeline runs its own source detection around candidate quasars drawn from 19 external catalogues (including Milliquas, Quaia, DESI and AllWISE), plus 400 known lenses and about 2000 central stars of planetary nebulae (tracked in `grav_lens_input_list`).

The pipeline proceeds in two steps:

1. **Spatial clustering (DBSCAN)**: all individual transits within $7''$ of each input quasar are clustered with DBSCAN into spatial components requiring at least 3 detections. Results go to `grav_lens_component`, `grav_lens_observation` and `grav_lens_outlier`. Quality flags are generally clean: 4 424 988 of 4 550 480 multiplets (97.2%) have `flag` $= 0$ (no $>5\ \mathrm{mag}$ contrast and no outlier majority), and 7 203 054 of 7 286 992 components (98.8%) have `component_flag` $= 0$ (position scatter $\le 100\ \mathrm{mas}$ and $G$ scatter $\le 0.4\ \mathrm{mag}$).
2. **Spectral calibration and similarity**: for multiplets with 2 to 6 components (7 or more are skipped as likely crowded star fields), epoch BP/RP spectra of each component are internally calibrated into a mean spectrum in `grav_lens_xp_mean_spectrum` by solving (Eq. 14.1):

$$\min_{c,F}\ \chi^2 = \sum_{i=1}^{N}\left\| W_i\left(f_i - A_iB_i\,c\,F_i\right)\right\|^2 \quad\text{s.t.}\quad \sum_{i=1}^{N} F_i = N$$

where $A_i$ is the epoch calibration matrix, $B_i$ is a basis of 63 cubic B-splines, $c$ is the mean-spectrum coefficient vector, and $F_i$ is a free relative flux per epoch that absorbs intrinsic quasar variability (and lensing time delays). Residual outliers beyond $5\sigma_r$ and whole epochs with $\lvert F_i - \mathrm{med}(F)\rvert > 10\sigma_F$ are rejected.

All combinations of 2 to 6 components are then compared in `grav_lens_combination` using two metrics: a $\chi^2$ fit of a shared normalised spectral shape with free flux scalings (converted to a Gaussianised statistic), and the 1-Wasserstein distance between normalised cumulative spectral distributions:

$$d^{(i,j)}_{xp} = \int_0^1\left|\frac{F^{(i)}_{xp}(z)}{F^{(i)}_{xp}(1)} - \frac{F^{(j)}_{xp}(z)}{F^{(j)}_{xp}(1)}\right|dz$$

Values $d^{(i,j)}_{xp} \ll 1$ indicate similar SEDs, pointing to candidate lensed multiple images (though physical binary quasars or chance alignments of similar-colour stars can also score small). Redshifts for components with a matched `source_id` are provided in `grav_lens_redshift`.

## Source
- doc p. 897 to p. 904 (GravLens input list, DBSCAN clustering, Eq. 14.1 calibration, Wasserstein metric and data products)

## See Also
- [[09_Extragalactic_Surface_Brightness_and_Quasar_Environment]]
- [[Gaia morphology of galaxies and quasar hosts from one-dimensional windows via a Radon-transform forward model]]
- [[Strong vs weak lensing]]
- [[Lens equation and Einstein radius]]
- [[Lensing time delays and H0]]
- [[Gaia_DR4_MOC]]

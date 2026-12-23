---
layout: "default"
title: "Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback"
---
# Six-parameter and two-parameter solutions in Gaia DR4, pseudocolour prior and Galactic prior fallback

Unlike Gaia DR3, which published a mix of 5-parameter, 6-parameter, and 2-parameter astrometric solutions, **Gaia DR4 has no 5-parameter solutions**. Every accepted solution with parallax and proper motion is a 6-parameter solution (`astrometric_params = 95`), and every source that fails the 6p acceptance criteria falls back to a 2-parameter positional solution (`astrometric_params = 3`).

The sixth parameter is the astrometrically fitted **pseudocolour** $\hat\nu_\mathrm{eff}$, which accounts for chromatic shifts in the PSF/LSF. Rather than fixing the colour from photometry (as DR3 did for 5p sources), DR4 builds a colour prior $\tilde\nu_\mathrm{eff}$ by blending the photometric effective wavenumber $\nu_\mathrm{eff}$ with a default value of $1.43$ µm$^{-1}$ (uncertainty $0.085$ µm$^{-1}$):

$$\tilde\nu_\mathrm{eff} = \frac{1.43 + \nu_\mathrm{eff}\,\sigma(\nu_\mathrm{eff})^{-1.4}}{1 + \sigma(\nu_\mathrm{eff})^{-1.4}}, \qquad \sigma(\tilde\nu_\mathrm{eff}) = 0.085\big(1 + \sigma(\nu_\mathrm{eff})^{-1.4}\big)^{-0.5},$$

clamped to $[1.08, 1.90]$ µm$^{-1}$. This prior selects the PSF/LSF template and acts as a Gaussian prior on $\hat\nu_\mathrm{eff}$ during the AGIS fit. The resulting values appear in `nu_eff_used_in_astrometry` and `nu_eff_error`, with the per-epoch chromatic derivative stored in `colour_factor_al` ($C_w$).

A 6-parameter solution is accepted if it satisfies two conditions (relaxed from DR3's 9 visibility periods and magnitude-dependent cut):

$$N_\mathrm{vpu} \ge 8 \qquad \text{and} \qquad \sigma_{5\mathrm{d},\max} < 50\ \mathrm{mas},$$

where $\sigma_{5\mathrm{d},\max}$ is the maximum semi-axis of the 5D error ellipsoid computed with $T = 5.49076$ yr.

If either condition fails, AGIS computes a 5-parameter solution regularised by a **Galactic prior** on parallax and proper motion, then discards the parallax and proper motion and publishes only the two positional coordinates $(\alpha, \delta)$ (`astrometric_params = 3`). In the secondary run, 2.72 billion sources converged: 1855 million 6p and 865 million 2p; within high-confidence core astrometry (`quality_flag = 0`), there are 1 835 244 762 6p and 147 185 303 2p solutions. To enter `gaia_source`, a 2p solution must also have $N_\mathrm{tr,astr} \ge 5$ and $\sigma_\mathrm{pos,max} < 100$ mas. Because a 2p position is pulled by the Galactic prior, you cannot simply combine it with external astrometry to derive a proper motion; use `epoch_astrometry` instead.

## Source
- DR4 documentation, chapter 3: working-catalogue $\nu_\mathrm{eff}$ p. 189.
- DR4 documentation, chapter 4: pseudocolour prior p. 356, 6p acceptance and 2p fallback pp. 361 to 363, core counts and no 5p in DR4 pp. 385 to 386.

## See Also
- [[03_Astrometric_Processing_AGIS]]
- [[all_source_astrometry versus gaia_source, quality_flag and unreliable_astrometry in Gaia DR4]]
- [[Standard model of stellar motion, the five astrometric parameters, Roemer delay and perspective acceleration]]
- [[Fitting Gaia DR4 epoch astrometry yourself, observation variance and the Gaiasupdate tool]]
- [[Gaia_DR4_MOC]]

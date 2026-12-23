---
title: "Box-fitting Least Squares versus Transit Least Squares, BLS against TLS periodograms"
type: zettel
created: 2026-12-14
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-detection
  - bls
  - tls
---

# Box-fitting Least Squares versus Transit Least Squares, BLS against TLS periodograms

> *BLS searches detrended light curves quickly with a two-level boxcar, while TLS matches real ingress, egress, and limb darkening to boost detection efficiency at higher CPU cost.*

---

## Box-fitting Least Squares (BLS)

Kovács, Zucker & Mazeh (2002) introduced **BLS** to detect periodic transits in large stellar photometric surveys. The algorithm phase-folds the detrended light curve across a grid of trial periods $P$ and models the signal as a periodic step alternation between two discrete flux levels (out-of-transit baseline and in-transit floor), spending only a small fraction $q = T/P \ll 1$ at the lower level.

At each trial period, BLS maximizes the Signal Residue ($\mathrm{SR}$) over epoch and duration, yielding the **Signal Detection Efficiency**

$$\mathrm{SDE}(P) = \frac{\mathrm{SR}_{\max}(P) - \langle \mathrm{SR} \rangle}{\sigma_{\mathrm{SR}}}.$$

Because a boxcar needs no limb-darkening or contact-slope evaluation, BLS is computationally fast and remains standard for first-pass searches across hundreds of thousands of stars.

## Transit Least Squares (TLS)

Real planetary transits are not rectangular boxes. Finite planet-to-star radius ratios produce sloped ingress and egress ramps ($\tau$), and [[Stellar limb darkening, intensity profile and polynomial laws\|stellar limb darkening]] curves the transit bottom (see [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]]).

Hippke & Heller (2019) built **TLS** to search light curves using a realistic physical transit template incorporating ingress, egress, and stellar limb darkening (plus an optional grazing-transit template). Across 2,346 transiting Kepler planets with $R_p/R_\star < 0.05$, the TLS default template produces substantially smaller reduced chi-squared ($\chi^2_{\rm red}$) residuals than a BLS box in $\ge 99\%$ of cases.

## Performance against computational cost

- **Sensitivity advantage**. On `K2-110 b` (EVEREST-detrended plus a 51-point running median, Hippke & Heller 2019 Fig. 7), TLS increases the periodogram peak from $\mathrm{SDE} = 16.9$ (original BLS) and $\mathrm{SDE} = 24.5$ (median-smoothed BLS) to $\mathrm{SDE} = 66.7$ plotted ($64.2$ in the paper caption). This makes TLS especially valuable for shallow small-planet signals in Kepler, TESS, and PLATO.
- **CPU trade-off**. Fitting a smooth parametric transit template over a dense period, duration, and stellar-parameter grid takes much more computation time than a boxcar. Surveys therefore often use BLS for rapid triage or TLS on prioritized bright targets.

---

## Figures

![exo 2025-12-02 p25 bls tls templates](../../assets/images/exo_2025-12-02_p25_bls_tls_templates.png)
*BLS boxcar versus TLS default and grazing templates over 2,346 Kepler transits (left) and their reduced chi-squared residual distributions (right), from Hippke & Heller (2019)* (lecture_EP_02_12_2025.pdf, p. 25).

![exo 2025-12-02 p26 bls tls](../../assets/images/exo_2025-12-02_p26_bls_tls.png)
*K2-110 b EVEREST light curve (left) and TLS versus original/smoothed BLS phase folds and periodograms (right)* (lecture_EP_02_12_2025.pdf, p. 26).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-14 Exoplanetary Astrophysics, Lecture 21
- **Prof source**: lecture_EP_02_12_2025.pdf, pp. 25 to 26
- [[Red noise and detrending in transit photometry, Pont 2006 and Kepler-11]]
- [[Mandel-Agol analytical transit light curve model]]
- [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]]

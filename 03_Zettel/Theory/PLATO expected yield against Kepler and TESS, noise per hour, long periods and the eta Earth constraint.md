---
title: "PLATO expected yield against Kepler and TESS, noise per hour, long periods and the eta Earth constraint"
type: zettel
created: 2026-12-21
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - PLATO
  - TESS
  - kepler
  - occurrence-rates
---

# PLATO expected yield against Kepler and TESS, noise per hour, long periods and the eta Earth constraint

> *TESS wins on giants because it sees the whole sky. PLATO wins on small planets and on periods longer than about ten days because it stares at bright stars for years. Its count of Earth analogues will measure eta Earth even if it is zero.*

---

## Noise per hour
- Simulated histograms of noise in ppm per hour (slide 72, Juan Cabrera / Rauer et al. 2025; `tPIC 2.0.0`), comparing Kepler (orange), TESS (green) and PLATO (cyan). Duty cycle $>93\%$ in-flight (vs Kepler $\sim 88\%$); noise dominated by jitter at the bright end, background/RON at the faint end, and photon shot noise in between. For giant planets TESS dominates by sky coverage; below $\sim 80\text{ ppm h}^{-1/2}$ TESS and PLATO are comparable; for super-Earths and Earths PLATO dominates.
- Slide value for the core sample: $34\text{ ppm h}^{-1/2}$ for $V < 11$ (P1/P2; `p. 87`), and seismic yield equivalent to Kepler Legacy but **80 times larger** (`Goupil et al. 2024, A&A 683`, `p. 78`).
- Scale check. An Earth across the Sun has $\delta_\oplus = (R_\oplus/R_\odot)^2 \approx 84$ ppm for about 13 h. In white noise

  $$\mathrm{S/N} \simeq \frac{\delta}{\sigma_{1\,\rm h}}\sqrt{N_{\rm tr}\,T_{\rm dur}/1\,\text{h}} \approx \frac{84}{34}\sqrt{13\,N_{\rm tr}} \approx 8.9\sqrt{N_{\rm tr}},$$

  so about 12.6 after two years and 17.8 after four (my arithmetic). Activity and granulation noise will lower this.

## Periods
- In two years of simulated continuous observation of the first field, PLATO dominates the number of planets with $P \gtrsim 10$ d for F, G and K hosts. TESS needs two transits within a 27-day sector, see [[TESS observing strategy, 27-day sectors, ecliptic-pole continuous viewing zones and the bright-star design]].
- In radius against period, PLATO fills the lower right, small radii at long periods, the region empty after Kepler and TESS. See [[Exoplanet mass-radius and mass-density diagrams and planetary diversity]].

## Earth analogues and 4-year mission yields (`Rauer et al. 2025`, `Cabrera et al. 2026`, `pp. 74 to 76`)
- Defined in class as Earth-size planets at $1\text{ AU}$ from Sun-like stars. Expected **0 to 5 or 6** (up to **0–120** for $V< 11$, $< 2\,R_\oplus$, G0V hosts in 2+2 yr, or **0–140** in 3+1 yr step-and-stare, reflecting the unknown $\eta_\oplus$). Across all planet types ($V < 13$), 4-year yields reach **4,600–7,150** (2+2 yr) or **10,300–10,800** (3+1 yr), with **1,200–1,350** (2+2 yr) or **2,300–2,700** (3+1 yr) around bright $V < 11$ stars.
- A zero detection with a small error would still be a strong result, meaning Earth-like planets are rare. Either way PLATO constrains $\eta_\oplus$.
- This is the argument for staying four years on the first field rather than two, see [[PLATO mission strategy, input catalogue and ground-based follow-up]].

![exo 2026-12-21 p76 plato yields 2025](../../assets/images/exo_2026-12-21_p76_plato_yields_2025.png)
*Expected 4-year PLATO transit yields for 2+2 yr vs 3+1 yr observing strategies (Rauer et al. 2025, Cabrera et al. 2026; lecture_EP_21_12_2026.pdf, p. 76).*

---

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-12-21 Exoplanetary Astrophysics, Lecture 23 (`75:46 to 81:54`)
- **Prof source**: lecture_EP_21_12_2026.pdf, pp. 71 to 78 and lecture_22_12_2025.pdf, pp. 57 and 63 to 66
- [[Transit survey yield, N about one over eta times the transit probability, and why surveys watch hundreds of thousands of stars]]
- [[Solar System planets seen in transit from outside, depth, probability, duration and time in transit]]
- [[PLATO camera layout, four groups of six cameras offset by 9 degrees and a field seen by 6 to 24 cameras]]
- **Verify**: the recording quotes the Earth signal as "83 ppm per hour", which mixes depth and noise. The 84 ppm depth is from the 2026-11-30 lecture.

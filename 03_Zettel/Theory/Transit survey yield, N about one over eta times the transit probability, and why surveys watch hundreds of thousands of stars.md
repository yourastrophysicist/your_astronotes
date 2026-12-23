---
title: "Transit survey yield, N about one over eta times the transit probability, and why surveys watch hundreds of thousands of stars"
type: zettel
created: 2026-11-30
moc:
  - "[[Exoplanetary_Astrophysics_MOC]]"
tags:
  - zettel
  - theory
  - exoplanets
  - transit-probability
  - transit-surveys
  - observational-bias
---

# Transit survey yield, N about one over eta times the transit probability, and why surveys watch hundreds of thousands of stars

> *If a fraction $\eta$ of stars has the planet and each transits with probability $p_{\rm tra}$, a survey must watch at least $(\eta\,p_{\rm tra})^{-1}$ stars to catch one, which for anything but hot Jupiters means a very large number of stars watched continuously.*

---

## The relation
With random orbit orientations (uniform in $\cos i$) the transit probability is $p_{\rm tra} \simeq R_\star/a$, in full

$$p_{\rm tra} = \frac{R_\star \pm R_p}{a}\,\frac{1+e\sin\omega}{1-e^2},$$

plus to include grazing transits, minus for full transits only. If a fraction $\eta$ of the target stars hosts such a planet, the expected number of transiting systems among $N$ stars is $N\eta\,p_{\rm tra}$, so one detection needs

$$N \approx (\eta\,p_{\rm tra})^{-1}.$$

The deck adds a warning, planet frequencies differ with planet size, so $\eta$ must be the one for the class being searched.

## Numbers
- **Earth twin around a Sun-like star.** $p_{\rm tra} = 0.0047$, so even with $\eta = 1$ **$N = 212$ stars** (30 Nov p. 17). With a realistic $\eta_\oplus$ (unknown, see [[Exoplanet occurrence rates, more than one planet per star, and the unknown eta Earth]]) many more.
- **Hot Jupiters.** $a \approx 0.05$ AU gives $p_{\rm tra} \approx 0.1$, and $\eta \approx 1\%$ (0.5% from Kepler, about 1% from RV). In the lecture (30 Nov p. 11) a toy survey of **10,000 stars** gives

  $$N_{\rm transits} = (10{,}000)(0.1)(0.01)(0.3) = 3,$$

  using 0.1 for the probability of the right orbit inclination, 0.01 for the frequency of hot Jupiters, and 0.3 for the fraction of stars with suitable radii (about 1 in 3,000 stars with full phase coverage). CoRoT watched 10,000 to 12,000 stars per field and found about 3 hot Jupiters on average (similar for Kepler), while ground-based searches find 1 in 30,000 to 50,000 stars.
- This is a floor. It counts transiting systems, not detected ones. The photometric precision, the duty cycle and the number of transits in the time series cut it further.

## Why it shapes every transit survey
- Low probability and short transits (hours, once per orbit) mean the stars must be monitored **for a long time and continuously**. From the ground the day-night cycle and the weather break the coverage, which is why the big yields came from Kepler, TESS and the coming PLATO.
- The duration falls steeply with inclination ([[Solar System planets seen in transit from outside, depth, probability, duration and time in transit]]), so only a sliver of orientations works, hence hundreds of thousands of stars.
- The method is biased toward close-in planets around larger stars, see [[Geometric transit probability R star over a]].

---

## Wikipedia definitions

- **Transit photometry**. Detecting a planet from the periodic dimming of its star when it crosses the stellar disk. ([Wikipedia](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets#Transit_photometry))
- **Hot Jupiter**. A gas giant on an orbit of a few days, the planets transit surveys find most easily. ([Wikipedia](https://en.wikipedia.org/wiki/Hot_Jupiter))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![exo 2026-11-30 p11 10000 stars yield](../../assets/images/exo_2026-11-30_p11_10000_stars_yield.png)
*10,000-star hot-Jupiter survey yield breakdown and CoRoT/Kepler comparison* (p. 11 of lecture_EP_30_11_2026.pdf).

## Vault Connections

- **Parent MOC**: [[Exoplanetary_Astrophysics_MOC]]
- **Source lecture note**: 2026-11-30 Exoplanetary Astrophysics
- **Prof source**: lecture_EP_30_11_2026.pdf, pp. 9 and 11 (Winn 2011)
- [[Geometric transit probability R star over a]]
- [[Space transit observatories and CHEOPS-PLATO missions]]
- [[Exoplanet demographic distributions and survey completeness]]

---
title: "Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ"
type: zettel
created: 2026-11-30
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - transit
  - limb-darkening
  - tess
  - taste
---

# Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ

> *The limb is cooler than the centre, and the Planck function falls with temperature much faster in the blue than in the red. So each band needs its own limb darkening coefficients, and the same transit looks different in each band.*

---

## 1. Why the band matters

Centre and limb show layers at different temperatures (slide p. 5 uses $T_{\rm hi} = 8000$ K and $T_{\rm lo} = 5000$ K). Their contrast is the Planck ratio

$$\frac{B_\lambda(T_{\rm hi})}{B_\lambda(T_{\rm lo})} = \frac{e^{hc/\lambda k T_{\rm lo}} - 1}{e^{hc/\lambda k T_{\rm hi}} - 1}.$$

- Wien side ($hc/\lambda kT \gg 1$), the ratio $\simeq \exp\\!\left[\frac{hc}{\lambda k}\left(\frac{1}{T_{\rm lo}} - \frac{1}{T_{\rm hi}}\right)\right]$ grows exponentially.
- Rayleigh-Jeans side, the ratio tends to $T_{\rm hi}/T_{\rm lo}$, only linear.

With $hc/k = 1.4388\times10^{-2}$ m K

| Band | $\lambda$ | $B_\lambda(8000)/B_\lambda(5000)$ |
|---|---|---|
| Johnson U | 360 nm | $\simeq 20$ |
| Johnson H | 1630 nm | $\simeq 2.4$ |
| RJ limit | $\lambda \to \infty$ | 1.6 |

So the drop from centre to limb is strong in the blue and visible, weaker in the near infrared, and almost absent in the far infrared (the 2500 nm profile on slide p. 5 is nearly flat to the limb).

## 2. Consequence for our data

TASTE (Asiago, optical filter) and TESS (red, about 600 to 1000 nm) observe the same planet in different bands. Overlapping the two light curves, the transits are not identical, with different curvature of the bottom and of ingress and egress, even if $R_p/R_\star$ is the same. Each data set gets its own limb darkening coefficients in the joint fit. The same effect is visible in the HD 209458 transits of Knutson et al. (2007), slide p. 3, where the bottom is more rounded in the blue.

## 3. Related

The general mechanism and the Eddington-Barbier reading are in [[Limb darkening]] and [[Stellar Limb Darkening Laws]]. Band-integrated coefficients for a given filter come from [[Limb Darkening Computation with ldtk]] or [[Quadratic limb darkening coefficients from the ExoCTK calculator for batman]].

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Prof source**: Light curve modelling.pdf, pp. 3 to 5
- **Source lecture note**: 2026-11-30 Astrophysics Laboratory 2
- [[Why transit contact times cannot be read off a real light curve, limb darkening and long exposures]]
- [[TASTE project transit timing variations and differential photometry]]
- **Verify**: the TESS band edges are from general knowledge, not from the lecture. The lecture names the band where darkening is "not that strong but still visible" with a garbled word ("airfield"), possibly the near infrared.

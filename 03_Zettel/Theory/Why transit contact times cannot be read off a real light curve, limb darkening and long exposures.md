---
title: "Why transit contact times cannot be read off a real light curve, limb darkening and long exposures"
type: zettel
created: 2026-11-30
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - transit
  - limb-darkening
  - contact-times
---

# Why transit contact times cannot be read off a real light curve, limb darkening and long exposures

> *The analytic duration relations assume a sharp trapezoid. Limb darkening rounds the transit and long exposures stretch it, so the contact times are not visible in the data and the parameters have to come from a forward model.*

---

## 1. The trapezoid of a uniform star

For a star of uniform surface brightness the transit is a trapezoid fixed by four contacts.

- $t_1$ (first contact), the planet disk is tangent to the stellar disk from outside.
- $t_2$ (second contact), the planet is tangent from inside and fully on the disk.
- $t_3$ (third contact), the same configuration on the opposite side.
- $t_4$ (fourth contact), the planet leaves the disk.

Ingress is $t_1 \to t_2$, egress is $t_3 \to t_4$. With $k = R_p/R_\star$ the flat bottom sits at depth $\delta = k^2$, and the durations obey the circular-orbit relations of [[Transit Depth and Ingress-Egress Timescales]] (Winn 2010, Seager and Mallén-Ornelas 2003)

$$T_{14} \simeq \frac{P}{\pi}\frac{R_\star}{a}\sqrt{(1+k)^2 - b^2}, \qquad T_{23} \simeq \frac{P}{\pi}\frac{R_\star}{a}\sqrt{(1-k)^2 - b^2}.$$

Inverting them for $a/R_\star$, $b$ and $k$ needs $t_1$ to $t_4$ read off the light curve, and that only works for the trapezoid.

## 2. Limb darkening removes the corners

With limb darkening the planet first covers the faint limb and then the bright centre, so the flux drop grows smoothly during ingress and keeps changing during the full transit. The bottom is curved, not flat, and there is no sharp point in the data that marks $t_2$ or $t_3$. See [[Stellar Limb Darkening Laws]].

## 3. Long exposures stretch the transit

A detector integrating for $T_{\rm exp}$ records

$$\bar F(t) = \frac{1}{T_{\rm exp}}\int_{t-T_{\rm exp}/2}^{t+T_{\rm exp}/2} F(t')\,dt' .$$

TESS short cadence is 120 s, close to the true shape. With bins of 900 s or 1800 s (slide p. 2, after Kipping 2010) the ingress and egress become long ramps, the bottom becomes V-like, and the first and last points below 1 sit further from mid-transit than $t_1$ and $t_4$. A duration read from such data is longer than the real $T_{14}$ only because of the exposure time. See [[Exposure Time Smearing in Transit Photometry]].

## 4. Consequence

Both effects break the direct inversion. One computes instead the model light curve from trial parameters, including limb darkening and the exposure time, and compares it with the data. See [[Transit forward model and its parameters, period, conjunction time, eccentricity, radius ratio, a over Rstar or stellar density, b or inclination]].

## 5. Fix or fit the limb darkening coefficients

The forward model already carries epoch, period, duration or $a/R_\star$, $b$ and $R_p/R_\star$. A quadratic law adds two coefficients. Piotto's rule (Exo lecture of 1 Dec 2026):

- **High SNR**, better with hundreds of transits, leave the coefficients free and let the light curve measure them.
- **Low SNR**, fix them to values from stellar atmosphere models for the star's spectral type (see [[Limb Darkening Computation with ldtk]]). A fixed value may be wrong and brings its own error, but "you cannot pretend to measure five, seven parameters".

Every extra free parameter widens the errors on the others, so the choice depends on the error wanted on, for example, $R_p$. Since limb darkening changes with wavelength, light curves in several bands help constrain it, see [[Limb darkening depends on wavelength, strong in the blue and weak in the infrared, so TASTE and TESS transits of the same planet differ]].

---

## Figures

![exo 2026-12-01 p16 wavelength hd209458](../../assets/images/exo_2026-12-01_p16_wavelength_hd209458.png)
*Trapezoid parameters and wavelength dependence of the HD 209458 transit* (p. 16 of lecture_EP_01_12_2026.pdf, Knutson et al. 2007).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Prof source**: Light curve modelling.pdf, pp. 2 to 3
- **Source lecture note**: 2026-11-30 Astrophysics Laboratory 2
- **Also in**: 2026-12-01 Exoplanetary Astrophysics (section 4), lecture_EP_01_12_2026.pdf, pp. 10 to 16
- [[Transit contact times T14 and T23 and the circular-orbit duration relation]]
- [[Exoplanet Transit Geometry and Impact Parameter]]
- [[Mandel-Agol analytical transit light curve model]]

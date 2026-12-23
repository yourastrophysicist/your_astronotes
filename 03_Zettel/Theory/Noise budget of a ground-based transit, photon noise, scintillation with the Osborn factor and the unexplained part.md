---
title: "Noise budget of a ground-based transit, photon noise, scintillation with the Osborn factor and the unexplained part"
type: zettel
created: 2026-12-21
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - scintillation
  - noise-budget
  - wasp-12
---

# Noise budget of a ground-based transit, photon noise, scintillation with the Osborn factor and the unexplained part

> *List every known noise source, add them in quadrature, compare with the measured scatter. What is left has to be named or admitted.*

---

## Budget of the Asiago night
Per exposure, 7 px aperture, all three references.

| Term | ppm | From |
| :--- | :---: | :--- |
| formal error (photons, sky, readout, bias, flat) | 1253 | error propagation |
| scintillation, Young (1967) | 850 | formula below |
| scintillation with the factor 1.5 of Osborn et al. (2015) | 1270 | |
| formal and scintillation together | 1780 | quadrature |
| measured over the night | 2840 | residuals |
| unexplained | 2200 | $\sqrt{2840^2-1780^2}$ |

## Scintillation formula

$$\sigma_{\rm scint} = 0.09\,D^{-2/3}X^{1.75}\frac{e^{-h/h_0}}{\sqrt{2\,t_{\rm exp}}}, \qquad D = 182\ \mathrm{cm},\ X = 1.08,\ h = 1366\ \mathrm{m},\ h_0 = 8\ \mathrm{km},\ t_{\rm exp} = 5\ \mathrm{s}.$$

$D$ enters in cm and the time in seconds. The result is $8.5\times10^{-4}$. Osborn et al. compared it with measured turbulence profiles and found that the median scintillation is about 1.5 times larger.

## Why the references do not remove it
The stars are separated by minutes of arc. Their light crosses different high-altitude cells, so the fluctuations are independent. Dividing by a reference star adds its scintillation to that of the target. Our budget counts the target only, so it is a slight underestimate.

## The remaining 2200 ppm
Clouds crossed the field twice, and the target fell to 32% of its clear flux in the worst frame. Clouds with structure smaller than the separation of the stars do not divide out. This is plausible and we have not proved it. A test would be to compute the scatter in the clear parts of the night alone.

## In the fit
The jitter ($2404\pm46$ ppm relative to $c_0$) absorbs everything that is not in the formal error, whatever its origin.

---

## Figures

![report night](../../assets/images/report_night.png)
*Flux, airmass, sky, position and FWHM during the night of 2013 February 4, with the two cloud episodes* (our own report figure, `Astrolab/5_report/figures/`).

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Used in**: WASP-12 b Report Companion, every section and every choice explained, section 3
- [[Atmospheric scintillation]]
- [[Photometric jitter term as excess noise]]
- [[Science Frame Calibration and Variance Propagation]]
- [[Airmass and Atmospheric Extinction Correction]]
- [[Choosing the aperture and the reference stars from the scatter outside the transit]]

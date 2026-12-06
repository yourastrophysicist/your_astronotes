---
layout: "default"
title: "Voigt profile"
---
the **Voigt profile** is the **convolution of a Gaussian and a Lorentzian**, the standard line shape in stellar atmospheres because both broadening mechanisms operate together.

## the convolution

Gaussian (thermal Doppler + microturbulence):
$$\phi_G(\nu) = \frac{1}{\Delta\nu_D \sqrt\pi}\,e^{-(\nu-\nu_0)^2/\Delta\nu_D^2}$$

Lorentzian (natural + collisional):
$$\phi_L(\nu) = \frac{\Gamma/(2\pi)}{(\nu-\nu_0)^2 + (\Gamma/2)^2}$$

Voigt:
$$\phi_V(\nu) = \int \phi_G(\nu - \nu')\,\phi_L(\nu')\,d\nu'$$

## the Voigt function

usually written in terms of the dimensionless **damping parameter**:
$$a = \frac{\Gamma}{4\pi\,\Delta\nu_D}$$
and the dimensionless frequency offset:
$$u = \frac{\nu - \nu_0}{\Delta\nu_D}$$

then $\phi_V(\nu) = (1/(\Delta\nu_D \sqrt\pi))\,H(a, u)$, with $H(a, u)$ the **Voigt function**:
$$H(a, u) = \frac{a}{\pi}\int_{-\infty}^{+\infty} \frac{e^{-y^2}}{(u-y)^2 + a^2}\,dy$$

equivalently the real part of the **Faddeeva function** $w(z)$ with $z = u + ia$. computed efficiently via `scipy.special.wofz`.

## limits

- **$a \ll 1$** (Lorentzian wings small): pure Gaussian core. line is essentially Gaussian.
- **$a \gg 1$** (Gaussian narrow vs Lorentzian): line is essentially Lorentzian.
- **$a \sim 1$** (Voigt regime): both contribute, gives the famous "Gaussian core, Lorentzian wings" shape.

## the line behaviour

real spectra show:
- **near line center** ($\lvert u\rvert \lesssim 1$): Gaussian dominates. core depth set by integrated optical depth.
- **at line wings** ($\lvert u\rvert \gtrsim 5$): Lorentzian dominates. fall-off as $1/u^2$ rather than exponential.

so a typical absorption line has a deep narrow Doppler core surrounded by extended Lorentzian wings. visible in solar Ca II H + K, in stellar Balmer wings, and in the famous Damped Lyman Alpha (DLA) absorbers in QSO spectra.

## numerical example

solar Fe I line at $\lambda 5250$ Å, $T = 5800$ K:
- thermal $\Delta\lambda_D \sim 0.027$ Å.
- collisional $\Delta\lambda_L \sim 0.01$ Å.
- $a \sim 0.05$, modest but non-negligible.

so the line core is mostly Gaussian, but the wings (a few hundred mÅ from line center) start to show Lorentzian decay.

## damping wings

at very high column density, the line core saturates (zero flux) and the optical depth is $\sim \Gamma/(\nu-\nu_0)^2$ in the wings. so the **wing optical depth is $\propto N$ at fixed offset**, hence the wing equivalent width $\propto \sqrt{N\Gamma}$. this is the "damping wing" regime of the curve of growth, where lines continue to grow despite saturated cores.

DLA systems in QSO sight lines have $N \sim 10^{20}$ to $10^{22}$ cm$^{-2}$ of HI; their Lyman alpha line shows extreme damping wings extending many Å. the wing width directly gives $N$.

<!-- spec-figures -->
## Figures

![wiki_VoigtPDF.png](../../assets/images/wiki_VoigtPDF.png)
*lead figure of the Wikipedia article [Voigt profile](https://en.wikipedia.org/wiki/Voigt_profile). [VoigtPDF.svg](https://commons.wikimedia.org/wiki/File:VoigtPDF.svg), Shiyu Ji, CC BY-SA 4.0, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Line profile function phi nu]]
- [[Natural broadening Lorentzian]]
- [[Thermal Doppler broadening]]
- [[Collisional pressure broadening]]
- [[Stark broadening]]
- [[Microturbulence]]
- [[Rotational broadening]]
- [[Damping wings]]
- [[Curve of growth]]
- [[Equivalent width]]

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, pp. 47, 48, 49, 51


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Voigt profile|500](https://commons.wikimedia.org/wiki/Special:FilePath/VoigtPDF.svg?width=600)
*SVG version of * ([Commons file page](https://commons.wikimedia.org/wiki/File:VoigtPDF.svg), Shiyu Ji, CC BY-SA 4.0, as used on the Wikipedia article [Voigt profile](https://en.wikipedia.org/wiki/Voigt_profile))

- **Voigt profile**. "The Voigt profile (named after Woldemar Voigt) is a probability distribution given by a convolution of a Cauchy–Lorentz distribution and a Gaussian distribution. It is often used in analyzing data from spectroscopy or diffraction." ([Wikipedia](https://en.wikipedia.org/wiki/Voigt_profile))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Collisional pressure broadening]]
- [[Curve of growth abundance analysis]]
- [[Curve of growth]]
- [[Damping wings]]
- [[Equivalent width]]
- [[Line profile function phi nu]]
- [[Lyman-alpha forest]]
- [[MK luminosity classes]]
- [[Macroturbulence]]
- [[Microturbulence]]
- [[Natural broadening Lorentzian]]
- [[Rotational broadening]]
- [[Stark broadening]]
- [[Stellar v sin i from line shape]]
- [[Thermal Doppler broadening]]
- [[Astronomical_Spectroscopy_MOC]]


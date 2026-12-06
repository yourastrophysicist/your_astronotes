---
layout: "default"
title: "Blazed gratings"
---
a **blazed grating** has its grooves cut at a specific tilt angle (the **blaze angle** $\theta_B$) so that the single-slit-diffraction envelope peaks at a chosen wavelength in a chosen order. dramatically increases throughput in that order vs an un-blazed grating.

## the geometry

each groove of a blazed grating is a tilted facet, sawtooth-like, with the **groove face** tilted by $\theta_B$ relative to the grating surface.

key property: light is **specularly reflected** off the groove face, with reflection angle equal to the incidence angle (measured from the *facet* normal, not the grating normal). by adjusting $\theta_B$, you can make this specular direction coincide with a particular dispersion order at a chosen $\lambda_B$.

## the blaze wavelength

at the blaze condition, the single-slit envelope (set by the facet width) is centred on the order $m$ at wavelength $\lambda_B$. the diffraction efficiency peaks at $\lambda_B$ in that order.

for normal incidence (Littrow configuration, where $i = \theta = \theta_B$):
$$\lambda_B = \frac{2\sin\theta_B}{\rho m}$$

example: a $300$ lines/mm grating blazed for $\lambda_B = 5000$ Å in $m = 1$ has $\theta_B = \arcsin(\rho m \lambda_B/2) = \arcsin(0.075) \approx 4.3°$.

higher-density gratings have steeper blaze angles. echelles ($m \sim 50$ to $100$) have very large blaze angles ($\sim 60°$), often ruled with the back side of the groove as the working face.

## the throughput curve

a blazed grating has a typical throughput envelope $T(\lambda)$ that peaks at $\lambda_B$ and falls off symmetrically. the **half-power** points are at roughly $0.7 \lambda_B$ and $1.4 \lambda_B$ in that order.

so a single blazed grating is **optimal for one $\lambda$ region**. to cover multiple regions, observatories stock multiple gratings of different $\rho$ and different $\theta_B$, each used in its sweet spot.

## blazed echelles

echelle gratings are blazed at very high $\theta_B$ to send light into very high orders ($m = 30$ to $100$). this gives high $R$ in compact instruments, but requires a cross-disperser to separate the densely overlapping orders.

<!-- spec-figures -->
## Figures

![spec_slide15_grating_blazed.png](../../assets/images/spec_slide15_grating_blazed.png)
*Blazed grating, Ciroi's slides* (slide 15)

![wiki_Blazed_grating.png](../../assets/images/wiki_Blazed_grating.png)
*[Blazed grating.svg](https://commons.wikimedia.org/wiki/File:Blazed_grating.svg), User:Patrick87, Public domain, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Grating equation]]
- [[Single slit diffraction]]
- [[N-slit interference and gratings]]
- [[Spectrograph design]]
- [[Dispersion and spectral resolution]]
- [[Echelle spectroscopy]]

---

### Astronomical Spectroscopy Diagnostic Panels

![spec_optics_p14.png](../../assets/images/spec_optics_p14.png)
*Blazed reflection grating profile: sawtooth facet angle $\theta_B$ concentrating diffraction efficiency into order $m$ at design blaze wavelength $\lambda_B = \frac{2d}{m}\sin\theta_B\cos(\alpha - \theta_B)$.*

![spec_optics_p20.png](../../assets/images/spec_optics_p20.png)
*Blaze efficiency function: modulation of multiple-slit interference pattern by single-facet Fraunhofer diffraction envelope.*

## Vault Connections

- **Prof source**: intro_spec.pdf, slide 15


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

- **Blazed grating**. "A blazed grating – also called echelette grating (from French échelle lit. 'ladder') – is a special type of diffraction grating. It is optimized to achieve maximum light efficiency in a given diffraction order. For this purpose, maximum optical power is concentrated in the desired diffraction order while the residual power in the other orders (particularly the zeroth) is minimized." ([Wikipedia](https://en.wikipedia.org/wiki/Blazed_grating))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Echelle spectroscopy]]
- [[Grating equation]]
- [[N-slit interference and gratings]]
- [[Single slit diffraction]]
- [[Astronomical_Spectroscopy_MOC]]


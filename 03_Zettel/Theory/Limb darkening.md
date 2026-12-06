---
layout: "default"
title: "Limb darkening"
---
the apparent brightness of a star **decreases from centre to limb**. consequence of the Eddington-Barbier rule combined with a temperature gradient in the photosphere.

## the geometry

at the centre of a stellar disk, line of sight is normal to the surface, $\mu = \cos\theta = 1$. the layer at $\tau = 1$ is at full geometric depth, where $T$ is highest. emergent intensity is high.

at the limb, line of sight is grazing, $\mu \to 0$. the layer at $\tau = 1$ is at a **shallower** geometric depth, where $T$ is lower. emergent intensity is lower.

so the centre is brighter than the limb. for the Sun in V-band, the limb is $\sim 60\%$ as bright as the centre.

## the linear law

a simple parameterisation:
$$\frac{I_\nu(\mu)}{I_\nu(1)} = 1 - u(1 - \mu)$$
or equivalently $I(\mu)/I(1) = 1 - u + u\mu$.

with $u$ the **linear limb-darkening coefficient**, between $0$ (no darkening) and $1$ (full darkening to zero at limb).

typical $u$ values:
- Sun, U-band: $u \approx 0.92$ (blue, very darkened).
- Sun, V-band: $u \approx 0.65$.
- Sun, R-band: $u \approx 0.55$.
- Sun, K-band: $u \approx 0.30$.

so limb darkening is **stronger in the blue** because the source function is steeper at higher Wien-side frequencies.

## quadratic and higher-order laws

the linear law is approximate. for high-precision work (transit photometry, interferometry), use:
- **quadratic**: $I(\mu)/I(1) = 1 - u_1(1-\mu) - u_2(1-\mu)^2$.
- **square root**: $I(\mu)/I(1) = 1 - c_1(1-\mu) - c_2(1-\sqrt\mu)$.
- **Claret 4-parameter**: even more flexible.

tabulated coefficients exist for grids of $T_{\rm eff}$, $\log g$, and metallicity (Claret, Sing, etc.).

## why limb darkening matters

### transit photometry

an exoplanet transiting its host star occults different parts of the limb darkening profile during ingress, transit centre, and egress. the **light curve shape** depends on limb darkening, and accurate $u$ values are needed to fit the planet radius. typical $\sim 1\%$ effect on derived $R_p/R_\star$.

### interferometric stellar diameters

interferometric measurements of stellar angular diameters depend on the limb-darkening law. uniform-disk model gives one diameter; limb-darkened model gives a slightly larger one. modern instruments (CHARA, VLTI) include limb-darkening corrections at the $1\%$ level.

### eclipsing binaries

precise stellar masses and radii from EBs need limb-darkening for the light-curve fit.

### stellar imaging

direct imaging of stellar surfaces (TRAPPIST imaging, VLT/AMBER on Betelgeuse) shows limb darkening directly: a smooth gradient from disk centre to edge.

## inversion: probing $T(\tau)$

since $I(\mu) = S(\tau = \mu)$ at LTE, observing $I(\mu)$ vs $\mu$ at multiple wavelengths lets you **reconstruct $S(\tau)$ throughout the photosphere**. this is how solar atmospheric models were calibrated.

high-resolution full-disk solar spectra at multiple $\mu$ are routinely used for solar abundances; the same technique is being applied to interferometrically resolved bright stars.

## in cool giants and supergiants

in extended atmospheres (Betelgeuse, R Doradus), the plane-parallel approximation fails. the limb is **brighter** than expected near the limb because the line of sight stays in cool dust-forming layers longer; sometimes "limb brightening" is observed.

<!-- spec-figures -->
## Figures

![spec_notes_fig3-04_the_same_as_in_fig_3.png](../../assets/images/spec_notes_fig3-04_the_same_as_in_fig_3.png)
*Figure 3.4 of Ciroi's notes: The same as in Fig. 3.1, with the azimuthal angle ϕ in addition.* (notes p. 39)

![wiki_2012_Transit_of_Venus_from_SF.png](../../assets/images/wiki_2012_Transit_of_Venus_from_SF.png)
*lead figure of the Wikipedia article [Limb darkening](https://en.wikipedia.org/wiki/Limb_darkening). [2012 Transit of Venus from SF.jpg](https://commons.wikimedia.org/wiki/File:2012_Transit_of_Venus_from_SF.jpg), Brocken Inaglory, CC BY 2.5, via Wikimedia Commons.*
<!-- /spec-figures -->

## see also

- [[Eddington-Barbier approximation]]
- [[Optical depth]]
- [[Source function]]
- [[Stellar atmosphere structure]]
- [[Equation of radiative transfer]]
- [[Bolometric correction and effective temperature]]
- [[Type Ia supernovae as standard candles]] — uses transit-like analysis

## Vault Connections

- **Prof source**: notes_28Jul2021.pdf, p. 39


<!-- sources:wiki-arxiv -->
## Wikipedia and arXiv sources

![Limb darkening|500](https://commons.wikimedia.org/wiki/Special:FilePath/2012_Transit_of_Venus_from_SF.jpg?width=600)
*Lead figure of the Wikipedia article Limb darkening* ([Commons file page](https://commons.wikimedia.org/wiki/File:2012_Transit_of_Venus_from_SF.jpg), Brocken Inaglory, CC BY 2.5, as used on the Wikipedia article [Limb darkening](https://en.wikipedia.org/wiki/Limb_darkening))

- **Limb darkening**. "Limb darkening is an optical effect seen in stars (including the Sun) and planets, where the central part of the disk appears brighter than the edge, or limb. Its understanding offered early solar astronomers an opportunity to construct models with such gradients. This encouraged the development of the theory of radiative transfer." ([Wikipedia](https://en.wikipedia.org/wiki/Limb_darkening))

> Definitions quoted from Wikipedia (CC BY-SA 4.0). Figures credited in their captions.
<!-- /sources:wiki-arxiv -->
## Linked References

- [[Eddington-Barbier approximation]]
- [[Equation of radiative transfer]]
- [[Stellar atmosphere structure]]
- [[Astronomical_Spectroscopy_MOC]]


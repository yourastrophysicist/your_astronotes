---
title: "Colour-magnitude sequence width as a test of photometric precision and the Omega Centauri split main sequence"
type: zettel
created: 2026-10-07
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - detectors
  - photometry
  - globular-clusters
  - multiple-populations
---

# Colour-magnitude sequence width as a test of photometric precision and the Omega Centauri split main sequence

> *The width of a sequence in a colour-magnitude diagram is the photometric error added in quadrature to the real spread of the stars, so better photometry first narrows the sequence and then reveals structure that was hidden.*

---

## Width as a quality test

$$\sigma_{\rm obs}^{2}(\text{colour}) = \sigma_{\rm phot}^{2} + \sigma_{\rm intrinsic}^{2}$$

- For a single population $\sigma_{\rm intrinsic}\approx 0$, so the observed width of the main sequence measures the photometric error. In the 1990s the photometry groups judged (and joked about) each other by how narrow a sequence they could produce.
- A narrow sequence is useful. It is compared with models to get the age and the masses of the stars.

## From quality test to discovery
- Pushing the precision further showed that $\omega$ Centauri does not have one sequence. Its **main sequence splits into at least two**, so the cluster hosts more than one stellar population. Here $\sigma_{\rm phot}$ fell below $\sigma_{\rm intrinsic}$.
- Multiple populations are now known in nearly all globular clusters, see [[Multiple populations in GCs discovery]].

## Link to transits
The same progress in detectors and software is what makes transit work possible.
- A Jupiter transit of about 1% was not feasible in the second half of the 1980s, hard at the start of the 1990s, and is routine now.
- An Earth transit of about 80 ppm needs every detector error controlled, see [[Photometric precision for an 84 ppm Earth transit, isolated versus crowded stars]].

## Colour error
For a colour $c = m_1 - m_2$ with independent errors

$$\sigma_c = \sqrt{\sigma_{m_1}^{2} + \sigma_{m_2}^{2}}, \qquad \sigma_m \simeq \frac{1.0857}{\mathrm{SNR}}.$$

---

## Wikipedia definitions

- **Omega Centauri**. The largest known globular cluster of the Milky Way, at a distance of about 17,000 light years in Centaurus. ([Wikipedia](https://en.wikipedia.org/wiki/Omega_Centauri))
- **Hertzsprung-Russell diagram**. A scatter plot of stellar luminosity or absolute magnitude against temperature or spectral type, also called a colour-magnitude diagram in its observational form. ([Wikipedia](https://en.wikipedia.org/wiki/Hertzsprung%E2%80%93Russell_diagram))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Figures

![The globular cluster Omega Centauri|600](https://commons.wikimedia.org/wiki/Special:FilePath/Omega_Centauri_by_ESO.jpg?width=700)
*The globular cluster Omega Centauri* ([Commons file page](https://commons.wikimedia.org/wiki/File:Omega_Centauri_by_ESO.jpg))

> Figures are embedded from Wikimedia Commons. Authors and licences are on each file page.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-07 Astrophysics Laboratory 2, Prof. Piotto
- **Prof source**: lecture_08_10_2025.pdf, slide 4
- [[Multiple populations in GCs discovery]]
- [[Photometric chromosome maps]]
- [[Globular Clusters]]
- [[PSF photometry]]
- [[Crowding limitation]]
- [[History of stellar photometry from eye estimates and photographic plates to CCDs]]
- **Verify**: the year of the split main sequence figure is heard as 1697 in the recording, probably 1997. The quadrature formula and the magnitude error are standard additions.

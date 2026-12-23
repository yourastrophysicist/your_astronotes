---
title: "Inner aperture radius for a defocused star, all the star flux inside and nothing from neighbours"
type: zettel
created: 2026-11-09
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
---

# Inner aperture radius for a defocused star, all the star flux inside and nothing from neighbours

> *One circle does two jobs: it finds the centre, and later it holds the flux we count.*

---

## Why "inner"
The circle used to select pixels for the photocentre is named the **inner** circle, though only one circle exists yet. The name prepares the next step: an outer circle will close a ring for the sky, and the same inner circle becomes the aperture of the photometry.

## Choosing the radius
- **Large enough** that all the flux of the star falls inside. For our defocused TASTE stars 15, 18 or 20 px is a good choice. Below about 10 px the circle cuts into the donut.
- **Small enough** that no flux of a nearby star falls inside.
- Check by eye: draw the circle on the cut-out (the boolean selection, as for the annulus marker of last week). A tight circle that leaves part of the star out is a bad radius.

A larger radius is safe for the flux of the star, it costs more sky noise (my note: the noise grows with the number of pixels, so the optimum is chosen later with the curve of growth).

## Link to the sky ring
The sky ring starts outside this radius, so the ring holds no light of our star only if the inner radius already holds all of it. A tight inner radius loses flux of the star and also raises the sky that gets subtracted, so the star comes out low twice over (my reading of his point).

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-09 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture04_centroid_measurement.pdf, pp. 18 to 20 and lecture05_aperture_photometry.pdf, pp. 1 to 5
- [[Stopping the iterative photocentre, a maximum number of iterations and a 0.1 percent change in both coordinates]]
- [[Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring]]
- [[Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange]]
- [[Aperture Photometry and Optimal Aperture Selection]]
- [[Curve of Growth in Stellar Photometry]]

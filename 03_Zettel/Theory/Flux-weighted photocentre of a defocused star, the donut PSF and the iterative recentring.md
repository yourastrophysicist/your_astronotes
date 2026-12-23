---
title: "Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring"
type: zettel
created: 2026-11-04
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - python
---

# Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring

> *The aperture follows the star only if we find the star again in every frame.*

---

## Why
Aperture photometry sums the counts in a window centred on the star. During the night the star drifts (wind, tracking, guiding), so the first frame's coordinates go stale.

## Why not a Gaussian
Strong defocus shows the telescope pupil: the star is flat with a small hole in the middle (the secondary mirror's shadow). A Gaussian fit is a poor model of that shape.

## The photocentre
Pixels within radius $r$ (15 px in class) of the current guess:

$$x_c = \frac{\sum_i x_i F_i}{\sum_i F_i}, \qquad y_c = \frac{\sum_i y_i F_i}{\sum_i F_i}$$

```python
dist = np.sqrt((X - x_guess)**2 + (Y - y_guess)**2)
sel = dist < 15
x_c = np.sum(X[sel]*frame[sel]) / np.sum(frame[sel])
y_c = np.sum(Y[sel]*frame[sel]) / np.sum(frame[sel])
```

## Iterate
If the guess is off, the circle catches only part of the star and the centroid is pulled towards the circle centre. Recompute with the new centre. Each pass moves closer, as long as some of the star is inside the circle. Stop when the shift falls below a threshold (set in the next lecture).

## Caveat
The weights include the sky. A bright background drags the centroid towards the centre of the circle, so subtract the sky or keep the circle tight (my note, not from class).

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-04 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture04_centroid_measurement.pdf, pp. 6 and 12 to 18
- [[Coordinate grids with np.meshgrid and a 3D surface plot of a star cut-out]]
- [[Star Centroiding via Marginal Profiles and 2D Gaussian Fitting]]
- [[Aperture Photometry and Optimal Aperture Selection]]
- [[Finding the target in a defocused frame, contrast, log scale, finding chart and reference stars]]
- [[PSF set by the instrument, the spherical aberration of HST and the defocused triangular PSF of CHEOPS]]

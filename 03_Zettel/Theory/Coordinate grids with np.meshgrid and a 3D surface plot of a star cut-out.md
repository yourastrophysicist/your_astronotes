---
title: "Coordinate grids with np.meshgrid and a 3D surface plot of a star cut-out"
type: zettel
created: 2026-11-04
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - python
  - matplotlib
---

# Coordinate grids with np.meshgrid and a 3D surface plot of a star cut-out

> *Give every pixel its own x and y, then any function of position is one line.*

---

## The grids
```python
ylen, xlen = frame.shape            # rows, columns
X, Y = np.meshgrid(np.arange(xlen), np.arange(ylen))
```
- `X` and `Y` have the shape of the frame. `X` is constant along each column, `Y` along each row (check with `imshow(X, origin='lower')`).
- Then `X**2 + Y**2`, a distance from a point, or a 2D Gaussian are all array expressions.

## The 3D view
```python
fig, ax = plt.subplots(subplot_kw={'projection': '3d'})
c = slice(y0 - r, y0 + r), slice(x0 - r, x0 + r)      # rows first
ax.plot_surface(X[c], Y[c], frame[c], cmap='viridis')
```
- The whole frame looks flat because the overscan sets the limits. Cut the same box from `X`, `Y` and the frame around the star.
- The view can be rotated and the colour bar labelled.
- On our defocused data the star is a flat ring with a hole, not a peak, see [[Flux-weighted photocentre of a defocused star, the donut PSF and the iterative recentring]].

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-04 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture04_centroid_measurement.pdf, pp. 7 to 12
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]]
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]]
- [[Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange]]

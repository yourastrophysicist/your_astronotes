---
title: "Finding the target in a defocused frame, contrast, log scale, finding chart and reference stars"
type: zettel
created: 2026-11-02
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - photometry
  - python
---

# Finding the target in a defocused frame, contrast, log scale, finding chart and reference stars

> *The brightest blob is only a guess. The target is confirmed by matching the star pattern to a finding chart.*

---

## Why the stars look wrong
Defocusing spreads the light over many pixels to avoid saturation, so stars are not points.

## Showing the faint stars
- `colors.LogNorm(vmin=vmin, vmax=vmax)`, with `vmin` above 0.
- Compute the limits without the overscan, otherwise it ruins the scale.
- Lower `vmin` and `vmax` by hand until faint stars appear. Every extra star makes the pattern easier to match.

## Then
Compare with a finding chart built from the header RA and Dec, and select at least two reference stars besides the target.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-02 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture04_centroid_measurement.pdf, pp. 1 to 4
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]]
- [[Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange]]
- [[Observation metadata from a FITS header, time scale, site, target, and keywords missing in old data]]

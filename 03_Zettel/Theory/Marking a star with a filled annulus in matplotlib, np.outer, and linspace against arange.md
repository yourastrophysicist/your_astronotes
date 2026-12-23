---
title: "Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange"
type: zettel
created: 2026-11-02
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - theory
  - python
  - matplotlib
---

# Marking a star with a filled annulus in matplotlib, np.outer, and linspace against arange

> *A ring is one polygon, the inner circle one way and the outer circle back the other way.*

---

## The function
```python
def make_circle_around_star(x_pos, y_pos, radius, thickness, color, alpha, label):
    n, radii = 50, [radius, radius+thickness]
    theta = np.linspace(0, 2*np.pi, n, endpoint=True)
    xs = np.outer(radii, np.cos(theta))
    ys = np.outer(radii, np.sin(theta))
    xs[1,:] = xs[1,::-1]
    ys[1,:] = ys[1,::-1]
    ax.fill(np.ravel(xs)+x_pos, np.ravel(ys)+y_pos,
            edgecolor=None, facecolor=color, alpha=alpha, label=label)
```
`np.outer` gives a 2 by 50 array, one row per radius. Reversing the second row keeps the polygon from crossing itself.

## linspace and arange
| | fixes | last value |
| :--- | :--- | :--- |
| `np.linspace(a, b, n)` | number of points | included |
| `np.arange(a, b, step)` | step | excluded |

## Use
Raise the transparency to see whether the star sits in the centre of the ring, then adjust $x$ and $y$ by hand.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-11-02 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture04_centroid_measurement.pdf, p. 5
- [[Finding the target in a defocused frame, contrast, log scale, finding chart and reference stars]]
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]]

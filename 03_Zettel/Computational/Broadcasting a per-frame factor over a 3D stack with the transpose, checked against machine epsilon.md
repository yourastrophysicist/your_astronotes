---
title: "Broadcasting a per-frame factor over a 3D stack with the transpose, checked against machine epsilon"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - numpy
  - broadcasting
---

# Broadcasting a per-frame factor over a 3D stack with the transpose, checked against machine epsilon

> *Broadcasting matches shapes from the right. A factor that belongs to the leftmost axis needs the array turned around first.*

---

## Two ways to divide each frame by its factor
Loop,
```python
stack_normalized_iter = stack * 0.
for i in range(n_images):
    stack_normalized_iter[i, :, :] = stack[i, :, :] / normalization_factors[i]
```
Broadcasting,
```python
stack_normalized = (stack.T / normalization_factors).T
# or np.divide(stack.T, normalization_factors).T
# or np.multiply(stack.T, 1. / normalization_factors).T
```

## Why the transpose
- Broadcasting lines up the **trailing** (rightmost) dimensions and works leftwards.
- `stack` is `(30, 64, 521)` and the factors are `(30,)`. The 30 sits on the left, so `stack / factors` would try to match 30 with 521 and fail.
- `stack.T` is `(521, 64, 30)`. Now the 30 is on the right, the division works, and `.T` again restores `(30, 64, 521)`.

## Checking that the two agree
```python
np.max(np.abs(stack_normalized_iter - stack_normalized))   # 0.0 in the notebook
np.finfo(float).eps                                        # 2.22e-16
```
A difference of the order of epsilon would still mean identical results. Epsilon is the smallest number that, added to 1.0, changes its bits, the round-off of a double.

## The same trick later
The errors are normalised the same way, `(stack_error.T / normalization_factors).T`.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture02_flat_analysis.pdf, pp. 9 to 10 (Prof. Malavolta)
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]]
- [[Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)]]
- [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]]
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]]
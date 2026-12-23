---
title: "Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)"
type: zettel
created: 2026-11-06
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - flat-field
  - numpy
---

# Normalisation factor of each flat, the median of a central box with np.median over axis (1,2)

> *The bias median runs across frames, one value per pixel. The flat factor runs across pixels, one value per frame. The `axis` argument decides which.*

---

## Why a factor
- A flat is exposed to very high counts to make the photon noise small. Dividing a science frame by these counts would give tiny, unphysical fluxes.
- We want the **relative** response of each pixel, not its absolute efficiency. So each flat is divided by a reference value, the median over a chosen set of pixels.
- The course takes a 50 by 50 box in the centre. This is one choice among many.

## The box
```python
windows_size = 50
x0 = np.int16(dim01/2 - windows_size/2);  x1 = np.int16(dim01/2 + windows_size/2)
y0 = np.int16(dim00/2 - windows_size/2);  y1 = np.int16(dim00/2 + windows_size/2)
```
`dim00` is the number of rows, `dim01` the number of columns. On the 64 by 521 notebook frame the box is x 235 to 285, y 7 to 57. `np.int16` or `int` turns the float into an index.

## One factor per frame
```python
normalization_factors = np.median(stack[:, y0:y1, x0:x1], axis=(1, 2))   # shape (30,)
```
- `axis=0` (bias) gives an array the size of a frame. `axis=(1, 2)` gives an array the size of the number of frames.
- `(1, 2)` is a **tuple**, ordered and unchangeable, written in round brackets, elements can repeat and be of different types.

## A rough error
```python
normalization_factors_std = np.std(stack[:, y0:y1, x0:x1], axis=(1, 2)) / np.sqrt(windows_size**2)
```
The scatter inside the box over $\sqrt{2500}$. The notebook says this is **not** the correct propagation, only the order of magnitude. It gives about 5.8 e for factors near 56 700 e. The optional task is to propagate it properly, using the mean in place of the median.

---

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source notebook**: lecture02_flat_analysis.pdf, pp. 6 to 8 (Prof. Malavolta)
- [[Malavolta 02 - Flat Field Analysis and Sensitivity Mapping]]
- [[Normalise each flat before the median, a lamp that varies more than photon noise allows]]
- [[Master bias as the median of the bias stack, and its error RON over root N]]
- [[Stacking CCD frames in a three dimensional numpy array with np.empty and enumerate]]
- [[Flat field as a relative efficiency map normalised to one, and why it needs the same filter]]
---
title: "FITS axis order against numpy shape, NAXIS1 counts the columns"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - fits
  - numpy
  - python
---

# FITS axis order against numpy shape, NAXIS1 counts the columns

> *The header lists the axes as (columns, rows). The numpy array comes back as (rows, columns). Same image, opposite order.*

---

## The two conventions
```python
bias00_fits[0].header['NAXIS1']   # 534, columns (x)
bias00_fits[0].header['NAXIS2']   # 225, rows (y)

bias00_data = bias00_fits[0].data
bias00_data.shape                 # (225, 534)
```
- FITS comes from the Fortran world, where the first index runs fastest. `NAXIS1` is the length along a row, so the number of columns.
- numpy follows C, where the last index runs fastest. The shape is `(rows, columns)` and a pixel is `data[y, x]`.
- Prof. Malavolta's point. The data are always the same, only the bookkeeping changes. Once this is known the array can be indexed without thinking about it again.

## What the array is
- Printed in a cell it is a long list of numbers. The double square bracket at the start shows that it is two dimensional.
- For the TASTE frames the type is `uint16`, unsigned 16 bit integers. The header has `BITPIX = 16` and `BZERO = 32768`, and astropy applies the offset by itself (checked on the file).
- Convert to float before subtracting frames, or the subtraction of two unsigned integers wraps around instead of going negative (standard numpy behaviour, not said in class).
```python
bias00_data = bias00_fits[0].data.astype(float)
```

## Why the TASTE frames are not square
The file holds a window of the CCD, with 4 by 4 binning, columns 2 to 2137 and rows 200 to 1099 of the chip (`X-START`, `Y-START`, `X-STOP`, `Y-STOP` in the header). 2136/4 = 534 and 900/4 = 225. Each group can have a different window, so the sizes differ from group to group. The reason is the duty cycle, see [[Reading out only a window of the CCD to raise the duty cycle of transit photometry]].

---

## Wikipedia definitions

- **Row- and column-major order**. The two conventions for storing a multidimensional array in linear memory, used by C and by Fortran. ([Wikipedia](https://en.wikipedia.org/wiki/Row-_and_column-major_order))
- **NumPy**. The Python library for multidimensional arrays and the mathematics on them. ([Wikipedia](https://en.wikipedia.org/wiki/NumPy))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 9 to 10
- [[FITS file structure, header data units, the primary HDU and its keywords]]
- [[Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes]]
- [[Numpy arrays vs Python lists]]

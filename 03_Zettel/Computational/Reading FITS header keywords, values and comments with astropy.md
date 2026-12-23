---
title: "Reading FITS header keywords, values and comments with astropy"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - fits
  - astropy
  - python
---

# Reading FITS header keywords, values and comments with astropy

> *Open the file, pick the HDU by index, then ask the header for a keyword by name. The value comes with square brackets, the comment with `.comments`.*

---

## Opening the file
```python
import numpy as np
import matplotlib.pyplot as plt
from astropy.io import fits

bias00_fits = fits.open('group00_WASP-12_20130204/bias/AF227108.fits')
```
- The path starts from the folder where Jupyter was launched, see [[Jupyter sees only the folder it is launched from, and the matplotlib backends]].
- Printing `bias00_fits` does not show the data. It is an HDU list, a Python object that works like a box, with commands to take out what is inside.
- Import whole packages under a short name (`np`, `plt`) instead of importing single functions.

## Header, keyword, comment
```python
bias00_fits[0].header                     # every card of the primary HDU
bias00_fits[0].header['RDNOISE']          # 7.6
bias00_fits[0].header.comments['RDNOISE'] # '[e] CCD Camera readout noise'
```
- `[0]` is the primary HDU. Forgetting it (`bias00_fits.header`) gives an error.
- Some headers have thousands of keywords. Asking for one by name is faster than scrolling, and the comment gives the unit without reopening the whole header.
- Keyword names change from one instrument to another (`RDNOISE`, `RON`, `READNOIS`). Check the full header of the instrument once before writing the code.

## Saving to variables and printing them cleanly
```python
bias00_gain = bias00_fits[0].header['GAIN']
bias00_gain_comment = bias00_fits[0].header.comments['GAIN']
bias00_readout_noise = bias00_fits[0].header['RDNOISE']

print('{0:4.2f} {1:s}'.format(bias00_gain, bias00_gain_comment))
# 2.73 [e/ADU] CCD Camera gain
```
- `{0:4.2f}` prints the first variable as a real number with two decimals in a field of four characters, `{1:s}` the second as a string.
- The point of formatting is readability. A long string of decimals is hard to check by eye when many values are printed together.

## For the lab
Gain and readout noise read from the header are the numbers that enter the error of every pixel, see [[Poisson error of a CCD count, converting ADU to electrons before taking the square root]] and [[Measuring the readout noise from the scatter of a bias frame]]. The value measured on the bias frames can be compared with the one written in the header.

---

## Wikipedia definitions

- **Astropy**. A community Python library for astronomy, with modules for FITS files, units, coordinates, time and tables. ([Wikipedia](https://en.wikipedia.org/wiki/Astropy))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, pp. 5 to 7
- [[FITS file structure, header data units, the primary HDU and its keywords]]
- [[Converting a Julian Date to ISO calendar time with astropy Time]]
- [[Scipy and astropy quick reference]]
- [[Python language essentials]]

---
title: "FITS file structure, header data units, the primary HDU and its keywords"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - fits
  - data-formats
  - astropy
---

# FITS file structure, header data units, the primary HDU and its keywords

> *A FITS file is a box of blocks. Each block is a header data unit (HDU), a text header of keywords followed by an optional array or table. The first block is the primary HDU.*

---

## Why an old format is still used
- FITS (Flexible Image Transport System) comes from an international agreement of the 1970s, made to move data between observatories and archives.
- It is old, but reliable and efficient, and it is still the standard for astronomical data. Newer packaging formats (the JWST products, for example) are built as extensions of the same layout, so whoever can read a simple FITS file can read the complex ones.

## The layout
| part | what it holds |
| :--- | :--- |
| **HDU** (header data unit) | one block of the file, there can be many |
| header | a list of `KEYWORD = value / comment` cards, 80 characters each, closed by `END` |
| data | optional, an image, a spectrum, a table in text or binary form |

- The first block is always the **primary HDU**. Further blocks are extensions (second HDU, third HDU and so on).
- A header can come without data. `NAXIS = 0` then says that the primary HDU is only a header, and the data sit in an extension. This happens in the complex formats.

## Rules of the format (course notebook)
- Extensions are of three types, **image** (an N-dimensional array, like the primary), **ASCII table** and **binary table**.
- Primary data types are unsigned 8 bit bytes, 16 and 32 bit signed integers, 32 and 64 bit floats. 16 and 32 bit unsigned integers are stored through `BZERO`.
- Every header unit and every data unit is an exact multiple of **2880 bytes**, padded with blanks or NULs (for historical reasons).
- Each keyword record is 80 characters, `KEYNAME = value / comment`. The name has up to 8 characters, uppercase letters, digits, hyphen and underscore. `= ` sits in columns 9 to 10. The value is an integer, a float, a string in single quotes, or `T`/`F`.
- `COMMENT` and `HISTORY` records document the file further. Some HDUs have only a header.

## Mandatory and free keywords
- Some keywords are always present, because they say how to read the bytes. `SIMPLE`, `BITPIX` (bits per pixel), `NAXIS` (number of axes, 2 for an image), `NAXIS1` and `NAXIS2` (length of each axis).
- The rest is written by whoever prepared the file. For a CCD frame that means time of the exposure, exposure time, CCD temperature, filter, gain, readout noise, telescope position, airmass.

## Two data sets of the course
- **TASTE** (ground, Asiago). A simple file with one HDU, an image and its header. The idea was only to move the frames quickly from the telescope to the people reducing them.
- **TESS** (space). A more complex structure, several HDUs with multidimensional data, binary tables and bit masks. See [[TESS Target Pixel Files and Custom Aperture Masks]].

## The TASTE frames downloaded on 14 October
Header of `AF227108.fits`, a bias of the WASP-12 night of 4 February 2013 (checked on the file, not read out in class).

| keyword | value | meaning |
| :--- | :--- | :--- |
| `BITPIX` | 16 | 16 bit integers |
| `BZERO` | 32768 | offset that turns the signed integers into unsigned ones (0 to 65 535) |
| `NAXIS1`, `NAXIS2` | 534, 225 | columns and rows of the saved window |
| `JD`, `DATE-OBS` | 2456328.250557, 2013-02-04T18:00:48.1 | start of the exposure |
| `EXPTIME` | 0.00 s | a bias |
| `CCD-TEMP`, `SET-TEMP` | −69.9, −80.0 °C | actual and requested temperature |
| `GAIN`, `RDNOISE` | 2.73 e/ADU, 7.60 e | values to use in the error budget |
| `BINX`, `BINY` | 4, 4 | 4 by 4 binning |
| `INSTRUME`, `DETECTOR` | AFOSC + Andor iKon DW436-BV, E2V CCD42-40 | camera on the 1.82 m Copernico telescope |

## The notebook example (GJ 3470, 29 March 2022)
Bias `AF773307.fits` of the course notebook, for comparison with ours. `NAXIS1, NAXIS2 = 521, 64`, `JD = 2459667.531457`, `TIMESYS = 'UTC'`, `GAIN = 1.91` e/ADU, `RDNOISE = 7.10` e, `CCD-TEMP = -95.5` °C, binning 4 by 4, `FILTER = 'g-Sloan'`, camera AFOSC + Andor iKon-L DZ936N, E2V CCD42-40 DD. The window is set by `X-START`, `Y-START`, `X-STOP`, `Y-STOP` (2 to 2085, 768 to 1023). The header also has the site (`SITELAT`, `SITELONG`, `SITEELEV`), `AIRMASS`, `HJD` at mid exposure, and dome and mirror temperatures, humidity, pressure and wind. Source lecture01_bias_analysis.pdf, pp. 5 to 7.

---

## Wikipedia definitions

- **FITS**. An open file format for storing, transmitting and processing scientific data, mostly images, endorsed by NASA and the IAU. ([Wikipedia](https://en.wikipedia.org/wiki/FITS))
- **Metadata**. Data that describe other data, here the header of each HDU. ([Wikipedia](https://en.wikipedia.org/wiki/Metadata))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Source notebook**: lecture01_bias_analysis.pdf, pp. 2 to 3 (text from NASA HEASARC)
- [[Reading FITS header keywords, values and comments with astropy]]
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]]
- [[Scipy and astropy quick reference]]
- [[Malavolta 01 - Bias Analysis and Detector Calibration]]
- [[TASTE project transit timing variations and differential photometry]]

---
title: "Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes"
type: zettel
created: 2026-10-14
moc:
  - "[[Astrophysics_Laboratory_2_MOC]]"
tags:
  - zettel
  - computational
  - matplotlib
  - visualisation
  - ccd
---

# Displaying a CCD frame with imshow, origin lower, colour bar and labelled axes

> *`imshow` puts the first row at the top, the way a matrix is printed. A CCD puts it at the bottom. Add `origin='lower'` to every astronomical image.*

---

## The minimal plot
```python
fig, ax = plt.subplots(1, figsize=(8, 4))
im = ax.imshow(bias00_data, origin='lower')
cbar = fig.colorbar(im, ax=ax)
cbar.set_label('e')            # the unit of the counts shown
ax.set_xlabel('X [pixels]')
ax.set_ylabel('Y [pixels]')
plt.show()
```
- `imshow` takes the two dimensional array and maps each value to a colour. The colour bar gives the scale.
- Label everything, the colour bar and both axes, with units. Prof. Malavolta repeated the rule of the first lecture. A plot without labels is not a result.
- The size goes in `figsize`. Small on the laptop, larger to save it as PDF or PNG (`fig.savefig('bias.pdf')`).

## Why `origin='lower'`
- By default the (0, 0) pixel is drawn in the upper left. A CCD frame has its origin in the lower left.
- Without the keyword every astronomical image appears **upside down**. Comparing a science frame with a finding chart (SIMBAD, Aladin) to recognise the target and the comparison stars then needs a mental flip.
- With `origin='lower'` the frame is shown as the CCD sees it.

## What a bias looks like
Almost flat, a constant level with random noise on it. The colours show the scatter of the values around the bias level, which is the readout noise, see [[Measuring the readout noise from the scatter of a bias frame]]. A pattern (gradient, columns) would show structure in the electronics.

## Interactive backends
`%matplotlib widget` in JupyterLab (or `%matplotlib notebook` in the classic notebook) gives zoom and pan. If the figure does not appear, comment out the magic, go back to `%matplotlib inline` and restart the kernel. See [[Jupyter sees only the folder it is launched from, and the matplotlib backends]].

---

## Wikipedia definitions

- **Matplotlib**. A plotting library for Python and its numerical extension NumPy. ([Wikipedia](https://en.wikipedia.org/wiki/Matplotlib))
- **Colour bar**. The colour scale that relates the colours of a map to numerical values (standard plotting term).

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Astrophysics_Laboratory_2_MOC]]
- **Source lecture note**: 2026-10-14 Astrophysics Laboratory 2, Prof. Malavolta
- **Prof source**: lecture01_bias_analysis.pdf, p. 10
- [[Matplotlib plotting essentials]]
- [[FITS axis order against numpy shape, NAXIS1 counts the columns]]
- [[Bias Frame and Electronic Offset]]
